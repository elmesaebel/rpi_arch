# Headless Arch Linux ARM on Raspberry Pi Zero 2 W

This is a write-up for installing **Arch Linux ARM** on a **Raspberry Pi Zero 2 W** headlessly, with Wi-Fi and SSH enabled.

The setup that worked for me was:

- Raspberry Pi Zero 2 W
    
- Arch Linux ARM **ARMv7** image
	
- SD card
	
- Laptop to write on the SD card
	
- SSH access over Wi-Fi
    
- `wpa_supplicant` using the `wext` driver instead of the default `nl80211

You can get the appropriate Arch Linux ARM image and the basic installation instructions here: 
https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-zero-2

The important discovery was that the Pi could associate with my router, but WPA authentication timed out when using the default `nl80211` driver path. Running `wpa_supplicant` with `-D wext` fixed it.

---

## 1. Prepare the SD card

First insert the SD card to your already working computer (i'm using arch on my laptop as well)

You can list your drives with `fdisk -l`

Your SD card will probably appear as something like `/dev/sdX` or sth

Replace `/dev/sdX` with your own SD card device.

**Be careful: this erases the target drive.**

```bash
sudo fdisk /dev/sdX
```

- At the fdisk prompt, delete old partitions and create a new one:
    1. Type **o**. This will clear out any partitions on the drive.
    2. Type **p** to list partitions. There should be no partitions left.
    3. Type **n**, then **p** for primary, **1** for the first partition on the drive, press ENTER to accept the default first sector, then type **+1G** for the last sector.
    4. Type **t**, then **c** to set the first partition to type W95 FAT32 (LBA).
    5. Type **n**, then **p** for primary, **2** for the second partition on the drive, and then press ENTER twice to accept the default first and last sector.
    6. Write the partition table and exit by typing **w**.

Create and mount the FAT filesystem:

```bash
mkfs.vfat /dev/sdX1
mkdir boot
mount /dev/sdX1 boot
```

Create and mount the ext4 filesystem:

```bash
mkfs.ext4 /dev/sdX2
mkdir root
mount /dev/sdX2 root
```

---

## 2. Install the ARMv7 Arch Linux ARM image
For the Raspberry Pi Zero 2 W, I ended up using the ARMv7 image, but started out with the AArch64 and basically only switched over to check if this is what makes the wifi connection not work (it wasn't). In the end with the same workaround that had to be used for ARMv7, the AArch64 probably would have worked just as well.

```bash
wget http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-armv7-latest.tar.gz
sudo bsdtar -xpf ArchLinuxARM-rpi-armv7-latest.tar.gz -C root
sync
sudo mv root/boot/* boot
```

If going with the AArch64 version, don't forget to modify the fstab file like so

> [!NOTE]
> Before unmounting the partitions, update /etc/fstab for the different SD block device compared to the Raspberry Pi 3:
> 
> `sed -i 's/mmcblk0/mmcblk1/g' root/etc/fstab`

---

## 3. Enable SSH

```bash
sudo mkdir -p root/etc/systemd/system/multi-user.target.wants

sudo ln -sf /usr/lib/systemd/system/sshd.service \
  root/etc/systemd/system/multi-user.target.wants/sshd.service
```

---

## 4. Configure Wi-Fi

Create the `wpa_supplicant` config:

```bash
sudo mkdir -p root/etc/wpa_supplicant

sudo tee root/etc/wpa_supplicant/wpa_supplicant-wlan0.conf > /dev/null <<'EOF'
country=HU
ctrl_interface=DIR=/run/wpa_supplicant GROUP=wheel
update_config=0
ap_scan=1
p2p_disabled=1
disable_scan_offload=1

network={
    ssid="YOUR_WIFI_SSID"
    psk="YOUR_WIFI_PASSWORD"
    key_mgmt=WPA-PSK
}
EOF
```

Replace:

```text
YOUR_WIFI_SSID
YOUR_WIFI_PASSWORD
```

with your real Wi-Fi details.

---

## 5. Configure DHCP with systemd-networkd

```bash
sudo mkdir -p root/etc/systemd/network

sudo tee root/etc/systemd/network/25-wlan0.network > /dev/null <<'EOF'
[Match]
Name=wlan0

[Network]
DHCP=yes
EOF
```

Enable network services:

```bash
sudo ln -sf /usr/lib/systemd/system/systemd-networkd.service \
  root/etc/systemd/system/multi-user.target.wants/systemd-networkd.service

sudo ln -sf /usr/lib/systemd/system/systemd-resolved.service \
  root/etc/systemd/system/multi-user.target.wants/systemd-resolved.service
```

---

## 6. Make `wpa_supplicant` use `wext`

This was the key fix for my router.

The default `wpa_supplicant@wlan0` service used `nl80211`, which repeatedly failed WPA authentication even though the Pi could see and associate with the access point.

Interestingly enough it could connect to my phone's hotspot, but not to my actual so-ho router's wifi.

Create a systemd override:

```bash
sudo mkdir -p root/etc/systemd/system/wpa_supplicant@wlan0.service.d

sudo tee root/etc/systemd/system/wpa_supplicant@wlan0.service.d/override.conf > /dev/null <<'EOF'
[Service]
Type=simple
ExecStart=
ExecStart=/usr/bin/wpa_supplicant -D wext -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
EOF
```

Enable the service:

```bash
sudo ln -sf /usr/lib/systemd/system/wpa_supplicant@.service \
  root/etc/systemd/system/multi-user.target.wants/wpa_supplicant@wlan0.service
```

---


## 7. Unmount and boot

```bash
sync
sudo umount boot root
```

Insert the SD card into the Raspberry Pi Zero 2 W and power it on.

Wait about a minute, then check your router’s DHCP client list.

SSH in using the IP shown by your router:

```bash
ssh alarm@192.168.x.x
```

Default login:

```text
username: alarm
password: alarm
```

Become root:

```bash
su -
```

Default root password:

```text
root
```

---
## 8. Verify services

Make sure everything is enabled:

```bash
systemctl enable wpa_supplicant@wlan0
systemctl enable systemd-networkd
systemctl enable systemd-resolved
systemctl enable sshd
```

Check Wi-Fi:

```bash
wpa_cli -i wlan0 status
ip addr show wlan0
```

A working connection should show:

```text
wpa_state=COMPLETED
```

and an IPv4 address on `wlan0`.

Reboot once to confirm persistence:

```bash
reboot
```

After reboot, SSH in again over Wi-Fi.

---

## Notes

The Raspberry Pi Zero 2 W only supports **2.4 GHz Wi-Fi**, not 5 GHz.

For my router, the normal `nl80211` path failed like this:

```text
Associated with AP
Authentication timed out
CTRL-EVENT-DISCONNECTED
```

Using `wpa_supplicant` with:

```bash
-D wext
```

fixed the issue.

The important persistent override is:

```ini
[Service]
Type=simple
ExecStart=
ExecStart=/usr/bin/wpa_supplicant -D wext -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
```

This made Wi-Fi and SSH survive reboot.

## Appendix A: enable USB console connection

This is useful as a rescue/debug connection if Wi-Fi does not come up, but generally not needed if the steps above are done right.

Edit `boot/config.txt`:

```bash
sudo tee -a boot/config.txt > /dev/null <<'EOF'
dtoverlay=dwc2
EOF
```

Edit `cmdline.txt`:

```bash
sudo nano boot/cmdline.txt
```

Keep it as **one single line** and add this after `rootwait`:

```text
modules-load=dwc2,g_ether
```

Example shape:

```text
root=/dev/mmcblk0p2 rw rootwait modules-load=dwc2,g_ether console=serial0,115200 console=tty1
```

Add a static IP for the Pi’s USB network interface:

```bash
sudo tee root/etc/systemd/network/10-usb0.network > /dev/null <<'EOF'
[Match]
Name=usb0

[Network]
Address=10.55.0.2/24
EOF
```

After booting the Pi and connecting its USB data port to the laptop, configure the laptop side:

```bash
sudo ip addr add 10.55.0.1/24 dev usb0
sudo ip link set usb0 up
```

The interface name may not be `usb0`; check with:

```bash
ip link
```

Then SSH over USB:

```bash
ssh alarm@10.55.0.2
```

---
## Appendix B: First boot setup

Change passwords:

```bash
passwd
passwd alarm
```

Initialize pacman keys:

```bash
pacman-key --init
pacman-key --populate archlinuxarm
```

Update the system:

```bash
pacman -Syu
```

Install useful tools:

```bash
pacman -S sudo nano vim git base-devel man-db man-pages bash-completion htop tmux wget curl rsync
```

Enable sudo for the `wheel` group:

```bash
EDITOR=nano visudo
```

Uncomment:

```text
%wheel ALL=(ALL:ALL) ALL
```

Add `alarm` to `wheel`:

```bash
usermod -aG wheel alarm
```

Set timezone:

```bash
timedatectl set-timezone Europe/Budapest
timedatectl set-ntp true
```

Set hostname:

```bash
hostnamectl set-hostname alarmpi
```

Optional `/etc/hosts`:

```bash
cat >/etc/hosts <<'EOF'
127.0.0.1   localhost
::1         localhost
127.0.1.1   alarmpi.localdomain alarmpi
EOF
```
