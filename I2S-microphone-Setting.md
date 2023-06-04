```bash
sudo /opt/nvidia/jetson-io/jetson-io.py

cat /proc/device-tree/nvidia,dtsfilename

sudo grep "dap1\|dap4" /sys/kernel/debug/tegra_pinctrl_reg

amixer -c tegrasndt186ref cset name="MVC1 Vol" 13500

amixer -c tegrasndt186ref sset "ADMAIF1 Mux" "I2S1"

arecord -D hw:tegrasndt186ref,0 -r 48000 -f S32_LE -c 2 -d 10 test.wav
```

