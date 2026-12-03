## 前言
dex文件是安卓操作系统的核心组件之一，专为安卓平台设计用以储存和执行应用程序代码和字节码等，其优点是比class文件占用体积小，需要内存空间小，加载速度快等，更适合在处理器和内存较小且有限的移动设备上调用运行。

## 整体结构
一个完整的dex文件通常包含以下模块(通常称为表)

| header_item | | | DEX文件头 |
| --- | --- | --- | --- |
| string_ids | | | 字符串索引表 |
| type_ids | | | 类型索引表 |
| proto_ids | | | 方法原型索引表 |
| field_ids | | | 字段索引表 |
| method_ids | | | 方法索引表 |
| class_defs | | | 类定义表 |
| data | | | 实际数据储存区 |
| link_data | | | 可选链接数据储存区 |
| map_list | | | 总索引，包含各段的类型大小偏移量等 |


### 索引表
其中由于dex文件在调用运行时需要大量且重复的调用一些类，字符串等，若全部储存则会造成文件过大且运行速度慢，所以除了data段储存了完整的数据意外其余表都是以索引表的形式进行储存，在调用运行时都是各个索引之间的交叉。

而这些所谓的索引表在形式上类似于C中的数组，在调用时通过索引访问到相应位置上的类型，偏移等。

## 文件头
dex的header包含了此文件的大部分基础信息，大小基本在0x70个字节，包含文件魔数，效验和，签名，文件大小，header大小，字节序，各个表的数量和偏移以及data区域的大小和偏移量。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/62008266/1796209026484-f2987500-650a-49b5-ac95-8ac32e931b9a.png)

如上图是一份示例dex文件的header

### 文件魔数
占据dex文件开头的0x08字节，dex文件的文件标识同时说明版本号。

### checksum
dex文件的效验和，占据0x04个字节，用以检测文件是否完整有无篡改，使用Adler-32算法计算得到。

### signature
dex文件的签名，占据0x20个字节，用以验证文件的真实性与完整性，与checksum的区别在于签名具有唯一性，无法在未持有私钥的情况下进行计算，所以签名更能验证该dex文件是否经过恶意篡改，文件结构是否完整。

### file_size
占据0x04个字节，用以说明该dex文件的总大小。

### header_size
占据0x04个字节，用以说明该dex文件的header大小。

### 字节序标记(endian_tag)
占据0x04个字节，用以说明十六进制数据在该dex文件的端序，如上图中0x28至0x2B的78563412则是表明该dex文件使用大端序，实际应是0x12345678。

### link_size&link_off
分别占据0x04个字节，用于说明该dex文件的连接数据大小与连接数据所在位置的偏移量，在安卓体系中这两个一般固定为0，即dex文件未经过静态链接。

关于静态链接：在文件编译时将文件调用的库文件直接链接合并到该文件中，与exe的链接同源。

### map_off
占据0x04个字节，用以说明map_list的偏移。

### string_ids_size&string_ids_off
分别占据0x04个字节，用以说明字符串索引的数量，即string_ids的大小和string_ids的偏移量。

### type_ids_size&type_ids_off
分别占据0x04个字节，用以说明类型索引数量，即types_ids的大小和type_ids的偏移量。

### proto_ids&proto_ids_off
分别占据0x04个字节，用以说明方法原型数量，即proto_ids的大小和proto_ids的偏移量。

### field_ids_size&field_ids_off
分别占据0x04个字节，用以说明字段数量，即field_ids的大小和field_ids的偏移量，其中字段的含义是写在类内方法外的变量。

### method_ids_size&method_ids_off
分别占据0x04个字节，用以说明方法数量，即method_ids的大小与method_ids的偏移量。

### class_defs_size&class_defs_off
分别占据0x04个字节，用以说明类的数量，即class_des的大小与class_defs的偏移量。

### data_size&data_off
分别占据0x04个字节，用以说明data段的大小和偏移量。

## string_ids(字符串索引表)
string_ids本质上是string_data_off排列所组成的表(理解为数组也行)，结构体简化代码如下

```c
struct DexStringId {
    uint32_t stringDataOff;
};
```

即string_ids本质上是一个记录字符串偏移量的数组，其中的偏移量指向data段中所记录的字符串

## types_ids(类型索引表)
type_ids本质上是记录string_ids索引的表，简化结构体代码如下

```c
struct DexTypeId {
    uint32_t string_id_item
}
```

其中descriptorIdx就是string_ids的索引。type_ids的运行逻辑如下

假设srting_ids储存如下

| string_id_item Index | off | string |
| --- | --- | --- |
| 0 | 0x100 | "I" |
| 1 | 0x104 | "Lcom/demo/User;" |
| 2 | 0x108 | "Ljava/lang/String;" |


假设type_ids存储如下

| type_index | descriptorIdx_index |
| --- | --- |
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |


那么当调用type_ids[1]的时候就会指向descriptorIdx[1]，意味着调用string_ids[1]，即"Lcom/demo/User;"

