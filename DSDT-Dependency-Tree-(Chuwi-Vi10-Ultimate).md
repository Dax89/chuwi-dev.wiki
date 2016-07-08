DSDT Dependency Tree of some devices.

### "XPOWER Battery Device" Dependency Tree
+ ```INT33FE```: XPOWER Battery Device
  + ```808622C1```: Intel(R) I2C Controller #2 - 808622C2
  + ```808622C1```: Intel(R) I2C Controller #7 - 808622C7
  + ```INT33F4```: XPOWER PMIC Controller
  + ```INT33FF```: GPIO Controller (NORTH)
  + ```INT33BD```: Intel Baytrail Mailbox Device

### Kernel Configuration
* ```INT33F4```: CONFIG_MFD_AXP20X_I2C, "_X-Powers AXP series PMICs with I2C_"