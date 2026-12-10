# PlanetX 积木 JSDoc 检测结果

检测日期：2026-11-18。源码及全部 8 份语言文件的说明已补齐；以下为补充后的复检结果。

## 检测范围与口径

- 扫描 `pxt.json` 中全部 5 个 TypeScript 源文件：`basic.ts`、`display.ts`、`wifi.ts`、`main.ts`、`dstemp.ts`。`main.ts` 为空。外部依赖包（包括 `pxt-PlanetX-AI`）不属于本仓库源码，未纳入。
- 按用户指定口径，只统计带 `//% block=...` 标注的 `export function`，排除类方法和未导出的函数；按“命名空间.函数名”匹配 JSDoc key，不使用 blockId 匹配。
- 本次纳入 83 个积木，其中 7 个标记为已弃用，保留在统计中。
- 命名空间分类标题、枚举下拉选项不作为独立功能积木计数。已与默认 `strings.json` 的 `|block` key 交叉核对，并排除不符合上述口径的条目。
- “已有说明”指对应 key 存在且内容为非空字符串；积木标题 `|block` 和参数 key 不替代函数本身的 JSDoc。源码说明指关联 `/** ... */` 中有非空描述。
- 参数采用函数签名中的全部参数（包括可选参数、回调参数），匹配 `函数全名|param|参数名`；不把类方法的隐式接收对象、积木标题中的虚拟占位符算作参数。缺少参数说明不等于缺少积木主说明。
- 本报告判断说明是否存在，不评价翻译质量，也不等同于验证 MakeCode 界面的实际显示或回退行为。

## 汇总

| 模块/源文件 | 导出积木数 | 源码有说明 | 源码缺说明 | 每份语言文件有说明 | 每份语言文件缺说明 |
| --- | --- | --- | --- | --- | --- |
| basic.ts | 50 | 50 | 0 | 50 | 0 |
| display.ts | 13 | 13 | 0 | 13 | 0 |
| wifi.ts | 20 | 20 | 0 | 20 | 0 |
| 合计 | 83 | 83 | 0 | 83 | 0 |

8 份语言文件的 key 集合完全一致，各有 260 个条目，均可正常解析，无重复 key、空值或空白说明。其中 83 个主说明条目对应本次纳入的积木，其余条目不计入本次积木覆盖数量。

| 语言 | JSDoc 文件 | 覆盖导出积木 | 缺少主说明 | 缺少参数说明 |
| --- | --- | --- | --- | --- |
| default | _locales/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |
| zh-CN | _locales/zh-CN/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |
| de | _locales/de/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |
| el | _locales/el/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |
| fr | _locales/fr/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |
| ko | _locales/ko/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |
| nb | _locales/nb/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |
| nl | _locales/nl/pxt-PlanetX-jsdoc-strings.json | 83 / 83 | 0 | 0 / 138 |

交叉结果：83 个积木在源码和全部语言文件中均有主说明；0 个两处均缺；0 个仅源码缺；0 个仅语言文件缺。

## 语言文件缺少说明的积木：0 个

核对 default、zh-CN、de、el、fr、ko、nb、nl 中的主说明 key。

| 完整 JSDoc key | 积木标题（中文标签） | 源码位置 | 状态 | 源码主说明 |
| --- | --- | --- | --- | --- |

无缺项。

## 语言文件已有说明、但源码缺少 JSDoc 的积木：0 个

| 完整 JSDoc key | 源码位置 |
| --- | --- |

无缺项。

## 83 个 export function 积木的完整核对清单

“8 份语言文件”一列的“全有 / 全缺”同时适用于所有已检查语言，未发现仅部分语言缺失的情况。参数说明缺项在源码和全部 8 份语言文件中完全一致，合并列出。

