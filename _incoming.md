先回顾一下**Java反序列化漏洞的攻击思路**：

攻击前提：继承`Serializable`接口

入口类（source，重写`readObject`函数）-> 调用链（gadget chain）-> 执行类（sink）



在之前的基本概念学习和URLDNS 链的分析中都涉及到了一个概念——**反射**。

“Java安全从反序列化说起，反序列化从反射说起”



# 一、反射的基本概念

在运行状态中，对于任意一个类都能知道这个类**所有**的属性和方法，并且对于任意一个对象，都能够调用它的任意一个方法。这种动态获取信息以及动态调用对象方法的功能称为**Java语言的反射机制**。

- 反射的作用：让Java具有动态性。

所谓动态就是程序在运行时依据外部或上下文数据动态解析与执行目标，而非编译期静态写死。

Java 本身为静态类型语言，但通过反射可在运行时获取 `Class` 对象并操作 `Field`、`Method`、`Constructor`，从而获得运行时动态处理能力。

反序列化利用链（Gadget Chain）常需跨类、跨包拼接调用，或访问/修改非 `public` 成员；反射的动态性使构造器实例化、私有字段篡改与动态方法调用成为可能。

> 正射：
> 
> 当需要使用到某一个类的时候，先了解这个类是做什么的，然后实例化这个类，接着用实例化好的对象进行操作
> 
> ```java
> Student student = new Student();
> student.doHomework("数学");
> ```
> 
> 反射：
> 
> 一开始并不知道要初始化的类对象是什么，自然也就无法用new来创建对象了，这里就需要**Class对象**出场了。

## Class对象

**Class就是用来描述 Java 类型元数据的类（描述类的类）**，每个被加载进 JVM 的类，在运行期通常对应唯一一份 `Class` 对象。

**Class 类的对象作用**是运行时提供或获得某个对象的类型信息。

写代码时如果不知道目标类具体是哪个就无法直接new，但如果在运行时拿到了目标类的Class对象，就可以顺着它拿到构造器，字段，方法，从而在运行时完成实例化，改属性或调用方法。

反射其实就是操作 `Class`。

## Java反射组成相关的类

* java.lang.Class：类对象

* java.lang.reflect.Constructor：类的构造器对象

* java.lang.reflect.Field：类的属性对象

* java.lang.reflect.Method：类的方法对象

整个工作流其实就是：
先拿 `Class`（找类） → 再从 `Class` 里抽出 `Constructor` / `Field` / `Method`（找构造器/属性/方法） → 最后去实例化、改属性或调方法。

注：

1. `Class` 在 `java.lang` 包下：总入口，Java 默认自动导入，不用手动写 `import`。

2. `Constructor`、`Field`、`Method` 在 `java.lang.reflect` 包下：它们是具体的反射操作对象，写代码时通常需要 `import java.lang.reflect.*;`（或分别导入）。

---

# 二、实现Java反射

四大重要方法：

* **`forName`**（获取类）：根据类名字符串（比如 `"java.lang.Runtime"` 或 `"src.Person"`）在运行时拿到对应的 `Class` 对象。

* **`newInstance`**（实例化类对象）：拿到 `Class` 后，在运行时造出一个该类的实例对象。

* **`getMethod`**（获取函数）：从这个类里把想要调用的方法挑出来（拿到 `Method` 对象）。

* **`invoke`**（执行函数）：执行挑出来的方法（涉及危险方法，比如命令执行/弹 shell的执行）。

## 2.1 获取Class对象

`Class`类的构造方法是private私有的，所以外部代码不可以直接new一个Class对象。

获取 `Class` 对象一般有三种方法：

1. **实例对象的.getClass()**：
   如果上下⽂中存在某个类的对象实例 `test`，可以通过 `test.getClass` 来获取这个类的`Class`对象。
   
   ```java
   Test test = new Test();
   Class c = test.getClass();
   ```

