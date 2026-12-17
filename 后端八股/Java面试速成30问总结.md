# Java 面试 7 天速成（第 1–30 问）总结

> 对应视频：BV1GKYE6oEaP 第 01–30 分 P，按讲解顺序整理。每题先给结论，再给面试展开要点。

## 目录

- **Java 基础**：01 面向对象 · 02 JDK/JRE/JVM · 03 == 和 equals · 04 final · 05 String/StringBuffer/StringBuilder · 06 重载和重写 · 07 接口和抽象类
- **集合**：08 List 和 Set · 09 hashCode 和 equals · 10 ArrayList 和 LinkedList · 11 HashMap 和 HashTable · 12 ConcurrentHashMap
- **JVM / Spring**：13 如何实现 IOC 容器 · 14 什么是字节码 · 15 Java 类加载器 · 16 双亲委派模型 · 17 异常体系 · 18 GC 如何判断对象可回收
- **并发**：19 线程生命周期及状态 · 20 sleep/wait/join/yield · 21 对线程安全的理解 · 22 Thread 和 Runnable · 23 守护线程 · 24 ThreadLocal 原理及使用场景 · 25 ThreadLocal 内存泄漏 · 26 并发/并行/串行 · 27 并发三大特性 · 28 为什么用线程池及参数 · 29 线程池处理流程 · 30 阻塞队列的作用及为什么先入队列

---

## 一、Java 基础

### 01. 什么是面向对象？和面向过程有什么区别？

**一句话：** 面向过程关注“怎么做”（步骤），面向对象关注“谁来做”（对象及其职责）。

- 两者是解决问题的两种不同角度：
  - **面向过程**：注重事情的每一个步骤及顺序，把任务拆成一串函数调用，比较直接、高效。
  - **面向对象**：注重事情有哪些参与者（对象），以及每个对象需要做什么，更易于**复用、扩展和维护**。
- 经典例子——洗衣机洗衣服：
  - 面向过程：打开洗衣机 → 放衣服 → 放洗衣粉 → 清洗 → 烘干，按步骤逐个实现。
  - 面向对象：拆出“人”和“洗衣机”两个对象。人负责打开洗衣机、放衣服、放洗衣粉；洗衣机负责清洗、烘干，各自封装自己的行为。
- 面向对象的三大特性：
  - **封装**：隐藏内部实现细节，只暴露必要接口，提高安全性和可维护性。
  - **继承**：子类复用父类的属性和方法，并在其基础上扩展，提高代码复用性。
  - **多态**：同一父类引用指向不同子类对象，运行时表现出不同行为，提高扩展性（父类引用指向子类对象、方法重写、向上转型）。

### 02. JDK、JRE、JVM 的区别和联系？

**一句话：** 包含关系——JDK ⊃ JRE ⊃ JVM。

| 名称 | 全称 | 含义 | 包含内容 |
|---|---|---|---|
| JDK | Java Development Kit | Java 开发工具包，面向开发人员 | JRE + 编译器等开发工具（javac、javadoc、jdb、jconsole 等） |
| JRE | Java Runtime Environment | Java 运行时环境，面向运行程序的用户 | JVM + Java 核心类库（如 java.lang、java.util、IO 等） |
| JVM | Java Virtual Machine | Java 虚拟机，Java 程序运行的核心，负责把字节码翻译成机器码执行 | 类加载器、运行时数据区、执行引擎等 |

- 关系：JDK 包含 JRE，JRE 包含 JVM。只装 JRE 可以运行 Java 程序但不能编译；装 JDK 才能开发。
- JVM 是跨平台的关键：Windows、Linux 等不同平台的 JVM 对外提供统一接口，编译程序面向 JVM 即可，所以同一份 `.class`/`.jar` 可以在不同平台运行。
- 补充：JVM 本身不是跨平台的，不同操作系统有对应版本的 JVM；被 JVM 执行的字节码才是跨平台的。

### 03. `==` 和 `equals` 的区别？

**一句话：** `==` 比的是“值/地址”，`equals` 默认也是比地址，但常被重写为比内容（如 String）。

- `==`：比较栈中变量的值。
  - 基本数据类型：比较的是变量的**数值**。
  - 引用类型：比较的是堆中对象的**内存地址**（是否指向同一个对象）。
- `equals()`：是 Object 中定义的方法，**默认实现就是 `==`**，比较对象地址；通常会重写。
- String 重写了 equals：先判断 `this == anObject`，再判断 `anObject instanceof String`，强转后**逐字符比较内容**，所以比较的是两个字符串内容。
- 经典例子：

```java
String str1 = "Hello";            // 指向字符串常量池中的对象
String str2 = new String("Hello"); // 指向堆中新对象
String str3 = str2;                // 引用传递，和 str2 指向同一个对象

System.out.println(str1 == str2);        // false
System.out.println(str1 == str3);        // false
System.out.println(str2 == str3);        // true
System.out.println(str1.equals(str2));   // true
System.out.println(str1.equals(str3));   // true
System.out.println(str2.equals(str3));   // true
```

> 结论：判断两个对象“是不是同一个”用 `==`；判断两个对象“内容是否相等”用重写后的 `equals`。

### 04. final 在 Java 中有什么作用？为什么局部内部类和匿名内部类只能访问局部 final 变量？

**一句话：** final 修饰类不可继承、方法不可重写、变量赋值后不可再改；内部类访问局部变量必须 final 是为了保证编译器生成的“副本”与原始局部变量一致。

**（1）final 的用法**

- **修饰类**：类不能被继承（如 String、Integer 等）。
- **修饰方法**：方法不能被子类重写，但可以重载。
- **修饰变量**：变量一旦被赋值就不能再更改。
  - 修饰**类变量（static）**：只能在静态初始化块中赋值，或在声明该类变量时赋值。
  - 修饰**成员变量**：可以在非静态初始化块中赋值、声明该变量时赋值或在构造器中赋值。
  - 修饰**局部变量**：系统不会为局部变量自动初始化，程序员必须先赋值；final 局部变量可以在定义时赋初值，也可以先只声明、后面代码中赋值一次，但不能再做第二次赋值（编译器只检查“是否被多次赋值”）。
- 修饰基本数据类型和引用类型的区别：
  - 基本类型：数值在初始化后不能更改。
  - 引用类型：引用不能再指向另一个对象，但对象内部的内容可以修改。

```java
final int[] iArr = {1, 2, 3, 4};
iArr[2] = -3;   // 合法，修改的是数组元素内容
// iArr = null; // 非法，不能重新指向别的数组

final Person p = new Person(25);
p.setAge(24);   // 合法，修改对象属性
// p = new Person(30); // 非法，不能重新指向新对象
```

**（2）为什么局部内部类/匿名内部类只能访问局部 final 变量**

- 内部类和外部类处于同一级别；内部类对象不会因为所在方法执行结束就销毁（只要还有引用）。
- 方法结束时局部变量会被销毁，但内部类对象可能还活着，于是出现“内部类访问一个不存在的变量”的矛盾。
- 解决方式：编译器把局部变量**复制一份**作为内部类的成员变量，延长它的生命周期，内部类实际访问的是这个副本。
- 复制后必须保证副本和原局部变量一致：如果内部类能改副本、方法里又能改原变量，两边就对不上；所以把它设为 final，初始化后不允许再修改，保证一致性（本质上是一种妥协）。
- 编译后外部类与内部类会生成两个 `.class` 文件，内部类通过构造器参数接收捕获的变量副本。

### 05. String、StringBuffer、StringBuilder 有什么区别？

**一句话：** String 不可变；StringBuffer 可变且线程安全；StringBuilder 可变、线程不安全但性能最好。

