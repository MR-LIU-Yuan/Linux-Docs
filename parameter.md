# parameter修改

> 由于只需要用到uboot、kernel、rootfs三部分，因此为了最大化利用硬盘空间仅划分了三部分。<br>
> CMDLINE中mtdparts=rk29xxnand:之后的内容格式为：size@start_addr(parameter_name:flags)<br>
> 例如:0x00040000@0x00006000(boot:bootable)<br>
> 所有数值的单位是 sector，1个 sector 为512Bytes。<br>
> 因此boot分区的大小为0x40000 >> 11 = 128MB<br>
> 由于kernel启动时会从带bootable标志的分区寻找设备树和kernel镜像，因此需要给boot分区加上bootable标志。<br>
> 其余部分没有改变  
> 相关文档在Docs/docs/common/TOOL/Rockchip_Introduction_Partition_CN.pdf中。

``` bash
FIRMWARE_VER: 1.0
MACHINE_MODEL: RK3568
MACHINE_ID: 007
MANUFACTURER: RK3568
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 0xffffffff
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE: mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00040000@0x00006000(boot:bootable),-@0x00046000(rootfs:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9

```