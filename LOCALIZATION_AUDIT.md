# 翻译审查清单

> 修复状态（2026-11-17）：已对齐当前源积木及参数，7 种语言均覆盖 311 个公共标签和 107 条帮助说明。新增 de/fr/ko/nb 帮助文件并登记到 pxt.json；保留 nb 的 AI 镜头译文。下文保留修复前的审查快照，行号和问题描述不代表修复后的文件状态。验证方法见 [tests/localization.md](tests/localization.md)。

检查日期：2026-11-17。范围：`_locales` 全部 12 个 JSON 文件、7 个语言目录，并与当前 `basic.ts`、`display.ts`、`wifi.ts`、`dstemp.ts`、`main.ts` 的导出 API 定义核对。未修改翻译或业务代码。

方法：检查 JSON 和重复键，读取全部现有译文，核对当前 MakeCode API 的积木文本、参数、展开符和键名。根目录英文模板已过期，不能单独作为正确性标准。端口名、数字、图标、产品名、单位、RGB/MQTT 等缩写，以及各语言本来同形的词，不计作未翻译。措辞润色与明确错误分开列出。

12 个 JSON 均能解析，未发现重复键。以下是静态审查；参数差异存在显示/绑定风险，未逐个打开 MakeCode 各语言界面验证实际表现。依赖包 PlanetX_AILens 的 API 未从网络取回，因此其键名有效性不做定论。

## 需要优先处理的结构问题

| 语言/行 | 键名 | 问题 |
|---|---|---|
| zh-CN:85 | PlanetX_Basic.Trackbit_learn_fail_value\|block | %value 应为 %val。此函数已标记 deprecated，但旧项目仍可能使用。 |
| zh-CN:184 | PlanetX_Display.create\|block | %pin 应为 %Rjpin，与当前函数参数不匹配。 |
| zh-CN:212 | PlanetX_IOT.thingSpeakState\|block | %Statee 是错字；源注解为 %State，函数参数实际为 state，需一并统一。 |
| el:113 | PlanetX_Basic.magnet\|block | $laserstate 应为 $magnetstate，复制了激光模块的参数名。 |
| el:20 | PlanetX_Basic.DHT11_state.DHT11_temperatre_C\|block | 键名 temperatre 拼错；当前 API 是 DHT11_temperature_C，此翻译无法匹配。 |
| el:35 | PlanetX_Basic.Distance_Unit_List.Distance_Unit_inch\|block | 当前 API 为 Distance_Unit_foot（英尺），此处仍为旧 inch（英寸）键，需同时修正键名和单位译文。 |
| ko:51 | PlanetX_Basic.MLX90615tempe\|block | %target 被翻成“% 대상”，参数名丢失。此函数已标记 deprecated。 |
| ko:86 | PlanetX_Basic.Trackbit_learn_fail_value\|block | %value 应为 %val。此函数已标记 deprecated。 |
| ko:211 | PlanetX_IOT.setData\|block | 仅保留 %write_api_key、%n1，丢失 %n2～%n8 和展开分隔符 \|\|。 |
| ko:116 | PlanetX_Basic.motorFan\|block | 丢失 \|\|，并把百分号转义写法改成裸 %；应保持积木展开结构和百分号字面量语法。 |
| ko:185 | PlanetX_Display.ledBrightness\|block | 百分号变成裸 %，且 $ledstate 改为 %ledstate；应保持源定义的标记并检查实际显示。 |
| el:194 | PlanetX_IOT.MqttEvent\|block | 沿用旧签名，缺少 %qos，并把作为输入的 %topic 写成 $topic。 |
| nl:257 | PlanetX_IOT.MqttEvent\|block | 沿用旧签名，缺少 %qos，并把作为输入的 %topic 写成 $topic。 |

其他标记差异也应统一：中文 `folderPlay`、`setLoopFolder`、`laserSensor`、`magnet`；韩文 `MP3SetPort`、`TM1637LEDs.showDP`、`showUserNumber`，存在 `$参数` 与 `%参数` 的互换。它们不是自然语言翻译对象，不应随意改动；实际影响需按对应 field editor/handler 检查。

## 跨语言缺项与英文模板问题

- 气泵：`de/el/fr/ko/nb` 的整条积木仍为英文，`nl` 缺少积木键；仅 `zh-CN` 已译为气泵。此前把 water pump 改成 air pump 只更正了英语名称，没有完成这些语言的本地化。
- 气泵帮助：只有中文文件有对应译文；`el/nl` 的帮助文件缺 `PlanetX_Basic.airPump`；`de/fr/ko/nb` 整个帮助翻译文件缺失。
- 共同缺少 14 个导出枚举选项的翻译：`ButtonState.on/off`、`ButtonEventSrouse` 的 left1/right1/left2/right2/select/start、`ButtonEventState.Button_off/on`、`Vibration.Vibration_off/on`、`SmartIotSwitchState.on/off`。这些是源码导出的标签，部分是否显示取决于相关 API 使用情况。
- 根目录英文积木模板缺少新 MQTT 接口 `isMqttBrokerConnected`、`publishMqttMessage`，以及 `setSmartIotUploadData`、`uploadSmartIotData` 等键，仍保留多项旧接口键。希腊语、荷兰语也存在类似版本落后。
- 英文模板的 `MqttEvent` 缺少 QoS；德语、法语、韩语和中文的该条反而已跟上当前 API，不能按旧模板删掉它们的 QoS。
- 英文模板/荷兰语保留 `{id:subcategory}SmartIot`，当前源码使用 `SmartIoT`；应统一键名大小写。品牌文字本身无需翻译。

## 各语言逐项清单

### de — 德语

积木文件：[_locales/de/pxt-PlanetX-strings.json](_locales/de/pxt-PlanetX-strings.json)，现有 249 条。

**明确英文残留：4 条**（含仍留在文件中的旧 API 条目；不代表全部语言质量问题）。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 114 | PlanetX_Basic.airPump\|block | air pump module %Rjpin toggle to $operation \|\| duration %duration seconds |
| 122 | PlanetX_Basic.playType.Play\|block | Play |
| 225 | {id:group}Basic | Basic |
| 239 | {id:subcategory}Input | Input |

**部分翻译/术语待统一。** 以下条目含普通英文标签、代码式文字或不必要的英文说明。产品名和标准缩写可保留，优先翻译 filename、repeatList、Field、Write API key、Topic、userToken 等标签。某些借词在当地可接受，因此此表属于改进清单，不全部判为硬错误。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 19 | PlanetX_Basic.Crash\|block | Crash Sensor %Rjpin ist gedrückt |
| 52 | PlanetX_Basic.MLX90615tempe\|block | MLX90615 Infra Temp Sensor IIC Port %target Einheit %Unit |
| 84 | PlanetX_Basic.Trackbit_Init_Sensor_Val\|block | Trackbit Init_Sensor_Val Kanal %channel Erkennungsziel %detect_target Wert |
| 104 | PlanetX_Basic.buttonCD\|block | Button %Rjpin %button ist gedrückt |
| 105 | PlanetX_Basic.buttonEvent\|block | wenn Button %Rjpin %button gedrückt |
| 111 | PlanetX_Basic.folderPlay\|block | mp3 im Ordner abspielen:$folderNum filename:$fileNum \|\| repeatList: $myAns |
| 129 | PlanetX_Basic.setTracking\|block | spielen der mp3s in Reihenfolge von:%tracking \|\| repeatList: $myAns |
| 124 | PlanetX_Basic.readColor\|block | Farbsensor IIC Port Farbe HUE(0~360) |
| 175 | PlanetX_Display.TM1637LEDs.showDP\|block | %display\|DotPoint bei %bit\|zeigen $show |
| 180 | PlanetX_Display.hsl\|block | hue %h\|Sättigung %s\|Leuchtkraft %l |
| 190 | PlanetX_Display.tm1637Create\|block | verbinde 4-Digit Display \|Pin %pin\| |
| 200 | PlanetX_IOT.connectWifi\|block | verbinde Wifi SSID = %ssid\|KEY = %pw |
| 202 | PlanetX_IOT.postIFTTT\|block | sende IFTTT mit\|value1:%value value2:%value2 value3:%value3 |
| 204 | PlanetX_IOT.setData\|block | Daten zum Senden von ThingSpeak einstellen \| Write API key = %write_api_key\|Field 1 = %n1\|\|Field 2 = %n2\|Field 3 = %n3\|Field 4 = %n4\|Field 5 = %n5\|Field 6 = %n6\|Field 7 = %n7\|Field 8 = %n8 |
| 205 | PlanetX_IOT.setIFTTT\|block | setze IFTTT Schlüssel:%key event:%event |
| 206 | PlanetX_IOT.setMQTT\|block | Setze MQTT client config\|scheme: %scheme clientID: %clientID username: %username password: %password path: %path |
| 209 | PlanetX_IOT.subMQTT\|block | anmelden $topic=variables_get(topic) with Qos: %qos |
| 241 | PlanetX_IOT.connectSmartiot\|block | Mit der SmartIoT-Plattform verbinden, indem userToken: %userToken Topic: %topic verwendet wird |
| 221 | {id:group}7-Seg 4-Dig LED Nixietube | 7-Seg 4-Dig LED Nixietube |

