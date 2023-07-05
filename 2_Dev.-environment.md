## Launch Nsight
Necessary to change the short cut under in /usr/share/applications directory 

```bash
sudo apt install openjdk-8-jdk

nsight -vm /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
```
[Cannot launch Nvidia nsight](https://stackoverflow.com/questions/41068508/cannot-launch-nvidia-nsight)

## How to check which version of L4T is running
cat /etc/nv_tegra_release