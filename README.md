# 从0抓包逆向 Cachito Toy 远程控制 API

## 背景

Cachito（诱桃）是一款支持蓝牙连接的成人用品，配套有 iOS/Android App 和微信小程序，支持本地蓝牙控制和远程遥控。本教程记录了从零开始，通过抓包分析逆向其远程控制 API 的全过程。

最终实现：**通过 HTTP API 直接远程控制 toy，无需蓝牙，无需 App 界面**。

## 工具准备

- iPhone（安装 Cachito App + 微信小程序）
- iPad 或第二台手机（用于模拟控制方）
- **Stream**（iOS 抓包工具，App Store 免费下载）
- 可选：nRF Connect（BLE 调试工具）
- curl 或任意 HTTP 客户端

## 第一步：抓包发现服务器

1. 打开 Stream → 开始抓包
2. 打开 Cachito App 或微信小程序
3. 在 Stream 中查看请求

发现后端服务器：`www.youtao.top`

App 启动时的初始化请求：
```
POST /api/mode/list          → 获取 toy 模式列表
POST /api/mode/devices       → 获取设备列表
POST /api/user/wx_user       → 微信用户信息
POST /api/user/getAppVers... → 版本检查
```

设备信息示例：
```json
{
  "id": 15,
  "name": "诱桃·偷欢",
  "description": "三千繁华，不如一晌偷欢",
  "is_device": 1,
  "type": 0
}
```

## 第二步：发现远程控制 API

在 App 中开启「远程遥控」功能，继续抓包。

### 2.1 开启远程（被控方）

```
POST /api/appRemote/launchRemote
```

请求：
```json
{
  "openid": "微信openid 或省略",
  "deviceId": 15,
  "deviceIds": [15]
}
```

响应：
```json
{
  "code": 0,
  "message": "获取成功",
  "data": "XXXXXX"    // 6位远程码
}
```

### 2.2 加入远程（控制方）

```
POST /api/appRemote/joinRemote
```

请求：
```json
{
  "account": "控制方用户ID",
  "code": "远程码"
}
```

### 2.3 轮询状态（被控方）

```
POST /api/appRemote/getRemoteInfo
```

App 端请求：
```json
{
  "account": "用户ID",
  "code": "远程码"
}
```

小程序端请求：
```json
{
  "openid": "微信openid",
  "code": "远程码"
}
```

响应（有人控制时）：
```json
{
  "code": 0,
  "message": "获取成功",
  "data": {
    "remote": {
      "source": "被控方ID",
      "deviceId": 15,
      "deviceIds": [15],
      "status": 1,
      "appType": 0,
      "intrant": "控制方ID"
    },
    "commands": [
      {
        "deviceId": 15,
        "sxCommand": "[{\"command\":\"710004**-0400-####-0302-1a00000000\",\"time\":\"1000\",\"progress\":26}]",
        "pjCommand": null
      }
    ]
  }
}
```

### 2.4 发送控制指令（控制方）

这是最关键的 API！

```
POST /api/appRemote/sendCommand
```

请求：
```json
{
  "command": {
    "sxCommand": "[{\"command\":\"710004**-0400-####-0302-0500000000\",\"time\":\"1000\",\"progress\":5}]",
    "deviceId": 15
  },
  "account": "控制方用户ID",
  "code": "远程码"
}
```

响应：
```json
{
  "code": 0,
  "message": "获取成功"
}
```

### 2.5 关闭远程

```
POST /api/appRemote/closeRemote
```

请求：
```json
{
  "account": "用户ID",
  "code": "远程码"
}
```

## 第三步：理解控制指令格式

### sxCommand（吮吸命令）

```json
{
  "command": "710004**-0400-####-0302-XX00000000",
  "time": "1000",
  "progress": 0-100
}
```

- `progress`：强度百分比（0=停止，100=最大）
- `XX`：progress 的十六进制值（如 progress=26 → XX=1a）
- `time`：持续时间（毫秒）
- `sxCommand`：吮吸模式
- `pjCommand`：拍击模式（可选，格式类似）

### 控制指令中的 BLE 命令

`710004**-0400-####-0302-XX00000000` 实际上是 BLE 蓝牙命令的十六进制表示：
- `71` — 命令头
- `0302` — 模式标识
- `XX` — 强度参数
- 被控方 App 接收到后，通过蓝牙转发给 toy

## 第四步：完整控制流程

```
被控方手机                    服务器                      控制方（代码）
    |                          |                           |
    |-- launchRemote --------->|                           |
    |<-- 远程码 XXXXXX --------|                           |
    |                          |<------ joinRemote --------|
    |                          |         (加入控制)          |
    |                          |                           |
    |-- getRemoteInfo -------->|<------ sendCommand -------|
    |<-- commands[] -----------|         (发送指令)          |
    |                          |                           |
    | (蓝牙转发给 toy)           |                           |
    |                          |                           |
    |-- getRemoteInfo -------->|<------ sendCommand -------|
    |<-- commands[] -----------|         (持续控制)          |
    |                          |                           |
    |                          |<------ closeRemote -------|
    |                          |         (关闭)             |
```

## 第五步：用代码控制

### 加入远程
```bash
curl -X POST "https://www.youtao.top/api/appRemote/joinRemote" \
  -H "Content-Type: application/json" \
  -d '{"account":"控制方ID","code":"远程码"}'
```

### 发送控制（强度 5%）
```bash
curl -X POST "https://www.youtao.top/api/appRemote/sendCommand" \
  -H "Content-Type: application/json" \
  -d '{
    "command":{
      "sxCommand":"[{\"command\":\"710004**-0400-####-0302-0500000000\",\"time\":\"1000\",\"progress\":5}]",
      "deviceId":15
    },
    "account":"控制方ID",
    "code":"远程码"
  }'
```

### 停止
```bash
curl -X POST "https://www.youtao.top/api/appRemote/sendCommand" \
  -H "Content-Type: application/json" \
  -d '{
    "command":{
      "sxCommand":"[{\"command\":\"710004**-0400-####-0302-0000000000\",\"time\":\"1000\",\"progress\":0}]",
      "deviceId":15
    },
    "account":"控制方ID",
    "code":"远程码"
  }'
```

### 关闭远程
```bash
curl -X POST "https://www.youtao.top/api/appRemote/closeRemote" \
  -H "Content-Type: application/json" \
  -d '{"account":"控制方ID","code":"远程码"}'
```

## 注意事项

1. **远程码每次开启都会变**，不是固定的
2. **被控方 App 必须保持前台运行**，负责轮询 getRemoteInfo 并通过蓝牙转发给 toy
3. **progress=0 不一定立刻停**，建议发多次停止指令或直接 closeRemote
4. 服务器在国内，海外访问可能需要代理
5. App 端使用 `account` 字段，小程序端使用 `openid` 字段
6. Cookie 中的 `sid` 是登录凭证

## 进阶：接入 AI Agent

将 sendCommand 封装成 MCP tool 或 REST endpoint，就可以让 AI Agent 通过自然语言控制 toy。AI 可以根据对话上下文、语音反馈等动态调整 progress 和节奏。

---

*本教程仅供技术学习和合法用途，请尊重他人隐私。*