**含义与措辞问题。**

| 行 | 键名 | 说明 |
|---|---|---|
| 91 | PlanetX_Basic.joystickkey\|block | Schlüssel 是钥匙/密钥，此处是摇杆按键，应使用 Taste 或相应按键状态表述。 |
| 123 | PlanetX_Basic.playType.Stop\|block | 建议统一德语播放控制术语，Stop 可改为 Stopp/Stoppen；不把 Pause、Cyan 等德语同形词列为漏译。 |

**当前源码中有、此文件缺少的文字标签：17 条。** 已排除纯数字、符号、端口编号、命名空间品牌标识等无需翻译内容；这里是键覆盖缺口，含导出枚举与已弃用 API，不是未翻译百分比。

| 缺失键 | 当前源码英文 |
|---|---|
| PlanetX_Basic.ButtonState.on\|block | on |
| PlanetX_Basic.ButtonState.off\|block | off |
| PlanetX_Basic.magnet\|block | magnet %Rjpin toggle to $magnetstate |
| PlanetX_Basic.ButtonEventSrouse.Button_Left1\|block |  left1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right1\|block | right1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Left2\|block | left2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right2\|block | right2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Sele\|block | select |
| PlanetX_Basic.ButtonEventSrouse.Button_Star\|block | start |
| PlanetX_Basic.ButtonEventState.Button_off\|block | off |
| PlanetX_Basic.ButtonEventState.Button_on\|block | on |
| PlanetX_Basic.Vibration.Vibration_off\|block | off |
| PlanetX_Basic.Vibration.Vibration_on\|block | on |
| PlanetX_Basic.ValType.DS18B20_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.ValType.DS18B20_temperature_F\|block | temperature(℉) |
| PlanetX_IOT.SmartIotSwitchState.on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.off\|block | off |

**现存但不匹配当前本地导出积木的键。** 应核对历史兼容需求后更新或清理；非导出函数与旧 API 不应当算作现用功能已翻译。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 197 | PlanetX_IOT.brokerState\|block | MQTT Broker Verbindung %State |
| 203 | PlanetX_IOT.sendmesMQTT\|block | sende %mes zu $topic=variables_get(topic) Qos %qos |
| 207 | PlanetX_IOT.stateList.off\|block | aus |
| 208 | PlanetX_IOT.stateList.on\|block | ein |
| 209 | PlanetX_IOT.subMQTT\|block | anmelden $topic=variables_get(topic) with Qos: %qos |
| 211 | PlanetX_IOT.unsubMQTT\|block | abmelden $topic=variables_get(topic) |
| 242 | PlanetX_IOT.disconnectSmartiot\|block | Verbindung zur SmartIoT-Plattform trennen |

**帮助说明：缺少 `pxt-PlanetX-jsdoc-strings.json` 文件。** 本语言没有独立的本地帮助翻译，应补齐现用 API 的帮助。

### el — 希腊语

积木文件：[_locales/el/pxt-PlanetX-strings.json](_locales/el/pxt-PlanetX-strings.json)，现有 245 条。

**明确英文残留：39 条**（含仍留在文件中的旧 API 条目；不代表全部语言质量问题）。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 50 | PlanetX_Basic.GestureType.Wave\|block | Wave |
| 51 | PlanetX_Basic.MLX90615tempe\|block | MLX90615 Infra Temp sensor IIC port %target Unit %Unit |
| 83 | PlanetX_Basic.Trackbit_Init_Sensor_Val\|block | Trackbit Init_Sensor_Val channel %channel detection target %detect_target value |
| 86 | PlanetX_Basic.Trackbit_learn_fail_value\|block | Set Trackbit learn fail value %val |
| 87 | PlanetX_Basic.TrackBit_get_offset\|block | Trackbit sensor offset value |
| 88 | PlanetX_Basic.Trackbit_get_state_value\|block | Get a Trackbit state value |
| 89 | PlanetX_Basic.joystickval\|block | joystick sensor %state value |
| 90 | PlanetX_Basic.joystickkey\|block | joystick sensor %key key |
| 114 | PlanetX_Basic.airPump\|block | air pump module %Rjpin toggle to $operation \|\| duration %duration seconds |
| 161 | PlanetX_Display.NeoPixelMode.RGB_RGB\|block | RGB (RGB format) |
| 162 | PlanetX_Display.NeoPixelMode.RGB\|block | RGB (GRB format) |
| 165 | PlanetX_Display.Strip.rotate\|block | %strip\|rotate pixels by %offset |
| 166 | PlanetX_Display.Strip.setBrightness\|block | %strip\|set brightness %brightness |
| 167 | PlanetX_Display.Strip.setPixelColor\|block | %strip\|set pixel color at %pixeloffset\|to %rgb=neopixel_colors |
| 168 | PlanetX_Display.Strip.shift\|block | %strip\|shift pixels by %offset |
| 169 | PlanetX_Display.Strip.showColor\|block | %strip\|show color %rgb=neopixel_colors |
| 170 | PlanetX_Display.Strip.showRainbow\|block | %strip\|show rainbow from %startHue\|to %endHue |
| 171 | PlanetX_Display.Strip.show\|block | %strip\|show |
| 172 | PlanetX_Display.TM1637LEDs.clear\|block | clear display %display |
| 173 | PlanetX_Display.TM1637LEDs.showDP\|block | %display\|DotPoint at %bit\|show $show |
| 174 | PlanetX_Display.TM1637LEDs.showNumber\|block | %display\|show number\|%num |
| 175 | PlanetX_Display.TM1637LEDs.showbit\|block | %display\|show single number\|%num\|at digit\|%bit |
| 178 | PlanetX_Display.hsl\|block | hue %h\|saturation %s\|luminosity %l |
| 194 | PlanetX_IOT.MqttEvent\|block | When $topic have new $message |
| 195 | PlanetX_IOT.breakMQTT\|block | Disconnect from broker |
| 196 | PlanetX_IOT.brokerState\|block | MQTT broker connection %State |
| 197 | PlanetX_IOT.connectMQTT\|block | connect MQTT broker host: %host port: %port reconnect: $reconnect |
| 198 | PlanetX_IOT.connectThingSpeak\|block | connect thingspeak |
| 201 | PlanetX_IOT.postIFTTT\|block | post IFTTT with\|value1:%value value2:%value2 value3:%value3 |
| 202 | PlanetX_IOT.sendmesMQTT\|block | send %mes to $topic=variables_get(topic) Qos %qos |
| 203 | PlanetX_IOT.setData\|block | set data to send ThingSpeak \| Write API key = %write_api_key\|Field 1 = %n1\|\|Field 2 = %n2\|Field 3 = %n3\|Field 4 = %n4\|Field 5 = %n5\|Field 6 = %n6\|Field 7 = %n7\|Field 8 = %n8 |
| 204 | PlanetX_IOT.setIFTTT\|block | set IFTTT key:%key event:%event |
| 205 | PlanetX_IOT.setMQTT\|block | Set MQTT client config\|scheme: %scheme clientID: %clientID username: %username password: %password path: %path |
| 208 | PlanetX_IOT.subMQTT\|block | subscribe $topic=variables_get(topic) with Qos: %qos |
| 209 | PlanetX_IOT.thingSpeakState\|block | ThingSpeak connected %State |
| 210 | PlanetX_IOT.unsubMQTT\|block | unsubscribe $topic=variables_get(topic) |
| 211 | PlanetX_IOT.uploadData\|block | Upload data to ThingSpeak |
| 217 | {id:group}7-Seg 4-Dig LED Nixietube | 7-Seg 4-Dig LED Nixietube |
| 218 | {id:group}8*16 Matrix | 8*16 Matrix |

**部分翻译/术语待统一。** 以下条目含普通英文标签、代码式文字或不必要的英文说明。产品名和标准缩写可保留，优先翻译 filename、repeatList、Field、Write API key、Topic、userToken 等标签。某些借词在当地可接受，因此此表属于改进清单，不全部判为硬错误。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 57 | PlanetX_Basic.Relay\|block | Relay %Rjpin Θέσε σε %Relaystate |
| 113 | PlanetX_Basic.magnet\|block | magnet %Rjpin Θέσε σε $laserstate |
| 110 | PlanetX_Basic.folderPlay\|block | Παίξε απο το mp3 στο φάκελο:$folderNum filename:$fileNum \|\| repeatList: $myAns |
| 129 | PlanetX_Basic.setTracking\|block | παίξε το mp3 με τη σειρά:%tracking \|\| επανάληψη: $myAns |
| 179 | PlanetX_Display.ledBrightness\|block | LED %Rjpin Θέσε σε $ledstate \|\| brightness %brightness \% |
| 200 | PlanetX_IOT.initWIFI\|block | Όρισε το στοιχείο Wifi στην θύρα %Rjpin Baud rate %baudrate |
| 237 | PlanetX_IOT.connectSmartiot\|block | Σύνδεση στην πλατφόρμα SmartIoT χρησιμοποιώντας userToken: %userToken Topic: %topic |

