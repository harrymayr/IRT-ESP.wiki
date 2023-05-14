Message with the high bit (7) low (0x00 - 0x7F) are 'set' messages, these are send from the thermostat to the boiler for setting parameters. Messages with the high bit (7) high (0x80-0xFF) are 'get' messages. The thermostat sends these messages to request parameters from the boiler.

# Set messages
Set messages are always 4 bytes long. The first byte is the telegram type (0x00-0x7f) the second byte is the value to be set, the remaining byte is only used in specific messages. The third byte is the checksum: `TT VV xx CC`

# Get messages
Get messages are 5 bytes long. The first 4 bytes are send by the thermostat followed by a single response byte from the boiler. The first byte is the telegram type (0x80 - 0xFF) followed by 2 unused bytes. The third byte is the checksum, followed by the boilers response: `TT xx xx CC RR`.

Special conditions for 0xF0 telegram types. Here the 3rd byte is a sub function.

# Telegram Type : 0x01 (Set)

Set maximum water temperature used for heating in Celsius. When the burner is still running (0x07) and the maximum temperature is reached, the burner is switched off but the pump will keep running. The display will show '0y' (max. temperature reached).

(Via telegram 0x81 the boiler reports the maximum water temperature setting on the boiler.)

Example:
```
01 1E F6 CE
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x01) | |
| 1 | temp | Maximum temperature in Celsius<br>(0x1E = 30 degrees) |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x04 (Set)

? Thermostat informs UBA that temperature is weather controlled ?

Example:
```
04 08 E2 A6
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x04) | |
| 1 | mode | 0x00 normal control,<br>0x08 weather controlled |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x05 (Set)

Enable or disable warm water

Example:
```
05 04 E2 A6
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x05) | |
| 1 | mode | 0x00 warm water production off,<br>0x04 warm water production on |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x07 (Set)

Start the burner and set burner power. Any value above 0x50 (0x4D ?) will start the burner. The higher the value the higher the burner power. When set to 0xFF the burner will be set to max power. (Use with caution !)

Example:
```
07 CF D0 6C
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x07) | |
| 1 | power | Burner power, index between 0x00 and 0xFF. 0x00 is off, 0xFF is maximum power. |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x11 (Set)

Unknown

Example:
```
11 52 25 FF
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x11) | |
| 1 | unknown | |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x14 (Set)

Unknown

Example:
```
14 52 25 00
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x14) | |
| 1 | unknown | |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x15 (Set)

Unknown

Example:
```
15 52 25 04
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x15) | |
| 1 | unknown | |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x17 (Set)

Unknown

Example:
```
17 52 25 FF
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x17) | |
| 1 | unknown | |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x73 (Set)

Unknown

Example:
```
73 52 25 43
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x73) | |
| 1 | unknown | |
| 2 | not used | |
| 3 | checksum | |

This command is seen prior a 0x01 & 0x07 command. Looks like, that this command triggers the heating pump timer. If this command is not send, heating pump do not stop.

# Telegram Type : 0x78 (Set)

Unknown

Example:
```
78 07 FF A1
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x78) | |
| 1 | unknown | |
| 2 | not used | |
| 3 | checksum | |

# Telegram Type : 0x81 (Get)

Maximum heating water temperature in Celsius.

Example:
```
81 A5 F0 39 35
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x81) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | temp | Maximum water temperature as set on the boiler. This message seems to only report the value of the boiler setting.|

# Telegram Type : 0x82 (Get)

Boiler status

Example:
```
82 4A 0A 3E 84
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x82) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | status | bit 7: 0x80 - Burner on<br>bit 6: 0x40 - ??<br>bit 5: 0x20 - Warm Water<br>bit 4: 0x10 - 3-way valve (0 - cv / 1 - ww)<br>bit 3: 0x08 - ??<br>bit 2: 0x04 - central heating on<br>bit 1: 0x02 - ?? (seems to be 1 in maintenance mode)<br>bit 0: 0x01 - Warm Water|

# Telegram Type : 0x83 (Get)

Current burner power

