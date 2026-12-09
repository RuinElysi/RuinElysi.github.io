---
layout: post
title: "我把一台 iPad 变成了家里的 AI 出图服务器（附四小时踩坑记录）"
date: 2026-12-06 23:30:00 +0800
categories: [ai, engineering]
tags: [ipad, draw-things, 局域网, 排障]
---

我有一台 iPad Pro（M5）和一台 2018 年的戴尔 G7。
前者性能过剩，后者已经开始卡顿。

某天我想明白一件事：**我不需要一台更快的电脑，我需要把重活搬到那台 iPad 上去。**

于是有了这篇文章——不是「如何开一个 API 开关」的教程，而是**开了之后连不上，该怎么查**。

因为前者网上到处都是，后者我找了四个小时。

---

## 一、先看结果

| 场景 | 耗时 |
|---|---|
| 冷启动（首次加载模型） | 18.2 秒 |
| 模型驻留后 | **6.5 秒** |

命令是从戴尔上发出的，算力来自 iPad 的 M5，512×512、12 步。

```powershell
$ip = "10.170.162.179"   # iPad 的 IP
$body = '{"prompt":"a red apple on a wooden table","steps":12,"width":512,"height":512}'

$r = Invoke-RestMethod -Uri "http://${ip}:7860/sdapi/v1/txt2img" `
     -Method Post -ContentType "application/json" -Body $body -TimeoutSec 300
```

一句话就能让 iPad 开始画图。但这句话，我调了四个小时。

---

## 二、方案为什么是它

Draw Things（一个 iOS/macOS 上的本地生图 App）在设置里有一个 `API Server` 开关，
打开之后，它会在局域网里监听一个端口，接受 **Automatic1111 兼容的 HTTP 请求**。

三个理由让我选它：

1. **免费**，而且是**纯本地**——图片生成过程不联网。
2. 它有 **HTTP 模式**，可以用一条命令验证，不像 gRPC 那样必须先写客户端。
3. 我这台是 256GB 存储的版本（12GB 统一内存），跑 SDXL 够了。

配置就三步：

```
Draw Things → 设置 → 高级 → HTTP API 服务器
  ├─ 打开开关（出现绿点 Server Online）
  ├─ 协议：HTTP
  ├─ 端口：7860
  └─ IP：0.0.0.0（允许所有连接）   ← 这一步是全文的重点
```

然后查 iPad 的 IP，从电脑发请求。**理论上五分钟。**

实际上我花了四小时，因为上面最后一行。

---

## 三、四个小时的坑

### 坑 1：两台设备根本不在同一个网段

一开始我在宿舍，电脑连校园网、iPad 连手机热点。

```powershell
Test-NetConnection -ComputerName 172.20.10.3 -Port 7860
```

结果里有一行非常关键：

```
SourceAddress : 10.254.174.165
```

这个地址是**校园网**的。也就是说，电脑拿着校园网的身份证，去找一个手机热点里的地址——
物理上就不可能到达。

**教训：先看 `SourceAddress` 和 iPad 的 IP 前三段是否一致，再谈端口。**

### 坑 2：`127.0.0.1` 和 `0.0.0.0` 差了四个字符，行为完全相反

这是让我卡最久的那个。

那个 `IP` 下拉框，我一度选成了：

```
IP
127.0.0.1 (仅本地)
```

**「仅本地」的意思是：只有 iPad 自己能访问，外面一律进不来。**

而它上面那行 `Server Online` 是绿色的——因为这句话说的是「功能已启用」，不是「别人能连上」。

自检方法非常直接：在 iPad 的 Safari 里打开两个地址。

| 地址 | 我遇到的结果 | 说明 |
|---|---|---|
| `http://127.0.0.1:7860` | 有响应 | 服务确实在跑 |
| `http://10.170.162.179:7860` | 打不开 | **只监听了回环地址** |

第一条通、第二条不通 → 就是 `IP` 设错了。

改成 `0.0.0.0（允许所有连接）` 之后，电脑立刻就通了：

