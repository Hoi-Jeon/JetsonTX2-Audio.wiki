# Single I2S microphone
* 3V3 → pin 1 (+3V VDC)<br/>
* BCLK → pin 12 (I2S1 Clock)<br/>
* LRCK → pin 35 (I2S1 WS)<br/>
* DOUT → pin 38 (I2S1 Data in)<br/>
* GND → pin 39 (GND)<br/>
* SEL → pin 6 (GND) for **left** | pin 17 (+3V VDC) for **right**<br/>

[NVidia Forum: I2S mic with tx2]( https://forums.developer.nvidia.com/t/i2s-mic-with-tx2/60879/1) <br/>
```bash
# Set up GPIO pinout
sudo /opt/nvidia/jetson-io/jetson-io.py
# Get the name of device from dts
cat /proc/device-tree/nvidia,dtsfilename
# Start the record with 48kHz, 32 bit little-endian, 1 channel for 10 seconds
arecord -D hw:tegrasndt186ref,0 -r 48000 -f S32_LE -c 1 -d 10 cap.wav


# [Not must] Select the card to cocntrol
# ADMAIF1 means Audio Direct Memory Access InterFace 1
amixer -c tegrasndt186ref sset "ADMAIF1 Mux" "I2S1"
# [Not must] check the current pinmux configuration 
sudo grep "dap1\|dap4" /sys/kernel/debug/tegra_pinctrl_reg
```

***
# Single USB microphone

[NVidia Forum: Reading data from USB mic](https://forums.developer.nvidia.com/t/reading-data-from-usb-microphone-in-c-c/79322/2) <br/>
```bash
arecord -l
#card 2: M [Plantronics Blackwire C220 M], device 0: USB Audio [USB Audio]
#  Subdevices: 0/1
#  Subdevice #0: subdevice #0
arecord -D hw:2,0 -c2 -d 10 -r 44100 -f S16_LE a.wav
```

***
# Multiple I2S microphones
[NVidia Forum: I2S mic with tx2](https://forums.developer.nvidia.com/t/i2s-mic-with-tx2/60879/36) <br/>
With regard to the Adafruit SPH0645LM4H, I believe that you can only connect upto 2 of these mics per I2S interface. This is because each mic has a ‘SEL’ pin that indicates if the mic output on the low or high half of the I2S frame. See the datasheet for more details [0]. So to support 4 of these mics with TX2 you would need to use multiple I2S interfaces. Note there are a total of 6 I2S interfaces available on the TX2 module and on the **TX2 devkit 4 of the 6 are accessible**.

Alternatively **the I2S interface on Jetson can support upto 16 channels in TDM mode**. So it could be possible to interface a microphone array to Jetson. For example, something like the Seeed ReSpeaker 4-Mic Array [1].

[0] [https://cdn-shop.adafruit.com/product-files/3421/i2S+Datasheet.PDF 8](https://cdn-shop.adafruit.com/product-files/3421/i2S+Datasheet.PDF)<br/>
[1] [ReSpeaker 4-Mic Array for Raspberry Pi - Seeed Wiki 9](http://wiki.seeedstudio.com/ReSpeaker_4_Mic_Array_for_Raspberry_Pi)

[NVidia Forum: Use more than one I2S port in TDM mode](https://forums.developer.nvidia.com/t/use-more-than-one-i2s-port-in-tdm-mode/128148) <br/>

