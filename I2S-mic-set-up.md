```bash
sudo /opt/nvidia/jetson-io/jetson-io.py
cat /proc/device-tree/nvidia,dtsfilename
amixer -c tegrasndt186ref sset "ADMAIF1 Mux" "I2S1"
arecord -D hw:tegrasndt186ref,0 -r 48000 -f S32_LE -c 2 -d 10 cap.wav


# Pull up check 
sudo grep "dap1\|dap4" /sys/kernel/debug/tegra_pinctrl_reg

```