2. **类的.class属性**：
   如果写代码时就已经明确知道是哪个类，只是想获取到它的 `java.lang.Class` 对象，那么就直接拿它的 `class` 属性即可。这个⽅法其实不属于反射。
   
   ```java
   Class c = Test.class;
   ```

3. **Class.forName(全限定类名)**：
   如果知道某个类的名字（全限定类名=包名 + 类名），想获取到这个类的`Class`，就可以使⽤ `forName` 来获取。
   **反序列化/反射利用里最常用**，因为类名可以来自变量或外部输入，运行时才去找类。
   
   ```java
   Class c = Class.forName("java.net.URL")
   ```

> 我本来以为“拿到 `Class` 对象，里面就啥都有了，直接调用就行了“，但其实不是的，`Class` 对象只是“目录/索引”，它本身不是可以直接当普通对象调业务方法的“成品”，也不是拿到 `Class` 就自动把里面的东西拎出来执行了；还得通过对应的 API 把“字段（`Field`）”、“方法（`Method`）”或“构造器（`Constructor`）”抽出来，再分别去改值、调用或造实例。
> 
> 
> 
> 补：对于 `Class.forName()` 方法，有两个重载方法
> 
> ```java
> Class.forName(String className)
> Class.forName(String name, boolean initialize, ClassLoader loader)
> ```
> 
> * `name`：全限定类名（如 `java.lang.Runtime`）。
> 
> * `initialize`：是否进行类初始化（即**是否执行该类的 `static {}` 静态代码块**）。单参数 `forName` 默认为 `true`，因此在安全利用中，仅触发 `Class.forName` 就可以直接执行恶意类的静态代码块（把恶意代码放 `static {}` 里）。
> 
> * `loader`：类加载器，决定从哪里加载该类（默认使用当前类的加载器）。

## 2.2 获取成员变量Field

获取成员变量Field位于 `java.lang.reflect.Field` 包中

```java
Field[] getFields() //获取所有 public 修饰的成员变量（含父类可访问的）

Field[] getDeclaredFields() //获取本类声明的全部成员变量，不考虑修饰符（含 private）

Field getField(String name) //获取指定名称的 public 修饰的成员变量（含父类可访问的）

Field getDeclaredField(String name) //获取指定的成员变量（本类声明的全部都可以）
```

分析实例：

User.java

```java
package com.study.serialize;

public class User {
    public String role = "guest";
    private int age = 18;

    public void show() {
        System.out.println("role=" + role + ", age=" + age);
    }
}
```

学习的时候遇到一个理解误区：就比如例子里的`User`的定义里是存在`private int age = 18;`这种的，这其实只是“以后造出来的每个 `User` 实例，默认把它的 `age` 初始化成 `18`”的模板规则，并不在 `Class` 里存值 `18`（除非它是 `static` 静态变量）。



关于例子里`getDeclaredFields()`拿到的`Field[]` 数组：

* `fields[0]` → 代表 `role` 这个字段的 `Field` 对象（卡片上写着：名字 `role`、类型 `String`、修饰符 `public`……）。

* `fields[1]` → 代表 `age` 这个字段的 `Field` 对象（卡片上写着：名字 `age`、类型 `int`、修饰符 `private`……）。

**`Field` 是什么**：`java.lang.reflect.Field` 类的对象，代表“某一个字段的描述信息”，不是字段里存的那个具体值。用的话记得`import java.lang.reflect.Field`。

## 2.3 获取成员方法 Method

```java
//第一个参数获取该方法的名字，第二个参数获取标识该方法的参数类型
Method getMethod(String name, 类<?>... parameterTypes) //返回该类所声明的public方法

Method getDeclaredMethod(String name, 类<?>... parameterTypes) //返回该类所声明的所有方法

Method[] getMethods() //获取所有的public方法，包括类自身声明的public方法，父类中的public方法、实现的接口方法
//实例：study(String s)
//Method methode3 = c1.getMethod("study", String.class)

Method[] getDeclaredMethods() // 获取该类中的所有方法
```

## 2.4 获取构造函数 Constructor

