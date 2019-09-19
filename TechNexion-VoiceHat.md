# Description
[VoiceHat information page](https://shop.technexion.com/voicehat.html)

TechNexion VoiceHat includes four parts:

TFA9892 (speaker), SPH0645(MIC), PCA9955(LEDs), 8 GPIO keys.



TechNexion VoiceHat is used in Amazon Alexa project with TechNexion PICO-IMX7D/PICO-IMX8MQ.

NXP add a Yocto meta-layer("meta-avs-demos") to integrate Amazon Alexa SDK:
[meta-avs-demos](https://source.codeaurora.org/external/imxsupport/meta-avs-demos/tree/recipes-kernel/tfa98xx?h=imx-alexa-sdk)

# Compatible baseboard/SOM/software
| SOM  | BaseBoard | Software | 
| ------------- |:-------------:|:-------------:|
| PICO-IMX7D | PICO-PI | After Yocto 2.5(included) | 
| PICO-IMX8MQ | PICO-PI-8M | After Yocto 2.5(included) |
| PICO-IMX8MM | PICO-PI-8M | After Yocto 2.5(included) |

PS. "meta-avs-demos" isn't integrated in TechNexnion Yocto 

# Test TechNexion in Yocto
