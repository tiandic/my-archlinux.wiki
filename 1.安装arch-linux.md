因为听说 [arch linux wiki](https://wiki.archlinuxcn.org/wiki)是一个非常全部的指南

所以安装部分我打算参考 [wiki](https://wiki.archlinuxcn.org/wiki/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)

这篇文章相当于精简了[wiki](https://wiki.archlinuxcn.org/wiki/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97) ,保留我需要用到的部分,添加一些我需要的内容

----
### 1. 分区
首先当然是选择一个分区方案了!

分区方案有很多种,一般来说,最基本的的方案(*UEFI启动*)是两个分区:

1. `EFI` 分区
2. `/` 分区

常见的分区方案有:
- `/` + `home`
    1. `EFI`分区
    2. `/`分区
    3. `/home`分区
- LUKS 加密`/`
    1. `EFI`分区
    2. `boot`分区
    3. `/`分区
----
这里选择`LUKS`加密方案

所以分区方案如下:

- 物理分区:
  1. `EFI` 分区
  2. `boot` 分区
  3. `LUKS`
- `LUKS`:
  1. `/` 分区

具体分区操作示例流程如下:
1. `cfdisk /dev/sda`
2. 选择 `gpt`
3. 选择 `[ New ]` (默认选中的就是`New`,所以直接回车即可)
4. 填写 `512M` (作为`EFI`分区的大小)
5. 选择`[ Type ]` (使用方向键 `->`与`<-`来进行选择)
6. 选择 `EFI System`
7. 选择 `Free space` (方向下键移动选择)
8. 接下来重复第三步到第六步的操作,创建一个大小为`2G`,`[ type ]`为`Linux filesystem`的分区 (作为`boot`分区)
9. 创建一个大小为剩余所有空间的,`[ type ]`为`Linux filesystem`的分区 (用于LUKS)
4. 直接回车
5. 选择`Write`
6. 输入`yes`
7. 选择`Quit`

### 2. 格式化加密分区并设置密码
1. `cryptsetup luksFormat /dev/sda3`
2. 按照提示输入`YES`与密码
3. `cryptsetup open /dev/sda3 cryptroot`

### 3. 格式化分区并创建子卷
这里将`EFI`分区格式化为`FAT32`,`boot`格式化为`ext4`,`/`分区格式化为`btrfs`(基于*arch linux*的滚动更新的特性,选择`btrfs`)
1. `mkfs.fat -F32 /dev/sda1`
2. `mkfs.ext4 /dev/sda2`
3. `mkfs.btrfs /dev/mapper/cryptroot`
4. `mount /dev/mapper/cryptroot /mnt` (必须先挂载,才能创建子卷)
5. `btrfs subvolume create /mnt/@{,home,var,tmp,snapshots}`
6. `umount /mnt`

### 4. 挂载分区
首先挂载`/`分区,然后挂载`boot`分区,最后挂载`EFI`分区,注意顺序不能乱!不然安装完成后可能无法正常进入系统!
1. `mount -o subvol=@,compress=zstd,noatime,space_cache=v2,discard=async /dev/mapper/cryptroot /mnt`
2. `mkdir -p /mnt/{home,var,snapshots,tmp,boot/efi}`
3. `mount /dev/sda2 /mnt/boot`
4. `mount /dev/sda1 /mnt/boot/efi`
5. `mount -o subvol=@home,compress=zstd,space_cache=v2,discard=async /dev/mapper/cryptroot /mnt/home`
6. `mount -o subvol=@var,compress=zstd,noatime,space_cache=v2,discard=async /dev/mapper/cryptroot /mnt/var`
7. `mount -o subvol=@snapshots,noatime,space_cache=v2 /dev/mapper/cryptroot /mnt/snapshots`
8. `mount -o subvol=@tmp,noatime,space_cache=v2 /dev/mapper/cryptroot /mnt/tmp`

### 5. 安装系统
1. `pacstrap -K /mnt base linux linux-firmware networkmanager vim tmux grub efibootmgr btrfs-progs`

### 6. 配置系统启动与本地化设置
这里做了5件事,*定义如何挂载硬盘分区*,*设置本地时间*,*自启动NetworkManager*,*安装grub*,*配置启动时解密LUKS*
1. `genfstab -U /mnt >> /mnt/etc/fstab` (生成 [fstab](https://wiki.archlinuxcn.org/wiki/Fstab) 文件)
2. `arch-chroot /mnt` (注意不是`chroot`而是`arch-chroot`)
3. `ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime` (设置时间为上海时间)
4. `hwclock --systohc`
5. 编辑`/etc/locale.gen`,然后删除 `#en_US.UTF-8 UTF-8`前面的`#`
6. `locale-gen`
7. 创建`/etc/locale.conf`,并添加`LANG=en_US.UTF-8`
8. `systemctl enable NetworkManager`
9. 在 [/etc/mkinitcpio.conf](https://wiki.archlinuxcn.org/wiki/Mkinitcpio.conf) 将 `HOOKS`字段修改为`HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt filesystems fsck)`
10. `mkinitcpio -P`
11. `grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=arch`
12. 在`/etc/default/grub`加入`GRUB_CMDLINE_LINUX="rd.luks.name=<device-UUID>=root root=/dev/mapper/root"` (`<device-UUID>`在这里为`/dev/sda3`的`UUID`,小提示: 可以使用`tmux`+`vim`快速复制粘贴`UUID`哦)
13. `grub-mkconfig -o /boot/grub/grub.cfg`

### 7. 重启计算机
好了! 现在你已经有一个可用的`arch linux`了!

现在,让我们进去看看吧!
1. `exit` (退出chroot)
2. `reboot`
<img width="1022" height="768" alt="20260426_111531" src="https://github.com/user-attachments/assets/7f0a15d2-af7d-4f03-a972-16bd89b4ab47" />

### 8. 自动化脚本
[查看完整脚本](../blob/main/auto-script/install-arch-linux.sh)

使用:
```bash
curl -fsSL https://raw.githubusercontent.com/tiandic/my-archlinux/main/auto-script/install-arch-linux.sh -o install-arch-linux.sh
chmod +x install-arch-linux.sh
./install-arch-linux.sh /dev/sda  # 按照提示交互式输入密码等信息
```

### 9. 结语
虽然现在看上去什么都没有,但我们已经做了相当多的事情

从分区,到安装系统,再到配置系统

也许现在回头看会感觉没做多少事,但上面80行的内容不会说谎,你付出的时间也不会说谎,我们的的确确付出了许多努力,得到了许多知识,度过了充实的一天

总而言之,今天你已经很棒了!你完全可以毫无负担地去休息一下!

毕竟,劳逸结合嘛!
