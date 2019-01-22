First flash latest uboot image. Reset the environment to default.

`bubt`

`reset`

`env default -a`

`saveenv`

Next set the serverip and ipaddr variables and add gpio. Set the eth1 mac address from the label on the bottom. Run stage3 command which will pull the FIT image via tftp:

`setenv serverip`

`setenv ipaddr`

`setenv gpio 'gpio clear 12; gpio clear 40; gpio clear 45;'`

`setenv stage3 'run gpio; setenv bootargs $console; tftpboot $kernel_addr_r $initramfs_name; bootm $kernel_addr_r'`

`set eth1addr xx:xx:xx:xx:xx:xx`

`setenv bootcmd 'run gpio; run emmc_boot'`

`saveenv `

`run stage3`

Once the FIT image has booted, transfer the openwrt-mvebu-cortexa53-uDPU-sysupgrade.tar.gz to device and run:

`sysupgrade openwrt-mvebu-cortexa53-uDPU-sysupgrade.tar.gz`