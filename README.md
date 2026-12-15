2026.12.15关于borntohonk大佬（bth）的内置sigpatch的大气层编译版本需要说明几点：

1.不用去质疑bth的技术，他搞的内置sigpatch的大气层核心文件可以支持玩破解 游戏，不会报错，也稳定。这几天经测试和几位小伙伴的反馈，bth编译的大气层1.12.3最高支持23.6.0系统，虚拟系统里玩破解 游戏毫无问题，不管是官方版本的NS游戏还是移植到NS主机上运行的游戏都没问题，所以如果报错等请考虑你是否安装了其它垃圾插件导致，和大气层整合包没任何关系。

2.因为bth考虑新人乱搞破解系统导致被BAN机，所以大气层文件默认屏蔽访问任天堂服务器，隐藏序列号问题是因为bth编辑的时候弄反了，但是没关系的，即使不隐藏也有hosts优先阻止。但是使用wiliwili等自制的网络软件并不受限，它们并不经过任天堂服务器。所以想玩正版游戏+联机任天堂服务器的请进真实（正版）系统，只有使用插件的时候可以进真实（破解）系统，两个系统是同一个。

3.如你既想在虚拟系统里玩破解游戏，又想在真实系统里玩正版游戏+使用插件+联机任天堂服务器，请使用官方的大气层1.12.3的核心文件替换，然后加上syspatch插件，这样就可以解决，只是你要先去学习替换哪几个大气层的核心文件。别又菜又爱作！

# 大气层1.12.3整合包系统稳定版（更新时间：2026.12.14）

大气层1.12.3最高支持NX-23.6.0系统，如果你一直使用我发布的包，以后的更新中没有特别的提醒，都是直接覆盖就完成大气层文件的升级。

2026.12.14更新borntohonk大佬基于官方大气层1.12.3的内置sigpatch版本（替换atmosphere/package3，atmosphere/stratosphere.romfs和bootloader/payloads/fusee.bin三个文件，删除bootloader/hekate_ipl.ini中的kip1patch=nosigchk）,更新hekate_ctcaer_6.5.6_Nyx_1.9.5（emummc.kipm更新支持23.6.0虚拟系统，hekate汉化补丁无变化），更新sphaira.nro--v1.1.3。

2026.12.11更新官方大气层1.12.3-master-48d32d177和Loader patch，由于hekate没更新emummc.kipm（不支持23.6.0虚拟系统，当前只能进23.6.0真实系统），虚拟系统暂时保持23.5.0，hekate更新可能也就一两天。更新Tesla的ovlmenu。

（1）大气层1.12.3+hekate6.5.6+sigpatch都最高支持23.6.0系统。国行的系统19.0.1或以下的必须通过tencent-switcher-gui.nro插件或者在Tesla的系统模块最下一栏把系统转区成“全球系统”后才能离线升级20.0.0+系统，否则进系统会有2162-0002（0x4a2）变砖错误，可启动Tesla菜单，在系统模块里国行按Y键改国际。需要启动Tesla菜单，可Hekate选择usb连电脑打开SD：atmosphere/，在config_templates/复制boot2.flag文件到contents/420000000007E51A/flags/就可以启动Tesla，可以自动变更为国际系统，不会报错。

（2）daybreak平刷系统是没问题的，但是如果20.0+以后再降级刷系统后会出现2162-0002的nim（0100000000000025）变砖错误，可以在进系统switch图标之前按住音量加减的官方恢复模式，进行保留数据系统初始化（快速）后才能进，所以要提前备份游戏存档数据，而且初始化以后游戏要重新安装。大气层整合包向下兼容Switch系统，所以降级Switch系统并不需要更换低版本的大气层，而且正版系统升级会熔断更无法使用低版本大气层，请确认SD卡上大气层三件套组件是最新版。如果遇到引导低版本虚拟系统出现缺少warmboot_mariko补丁的，可以加载Warmboot_Extractor.bin自动一键提取对应本机熔断数的wb_xx.bin补丁，修复休眠死机的bug。

# 大气层版本怎么选？

看主机熔断数，Switch升级正版系统没有回头路，主机熔断不可逆，大气层版本是对应SW系统支持破解。

比如某个时间节点大气层1.11.0最高支持NX-22.0.0系统，当前主机正版系统21.0，虚拟系统21.0或19.0或更低，熔断=22，使用大气层1.10.2整合包。

如果升级正版系统到22.0，触发熔断23，只能换成大气层1.11.0的整合包，即使你降级正版系统到21.2，以后也只能用大气层1.11.0或更高版本大气层整合包。

如果升级虚拟系统到22.0，不会熔断，你可以先换成大气层1.11.0，顺利进虚拟系统，然后daybreak降级到21.2后再换大气层1.10.2整合包。

# 原主页github.com/rumla34作废，改地址为github.com/rumla3434，另一个主页codeberg.org/rumla34不变。

https://github.com/rumla3434/Atmosphere-stable/releases

https://codeberg.org/rumla34/Atmosphere-stable/releases

<img src="https://github.com/rumla3434/Atmosphere-Stable/blob/master/readme.jpg?raw=true" align="center" width="100%" >