| 对比项 | String | StringBuffer | StringBuilder |
|---|---|---|---|
| 可变性 | 不可变（final 类，内部保存数据的数组为 final，且不对外暴露修改方法） | 可变 | 可变 |
| 线程安全 | 线程安全（不可变天然安全） | 线程安全，多数方法加 synchronized | 线程不安全 |
| 性能 | 频繁拼接会产生大量中间对象，性能差 | 比 StringBuilder 慢（有加锁开销） | 最快 |
| 适用场景 | 内容基本不变、少量拼接、作为类字段/常量/集合 key | 多线程环境下频繁拼接字符串 | 单线程下频繁拼接字符串 |

- String 不可变的好处：可共享（常量池）、可安全用于 HashMap key、hashCode 可缓存、多线程天然安全。
- String 拼接在编译期可优化：`"a" + "b"` 会直接合并为常量 `"ab"`；但循环中拼接会反复创建对象，应改用 StringBuilder/StringBuffer。
- StringBuffer 的 `append` 等方法带 `synchronized`，所以线程安全；StringBuilder 是 JDK 5 引入的无锁版本，单线程首选。
- StringBuilder 常用方法：append、reverse、delete、insert、substring 等。

### 06. 重载（Overload）和重写（Override）的区别？

**一句话：** 重载是同一类中“方法名相同、参数列表不同”，编译期绑定；重写是子类对父类同签名方法重新实现，运行期绑定（多态）。

| 对比项 | 重载 Overload | 重写 Override |
|---|---|---|
| 发生位置 | 同一个类中（也可跨父子类） | 子类与父类之间 |
| 方法名 | 相同 | 相同 |
| 参数列表 | 必须不同（参数个数、类型或顺序不同） | 必须完全相同 |
| 返回值 | 无要求（不能只靠返回值不同来区分重载） | 返回值类型可相同或更小（协变返回类型） |
| 访问修饰符 | 无要求 | 访问权限不能比父类更严格（public > protected > 默认 > private） |
| 抛出异常 | 无要求 | 不能抛出比父类更宽泛的受检异常 |
| 绑定时机 | 编译期（静态分派） | 运行期（动态分派，多态） |
| 限制 | 构造器、静态方法也可以重载 | static、final、private 方法不能被重写 |

- 重载规则：方法名相同，参数列表不同（个数、数据类型、类型顺序）；与返回值类型、访问修饰符、异常声明无关。
- 重写规则：方法名和参数列表必须相同；访问权限不能缩小；返回值协变；异常不能扩大；static 方法属于类而非对象，不存在重写（可隐藏）；final 方法不能重写；private 方法子类不可见，不能重写。
- 多态体现：父类引用指向子类对象，调用被重写的方法时执行子类实现。

### 07. 接口和抽象类有什么区别？如何选择？

**一句话：** 抽象类抽象“本质（is-a）”，接口抽象“行为（like-a）”；一个类只能继承一个抽象类，但可以实现多个接口。

| 对比项 | 抽象类 | 接口 |
|---|---|---|
| 本质关系 | 对类本质的抽象，表达 **is-a**（例如：Bird is an Animal，鸟是动物） | 对行为的抽象，表达 **like-a**（例如：Bird like a Aircraft，像飞行器一样能飞，但本质不是飞行器） |
| 核心 | 包含并实现子类的通用特性，把差异化特性抽象出来交给子类实现 | 核心是定义行为，即实现类可以做什么，不关心实现主体是谁、如何实现 |
| 成员变量 | 可以有普通变量、static 变量 | 默认 public static final 常量（JDK8 前） |
| 方法 | 可以有普通方法、抽象方法 | JDK8 前只有抽象方法；JDK8 增加 default/static 方法，JDK9 增加 private 方法 |
| 构造器 | 有构造器，供子类 `super()` 初始化 | 没有构造器 |
| 继承/实现 | 一个类只能 extends 一个抽象类（单继承） | 一个类可实现多个接口 |
| 修饰符 | 可有 public/private/protected | 成员默认 public |
| 设计代价 | 较高：要继承父类的所有共性，且单继承 | 较低、灵活，只描述动作，可多实现，设计阶段降低难度 |

- **使用场景**：关注一个事物的本质时用抽象类；关注一个操作/能力时用接口。
- 抽象类不允许实例化：因为其中可能包含未实现的抽象部分，实例化后调用到抽象方法无法执行；抽象类本身也是为了让子类实现差异化部分、复用共性部分。
- 抽象类的功能要比接口丰富，但接口在功能上虽弱化，却可以多实现，设计更灵活。

---

## 二、集合

### 08. List 和 Set 的区别？

**一句话：** List 有序、可重复、支持下标访问；Set 不保证顺序、不可重复、最多存一个 null。

| 对比项 | List | Set |
|---|---|---|
| 顺序 | 有序，按元素插入的顺序保存 | 无序（HashSet 不保证顺序；LinkedHashSet 保持插入顺序，TreeSet 按比较器排序） |
| 重复 | 允许重复元素 | 不可重复，元素唯一 |
| null | 允许多个 null 元素 | 最多允许一个 null 元素 |
| 下标访问 | 可用 `get(index)` 获取指定位置元素 | 不支持下标，只能用迭代器遍历 |
| 遍历方式 | Iterator、for-each、get 索引 | Iterator、for-each（Collectors 等） |
| 常见实现 | ArrayList、LinkedList、Vector | HashSet、LinkedHashSet、TreeSet |

- List 特点：元素有序、可重复、允许空值，可使用迭代器取出所有元素逐一操作，也可用 `get(int index)`。
- Set 特点：元素不可重复（判断重复依赖 hashCode/equals），取元素使用 Iterator 遍历。
- 选择：需要索引和重复元素用 List（多数用 ArrayList）；需要去重和集合运算用 Set（HashSet 性能好，LinkedHashSet 保留插入顺序，TreeSet 需要排序）。

### 09. hashCode 和 equals 的关系？

**一句话：** equals 判断相等，hashCode 决定哈希桶位置；equals 相等则 hashCode 必须相等，hashCode 相等不一定 equals。

- Object 默认的 equals 用 `==` 比较地址；hashCode 默认根据对象地址生成（native 方法）。
- 两条通用约定：
  1. 两个对象 `equals` 返回 true，则它们的 `hashCode` 必须相同（相等对象必须映射到同一个哈希桶）。
  2. 两个对象 `hashCode` 相同，`equals` 不一定返回 true（哈希冲突，不同对象可能落在同一桶）。
- 为什么重写 equals 必须重写 hashCode：以 HashMap/HashSet 为例，存取时先经过哈希计算定位桶，再用 equals 比较；如果只重写 equals 不重写 hashCode，两个“相等”的对象 hashCode 不同，会落到不同桶，导致 HashSet 去重失效、HashMap 无法取出已存的 key。
- 执行流程：先比较哈希值（定位桶，性能高），哈希值相同再用 equals 比较内容；哈希冲突时用链表/红黑树处理。
- 补充：String、Integer 等已经重写 equals 和 hashCode；自定义对象作为 Map key 或 Set 元素时要同时重写，推荐使用 IDE 生成或 Objects.equals/Objects.hash。

### 10. ArrayList 和 LinkedList 的区别？

**一句话：** ArrayList 底层是连续内存的动态数组，随机访问快；LinkedList 底层是链表，头尾插入删除快、随机访问慢。

| 对比项 | ArrayList | LinkedList |
|---|---|---|
| 底层结构 | 动态数组，连续内存空间 | 双向链表，节点分散在内存中，每个节点保存前驱和后继 |
| 随机访问 | 快，通过下标 O(1) | 慢，需从头或尾遍历，O(n) |
| 插入/删除（中间） | 慢，需要移动后续元素（System.arraycopy） | 快（已知位置时改指针），但查找位置仍需 O(n) |
| 头尾插入 | 尾部插入均摊 O(1)，扩容时拷贝数据 | 头尾插入 O(1) |
| 内存占用 | 有预留容量，可能有空间浪费；但结构简单 | 每个节点额外存 prev/next 指针，节点对象开销大，易产生内存碎片 |
| 扩容 | 首次添加时初始容量 10，不足时扩容为原来的 1.5 倍（oldCapacity + (oldCapacity >> 1)） | 无需扩容 |
| 缓存友好 | 连续内存，CPU 缓存局部性好，遍历快 | 节点分散，缓存命中差 |
| 线程安全 | 都不安全（Vector 线程安全但过时） | 不安全 |

