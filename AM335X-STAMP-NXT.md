## 1. **Host System Requirements** 

Host machine running a GNU/Linux OS preferably Ubuntu 18.04. 

>Please ensure you have git installed in your host machine.

    $ sudo apt-get install git

>Create a buildroot workspace directory.

    $ mkdir buildroot_workspace
    $ cd buildroot_workspace
    $ mkdir buildroot-outputs

>Clone the **buildroot** directory into your host system.

    $ git clone git://git.busybox.net/buildroot  
    $ cd buildroot
    $ git checkout 2023.02.x
    $ cd ..

>Clone the **buildroot external** repository.

    $ git clone https://calixtolinuxplatform@bitbucket.org/calixtolinuxplatform/buildroot-external-calixto.git
    $ cd buildroot-external-calixto
    $ git checkout 2023.02.x

>Now run the script file to install basic packages required for building the images.

> [!Note]
>
>This script was tested for Ubuntu 18.04. You may have to manually install packages if Ubuntu 18.04 is not your distribution.
   
    $ sudo ./install_prerequisites.sh 
    $ cd ..

## 2. **Building** 

>Building sample image using default defconfigs provided by calixto. Select the defconfig file according to DDR size.
>   
>  - am335x-stamp-nxt256_defconfig    --> **256MB** DDR3
>   
>  - am335x-stamp-nxt512_defconfig    --> **512MB** DDR3
>   
>  - am335x-stamp-nxt1024_defconfig   --> **102MB** DDR3

    $ make BR2_EXTERNAL=$PWD/buildroot-external-calixto -C $PWD/buildroot O=$PWD/buildroot-outputs/output-am335x-stamp-nxt AM335X_STAMP_NXT_DEFCONFIG

    $ cd buildroot-outputs/output-am335x-stamp-nxt

    $ make -C ../../buildroot O=$(pwd) menuconfig

    $ make clean

    $ make

## 3. **Output Image Location**

>The Images for am335x stamp SOM will be in following directory.
>  
> **calixto-images/am335x-stamp-nxt**

## 4. **Booting**

### 4.1 SD Card
> 
> >First check whether following files are in the output directory.
 
  > [!important]
  >
  > * create-sdcard-boot.sh
  > * MLO
  > * MLO.byteswap
  > * u-boot.img
  > * rootfs.tar

