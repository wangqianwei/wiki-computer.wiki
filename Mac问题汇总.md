#### 1、无法打开×××，因为无法验证开发者

* 1、系统偏好设置
* 2、安全性与隐私
* 3、通用
* 4、解锁
* 5、允许从以下位置下载App
* 6、更改为任何来源

若没有任何来源选项，在`terminal`中执行 `sudo spctl --master-disable` 就会新增一个 `任何来源` 选项

> NOTE: 如果不知道`terminal`如何打开。请用 `Command+Space`快捷键，搜索 `terminal`，查找到该应用打开即可

```
sudo spctl --master-disable
```

> NOTE: 只有软件第一次运行，需要得到允许。所以建议软件运行一次后，就把权限改回`App Store`和被认可的开发者。

---
####  2、聚焦搜索失效

[https://laowangblog.com/mac-spotlight-search-cannot-find-apps-solutions.html](https://laowangblog.com/mac-spotlight-search-cannot-find-apps-solutions.html)

---