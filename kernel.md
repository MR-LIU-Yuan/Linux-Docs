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

## 添加板极配置文件
使用 `make rockchip_linux_defconfig rk3566.config` 生成rk3566的板级配置。

