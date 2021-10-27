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