**含义与措辞问题。**

| 行 | 键名 | 说明 |
|---|---|---|
| 164 | PlanetX_Display.Strip.range\|block | 译文使用“从 start 到 length”，把长度误写成终点；应说明从 start 起、包含 length 颗 LED。 |
| 28 | PlanetX_Basic.DataUnit.Weekday\|block | Καθημερινή 偏向工作日/日常，RTC 此项表示星期几，建议改为 ημέρα της εβδομάδας。 |
| 226 | {id:group}IIC Port | Θύρε 拼写不完整，应使用合适的 θύρα/θύρες。 |

**当前源码中有、此文件缺少的文字标签：23 条。** 已排除纯数字、符号、端口编号、命名空间品牌标识等无需翻译内容；这里是键覆盖缺口，含导出枚举与已弃用 API，不是未翻译百分比。

| 缺失键 | 当前源码英文 |
|---|---|
| PlanetX_Basic.Distance_Unit_List.Distance_Unit_foot\|block | foot |
| PlanetX_Basic.DHT11_state.DHT11_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.ButtonState.on\|block | on |
| PlanetX_Basic.ButtonState.off\|block | off |
| PlanetX_Basic.ButtonEventSrouse.Button_Left1\|block |  left1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right1\|block | right1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Left2\|block | left2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right2\|block | right2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Sele\|block | select |
| PlanetX_Basic.ButtonEventSrouse.Button_Star\|block | start |
| PlanetX_Basic.ButtonEventState.Button_off\|block | off |
| PlanetX_Basic.ButtonEventState.Button_on\|block | on |
| PlanetX_Basic.Vibration.Vibration_off\|block | off |
| PlanetX_Basic.Vibration.Vibration_on\|block | on |
| PlanetX_Basic.get_Attention_Value\|block | Joystick button %value_level is pressed |
| PlanetX_Basic.GetAnalogValue\|block | Joystick rocker value of %value_A |
| PlanetX_Basic.ValType.DS18B20_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.ValType.DS18B20_temperature_F\|block | temperature(℉) |
| PlanetX_Basic.Ds18b20Temp\|block | value of DS18B20 %state at pin %Rjpin |
| PlanetX_IOT.isMqttBrokerConnected\|block | MQTT broker is connected |
| PlanetX_IOT.publishMqttMessage\|block | publish %msg to Topic:%topic with Qos:%qos |
| PlanetX_IOT.SmartIotSwitchState.on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.off\|block | off |

**现存但不匹配当前本地导出积木的键。** 应核对历史兼容需求后更新或清理；非导出函数与旧 API 不应当算作现用功能已翻译。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 20 | PlanetX_Basic.DHT11_state.DHT11_temperatre_C\|block | θερμοκρασία(℃) |
| 35 | PlanetX_Basic.Distance_Unit_List.Distance_Unit_inch\|block | ίντσα |
| 196 | PlanetX_IOT.brokerState\|block | MQTT broker connection %State |
| 202 | PlanetX_IOT.sendmesMQTT\|block | send %mes to $topic=variables_get(topic) Qos %qos |
| 206 | PlanetX_IOT.stateList.off\|block | Κλειστό |
| 207 | PlanetX_IOT.stateList.on\|block | Ανοιχτό |
| 208 | PlanetX_IOT.subMQTT\|block | subscribe $topic=variables_get(topic) with Qos: %qos |
| 210 | PlanetX_IOT.unsubMQTT\|block | unsubscribe $topic=variables_get(topic) |
| 238 | PlanetX_IOT.disconnectSmartiot\|block | Αποσύνδεση από την πλατφόρμα SmartIoT |

**帮助说明：[_locales/el/pxt-PlanetX-jsdoc-strings.json](_locales/el/pxt-PlanetX-jsdoc-strings.json)，70 条。**

5 条帮助仍为英文（其中部分为旧接口/内部方法）。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 26 | PlanetX_Display.TM1637LEDs._stop | Stop |
| 59 | PlanetX_IOT.postIFTTT | post ifttt |
| 62 | PlanetX_IOT.setIFTTT | set ifttt |
| 64 | PlanetX_IOT.subMQTT | subscribe |
| 66 | PlanetX_IOT.unsubMQTT | unsubscribe |

缺少 airPump 帮助；TrackbitgetGray 帮助只写数值范围，漏了读取灰度值的用途。breakMQTT 帮助写成“发送消息”，实际应为断开连接。

### fr — 法语

积木文件：[_locales/fr/pxt-PlanetX-strings.json](_locales/fr/pxt-PlanetX-strings.json)，现有 246 条。

**明确英文残留：1 条**（含仍留在文件中的旧 API 条目；不代表全部语言质量问题）。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 134 | PlanetX_Basic.airPump\|block | air pump module %Rjpin toggle to $operation \|\| duration %duration seconds |

**部分翻译/术语待统一。** 以下条目含普通英文标签、代码式文字或不必要的英文说明。产品名和标准缩写可保留，优先翻译 filename、repeatList、Field、Write API key、Topic、userToken 等标签。某些借词在当地可接受，因此此表属于改进清单，不全部判为硬错误。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 119 | PlanetX_Basic.MLX90615tempe\|block | Capteur MLX90615 Temp Infra port IIC %target Unit %Unit |
| 120 | PlanetX_Basic.readColor\|block | Valeur couleur HUE port IIC (0~360) |
| 215 | PlanetX_IOT.postIFTTT\|block | Poster à IFTTT avec\|value1:%value value2:%value2 value3:%value3 |
| 238 | PlanetX_IOT.connectSmartiot\|block | Se connecter à la plateforme SmartIoT en utilisant userToken: %userToken Topic: %topic |

**含义与措辞问题。**

| 行 | 键名 | 说明 |
|---|---|---|
| 69 | PlanetX_Basic.GestureType.Wave\|block | Vague 表示波浪，此处手势是挥手，建议改为 geste de la main 等明确表述。 |
| 144 | PlanetX_Basic.Ds18b20Temp\|block | “sur %state valeur %Rjpin”把温度选项和接口号的语义对调，应表示接口 %Rjpin 上的 %state 温度值。 |
| 110 | PlanetX_Basic.Trackbit_Init_Sensor_Val\|block | 写成检测灵敏度，源函数返回选定目标的灰度初始值，建议改为读取初始灰度值。 |
| 139 | PlanetX_Basic.execute\|block | Fichier MP3 是 MP3 文件，参数实际为播放/暂停/停止等操作，应标明播放控制。 |

**当前源码中有、此文件缺少的文字标签：14 条。** 已排除纯数字、符号、端口编号、命名空间品牌标识等无需翻译内容；这里是键覆盖缺口，含导出枚举与已弃用 API，不是未翻译百分比。

| 缺失键 | 当前源码英文 |
|---|---|
| PlanetX_Basic.ButtonState.on\|block | on |
| PlanetX_Basic.ButtonState.off\|block | off |
| PlanetX_Basic.ButtonEventSrouse.Button_Left1\|block |  left1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right1\|block | right1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Left2\|block | left2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right2\|block | right2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Sele\|block | select |
| PlanetX_Basic.ButtonEventSrouse.Button_Star\|block | start |
| PlanetX_Basic.ButtonEventState.Button_off\|block | off |
| PlanetX_Basic.ButtonEventState.Button_on\|block | on |
| PlanetX_Basic.Vibration.Vibration_off\|block | off |
| PlanetX_Basic.Vibration.Vibration_on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.off\|block | off |

**现存但不匹配当前本地导出积木的键。** 应核对历史兼容需求后更新或清理；非导出函数与旧 API 不应当算作现用功能已翻译。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 239 | PlanetX_IOT.disconnectSmartiot\|block | Déconnecter de la plateforme SmartIoT |

**帮助说明：缺少 `pxt-PlanetX-jsdoc-strings.json` 文件。** 本语言没有独立的本地帮助翻译，应补齐现用 API 的帮助。

### ko — 韩语

积木文件：[_locales/ko/pxt-PlanetX-strings.json](_locales/ko/pxt-PlanetX-strings.json)，现有 253 条。

**明确英文残留：3 条**（含仍留在文件中的旧 API 条目；不代表全部语言质量问题）。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 114 | PlanetX_Basic.airPump\|block | air pump module %Rjpin toggle to $operation \|\| duration %duration seconds |
| 191 | PlanetX_Display.rgb\|block | red %red\|green %green\|blue %blue |
| 35 | PlanetX_Basic.Distance_Unit_List.Distance_Unit_foot\|block | feet |