| 完整 JSDoc key | 源码位置 | 状态 | 源码主说明 | 8 份语言文件主说明 | 缺少说明的参数（源码及全部语言） |
| --- | --- | --- | --- | --- | --- |
| PlanetX_Basic.noiseSensor | [basic.ts:1302](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1302) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.lightSensor | [basic.ts:1415](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1415) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.soilHumidity | [basic.ts:1442](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1442) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.waterLevel | [basic.ts:1465](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1465) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.UVLevel | [basic.ts:1491](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1491) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.gasValue | [basic.ts:1516](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1516) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.Crash | [basic.ts:1533](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1533) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.ultrasoundSensor | [basic.ts:1558](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1558) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.PIR | [basic.ts:1626](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1626) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.PM25 | [basic.ts:1645](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1645) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.Dust | [basic.ts:1668](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1668) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.trackingSensor | [basic.ts:1713](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1713) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.TrackbitgetGray | [basic.ts:1756](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1756) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.TrackbitState | [basic.ts:1768](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1768) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.TrackbitChannelState | [basic.ts:1780](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1780) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.Trackbit_Init_Sensor_Val | [basic.ts:1811](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1811) | 已弃用 | 有 | 全有 | 无 |
| PlanetX_Basic.Trackbit_learn_fail_value | [basic.ts:1827](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1827) | 已弃用 | 有 | 全有 | 无 |
| PlanetX_Basic.TrackBit_get_offset | [basic.ts:1838](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1838) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.Trackbit_get_state_value | [basic.ts:1854](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1854) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.dht11Sensor | [basic.ts:1884](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1884) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.setData | [basic.ts:1962](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1962) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.readData | [basic.ts:1996](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:1996) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.bme280Sensor | [basic.ts:2031](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2031) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.onGesture | [basic.ts:2135](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2135) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.MLX90615tempe | [basic.ts:2168](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2168) | 已弃用 | 有 | 全有 | 无 |
| PlanetX_Basic.readColor | [basic.ts:2193](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2193) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.checkColor | [basic.ts:2300](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2300) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.readDataBlock | [basic.ts:2367](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2367) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.writeData | [basic.ts:2414](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2414) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.checkCard | [basic.ts:2436](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2436) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.dht20Sensor | [basic.ts:2474](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2474) | 已弃用 | 有 | 全有 | 无 |
| PlanetX_Basic.joystickval | [basic.ts:2512](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2512) | 已弃用 | 有 | 全有 | 无 |
| PlanetX_Basic.joystickkey | [basic.ts:2542](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2542) | 已弃用 | 有 | 全有 | 无 |
| PlanetX_Basic.trimpot | [basic.ts:2556](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2556) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.buttonCD | [basic.ts:2572](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2572) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.buttonEvent | [basic.ts:2634](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2634) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.motorFan | [basic.ts:2698](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2698) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.laserSensor | [basic.ts:2734](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2734) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.magnet | [basic.ts:2755](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2755) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.airPump | [basic.ts:2821](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2821) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.Relay | [basic.ts:2883](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2883) | 已弃用 | 有 | 全有 | 无 |
| PlanetX_Basic.setLoopFolder | [basic.ts:2903](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2903) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.folderPlay | [basic.ts:2926](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2926) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.setTracking | [basic.ts:2950](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2950) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.execute | [basic.ts:2971](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2971) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.setVolume | [basic.ts:2988](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:2988) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.MP3SetPort | [basic.ts:3009](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:3009) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.get_Attention_Value | [basic.ts:3375](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:3375) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.GetAnalogValue | [basic.ts:3554](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:3554) | 普通 | 有 | 全有 | 无 |
| PlanetX_Basic.Ds18b20Temp | [basic.ts:3660](D:/work/QC_MakeCode/pxt-PlanetX/basic.ts:3660) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.ledBrightness | [display.ts:295](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:295) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.matrixRefresh | [display.ts:325](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:325) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.matrixClear | [display.ts:337](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:337) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.matrixDraw | [display.ts:357](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:357) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.matrixEmoji | [display.ts:396](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:396) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.showUserText | [display.ts:460](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:460) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.showUserNumber | [display.ts:488](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:488) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.oledClear | [display.ts:500](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:500) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.tm1637Create | [display.ts:522](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:522) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.create | [display.ts:941](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:941) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.rgb | [display.ts:977](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:977) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.colors | [display.ts:987](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:987) | 普通 | 有 | 全有 | 无 |
| PlanetX_Display.hsl | [display.ts:1014](D:/work/QC_MakeCode/pxt-PlanetX/display.ts:1014) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.initWIFI | [wifi.ts:110](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:110) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.connectWifi | [wifi.ts:147](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:147) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.wifiState | [wifi.ts:169](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:169) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.setMQTT | [wifi.ts:215](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:215) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.connectMQTT | [wifi.ts:231](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:231) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.isMqttBrokerConnected | [wifi.ts:260](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:260) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.publishMqttMessage | [wifi.ts:278](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:278) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.breakMQTT | [wifi.ts:291](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:291) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.MqttEvent | [wifi.ts:309](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:309) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.connectThingSpeak | [wifi.ts:334](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:334) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.setData | [wifi.ts:355](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:355) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.uploadData | [wifi.ts:383](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:383) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.thingSpeakState | [wifi.ts:398](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:398) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.connectSmartiot | [wifi.ts:448](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:448) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.setSmartIotUploadData | [wifi.ts:478](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:478) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.uploadSmartIotData | [wifi.ts:507](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:507) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.smartiotState | [wifi.ts:526](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:526) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.iotSwitchEvent | [wifi.ts:539](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:539) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.setIFTTT | [wifi.ts:589](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:589) | 普通 | 有 | 全有 | 无 |
| PlanetX_IOT.postIFTTT | [wifi.ts:606](D:/work/QC_MakeCode/pxt-PlanetX/wifi.ts:606) | 普通 | 有 | 全有 | 无 |

参数汇总：本次纳入的积木共有 138 个签名参数，138 个已有说明，0 个缺少说明，涉及 0 个积木；源码与各语言文件的参数覆盖情况一致，未发现已有源码 @param 使用不存在的参数名。

## 本次补充内容与验证

- 源码：补齐 41 个积木的主说明和 121 个参数说明。
- 每份语言文件：新增 32 个积木主说明和 121 个参数说明；保留原有说明内容。
- 复检范围：83 个积木、138 个签名参数；类方法、未导出函数及无积木标注的辅助函数不计入。
- 检查 JSON 解析、重复 key、空白值、各语言 key 集合、参数名及源码覆盖；对比修改前后代码 token 和 //% 积木元数据，均未改变。
