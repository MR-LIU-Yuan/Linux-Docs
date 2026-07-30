修改了arch/arm64/boot/dts/rockchip/Makefile,
向其中添加了rk3566-tspi.dts的编译.
添加了rk356x.dtsi里面的usb2phy1的设备树描述 
修改了drivers里面的irqchip中irq-gic-v3-its.c中
its_enable_rk3588001函数，向其中添加了rk3566和rk3568
来强行关闭两种配置从而保证系统启动时不会被its卡住
wifi适配主要是修改设备树，参考设备树中的wifi相关配置

# kernel修改

- [x] 添加tspi板极构建文件
- [x] 添加tspi专属设备树文件
- [x] 修复tspi启动被its卡死的问题

> **需要对kernel源码进行部分修改。**<br>
> kernel下载地址：[github](https://github.com/rockchip-linux/kernel/tree/develop-6.6)

## 设置环境变量
> ARCH=arm64
> CROSS_COMPILE=aarch64-none-linux-gnu-
> 交叉编译器根据自己的实际情况配置

## 创建rk3566-tspi设备树文件

> 设备树部分配置详见 
> /work/rockchip/2026.05.24/docs/dts

进入`arch/arm64/boot/dts/rockchip`目录，可以看到有很多设备树。
我们选择`rk3566-lubancat-1.dts`为参考设备树，并在此基础上进行修改。
复制`rk3566-lubancat-1.dts`为`rk3566-tspi.dts`。

### 电源域配置( **!!!重要!!!** )
> **如果电源域配置有误，容易造成设备烧毁，因此需要谨慎排查。**

首先配置rk809的电源域，根据自己实际的硬件设计进行设置。本人使用泰山派rk3566开发板，因此配置如下：
 ``` DTS
&pmu_io_domains {
	pmuio2-supply = <&vcc3v3_pmu>;
	vccio1-supply = <&vccio_acodec>;
	vccio3-supply = <&vccio_sd>;
	vccio4-supply = <&vcc_1v8>;
	vccio5-supply = <&vcc_3v3>;
	vccio6-supply = <&vcc_1v8>;
	vccio7-supply = <&vcc_3v3>;
	status = "okay";
};
 ```

### 配置rk809电源管理芯片

查看`vdd_cpu`、`rk809`节点配置是否正确。  
如果rk809只有一种默认模式的话，需要注意检查`pinctrl/pmic_init`节点配置。
泰山派的rk809刚好挂载在i2c0总线上，因此暂时不做修改。

### 配置usb2.0（烧录usb口）
检查自己的usb otg烧录口电源使能引脚是否配置正确，如果配置不正确，容易出现rockchip download模式无法识别到usb口的问题。需要关注`pinctrl/usb`节点。  
泰山派rk3566使用`GPIO4_C4_d`来控制两个usb的供电，因此只需要配置一个即可。将另一个`vcc5v0_usb30_host`的电源配置更改正确。

### 配置设备树文件到最小可启动状态

- 添加`#include "rk3568-linux.dtsi"`到头文件区域。
---
- 由于`rk3568-linux.dtsi`内部已经启用了fiq-debuger,并且和uart2冲突，因此需要删除`uart2`节点。
- 删除`gmac1_clkin`节点。
- 删除`hdmi-con`节点。
- 可以参照板子led灯引脚配置一个led灯。也可以删除`gpio-leds`节点。
- 电源节点可删可不删。
- 删除`combphy1`和`combphy2`节点。
- 删除`hdmi`、`hdmi_in`、`hdmi_out`和`hdmi_sound`节点。
- 删除`i2s1_8ch`节点。
- 删除`gmac1`节点。
- 删除`mido1`节点。
- 删除`pcie2x1`节点。
- 删除`saradc`节点。
- 删除`tsadc`节点。
- 删除`/* USB Host_2/USB Host_3 USB 2.0 Comb */`注释之后的所有内容。

### 添加泰山派设备树到Makefile(可选)
> 如果将我们的设备树添加到kernel的Makefile设备树中，在我们调用`make`命令进行编译的时候就会自动将我门的设备树进行编译，但是会同时编译大量与我们板子不相符的设备树文件，因此我的建议是不将设备树添加到Makefile文件里面，直接使用命令单独编译设备树。

打开`arch/arm64/boot/dts/rockchip/Makefile`文件，在文件末尾添加`dtb-$(CONFIG_ARCH_ROCKCHIP) += rk3566-tspi.dtb`即可。

## 添加板极配置文件
配置文件目录在 `/work/kernel-develop-6.6/arch/arm64/configs`。
使用 `make rockchip_linux_defconfig rk3566.config` 生成rk3566的板级配置。

### 定制内核配置
使用`make menuconfig`命令即可进入图形化配置界面。

## 生成kernel镜像

本节需要生成内核文件以及dtb文件。  
如果使用uboot的distro方式启动，则不需要使用mkimng脚本构建img镜像。

### 编译内核
使用`make Image.lz4 -j$(nproc)`命令开始编译。

### 编译设备树
使用`make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- rockchip/rk3566-tspi.dtb -j20`命令编译设备树。

### 生成img镜像
使用`scripts/mkimg --dtb rk3566-tspi.dtb`命令生成img镜像。
镜像默认名字为boot.img并且位于kernel根目录下。

## 烧录kernel镜像

使用`upgrade_Tool DI -boot boot.img`命令烧录，重启开发板，可以看到kernel已经被正常引导。

如果使用distro方式启动参见[DISTRO配置](distro_config.md)

## DEBUG

### 解决`Secondary CPU x initializing`卡顿问题
此时启动内核如果出现在上述log处等待时间长的现象，可以通过本节解决。

打开`drivers/irqchip/irq-gic-v3-its.c`文件。找到`static bool __maybe_unused its_enable_rk3588001(void *data)`函数，按以下部分修改即可解决。
修改前：
``` C
static bool __maybe_unused its_enable_rk3588001(void *data)
{
	struct its_node *its = data;

	if (!of_machine_is_compatible("rockchip,rk3588") &&
	    !of_machine_is_compatible("rockchip,rk3588s"))
		return false;

	its->flags |= ITS_FLAGS_FORCE_NON_SHAREABLE;
	gic_rdists->flags |= RDIST_FLAGS_FORCE_NON_SHAREABLE;

	return true;
}
```
修改后：
``` C
static bool __maybe_unused its_enable_rk3588001(void *data)
{
	struct its_node *its = data;

	if (!of_machine_is_compatible("rockchip,rk3588") &&
	    !of_machine_is_compatible("rockchip,rk3566") &&
	    !of_machine_is_compatible("rockchip,rk3568") &&
	    !of_machine_is_compatible("rockchip,rk3588s"))
		return false;
		
	its->flags |= ITS_FLAGS_FORCE_NON_SHAREABLE;
	gic_rdists->flags |= RDIST_FLAGS_FORCE_NON_SHAREABLE;

	return true;
}
```