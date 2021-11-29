## minisforum U820 救`砖`教程

> 小兵在维护 `minisforum U820` 机型的过程中，经常会遇到小白不小心在 `BIOS` 禁用了 `USB` 导致无法正常使用 `USB` 设备，包括但不限于 `U盘` / `键盘` / `鼠标` 等情况的发生。
>
> 为此，小兵在工厂提供的 `BIOS` 的基础上，通过使用 `UEFI SHELL` 的形式来恢复 `BIOS` ，从而达到恢复 `USB` 设备的正常工作。

### 恢复 `BIOS` 前的准备

- 准备一个 `NVMe` 磁盘或者 `SATA` 磁盘
- 使用磁盘工具，创建一个 `EFI` 分区
- 挂载 `EFI` 分区
- 将[盲刷BIOS](https://github.com/daliansky/minisforum-u820-hackintosh/tree/main/BIOS/%E7%9B%B2%E5%88%B7BIOS) 复制进挂载的 `EFI` 分区里
- 卸载 `EFI` 分区，关机，断开电源，取下磁盘
- 将该磁盘接到 `minisforum U820` 机器上

### 盲刷 `BIOS`

开机，出现开机 `Logo`，继续等待

![minisforum-U820-BIOS-Fixup-and-Setup-0001](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0001.png)

机器会自动引导磁盘上的 `EFI` 分区，并加载 `UEFI SHELL`

![minisforum-U820-BIOS-Fixup-and-Setup-0002](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0002.png)

等待5秒钟，它会自动执行 `Startup.nsh`

![minisforum-U820-BIOS-Fixup-and-Setup-0003](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0003.png)

现在开始程序会自动刷新 `BIOS`

![minisforum-U820-BIOS-Fixup-and-Setup-0004](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0004.png)

![minisforum-U820-BIOS-Fixup-and-Setup-0005](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0005.png)

![minisforum-U820-BIOS-Fixup-and-Setup-0006](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0006.png)

这个期间需要做的只有等待，直到出现绿色的 `FPT Operation Successful. ` 字样，说明 `BIOS` 已经更新完成

![minisforum-U820-BIOS-Fixup-and-Setup-0007](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0007.png)

紧接着出现黄色的 `fpt.efi -greset` 字样，这时机器会自动重启

![minisforum-U820-BIOS-Fixup-and-Setup-0008](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0008.png)

这个过程中，机器会黑屏将近1分钟，现在能做的，就是不断地按键盘上的 `DEL` 键，让它进入刷新好的 `BIOS`

![minisforum-U820-BIOS-Fixup-and-Setup-0009](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0009.png)

### 检查 `USB` 设置选项并重新设置 `BIOS`

当出现上述界面，那么恭喜你，说明你的 `USB` 设备已经恢复正常工作了，进入 `USB Configuration` 选项

![minisforum-U820-BIOS-Fixup-and-Setup-0010](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0010.png)

你会发现： `USB BIOS Support` 已经恢复为 `Enabled` 状态了。

> 我真的搞不懂为什么会有人要禁用 `USB` 呢，难道他们不知道小主机没有 `PS2` 设备而导致无法使用 `USB` 设备吗？！

![minisforum-U820-BIOS-Fixup-and-Setup-0011](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0011.png)

进入 `Power & Porformance` 选单

![minisforum-U820-BIOS-Fixup-and-Setup-0012](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0012.png)

进入 `CPU - Power Management Control` 选单

![minisforum-U820-BIOS-Fixup-and-Setup-0013](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0013.png)

按 `PgDn`键，将光标移动到 `CPU Lock Configuration` 回车

![minisforum-U820-BIOS-Fixup-and-Setup-0014](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0014.png)

将 `CFG Lock` 由 `Enabled` 修改为 `Disabled`

![minisforum-U820-BIOS-Fixup-and-Setup-0015](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0015.png)

![minisforum-U820-BIOS-Fixup-and-Setup-0016](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0016.png)

![minisforum-U820-BIOS-Fixup-and-Setup-0017](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0017.png)

退到主菜单，选择 `Security` ，将 `Secure Boot Control` 由 `Enabled` 修改为 `Disabled`

![minisforum-U820-BIOS-Fixup-and-Setup-0018](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0018.png)

![minisforum-U820-BIOS-Fixup-and-Setup-0019](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0019.png)

![minisforum-U820-BIOS-Fixup-and-Setup-0020](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0020.png)

设置完成后，按 `F10` 保存退出

![minisforum-U820-BIOS-Fixup-and-Setup-0022](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0022.png)

出现开机 `Logo` 

![minisforum-U820-BIOS-Fixup-and-Setup-0023](https://raw.githubusercontent.com/daliansky/minisforum-u820-hackintosh/main/Docs/images/BIOS/minisforum-U820-BIOS-Fixup-and-Setup-0023.png)

本教程结束