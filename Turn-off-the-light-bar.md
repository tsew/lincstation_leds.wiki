On Ubuntu 24.04.01 Server LTS, install i2c-tools onto your system.  Check the bus with `i2cdetect -y 4` and verify that device `0x26` shows up. 

Then you can run:
```bash
i2cset -y 4 0x26 0x92 102  # turns off the lightbar
```