```
TcpTestSucceeded : True
SourceAddress    : 10.170.162.176   ← 终于走对了网卡
```

### 坑 3：`REFUSED` 和 `TIMEOUT` 不是一回事

排查过程中我写了个小函数来区分它们：

```powershell
function Test-Port($ip, $port, $ms) {
    $c = New-Object System.Net.Sockets.TcpClient
    $res = "TIMEOUT"
    try {
        $ar = $c.BeginConnect($ip, $port, $null, $null)
        if ($ar.AsyncWaitHandle.WaitOne($ms)) {
            try { $c.EndConnect($ar); $res = "OPEN" } catch { $res = "REFUSED" }
        }
    } catch { $res = "ERROR" }
    finally { $c.Close() }
    return $res
}
```

三种结果的含义完全不同：

| 结果 | 含义 | 该查什么 |
|---|---|---|
| `REFUSED` | 主机在线，**这个端口没在监听** | 服务没起 / 端口错 / 只绑了回环 |
| `TIMEOUT` | 包没到，或被中间设备丢掉 | 不同网段 / 被拦截 / 被隔离 |
| `OPEN` | 通了 | 继续下一步 |

**`REFUSED` 其实是好消息**——它证明网络是通的，问题在服务端。
`TIMEOUT` 才是网络问题。

### 坑 4：PowerShell 里的 `curl` 不是 curl

```powershell
curl -X POST ...      # ❌ 这是 Invoke-WebRequest 的别名，参数完全不认识
curl.exe -X POST ...  # ✅ 必须加 .exe
```

我一开始照着网上的 `curl` 命令抄，报了一堆语法错误，还以为是接口不对。

**统一改成 `Invoke-RestMethod` 之后清爽很多。**

### 坑 5：没装模型时，`Server Online` 不代表能用

最后一个坑很蠢但很真实：我折腾了半天网络，最后发现 iPad 上**根本没下载模型**。

`Server Online` 只说明开关开了。真正的判据是：
**先在 iPad 上本地成功出一张图**，再去测远程。
否则出问题时分不清是模型问题还是网络问题。

---

## 四、如果重来一次，我的检查顺序

```
1. iPad 本地能出图           ← 模型没问题
2. 两台设备 IPv4 前三段一致   ← 同一网段
3. IP = 0.0.0.0              ← 不是 127.0.0.1
4. Test-Port 返回 OPEN       ← 端口在监听
5. POST 返回 images          ← 接口正常
```

按这个顺序，从零到出图大概 10 分钟。

---

## 五、它的局限（别高兴太早）

| 限制 | 说明 |
|---|---|
| **iPad 必须前台常亮** | 锁屏或切 App，服务立刻停。要开「自动锁定永不」+「引导式访问」 |
| **会热、会降频** | 跑久了会明显降频（我的体感是掉一半左右），批量任务之间要留间隔 |
| **12GB 内存的天花板** | SDXL 可以；据社区经验，14B 以上模型勉强、30B 基本别想 |
| **没有鉴权** | 这是内网明文接口，**绝对不能暴露到公网** |

所以它适合：**在同一个局域网里、不着急、量大的批处理。**
不适合：给别人用、跨网络用、要即时响应的场景。

---

## 六、接下来

我把这套流程封装成了一个开源工具：[pv-synth](https://github.com/RuinElysi/pv-synth)，
用来批量生成「光伏缺陷」的合成训练样本——因为真实缺陷样本太稀缺、太贵。

下一篇写它为什么难做，以及合成数据的三条硬边界。

---

*本文所有数字都来自实测。如果你的界面和我描述的不一样，欢迎开 issue 告诉我版本差异。*

---

> 本文也发布在掘金：[我把一台 iPad 变成了 AI 出图服务器 ↗](https://juejin.cn/post/7716894272146948136)
>
> 代码在 GitHub：[RuinElysi/pv-synth ↗](https://github.com/RuinElysi/pv-synth)
