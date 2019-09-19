# Description
[VoiceHat information page](https://shop.technexion.com/voicehat.html)

TechNexion VoiceHat includes four parts:

`TFA9892 (speaker)`, `SPH0645(MIC)`, `PCA9955(LEDs)`, `8 GPIO keys`.

TechNexion VoiceHat is used in Amazon Alexa project with TechNexion PICO-IMX7D/PICO-IMX8MQ.

NXP added a Yocto meta-layer("[meta-avs-demos](https://source.codeaurora.org/external/imxsupport/meta-avs-demos/)") to integrate Amazon Alexa SDK.

# Compatible baseboard/SOM/software
| SOM  | BaseBoard | Software | 
| ------------- |:-------------:|:-------------:|
| PICO-IMX7D | PICO-PI | After Yocto 2.5(included) | 
| PICO-IMX8MQ | PICO-PI-8M | After Yocto 2.5(included) |
| PICO-IMX8MM | PICO-PI-8M | After Yocto 2.5(included) |

PS. "meta-avs-demos" isn't integrated in TechNexion Yocto 

# Hardware Configuration
![voicehat_appearance.png](images/voicehat_appearance.png)

## 1. J6 jumper header: 

Decide the power supply of VoiceHat is from external power(J5, 12V) or baseboard.

`With Jumper on `Pin1 Pin2` and `Pin9 Pin10`:` VoiceHat uses the power from baseboard.

`Without jumpers on `Pin1 Pin2` and `Pin9 Pin10`:` VoiceHat uses the power from external power(J5, 12V).

(For PICO-IMX7D with PICO-PI, we suggest using external 12V power from J5.)

![voicehat_schematic_J6.png](images/voicehat_schematic_J6.png)

## 2. DIP SWITCH1: 
Control the routing patch of the signal.

`For PICO-IMX7D :` Set `D1, D3, D5, D7` as `UP(ON)`.

`For PICO-IMX8MM/8MQ :` Set `D2, D4, D6, D8` as `UP(ON)`.

![voicehat_schematic_SWITCH1.png](images/voicehat_schematic_SWITCH1.png)

# Test VoiceHat in Yocto
1. Set the correct DTB(device tree blob) with Voicehat support.

For PICO-IMX7D with PICO-PI baseboard:
```
For PICO-PI rev.B1:
=> setenv setfdt 'setenv fdtfile imx7d-pico-pi-voicehat.dtb'
For PICO-PI rev.C2:
=> setenv setfdt 'setenv fdtfile imx7d-pico-pi-c2-voicehat.dtb'
```

2. Check kernel message. 

`# dmesg`

Ensure that loaded DTB is correct.
```
OF: fdt: Machine model: TechNexion PICO-IMX7D and PI baseboard with VoiceHat
```

Ensure that SPH0645(MIC) driver is initialized correctly.
```
imx_sph0645_probe(): imx_sph0645_probe
imx_sph0645_probe(): Found 1 codec(s)
imx_sph0645_probe(): Reference clock found: pll_audio_main @ 663552000
imx_sph0645_init():
imx-sph0645 sound-sph0645: imx_sph0645_init,177: dai_init
imx-sph0645 sound-sph0645: sph0645 <-> 308c0000.sai mapping ok
imx_sph0645_probe(): done
```

Ensure that TFA9892(speaker) driver is initialized correctly.
```
snd_soc_tfa98xx: loading out-of-tree module taints kernel.
tfa98xx_i2c_init(): TFA98XX driver version v6.5.5
tfa98xx_i2c_probe(): addr=0x34
tfa98xx_i2c_probe(): TFA9912 detected
tfa98xx_i2c_probe(): tfa98xx_i2c_probe Probe completed successfully!
tfa98xx_i2c_probe(): addr=0x35

Found 2 codec(s)
```



