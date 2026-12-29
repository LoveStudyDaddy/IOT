# BLE 设备配网与通信

## 1. 常见的 IoT 配网方式

### SoftAP 配网

手机连接设备创建的热点 AP，通过 TCP、UDP 或 HTTP 向设备发送 SSID 和 Wi-Fi 密码。

主要问题：

- 手机需要切换到设备热点，配网期间会断开原有网络。
- 手机和设备热点之间的连接可能中断，设备联网后手机不一定能自动重连。
- 手机无法直接确认设备是否已成功连接目标 Wi-Fi。

### SmartConfig 配网

APP 向广播包或组播包中编码 Wi-Fi 配置，设备端监听并解析数据后进行配网。

主要问题：

- iOS 对组播接收权限的限制较严格。
- 配网过程通常是单向发送，手机无法及时确认设备是否收到或接入网络。
- 设备通常仅支持 2.4 GHz；双频合一或包含 5 GHz 的路由器可能抑制组播。
- 路由器的 AP 隔离、组播限制和企业认证也会影响配网成功率。

### BLE 配网

手机与设备建立 BLE 连接，通过服务发现找到配网服务和特征值，再向设备发送 SSID 和 Wi-Fi 密码。

设备收到配置后尝试联网，配网状态可以通过通知返回给手机。相较于 SoftAP 和 SmartConfig，BLE 配网不依赖 Wi-Fi 广播或多频切换，适合实现可控的配网流程。

## 2. 为什么 BLE 配网更常用

- 不需要切换 Wi-Fi，也不需要依赖 UDP 广播或组播。
- 手机可以在配网过程中接收设备状态，定位失败原因。
- 配网流程受系统和路由器网络策略影响较小。
- 不再需要为配网功能额外申请定位权限。
- ESP32 等集成 BLE 和 Wi-Fi 的芯片已广泛量产，硬件成本差距相较早期更小。

## 3. 配网超时失败的常见原因

配网失败需要同时排查设备、手机、网络和协议栈。

- 网络与路由器：
    - 手机连接 5 GHz Wi-Fi，而设备只支持 2.4 GHz。
    - 企业网或公共 Wi-Fi 需要额外认证。
    - 路由器限制设备数量、MAC 地址或网络访问。
    - 蜂窝网络或系统网络选择策略抢占路由。
    - SSID 或密码包含特殊字符、空格或超过设备支持的长度。
- 权限与系统：
    - 未授予蓝牙、定位或本地网络相关权限。
    - 用户拒绝系统蓝牙授权或蓝牙已关闭。
- APP 与 BLE：
    - 缺少断线重连和超时机制。
    - APP 切入后台后连接被系统挂起或断开。
    - 缺少配网进度通知，只能等待最终超时。
    - BLE 发送队列阻塞、回调丢失或状态机卡死。
- 设备端：
    - 服务发现、MTU 协商或特征订阅失败。
    - 固件无法处理粘包、断包或乱序。
    - Wi-Fi 扫描、认证或保存配置失败。

建议在配网入口前置权限说明，在关键步骤展示进度，并埋点记录授权、扫描、连接、MTU 协商、配网下发和设备回执等环节。

## 4. 为什么 BLE 与应用层都需要校验

BLE 链路层校验主要用于发现传输比特翻转，不能覆盖以下问题：

- 发送过快导致缓冲区溢出。
- 蓝牙芯片与主控芯片之间出现粘包或断包。
- 手机端乱序、丢帧或重传导致消息拼接错误。
- 上层协议字段或业务数据被错误解析。

应用层应采用分包序号校验、超时状态机和整包校验。例如：

- 每包携带消息 ID 和序号。
- 首包携带总长度、业务类型和整包校验值。
- 接收端缓存分包后按序组包。
- 超时后丢弃不完整数据并通知上层失败。
- 接收端对关键指令进行业务 ACK。

## 5. APP 端推荐的帧格式

- 尽量不使用 JSON，二进制格式解析更快、开销更小。
- 首帧携带元信息，后续帧携带包号。

首帧格式：

```text
[MsgID 1B][Seq 1B][TotalLen 2B][CRC16 2B][Payload]
```

后续帧格式：

```text
[MsgID 1B][Seq 1B][Payload]
```

Payload 长度应根据实际协商后的可写入长度扣除协议头和 ATT 报头。

- 不要使用 for 循环持续写入；应等待每次写入完成或设备回执后再发送下一包。
- 使用 Write Without Response 时，建议按约定分批发送，例如一次发送 4 至 8 包后等待设备回包，避免 MCU 缓冲区溢出。
- 接收端应维护 Buffer、校验序号、校验整包、处理超时，并响应业务 ACK。