- ArrayList 实现：内部 `Object[] elementData`，`size` 记录元素个数；扩容使用 `Arrays.copyOf`；支持随机访问 `get(i)`。
- LinkedList 实现：实现了 List 和 Deque，可当队列、栈使用；`Node { prev, item, next }`。
- 遍历建议：LinkedList 用 for 循环 `get(i)` 很慢，应使用 for-each/迭代器；ArrayList 用 for 循环和迭代器都很快。
- 选择：查询多、按索引访问多用 ArrayList；频繁在头部/中间增删（且操作已定位）或有队列/双端操作需求可用 LinkedList；线程安全场景用 CopyOnWriteArrayList 或加锁。

### 11. HashMap 和 HashTable 的区别？HashMap 底层原理？

**一句话：** HashMap 非线程安全、允许 null 键值；Hashtable 线程安全（全表加锁）、不允许 null；JDK8 的 HashMap 是数组+链表+红黑树。

**（1）HashMap vs Hashtable**

| 对比项 | HashMap | Hashtable |
|---|---|---|
| 线程安全 | 不安全，多线程需 ConcurrentHashMap 或 Collections.synchronizedMap | 线程安全，方法基本都加 synchronized，锁整个表，并发性能差 |
| 允许 null | 允许一个 null 键，多个 null 值 | 键和值都不允许 null，放入 null 抛 NullPointerException |
| 继承关系 | 继承 AbstractMap（JDK 1.2 引入，Map 接口框架） | 继承 Dictionary（JDK 1.0 遗留类） |
| 默认容量 | 16 | 11 |
| 扩容方式 | 容量 × 2（保持 2 的幂） | 容量 × 2 + 1 |
| 哈希计算 | `h = key.hashCode()`，再 `h ^ (h >>> 16)` 扰动，降低冲突 | key.hashCode() 直接取模 |
| 定位桶 | `(n - 1) & hash` | `(hash & 0x7FFFFFFF) % tab.length` |
| 遍历 | Iterator，fail-fast | Enumeration，fail-fast |

**（2）HashMap 底层数据结构（JDK8）**

- 数组 + 链表 + 红黑树：`Node<K,V>[] table`，每个桶是 Node（hash、key、value、next）。
- 链表转红黑树：链表长度 ≥ 8 且数组长度 ≥ 64 时转红黑树；若数组长度 < 64，先进行扩容而不是转树。
- 红黑树退化为链表：元素减少到 6 时转回。
- 阈值 `threshold = capacity * loadFactor`，默认负载因子 0.75，默认容量 16；当 size > threshold 时扩容为 2 倍，容量始终保持 2 的幂，便于 `(n-1) & hash` 取模。

**（3）put 流程**

1. 计算 key 的 hash（`hash = (h = key.hashCode()) ^ (h >>> 16)`）。
2. 判断 table 是否为空，为空则初始化（默认容量 16）。
3. 通过 `(n - 1) & hash` 定位桶：
   - 桶为空：直接新建 Node 放入。
   - 桶不为空：先比较首节点——hash 相同且 key 相等（`==` 或 `equals`），命中则准备覆盖 value。
   - 否则判断是链表还是红黑树：红黑树则按树方式插入/查找；链表则向后遍历，找到相同 key 就覆盖，没找到则尾插新节点；插入后若链表长度 ≥ 8，尝试转红黑树（或先扩容）。
4. 找到相同 key：新 value 覆盖旧 value，并返回旧值。
5. 新增节点后 `size` 加一，若 `size > threshold` 则扩容。
6. 扩容（resize）：新建 2 倍容量数组，重新分配节点；JDK8 利用 2 倍容量的特点，节点只需判断原 hash 新增的那一位是 0 还是 1，为 0 留在原位置，为 1 移到 `旧索引 + 旧容量` 的位置，不需要重新计算 hash。

**（4）get 流程**

- 先算 hash 定位桶，桶首节点 key 相等直接返回；否则沿链表遍历，或按红黑树查找；找不到返回 null。

### 12. ConcurrentHashMap 的实现原理？JDK7 和 JDK8 有什么区别？

**一句话：** JDK7 用“Segment 分段锁 + 数组 + 链表”，锁 Segment；JDK8 用“数组 + 链表 + 红黑树 + CAS + synchronized”，只锁桶头节点，锁粒度更细。

**（1）JDK7 实现**

- 数据结构：`ReentrantLock + Segment + HashEntry`。一个 Segment 中包含一个 HashEntry 数组，每个 HashEntry 是链表节点（key、hash、value、next）。
- 锁：Segment 继承 ReentrantLock，采用**分段锁**；操作哪个 Segment 就锁哪个，其他 Segment 不受影响；并发度等于 Segment 个数（默认 16），可通过构造函数指定，数组扩容不会影响其他 Segment。
- 定位：**二次 hash**，第一次 hash 定位到 Segment，第二次 hash 定位到所在链表的头节点。
- get：无需加锁，效率高；value 和 next 用 volatile 修饰，保证可见性。
- size 计算：先不加锁统计，不一致再加锁统计（可略）。

**（2）JDK8 实现**

- 数据结构：`Node 数组 + 链表 + 红黑树`，类似 HashMap；Node 的 `val` 和 `next` 都用 volatile 修饰，保证读写可见性。
- 锁：`synchronized + CAS`。桶为空时用 CAS 插入首节点；桶不为空时用 synchronized 锁住链表的**头节点**，不影响其他桶的读写，锁粒度比 Segment 更细，效率更高。
- 查找、替换、赋值等很多操作使用 CAS 保证原子性。
- 红黑树：当链表长度 ≥ 8 且数组长度 ≥ 64 时转为红黑树，查询降到 O(log n)。
- 数组用 volatile 修饰，保证扩容时读线程能感知到 table 变化。
- 扩容：多线程并发扩容（其他线程可协助迁移），迁移时用 ForwardingNode 标记已迁移桶，扩容期间读操作可被引导到新表/阻塞，写操作会帮忙扩容。
- get 查询：不加锁，流程与 HashMap 类似，遇到 ForwardingNode 会到新表继续查找，遇到红黑树按树查找。

**（3）对比总结**

| 对比项 | JDK7 ConcurrentHashMap | JDK8 ConcurrentHashMap |
|---|---|---|
| 数据结构 | Segment + HashEntry 数组 + 链表 | Node 数组 + 链表 + 红黑树 |
| 锁机制 | ReentrantLock 分段锁 | CAS + synchronized 锁桶头节点 |
| 锁粒度 | Segment（默认 16，一旦初始化并发度固定） | 每个桶（并发度随扩容提高） |
| 查找 | 二次 hash，get 无锁 | hash 定位，get 无锁 |
| 可见性 | key/value 用 volatile | Node 的 val、next 及数组用 volatile |

---

## 三、JVM / Spring

### 13. 如何实现一个 IOC 容器？（Spring IOC）

**一句话：** 配置文件 + 包扫描 → 反射 → 注解 → Map 容器 → 依赖注入。面试说清楚思路即可，不需要真正手写 Spring。