Example:
```
83 C3 79 E1 00
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x83) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | power | Show 0xA0 if central heating is off. Otherwise works for me with: power / 4 + 37|

# Telegram Type : 0x86 (Get)

Burner max power setting. This message reports the setting on the UBA of the max power setting (1-10).

Example:
```
86 C3 79 E4 E9
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x86) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | max  burner | Reports the maximum burner power setting (1-10)|

I did some measurements on my boiler, below the results:

|setting on<br>boiler|value in telegram|
|-|-|
|1|0x16|
|3|0x40|
|5|0x75|
|7|0x9B|
|10|0xE9|

# Telegram Type : 0x8A (Get)

Reports the temperature of the external temperature sensor of the boiler.

Example:
```
8A C3 79 E8 67
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x8A) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | temperature | |

I do not have an external temperate sensor. But I have tested with several resistors and got some feedback. It looks like the outdoor sensor is a standard 'NTC 10k 3950' 

| R Ohm | Raw | Temp &deg;C|
|-|-|-|
| 5130 | 0x56 (86) | 41 &deg;C |
| 6930 | 0x67 (103) | - |
| 8177 | 0x72 (114) | 30 &deg;C / 31 &deg;C |
| 10250| 0x80 (128) | 25 &deg;C |
| 12580 | 0x8D (141) | 20 &deg;C |
| | 0x89 (137) | 22 &deg;C |
| | 0x94 (148) | 18 &deg;C |
| 15360 | 0x9A (154) | 16 &deg;C |
| 17780 | 0xA2 (162) | 13 &deg;C |
| 21910 | 0xAF (175) | 8 &deg;C |
| 22830 | 0xB2 (178) | 7 &deg;C |
| 47340 | 0xD3 (211) | -7 &deg;C |
| 68810 | 0xE0 (224) | -16 &deg;C |

This fits (beside -7°C and -16°C) pretty good to the manual of the GB112

![external_sensor_GB112](https://user-images.githubusercontent.com/104222469/204925871-629b5eae-e853-403e-a787-566c992ae778.png)

With the given raw values and the temperatures from above table, we can calculate the external temperatur as follows:

![return_value_vs_external_temperature](https://user-images.githubusercontent.com/104222469/204929449-1c3887a5-7879-4dca-8253-21e33d87a115.png)

But formula is not yet precice, The Easy Control adapter show different values (tbc):

| Easy Control | above formula &deg;C|
|-|-|
| -3.5 &deg;C | -2.2 &deg;C |

# Telegram Type : 0x8B (Get)

Current warm water temperature with higher resolution. Only available in active mode.

Example:
```
8B 00 00 8B 67
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x8B) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | value | |

Calculation not finaly fixed, but following formula has only on some circumstances deviation to value from command 0xA8 of less than 2°C (typical deviation > 0.5°C)

temperature (*10) = (268-value)/0.255-1

# Telegram Type : 0x8C (Get)

Flow temperature with higher resolution. Only available in active mode.

Example:
```
8C 00 00 8C 75
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x8C) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | value | |

Calculation: Flowtemp (*10) = (240-value)*5

# Telegram Type : 0x90 (Get)

Maximum heating water temperate. This is the value of the knob on the boiler controlling the maximum (heating)water temperature.

Example:
```
90 AE 5F B0 CF
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x90) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | temperature | Index value of the knob. when set on 40 degrees it reports 0x15, when set to 90 degrees it reports 0xEA. |

I did some measurements on my boiler, below the results:

|setting on<br>boiler|value in telegram|
|-|-|
|40|0x15|
|50|0x35|
|60|0x6A|
|70|0x90|
|80|0xBF|
|90|0xEA|

# Telegram Type : 0x93 (Get)

Pump status, seems to only report on or off

Example:
```
93 C3 79 E1 FF
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x93) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | pump | 0x00 - pump running<br>0xFF - pump off|

# Telegram Type : 0xA3 (Get)

Display code (-H, =H)

Example:
```
A3 07 D3 CA 53
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xA3) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | status | bit 7: 0x80 - 0 - normal status, 1 - Fault code<br>bit 6: 0x40 - display code 1<br>bit 5: 0x20 - display code 1<br>bit 4: 0x10 - display code 1<br>bit 3: 0x08 - display code 1<br>bit 2: 0x04 - display code 2<br>bit 1: 0x02 - display code 2<br>bit 0: 0x01 - display code 2|