```java
Constructor<?>[] getConstructors() //只返回public构造函数

Constructor<?>[] getDeclaredConstructors() //返回所有构造函数

Constructor<> getConstructor(类<?>... parameterTypes) //匹配和参数配型相符的public构造函数

Constructor<> getDeclaredConstructor(类<?>... parameterTypes) //匹配和参数配型相符的构造函数
```

## 2.5 实例化对象与函数执行

反射后，用 `newInstance()` 方法实例化对象

```java
Class c = Class.forName("类的名称"); // 创建Class对象
Object m1 =  c.newInstance(); // 创建类对象
```



`invoke`方法，invoke 方法位于 **java.lang.reflect.Method** 类中，用于执行某个的对象的目标方法，一般会和 getMethod 方法配合进行调用。

```java
public Object invoke(Object obj, Object... args)
```

* **第一个参数 `obj`**：
  
  * 调用**普通方法**时：必须传该类的**实例对象**（比如 `user`、`runtime`）。
  
  * 调用**静态方法**时：直接传 **`null`**（JVM 会忽略该参数，传类对象或任意对象虽不报错但没必要）。

* **第二个参数 `args`**：传给目标方法的实际参数（无参方法则不写）

实例：
Person.java

```java
private String sleep(int age) {
    System.out.println("睡眠中..." + age);
    return "sleep";
}
```

ReflectionTest04.java

```java
package com.study.serialize;

import java.lang.reflect.Method;

public class ReflectionTest04 {
    public static void main(String[] args) throws Exception{
        Class c1 = Class.forName("com.study.serialize.Person");
        Object m = c1.newInstance();
        Method method = c1.getDeclaredMethod("sleep",int.class);
        method.setAccessible(true); //私有方法必须放开权限，否则 invoke 会报 IllegalAccessException
        Object result = method.invoke(m, 18);
        System.out.println("返回值: " + result);
    }
}
```