**部分翻译/术语待统一。** 以下条目含普通英文标签、代码式文字或不必要的英文说明。产品名和标准缩写可保留，优先翻译 filename、repeatList、Field、Write API key、Topic、userToken 等标签。某些借词在当地可接受，因此此表属于改进清单，不全部判为硬错误。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 51 | PlanetX_Basic.MLX90615tempe\|block | MLX90615 Infra Temp 센서 IIC 포트% 대상 유닛 %Unit |
| 116 | PlanetX_Basic.motorFan\|block | 모터 팬 %Rjpin $fanstate를 전환하고 속도 speed %speed % 설정 |
| 124 | PlanetX_Basic.readColor\|block | 컬러 센서 I2C 포트 색상 HUE(0~360) |
| 192 | PlanetX_Display.showUserNumber\|block | OLED에 $line\|number 줄에 %n 보여주기 |
| 193 | PlanetX_Display.showUserText\|block | OLED에 %line\|text 줄에 %text  |
| 194 | PlanetX_Display.tm1637Create\|block | 4-Digit 디스플레이 \|pin %pin\|에 연결 |
| 205 | PlanetX_IOT.publishMqttMessage\|block | %msg를 Topic:%topic with Qos:%qos에 게시합니다 |
| 213 | PlanetX_IOT.setMQTT\|block | MQTT 클라이언트 구성 설정하기 통신: %scheme 클라이언트 ID: %clientID 유저이름: %username 비밀번호: %password path: %path |
| 245 | PlanetX_IOT.connectSmartiot\|block | SmartIoT 플랫폼에 userToken: %userToken Topic: %topic 을 사용하여 연결 |

**含义与措辞问题。**

| 行 | 键名 | 说明 |
|---|---|---|
| 28 | PlanetX_Basic.DataUnit.Weekday\|block | 주 表示周；此处表示星期几，应为 요일。 |
| 136 | PlanetX_Basic.get_Attention_Value\|block | 오른쪽에 있는 表示在右侧，丢失“按键被按下”的含义，应使用 눌림 等表述；源积木参数命名也需先修复。 |
| 179 | PlanetX_Display.TM1637LEDs.showDP\|block | 没有明确小数点，建议使用 소수점，说明指定位置的小数点显示/隐藏。 |
| 170 | PlanetX_Display.Strip.range\|block | 省略了 length 是 LED 数量/长度的说明，语句不完整。 |
| 181 | PlanetX_Display.TM1637LEDs.showbit\|block | 将数码管位数写成 비트（bit），应表达第几位数字。 |

**当前源码中有、此文件缺少的文字标签：14 条。** 已排除纯数字、符号、端口编号、命名空间品牌标识等无需翻译内容；这里是键覆盖缺口，含导出枚举与已弃用 API，不是未翻译百分比。

| 缺失键 | 当前源码英文 |
|---|---|
| PlanetX_Basic.ButtonState.on\|block | on |
| PlanetX_Basic.ButtonState.off\|block | off |
| PlanetX_Basic.ButtonEventSrouse.Button_Left1\|block |  left1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right1\|block | right1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Left2\|block | left2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right2\|block | right2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Sele\|block | select |
| PlanetX_Basic.ButtonEventSrouse.Button_Star\|block | start |
| PlanetX_Basic.ButtonEventState.Button_off\|block | off |
| PlanetX_Basic.ButtonEventState.Button_on\|block | on |
| PlanetX_Basic.Vibration.Vibration_off\|block | off |
| PlanetX_Basic.Vibration.Vibration_on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.off\|block | off |

**现存但不匹配当前本地导出积木的键。** 应核对历史兼容需求后更新或清理；非导出函数与旧 API 不应当算作现用功能已翻译。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 202 | PlanetX_IOT.brokerState\|block | MQTT 브로커 연결 %state |
| 210 | PlanetX_IOT.sendmesMQTT\|block | Qos %qos $topic으로 %mes 보내기 |
| 214 | PlanetX_IOT.stateList.off\|block | 끄기 |
| 215 | PlanetX_IOT.stateList.on\|block | 켜기 |
| 216 | PlanetX_IOT.subMQTT\|block | Qos: %qos $topic에 구독하기 |
| 218 | PlanetX_IOT.unsubMQTT\|block | $topic 구독해제하기 |
| 246 | PlanetX_IOT.disconnectSmartiot\|block | SmartIoT 플랫폼과의 연결 해제 |

**帮助说明：缺少 `pxt-PlanetX-jsdoc-strings.json` 文件。** 本语言没有独立的本地帮助翻译，应补齐现用 API 的帮助。

### nb — 挪威语 Bokmål

积木文件：[_locales/nb/pxt-PlanetX-strings.json](_locales/nb/pxt-PlanetX-strings.json)，现有 112 条。

112 条中有 103 条是 PlanetX_AILens 命名空间，另有其分类键及 7 个分组键；本扩展 Basic/Display/IOT 命名空间仅有气泵 1 条，而且仍是英文。这不是完整的 PlanetX 基础模块挪威语包。AI 镜头条目可能用于依赖包，不直接判为多余或应删除。

**明确英文残留：6 条**（含仍留在文件中的旧 API 条目；不代表全部语言质量问题）。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 104 | PlanetX_Basic.airPump\|block | air pump module %Rjpin toggle to $operation \|\| duration %duration seconds |
| 10 | PlanetX_AILens.Cardstatus.ID\|block | Card ID |
| 22 | PlanetX_AILens.Colorstatus.ID\|block | Color ID |
| 28 | PlanetX_AILens.Facestatus.ID\|block | Face ID |
| 43 | PlanetX_AILens.Linestatus.len\|block | Len |
| 44 | PlanetX_AILens.Linestatus.width\|block | Width |

**含义与措辞问题。**

| 行 | 键名 | 说明 |
|---|---|---|
| 92 | PlanetX_AILens.otherCards.pen\|block | 键名 pen 对应笔，当前 Blyant 是铅笔。需对照 AI 镜头实际卡片确认应是 penn 还是保留铅笔，不直接判定硬件卡片名称。 |

**当前源码中有、此文件缺少的文字标签：169 条。** 已排除纯数字、符号、端口编号、命名空间品牌标识等无需翻译内容；这里是键覆盖缺口，含导出枚举与已弃用 API，不是未翻译百分比。