1. **配置文件**：写一个配置文件，指定要扫描的包路径（类似 Spring 的 `@ComponentScan`）。
2. **定义注解**：例如 `@Controller`（控制层）、`@Service`（业务层）、`@Repository`（持久层）、`@Autowired`（依赖注入）、`@Component` 等，也可以定义读取配置的注解。
3. **扫描包路径**：根据配置的包路径，递归获取该包及子包下所有 `.class` 文件，存到集合（Set）中。
4. **反射解析**：反射遍历这些类，判断类上是否有指定注解，筛选出需要交给 IOC 容器管理的类。
5. **实例化并放入容器**：把需要管理的类通过反射实例化，放入一个 Map 中（key 可为类名/Bean 名，value 为实例），这个 Map 就是 IOC 容器。
6. **依赖注入**：遍历容器中的实例，检查其成员变量/构造器/方法上是否有 `@Autowired` 注解，找到对应的实例并通过反射赋值（递归完成依赖注入）。

- 面试边界：能把这四步——**配置包路径 → 扫描类文件 → 反射筛选并实例化 → Map 存储 → 依赖注入**——讲清楚就已经可以；Spring 的 IOC 容器实际非常复杂，还涉及循环依赖、Bean 生命周期、作用域、AOP 等，不熟不要主动往深处讲，避免给自己挖坑。

### 14. 什么是字节码？采用字节码的好处是什么？

**一句话：** 字节码是 Java 源码经 javac 编译后生成、JVM 能理解的 `.class` 文件；它不面向特定操作系统，只面向 JVM，从而实现“一次编译，到处运行”和编译与解释并存的高效执行。

- 定义：Java 虚拟机能够识别的代码，即 `.class` 文件；由 Java 编译器（javac）把 `.java` 源文件编译生成。
- 执行流程：

```
Java 源程序 (.java)
   │ javac 编译
   ▼
字节码 (.class)  ← JVM 能理解，不面向特定处理器/操作系统
   │ JVM 中的解释器逐条翻译
   ▼
特定平台的机器码 → 在 Windows/Linux 等机器上执行
```

- 关键点：
  - 字节码只面向虚拟机，不面向任何特定的处理器和操作系统，与底层机器无关。
  - 不同平台的 JVM 实现相同、对外接口统一；但各平台的**解释器不同**，负责把同一份字节码翻译成对应平台的机器码。
  - Java 既是编译型也是解释型，二者并存：javac 编译生成字节码，JVM 解释器解释执行。
- 好处：
  1. **跨平台/可移植**：一次编译生成的字节码无需重新编译即可运行在多种机器上，由 JVM 做适配。
  2. **效率较高**：传统解释型语言在运行时才逐条解释源码，执行效率低；Java 把“编译”这一步提前到开发阶段完成（javac 编译不占用程序运行时间），运行时只做解释执行，效率比纯解释型语言高。
  3. 字节码还可让其他语言（Scala、Groovy、Kotlin 等）编译后运行在 JVM 上。

### 15. Java 类加载器有哪些？各自的加载路径是什么？

**一句话：** JDK 自带三种类加载器——Bootstrap（启动类加载器）、Extension（扩展类加载器）、App（应用/系统类加载器）；它们之间是“父子关系”通过 parent 属性维护，不是继承关系。

| 类加载器 | 实现/层次 | 加载路径 | 说明 |
|---|---|---|---|
| Bootstrap ClassLoader 启动类加载器 | C/C++ 实现，JVM 的一部分；最顶层 | `%JAVA_HOME%/jre/lib` 目录下的核心类库，如 `rt.jar`、`resources.jar` 等（JDK9+ 为 modules） | 顶级父加载器，没有父加载器；加载 `java.lang.*` 等核心类 |
| Extension ClassLoader 扩展类加载器（JDK9 改为 PlatformClassLoader） | Java 实现（`sun.misc.Launcher$ExtClassLoader`） | `%JAVA_HOME%/jre/lib/ext` 目录下的 jar 包和 class 文件 | 父加载器是 Bootstrap |
| App ClassLoader 应用/系统类加载器 | Java 实现（`sun.misc.Launcher$AppClassLoader`） | classpath 下的类文件和引入的 jar 依赖（程序员自己写的代码和第三方包） | 默认的系统类加载器，`ClassLoader.getSystemClassLoader()` 可获取；父加载器是 Extension |

- **自定义类加载器**：继承 `ClassLoader`，重写 `findClass`/`loadClass` 方法即可；AppClassLoader 是自定义类加载器的父类，若要符合双亲委派，需要把 parent 指定为 AppClassLoader。
- **线程上下文类加载器**：AppClassLoader 同时也是默认的线程上下文类加载器（`Thread.currentThread().getContextClassLoader()`）。它像“贯穿”于三层类加载器之间，每一层都可以访问它，用于解决父加载器需要依赖子加载器加载的类等场景（如 SPI）。
- 注意：类加载器的“父类”不是继承关系，而是在 ClassLoader 内部通过 `parent` 变量指向父加载器。

### 16. 什么是双亲委派模型？它的作用是什么？

**一句话：** 加载类时先向上委派查找缓存，顶层没有再由上往下按加载路径查找；好处是保证安全性、避免类重复加载。

**（1）加载过程（向上委派 + 向下查找）**

- 每个类加载器都有自己的缓存，保存自己加载过的类。
- 当 AppClassLoader（或自定义加载器）收到加载请求时：
  1. **向上委派（查缓存）**：先查自己缓存中有没有；没有就委派给父加载器 Ext，再查 Ext 缓存；还没有再委派给 Bootstrap，查 Bootstrap 缓存。
  2. 如果途中任一加载器缓存中找到了这个类，直接返回，不再加载。
  3. 如果一直查到 Bootstrap 缓存也没有：从顶层开始**向下查找（按加载路径）**——先看 Bootstrap 的加载路径有没有，有就由 Bootstrap 加载返回；没有就向下交给 Ext 的加载路径查找；再没有就交给 App 的加载路径查找。
  4. 到发起加载的类加载器（不一定是 App，也可能是自定义类加载器）仍找不到，则抛出 `ClassNotFoundException`。
- 记忆口诀：**向上委派 = 查找缓存；向下查找 = 查找加载路径**。向上委派到顶层加载器为止，向下查找到发起加载的加载器为止。

**（2）为什么这样设计？好处**

1. **安全性**：例如 `java.lang.String` 这类核心类只能由 Bootstrap 加载。即使程序员自己写了一个同名类，也不会被自定义/App 加载器加载；JVM 源码中也禁止用户自定义 `java.` 开头的类，避免核心类库被篡改。
2. **避免类重复加载**：所有类都先向上委派，父加载器加载过的类不会重复加载。
3. 延伸：JVM 中判断两个类是否相同，不仅看**全限定类名**，还要看**是否由同一个类加载器加载**；同一个 `.class` 被不同类加载器加载，也是两个不同的类。

### 17. Java 的异常体系是怎样的？

**一句话：** 所有异常的顶层是 Throwable，分为 Error（程序无法处理的错误）和 Exception（程序可处理的异常）；Exception 又分为受检异常（Checked）和运行时异常（RuntimeException / Unchecked）。

```
Throwable
├── Error（错误，程序无法处理）
│    例：OutOfMemoryError、StackOverflowError、LinkageError
└── Exception（异常，程序可以处理）
      ├── RuntimeException（运行时异常 / 非受检异常 unchecked）
      │    例：NullPointerException、IndexOutOfBoundsException、
      │        ClassCastException、ArithmeticException、IllegalArgumentException
      └── 其他受检异常（Checked Exception）
           例：IOException、SQLException、FileNotFoundException、InterruptedException
```

- **Error**：程序无法处理的错误，如 OOM 内存溢出；发生 Error 时程序通常崩溃并被迫终止，因为内存已经无法分配。
- **Exception**：程序可以处理的异常，通常不会导致整个程序终止，只是当前方法/当前线程的这次执行失败；可通过 try-catch 捕获或 throws 抛出。
- **RuntimeException（非受检异常）**：发生在程序运行过程中，编译器不强制要求 try-catch/throws；常见如 NullPointerException（空指针）、IndexOutOfBoundsException（下标越界）、ClassCastException；通常只能用代码逻辑规避或用 try-catch 处理；**自定义异常通常继承 RuntimeException**。
- **Checked Exception（受检异常）**：编译期检查，必须显式 try-catch 或 throws，否则编译不通过；例如 IO 操作异常。
- 注意区分：编译器报语法错误（如把字符串赋给 int 变量）属于编译错误，不是 Checked Exception；Checked 异常是编译期强制要求处理的“异常”。
- 常见面试追问：throws 和 throw 的区别、try-catch-finally 执行顺序、finally 中 return 的坑、try-with-resources。

