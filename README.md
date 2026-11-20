Boot the Darwin/XNU kernel of an iOS or MacOS device under virtualization.

The iPhones and Macs depicted in the tables below are supported. Other
versions work, but we only provide fully tested support for these versions.

| iPhone Model              | Identifier | Board Config | Board ID | iOS Version  | Build ID |
| ---                       | ---        | ---          | ---      | ---          | ---      |
| iPhone X (Global)         | iPhone10,3 | D22AP        | 0x06     | 11.1         | 15B93    |
| iPhone X (GSM)            | iPhone10,6 | D221AP       | 0x0E     | 11.1         | 15B93    |
| iPhone XS                 | iPhone11,2 | D321AP       | 0x0E     | 12.0         | 16A366   |
| iPhone XS Max (China)     | iPhone11,4 | D331AP       | 0x0A     | 12.0         | 16A366   |
| iPhone XS Max             | iPhone11,6 | D331pAP      | 0x1A     | 12.0         | 16A366   |
| iPhone 11                 | iPhone12,1 | N104AP       | 0x04     | 13.0         | 17A577   |
| iPhone 11 Pro             | iPhone12,3 | D421AP       | 0x06     | 13.0         | 17A577   |
| iPhone 11 Pro Max         | iPhone12,5 | D431AP       | 0x02     | 13.0         | 17A577   |
| iPhone 12 mini            | iPhone13,1 | D52gAP       | 0x0A     | 14.1         | 18A8395  |
| iPhone 12                 | iPhone13,2 | D53gAP       | 0x0C     | 14.1         | 18A8395  |
| iPhone 12 Pro             | iPhone13,3 | D53pAP       | 0x0E     | 14.1         | 18A8395  |
| iPhone 12 Pro Max         | iPhone13,4 | D54pAP       | 0x08     | 14.1         | 18A8395  |
| iPhone 13 mini            | iPhone14,4 | D16AP        | 0x08     | 15.0         | 19A346   |
| iPhone 13                 | iPhone14,5 | D17AP        | 0x0A     | 15.0         | 19A346   |
| iPhone 13 Pro             | iPhone14,2 | D63AP        | 0x0C     | 15.0         | 19A346   |
| iPhone 13 Pro Max         | iPhone14,3 | D64AP        | 0x0E     | 15.0         | 19A346   |
| iPhone 14                 | iPhone14,7 | D27AP        | 0x18     | 16.0         | 20A362   |
| iPhone 14 Plus            | iPhone14,8 | D28AP        | 0x1A     | 16.0         | 20A362   |
| iPhone 14 Pro             | iPhone15,2 | D73AP        | 0x0C     | 16.0         | 20A362   |
| iPhone 14 Pro Max         | iPhone15,3 | D74AP        | 0x0E     | 16.0         | 20A362   |
| iPhone 15                 | iPhone15,4 | D37AP        | 0x08     | 17.0.2       | 21A350   |
| iPhone 15 Plus            | iPhone15,5 | D38AP        | 0x0A     | 17.0.2       | 21A350   |
| iPhone 15 Pro             | iPhone16,1 | D83AP        | 0x04     | 17.0.2       | 21A350   |
| iPhone 15 Pro Max         | iPhone16,2 | D84AP        | 0x06     | 17.0.2       | 21A350   |
| iPhone 16                 | iPhone17,3 | D47AP        | 0x08     | 18.0         | 22A3354  |
| iPhone 16 Plus            | iPhone17,4 | D48AP        | 0x0A     | 18.0         | 22A3354  |
| iPhone 16 Pro             | iPhone17,1 | D93AP        | 0x0C     | 18.0         | 22A3354  |
| iPhone 16 Pro Max         | iPhone17,2 | D94AP        | 0x0E     | 18.0         | 22A3354  |
| iPhone Air                | iPhone18,4 | D23AP        | 0x08     | 26.0         | 23A341   |
| iPhone 17                 | iPhone18,3 | V57AP        | 0x0A     | 26.0         | 23A341   |
| iPhone 17 Pro             | iPhone18,1 | V53AP        | 0x0C     | 26.0         | 23A341   |
| iPhone 17 Pro Max         | iPhone18,2 | V54AP        | 0x0E     | 26.0         | 23A341   |
| iPhone 18 Pro             | iPhone19,2 | V63AP        | 0x0A     | 27.0         | 24A437   |
| iPhone 18 Pro Max (US)    | iPhone19,3 | V64AP        | 0x0C     | 27.0         | 24A437   |
| iPhone 18 Pro Max         | iPhone19,7 | V64sAP       | 0x12     | 27.0         | 24A437   |

