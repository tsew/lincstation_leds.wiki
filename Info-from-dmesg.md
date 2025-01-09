```bash
root@flatline:/mnt# dmesg | grep smb
[    2.761173] i801_smbus 0000:00:1f.4: SPD Write Disable is set
[    2.761219] i801_smbus 0000:00:1f.4: SMBus using PCI interrupt
root@flatline:/mnt# dmesg | grep i2c
[    0.459421] i2c_dev: i2c /dev entries driver
[    2.763631] i2c i2c-4: 2/2 memory slots populated (from DMI)
```