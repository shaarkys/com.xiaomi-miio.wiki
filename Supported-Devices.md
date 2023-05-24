The Xiaomi Mi Home eco system is huge. The Xiaomi Mi Home app only supports a selection of available devices. Even devices that are identified below as supported might not fully work properly. If you want support for a specific device you can request it [here](https://github.com/jghaanstra/com.xiaomi-miio/issues) on Github. Do note, as there is no official API the integration of new devices depends on one of these things.
* Access to the physical device (users would need to send me a device)
* Some other library that already integrated the device which shows it’s parameters
* The user that requests the integration supplies me with the parameters of the device, usually by sniffing network communication of the device. How this is done is described [here](https://python-miio.readthedocs.io/en/latest/contributing.html#improving-device-support).

## List of supported models

### Index
* [Air Monitors](#air-monitors)
* [Air Purifiers](#air-purifiers)
* [Humidifiers](#humidifiers)
* [Fans](#fans)
* [Vacuum Cleaners](#vacuum-cleaners)
* [Pet Water Dispensers](#pet-water-dispensers)
* [Air Fryers](#air-fryers)
* [Lights](#lights)
* [Plugs * Switches](#plugs-and-switches)
* [Gateways](#gateways)
* [Buttons](#buttons)
* [Curtains](#curtains)
* [Sensors](#sensors)

### Air Monitors
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | zhimi.airmonitor.v1 | Mi Air Quality Monitor | works | Use Mi Air Quality Monitor driver |
| WiFi | cgllc.airmonitor.b1 | Mi Air Quality Monitor gen2 | works | Use Mi Air Quality Monitor driver |
| WiFi | cgllc.airmonitor.s1 | Mi ClearGrass Air Detector | works | Use Mi Air Quality Monitor driver |

### Air Purifiers
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | zhimi.airpurifier.v1 | Air Purifier | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.v2 | Air Purifier v2 | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.v3 | Air Purifier v3 | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.v5 | Air Purifier v5 | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.v6 | Air Purifier Pro | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.v7 | Air Purifier Pro v7 | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.m1 | Air Purifier 2 Mini | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.m2 | Air Purifier Mini | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.ma1 | Air Purifier 2S | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.ma2 | Air Purifier 2S | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.sa1 | Air Purifier Super/Max | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.sa2 | Air Purifier Super/Max 2 | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.mc1 | Air Purifier 2S | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | zhimi.airpurifier.mc2 | Air Purifier 2H | works | Use Advanced Older Mi Air Purifier driver |
| WiFi | airdog.airpurifier.x3 | Airdog X3 Air Purifier | unconfirmed |  |
| WiFi | airdog.airpurifier.x5 | Airdog X5 Air Purifier | unconfirmed |  |
| WiFi | airdog.airpurifier.x7sm | Airdog X7s Air Purifier | unconfirmed |  |
| WiFi | zhimi.airpurifier.ma4 | Air Purifier 3 | works | Use Advanced Mi Air Purifier MIoT driver | 
| WiFi | zhimi.airpurifier.mb3 | Air Purifier 3H | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airpurifier.mb3a | Air Purifier 3H | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.mb3a | Air Purifier 3H | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airpurifier.va1 | Airpurifier Pro H | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airpurifier.vb2 | Airpurifier Pro H | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airpurifier.mb4 | Air Purifier 3C | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.mb4a | Air Purifier 3C | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.mb5 | Air Purifier 4 | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.mb5a | Air Purifier 4 | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.va2 | Air Purifier 4 Pro | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.va4 | Air Purifier 4 Pro | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.vb4 | Air Purifier 4 Pro | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airpurifier.rma1 | Air Purifier 4 Lite | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airp.rmb1 | Air Purifier 4 Lite | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | zhimi.airpurifier.za1 | Smartmi Air Purifier | works | Use Advanced Mi Air Purifier MIoT driver |
| WiFi | dmaker.airfresh.t2017 | Mi Air Purifier (MJXFJ-300-G1) | works | Use Mi Air Purifier MJXFJ-300-G1 / MJXFJ-150-A1 driver |
| WiFi | dmaker.airfresh.a1 | Mi Air Purifier (MJXFJ-150-A1) | works | Use Mi Air Purifier MJXFJ-300-G1 / MJXFJ-150-A1 driver |
| WiFi | zhimi.airfresh.va2 | Smartmi Fresh Air System VA2 | works | Use Smartmi Fresh Air System driver |
| WiFi | zhimi.airfresh.va4 | Smartmi Fresh Air System VA4 | works | Use Smartmi Fresh Air System driver |

### Humidifiers
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | zhimi.humidifier.v1 | Smartmi Humidifier | works | Use Smartmi Humidifier v1/v2 driver |
| WiFi | zhimi.humidifier.ca1 | Smartmi Evaporative Humidifier | works | Use Smartmi Humidifier v1/v2 driver |
| WiFi | zhimi.humidifier.cb1 | Smartmi Evaporative Humidifier | works | Use Smartmi Humidifier v1/v2 driver |
| WiFi | zhimi.humidifier.cb2 | Smartmi Evaporative Humidifier | works | Use Smartmi Humidifier v1/v2 driver |
| WiFi | zhimi.humidifier.ca4 | Smartmi Evaporative Humidifier v2 | works| Use Smartmi Evaporative Humidifier v2 MIoT driver |
| WiFi | deerma.humidifier.jsq | Humidifier JSQ | works | use Mijia Smart Sterilization Humidifier JSQ / JSQ1 / MJJSQ driver |
| WiFi | deerma.humidifier.jsq1 | Humidifier JSQ1 | works | use Mijia Smart Sterilization Humidifier JSQ / JSQ1 / MJJSQ driver |
| WiFi | deerma.humidifier.mjjsq | Humidifier MJJSQ | works | use Mijia Smart Sterilization Humidifier JSQ / JSQ1 / MJJSQ driver |
| WiFi | deerma.humidifier.jsq4 | Mi Smart Antibacterial Humidifier JSQ4 | works | Use Mi Smart Antibacterial Humidifier MIoT driver |
| WiFi | deerma.humidifier.jsq5 | Mi Smart Antibacterial Humidifier JSQ5 | works | Use Mi Smart Antibacterial Humidifier MIoT driver |
| WiFi | deerma.humidifier.jsqs | Mi Smart Antibacterial Humidifier JSQS | works | Use Mi Smart Antibacterial Humidifier MIoT driver |
| WiFi | deerma.humidifier.jsq2w | Mi Smart Antibacterial Humidifier JSQ2W | works | Use Mi Smart Antibacterial Humidifier MIoT driver |
| WiFi | leshow.humidifier.jsq1 | Humidifier Pro| works | Use Xiaomi Humidifier Pro driver |
| WiFi | shuii.humidifier.jsq001 | Humidifier JSQ001 | unconfirmed |  |

### Fans
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | dmaker.fan.p5 | DMaker Fan 1X | works | Use Basic Dmaker Fan driver |
| WiFi | dmaker.fan.1c | Mi Smart Standing Fan 2 Lite | works | Use Advanced Mi Smart Standing Fan MIoT driver |
| WiFi | dmaker.fan.p9 | Mi Smart Tower Fan | works| Use Advanced Mi Smart Standing Fan MIoT driver |
| WiFi | dmaker.fan.p10 | Mi Smart Standing Fan 2 | works| Use Advanced Mi Smart Standing Fan MIoT driver |
| WiFi | dmaker.fan.p11 | Mi Smart Standing Fan Pro | works| Use Advanced Mi Smart Standing Fan MIoT driver |
| WiFi | dmaker.fan.p15 | Mi Smart Standing Fan Pro EU | works| Use Advanced Mi Smart Standing Fan MIoT driver |
| WiFi | dmaker.fan.p18 | Mi Smart Fan 2 | works| Use Advanced Mi Smart Standing Fan MIoT driver |
| WiFi | dmaker.fan.p33 | Mi Smart Standing Fan 2 Pro | works| Use Advanced Mi Smart Standing Fan MIoT driver |
| WiFi | zhimi.fan.v2 | Smartmi DC Pedestal Fan v2 | works | Use Advanced Zhimi Fan driver |
| WiFi | zhimi.fan.v3 | Smartmi DC Pedestal Fan v3 | works | Use Advanced Zhimi Fan driver |
| WiFi | zhimi.fan.sa1 | Mi Standing Fan | works | Use Advanced Zhimi Fan driver |
| WiFi | zhimi.fan.za1 | Smartmi Inverter Pedestal Fan | works | Use Advanced Zhimi Fan driver |
| WiFi | zhimi.fan.za3 | Smartmi Standing Fan 2 | works | Use Advanced Zhimi Fan driver |
| WiFi | zhimi.fan.za4 | Smartmi Standing Fan 2S | works | Use Advanced Zhimi Fan driver |
| WiFi | zhimi.fan.za5 | Smartmi Standing Fan 3 | works | Use Smartmi Standing Fan 3 specific driver |

### Vacuum cleaners
See [this page](https://github.com/jghaanstra/com.xiaomi-miio/wiki/Vacuum-cleaners) for specific details on vacuum cleaner flow cards.
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | rockrobo.vacuum.v1 | RoboRock Vacuum v1 | works | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.c1 | RoboRock Vacuum C1 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.1s | RoboRock Vacuum 1S | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.e2 | RoboRock Vacuum E2 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.s4 | RoboRock Vacuum S4 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.t4 | RoboRock Vacuum T4 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.s5 | RoboRock Vacuum S5 | works | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.s5e | RoboRock Vacuum S5 Max | works | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.s6 | RoboRock Vacuum S6 | works | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.t6 | RoboRock Vacuum T6 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a08 | RoboRock Vacuum S6 Pure | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a09 | RoboRock Vacuum T7 Pro | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a10 | RoboRock Vacuum S6 MaxV | works | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a11 | RoboRock Vacuum T7 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a14 | RoboRock Vacuum T7S | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a15 | RoboRock Vacuum S7 | works | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a19 | RoboRock Vacuum S4 Max | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a23 | RoboRock Vacuum Vacuum T7S Plus | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a26 | RoboRock Vacuum G10S Pro | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a27 | RoboRock Vacuum S7 MaxV Ultra | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a29 | RoboRock Vacuum G10 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a34 | RoboRock Vacuum Q5 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a38 | RoboRock Vacuum Q7 Max | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a40 | RoboRock Vacuum Q7 | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a46 | RoboRock Vacuum G10S | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.a62 | RoboRock Vacuum S7 Pro Ultra | unconfirmed | Use Advanced Roborock driver |
| WiFi | roborock.vacuum.p5 | RoboRock Vacuum P5 | unconfirmed | |
| WiFi | roborock.vacuum.m1s | Mijia Vacuum M1S | unconfirmed | |
| WiFi | mijia.vacuum.v1 | Xiaomi Mijia G1 Robot Vacuum Mop v1 | works | Use Mija Vacuum Cleaner MIoT driver |
| WiFi | mijia.vacuum.v2 | Xiaomi Mijia G1 Robot Vacuum Mop v2 | works | Use Mija Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.mc1808 | Mijia Vacuum 1C | unconfirmed | Use Xiaomi Mijia Vacuum 1C driver |
| WiFi | dreame.vacuum.p2008 | Dreame Robot Vacuum-Mop F9 | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.p2009 | Dreame Robot Vacuum D9 | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.p2028 | Dreame Bot Z10 Pro | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.p2041o | Mi Robot Vacuum-Mop 2 Pro+ | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.p2150a | Mi Robot Vacuum-Mop 2 Ultra | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.p2150o | Mi Robot Vacuum-Mop 2 Ultra | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.p2029 | Dreame Bot L10 Pro | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | dreame.vacuum.p2041 | Xiaomi Vacuum 1T | unconfirmed | Use Advanced Dreame Vacuum Cleaner MIoT driver |
| WiFi | viomi.vacuum.v7 | Viomi Vacuum | unconfirmed | |
| WiFi | viomi.vacuum.v8 | Viomi Vacuum | unconfirmed | |
| WiFi | roidmi.vacuum.v60 | Roidmi Eve | works | Use Roidmi Vacuum Cleaner MIoT driver |
| WiFi | roidmi.vacuum.v66 | Roidmi Eva | works | Use Roidmi Vacuum Cleaner MIoT driver |

### Pet Water Dispensers
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | mmgg.pet_waterer.s1 | Xiaowan Smart Pet Water Dispenser S1 | works | Use Smart Pet Water Dispenser MIoT driver |
| WiFi | mmgg.pet_waterer.s4 | Xiaowan Smart Pet Water Dispenser S4 | works | Use Smart Pet Water Dispenser MIoT driver |
| WiFi | mmgg.pet_waterer.wi11 | Xiaowan Smart Pet Water Dispenser S4 | works | Use Smart Pet Water Dispenser MIoT driver |

### Air Fryers
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | careli.fryer.maf05a | Xiaomi Smart Air Fryer Pro 4L | works | Use Air Fryers MIoT driver |
| WiFi | careli.fryer.ybaf04 | KitchenMi Smart Air Fryer 6007WAB | works | Use Air Fryers MIoT driver |
| WiFi | careli.fryer.ybaf03 | KitchenMi Smart Air Fryer 6007WA | works | Use Air Fryers MIoT driver |
| WiFi | careli.fryer.maf02c | Mi Smart Air Fryer (3.5L) | works | Use Air Fryers MIoT driver |
| WiFi | careli.fryer.maf07 | Mi Smart Air Fryer (3.5L) | works | Use Air Fryers MIoT driver |
| WiFi | careli.fryer.maf02 | Mi Smart Air Fryer (3.5L) | works | Use Air Fryers MIoT driver |

### Lights
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | philips.light.sread1 | Eyecare Lamp 2 | works | Use Philips Eyecare Lamp driver |
| WiFi | philips.light.bulb | Philips Light Bulb | works | Use Philips Lights Generic driver |
| WiFi | philips.light.candle | Philips Candle | works | Use Philips Lights Generic driver |
| WiFi | philips.light.candle2 | Philips Candle v2 | works | Use Philips Lights Generic driver |
| WiFi | philips.light.ceiling | Philips Ceiling Light | works | Use Philips Lights Generic driver |
| WiFi | philips.light.zyceiling | Philips Ceiling Light | works | Use Philips Lights Generic driver |
| WiFi | philips.light.mono1 | Philips Light Bulb Mono | works | Use Philips Lights Generic driver |
| WiFi | philips.light.downlight | Philips Down Light | works | Use Philips Lights Generic driver |

### Plugs and switches
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | chuangmi.plug.m1 | Mi Smart Plug WiFi | works | Use Mi Smart Plug driver |
| WiFi | chuangmi.plug.v1 | Mi Smart Plug With USB WiFi | works | Use Mi Smart Plug With 1 or 2 USB driver |
| WiFi | chuangmi.plug.v3 | Mi Smart Plug With 2 USB WiFi | works | Use Mi Smart Plug With 1 or 2 USB driver |
| WiFi | qmi.powerstrip.v1 | Mi Power Strip v1 | works | Use Chingmi Smart Power Strip driver |
| WiFi | zimi.powerstrip.v2 | Mi Power Strip v2 | works |  |
| ZigBee subdevice | remote.b186acn01 | Aqara Wireless Wall Single Switch (Advanced) | works |  |
| ZigBee subdevice | remote.b286acn01 | Aqara Wireless Wall Double Switch (Advanced) | works |  |
| ZigBee subdevice | ctrl_ln1.aq1 | Aqara Smart Wall Single Switch With Neutral | works |  |
| ZigBee subdevice | switch_b1nacn02 | Aqara Smart Wall Single Switch With Neutral | works |  |
| ZigBee subdevice | ctrl_ln1.aq2 | Aqara Smart Wall Double Switch With Neutral | works |  |
| ZigBee subdevice | switch_b2nacn02 | Aqara Smart Wall Double Switch With Neutral | works |  |
| ZigBee subdevice | ctrl_neutral1 | Aqara Smart Wall Single Switch No Neutral | works |  |
| ZigBee subdevice | switch_b1lacn02 | Aqara Smart Wall Single Switch No Neutral | works |  |
| ZigBee subdevice | ctrl_neutral2 | Aqara Smart Wall Double Switch No Neutral | works |  |
| ZigBee subdevice | switch_b2lacn02 | Aqara Smart Wall Double Switch No Neutral | works |  |
| ZigBee subdevice | relay_c2acn01 | Aqara 2 Channel Relay | works |  |

### Gateways
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| WiFi | lumi.gateway.v2 | Xiaomi Gateway v1 | works |  |
| WiFi | lumi.gateway.v3 | Xiaomi Gateway v2 | works |  |
| WiFi | lumi.gateway.mcn001 | Xiaomi Smart Home Hub 2 | doesnt work | no status updates are received for ZigBee subdevices |
| WiFi | lumi.acpartner.v1 | Aqara Gateway v1 | unconfirmed | Wont work for adding ZigBee subdevices |
| WiFi | lumi.acpartner.v2 | Aqara Gateway v2 | unconfirmed | Wont work for adding ZigBee subdevices |
| WiFi | lumi.acpartner.v3 | Aqara Gateway v3 | unconfirmed | Wont work for adding ZigBee subdevices |

### Buttons
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| ZigBee subdevice | sensor_switch.aq2 | Aqara Wireless Button | works |  |
| ZigBee subdevice | sensor_switch.aq3 | Aqara Wireless Button (Advanced) | works |  |
| ZigBee subdevice | sensor_switch | Aqara Wireless Button | works |  |

### Curtains
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| ZigBee subdevice | curtain | Aqara Curtain Motor | works |  |
| ZigBee subdevice | curtain.hagl04 | Aqara Curtain Motor | works |  |
| ZigBee subdevice | curtain.aq2 | Aqara Roller Shade Controller | works |  |

### Sensors
| **Type** | **Model ID** | **Name** | **Status** | **Comments** |
|---|---|---|---|---|
| ZigBee subdevice | sensor_magnet.aq2 | Aqara Magnet Sensor | works |  |
| ZigBee subdevice | sensor_motion.aq2 | Aqara Motion Sensor | works |  |
| ZigBee subdevice | weather.v1 | Aqara Temperature & Humidity Sensor | works |  |
| ZigBee subdevice | sensor_wleak.aq1 | Aqara Waterleak Sensor | works |  |
| ZigBee subdevice | switch | Mi Wireless Button | works |  |
| ZigBee subdevice | magnet | Mi Magnet Sensor | works |  |
| ZigBee subdevice | motion | Mi Motion Sensor | works |  |
| ZigBee subdevice | sensor_ht | Mi Temperature & Humidity Sensor | works |  |
| ZigBee subdevice | cube | Mi Aqara Cube | works |  |
| ZigBee subdevice | sensor_cube.aqgl01 | Mi Aqara Cube | works |  |
| ZigBee subdevice | sensor_cube | Mi Aqara Cube | works |  |