## 6. iOS 与 Android 在 MTU 协商和写入时的差异

- Android：
    - 通常需要主动调用 `requestMtu(MTU)`。
    - ATT 报头计入可用长度计算，应用可写入长度需扣除对应报头。
    - Android 14 及以上部分版本或芯片方案可能直接协商到较高 MTU，即使 APP 请求了较低值；实际值应以协商回调为准。
    - `requestMtu()` 是异步 GATT 操作，应串行执行，并放在服务发现之后。
    - 部分旧固件不支持较大 MTU，协商到上限后可能断连，应按平台和设备能力设置合理 MTU。
- iOS：
    - CoreBluetooth 不需要 APP 手动发起常规 MTU 协商。
    - 可写入长度不包含 ATT 报头，需通过可写入容量或协商结果获取实际长度。
    - Write With Response 可能不会在所有芯片方案上协商并使用请求的最大 MTU。
    - 部分 ROM 不支持足够的 Long Write 支持，最终可用长度可能明显小于预期。
- 实际典型值会因设备、系统版本和协议栈而变化，Android 常见可协商到较高上限；iOS 设备实际可用长度也可能低至约 185 字节。

## 7. WithResponse 与 WithoutResponse 的差异

核心差异在于：Characteristic 写入后是否等待外设确认。

| 写入方式 | 是否等待 ACK | 可靠性 | 延迟 | 典型用途 |
| --- | --- | --- | --- | --- |
| WithResponse | 是 | 较高 | 较高 | 配网凭证、参数配置、控制指令、OTA |
| WithoutResponse | 否 | 较低 | 较低 | 高频传感器、IMU、坐标、心跳 |

### Android

- `PROPERTY_WRITE` 对应 WRITE WITH RESPONSE，应使用 `BluetoothGattCharacteristic.WRITE_TYPE_DEFAULT`。
- `PROPERTY_WRITE_NO_RESPONSE` 对应 WRITE WITHOUT RESPONSE，应使用 `BluetoothGattCharacteristic.WRITE_TYPE_NO_RESPONSE`。
- WithResponse 的写入完成可通过 `BluetoothGattCallback.onCharacteristicWrite()` 检查状态。
- WithoutResponse 不应把底层 API 调用成功视为外设已完成业务处理。
- 应根据 Characteristic 实际的 Properties 选择写入方式，不应假设所有特征支持相同写入类型。
- GATT 写入需要串行化；前一个写入未完成时不应继续发送同一通道的数据。
- 使用 WithoutResponse 时仍应限制发送频率，避免接收端队列和 MCU 缓冲区溢出。

### iOS

- 调用 `writeValue(_:for:type:)` 时，`.withResponse` 对应 Write Request，需要外设确认，并触发 `peripheral(_:didWriteValueFor:error:)` 回调。
- `.withoutResponse` 对应 Write Command，不等待外设响应，也不会通过业务回调确认接收结果。
- 使用 `CBPeripheralManager` 时，收到 `.withResponse` 请求后必须调用 `respond(to:withResult:)`；收到 `.withoutResponse` 写入时不回复响应。
- 可以发送前应检查 Characteristic 的 `properties`，确认设备支持 `.write` 或 `.writeWithoutResponse`。
- 使用 WithoutResponse 时，应检查 `peripheral.isReady(toSendWriteWithoutResponse)`；返回 false 时暂停发送，等待 `peripheralIsReady(toSendWriteWithoutResponse:)` 后再继续。

配网数据属于关键控制数据，建议优先使用 WithResponse，并通过超时、重试和业务 ACK 建立状态机。只有在确认设备具备高频接收能力且允许少量丢帧时，再选择 WithoutResponse。

## 8. BLE 通信管理模块的封装

建议将模块分为以下四层：

### 平台层

- 抹平 Android 和 iOS 的 API 差异。
- 统一蓝牙权限、系统状态和错误码处理。
- 提供标准化的扫描、连接、断线、发现服务和订阅接口。

### 核心调度层

- 管理 BLE 连接状态机。
- 使用串行指令队列控制 GATT 写入。
- 实现断线重连、超时和背压流控。

### 协议层

- 实现分包、组包、序号校验、CRC 校验和重传。
- 解码通知和设备回执。
- 管理消息映射和业务 ACK。

### 业务层

- 基于 BLE 通道实现配网、设备配置、固件升级等业务。
- 只暴露业务方法，不暴露底层 GATT 调用细节。

### 状态机

建议状态集合：

```text
IDLE -> CONNECTING -> DISCOVER_SERVICE -> REQUEST_MTU -> NOTIFY -> READY
```

