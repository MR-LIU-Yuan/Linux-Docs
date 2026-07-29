
# uboot修改

- [x] 将kernel启动更改为使用extlinux方式。
- [x] 从boot分区读取启动logo。
- [x] 添加extlinux启动时对dtbo的解析。
- [x] 配置从boot文件系统分区读取rk-kernel.dtb

> **需要对u-boot源码进行部分修改。**<br>
> uboot下载地址：[github](https://github.com/rockchip-linux/u-boot/tree/next-dev)

- [uboot修改](#uboot修改)
	- [1 修改从boot分区读取logo](#1-修改从boot分区读取logo)
		- [1.1 修改读取logo逻辑代码](#11-修改读取logo逻辑代码)
	- [2. 添加uboot下的distro dtbo解析](#2-添加uboot下的distro-dtbo解析)
		- [2.1 修改cmd/pxe.c](#21-修改cmdpxec)
	- [3 修改默认环境变量](#3-修改默认环境变量)
	- [4 添加rk3566\_lckfb板级支持包](#4-添加rk3566_lckfb板级支持包)
	- [5 添加lckfb\_rk3566设备树](#5-添加lckfb_rk3566设备树)
	- [6 启用extlinux](#6-启用extlinux)
	- [7 构建uboot](#7-构建uboot)
	- [8 烧录uboot](#8-烧录uboot)
	- [9 debug](#9-debug)
		- [9,1 启动内核时出现No RNG device](#91-启动内核时出现no-rng-device)


## 1 修改从boot分区读取logo
rockchip默认的开机logo是在将启动logo打包在resource.img中和boot.img一起烧录到boot分区中，因此需要修改源码让u-boot能够从boot分区读取开机logo。

### 1.1 修改读取logo逻辑代码
1. 找到 `drivers/video/drm/rockchip_display.c`
2. 添加头文件：
   ``` C
   #include <asm/io.h>
    ...
    // 添加代码 --begin--
    #include <fs.h>
    // 添加代码 --end--
    ...
    #define DRIVER_VERSION	"v1.0.1"
   ```
3. 修改函数 `load_bmp_logo` ：
   ``` C
   // 修改前代码：
    len = rockchip_read_resource_file(bmp_data, bmp_name, 0, MAX_IMAGE_BYTES);
    if (len < 0) {
        ret = -EINVAL;
        goto free_bmp_data;
    }

    // 修改后代码：
    len = rockchip_read_resource_file(bmp_data, bmp_name, 0, MAX_IMAGE_BYTES);
	if (len < 0) {

		char *devnum, *devtype, *devplist;
		char devnum_part[12];
		char root_bmp_name[20];
		devplist = env_get("devplist"); // 获取分区号
		if (!devplist)
			devplist = "1";

		devtype = env_get("devtype"); // 获取设备类型，如emmc
		devnum = env_get("devnum"); // 获取设备号
		sprintf(devnum_part, "%s:%s", devnum, devplist);
		sprintf(root_bmp_name,"/%s",bmp_name); // 组合logo所在地址

		if(fs_set_blk_dev(devtype, devnum_part, FS_TYPE_ANY)) { // 尝试设置logo所在分区
			printf("Error: failed to set blk dev (%s %s) for logo\n", devtype, devnum_part);
			ret = -EINVAL;
        	goto free_bmp_data;
		}
		loff_t actread;
		if (fs_read(root_bmp_name, (ulong)bmp_data, 0, MAX_IMAGE_BYTES, &actread)) { // 尝试从分区读取logo
			printf("Error: failed to read %s from mmc 0:1\n", root_bmp_name);
			ret = -EINVAL;
			goto free_bmp_data;
		}
		len = (int)actread; // 赋值图片大小
	}
   ```

## 2. 添加uboot下的distro dtbo解析

> ## 参考香橙派的uboot中cmd/pxe.c和include/configs/rk3568_common.h代码为uboot添加fdtoverlays支持<br>[github-pxe.c](https://github.com/orangepi-xunlong/u-boot-orangepi/blob/v2017.09-rk3588-logo/cmd/pxe.c)<br>[github-rk3568_common.h](https://github.com/orangepi-xunlong/u-boot-orangepi/blob/v2017.09-rk3588-logo/include/configs/rk3568_common.h)

### 2.1 修改cmd/pxe.c
1. 修改结构体 `struct pxe_label` 定义
``` C
struct pxe_label {
    char *fdtdir;
    // 添加代码 --begin--
    char *fdtoverlays;
    // 添加代码 --end--
	int ipappend;
};
```
2. 修改函数 `label_destroy` 定义
```C
if (label->fdtdir)
		free(label->fdtdir);
    // 添加代码 --begin--
	if (label->fdtoverlays)
		free(label->fdtoverlays);
    // 添加代码 --end--
	free(label);
```
3. 在函数 `label_localboot` 末尾添加
```C
/*
 * Loads fdt overlays specified in 'fdtoverlays'.
 */
 #ifdef CONFIG_OF_LIBFDT_OVERLAY
 static void label_boot_fdtoverlay(cmd_tbl_t *cmdtp, struct pxe_label *label)
 {
	 char *fdtoverlay = label->fdtoverlays;
	 struct fdt_header *working_fdt;
	 char *fdtoverlay_addr_env;
	 ulong fdtoverlay_addr;
	 ulong fdt_addr;
	 int err;
 
	 /* Get the main fdt and map it */
	 fdt_addr = simple_strtoul(env_get("fdt_addr_r"), NULL, 16);
	 working_fdt = map_sysmem(fdt_addr, 0);
	 err = fdt_check_header(working_fdt);
	 if (err)
		 return;
 
	 /* Get the specific overlay loading address */
	 fdtoverlay_addr_env = env_get("fdtoverlay_addr_r");
	 if (!fdtoverlay_addr_env) {
		 printf("Invalid fdtoverlay_addr_r for loading overlays\n");
		 return;
	 }
 
	 fdtoverlay_addr = simple_strtoul(fdtoverlay_addr_env, NULL, 16);
 
	 /* Cycle over the overlay files and apply them in order */
	 do {
		 struct fdt_header *blob;
		 char *overlayfile;
		 char *end;
		 int len;
 
		 /* Drop leading spaces */
		 while (*fdtoverlay == ' ')
			 ++fdtoverlay;
 
		 /* Copy a single filename if multiple provided */
		 end = strstr(fdtoverlay, " ");
		 if (end) {
			 len = (int)(end - fdtoverlay);
			 overlayfile = malloc(len + 1);
			 strncpy(overlayfile, fdtoverlay, len);
			 overlayfile[len] = '\0';
		 } else
			 overlayfile = fdtoverlay;
 
		 if (!strlen(overlayfile))
			 goto skip_overlay;
 
		 /* Load overlay file */
		 err = get_relfile_envaddr(cmdtp, overlayfile,
					   "fdtoverlay_addr_r");
		 if (err < 0) {
			 printf("Failed loading overlay %s\n", overlayfile);
			 goto skip_overlay;
		 }
 
		 /* Resize main fdt */
		 fdt_shrink_to_minimum(working_fdt, 8192);
 
		 blob = map_sysmem(fdtoverlay_addr, 0);
		 err = fdt_check_header(blob);
		 if (err) {
			 printf("Invalid overlay %s, skipping\n",
					overlayfile);
			 goto skip_overlay;
		 }
 
		 err = fdt_overlay_apply_verbose(working_fdt, blob);
		 if (err) {
			 printf("Failed to apply overlay %s, skipping\n",
					overlayfile);
			 goto skip_overlay;
		 }
 
 skip_overlay:
		 if (end)
			 free(overlayfile);
	 } while ((fdtoverlay = strstr(fdtoverlay, " ")));
 }
 #endif
```
4. 修改函数 `label_boot` 定义：
```C
        if (fdtfile) {
			int err = get_relfile_envaddr(cmdtp, fdtfile, "fdt_addr_r");
			free(fdtfilefree);
			if (err < 0) {
				printf("Skipping %s for failure retrieving fdt\n",
						label->name);
				return 1;
			}
// 添加代码 --begin--  
#ifdef CONFIG_OF_LIBFDT_OVERLAY
			if (label->fdtoverlays)
				label_boot_fdtoverlay(cmdtp, label);
#endif
// 添加代码 --end--
		} else {
			bootm_argv[3] = NULL;
		}
```
5. 修改枚举 `enum token_type` 定义：
```C
enum token_type {
    ...
    T_FDTDIR,
    // 添加代码 --begin--  
	T_FDTOVERLAYS,
    // 添加代码 --end--  
	T_ONTIMEOUT,
    ...
};
```
6. 修改结构体 `struct token keywords` 定义：
```C
static const struct token keywords[] = {
    ...
    {"fdtdir", T_FDTDIR},
    // 添加代码 --begin--  
	{"fdtoverlays", T_FDTOVERLAYS},
    // 添加代码 --end--  
	{"ontimeout", T_ONTIMEOUT,},
    ...
};
```
7. 修改函数 `parse_label` 定义：
```C
        case T_FDTDIR:
			if (!label->fdtdir)
				err = parse_sliteral(c, &label->fdtdir);
			break;
		// 添加代码 --begin--  
		case T_FDTOVERLAYS:
			if (!label->fdtoverlays)
				err = parse_sliteral(c, &label->fdtoverlays);
			break;
        // 添加代码 --end--  
		case T_LOCALBOOT:
			label->localboot = 1;
			err = parse_integer(c, &label->localboot_val);
			break;
```

## 3 修改默认环境变量
1. 找到 `include/configs/rk3568_common.h` 文件。
2. 修改宏定义 `#define ENV_MEM_LAYOUT_SETTINGS`：
```C
#define ENV_MEM_LAYOUT_SETTINGS \
	"scriptaddr=0x00c00000\0" \
	"pxefile_addr_r=0x00e00000\0" \
	"fdtoverlay_addr_r=0x08200000\0" \
	"fdt_addr_r=0x08300000\0" \
	"kernel_addr_r=0x00280000\0" \
	"kernel_addr_c=0x04080000\0" \
	"ramdisk_addr_r=0x0a200000\0"
```

## 4 添加rk3566_lckfb板级支持包
1. 进入 `board/rockchip/` 目录中，复制 `evb_rk3568` 目录为 `rk3566_lckfb` ，进入`rk3566_evb` 目录
2. 修改 `Kconfig`
```python
if TARGET_LCKFB_RK3566

config SYS_BOARD
	default "lckfb_rk3566"

config SYS_VENDOR
	default "rockchip"

config SYS_CONFIG_NAME
	default "lckfb_rk3566"

config BOARD_SPECIFIC_OPTIONS # dummy
	def_bool y

endif
```
3. 将 `evb_rk3568.c` 重命名为 `lckfb_rk3566.c`
4. 修改 `Makefile`
```Makefile
#
# SPDX-License-Identifier:	GPL-2.0+
#
# Copyright (c) 2020 Rockchip Electronics Co., Ltd
#

obj-y	+= lckfb_rk3566.o
```
5. 修改 `arch/arm/mach-rockchip/rk3568/Kconfig`  
```python
config TARGET_EVB_RK3568
	bool "EVB_RK3568"
	select BOARD_LATE_INIT
	help
	  RK3568 EVB is a evaluation board for Rockchp RK3568.
# 添加代码 --begin--
config TARGET_LCKFB_RK3566
	bool "LCKFB_RK3566"
	select BOARD_LATE_INIT
	help
	  RK3566 LCKFB is JLC board for me.
# 添加代码 --end--
config SYS_SOC
	default "rockchip"

...

source board/rockchip/evb_rk3568/Kconfig
# 修改代码 --begin--
source board/rockchip/lckfb_rk3566/Kconfig
# 修改代码 --end--
endif
```

6. 进入 `include/configs` 目录，将 `evb_rk3568.h` 复制为 `lckfb_rk3566.h`

## 5 添加lckfb_rk3566设备树
1. 进入 `arch/arm/dts`目录
2. 复制 `rk3568-evb.dts` 为 `rk3566-lckfb.dts`
3. 回到u-boot根目录
4. 进入 `configs` 目录
5. 复制 `rk3568_defconfig` 为 `rk3566_lckfb_defconfig`
   
## 6 启用extlinux
1. `ROCKCHIP_EARLY_DISTRO_DTB` 用来启用uboot的DISTRO模式。
2. `ROCKCHIP_EARLY_DISTRO_DTB_PATH` 用来选择uboot下的dtb，一般默认为/rk-kernel.dtb.
3. 修改 `rk3566_lckfb_defconfig`
```bash
# CONFIG_TARGET_EVB_RK3568=y
CONFIG_TARGET_LCKFB_RK3566=y
 ...
# CONFIG_DEFAULT_DEVICE_TREE="rk3568-evb"
CONFIG_DEFAULT_DEVICE_TREE="rk3566-rk3566"
CONFIG_ROCKCHIP_EARLY_DISTRO_DTB=y
CONFIG_ROCKCHIP_EARLY_DISTRO_DTB_PATH="/rk-kernel.dtb"
```
> 注：CONFIG_TARGET_LCKFB_RK3566参数中的 `TARGET_LCKFB_RK3566` 需要和5.2中的 `TARGET_LCKFB_RK3566`一致

## 7 构建uboot

1. 下载RKBIN<br>
[github-rkbin](https://github.com/rockchip-linux/rkbin)

2. 修改 `make.sh` 脚本
```bash
########################################### User can modify #############################################
RKBIN_TOOLS= # rkbin/tools所在目录
CROSS_COMPILE_ARM32= # arm32交叉编译工具链
CROSS_COMPILE_ARM64= # arm64交叉编译工具链
########################################### User not touch #############################################
```
> 如果有交叉编译工具链名字不是 `aarch64-linux-gnu-` 和
> `arm-linux-gnueabihf-` 的话，需要找到下面函数将其改成正确的
> 例如使用 `aarch64-none-linux-gnu-` 和 `arm-none-linux-gnueabihf-` 时需要修改为：

```bash
function select_toolchain(){
	if [ "${ARG_COMPILE}" != "y" ]; then
		if [ -f ${CC_FILE} ]; then
			CROSS_COMPILE_ARM32=`cat ${CC_FILE}`
			CROSS_COMPILE_ARM64=`cat ${CC_FILE}`
		else
			if grep -q '^CONFIG_ARM64=y' .config ; then
				CROSS_COMPILE_ARM64=$(cd `dirname ${CROSS_COMPILE_ARM64}`; pwd)"/aarch64-none-linux-gnu-"
			else
				CROSS_COMPILE_ARM32=$(cd `dirname ${CROSS_COMPILE_ARM32}`; pwd)"/arm-none-linux-gnueabihf-"
			fi
		fi
	fi

	...
}

```



1. 编译
```bash
# 执行bash脚本
./make.sh rk3566-lckfb
```
 
## 8 烧录uboot
```bash
upgrade_tool DI -uboot uboot.img
```

## 9 debug
### 9,1 启动内核时出现No RNG device
> 解决办法：找到 `common/fdt_support.c` 中的 `fdt_chosen` 函数，注释掉以下代码：
```C
	if (IS_ENABLED(CONFIG_BOARD_RNG_SEED) && !board_rng_seed(&buf)) {
		err = fdt_setprop(fdt, nodeoffset, "rng-seed",
				  abuf_data(&buf), abuf_size(&buf));
		abuf_uninit(&buf);
		if (err < 0) {
			printf("WARNING: could not set rng-seed %s.\n",
			       fdt_strerror(err));
			return err;
		}
	}
```