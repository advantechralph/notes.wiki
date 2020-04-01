trace logo source code: 
---

```
./include/configs/mx6tpc71wn21pa.h:	#define UBOOT_LOGO_BMP_ADDR 0x00100000
```
```
./board/freescale/mx6advantech/mx6advantech.c:			start = ALIGN(UBOOT_LOGO_BMP_ADDR, mmc->re
ad_bl_len) / mmc->read_bl_len;
```

```
./include/configs/mx6advantech_common.h:#define	CONFIG_EMMC_DEV_NUM	1
```
