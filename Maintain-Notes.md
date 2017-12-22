# Kernel related
```
make localmodconfig
```

# Nvidia driver
```
apt-cache search nvidia
```
# Hidpi
```
edit /etc/lightdm/lightdm.conf.d/dpi.conf
```



# Map capslock to esc
```bash
xmodmap -pke
```
Config file is ~/.Xmodmap

# Themes, icons, etc
# Good for unity
- Theme: Arc-flatabulous, Flattice
- modify transparancy: blog.csdn.net/scylhy/article/details/52550070
- Icons: Papirus,Ultra-flat, Macos, la-capitaine
# Combination2
- Theme: Ant
- Icon: Xenlism wildfire
- Icon: Boston Icons


# Poweroff time too long:
```bash
sudo apt-get install watchdog
sudo systemctl enable watchdog.service
sudo systemctl start watchdog.service
```
# Hidpi
- try: sddm dpi settings (wiki.archlinux.org)! it works great! set dpi to 156 on Dell U2515H(for scale ratio 1.33, equivalent to 1080p display)
- also, gnome seems to handle hidpi OTB (at least good for 4k)

# Rescuing system
Read these articles:
- https://wiki.archlinux.org/index.php/Disk_cloning#Create_disk_image
- https://wiki.archlinux.org/index.php/Fdisk#Backup_and_restore_partition_table

# for Archlinux setup
refer to this link: http://www.jianshu.com/p/db4b9bb05939

# grub
 - themes: edit /etc/default/grub
 - dual boot: sudo os-prober