| Mac model       | Identifier     | Chip     | Board Config | Board ID | macOS version | Build ID |
| ---             | ---            | ---      | ---          | ---      | ---           | ---      |
| Mac mini        | Macmini9,1     | M1       | J274AP       | 0x22     | 11.0.1        | 20B29    |
| MacBook Pro 14" | MacBookPro18,3 | M1 Pro   | J314sAP      | 0x08     | 12.0.1        | 21A559   |
| MacBook Pro 16" | MacBookPro18,1 | M1 Pro   | J316sAP      | 0x0A     | 12.0.1        | 21A559   |
| MacBook Pro 14" | MacBookPro18,4 | M1 Max   | J314cAP      | 0x08     | 12.0.1        | 21A559   |
| MacBook Pro 16" | MacBookPro18,2 | M1 Max   | J316cAP      | 0x0A     | 12.0.1        | 21A559   |
| Mac Studio      | Mac13,1        | M1 Max   | J375cAP      | 0x04     | 12.3          | 21E230   |
| Mac Studio      | Mac13,2        | M1 Ultra | J375dAP      | 0x0C     | 12.3          | 21E230   |
| MacBook Air 13" | Mac14,2        | M2       | J413AP       | 0x28     | 12.4          | 21F2081  |
| MacBook Pro 13" | Mac14,7        | M2       | J493AP       | 0x2A     | 12.4          | 21F2081  |
| Mac mini        | Mac14,3        | M2       | J473AP       | 0x24     | 13.2          | 22D49    |
| MacBook Pro 14" | Mac14,9        | M2 Pro   | J414sAP      | 0x04     | 13.2          | 22D49    |
| MacBook Pro 16" | Mac14,10       | M2 Pro   | J416sAP      | 0x06     | 13.2          | 22D49    |
| Mac mini        | Mac14,12       | M2 Pro   | J474sAP      | 0x02     | 13.2          | 22D49    |
| MacBook Pro 14" | Mac14,5        | M2 Max   | J414cAP      | 0x04     | 13.2          | 22D49    |
| MacBook Pro 16" | Mac14,6        | M2 Max   | J416cAP      | 0x06     | 13.2          | 22D49    |
| Mac Studio      | Mac14,13       | M2 Max   | J475cAP      | 0x0A     | 13.4          | 22F2073  |
| Mac Studio      | Mac14,14       | M2 Ultra | J475dAP      | 0x0A     | 13.4          | 22F2073  |
| MacBook Pro 14" | Mac15,3        | M3       | J504AP       | 0x22     | 14.1          | 23B2077  |
| MacBook Air 13" | Mac15,12       | M3       | J613AP       | 0x30     | 14.4          | 23E214   |
| MacBook Air 15" | Mac15,13       | M3       | J615AP       | 0x32     | 14.4          | 23E214   |
| MacBook Pro 14" | Mac15,6        | M3 Pro   | J514sAP      | 0x04     | 14.1          | 23B2077  |
| MacBook Pro 16" | Mac15,7        | M3 Pro   | J516sAP      | 0x06     | 14.1          | 23B2077  |
| MacBook Pro 14" | Mac15,8        | M3 Max   | J514cAP      | 0x44     | 14.1          | 23B2077  |
| MacBook Pro 16" | Mac15,9        | M3 Max   | J516cAP      | 0x46     | 14.1          | 23B2077  |
| MacBook Pro 14" | Mac15,10       | M3 Max   | J514mAP      | 0x44     | 14.1          | 23B2077  |
| MacBook Pro 16" | Mac15,11       | M3 Max   | J516mAP      | 0x46     | 14.1          | 23B2077  |
| Mac Studio      | Mac15,14       | M3 Ultra | J575dAP      | 0x44     | 15.3.2        | 24D2082  |
| Mac mini        | Mac16,10       | M4       | J773gAP      | 0x2A     | 15.1          | 24B2083  |
| MacBook Pro 14" | Mac16,1        | M4       | J604AP       | 0x22     | 15.1          | 24B2083  |
| MacBook Air 13" | Mac16,12       | M4       | J713AP       | 0x2C     | 15.3.2        | 24D2082  |
| MacBook Air 15" | Mac16,13       | M4       | J715AP       | 0x2E     | 15.3.2        | 24D2082  |
| Mac mini        | Mac16,11       | M4 Pro   | J773sAP      | 0x02     | 15.1          | 24B2083  |
| MacBook Pro 14" | Mac16,8        | M4 Pro   | J614sAP      | 0x04     | 15.1          | 24B2083  |
| MacBook Pro 16" | Mac16,7        | M4 Pro   | J616sAP      | 0x06     | 15.1          | 24B2083  |
| MacBook Pro 14" | Mac16,6        | M4 Max   | J614cAP      | 0x04     | 15.1          | 24B2083  |
| MacBook Pro 16" | Mac16,5        | M4 Max   | J616cAP      | 0x06     | 15.1          | 24B2083  |
| Mac Studio      | Mac16,9        | M4 Max   | J575cAP      | 0x02     | 15.3.2        | 24D2082  |
| MacBook Pro 14" | Mac17,2        | M5       | J704AP       | 0x22     | 26.0.1        | 25A8364  |
| MacBook Air 13" | Mac17,3        | M5       | J813AP       | 0x24     | 26.3.1        | 25D2128  |
| MacBook Air 15" | Mac17,4        | M5       | J815AP       | 0x26     | 26.3.1        | 25D2128  |
| Mac mini        | Mac17,16       | M5 Pro   | J873sAP      | 0x02     | 27.0          | 26A428   |
| MacBook Pro 14" | Mac17,9        | M5 Pro   | J714sAP      | 0x08     | 26.3.1        | 25D2128  |
| MacBook Pro 16" | Mac17,8        | M5 Pro   | J716sAP      | 0x0C     | 26.3.1        | 25D2128  |
| Mac Studio      | Mac17,14       | M5 Max   | J775cAP      | 0x10     | 27.0          | 26A428   |
| MacBook Pro 14" | Mac17,7        | M5 Max   | J714cAP      | 0x0A     | 26.3.1        | 25D2128  |
| MacBook Pro 16" | Mac17,6        | M5 Max   | J716cAP      | 0x0E     | 26.3.1        | 25D2128  |
| Mac Studio      | Mac17,15       | M5 Ultra | J775dAP      | 0x12     | 27.0          | 26A428   |