### 18. GC 如何判断对象可以被回收？

**一句话：** JVM 使用可达性分析：从 GC Roots 出发向下搜索引用链，不可达的对象才可回收；Java 没有采用引用计数法，因为它无法解决循环引用问题。

**（1）引用计数法（Java 未采用）**

- 每个对象有一个引用计数器；新增一个引用计数 +1，释放一个引用计数 -1；计数为 0 时表示没有被引用，可以被回收。
- 优点：效率高，只需判断计数器。
- 缺点：无法解决**循环引用**——a 引用 b，b 引用 a，二者计数都不为 0，即使外部已无引用也永远无法回收；需要额外机制处理。
- 区别：Python 主要使用引用计数 + 循环垃圾回收；Java 不使用引用计数，使用的是可达性分析。

**（2）可达性分析（Java 采用）**

- 从一系列称为 **GC Roots** 的对象出发，沿引用链向下搜索；能被搜索到的对象不可回收，不可达的对象才可能被回收。
- 常见 GC Roots：
  1. **虚拟机栈（栈帧局部变量表）中引用的对象**：如方法内 `new` 的局部对象，方法正在执行、栈帧还在活动栈中时它是 GC Root；方法执行完出栈后不再作为 GC Root。
  2. **方法区中静态属性引用的对象**：static 修饰的类变量所指向的对象。
  3. **方法区中常量引用的对象**：final 常量等指向的对象。
  4. **本地方法栈中 JNI（Native 方法）引用的对象**：Java 调用 native 方法时引用的对象。
  5. （扩展）活跃线程对象、同步锁对象等。

**（3）两次标记过程（finalize 机制）**

- 第一次可达性分析发现对象不可达 → **仅做标记**，并放入 F-Queue 队列，不会立刻回收。
- 第二次：由 Finalizer 线程判断对象是否覆盖了 `finalize()` 方法：
  - 没有覆盖，或 finalize 方法已经执行过（finalize 只会执行一次）→ 直接回收。
  - 覆盖且尚未执行 → 执行 finalize 方法；若在 finalize 中重新建立了与 GC Roots 的引用，对象“复活”，不会被回收；否则执行完后再标记并回收。
- 实际开发不推荐重写 finalize，运行代价高、行为不可靠。

---

## 四、并发

### 19. 线程的生命周期及有哪些状态？

**一句话：** 教学上分为新建、就绪、运行、阻塞、死亡五种状态；Java 的 `Thread.State` 源码中分为 NEW、RUNNABLE、BLOCKED、WAITING、TIMED_WAITING、TERMINATED 六种（就绪+运行合并为 RUNNABLE）。

**（1）五种状态及转换**

| 状态 | 含义 |
|---|---|
| 新建 NEW | 创建了线程对象（new Thread）但还没有调用 start() |
| 就绪 RUNNABLE | 调用 start() 后线程进入就绪状态，位于可运行线程池中等待 CPU 调度 |
| 运行 RUNNING | 获得 CPU 时间片，真正执行 run() 方法中的代码 |
| 阻塞 BLOCKED | 因为某种原因放弃 CPU 使用权，暂时停止运行 |
| 死亡 TERMINATED | run() 执行完毕，或因异常退出 run()，线程生命周期结束 |

**（2）三种阻塞情况**

1. **等待阻塞（WAITING）**：运行中的线程调用 `Object.wait()`（必须配合 synchronized 使用），JVM 把线程放入**等待池**，线程释放它占用的所有资源（包括锁）；等待池中的线程不会自动唤醒，必须由其他线程调用 `notify()` 或 `notifyAll()`。
2. **同步阻塞（BLOCKED）**：线程竞争 synchronized 同步锁失败，JVM 把线程放入**锁池**中，等待持有锁的线程释放锁。
3. **其他阻塞（TIMED_WAITING）**：调用 `Thread.sleep()`、`join()` 或发出 I/O 请求；sleep 超时、join 等待的线程终止/超时、I/O 操作完成，会重新转入**就绪状态**等待 CPU 调度。注意：sleep 不释放锁，wait 会释放锁。

**（3）完整生命周期**

```
新建 → start() → 就绪 → 获得CPU → 运行 → run()结束/异常 → 死亡
                     ↑                │
                     └── 阻塞结束 ── 阻塞（wait/sleep/join/IO/锁）
```

- 调用 start() 后线程不会立刻运行，而是先进入就绪状态，等待 CPU 分配，获得 CPU 后才进入运行状态。

### 20. sleep、wait、join、yield 有什么区别？

**一句话：** sleep 是 Thread 的静态方法，不释放锁、到时自动恢复；wait 是 Object 的方法，释放锁、需 notify 唤醒；join 等待目标线程结束；yield 让出 CPU 回到就绪状态。

**（1）先理解锁池和等待池**

- **锁池**：所有需要竞争同步锁的线程都会放在锁池中。例如 synchronized 锁被一个线程拿到，其他线程竞争失败就进入锁池等待；锁释放后，锁池中的线程去竞争同步锁，某个线程得到后进入就绪队列等待 CPU 分配。
- **等待池**：针对 `wait()` 方法。持有锁的线程调用 wait 后，会被放入等待池，同时释放锁；等待池中的线程**不会去竞争锁**，只有其他线程调用 `notify()`/`notifyAll()` 后，等待池中的线程才会被移到锁池中重新竞争锁。
  - `notify()`：从等待池中随机选一个线程放到锁池中。
  - `notifyAll()`：把等待池中所有线程全部放到锁池中。

**（2）sleep vs wait（高频，六点区别）**

| 对比项 | sleep | wait |
|---|---|---|
| 所属类 | `Thread` 的静态方法（native） | `Object` 的方法（native），所有对象都有 |
| 是否释放锁 | 不释放锁；带着锁进入冻结/休眠状态，直到超时 | 释放当前持有的锁，并加入等待队列/等待池 |
| 使用条件 | 任何地方都可调用 | 必须在 synchronized 同步代码块/同步方法中（持有该对象锁）调用 |
| 唤醒方式 | 到时间自动恢复，或被 interrupt 中断 | 需要其他线程调用 notify/notifyAll，或被 interrupt；无参 wait 一直等待，带参 wait 可超时返回 |
| 用途 | 当前线程休眠、暂停；也可用于模拟延时 | 线程间通信（如生产者消费者，A 线程 wait、B 线程 notify） |
| 上下文切换 | 一定让出 CPU 执行时间，强制切换上下文 | 不一定会切换上下文；wait 后可能马上又被唤醒重新拿到 CPU |

**（3）yield 和 join**

- `yield()`：暂停当前线程，让出 CPU 时间片，但线程进入的是**就绪状态**而不是阻塞状态，仍保留 CPU 执行资格；CPU 下一次调度可能又选中它，所以可能出现“不让出”的效果，不一定有其他线程执行。
- `join()`：等待目标线程执行完毕。例如在 main 线程中调用 `t1.join()`，**被阻塞的是 main 线程**，不是 t1；必须等 t1 执行完，main 才继续往下执行。
  - 注意：先 `t1.start()` 再 `t1.join()`；join 也可以带超时时间 `join(long millis)`，可被 interrupt 中断。

```java
Thread t1 = new Thread(() -> System.out.println("t1 执行"));
t1.start();
t1.join();              // main 线程阻塞，等 t1 执行完
System.out.println("main 线程执行"); // 一定在 t1 之后打印
```

### 21. 说说你对线程安全的理解？

