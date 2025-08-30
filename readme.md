
# Install Nvidia graphic drivers for minecraft TLauncher Linux (debian / deepin)

##### Update system packages
```
sudo apt update -y
```

##### Search for available drivers

```
apt search nvidia | grep driver
```

##### Install  nvidia drivers and vulkan utils

```
sudo apt install nvidia-driver nvidia-settings
sudo apt install mesa-utils vulkan-utils
```

##### Check nvidia prime render works
![Screenshot](images/image1.png)


```
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia glxinfo | grep "OpenGL renderer"
```


##### Install TLauncher .deb package if not already installed

https://tlauncher.org/

```
dpkg -i tlauncher-linux-installer.deb
```

##### Get TLauncher shortcut parameters

![Screenshot](images/image2.png)

```
grep -i "Exec" /usr/share/applications/tlauncher.desktop
```

##### Create a new TLauncher startup script shortcut with JVM parameters.

```
vim ~/.local/share/applications/tlauncher-nvidia.desktop
```

![Screenshot](images/image5.png)

```
[Desktop Entry]
Name=TLauncher (NVIDIA)

Exec=env __NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia /usr/games/tlauncher/lib/jvm/jre/bin/java -Xms4G -Xmx16G -XX:+UseG1GC -XX:+UnlockExperimentalVMOptions -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=50 -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1HeapRegionSize=32M -XX:+OptimizeStringConcat -XX:+UseStringDeduplication -Dfile.encoding=UTF8 -jar /usr/games/tlauncher/starter-core.jar


Type=Application
Categories=Game;
Icon=/usr/games/tlauncher/icon.png
```

Adjust JVM flags to match your system hardware specs. 

I have : 32GB RAM and i have allocated  

-Xms4G  start with 4 GB RAM
-Xmx16G max 16 GB RAM

| JVM Flag                           | Purpose                                            |
| ---------------------------------- | -------------------------------------------------- |
| `-Xms4G`                           | Start with 4GB RAM                                 |
| `-Xmx16G`                          | Max 16GB RAM (adjust for your system)              |
| `-XX:+UseG1GC`                     | Use G1 Garbage Collector (optimized for Minecraft) |
| `-XX:MaxGCPauseMillis=50`          | Short GC pauses                                    |
| `-XX:+UseStringDeduplication`      | Deduplicate identical strings in memory            |
| `-XX:+UnlockExperimentalVMOptions` | Enable experimental options                        |
| `-XX:+AlwaysPreTouch`              | Pre-allocate memory for smoother performance       |


** some parameters may not supported in older java versions

Update last line with icon  for the shortcut (place a custom image)

```
Icon=/usr/games/tlauncher/icon.png
```

Apply the new shortcut settings: 

```
update-desktop-database ~/.local/share/applications
```

Start the game from your newly created Gnome / Deepin shortcut (TLauncher NVIDIA) available in your dock

##### Screenshot: before install nvidia drivers - Intel Graphics card

![Screenshot](images/image7.png)

##### Screenshot: with nvidia drivers - Nvidia Graphics card

![Screenshot](images/image6.png)


with ```nvidia-smi``` command you can check the GPU stats

![Screenshot](images/image8.png)