### Build

```Bash
$ configure.sh # Only needed once.
$ build.sh
```

### Setup

```Bash
$ setup-ios.sh <iPhone ID> <iOS version> <IPSW file>
$ setup-macos.sh <Mac ID> <macOS version> <IPSW file>
```

### Boot

```Bash
$ boot-ios.sh <iPhone ID> <iOS version> <firmware/DeviceID__BuildID>
$ boot-macos.sh <Mac ID> <macOS version> <firmware/DeviceID__BuildID>
```

### Example

Assume that we wish to boot iOS 18 on an emulated iPhone 16.

```Bash
$ setup-ios.sh iPhone17,3 18.0 iPhone17,3_18.0_22A3354_Restore.ipsw
$ boot-ios.sh iPhone17,3 18.0 firmware/22A3354__iPhone17,3/
```

Assume that we wish to boot macOS 12.4 on an emulated MacBook Pro 13" (M2).

```Bash
$ setup-macos.sh Mac14,2 12.4 UniversalMac_12.4_21F2081_Restore.ipsw
$ boot-macos.sh Mac14,2 12.4 firmware/21F2081__Mac14,2/
```

### Contributions

We welcome bug patches and significant improvements.

### References

* QEMU - ARM64 CPU emulation, TCG, MMU, memory management and device infrastructure: https://gitlab.com/qemu-project/qemu
* Chefkiss' Inferno - Apple CPU models, interrupt controllers, UART, Mach-O loading, device tree handling and boot infrastructure: https://github.com/ChefKissInc/Inferno
* Trung Nguyen Hoang's qemu-t8030 - iPhone 11 emulation with QEMU: https://github.com/TrungNguyen1909/qemu-t8030
* blacktop's ipsw - Firmware extraction and inspection tooling: https://github.com/blacktop/ipsw
* Apple's open source distribution of the XNU kernel - CPU identification, Apple specific registers, boot arguments, NVRAM formats and kernel initialization behavior: https://github.com/apple-oss-distributions/xnu
* Asahi Linux's Apple proprietary instructions - Apple specific instruction encodings and guarded execution: https://asahilinux.org/docs/hw/cpu/apple-instructions/
* Asahi Linux's m1n1 - Apple CPU register definitions: https://github.com/AsahiLinux/m1n1/blob/main/src/cpu_regs.h
* Hack Different's apple-knowledge - Implementation defined register names and encodings: https://github.com/hack-different/apple-knowledge/blob/main/_data/registers.yaml
* Asahi Linux's and Linux's Apple AIC driver - AIC2 register layout and interrupt behavior: https://github.com/torvalds/linux/blob/master/drivers/irqchip/irq-apple-aic.c
* util-linux's ARM CPU part number verification: https://github.com/util-linux/util-linux/blob/master/sys-utils/lscpu-arm.c
* ipsw.me's device list - iPhone board identifiers and SoC relationships: https://ipsw.me/product/iPhone/
* Asahi Linux's device list - Mac board identifiers and SoC relationships: https://asahilinux.org/docs/hw/devices/device-list/
* Asahi Linux's AIC documentation - Interrupt-controller register behavior: https://asahilinux.org/docs/hw/soc/aic/
* Asahi Linux's and Linux's wathdog driver - Watchdog registers and timer behavior: https://github.com/torvalds/linux/blob/master/drivers/watchdog/apple_wdt.c
* Linux's Apple device trees - Hardware addresses, interrupt assignments and peripheral layouts: https://github.com/torvalds/linux/tree/master/arch/arm64/boot/dts/apple
* Asahi Linux's and Linux's Apple AIC driver - AIC2 layout and multiple die configurations: https://github.com/torvalds/linux/blob/master/drivers/irqchip/irq-apple-aic.c
