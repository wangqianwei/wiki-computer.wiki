#### 1、isset 和 empty区别

isset
- 判断变量是否存在，可以传入多个变量，若其中一个变量不存在则返回假

empty
- 判断变量是否为空为假，只可传一个变量，如果为空为假则返回真

---

#### 2、include 和 require区别、include_one 和 require_one区别

include

- 是语言结构，不是真正的函数，可以在任意位置放置
- 执行时每次都从新加载文件
- 文件加载失败会继续执行
- include_once 如果文件中的代码已经被包括了,则不会再次包括

require

- 是语言结构，不是正在的函数，通常放到文件最前面
- 文件内容直接替换require语句
- require_once 如果文件中的代码已经被包括了,则不会再次包括

---

#### 3、post请求内容如何读取

```php
<?php

function detectRequestBody() {
    $rawInput = fopen('php://input', 'r');
    $tempStream = fopen('php://temp', 'r+');
    stream_copy_to_stream($rawInput, $tempStream);
    rewind($tempStream);

    return $tempStream;
}
```

---

#### 4、sql注入

```
```
---

#### 5、如何保证脚本执行超时

使用 set_time_limit (int seconds) 可以延长 PHP 脚本的执行时间。 默认限制为 30 秒。



#### 6、上传下载文件需要考虑那些因素如何处理

可通过更改 php.ini 中的 upload_max_filesize 来更改要上传的文件的最大大小。
内存大小

#### 7、数据库

- 1) 数据唯一性差（一个字段的取值只有几种时）的字段不要使用索引
比如性别，只有两种可能数据。意味着索引的二叉树级别少，多是平级。这样的二叉树查找无异于全表扫描。
- 2) 频繁更新的字段不要使用索引
比如logincount登录次数，频繁变化导致索引也频繁变化，增大数据库工作量，降低效率。
- 3) 字段不在where语句出现时不要添加索引,如果where后含IS NULL /IS NOT NULL/ like ‘%输入符%’等条件，不建议使用索引
只有在where语句出现，mysql才会去使用索引
- 4） where 子句里对索引列使用不等于（<>），使用索引效果一般