| 缺失键 | 当前源码英文 |
|---|---|
| PlanetX_Basic.targetList.human_body\|block | Human body |
| PlanetX_Basic.targetList.environment\|block | Environment |
| PlanetX_Basic.playType.Play\|block | Play |
| PlanetX_Basic.playType.Stop\|block | Stop |
| PlanetX_Basic.playType.PlayNext\|block | PlayNext |
| PlanetX_Basic.playType.PlayPrevious\|block | PlayPrevious |
| PlanetX_Basic.playType.Pause\|block | Pause |
| PlanetX_Basic.TrackBit_gray.One\|block | line |
| PlanetX_Basic.TrackBit_gray.Two\|block | background |
| PlanetX_Basic.Distance_Unit_List.Distance_Unit_foot\|block | foot |
| PlanetX_Basic.RelayStateList.On\|block | NC\|Close NO\|Open |
| PlanetX_Basic.RelayStateList.Off\|block | NC\|Open NO\|Close |
| PlanetX_Basic.BME280_state.BME280_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.BME280_state.BME280_humidity\|block | humidity(0~100) |
| PlanetX_Basic.BME280_state.BME280_pressure\|block | pressure(hPa) |
| PlanetX_Basic.BME280_state.BME280_altitude\|block | altitude(M) |
| PlanetX_Basic.DHT11_state.DHT11_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.DHT11_state.DHT11_humidity\|block | humidity(0~100) |
| PlanetX_Basic.DHT20_state.DHT20_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.DHT20_state.DHT20_humidity\|block | humidity(0~100) |
| PlanetX_Basic.GestureType.None\|block | None |
| PlanetX_Basic.GestureType.Right\|block | Right |
| PlanetX_Basic.GestureType.Left\|block | Left |
| PlanetX_Basic.GestureType.Down\|block | Down |
| PlanetX_Basic.GestureType.Forward\|block | Forward |
| PlanetX_Basic.GestureType.Backward\|block | Backward |
| PlanetX_Basic.GestureType.Clockwise\|block | Clockwise |
| PlanetX_Basic.GestureType.Anticlockwise\|block | Anticlockwise |
| PlanetX_Basic.GestureType.Wave\|block | Wave |
| PlanetX_Basic.ColorList.red\|block | Red |
| PlanetX_Basic.ColorList.green\|block | Green |
| PlanetX_Basic.ColorList.blue\|block | Blue |
| PlanetX_Basic.ColorList.cyan\|block | Cyan |
| PlanetX_Basic.ColorList.magenta\|block | Magenta |
| PlanetX_Basic.ColorList.yellow\|block | Yellow |
| PlanetX_Basic.ColorList.white\|block | White |
| PlanetX_Basic.GasList.Smoke\|block | Smoke |
| PlanetX_Basic.GasList.Alcohol\|block | Alcohol |
| PlanetX_Basic.DataUnit.Year\|block | Year |
| PlanetX_Basic.DataUnit.Month\|block | Month |
| PlanetX_Basic.DataUnit.Day\|block | Day |
| PlanetX_Basic.DataUnit.Weekday\|block | Weekday |
| PlanetX_Basic.DataUnit.Hour\|block | Hour |
| PlanetX_Basic.DataUnit.Minute\|block | Minute |
| PlanetX_Basic.DataUnit.Second\|block | Second |
| PlanetX_Basic.joykeyEnum.pressed\|block | pressed |
| PlanetX_Basic.joykeyEnum.unpressed\|block | unpressed |
| PlanetX_Basic.noiseSensor\|block | Noise sensor %Rjpin loudness(dB) |
| PlanetX_Basic.lightSensor\|block | Light sensor %Rjpin light intensity(lux) |
| PlanetX_Basic.soilHumidity\|block | Soil moisture sensor %Rjpin value(0~100) |
| PlanetX_Basic.waterLevel\|block | Water level sensor %Rjpin value(0~100) |
| PlanetX_Basic.UVLevel\|block | UV sensor %Rjpin level(0~15) |
| PlanetX_Basic.gasValue\|block | %sensor Gas sensor %Rjpin concentration value |
| PlanetX_Basic.Crash\|block | Crash Sensor %Rjpin is pressed |
| PlanetX_Basic.ultrasoundSensor\|block | Ultrasonic sensor %Rjpin distance %distance_unit |
| PlanetX_Basic.PIR\|block | PIR sensor %Rjpin detects motion |
| PlanetX_Basic.PM25\|block | PM2.5 sensor %Rjpin value (μg/m³) |
| PlanetX_Basic.Dust\|block | Dust sensor %Rjpin value (μg/m³) |
| PlanetX_Basic.trackingSensor\|block | Line-tracking sensor %Rjpin is %state |
| PlanetX_Basic.TrackbitgetGray\|block | Trackbit channel %channel gray value |
| PlanetX_Basic.TrackbitState\|block | Trackbit is %State |
| PlanetX_Basic.TrackbitChannelState\|block | Trackbit channel %channel is %state |
| PlanetX_Basic.Trackbit_Init_Sensor_Val\|block | Trackbit Init_Sensor_Val channel %channel detection target %detect_target value |
| PlanetX_Basic.Trackbit_learn_fail_value\|block | Set Trackbit learn fail value %val |
| PlanetX_Basic.TrackBit_get_offset\|block | Trackbit sensor offset value |
| PlanetX_Basic.Trackbit_get_state_value\|block | Get a Trackbit state value |
| PlanetX_Basic.dht11Sensor\|block | DHT11 sensor %Rjpin %dht11state value |
| PlanetX_Basic.setData\|block | RTC IIC port set %data \| %num |
| PlanetX_Basic.readData\|block | RTC IIC port get %data |
| PlanetX_Basic.bme280Sensor\|block | BME280 sensor IIC port value %state |
| PlanetX_Basic.onGesture\|block | Gesture sensor IIC port is %gesture |
| PlanetX_Basic.MLX90615tempe\|block | MLX90615 Infra Temp sensor IIC port %target Unit %Unit |
| PlanetX_Basic.readColor\|block | Color sensor IIC port color HUE(0~360) |
| PlanetX_Basic.checkColor\|block | Color sensor IIC port detects %color |
| PlanetX_Basic.readDataBlock\|block | RFID sensor IIC port read data from card |
| PlanetX_Basic.writeData\|block | RFID sensor IIC port write %data to card |
| PlanetX_Basic.checkCard\|block | RFID sensor IIC port Detect Card |
| PlanetX_Basic.dht20Sensor\|block | DHT20 sensor %dht20state value |
| PlanetX_Basic.joystickval\|block | joystick sensor %state value |
| PlanetX_Basic.joystickkey\|block | joystick sensor %key key |
| PlanetX_Basic.trimpot\|block | Trimpot %Rjpin analog value |
| PlanetX_Basic.buttonCD\|block | Button %Rjpin %button is pressed |
| PlanetX_Basic.ButtonState.on\|block | on |
| PlanetX_Basic.ButtonState.off\|block | off |
| PlanetX_Basic.buttonEvent\|block | on button %Rjpin %button pressed |
| PlanetX_Basic.motorFan\|block | Motor fan %Rjpin toggle to $fanstate \|\| speed %speed \% |
| PlanetX_Basic.laserSensor\|block | Laser %Rjpin toggle to $laserstate |
| PlanetX_Basic.magnet\|block | magnet %Rjpin toggle to $magnetstate |
| PlanetX_Basic.Relay\|block | Relay %Rjpin toggle to %Relaystate |
| PlanetX_Basic.setLoopFolder\|block | loop play all the MP3s in the folder:$folderNum |
| PlanetX_Basic.folderPlay\|block | play the mp3 in the folder:$folderNum filename:$fileNum \|\| repeatList: $myAns |
| PlanetX_Basic.setTracking\|block | play the mp3 in order of:%tracking \|\| repeatList: $myAns |
| PlanetX_Basic.execute\|block | Set MP3 execute procedure:%myType |
| PlanetX_Basic.setVolume\|block | Set volume(0~25):%volume |
| PlanetX_Basic.MP3SetPort\|block | Set the MP3 port to %Rjpin |
| PlanetX_Basic.ButtonEventSrouse.Button_Left1\|block |  left1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right1\|block | right1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Left2\|block | left2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right2\|block | right2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Sele\|block | select |
| PlanetX_Basic.ButtonEventSrouse.Button_Star\|block | start |
| PlanetX_Basic.ButtonEventState.Button_off\|block | off |
| PlanetX_Basic.ButtonEventState.Button_on\|block | on |
| PlanetX_Basic.Vibration.Vibration_off\|block | off |
| PlanetX_Basic.Vibration.Vibration_on\|block | on |
| PlanetX_Basic.get_Attention_Value\|block | Joystick button %value_level is pressed |
| PlanetX_Basic.GetAnalogValue\|block | Joystick rocker value of %value_A |
| PlanetX_Basic.ValType.DS18B20_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.ValType.DS18B20_temperature_F\|block | temperature(℉) |
| PlanetX_Basic.Ds18b20Temp\|block | value of DS18B20 %state at pin %Rjpin |
| PlanetX_Display.NeoPixelColors.Red\|block | red |
| PlanetX_Display.NeoPixelColors.Orange\|block | orange |
| PlanetX_Display.NeoPixelColors.Yellow\|block | yellow |
| PlanetX_Display.NeoPixelColors.Green\|block | green |
| PlanetX_Display.NeoPixelColors.Blue\|block | blue |
| PlanetX_Display.NeoPixelColors.Indigo\|block | indigo |
| PlanetX_Display.NeoPixelColors.Violet\|block | violet |
| PlanetX_Display.NeoPixelColors.Purple\|block | purple |
| PlanetX_Display.NeoPixelColors.White\|block | white |
| PlanetX_Display.NeoPixelColors.Black\|block | black |
| PlanetX_Display.NeoPixelMode.RGB\|block | RGB (GRB format) |
| PlanetX_Display.NeoPixelMode.RGB_RGB\|block | RGB (RGB format) |
| PlanetX_Display.ledBrightness\|block | LED %Rjpin toggle to $ledstate \|\| brightness %brightness \% |
| PlanetX_Display.matrixRefresh\|block | Matrix Refresh |
| PlanetX_Display.matrixClear\|block | Matrix Clear |
| PlanetX_Display.matrixDraw\|block | Matrix Draw\|X %x\|Y %y |
| PlanetX_Display.matrixEmoji\|block | Matrix show emoji %ID |
| PlanetX_Display.showUserText\|block | OLED show line %line\|text %text |
| PlanetX_Display.showUserNumber\|block | OLED show line %line\|number %n |
| PlanetX_Display.oledClear\|block | clear display |
| PlanetX_Display.tm1637Create\|block | connect 4-Digit Display \|pin %pin\| |
| PlanetX_Display.TM1637LEDs.showbit\|block | %display\|show single number\|%num\|at digit\|%bit |
| PlanetX_Display.TM1637LEDs.showNumber\|block | %display\|show number\|%num |
| PlanetX_Display.TM1637LEDs.showDP\|block | %display\|DotPoint at %bit\|show $show |
| PlanetX_Display.TM1637LEDs.clear\|block | clear display %display |
| PlanetX_Display.Strip.showColor\|block | %strip\|show color %rgb=neopixel_colors |
| PlanetX_Display.Strip.showRainbow\|block | %strip\|show rainbow from %startHue\|to %endHue |
| PlanetX_Display.Strip.setPixelColor\|block | %strip\|set pixel color at %pixeloffset\|to %rgb=neopixel_colors |
| PlanetX_Display.Strip.show\|block | %strip\|show |
| PlanetX_Display.Strip.clear\|block | %strip\|clear |
| PlanetX_Display.Strip.setBrightness\|block | %strip\|set brightness %brightness |
| PlanetX_Display.Strip.range\|block | %strip\|range from %start\|with %length\|leds |
| PlanetX_Display.Strip.shift\|block | %strip\|shift pixels by %offset |
| PlanetX_Display.Strip.rotate\|block | %strip\|rotate pixels by %offset |
| PlanetX_Display.create\|block | NeoPixel at pin %Rjpin\|with %numleds\|leds as %mode |
| PlanetX_Display.rgb\|block | red %red\|green %green\|blue %blue |
| PlanetX_Display.hsl\|block | hue %h\|saturation %s\|luminosity %l |
| PlanetX_IOT.initWIFI\|block | set wifi module %Rjpin Baud rate %baudrate |
| PlanetX_IOT.connectWifi\|block | connect Wifi SSID = %ssid\|KEY = %pw |
| PlanetX_IOT.wifiState\|block | Wifi connected %State |
| PlanetX_IOT.setMQTT\|block | Set MQTT client config\|scheme: %scheme clientID: %clientID username: %username password: %password path: %path |
| PlanetX_IOT.connectMQTT\|block | connect MQTT broker host: %host port: %port reconnect: $reconnect |
| PlanetX_IOT.isMqttBrokerConnected\|block | MQTT broker is connected |
| PlanetX_IOT.publishMqttMessage\|block | publish %msg to Topic:%topic with Qos:%qos |
| PlanetX_IOT.breakMQTT\|block | Disconnect from broker |
| PlanetX_IOT.MqttEvent\|block | when Topic: %topic have new $message with Qos: %qos |
| PlanetX_IOT.connectThingSpeak\|block | connect thingspeak |
| PlanetX_IOT.setData\|block | set data to send ThingSpeak \| Write API key = %write_api_key\|Field 1 = %n1\|\|Field 2 = %n2\|Field 3 = %n3\|Field 4 = %n4\|Field 5 = %n5\|Field 6 = %n6\|Field 7 = %n7\|Field 8 = %n8 |
| PlanetX_IOT.uploadData\|block | Upload data to ThingSpeak |
| PlanetX_IOT.thingSpeakState\|block | ThingSpeak connected %State |
| PlanetX_IOT.SmartIotSwitchState.on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.off\|block | off |
| PlanetX_IOT.connectSmartiot\|block | Connect SmartIoT with userToken: %userToken topic: %topic |
| PlanetX_IOT.setSmartIotUploadData\|block | set data to send SmartIoT \|Data 1 = %n1\|\|Data 2 = %n2\|Data 3 = %n3\|Data 4 = %n4\|Data 5 = %n5\|Data 6 = %n6\|Data 7 = %n7\|Data 8 = %n8 |
| PlanetX_IOT.uploadSmartIotData\|block | Upload data %data to SmartIoT |
| PlanetX_IOT.smartiotState\|block | SmartIoT connection %State |
| PlanetX_IOT.iotSwitchEvent\|block | When SmartIoT switch %vocabulary |
| PlanetX_IOT.setIFTTT\|block | set IFTTT key:%key event:%event |
| PlanetX_IOT.postIFTTT\|block | post IFTTT with\|value1:%value value2:%value2 value3:%value3 |