>
>     $ ls calixto-images/versa256/buildroot-image/SD_Card/
>    
> 
> >Insert SD Card in to the host system and prepare SD card.
>
>     $ cd calixto-images/versa256/buildroot-image/SD_Card
> 
>     $ ./create-sdcard-boot.sh
> 
>     $ cd -
>
> >Now insert the same SD Card to the slot in the board, power ON.
>
### 4.2 eMMC
> 
> In order to use built in eMMC as rootfs location, first it has to flashed. The image can either be flashed after booting from SD Card. In situation where one doesn't have SD Card slot built in to their custom board, the image also can be flashed through Ethernet.
> 
> * Flashing Image from SD Card.
> > Boot from SD Card as described in the previous section.
> > Then run following script in the target board.
> >
> >     root@versa-nxt:~# cd /etc/
> >     root@versa-nxt:/etc# ./flash_emmc.sh
> >
> > After completion of flashing,Power off,Remove SD Card and Power ON.
>
> * Flashing Image from Ethernet.
> > * On target set to boot from ethernet for flashing.
> >
> >      root@versa-nxt:~# fw_setenv boot_targets flasher
> >
> > It can be set from u-boot prompt by.
> >
> >      U-Boot# setenv boot_targets flasher
> >      U-Boot# saveenv
> >      U-Boot# boot
> >
> * Setup a [tftp Server](https://bitbucket.org/calixtolinuxplatform/calixto-buildroot/wiki/Steps%20to%20create%20tftp%20server) in the host machine.
> * Change Ethernet IPv4 Settings in the host machine.
> > Open Network Connections Window(Go to VPN Connections->Configure VPN).
> >
> > Edit Wired Connection 1 (Ethernet->Wired Connection 1->Edit).
> >
> > Change Method in IPv4 Setting as Shared to Other Computers and Save it.
> * Restart the host machine.
> * Ensure following files are in the output build directory:
> >
> >      $ ls calixto-images/versa256/buildroot-image/eMMC-ethflasher/
> >

 > [!important]
 >
 >  * am335x-calixto-nxt.dtb
 >  * flasher.sh
 >  * rootfs.tar
 >  * zImage
 >

> * Copy all files to **tftpboot** folder in your host.
> >
> >      $ cp calixto-images/versa256/buildroot-image/eMMC-ethflasher/* /tftpboot/
> >
>
> * Connect ethernet cable to target board.
> * After completion of flashing restart the board.
>

### 4.3 NFS

> * On target set to boot from Ethernet for flashing.
> >
> >      root@versa-nxt:~# fw_setenv boot_targets net
> >
> >It can be set from u-boot prompt by.
> >
> >      U-Boot# setenv boot_targets net
> >      U-Boot# saveenv
> >      U-Boot# boot
> >
> * Setup a [tftp Server](https://bitbucket.org/calixtolinuxplatform/calixto-buildroot/wiki/Steps%20to%20create%20tftp%20server) in the host machine.
> * Setup a [NFS Server](https://bitbucket.org/calixtolinuxplatform/calixto-buildroot/wiki/Steps%20to%20create%20NFS%20server) in the host machine.
> * Change Ethernet IPv4 Settings in the host machine.
> > Open Network Connections Window(Go to VPN Connections->Configure VPN).
> >
> > Edit Wired Connection 1 (Ethernet->Wired Connection 1->Edit).
> >
> > Change Method in IPv4 Setting as Shared to Other Computers and Save it.
> * Restart the host machine.
> * Ensure following files are in the output build directory:
> >
> >      $ ls calixto-images/versa256/buildroot-image/nfs/
> >

 > [!important]
 >
 >  * am335x-calixto-nxt.dtb
 >  * rootfs.tar
 >  * zImage
 >

> * Copy all files to **tftpboot** folder in your host.
> >
> >      $ cp calixto-images/versa256/buildroot-image/nfs/zImage /tftpboot/
> >      $ cp calixto-images/versa256/buildroot-image/nfs/am335x-calixto-nxt.dtb /tftpboot/
> >
> * Extract rootfs in your host.
> >
> >      $ rm -rf /export/rootfs/*
> >      $ tar -xf calixto-images/versa256/buildroot-image/nfs/rootfs.tar -C /export/rootfs/
> >
>
> * Connect Ethernet cable to target board.
> * Restart the board.
>

## 5. **Configuring Kernel**

> Please go through _**board/calixto/versa-nxt/docs/Calixto-AM335x-VERSA-SOM-Data_Manual-V07.pdf**_ for mapping SOM pin numbers to processor pins. Then, According to your need add and/or remove device tree entries from default device tree source file. [TI Pin Mux tool](https://dev.ti.com/pinmux/app.html) can be used for generating dts entry for pins. 

    $ gedit board/calixto/versa-nxt/linux-calixto_4.1.18/ddr256/am335x-calixto-nxt.dts

   >Now Configure the kernel options according to your need and build the image.

    $ make linux-menuconfig
    $ make linux-rebuild
    $ make
  
  >Test the image with new kernel on the target board and if everything is working as you wished it to be, save the kernel configuration file.

    $  cp output/build/linux-4.1.18/.config board/calixto/versa-nxt/linux-calixto_4.1.18/calixto_nxt_linux_defconfig

## 6. **Configuring rootfs**

   >First build image with your customization using menuconfig.

    $ make menuconfig
    $ make

   >Test the image on the target board,and if everything is fine save the configuration for future use.

    $ cp .config configs/custom_imagename_defconfig


## 7. **Building Applications**

   >Before starting to build set cross compiler definitions.  
   >For setting cross compiler path, change buildroot_path variable in buildroot/board/calixto/am335x/compiler_settings.sh   
   >For eg   buildroot_path=/home/user to  buildroot_path=/home/sooraj/project/ 
   >Now source the script:

    $ source buildroot/board/calixto/am335x/compiler_settings.sh 

   >Go to your application and build it.
   >To add the application in the rootfs append post build script of the SOM. 

    install -D -m 755 /your_app_path_in_host $TARGET_DIR/your_app_path_in_target
   
   >post build script will be in board/calixto/versa-nxt/post-build.sh

> [!Note]
>
> Please go through sample applications in the below repository.

     $ git clone https://calixtolinuxplatform@bitbucket.org/calixtolinuxplatform/linux-sampleapps.git
  
## 8. **Updating Bootloader**

   >Calixto Versa SOMs are preloaded with latest u-boot. Calixto may do some feature enhancement in u-boot. To  use the latest version of u-boot.

   >On target set to boot from SD card and set boot-delay so that we can get into u-boot prompt.

    root@versa-nxt:~# fw_setenv boot_targets mmc
    root@versa-nxt:~# fw_setenv bootdelay 3

   >Do a clean build.

    $ make clean
    $ make calixto_versa256_defconfig
    $ make

   >Insert SD Card in to the host system and prepare SD card.

    $ cd calixto-images/versa256/buildroot-image/SD_Card
    $ ./create-sdcard-boot.sh
    $ cd -

   >Now insert the same SD Card to the slot in the board, power ON, and Hit any key to stop autoboot.
   >Then give following commands from the u-boot prompt.

    U-Boot# run reflash_spi
    U-Boot# reset 


- - - 
## 9. **Frequently Asked Questions**

1. How to set a custom MAC address to the Ethernet PHY on AM335x based SOMs❓ 
> Ans: Assume the MAC to be set is f0:ee:f1:54:35:09. You can set a custom MAC by executing the following command from the console
>
>     root@versa-nxt:~# fw_setenv ethaddr f0:ee:f1:54:35:09  
>
2. If we don't plan to use the SD card slot on our custom board based on VERSA SOM, is there another way to flash the generated image into eMMC❓ 
> Ans: Yes, please refer to the _**Flashing Image from Ethernet**_ section on this page.
>
3. How to remove Linux kernel messages during booting (quiet boot)❓ 
> Ans: Running the following command will remove all kernel-related messages other than errors from the console.
>  
>     root@versa-nxt:~# fw_setenv optargs quiet 
> 
>Please run the following command from console to enable it.
>  
>     root@versa-nxt:~# fw_setenv optargs 
> 
4. How to change bootdelay in u-boot❓ 
> Ans: The default bootdelay in u-boot is 3 seconds, One can remove the delay , (i.e., set it to 0) by executing:
>
>     root@versa-nxt:~# fw_setenv bootdelay 0
- - -