# Telegram Type : 0xA4 (Get)

Current output water temperature in Celsius.

Example:
```
A4 5D 17 42 19
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xA4) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | temperature | output water temperature in Celsius|

The reported temperature in the message and what is displayed on a EcomLine IV is not always the same. Below are the values i have measured. 'raw' is the value in the message and 'temp' is the value displayed on the EcomLine IV.

| raw | temp | raw | temp | raw | temp | raw | temp | raw | temp | raw | temp | raw | temp | raw | temp | raw | temp |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 00 (0x00) |    | 10 (0x0A) |    | 20 (0x14) | 28 | 30 (0x1E) | 36 | 40 (0x28) | 46 | 50 (0x32) | 54 | 60 (0x3C) | 62 | 70 (0x46) | 70 | 80 (0x50) | 80 |
| 01 (0x01) |    | 11 (0x0B) |    | 21 (0x15) | 29 | 31 (0x1F) | 37 | 41 (0x29) | 46 | 51 (0x33) | 54 | 61 (0x3D) | 62 | 71 (0x47) | 71 | 81 (0x51) | 81 |
| 02 (0x02) |    | 12 (0x0C) | 13 | 22 (0x16) | 30 | 32 (0x20) | 38 | 42 (0x2A) | 46 | 52 (0x34) | 54 | 62 (0x3E) | 62 | 72 (0x48) | 72 | 82 (0x52) | 82 |
| 03 (0x03) |    | 13 (0x0D) | 14 | 23 (0x17) | 31 | 33 (0x21) | 39 | 43 (0x2B) | 47 | 53 (0x35) | 55 | 63 (0x3F) | 63 | 73 (0x49) | 73 | 83 (0x53) | 83 |
| 04 (0x04) |    | 14 (0x0E) |    | 24 (0x18) | 32 | 34 (0x22) | 40 | 44 (0x2C) | 48 | 54 (0x36) | 56 | 64 (0x40) | 64 | 74 (0x4A) | 74 | 84 (0x54) | 84 |
| 05 (0x05) |    | 15 (0x0F) |    | 25 (0x19) | 33 | 35 (0x23) | 41 | 45 (0x2D) | 49 | 55 (0x37) | 57 | 65 (0x41) | 65 | 75 (0x4B) | 75 | 85 (0x55) | 85 |
| 06 (0x06) |    | 16 (0x10) |    | 26 (0x1A) | 34 | 36 (0x24) | 42 | 46 (0x2E) | 50 | 56 (0x38) | 58 | 66 (0x42) | 66 | 76 (0x4C) | 76 | 
| 07 (0x07) |    | 17 (0x11) |    | 27 (0x1B) | 35 | 37 (0x25) | 43 | 47 (0x2F) | 51 | 57 (0x39) | 59 | 67 (0x43) | 67 | 77 (0x4D) | 77 |
| 08 (0x08) |    | 18 (0x12) |    | 28 (0x1C) | 36 | 38 (0x26) | 44 | 48 (0x30) | 52 | 58 (0x3A) | 60 | 68 (0x44) | 68 | 78 (0x4E) | 78 |
| 09 (0x09) |    | 19 (0x13) | 27 | 29 (0x1D) | 36 | 39 (0x27) | 45 | 49 (0x31) | 53 | 59 (0x3B) | 61 | 69 (0x45) | 69 | 79 (0x4F) | 79 |

# Telegram Type : 0xA6 (Get)

Current input / return water temperature in Celsius. Only available in active mode or Moduline 300.

Example:
```
A6 A5 F0 1E 1D
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xA6) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | temperature | input / return water temperature in Celsius|

# Telegram Type : 0xA8 (Get)

Current warm water temperature in Celsius. Only available in active mode or Moduline 300.

Example:
```
A8 A5 F0 10 41
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xA8) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | temperature | warm water temperature in Celsius|

# Telegram Type : 0xAA (Get)

Seems to count up when the burner is running. Only available in active mode or Moduline 300.

Example:
```
AA 52 25 9A 34
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xAA) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | timer | burner run time|

# Telegram Type : 0xAB (Get)

Number of burner starts. Only available in active mode or Moduline 300.