**一句话：** 线程安全指多个线程访问同一共享对象时，无需额外同步或协调也能得到正确的结果；本质是“共享堆内存的安全”，栈是线程私有的。

- 维基百科式定义：当多个线程访问同一个对象时，如果不用进行额外的同步控制或其他协调操作，调用这个对象的行为都能获得正确的结果，就称这个对象是线程安全的。
  - “正确的结果”= 与单线程执行时的预期结果一致。
- 为什么是“内存安全”而不是线程本身安全：
  - 堆（Heap）：JVM 中所有线程共享的内存区域，堆中存放对象实例和数组；多个线程都可以访问堆中的同一个对象，共享内存是线程安全问题的根源。
  - 栈（Stack）：每个线程独有的，保存运行状态和局部变量；线程开始时创建，线程间互相独立，操作系统在线程上下文切换时自动切换栈，所以**栈中的局部变量是线程安全的**（不会跨线程共享）。
  - 进程内存是操作系统隔离的，进程间互不访问；进程内的堆是公共区域，所有线程可访问。
- 线程安全问题产生的三个条件：存在共享可变资源（堆中对象）+ 多线程并发访问 + 缺少同步或协调控制。
- 解决方式：synchronized、volatile（可见性/有序性）、CAS/Atomic、Lock、ThreadLocal（空间隔离）、不可变对象、线程池等。

### 22. Thread 和 Runnable 有什么区别？网上说 Runnable 对共享资源更友好对吗？

**一句话：** Thread 是类、Runnable 是接口，本质是继承 vs 实现；所谓“Thread 对共享资源不友好、Runnable 更友好”是错误说法，区别只是用法和单继承限制。

- 本质：Thread 本身实现了 Runnable 接口；Thread 是类（单继承），Runnable 是函数式接口，一个类可以实现多个接口，更灵活。
- 使用方式：

```java
// 方式一：继承 Thread
class MyThread extends Thread {
    public void run() { ... }
}
new MyThread().start();

// 方式二：实现 Runnable 并交给 Thread
new Thread(() -> { ... }).start();
```

- 网上错误例子：两个 `new Thread` 各自实例，各自有 5 张票，结果卖出 10 张，就认为 Thread 对共享资源共享有问题；其实是因为创建了**两个 Thread 实例，每个实例各有一份 ticket**，卖出 10 张是必然的。换成一个 Runnable 实例传给两个 Thread 共享同一份 ticket，虽然不会卖出两倍，但同样会出现线程安全问题（例如少卖、重复卖），必须使用 synchronized/锁/AtomicInteger 才能保证超卖不出现。所以并不是 Thread 不如 Runnable，而是共享同一资源的用法问题。
- Thread 比 Runnable 扩展了更多线程操作 API（start、getName、interrupt、join、状态等），需要复杂线程操作可直接继承 Thread；只是执行一个任务则实现 Runnable 更简洁。
- 实际推荐：优先使用 Runnable/Callable（任务与线程解耦，可配合线程池，避免单继承限制）；JDK 8 可配合 lambda。

### 23. 说说你对守护线程的理解？

**一句话：** 守护线程是为所有非守护线程提供服务的后台线程；所有用户线程结束后，JVM 会直接退出，守护线程也会被强制中止。

- Java 中只有两种线程：**用户线程**（非守护线程）和**守护线程**。
- 守护线程不是某一个用户线程的“保姆”，而是整个 JVM 中**所有非守护线程**的守护线程；任何一个守护线程都是所有用户线程的服务者。
- 设置方法：`thread.setDaemon(true);` 必须在 `start()` 之前调用，否则抛 `IllegalThreadStateException`。
- 特点：
  - 守护线程的生死无关紧要，没有人关心它是否还在；它依赖于进程运行而存在。
  - 当所有用户线程（包括 main 线程）全部执行结束，JVM 不再等待守护线程，直接退出，守护线程被掐断。
  - 守护线程中创建的新线程默认也是守护线程。
  - 守护线程不能保证正常关闭，**不要用于 I/O、文件读写、数据库操作或重要业务逻辑**，否则可能出现文件还没写完、任务未完成就被中断。
  - 线程池（Java 多线程框架）默认创建的线程都是用户线程：即使传入了守护线程工厂，线程池也会把它转换为用户线程。若要用后台线程，不能直接依赖线程池的守护线程设置。
- 典型应用：**GC 垃圾回收线程**就是最经典的守护线程；当 JVM 中只剩垃圾回收线程时，它会自动离开。其他场景：后台监控、心跳检测、缓存清理等可容忍随时中断的服务。
- 反过来，需要保证正确关闭、不能中断的任务（如数据更新、业务操作）必须使用用户线程。

### 24. ThreadLocal 的原理是什么？有哪些使用场景？

**一句话：** 每个 Thread 对象内部维护一个 ThreadLocalMap，key 是 ThreadLocal、value 是线程私有的值；数据存储在各自线程，互不干扰，因此天然线程安全。

**（1）原理**

```
Thread 对象
 └── threadLocals: ThreadLocal.ThreadLocalMap
        └── Entry[] table
              └── Entry (extends WeakReference<ThreadLocal<?>>)
                    ├── key   = ThreadLocal 对象（弱引用）
                    └── value = 线程私有变量（强引用）
```

- 每个 Thread 对象都有一个 `ThreadLocal.ThreadLocalMap` 类型的成员变量 `threadLocals`（ThreadLocalMap 是 ThreadLocal 的静态内部类）。
- ThreadLocalMap 存储当前线程所有 ThreadLocal 及其对应的值：key 是 ThreadLocal 对象，value 是要存的值。
- `set(T value)`：获取当前线程对象 `Thread.currentThread()` → 取出该线程的 `threadLocals` → 以当前 ThreadLocal 为 key 存值；如果 map 为 null，则创建 new ThreadLocalMap。
- `get()`：获取当前线程对象 → 取 `threadLocals` → 以当前 ThreadLocal 为 key 获取 value；没有则初始化（initialValue）。
- `remove()`：从当前线程的 map 中删除当前 ThreadLocal 对应的 Entry。
- 线程安全：ThreadLocalMap 属于每个线程私有，线程之间互相不可见，不存在竞争，不需要同步机制。

**（2）使用场景**

1. **跨层传递参数**：Controller → Service → DAO → 其他层，同一个用户对象/参数如果在每个方法都加形参很繁琐；使用 ThreadLocal 可以在入手处 set，哪里需要哪里 get，打破层间参数传递的约束。
2. **线程间数据隔离**：每个线程持有自己的副本，互不影响，比如每个线程的 SimpleDateFormat、用户身份信息、TraceId 链路追踪。
3. **事务/数据库连接/Session 会话**：事务与线程绑定，Spring 把 JDBC Connection 放在 ThreadLocal 中管理，同一线程在任何地方都能拿到同一个连接，用于事务提交/回滚。
4. 其他：如 Spring Security 的 SecurityContext、MyBatis 分页插件 PageHelper 等。

### 25. ThreadLocal 为什么会导致内存泄漏？如何避免？

**一句话：** ThreadLocalMap 的 Entry key 是弱引用、value 是强引用；ThreadLocal 强引用消失被 GC 后 key 变为 null，但线程不结束导致 value 一直无法回收；正确做法是使用完调用 `remove()`。

**（1）概念铺垫**

- **内存泄漏**：不再使用的对象，其占用的内存无法被回收。与 OOM 的区别：OOM 是内存不够分配；泄漏一次影响不大，但长期累积最终会导致 OOM。
- **强引用**：普通 `new` 的对象都是强引用；只要强引用存在，GC 宁可 OOM 也不会回收，只有显式置为 null 才可回收。
- **弱引用**：`WeakReference` 包裹的对象；只要发生 GC，无论内存是否充足都会回收。

**（2）泄漏原因**

