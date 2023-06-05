* 3V3 → pin 1 (+3V VDC)<br/>
* BCLK → pin 12 (I2S1 Clock)<br/>
* LRCK → pin 35 (I2S1 WS)<br/>
* DOUT → pin 38 (I2S1 Data in)<br/>
* GND → pin 39 (GND)<br/>
* SEL → pin 6 (GND) for **left** | pin 17 (+3V VDC) for **right**<br/>


[Info from NVidia Forum](https://forums.developer.nvidia.com/t/i2s-mic-with-tx2/60879/6)
```bash
# Set up GPIO pinout
sudo /opt/nvidia/jetson-io/jetson-io.py
# Get the name of device from dts
cat /proc/device-tree/nvidia,dtsfilename
# Start the record with 48kHz, 32 bit little-endian, 1 channel for 10 seconds
arecord -D hw:tegrasndt186ref,0 -r 48000 -f S32_LE -c 1 -d 10 cap.wav


# [Not must] Select the card to cocntrol
amixer -c tegrasndt186ref sset "ADMAIF1 Mux" "I2S1"
# [Not must] Pull up check 
sudo grep "dap1\|dap4" /sys/kernel/debug/tegra_pinctrl_reg

```