**帮助说明：缺少 `pxt-PlanetX-jsdoc-strings.json` 文件。** 本语言没有独立的本地帮助翻译，应补齐现用 API 的帮助。

### nl — 荷兰语

积木文件：[_locales/nl/pxt-PlanetX-strings.json](_locales/nl/pxt-PlanetX-strings.json)，现有 243 条。

未发现整条照搬英文的明显现用积木文本；仍有缺项、混用术语或旧键问题，见下文。

**部分翻译/术语待统一。** 以下条目含普通英文标签、代码式文字或不必要的英文说明。产品名和标准缩写可保留，优先翻译 filename、repeatList、Field、Write API key、Topic、userToken 等标签。某些借词在当地可接受，因此此表属于改进清单，不全部判为硬错误。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 107 | PlanetX_Basic.Trackbit_Init_Sensor_Val\|block | Trackbit Init_Sensor_Val kanaal %channel detectiedoel %detect_target waarde |
| 167 | PlanetX_Basic.readColor\|block | Kleursensor IIC‑poort kleur HUE (0–360) |
| 261 | PlanetX_IOT.connectSmartiot\|block | Verbind SmartIot met userToken: %userToken Topic: %topic |
| 278 | PlanetX_IOT.setData\|block | stel gegevens in voor ThingSpeak \| Write API‑sleutel = %write_api_key \| Veld 1 = %n1 \|\| Veld 2 = %n2 \| Veld 3 = %n3 \| Veld 4 = %n4 \| Veld 5 = %n5 \| Veld 6 = %n6 \| Veld 7 = %n7 \| Veld 8 = %n8 |
| 249 | PlanetX_Display.tm1637Create\|block | verbind 4‑digit display \| pin %pin |
| 300 | {id:group}7-Seg 4-Dig LED Nixietube | 7‑Seg 4‑Digit LED Nixietube |
| 314 | {id:group}Tracking | Tracking |

**含义与措辞问题。**

| 行 | 键名 | 说明 |
|---|---|---|
| 35 | PlanetX_Basic.DataUnit.Weekday\|block | Weekdag 可能被理解为工作日；建议统一为 Dag van de week，避免 RTC 星期值歧义。 |

**当前源码中有、此文件缺少的文字标签：24 条。** 已排除纯数字、符号、端口编号、命名空间品牌标识等无需翻译内容；这里是键覆盖缺口，含导出枚举与已弃用 API，不是未翻译百分比。

| 缺失键 | 当前源码英文 |
|---|---|
| PlanetX_Basic.ButtonState.on\|block | on |
| PlanetX_Basic.ButtonState.off\|block | off |
| PlanetX_Basic.airPump\|block | air pump module %Rjpin toggle to $operation \|\| duration %duration seconds |
| PlanetX_Basic.ButtonEventSrouse.Button_Left1\|block |  left1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right1\|block | right1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Left2\|block | left2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right2\|block | right2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Sele\|block | select |
| PlanetX_Basic.ButtonEventSrouse.Button_Star\|block | start |
| PlanetX_Basic.ButtonEventState.Button_off\|block | off |
| PlanetX_Basic.ButtonEventState.Button_on\|block | on |
| PlanetX_Basic.Vibration.Vibration_off\|block | off |
| PlanetX_Basic.Vibration.Vibration_on\|block | on |
| PlanetX_Basic.get_Attention_Value\|block | Joystick button %value_level is pressed |
| PlanetX_Basic.GetAnalogValue\|block | Joystick rocker value of %value_A |
| PlanetX_Basic.ValType.DS18B20_temperature_C\|block | temperature(℃) |
| PlanetX_Basic.ValType.DS18B20_temperature_F\|block | temperature(℉) |
| PlanetX_Basic.Ds18b20Temp\|block | value of DS18B20 %state at pin %Rjpin |
| PlanetX_IOT.isMqttBrokerConnected\|block | MQTT broker is connected |
| PlanetX_IOT.publishMqttMessage\|block | publish %msg to Topic:%topic with Qos:%qos |
| PlanetX_IOT.SmartIotSwitchState.on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.off\|block | off |
| PlanetX_IOT.setSmartIotUploadData\|block | set data to send SmartIoT \|Data 1 = %n1\|\|Data 2 = %n2\|Data 3 = %n3\|Data 4 = %n4\|Data 5 = %n5\|Data 6 = %n6\|Data 7 = %n7\|Data 8 = %n8 |
| PlanetX_IOT.uploadSmartIotData\|block | Upload data %data to SmartIoT |

**现存但不匹配当前本地导出积木的键。** 应核对历史兼容需求后更新或清理；非导出函数与旧 API 不应当算作现用功能已翻译。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 259 | PlanetX_IOT.brokerState\|block | MQTT‑brokerverbinding %State |
| 266 | PlanetX_IOT.disconnectSmartiot\|block | Verbreek verbinding met SmartIot |
| 276 | PlanetX_IOT.sendmesMQTT\|block | stuur %mes naar $topic=variables_get(topic) Qos %qos |
| 284 | PlanetX_IOT.stateList.off\|block | uit |
| 285 | PlanetX_IOT.stateList.on\|block | aan |
| 287 | PlanetX_IOT.subMQTT\|block | abonneer op $topic=variables_get(topic) met QoS: %qos |
| 289 | PlanetX_IOT.unsubMQTT\|block | afmelden van $topic=variables_get(topic) |
| 291 | PlanetX_IOT.uploadSmartiot\|block | Upload gegevens %data naar SmartIot |

**帮助说明：[_locales/nl/pxt-PlanetX-jsdoc-strings.json](_locales/nl/pxt-PlanetX-jsdoc-strings.json)，70 条。**