```
Thread ──强引用──> ThreadLocalMap ──强引用──> Entry[]
                                              └── Entry
                                                    ├── key   = ThreadLocal（弱引用）
                                                    └── value = 线程变量（强引用）
```

- 若 ThreadLocal 外部强引用消失（比如方法执行完、绑定变量置 null）：GC 时弱引用的 key 被回收，Entry 中的 key 变成 null，但 value 仍是强引用，并且 Thread → ThreadLocalMap → Entry → value 的强引用链一直存在。
- 线程池中的线程会被复用、生命周期很长，只要线程不退出，这个 value 就永远无法回收，导致内存泄漏。
- 为什么 key 用弱引用：如果 key 是强引用，ThreadLocalMap 会强引用 ThreadLocal 对象，即使外部不用了也无法回收，反而更无法解决泄漏；用弱引用至少给 ThreadLocal 一个被回收的机会。
- 补充：ThreadLocalMap 在执行 set/get/remove 时本身会探测，清理 key==null 的脏 Entry，但如果后续再也没调用这些 API，value 就一直在；所以不能完全依赖它的自动清理。

**（3）如何避免**

1. **每次使用完 ThreadLocal 必须调用 `remove()`**，最好放在 finally 中，确保代码异常也会清理。
2. **把 ThreadLocal 定义为 `private static final`**：类级别持有唯一强引用，保证 ThreadLocal 不会被回收，key 不会变 null；同时避免重复创建 ThreadLocal 对象（更重要的是保证外部强引用一直在，便于 remove 清理）。但注意：static 只能保证 key 不消失，value 仍需主动 remove。

```java
private static final ThreadLocal<User> USER_HOLDER = new ThreadLocal<>();

try {
    USER_HOLDER.set(user);
    // 业务逻辑
} finally {
    USER_HOLDER.remove();   // 必须清理
}
```

### 26. 并发、并行、串行的区别？

**一句话：** 串行是任务依次执行不重叠；并行是同一时刻真正同时执行（多核）；并发是宏观上同时、微观上交替执行（时间片轮转）。

| 概念 | 含义 | 时间特点 | 硬件要求 |
|---|---|---|---|
| 串行 | 多个任务按顺序逐个执行，前一个完成下一个才开始 | 时间上不可能重叠 | 单核即可 |
| 并行 | 多个任务在同一时间点同时、互不干扰地执行 | 时间上重叠 | 多核 CPU / 多处理器 |
| 并发 | 多个任务在宏观上同时运行，单核下交替执行（CPU 在任务间切换） | 同一时间点只有一个任务在运行，任务彼此干扰/交替 | 单核也能实现 |

- 并发和串行的区别：串行是“第一个任务全部执行完才执行第二个”；并发是“第一个任务执行一半，CPU 切去执行第二个，第二个执行一半又切回第一个”，对单核 CPU 来说并发本质也是交替进行的。
- 并行是“两个任务在同一时间点都在执行”，例如多核 CPU 上两个线程同时运行。
- 类比：一个人同时吃多个馒头是并发（交替吃）；多个人各自同时吃是并行；排队一个一个吃完是串行。

### 27. 并发的三大特性是什么？

**一句话：** 原子性、可见性、有序性；三者都是为了保证多线程并发场景下的线程安全。

**（1）原子性**

- 定义：一个或多个操作要么全部执行且执行过程不被打断，要么全部不执行。同一时间只有一个线程执行该操作，不可被 CPU 调度中断。
- 例子 i++ 不是原子操作，实际包含四步：

```
① 从主存读取 i 到当前线程的工作内存（副本）
② 对工作内存中的 i 执行 +1 运算
③ 将结果写回工作内存
④ 将工作内存的值刷回主存（由操作系统/内存模型决定时机）
```

- 两个线程同时执行 i++：都读到 0，各自 +1 得 1，最后写回都变成 1，结果少了 1 次自增。即使把前三个步骤打包成原子操作，如果第四步不保证可见，最终主存仍可能有问题。
- 解决：synchronized、Lock、CAS（AtomicInteger 内部用 volatile + CAS 保证原子性和可见性）。

**（2）可见性**

- 定义：当多个线程访问同一个变量时，一个线程修改了这个变量的值，其他线程能够立即看到修改后的值。
- Java 内存模型（JMM）：线程不直接操作主存，而是把变量复制到自己的工作内存（本地内存/CPU 缓存）中操作；不同线程的工作内存互不可见。
- 底层依赖：CPU 总线锁定（总线锁）和 MESI 缓存一致性协议。线程修改数据时，会将其他线程缓存中该变量的缓存行置为失效，并在写回缓存的同时同步写回主存（这两个动作由协议保证原子）。
- 解决：volatile、synchronized、final。
- 只保证可见性仍不能保证 i++ 线程安全：它只能保证其他线程读到最新值，但读-改-写本身不是原子的。

**（3）有序性**

- 定义：程序按代码的先后顺序执行。但编译器和处理器为了优化性能，可能对指令进行**指令重排**（如 1-2-3 重排为 2-1-3），前提是在**单线程**下执行结果不变（as-if-serial，存在数据依赖不能重排）。
- 多线程下重排序可能出问题：

```java
int a = 0;
boolean flag = false;

// 线程1
a = 2;
flag = true;

// 线程2
if (flag) {
    int ret = a * a;  // 若重排后 flag=true 先执行，ret 可能得到 0
}
```

- 若线程 1 中 `flag=true` 重排到 `a=2` 前面，线程 2 看到 flag 为 true 时 a 仍为 0，结果为 0 而不是 4。
- 对象创建的三步：① 申请内存；② 给属性赋值/初始化；③ 将栈中引用指向该内存。若 ②③ 重排，其他线程可能拿到未初始化对象，这是 DCL 双重检查单例必须加 volatile 的原因。
- 保证方式：synchronized（同时保证三大特性）、volatile（保证可见性和有序性，禁止指令重排，但不保证原子性；只能修饰一个变量）、final（保证可见性）、CAS。

### 28. 为什么要使用线程池？线程池有哪些参数？

**一句话：** 线程池通过复用线程降低资源消耗、提高响应速度、提高可管理性；核心参数有核心线程数、最大线程数、空闲存活时间及单位、阻塞队列、线程工厂、拒绝策略。

**（1）为什么使用线程池**

1. **降低资源消耗**：线程的创建和销毁比较耗时耗资源；线程池复用已有线程，避免反复创建销毁，提高线程利用率。
2. **提高响应速度**：任务到达时无需等待线程创建，直接由现有线程执行。
3. **提高可管理性**：线程是稀缺资源，操作系统能创建的线程有限；线程池可统一分配、监控、调优，避免滥用线程导致系统资源耗尽。

**（2）ThreadPoolExecutor 七大参数**

| 参数 | 含义 |
|---|---|
| `int corePoolSize` | 核心线程数：正常情况下常驻的工作线程数；核心线程创建后一般不会销毁（除非设置了 allowCoreThreadTimeOut），随线程池生命周期存在 |
| `int maximumPoolSize` | 最大线程数：线程池最多允许创建的线程总数，用于应对业务高峰；不是核心线程的临时线程执行完任务后可按空闲时间回收 |
| `long keepAliveTime` | 空闲存活时间：非核心线程（临时线程）空闲时间超过该值会被回收 |
| `TimeUnit unit` | keepAliveTime 的时间单位（秒、毫秒等） |
| `BlockingQueue<Runnable> workQueue` | 任务阻塞队列：核心线程忙时，新任务先放入该队列等待执行 |
| `ThreadFactory threadFactory` | 线程工厂：用于创建线程；默认工厂创建的线程在同一线程组、相同优先级、非守护线程；可自定义线程名、优先级、是否守护、异常处理器等 |
| `RejectedExecutionHandler handler` | 拒绝策略：队列已满且达到最大线程数，或线程池已关闭时拒绝新任务；默认 AbortPolicy 抛异常，其他还有 CallerRunsPolicy（调用者执行）、DiscardPolicy（丢弃）、DiscardOldestPolicy（丢弃最旧） |