![3419c21b-5ded-4ac4-b7a6-991900d396a6](file:///C:/Users/30352/Pictures/Typedown/3419c21b-5ded-4ac4-b7a6-991900d396a6.png)

> **设置 setAccessible(true)**：
> 
> 在一般情况下，我们使用反射机制不能对类的私有 `private` 字段进行操作，绕过私有权限的访问。  
> 但一些特殊场景，比如进行序列化操作的时候，需要去访问这些受限的私有字段（`Field`）、私有方法（`Method`）还是私有构造方法（`Constructor`），这时可以通过调用 `AccessibleObject` 上的 `setAccessible()` 方法来允许访问。

---

# 三、Java 命令执行的三种方式

反序列化当中我们需要入口类，需要链子，还需要一个**命令执行**的方法。

## 3.1 Runtime 类

`java.lang.Runtime` 是 **JVM 和底层操作系统之间的桥梁**。每个正在运行的 Java 程序，都会且只会拥有一个 `Runtime` 实例，用来和系统环境打交道（比如查看内存、退出 JVM，以及安全研究里最关心的——**执行系统命令**）。

- **特点**：
  
  - 单例模式，构造方法私有（`private Runtime() {}`），不能直接 `new`。
  
  - 但是**提供了静态入口**（`public static Runtime getRuntime()`），可以通过类名Runtime.getRuntime()直接拿到实例用。
    ![ab64c445-91b3-4820-bdfc-38d26904e54a](file:///C:/Users/30352/Pictures/Typedown/ab64c445-91b3-4820-bdfc-38d26904e54a.png)
    ![43dd3f21-d8d3-4b5b-9a82-55e4584ccc79](file:///C:/Users/30352/Pictures/Typedown/43dd3f21-d8d3-4b5b-9a82-55e4584ccc79.png)
  
  - **未实现 `Serializable` 接口**。

```java
package CommandExec;

import java.io.ByteArrayOutputStream;
import java.io.InputStream;
import java.lang.reflect.Method;

public class Runtimetest {
    public static void main(String[] args) throws Exception {
        System.out.println("=== 正射结果 ===");
        normalExec();

        System.out.println("=== 反射结果 ===");
        reflectExec();
    }
    //正射（普通写法）:
    //单个程序，直接传字符串即可：Runtime.getRuntime().exec("calc");
    //命令里带了>（重定向）、|（管道）、&&（拼接），Java看不懂，需要显示叫出cmd.exe，需要传String[]数组:
    //Runtime.getRuntime().exec(new String[]{"cmd.exe","/c","whoami > test.txt"});
    public static void normalExec() throws Exception {
        // 1. 跑命令，拿到子进程对象 p
        Process p1 = Runtime.getRuntime().exec("whoami");

        // 2. 把子进程吐出来的结果读出来打印
        InputStream in = p1.getInputStream(); //InputStream：变量的类型（字节输入流）
        byte[] cache = new byte[1024]; //byte[]：声明一个“字节数组”类型，Java 的数组创建时必须定死长度
        ByteArrayOutputStream out = new ByteArrayOutputStream(); //ByteArrayOutputStream：内存字节输出流，cache的长度固定，部分命令的输出一个cache装不下，而 out 底层是个会自动扩容的字节数组，用来把每次读到的数据全拼接攒在一起。
        int len;
        while ((len = in.read(cache)) != -1) {
            out.write(cache, 0, len);
        }
        System.out.println(out.toString());
    }

    //反射：
    //在反序列化里没法直接写 Runtime.getRuntime().exec(...)，因为反序列化传给服务器的是“数据（对象的属性值）”，不是“代码”。
    //具体而言就是我们发给目标服务器的 Payload 是一串二进制字节流，里面只记录了“这是什么对象、它的某个字段里存了什么值”（比如 name = "calc"）。
    //我们没法往这串字节流里塞一段自己写的 Java 代码让服务器去运行。
    //服务器在反序列化时，只能执行它自己原本就写好的代码（JDK 自带的类，或者项目引入的第三方库里的类）。
    //再加上 Runtime 本身没实现 Serializable 接口，连提前造好一个 Runtime 对象塞进去都做不到，只能塞 Runtime.class 过去让服务器靠反射现拿。
    //所以我们的思路是“借刀杀人”，去服务器现有的库里找那些本身就写了反射代码（getMethod、invoke）的类：
    //Class.forName 找类 → getMethod("getRuntime") + invoke(null) 拿实例 → getMethod("exec", ...) + invoke(实例, 参数) 执行。
    public static void reflectExec() throws Exception{
        Class<?> c = Class.forName("java.lang.Runtime");
        Method getRuntimeMethod =c.getMethod("getRuntime");
        Object runtime =getRuntimeMethod.invoke(null);
        Method m =c.getMethod("exec",String.class);

        Process p2 =(Process) m.invoke(runtime,"whoami"); //m.invoke(...) 的返回值类型固定是 Object，Java 编译器在编译阶段不知道它里面装的其实是 Process，必须强转一下
        //接下来就一样了
        InputStream in = p2.getInputStream();
        byte[] cache = new byte[1024];
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        int len;
        while ((len = in.read(cache)) != -1) {
            out.write(cache, 0, len);
        }
        System.out.println(out.toString());
    }
}
```

![b714def0-60dd-49ed-a169-0bd5ab74ac72](file:///C:/Users/30352/Pictures/Typedown/b714def0-60dd-49ed-a169-0bd5ab74ac72.png)

## 3.2 ProcessBuilder

**`Runtime.exec()` 并不是直接调用操作系统底层来执行命令的，它的底层其实是一条调用链：**

`Runtime.exec()` ──> `ProcessBuilder.start()` ──> `ProcessImpl.start()`（真正调用系统底层接口）

`ProcessBuilder.start()`作为`Runtime.exec()` 的底层实现，常用于在 `Runtime` 被黑名单/WAF 拦截时作为替代方案。



ProcessBuilder类：

- **特点**：
  
  - 构造方法是 `public` 的，可以直接 `new` 实例化（不是单例）。
  
  - 常用两种构造：
    
    - `ProcessBuilder(List<String> command)` ：
      接收一个装满字符串的列表
      ![231116fb-ea92-4ac4-85e8-77183f69621e](file:///C:/Users/30352/Pictures/Typedown/231116fb-ea92-4ac4-85e8-77183f69621e.png)
    
    - `ProcessBuilder(String...)`：
      `String...`（可变参数）意思是调用时可以随便传 N 个字符串（比如 `new ProcessBuilder("cmd.exe", "/c", "whoami")`）。Java 编译器在底层会把 `String...` 直接编译成 **`String[]` 数组**
      ![c855f892-5181-4d4b-8396-c546fa686996](file:///C:/Users/30352/Pictures/Typedown/c855f892-5181-4d4b-8396-c546fa686996.png)

与上面的Runtime的代码比较，只是换了一种命令执行的方式，将内容读取出来的语句不变。

```java
// 正射
Process p = new ProcessBuilder("calc").start();
Process p = new ProcessBuilder("cmd.exe", "/c", "whoami > 1.txt").start();

// 3反射
Class<?> c = Class.forName("java.lang.ProcessBuilder");
// 第 1 步：找构造器
// 注意：这里是数组String[].class，不要写成String.class
Constructor<?> con = c.getConstructor(String[].class);

// 第 2 步：用构造器造对象
// 注意：newInstance()的底层是public T newInstance(Object... initargs)，是个可变参数（Object...），可以接收任意多个参数。
//需要加上(Object) 强转，不然Java 会把数组自动拆包，以为传的是 1 个 String 参数（"calc"），而不是 1 个 String[] 数组。
Object pb = con.newInstance((Object) new String[]{"whoami"});

Process p2 = (Process)c.getMethod("start").invoke(pb);
//后面的打印的部分和Runtime一样
```

## 3.3 ProcessImpl

`ProcessImpl` 是更为底层的实现，`Runtime` 和 `ProcessBuilder` 执行命令实际上也是调用了 `ProcessImpl` 这个类。



 ProcessImpl类：

特点：

- 不能直接调用（**构造方法私有**），但是可以通过反射来间接调用 `ProcessImpl` 来达到执行命令的目的。
  
  ![39974ecb-a584-474a-a037-e0580424c346](file:///C:/Users/30352/Pictures/Typedown/39974ecb-a584-474a-a037-e0580424c346.png)

- 用来执行命令的静态方法 `start(...)` 也是**包级私有**（没有 `public` 修饰），所以必须用 **`getDeclaredMethod`** 找它，并且加上 **`setAccessible(true)`** 放行。
  
  同时由于是静态方法（static），所以直接 `invoke(null, ...)` 就能调
  
  ![1ae80427-89eb-4a6f-ae8d-216677ae9517](file:///C:/Users/30352/Pictures/Typedown/1ae80427-89eb-4a6f-ae8d-216677ae9517.png)
  
  参数比较多：
  
  | **序号** | **参数名**               | **找方法时传的类型 (getDeclaredMethod)**  | **执行时传的值 (invoke)**      | **作用**                      |
  | ------ | --------------------- | --------------------------------- | ------------------------ | --------------------------- |
  | 1      | `cmdarray`            | `String[].class`                  | `new String[]{"whoami"}` | 要执行的命令数组                    |
  | 2      | `environment`         | `Map.class`                       | `null`                   | 环境变量（传 `null` 用系统默认的）       |
  | 3      | `dir`                 | `String.class`                    | `null`                   | 工作目录（传 `null` 或`"."`表示当前目录） |
  | 4      | `redirects`           | `ProcessBuilder.Redirect[].class` | `null`                   | 重定向配置（传 `null` 默认管道输出）      |
  | 5      | `redirectErrorStream` | `boolean.class`                   | `false`                  | 是否合并错误流                     |

```java
//start(...)是包级私有，不存在正射，要通过反射
Class c3 = Class.forName("java.lang.ProcessImpl"); 
Method method = c3.getDeclaredMethod("start", String[].class, Map.class, String.class, ProcessBuilder.Redirect[].class, boolean.class); 
method.setAccessible(true);  
String[] cmds = new String[]{"whoami"};
Process e = (Process) method.invoke(null, cmds, null, ".", null, true);
//后面打印一样   
```

---

# 四、Java 反射修改 static final 修饰的字段

## 4.1 private && static

平时改一个普通的 `private` 字段，只要 `setAccessible(true)` 再 `set()` 就完事了，`static`也是。

```java
User u = new User(); // 此时 u.age 是 18

Field f = u.getClass().getDeclaredField("age"); //拿到 age 的 Field 描述卡片
f.setAccessible(true);  // 它是 private 的，先破门放行
f.set(u, 99);  //用set()把 u 这个对象的 age 强行改成 99！

// 如果是 static 静态字段，第一个参数对象直接传 null：f.set(null, 99);
```

## 4.2 final

> final：
> 
> - 修饰变量：一旦赋值，就**不能再重新赋值**，相当于变成了常量。
> 
> - 修饰方法：这个方法**不能被子类重写**。
> 
> - 修饰类：这个类**不能被继承**，最典型的例子就是 Java 的 `String` 类。

`final` 字段能否修改，有且取决于字段是直接赋值还是间接赋值（编译时赋值和运行时赋值的区别）。

**直接赋值**是指在创建字段时就对字段进行赋值，并且值的类型为 JAVA 的 8 种基础数据类型或者 String 类型，而且值必须是**编译期常量表达式**（比如 `"male"`、`18`、`20 - 2` 这种一眼就能算出来的字面量，不能包含 `new`、方法调用或构造器赋值，也不能是经过逻辑判断产生的）。

其他情况均为间接赋值。

```java
//直接赋值，实例：
public final int age = 20-2; 
//间接赋值，实例：
//1.通过 new 创建的对象
private final StringBuilder sex = new StringBuilder("male"); 
//2.经过逻辑判断
public final int age = (null!=null?18:18);  
//3.在构造方法里赋值
private final String name;  
public InDirectPerson(){  
    name = "Maple";  
}  //等真正 new InDirectPerson() 调用构造方法时再赋值
```

**直接赋值由于Java 编译器在编译时就会直接把变量替换成定值，所以就算反射能把内存里的值改掉，正常调用（如 `printInfo()`）读出来的依然是旧值（改了也白改）。但间接赋值可以**

## 4.3 static + final

对于`static final`静态常量，光靠 `setAccessible(true)` 去 `set()` 依然会直接报错。

StaticFinalPerson.java：

```java
public class StaticFinalPerson {  
    static final StringBuilder name = new StringBuilder("maple");  //前提：是间接赋值
  
    public void printInfo() {  
        System.out.println(name);  
  
    }  
}
```

StaticFinalReflect.java:

```java
import java.lang.reflect.Field;
import java.lang.reflect.Modifier;

public class StaticFinalReflect {
    public static void main(String[] args) throws Exception {
        // 第 1 步：拿到要改的目标字段（name）
        Class<?> c = StaticFinalPerson.class;
        Field nameField = c.getDeclaredField("name");
        nameField.setAccessible(true);

        // 第 2 步：套娃反射，撕掉 nameField 身上的 final 标签
        // 去 Field 类自己里面，找到记录修饰符的隐藏属性 "modifiers"
        Field modifiersField = Field.class.getDeclaredField("modifiers");
        modifiersField.setAccessible(true);

        // 算出“去掉 final 之后”的新修饰符值
        int oldModifiers = nameField.getModifiers();       // 原来是 static + final
        int newModifiers = oldModifiers & ~Modifier.FINAL; // 只把 final 抹掉，保留 static

        // 把新的修饰符写回 nameField 身上（骗过 JVM）
        modifiersField.setInt(nameField, newModifiers);

        // 第 3 步：正式改值
        // 因为 name 是 static 静态字段，第一个参数传 null 就行（传 person 也能跑）
        nameField.set(null, new StringBuilder("G7"));
    }
}
```

注：JDK 12+ 已禁止通过反射修改 Field.modifiers