帮助主体已译为荷兰语，但缺 airPump；breakMQTT 帮助为 bericht verzenden（发送消息），与断开连接功能不符。Start/Stop 是荷兰语可用词，不因与英语相同而判为漏译。

### zh-CN — 简体中文

积木文件：[_locales/zh-CN/pxt-PlanetX-strings.json](_locales/zh-CN/pxt-PlanetX-strings.json)，现有 246 条。

未发现整条照搬英文的明显现用积木文本；仍有缺项、混用术语或旧键问题，见下文。

**部分翻译/术语待统一。** 以下条目含普通英文标签、代码式文字或不必要的英文说明。产品名和标准缩写可保留，优先翻译 filename、repeatList、Field、Write API key、Topic、userToken 等标签。某些借词在当地可接受，因此此表属于改进清单，不全部判为硬错误。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 189 | PlanetX_Display.matrixEmoji\|block | 点阵显示屏显示emoji表情 %ID |
| 197 | PlanetX_IOT.MqttEvent\|block | 当Topic: %topic Qos: %qos接受新消息 $message |
| 198 | PlanetX_IOT.breakMQTT\|block | 断开与 broker 的连接 |
| 199 | PlanetX_IOT.isMqttBrokerConnected\|block | MQTT broker 已连接 |
| 201 | PlanetX_IOT.connectMQTT\|block | 连接 MQTT broker host(域名): %host port(端口): %port reconnect(重连): $reconnect |
| 205 | PlanetX_IOT.postIFTTT\|block | post IFTTT 数据\|value1:%value value2:%value2 value3:%value3 |
| 206 | PlanetX_IOT.publishMqttMessage\|block | 发送 %msg 到 Topic:%topic Qos:%qos |
| 207 | PlanetX_IOT.setData\|block | 设置发送到ThingSpeak平台的数据 \| Write API key = %write_api_key\|Field 1 = %n1\|\|Field 2 = %n2\|Field 3 = %n3\|Field 4 = %n4\|Field 5 = %n5\|Field 6 = %n6\|Field 7 = %n7\|Field 8 = %n8 |
| 208 | PlanetX_IOT.setIFTTT\|block | 设置 IFTTT key:%key event:%event |
| 209 | PlanetX_IOT.setMQTT\|block | 设置 MQTT 客户端配置\|scheme(证书): %scheme clientID(客户端 ID): %clientID username(用户名): %username password(密码): %password path(资源路径): %path |
| 238 | PlanetX_IOT.connectSmartiot\|block | 连接 SmartIoT 平台使用 userToken: %userToken Topic: %topic |

**含义与措辞问题。**

| 行 | 键名 | 说明 |
|---|---|---|
| 209 | PlanetX_IOT.setMQTT\|block | scheme(证书)表述不准确：scheme 是连接/安全方案，可包含 TCP、TLS 等，并非证书本身；建议称“连接方式”或“安全模式”。 |
| 197 | PlanetX_IOT.MqttEvent\|block | “接受新消息”建议改为“收到新消息”；Topic 等标签应统一为主题。 |
| 110 | PlanetX_Basic.execute\|block | “执行程序”范围过宽，应明确为 MP3 播放控制。 |

**当前源码中有、此文件缺少的文字标签：14 条。** 已排除纯数字、符号、端口编号、命名空间品牌标识等无需翻译内容；这里是键覆盖缺口，含导出枚举与已弃用 API，不是未翻译百分比。

| 缺失键 | 当前源码英文 |
|---|---|
| PlanetX_Basic.ButtonState.on\|block | on |
| PlanetX_Basic.ButtonState.off\|block | off |
| PlanetX_Basic.ButtonEventSrouse.Button_Left1\|block |  left1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right1\|block | right1 |
| PlanetX_Basic.ButtonEventSrouse.Button_Left2\|block | left2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Right2\|block | right2 |
| PlanetX_Basic.ButtonEventSrouse.Button_Sele\|block | select |
| PlanetX_Basic.ButtonEventSrouse.Button_Star\|block | start |
| PlanetX_Basic.ButtonEventState.Button_off\|block | off |
| PlanetX_Basic.ButtonEventState.Button_on\|block | on |
| PlanetX_Basic.Vibration.Vibration_off\|block | off |
| PlanetX_Basic.Vibration.Vibration_on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.on\|block | on |
| PlanetX_IOT.SmartIotSwitchState.off\|block | off |

**现存但不匹配当前本地导出积木的键。** 应核对历史兼容需求后更新或清理；非导出函数与旧 API 不应当算作现用功能已翻译。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 83 | PlanetX_Basic.onGestureInit\|block | 手势识别传感器初始化 |
| 200 | PlanetX_IOT.brokerState\|block | MQTT broker 连接 %State |
| 210 | PlanetX_IOT.stateList.off\|block | 关闭 |
| 211 | PlanetX_IOT.stateList.on\|block | 打开 |
| 239 | PlanetX_IOT.disconnectSmartiot\|block | 断开与 SmartIoT 平台的连接 |

**帮助说明：[_locales/zh-CN/pxt-PlanetX-jsdoc-strings.json](_locales/zh-CN/pxt-PlanetX-jsdoc-strings.json)，101 条。**

只有 airPump、TrackBit_get_offset、TrackbitgetGray 3 条有中文；其余 98 条仍为英文。完整列表如下。