Example:
```
AB 52 25 9B AA
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xAB) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | count | number of burner starts|

# Telegram Type : 0xC9 (Get)

Burner period timer. New burner start - if flowtemp request - if count to 0. Start-value depend on setting of the anti-pendel time.

Example:
```
C9 A5 F0 71 04
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xC9) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | count | values 4 to 0 (if set to 5), changes every minute, if burner is on|

# Telegram Type : 0xDE (Get)

burnMaxPower in UBAParameters of EMS-Bus?

Example:
```
DE A5 F0 XX C6
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xDE) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | burnMaxPower | Seems to be the readout of the knob on UBA for heating power |

The max-power in percent = burnMaxPower / 2.55 (0xFF = 100%)

# Telegram Type : 0xE8 (Get)

Unknown

Example:
```
E8 A5 F0 XX C6
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xE8) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | unknown | |

# Telegram Type : 0xED (Get)

Unknown

Example:
```
ED A5 F0 XX C6
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xED) | |
| 1-2 | not used | |
| 3 | checksum | |
| 4 | unknown | |

# Spezial functions

## Telegram Type : 0xF0 (Get)

This is a 2-byte get-function, The service key poll sub-functions 0x01 - 0x1F

Example:
```
F0 01 10 B2 00
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xF0) | |
| 1 | not used | |
| 2 | sub-function | |
| 3 | checksum | |
| 4 | reply | |

## sub-functions : 0x1C & 0x1D (Get)

2nd & 3rd byte of the number of burner starts

Example:
```
F0 01 1C 82 08
F0 01 1D 86 76
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xF0) | |
| 1 | not used | |
| 2 | sub-function | |
| 3 | checksum | |
| 4 | reply | |

Together with telegram type 0xAB, the total number of burner starts is shown by:

value(0x1C) <<16 + value(0x1D) <<8 + value(0xAB)

## sub-functions : 0x1E & 0x1F (Get)

2nd & 3rd byte of the total active time of the burner

Example:
```
F0 01 1E 8A AE
F0 01 1F 8E 33
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xF0) | |
| 1 | not used | |
| 2 | sub-function | |
| 3 | checksum | |
| 4 | reply | |

Together with telegram type 0xAA, the total active time of the burner (in minutes) is shown by:

value(0x1F) <<16 + value(0x1E) <<8 + value(0xAA)

## sub-function : 0x21 (Get)

most likely the KIM-number (fit to GB112)

