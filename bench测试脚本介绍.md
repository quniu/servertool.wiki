
自动测试下载和I / O速度脚本

### 功能
1. 显示当前测试的各种系统信息；
2. 取自世界多处的知名数据中心的测试点，下载测试比较全面；
3. 支持 IPv6 下载测速；
4. IO 测试三次，并显示平均值。

### 使用方法

#### 方法一
```
wget -qO- bench.sh | bash
```
或者
```
curl -Lso- bench.sh | bash
```

#### 方法二
```
wget -qO- 86.re/bench.sh | bash
```
或者
```
curl -so- 86.re/bench.sh | bash
```