- 举例：核心线程 5、最大线程 10、队列长度 10。正常 5 个核心线程足够；高峰任务多时先堆积在队列，队列满了才创建第 6～10 个临时线程；高峰过后临时线程空闲超过 keepAliveTime 被回收，回到 5 个常驻线程。

### 29. 线程池的执行流程（处理流程）是怎样的？

**一句话：** 提交任务 → 核心线程数未满则创建核心线程 → 已满则入阻塞队列 → 队列满则创建临时线程到最大线程数 → 仍满则执行拒绝策略；临时线程空闲超时被回收。

**流程图**

```
提交任务 execute()
   │
   ├─ ① 当前线程数 < corePoolSize ？──是──> 创建核心线程执行任务
   │                                    │
   │                                    否
   │                                    ▼
   ├─ ② 阻塞队列 workQueue 未满 ？──是──> 任务入队等待，核心线程空闲时 take 执行
   │                                    │
   │                                    否
   │                                    ▼
   ├─ ③ 当前线程数 < maximumPoolSize ？──是──> 创建临时（非核心）线程执行任务
   │                                           （空闲超过 keepAliveTime 则被回收）
   │                                    否
   │                                    ▼
   └─ ④ 执行拒绝策略 handler（抛异常/丢弃/调用者执行等）
```

- 补充细节：
  - 判断的是“线程数是否达到 corePoolSize”，即使有空闲的核心线程，未满 corePoolSize 仍会新建核心线程（任务会直接交给新线程执行）。
  - 临时线程执行完任务后，如果队列还有任务会继续从队列取任务执行；空闲超时才会被回收。
  - 线程池调用 shutdown 关闭后，继续提交任务也会走拒绝策略。
  - 可以按图中 ①②③④ 四步和三处判断完整复述即可回答清楚。

### 30. 线程池中阻塞队列的作用是什么？为什么要先入队列而不是先创建最大线程数？

**一句话：** 阻塞队列用于保存排队任务、缓冲削峰，并在队列空/满时阻塞和唤醒线程；先入队列是因为创建（及销毁）线程开销大且需获取全局锁，最大线程数应留给真正的峰值。

**（1）阻塞队列的作用 / 为什么用阻塞队列而不是普通队列**

- 普通队列：只能作为一个有长度限制的缓冲容器；长度 10，放入第 10 个后第 11 个就放不进去，任务会丢失/无法保留。
- 阻塞队列：长度虽有限，但队列满时继续放入会**阻塞等待**（不是立刻丢弃）；队列空时取出元素的线程也会阻塞等待，直到有元素入队。提供 take/put、带超时的 offer/poll 等阻塞式 API。
- 在线程池中的三个作用：
  1. **保存任务**：核心线程都在忙时，新任务先放入阻塞队列缓存。
  2. **阻塞与唤醒线程**：核心线程没有任务时会阻塞在队列上（进入等待/阻塞状态，释放 CPU），无需程序员自己 sleep/wait；新任务入队时会被唤醒去执行。
  3. **缓冲与削峰**：把突发任务暂存，平滑任务提交与处理速度的差异；通过与队列容量、最大线程数配合控制流量。

**（2）为什么先添加队列，而不是先创建最大线程数**

- 线程池设计原则：核心线程数 = 常驻（像正式员工），最大线程数中的额外部分 = 临时线程（像临时工/外包），只在真正的突发高峰才启用，空闲后被回收。
- 原因：
  1. **创建线程代价高**：创建线程需要申请资源、初始化栈，线程销毁也有成本；若每来一个任务就创建临时线程，任务结束后又回收，会频繁创建/销毁线程，违背线程池“复用线程”的初衷。
  2. **创建新线程需要获取全局锁**：创建线程时需获取全局锁，其他线程会被阻塞，影响整体并发效率。
  3. **队列成本低**：把任务先放进队列只是简单的入队操作，代价小；先让现有核心线程慢慢消化任务，放入队列等待可能很快就被执行，不必急着扩线程。
  4. **最大线程数是为了应对业务峰值**：峰值往往是短时的；超过核心线程数的部分应当等到“任务积压到队列装不下”时再扩容，避免平时也维持大量线程。
- 类比：部门有 10 个正式员工编制，刚成立时只招 1～2 个；任务多了、人手不够先招正式员工直到编制 10 人；10 人超负荷且任务积压到极限（队列满）才招外包（临时线程，招得快、成本低）；外包也处理不完才拒绝（拒绝策略）。
- 注意：如果业务觉得该“先扩容”，可以调整设计：用较小队列、更小 corePoolSize 或使用 SynchronousQueue（如 newCachedThreadPool），让队列“满得快”从而及时创建临时线程；核心线程数也可调大。但线程池默认机制就是先入队列。

---

## 附：30 问速记

| 题号 | 问题 | 关键词 |
|---|---|---|
| 1 | 面向对象 | 对比面向过程、封装/继承/多态 |
| 2 | JDK/JRE/JVM | JDK ⊃ JRE ⊃ JVM，JVM 适配跨平台 |
| 3 | == 与 equals | 基本类型比值、引用比地址、String 重写 equals 比内容 |
| 4 | final | 类/方法/变量；内部类访问 final 局部变量（副本一致） |
| 5 | String 三兄弟 | String 不可变；StringBuffer 同步；StringBuilder 快 |
| 6 | 重载/重写 | 编译期 vs 运行期、参数列表、访问权限、返回值 |
| 7 | 接口/抽象类 | is-a vs like-a、单继承 vs 多实现 |
| 8 | List/Set | 有序可重复 vs 无序不可重复、null 限制、下标 |
| 9 | hashCode/equals | equals 相等 → hashCode 相等；哈希桶定位 |
| 10 | ArrayList/LinkedList | 动态数组 vs 链表、1.5 倍扩容、连续内存 |
| 11 | HashMap/HashTable | 线程安全、null、数组+链表+红黑树、put 流程 |
| 12 | ConcurrentHashMap | JDK7 分段锁、JDK8 CAS+synchronized 锁头节点 |
| 13 | IOC 容器 | 配置包路径 → 扫描 → 反射+注解 → Map → 注入 |
| 14 | 字节码 | javac 生成 .class、JVM 识别、跨平台、效率 |
| 15 | 类加载器 | Bootstrap / Ext / App、加载路径、parent 属性 |
| 16 | 双亲委派 | 向上委派查缓存、向下按路径加载；安全、防重复 |
| 17 | 异常体系 | Throwable：Error、Exception（检查/非检查） |
| 18 | GC 可达性分析 | GC Roots、引用计数缺陷、两次标记、finalize |
| 19 | 线程生命周期 | 新建/就绪/运行/阻塞/死亡，三种阻塞 |
| 20 | sleep/wait/join/yield | 锁、等待池/锁池、通知、上下文切换 |
| 21 | 线程安全 | 堆共享 vs 栈私有、单线程一致结果 |
| 22 | Thread/Runnable | 继承 vs 实现、卖票例子误区 |
| 23 | 守护线程 | 所有用户线程结束即退出、setDaemon、GC |
| 24 | ThreadLocal 原理 | Thread 内 ThreadLocalMap、线程私有、跨层传递 |
| 25 | ThreadLocal 泄漏 | key 弱引用 value 强引用、remove、static final |
| 26 | 并发/并行/串行 | 交替执行 vs 同时执行 vs 依次执行 |
| 27 | 并发三大特性 | 原子性、可见性、有序性；volatile/锁/CAS |
| 28 | 线程池及参数 | 3 大好处、7 大参数 |
| 29 | 线程池流程 | 核心线程 → 队列 → 最大线程 → 拒绝策略 |
| 30 | 阻塞队列及顺序 | 缓存、阻塞唤醒、削峰；线程创建代价高、全局锁 |
> （注：部分内容由豆包 AI 生成）