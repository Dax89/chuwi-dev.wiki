#Chuwi Vi10 Ultimate

Chuwi Vi10 Ultimate is equipped with Intel CherryTrail Z-8300 SoC

# Hardware Table
| Type | Name | ACPI | Driver | Notes |
|------|------|------|--------|-------|
| Touch Panel | Chipone 8XXX | CHPN0001 | chipone_ts | Driver in development |
| Accelerometer | Bosch | N/A | N/A | |
| Battery | ??? | INT33FE | N/A | |
| Wifi | Broadcom 43430 SDIO | N/A | brcmfmac | Kernel complains about ISO3166 codes |

# I2C Bus Map

| Bus | Address | Device | Note |
| --- | ------- | ------ | ---- |
|  5  |   0x30  | CHPN0001 | Touch Panel |
|  2  |   N/A   | BOSC0200 | Accelerometer |

# Datasheets:
* Touch Panel: https://gitlab.com/antruziliak/icn8528/tree/master/SPECS

# Other Informations
* Experimental polling-based driver: https://gitlab.com/SergK/icn85xx/