## Installing Arch Linux on the ASUS

### Partitioning

- When partitioning with `fdisk -l`
  - `fdisk /dev/sda/`
  - **Don't** include the number!
- When partitioning an EFI type, use:
  - `mkfs.fat F32 /dev/sdb1`
  


### Getting Hotkeys to work

- Install `acpilight` from AUR


### Autologin

- Create a new service file similar to `getty@.service` by copying it to `/etc/systemd/system/`
  - `cp /usr/lib/systemd/system/getty@.service /etc/systemd/system/autologin@.service`
- You will then have to symlink that autologin@.service to the getty service for the tty on which 
  you want to autologin, for examply for tty1:
  - `ln -s /etc/systemd/system/autologin@.service /etc/systemd/system/getty.target.wants/getty@tty1.service`
- Modify `autologin@.service` and reload daemon files, start service
```
ExecStart=-/sbin/agetty --autologin gcho300 --noclear -s %I 115200,38400,9600 $TERM
systemctl daemon-reload
systemctl start getty@tty1.service
```
- Auto startx for tty1 in `~/.bash_profile`
```
if [[ -z $DISPLAY ]] && [[ $(tty) = /dev/tty1 ]]; then
 exec startx
fi
```




### uniwide config for `netctl`

```
Description='UNI WIFI Uniwide'
Interface=wlp2s0
Connection=wireless
Security=wpa-configsection
ESSID=uniwide
IP=dhcp
WPAConfigSection=(
	'ssid="uniwide"'
	'key_mgmt=WPA-EAP'
	'eap=PEAP'
	'pairwise=TKIP CCMP'
	'phase2="auth=MSCHAPV2"'
	'identity="z1234567"'
	'password="pass"'
	)

```