- 除 `IDLE` 外的任一状态发生断线后，清理任务和待确认请求，再切换到 `IDLE`。
- `READY` 前的状态应串行等待，不应并发执行 GATT 操作。
- 状态转换应只由单一调度器管理，避免 APP 多处直接修改状态。

### 串行指令队列

Android 每次只允许一个主要 GATT 操作完成后，再执行下一个操作。写入未完成时继续调用会导致队列混乱、回调丢失或底层返回失败。

建议每个 GATT Task 包含：

- Task 类型：写入、读、订阅或 MTU 协商。
- 消息 ID 和优先级。
- Payload 和分包信息。
- 超时时间和重试次数。
- 完成回调和失败回调。

调度器每次取优先级最高的 Task 执行，并为任务设置超时：

- 收到正常回调后完成任务并释放队列。
- 发生超时后，根据重试次数决定重试或通知失败。
- 遇到底层明确返回失败时，立即完成任务并执行重试或错误处理。
- 遇到断线时清空当前队列和所有等待中的业务请求。

平台差异：

- Android 无论 WithResponse 还是 WithoutResponse，都应等待合适的 GATT 回调或发送窗口后再继续。
- iOS 使用 WithResponse 时等待 `didWriteValueFor` 回调。
- iOS 使用 WithoutResponse 时，检查 `isReady(toSendWriteWithoutResponse)`；不可发送时挂起队列，等待 `peripheralIsReady(toSendWriteWithoutResponse:)` 后继续。

### 业务请求映射

使用 `RequestMapper` 将消息 ID 映射到完成回调：

- 每次发送请求时注册消息 ID 和回调。
- 收到设备回执后，根据消息 ID 查找并执行回调。
- 收到断线通知后清空所有等待中的请求，避免回调永久挂起。
- 收到重复回执时忽略或去重，不重复执行业务回调。

### 断线重连策略

- 区分主动断线和非主动断线。
- 主动断线不应触发自动重连；APP 明确退出配网时清理资源。
- 被动断线应通过指数退避重连，并设置整体超时。
- Android 在断连后应调用 `BluetoothGatt.close()`，必要时停止扫描、重新扫描并建立连接。
- Android 的错误码 133 等不应直接视为永久故障，可结合退避、清理 GATT 和重新连接处理。
- iOS 没有 Android 的 `AUTO_CONNECT` 模式，重新连接前应建立重连状态机和超时机制。
- 重连成功后需重新发现服务、协商 MTU 和恢复通知订阅。
- 不要每次断线都立即无限重连，应限制最大重试次数并回报错误。

### iOS 后台保活

- 在工程中开启 BLE 后台模式。
- 扫描时优先使用明确的 Service UUID，减少系统唤醒范围。
- 后台唤醒后立即恢复配网状态并执行必要任务。
- 后台任务应设置短超时，并在完成或超时后及时结束。

1. Android 端高频出现的 status 133 错误、GATT 服务缓存未刷新，以及 iOS 后台蓝牙恢复（State Preservation and Restoration）在工程上具体有哪些处理细节？
- 133的主要原因，连接超时、曲柄泄露，或者传输不一致、射频资源争夺。主要的优化方案就是指定传输方式Transport LE，然后就是在收到133错误之后，需要先Disconnect、Close，delay 300ms，再去Connect。然后还有就是在连接的时候要先Stop Scan，再去Connect。
- Gatt服务或者未刷新，是因为安卓协议栈为了快速重连，在底层持久化了旧的协议栈（mac地址：协议）。当设备端进行升级后，MAC地址没有变，但是协议变了，就搜不到新的协议了。这时候就需要去进行反射掉Gatt的Refresh。
    - 针对调用时机，必须在连接的时候才能调Refresh，断联之后不能调Refresh。所以推荐的步骤是，先判断是否有需要的所有服务，如果没有的话，调Refresh，再调Disconnect，再调Close，Delay 300毫秒之后再调Connect。如果必须在同一次连接中扫描，就是在Refresh之后300毫秒再执行Discover Service操作。
用户在 APP 上点击“打开客厅吸顶灯”按钮，请求经由 APP -> 云端 -> MQTT -> 硬件 再原路返回状态，整个链路可能有 500ms~2s 延迟，甚至硬件离线。
点击开关按钮后，UI 状态应该什么时候改变？如果采用“先改 UI 再等回执”或“一直转圈等待回执”，各自有什么问题？
如何处理用户连续快速点击开关、或者控制超时未收到设备上报的边界场景？
如果出现多端同时控制（比如刚在 APP 点开灯，物理开关或家人也操作了）或者 MQTT 回执乱序到达，客户端的状态机和防闪烁逻辑具体怎么设计？
- 主要的解决方案有，一、防抖。二、加单调增的命令队列号。三是影子设备。四是主动查询。五是硬件端主动清空/同步。

