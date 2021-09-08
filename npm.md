目的是绕过peerDependency自动安装；它告诉 NPM 忽略项目中引入的各个modules之间的相同modules但不同版本的问题并继续安装，保证各个引入的依赖之间对自身所使用的不同版本modules共存。

```
npm config set legacy-peer-deps true
```

```
npm i -D typescript@4.0.5
```