| 行 | 键名 | 当前文本 |
|---|---|---|
| 2 | PlanetX_Basic | Functions to PlanetX sensor by ELECFREAKS Co.,Ltd. |
| 3 | PlanetX_Basic.Crash | check crash |
| 4 | PlanetX_Basic.Dust | get dust value (μg/m³) |
| 5 | PlanetX_Basic.Dust\|param\|Rjpin | describe parameter here, eg: Rjpin.J1 |
| 6 | PlanetX_Basic.GestureType | Gestures |
| 7 | PlanetX_Basic.MP3SetPort | TODO: Initializing the MP3 connection port as a serial port |
| 8 | PlanetX_Basic.PIR | TODO: Detect soil moisture value(0~100%) |
| 9 | PlanetX_Basic.PM25 | TODO: get pm2.5 value (μg/m³) |
| 10 | PlanetX_Basic.Relay | toggle Relay |
| 11 | PlanetX_Basic.UVLevel | get UV level value (0~15) |
| 12 | PlanetX_Basic.UnitList | Unit of temperature |
| 13 | PlanetX_Basic.dht11Sensor | get dht11 temperature and humidity Value |
| 14 | PlanetX_Basic.execute | TODO: Perform playback or other |
| 15 | PlanetX_Basic.execute\|param\|myType | Left wheel speed , eg: playType.Play |
| 16 | PlanetX_Basic.folderPlay | TODO: Specify songs in the play folder |
| 17 | PlanetX_Basic.folderPlay\|param\|fileNum | Specify a song , eg: 0 |
| 18 | PlanetX_Basic.folderPlay\|param\|folderNum | Specify a floder , eg: 0 |
| 19 | PlanetX_Basic.folderPlay\|param\|myAns | repeat , eg: repeatList.Yes |
| 20 | PlanetX_Basic.laserSensor | toggle laserSensor |
| 21 | PlanetX_Basic.magnet | toggle magnet |
| 23 | PlanetX_Basic.lightSensor | TODO: get light intensity(lux) |
| 24 | PlanetX_Basic.motorFan | toggle fans |
| 25 | PlanetX_Basic.noiseSensor | TODO: get noise(dB) |
| 26 | PlanetX_Basic.onGesture | Do something when a gesture is detected |
| 27 | PlanetX_Basic.onGesture\|param\|gesture | type of gesture to detect |
| 28 | PlanetX_Basic.onGesture\|param\|handler | code to run |
| 29 | PlanetX_Basic.setLoopFolder | TODO: Loop songs in folders |
| 30 | PlanetX_Basic.setLoopFolder\|param\|folderNum | Specify a floder , eg: 0 |
| 31 | PlanetX_Basic.setTracking | TODO: Specify a song to play |
| 32 | PlanetX_Basic.setTracking\|param\|myAns | repeat , eg: repeatList.Yes |
| 33 | PlanetX_Basic.setTracking\|param\|tracking | Specify a song , eg: 0 |
| 34 | PlanetX_Basic.setVolume | TODO: Set volume |
| 35 | PlanetX_Basic.soilHumidity | TODO: get soil moisture(0~100%) |
| 36 | PlanetX_Basic.targetList | List of detected targets |
| 37 | PlanetX_Basic.trackingSensor | TODO: line following |
| 38 | PlanetX_Basic.ultrasoundSensor | get Ultrasonic distance |
| 39 | PlanetX_Basic.waterLevel | get water level value (0~100) |
| 40 | PlanetX_Display | Functions to PlanetX sensor by ELECFREAKS Co.,Ltd. |
| 41 | PlanetX_Display.NeoPixelMode | Different modes for RGB or RGB+W NeoPixel strips |
| 42 | PlanetX_Display.Strip.clear | Turn off all LEDs.<br>You need to call ``show`` to make the changes visible. |
| 43 | PlanetX_Display.Strip.range | Create a range of LEDs. |
| 44 | PlanetX_Display.Strip.range\|param\|length | number of LEDs in the range. eg: 4 |
| 45 | PlanetX_Display.Strip.range\|param\|start | offset in the LED strip to start the range |
| 46 | PlanetX_Display.Strip.rotate | Rotate LEDs forward.<br>You need to call ``show`` to make the changes visible. |
| 47 | PlanetX_Display.Strip.rotate\|param\|offset | number of pixels to rotate forward, eg: 1 |
| 48 | PlanetX_Display.Strip.setBrightness | Set the brightness of the strip. This flag only applies to future operation. |
| 49 | PlanetX_Display.Strip.setBrightness\|param\|brightness | a measure of LED brightness in 0-255. eg: 255 |
| 50 | PlanetX_Display.Strip.setPin | Set the pin where the neopixel is connected, defaults to P0. |
| 51 | PlanetX_Display.Strip.setPixelColor | Set LED to a given color (range 0-255 for r, g, b).<br>You need to call ``show`` to make the changes visible. |
| 52 | PlanetX_Display.Strip.setPixelColor\|param\|pixeloffset | position of the NeoPixel in the strip |
| 53 | PlanetX_Display.Strip.setPixelColor\|param\|rgb | RGB color of the LED |
| 54 | PlanetX_Display.Strip.shift | Shift LEDs forward and clear with zeros.<br>You need to call ``show`` to make the changes visible. |
| 55 | PlanetX_Display.Strip.shift\|param\|offset | number of pixels to shift forward, eg: 1 |
| 56 | PlanetX_Display.Strip.show | Send all the changes to the strip. |
| 57 | PlanetX_Display.Strip.showColor | Shows all LEDs to a given color (range 0-255 for r, g, b). |
| 58 | PlanetX_Display.Strip.showColor\|param\|rgb | RGB color of the LED |
| 59 | PlanetX_Display.Strip.showRainbow | Shows a rainbow pattern on all LEDs. |
| 60 | PlanetX_Display.Strip.showRainbow\|param\|endHue | the end hue value for the rainbow, eg: 360 |
| 61 | PlanetX_Display.Strip.showRainbow\|param\|startHue | the start hue value for the rainbow, eg: 1 |
| 62 | PlanetX_Display.TM1637LEDs._dat | set data to TM1637, with given bit |
| 63 | PlanetX_Display.TM1637LEDs._start | Start |
| 64 | PlanetX_Display.TM1637LEDs._stop | Stop |
| 65 | PlanetX_Display.TM1637LEDs._write_byte | send a byte to 2-wire interface |
| 66 | PlanetX_Display.TM1637LEDs._write_data_cmd | send command1 |
| 67 | PlanetX_Display.TM1637LEDs._write_dsp_ctrl | send command3 |
| 68 | PlanetX_Display.TM1637LEDs.clear | clear LED. |
| 69 | PlanetX_Display.TM1637LEDs.init | initial TM1637 |
| 70 | PlanetX_Display.TM1637LEDs.showDP | show or hide dot point. |
| 71 | PlanetX_Display.TM1637LEDs.showDP\|param\|bit | is the position, eg: 1 |
| 72 | PlanetX_Display.TM1637LEDs.showDP\|param\|show | is show/hide dp, eg: true |
| 73 | PlanetX_Display.TM1637LEDs.showNumber | Show a 4 digits number on display |
| 74 | PlanetX_Display.TM1637LEDs.showbit | Show a single number from 0 to 9 at a specified digit of Grove - 4-Digit Display |
| 75 | PlanetX_Display.colors | Gets the RGB value of a known color |
| 76 | PlanetX_Display.create | Create a new NeoPixel driver for `numleds` LEDs. |
| 77 | PlanetX_Display.create\|param\|numleds | number of leds in the strip, eg: 24,30,60,64 |
| 78 | PlanetX_Display.hsl | Converts a hue saturation luminosity value into a RGB color |
| 79 | PlanetX_Display.hsl\|param\|h | hue from 0 to 360 |
| 80 | PlanetX_Display.hsl\|param\|l | luminosity from 0 to 99 |
| 81 | PlanetX_Display.hsl\|param\|s | saturation from 0 to 99 |
| 82 | PlanetX_Display.ledBrightness | toggle led |
| 83 | PlanetX_Display.rgb | Converts red, green, blue channels into a RGB color |
| 84 | PlanetX_Display.rgb\|param\|blue | value of the blue channel between 0 and 255. eg: 255 |
| 85 | PlanetX_Display.rgb\|param\|green | value of the green channel between 0 and 255. eg: 255 |
| 86 | PlanetX_Display.rgb\|param\|red | value of the red channel between 0 and 255. eg: 255 |
| 87 | PlanetX_Display.tm1637Create | Create a new driver Grove - 4-Digit Display |
| 88 | PlanetX_IOT.connectSmartiot | Connect to kitsiot |
| 89 | PlanetX_IOT.connectThingSpeak | Connect to ThingSpeak |
| 90 | PlanetX_IOT.connectWifi | connect to Wifi router |
| 91 | PlanetX_IOT.disconnectSmartiot | disconnect from kitsiot |
| 92 | PlanetX_IOT.initWIFI | Initialize wifi module |
| 93 | PlanetX_IOT.smartiotState | Check if ESP8266 successfully connected to SmartIot |
| 94 | PlanetX_IOT.setData | Connect to ThingSpeak and set data. |
| 95 | PlanetX_IOT.thingSpeakState | Check if ESP8266 successfully connected to ThingSpeak |
| 96 | PlanetX_IOT.tsLastUploadState | Check if ESP8266 successfully uploaded data to ThingSpeak |
| 97 | PlanetX_IOT.uploadData | upload data. It would not upload anything if it failed to connect to Wifi or ThingSpeak. |
| 98 | PlanetX_IOT.uploadSmartiot | upload data to kitsiot |
| 99 | PlanetX_IOT.wait | Wait between uploads |
| 100 | PlanetX_IOT.wifiState | Check if ESP8266 successfully connected to Wifi |

另有明确内容错误：PIR 帮助写成检测土壤湿度；execute 的 myType 参数写成左轮速度；Dust 参数仍为 describe parameter here 占位文案；connectSmartiot 等说明还写 kitsiot，与现用 SmartIoT 名称不一致。

## 源代码/英文说明本身需先修复的问题

这些问题不能只归咎于译者；重新生成模板前应先修复或确认源定义。

| API | 问题 |
|---|---|
| PlanetX_IOT.uploadSmartIotData | 源 block 含 %data，但函数没有参数。de/el/fr/ko/zh-CN 翻译不含 %data，符合当前无参调用，不应机械补回不存在的参数。 |
| PlanetX_IOT.wifiState / thingSpeakState / smartiotState | 源 block 为 %State，函数参数为 state；应统一大小写。中文额外写成 %Statee，是独立错字。 |
| PlanetX_IOT.iotSwitchEvent | 源 block 为 %vocabulary，函数参数为 state；所有沿用 vocabulary 的翻译需随源一起调整。 |
| PlanetX_IOT.postIFTTT | 源 block 为 %value，函数第一个参数为 value1。 |
| PlanetX_Display.tm1637Create | 源 block 为 %pin，函数参数为 Rjpin（另有 intensity、count 默认参数）。 |
| PlanetX_Basic.get_Attention_Value / GetAnalogValue | 源 block 为 %value_level / %value_A，实际参数为 level / Button。 |
| PlanetX_IOT.breakMQTT 帮助 | 英文模板写 send message；希腊语和荷兰语照译成发送消息。实际函数执行断开 MQTT。 |
| GasList.Co / Co2 | 多数文本沿用 Co / Co2；化学式应为 CO / CO₂，需源与翻译统一。荷兰语已经使用正确写法。 |
| 7-Seg 4-Dig LED Nixietube | Nixietube 指辉光管，当前 TM1637 LED 数码管更适合称 4-digit 7-segment LED display。不要直接把旧英文产品术语机械翻译。 |

## 建议处理顺序

1. 先统一当前 API、源积木参数名和英文模板，再修正占位符、键名、展开结构。
2. 补齐各语言气泵、当前 MQTT/SmartIoT、DS18B20 等缺项；确认 nb 文件应覆盖的模块范围。
3. 翻译英文残留和中文 98 条英文帮助，为 de/fr/ko/nb 补帮助文件并登记到 pxt.json。
4. 统一术语（气泵、主题、代理服务器、写入 API 密钥、字段、星期、按键、灰度初始值），复核明确错译与借词。
5. 在 MakeCode 各语言界面检查积木显示、枚举选项、展开参数和示例编译；对 deprecated 项明确是否保留兼容。