```plain
type_ids[1]
    |
    |
    ↓
descriptorIdx[1]
    |
    |
    ↓
string_ids[1]
    |
    |  0x104
    ↓
"Lcom/demo/User;"
```

常见的类型符号如下表

| Java 类型 | DEX 描述符 |
| --- | --- |
| `void` | `V` |
| `boolean` | `Z` |
| `byte` | `B` |
| `short` | `S` |
| `char` | `C` |
| `int` | `I` |
| `long` | `J` |
| `float` | `F` |
| `double` | `D` |
| `java.lang.String` | `Ljava/lang/String;` |
| `java.lang.Object` | `Ljava/lang/Object;` |
| `int[]` | `[I` |
| `String[]` | `[Ljava/lang/String;` |


 其中对象的类型格式为：L包名/类名

如com.demo.User会转换为Lcom/demo/User;

多维数组如int[][]则表示为[[I

## proto_ids(方法原型索引表)
结构体简化代码为

```c
struct proto_id_item {
    uint32_t shorty_idx;
    uint32_t return_type_idx;
    uint32_t parameters_off;
};
```

其中shorty_idx指向string_ids，return_type_idx是返回值类型指向type_ids相应类型的索引，parameters_off是参数所在位置的偏移。

与parameters_off相关的是位于data段的type_list，结构体简化代码如下

```c
struct type_list {
    uint32_t size;
    uint16_t list[];
};
```

size指的是参数个数，list则是索引。

proto_ids工作原理如下

假设存在以下代码

```c
public boolean login(String username, int age) {
    return true;
}
```

其中返回值类型为boolean，string username和int age则为参数

此函数的原型为ZLI，即(Ljava/lang/String;I)Z，那么shorty_idx就会指向string_ids储存ZLI的索引；此函数的返回值为boolean，那么return_type_idx就会被赋值为boolean在type_ids中的索引值；parameters_off记录的是参数所在位置的偏移。

dex在调用运行时会读取此偏移量找到偏移量所在位置的十六进制数据读取并赋值给type_list内的参数，随后根据type_list内 list 的数据进入type_ids中找到相应索引位置上的数据并赋予具体类型。

```plain
proto_ids
    |
    +---- shorty_idx ————> string_ids
    |
    +---- return_type_idx ————> type_ids
    |
    +---- parameters_off
                |--具体偏移
                v
             type_list
                |
                v
             type_ids
                |
                v
             string_ids
                |
                v
             具体类型
```

## field_ids(字段索引表)
结构体简化代码如下

```c
struct field_id_item {
    uint16_t class_idx;
    uint16_t type_idx;
    uint32_t name_idx;
};
```

其中 class_idx指向字段所属类的类型索引，意味着会指向type_ids；type_idx指向字段自生类型索引，意味着会指向type_ids；name_idx指向字段名称的字符串索引，意味着会指向string_ids。

例如假设存在以下类

```c
public class User {
    public int age;
    public String name;
}
```

那么class_idx = User type_idx = int name_idx = age

通过对此段的解析再结合部分代码我们可以初步推断出是否存在root检测，调试器检测，服务器接发逻辑等关键信息。

## method_ids(方法索引表)
主要作用是记录方法归属于哪个类，方法名称和方法原型，简化结构体代码如下

```c
struct method_id_item {
    uint16_t class_idx;
    uint16_t proto_idx;
    uint32_t name_idx;
};
```

假设存在以下类和方法

```c
public class LoginActivity {

    public boolean check(String password) {
        return password.equals("123456");
    }
}
```

那么可知

class_idx = LoginActivity  proto_idx = (L/java/lang/String;)Z  name_idx = check

## class_defs(类定义表)
结构体简化代码如下

```c
struct class_def_item {
    uint32_t class_idx;
    uint32_t access_flags;
    uint32_t superclass_idx;
    uint32_t interfaces_off;
    uint32_t source_file_idx;
    uint32_t annotations_off;
    uint32_t class_data_off;
    uint32_t static_values_off;
};
```

参数解析如下

| 字段 | 含义 |
| :--- | :--- |
| `class_idx` | 当前类的类型索引 |
| `access_flags` | 类访问权限 |
| `superclass_idx` | 父类类型索引 |
| `interfaces_off` | 接口列表偏移 |
| `source_file_idx` | 源文件名称索引 |
| `annotations_off` | 注解目录偏移 |
| `class_data_off` | 类数据偏移 |
| `static_values_off` | 静态字段初始值偏移 |


这个段为逆向分析者提供了大量关于类的元数据，包括但不限于类型、名称、偏移量、访问标志以及方法的实际字节码等，在逆向分析中是一个非常重要的表段。

## map_list(总目录)
一般位于文件末尾，记录几乎所有标段的位置偏移等重要信息，帮助解析器遍历整个dex文件的各类数据项

## debug_info_item
类似于PE中的pdb

