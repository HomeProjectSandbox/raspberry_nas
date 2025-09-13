# raspberry_nas
## How to setup a nas with raspberry
Used hardware:
- raspberry pi 3b
- 1 TB HDD (with usb3 connection) 

### Install linux to the rpi3
- raspberry pi imager
- os: ubuntu server 24.04 (64 bit)
- custom settings: hostname - rasberrypi3, username, pw, wifi

Need to setup static ip for the raspberry pi (we can use that ip from the client side), this can be done on the router (DHCP settings).
(192.168.1.102)


https://ubuntu.com/tutorials/install-and-configure-samba#3-setting-up-samba

Install samba
```
sudo apt update && sudo apt install samba
```

we can setup share directory
```
sudo mkdir -p /mnt/sambatest
sudo chmod 777 /mnt/sambatest

#then configure samba config:
sudo vim /etc/samba/smb.conf

```

```
[sambatest]
    comment = Samba on Ubuntu
    path = /mnt/sambatest
    read only = no
    browsable = yes
    guest ok = yes
    create mask = 0755
    directory mask = 0755
```

Now that we have our new share configured, save it and restart Samba for it to take effect:

`sudo service smbd restart`

Update the firewall rules to allow Samba traffic:

`sudo ufw allow samba`


`skipped`
Since Samba doesn’t use the system account password, we need to set up a Samba password for our user account:

`sudo smbpasswd -a username`

### How to connect:
On Windows, open up File Manager and edit the file path to:

`\\ip-address\sambatest`


On Ubuntu: Open up the default file manager and click Connect to Server then enter: 
`smb://ip-address/sambatest`


### Adding an external hard drive
To ensure your external drive mounts automatically at boot, you’ll need to make an entry in the /etc/fstab file. Here’s a step-by-step process:
- Identify your external drive by running lsblk or sudo blkid. You’ll need the UUID (Universal Unique Identifier) of the drive.   

`sudo fdisk -l`
```
Disk /dev/sda: 931.51 GiB, 1000204886016 bytes, 1953525168 sectors
Disk model: 024 HN-M101MBB
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 8722FCB3-25C3-431A-9514-C83A57096107

Device      Start        End    Sectors   Size Type
/dev/sda1      40     409639     409600   200M EFI System
/dev/sda2  411648 1953523711 1953112064 931.3G Microsoft basic data
```

`sudo blkid`
```
/dev/mmcblk0p1: LABEL_FATBOOT="system-boot" LABEL="system-boot" UUID="353E-40F2" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="df75038e-01"
/dev/mmcblk0p2: LABEL="writable" UUID="72b08594-54cf-424a-9626-dfad1c5b7290" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="df75038e-02"
/dev/loop1: BLOCK_SIZE="131072" TYPE="squashfs"
/dev/loop0: BLOCK_SIZE="131072" TYPE="squashfs"
/dev/sda2: LABEL="Untitled" UUID="68AF-4EC7" BLOCK_SIZE="512" TYPE="exfat" PARTUUID="bf49391e-7a43-4459-b4b4-d1fa11d42a12"
/dev/sda1: LABEL_FATBOOT="EFI" LABEL="EFI" UUID="67E3-17ED" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="EFI System Partition" PARTUUID="93f74170-6b93-4123-8325-e73731208195"
```

so the UUID is `68AF-4EC7`

```
sudo mkdir /mnt/externalHDD
sudo chmod 777 /mnt/externalHDD
```

- Create a mount point for your drive. For example:
```
sudo mkdir /mnt/externalHDD
sudo chmod 777 /mnt/externalHDD
```

- Edit the /etc/fstab file with your favorite text editor, e.g., sudo vim /etc/fstab, and add a line following this format:  
`UUID=your-drive-uuid /mnt/external auto nosuid,nodev,nofail,x-gvfs-show 0 0`

Replace your-drive-uuid with the UUID of your external drive. This line tells the system to automatically mount the drive at /mnt/external using defaults suitable for an external drive.
```
UUID=68AF-4EC7 /mnt/externalHDD auto nosuid,nodev,nofail,x-gvfs-show 0 0
```

- Save and close the file. Then, test the configuration with sudo mount -a to ensure there are no errors.

if not mounted:
```
sudo mount -a
```

add to the samba config

```
sudo vim /etc/samba/smb.conf

```

```
[sambahdd]
    comment = Samba on Ubuntu hdd
    path = /mnt/externalHDD
    read only = no
    browsable = yes
    guest ok = yes
    create mask = 0755
    directory mask = 0755
```

`sudo service smbd restart`