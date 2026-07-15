修改了arch/arm64/boot/dts/rockchip/Makefile,
向其中添加了rk3566-tspi.dts的编译.
添加了rk356x.dtsi里面的usb2phy1的设备树描述 
修改了drivers里面的irqchip中irq-gic-v3-its.c中
its_enable_rk3588001函数，向其中添加了rk3566和rk3568
来强行关闭两种配置从而保证系统启动时不会被its卡住
wifi适配主要是修改设备树，参考设备树中的wifi相关配置

# kernel修改