Example:
```
F0 01 21 76 3D
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xF0) | |
| 1 | not used | |
| 2 | sub-function (0x21) | |
| 3 | checksum | |
| 4 | KIM-nr.| |

iRT-ESP uses this number to figure out the boiler-type.


# List of unknown / yet not used Get-commands

| command | data seen in at least 24h (on GB112) | notes |
| - | - | - |
| 0x80 | 0x28 | - |
| 0x84 | 0x55 if burner runs (servicecode 0L, 0U, -H, =H); 0x57 otherwise | - |
| 0x85 | 0x04 (SC: -H, =H); 0x14, 0x64 (both before -H/=H); 0x74 (after -H/=H) | could be fan/ignition, 0x74 does not change if pump goes OFF |
| 0x87 | 0x08 | - |
| 0x88 | 0x00 | - |
| 0x89 | 0x00; 0x01 | 0x01 set after burner power increases from 30% due to additional heat load (flowtemp cool down) |
| 0x8D | 0x2F | - |
| 0x8E | 0xFE | - |
| 0x8F | 0x69 | - |
| 0x91 | centered around 0x80 | no idea about the meaning |
|||![Command0x91](https://user-images.githubusercontent.com/104222469/215358897-d171ec66-19d9-4152-b09c-e0b565491101.PNG)|
| 0x92 | 0x08 | - |
| 0x94 | 0xFF: burner off, 0x00: burner on | - |
| 0x95 | 0xAA burner off, 0 - 255 | similar to 0x83; Burner power / Modulation level |
| 0x96 | 0xFF | - |
| 0x97 | 0x00, 0x03, 0x04, 0x07, 0x80, 0x83  | 0x00: burner off, 0x03: -H, 0x07: =H, other flags open |
| 0x98 | 0xC0: burner off, 0xBF: -H, 0xF6: =H| - |
| 0x99 | 0xFF | - |
| 0x9A | 0x00 | - |
| 0x9B & 0x9C | value(0x9B)*256 + value(0x9C) / 100 | similar to 0xA1 & 0xA2 with different offset and scale (flame current?) |
||| ![Command0x9C](https://user-images.githubusercontent.com/104222469/215359119-b7ec4e85-5b36-4259-b6aa-be25b32d129f.PNG)|
| 0x9D & 0x9E | (value(0x9D)*256 + value(0x9E)) / 100 | shape of flow-temperature but no linear relation to value of 0xA4 | 
| 0x9F & 0xA0 | (value(0x9F)*256 + value(0xA0)) / 100 | shape of return-temperature but no linear relation to value of 0xA6 |
|||![Return_Flow_Temp_fine](https://user-images.githubusercontent.com/104222469/215330206-bd89b909-6bf1-45d0-9cb2-b9689f10d35f.PNG)|
| 0xA1 & 0xA2 | value(0xA1)*256 + value(0xA2) | not sure of the meaning, maybe flame-current (with some scale/offset)?? |
|||![FlameCurrent](https://user-images.githubusercontent.com/104222469/215330976-5cbc40fb-44ce-44fb-8be7-843d4d176a1a.PNG)|
| 0xA5 | 0 - 9 | changes at least every 10 second, no obvious order |
| 0xA7 | 0 - 9 | changes at least  every 10 second, no obvious order |
|||![CommandsA5 A7](https://user-images.githubusercontent.com/104222469/215331710-29e3a5a9-37c7-42ca-bb8b-2a90122f25c2.PNG)|
| 0xA9 | 0 - 255 | changes every hour, counts up, no dependency to burner runtime |
| 0xAC | 0: (SC 0H), 87: =H, 42-47 if pump is on, 53 after reset  | looks like an internal setpoint (max possible for the intendend mode?)  of the burner power |
| 0xAD | 0xFF: SC='=H', mostly 0x02 if burner is off. 2-38 otherwise | beside 0xFF not strong syncronized w/ SC |
| 0xAE | same as 0xA4 (current flow temp) | - |
| 0xAF | 0x01 if pump is on, 0x61: =H, 0x80 if pump is off, 0x40: 3way valve active, 0x05: ?? | - |
| 0xB0 | 0x08: SC='0U'; 0x0A: '0H'; 0x0C: '0y'; 0x28: '0C'?; 0x40: '-H'; 0x64: '=H'| also see values 0x00, 0x60 and 0x68 |
| 0xB1 | 0x10 if pump is on, 0 otherwise (after reset) | - |
| 0xB4 | 0 | - |
| 0xB5 | 0 | - |
| 0xB6 | 0 | - |
| 0xB8 | 1-96(?) | count up hours - independend of burner runtime|
| 0xB9 | 0 | - |
| 0xBA | 1 - 5 | - |
| 0xBB | 1 - 10 | - |
| 0xBC | 1 - 60 | count down seconds (at least 10 sec resolution) |
| 0xBD | 1 - 60 | count down minutes |
| 0xBE | 1-96 | count down hours - all of the 3 times are independend of burner runtime but start after a reset w/ 96:60:59|
| 0xBF | 0 most of the time, but random numbers for few seconds | not clear if correlated to SC, signal is short (data polled every 40 sec.) |
| 0xC0 | 0 | - |
| 0xC1 | 0 | - |
| 0xC2 | 0 most of the time, but random numbers for few seconds | not clear if correlated to SC, signal is short (data polled every 40 sec.) |
| 0xC3 | 0: burner off, 1 burner on | for longer burner times, sometimes goes down to 0 for short time|
| 0xC4 | 0 | - |
| 0xC5 | 0x00: SC='-H', 0xFF/0xFE: SC='0y'&'=H', linear decrease on '0A'/'0H'| - |
| 0xC6 | 0 | - |
| 0xC7 | 0 | - |
| 0xC8 | 0 | - |
| 0xCA | 0 | - |
| 0xCB | 1 - 24 | count down hours (not sycronized to time) |
| 0xCC | 0x00: burner off, 0x18: burner on (-H or =H) | - |
