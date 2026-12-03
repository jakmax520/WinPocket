# Windows 随身小工具箱

> 一个 U 盘，装下常用的排障、网络、文件和系统小工具；插上就能用，不用安装、不留垃圾。

## 这是什么

本清单收录的是**绿色、小巧、单文件即可运行**的 Windows 工具，适合放进 U 盘随身携带，主要用于电脑排障、数据抢救、网络调试和临时办公。

> **关于链接**：点击工具名即可打开下载页。全部链接已逐个联网复查，失效或已改版的地址统一改为搜索直达；少数站点有反爬或证书提醒，用浏览器打开即可。下载后建议核对校验值。

- 工具名保留英文原名，方便直接搜索下载；说明与分类均为中文。
- 标注 ★ 的是最常用、建议优先保留的，其余按需要取用。
- 授权以免费为主，个别标注〔开源〕或〔仅个人免费〕，商用前请自行确认。
- 清单以经典工具为主，部分工具面向 Win XP / Win 7 等老系统；在 Win 10 / 11 上若不兼容，请参考文末「国内常用补充」。
- 早年刻录光盘、重启进维护盘的做法已经过时，现在直接用 U 盘即可。

## 放进 U 盘的五个步骤

1. 在 U 盘根目录建一个 `工具箱` 文件夹，按下面的分类建子文件夹。
2. 用工具名作关键词搜索，从官网或可信渠道下载，先核对数字签名或校验值。
3. 解压后只留主程序，删掉说明文档、多语言包、示例文件。
4. 目录尽量用英文，不要带空格和中文，不少老工具遇到中文路径会报错。
5. 用 7-Zip 打包或 UPX 压缩可执行文件，整套控制在几百 MB 内，普通 U 盘都放得下。

## 使用前的四句提醒

- **先备份再动手**：磁盘、分区、注册表、安全擦除类工具一旦执行，通常不可撤销。
- **注意权限**：涉及系统信息的工具要「以管理员身份运行」；老工具可试兼容模式。
- **别被误报吓到**：进程、端口、抓包、查壳类工具常被安全软件报毒，先查来源再用。
- **临时机慎留痕**：在他人电脑上用完，记得删掉解压出来的文件和配置。

---

## 一、桌面辅助

- [**PureText**](https://www.stevemiller.net/puretext/) ★：粘贴时自动去掉网页、Word 带来的格式，只留纯文本。
- [**HoverSnap**](https://www.bing.com/search?q=HoverSnap%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：截全屏、活动窗口或框选区域，支持 JPG / PNG / BMP / GIF。
- [**Pixie**](https://www.bing.com/search?q=Pixie%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：屏幕取色，显示 RGB、十六进制、HTML、CMYK、HSV 值。
- [**Sizer**](https://www.brianapps.net/sizer/)：把任意窗口一键调整到预设尺寸，做界面适配很顺手。
- [**Lens**](https://www.bing.com/search?q=Lens%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：放大屏幕上选中的区域。
- [**Bosskey**](https://keir.net/bosskey.html)：一键隐藏窗口、切换虚拟桌面。
- [**Count Characters**](http://www.funduc.com/otsoft.htm)：把界面控件里显示不全、复制不了的文字提取到剪贴板。

## 二、文件分析

- [**Tiny Hexer**](https://www.bing.com/search?q=Tiny%20Hexer%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) ★：小巧的十六进制编辑器，查看二进制文件。
- [**HashCalc**](https://www.bing.com/search?q=HashCalc%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：计算文件与文本的 MD5、SHA、CRC、HMAC 校验值。
- [**Dependency Walker**](https://www.dependencywalker.com/)：查看 EXE / DLL 的依赖关系，排查「缺少某某 dll」。
- [**BinText**](https://www.bing.com/search?q=BinText%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：从二进制文件里快速提取可打印字符串。
- [**ExamDiff**](http://www.prestosoft.com/ps.asp?page=edp_examdiff)：可视化对比两个文件或两个目录。
- [**DiskView**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/)：用图形方式看磁盘簇占用，定位某个文件存在哪。
- [**PEiD**](https://www.bing.com/search?q=PEiD%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：识别可执行文件用的是什么编译器、加了什么壳。
- [**Folders Report**](http://www.nirsoft.net/utils/folrep.html)：按文件夹统计大小与文件数，找出占空间的目录。
- [**Lister**](https://www.ghisler.com/lister/)：不调用关联程序，直接预览文件内容。
- [**DBF Viewer Plus**](http://www.alexnolan.net/software/dbf.htm)：查看 dBase / DBF 数据库文件。

## 三、文件管理

- [**1-4a Rename**](https://www.bing.com/search?q=1-4a%20Rename%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) ★：批量改名，规则简单易用。
- [**CD2ISO**](https://www.bing.com/search?q=CD2ISO%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) ★：把光盘内容制作成 ISO 镜像。
- [**Splitter**](http://www.martinstoeckli.ch/splitter/splitter.html)：分割大文件或整个目录，便于分卷传输。
- [**ntouch**](https://www.bing.com/search?q=ntouch%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：修改文件与文件夹的创建、修改时间。
- [**Replace in Files**](http://www.emurasoft.com/replall/)：批量替换多个文件里的文本。
- [**dsCrypt**](https://www.bing.com/search?q=dsCrypt%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：拖拽式 AES 文件加密。
- [**dsDel**](https://www.bing.com/search?q=dsDel%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：先用指定数据覆盖再删除，避免被轻易恢复。
- [**WinTidy**](https://www.bing.com/search?q=WinTidy%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：找出备份、临时、编译中间文件并可批量清理。
- [**DelOld**](https://www.bing.com/search?q=DelOld%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：按天数自动清理过期文件。
- [**Unstoppable Copier**](http://www.roadkil.net/) ★：遇到坏道也不中断，尽力把文件复制出来。

## 四、数据恢复

- [**TestDisk**](https://www.cgsecurity.org/wiki/TestDisk) ★：检查并恢复丢失的分区、修复引导。〔开源〕
- [**Restoration**](http://www.snapfiles.com/get/restoration.html)：恢复回收站清空或 Shift+Delete 删掉的文件。
- [**PC Inspector File Recovery**](http://www.pcinspector.de/file_recovery/UK/welcome.htm)：支持 FAT12/16/32 与 NTFS 的数据恢复。
- [**R-Linux**](https://www.r-studio.com/free-linux-recovery/)：恢复 Linux Ext2/3 分区里的文件。
- [**Handy Recovery**](https://www.handyrecovery.com/)：误删文件恢复，也能处理旧式软盘。
- [**Disk Investigator**](http://www.theabsolute.net/sware/dskinv.html)：查看底层扇区、验证擦除效果、找回已删数据。

> 提示：数据恢复前**不要再往原盘写入任何东西**，找回的文件务必存到另一块盘。

## 五、文件传输与同步

- [**WinSCP**](https://winscp.net/eng/index.php) ★：图形化 SFTP / SCP 客户端，连服务器传文件。〔开源〕
- [**HFS HTTP File Server**](https://www.rejetto.com/hfs/) ★：一键把本机变成文件共享页，局域网互传很方便。〔开源〕
- [**TFTPD32**](https://tftpd32.jounin.net/) ★：TFTP、DHCP、SNTP、Syslog 服务器一体，刷设备固件常用。
- [**Synchronize It!**](https://www.bing.com/search?q=Synchronize%20It%21%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：比较并同步两个目录或两块盘的文件。
- [**ThirdDir**](https://www.bing.com/search?q=ThirdDir%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：目录同步时，把较新的文件额外备份到第三个目录。
- [**i.FTP**](http://www.memecode.com/iftp.php)：轻量 FTP 客户端。〔开源〕
- [**BabyFTP**](http://www.pablosoftwaresolutions.com/html/baby_ftp_server.html) / [**BabyWeb**](http://www.pablosoftwaresolutions.com/html/baby_web_server.html) / [**BabyPOP3**](http://www.pablosoftwaresolutions.com/html/baby_pop3_server.html)：三个极简服务，临时匿名共享用。〔仅个人免费〕
- [**SMBDownloader**](https://www.bing.com/search?q=SMBDownloader%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：从局域网共享下载，支持断点续传。
- [**Simple Socket File Transfer**](https://www.bing.com/search?q=Simple%20Socket%20File%20Transfer%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：两台电脑按指定 TCP 端口直传，带 MD5 校验和续传。

## 六、硬件检测

- [**SIW**](https://www.gtopala.com/) ★：只读不改动，汇总软硬件、网络与系统设置详情。
- [**HD Tune**](https://www.hdtune.com/) ★：硬盘测速、温度、SMART 健康信息与固件版本。
- [**AIDA32**](https://www.aida64.com/)：整机硬件清单，适合存档比对（后续演进为 AIDA 系列）。
- [**WinAudit**](https://www.bing.com/search?q=WinAudit%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：把软硬件配置完整导出成报告。
- [**DriverView**](http://www.nirsoft.net/utils/driverview.html)：列出当前已加载的全部驱动程序。
- [**DTemp**](https://www.bing.com/search?q=DTemp%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：常驻查看硬盘温度。
- [**HD_Speed**](https://www.bing.com/search?q=HD_Speed%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：实时曲线显示硬盘、光驱的持续与突发传输速率。
- [**Nero InfoTool**](http://www.cdspeed2000.com/) / [**CD-DVD Speed**](https://www.cdspeed2000.com/)：查看光驱信息并测试读盘速度，老光驱适用。
- [**Monitor Test**](http://www.roadkil.net/)：显示纯色、网格等测试图，检查显示器坏点与偏色。

## 七、网络诊断

- [**TCPView**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/tcpview) ★：实时列出本机所有 TCP / UDP 连接及所属进程。
- [**CurrPorts**](http://www.nirsoft.net/utils/cports.html) ★：端口明细，可直接关闭可疑连接。
- [**WhoisThisDomain**](http://www.nirsoft.net/utils/whois_this_domain.html) / [**IPNetInfo**](http://www.nirsoft.net/utils/ipnetinfo.html) ★：查域名注册信息、IP 归属与联系人。
- [**Trout**](https://www.bing.com/search?q=Trout%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：图形界面的路由跟踪与 Whois 查询。
- [**AdapterWatch**](http://www.nirsoft.net/utils/awatch.html)：网卡型号、IP、流量统计一目了然。
- [**IP2**](https://keir.net/ip2.html)：同时显示本机内网 IP 与公网 IP。
- [**CommTest**](http://www.roadkil.net/)：测两台电脑之间的实际网络速度。
- [**PortQry**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/)：检测目标主机的 TCP / UDP 端口是监听、过滤还是关闭。

## 八、办公与阅读

- [**福昕 PDF 阅读器（Foxit Reader）**](https://www.foxit.com/pdf-reader/) ★：体积小巧，打开 PDF 快。
- [**IrfanView**](https://www.irfanview.com/) ★：看图、批量转格式与缩放，启动极快。〔仅个人免费〕
- [**TextMaker Viewer**](http://www.officeviewers.com/)：查看并打印 DOC、ODT、RTF、HTML 等常见文档。
- [**MetaPad**](http://www.liquidninja.com/metapad/)：替代系统记事本，轻量且支持大文件。
- [**firstobject XML Editor**](http://www.firstobject.com/dn_editor.htm)：小而快的 XML 编辑器。
- [**Atlantis Nova**](https://www.bing.com/search?q=Atlantis%20Nova%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：支持 RTF 的轻量文字处理工具。
- [**Character Grid**](https://www.bing.com/search?q=Character%20Grid%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**ASCIIvalues**](https://www.bing.com/search?q=ASCIIvalues%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：查字符集与按键的 ASCII 编码。
- [**Calendar**](https://www.bing.com/search?q=Calendar%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**DateStat**](https://www.bing.com/search?q=DateStat%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：日历查看与日期间隔计算。

## 九、进程与系统

- [**Process Explorer**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/process-explorer) ★：看清进程打开了哪些句柄、加载了哪些 DLL，任务管理器的进阶版。
- [**CurrProcess**](http://www.nirsoft.net/utils/cprocess.html) ★：进程清单，含路径、PID、线程数，可结束异常进程。
- [**OpenedFilesView**](http://www.nirsoft.net/utils/opened_files_view.html)：查文件被哪个进程占用，也能直接关闭句柄。
- [**ServiWin**](http://www.nirsoft.net/utils/serviwin.html)：列出并管理系统服务与驱动。
- [**Process Mate**](https://www.bing.com/search?q=Process%20Mate%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：轻量进程列表，快速定位可疑程序。

## 十、启动项与注册表

- [**Autoruns**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/autoruns) ★：开机自启动项全景，涵盖服务、驱动、计划任务、浏览器插件。
- [**HijackThis**](https://sourceforge.net/projects/hjt/) ★：扫描浏览器劫持与启动项，生成报告便于分析。
- [**ERUNT**](https://www.bing.com/search?q=ERUNT%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：注册表备份与还原，主要面向老系统。
- [**Autostart Viewer**](https://www.bing.com/search?q=Autostart%20Viewer%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：一屏看全自启动项，可修改或删除。
- [**LoadOrder**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/)：查看设备驱动的加载顺序。

## 十一、远程连接

- [**PuTTY**](https://www.putty.org/) ★：SSH / Telnet 客户端，运维必备。〔开源〕
- [**plink**](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) / [**pscp**](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) / [**psftp**](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)：PuTTY 的命令行版，适合脚本里远程执行与传文件。〔开源〕
- [**VNC Viewer**](https://www.realvnc.com/en/connect/download/viewer/)：连接 VNC 服务端做远程桌面。〔开源〕
- [**IVT**](https://www.bing.com/search?q=IVT%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：终端仿真，支持 Telnet、SSH 与串口控制台。
- [**GenControl**](https://www.bing.com/search?q=GenControl%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：局域网内简易远程控制。〔开源〕

## 十二、其他实用工具

- [**MyUninstall**](https://www.nirsoft.net/utils/myuninst.html) ★：替代「添加或删除程序」，可导出已装软件清单。
- [**Windows Update List**](http://www.nirsoft.net/utils/wul.html)：列出本机装过的补丁与 Service Pack。
- [**ShortCutsMan**](http://www.nirsoft.net/utils/shman.html)：整理桌面与开始菜单里的快捷方式，找出失效项。
- [**FavouritesView**](http://www.nirsoft.net/utils/faview.html)：汇总浏览器收藏夹，便于迁移。
- [**Stinger**](https://www.bing.com/search?q=Stinger%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：针对特定病毒的单次查杀工具。
- [**AtomicTime**](https://www.bing.com/search?q=AtomicTime%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**Neutron**](https://keir.net/neutron.html)：与网络时间服务器对时。
- [**Timer**](https://keir.net/timer.html)：点一下开始、再点一下停止的极简计时器。

## 十三、命令行工具（精选）

写批处理、脚本和远程维护时最有用的一批，建议单独放一个 `命令行` 目录，需要时把该目录加入 PATH。

- [**7za**](https://www.7-zip.org/download.html) ★：7-Zip 命令行版，压缩解压全格式。〔开源〕
- [**robocopy**](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/robocopy) ★：稳定可靠的批量复制与镜像同步，支持重试。
- [**cURL**](https://curl.se/download.html) / [**wget**](https://ftp.gnu.org/gnu/wget/) ★：下载文件、调试 HTTP 接口。〔开源〕
- [**PsTools**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/pstools) ★：远程查进程、远程执行命令、重启机器、导出事件日志的套件。
- [**NirCmd**](http://www.nirsoft.net/utils/nircmd.html) ★：命令行改音量、关机、改分辨率、创建快捷方式等杂活。
- [**Sysinternals 常用件**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/)：[handle](https://learn.microsoft.com/zh-cn/sysinternals/downloads/handle) 查句柄、[listdlls](https://learn.microsoft.com/zh-cn/sysinternals/downloads/listdlls) 查模块、[strings](https://learn.microsoft.com/zh-cn/sysinternals/downloads/strings) 提字符串、[sdelete](https://learn.microsoft.com/zh-cn/sysinternals/downloads/sdelete) 安全擦除、[Contig](https://learn.microsoft.com/zh-cn/sysinternals/downloads/contig) 单文件整理碎片。
- [**UPX**](https://upx.github.io/) ★：压缩可执行文件，给 U 盘省空间。〔开源〕
- [**fsum**](https://www.bing.com/search?q=fsum%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**md5deep**](http://md5deep.sourceforge.net/) / [**Rehash**](http://rehash.sourceforge.net/rehash.html) ★：批量算校验值，递归核对整个目录。
- [**dig**](https://www.bing.com/search?q=dig%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**tcping**](http://www.elifulkerson.com/projects/tcping.php) / [**mturoute**](http://www.elifulkerson.com/projects/mturoute.php) / [**FPing**](http://www.kwakkelflap.com/fping.html)：DNS 查询、TCP 端口探测、路径 MTU 探测、增强 ping。
- [**Netwox**](https://www.bing.com/search?q=Netwox%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：集成 180 多个网络诊断小命令的工具箱。〔开源〕
- [**SetACL**](https://helgeklein.com/setacl/) / [**subinacl**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/) / [**fileacl**](https://www.bing.com/search?q=fileacl%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：命令行查看与修改文件、注册表、服务的权限。
- [**devcon**](https://learn.microsoft.com/zh-cn/windows-hardware/drivers/devtest/devcon)：命令行版设备管理器，可禁用、重启、卸载设备。
- [**unzip**](https://infozip.sourceforge.net/UnZip.html) / [**zip**](https://infozip.sourceforge.net/Zip.html) / [**unrar**](https://www.rarlab.com/download.htm) / [**bzip2**](https://sourceware.org/bzip2/) / [**pdftotext**](https://www.bing.com/search?q=pdftotext%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD)：压缩包处理与 PDF 转文本。
- [**gsar**](https://www.bing.com/search?q=gsar%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**bkren**](https://www.bing.com/search?q=bkren%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**Filecase**](http://www.stevemiller.net/apps/)：批量文本替换、按正则改名、文件名大小写统一。
- [**mtee**](http://www.commandline.co.uk/mtee/) / [**ptime**](https://www.bing.com/search?q=ptime%20%E5%AE%98%E7%BD%91%20%E4%B8%8B%E8%BD%BD) / [**sleepy**](http://aluigi.altervista.org/mytoolz.htm) / [**DelayExec**](http://www.rjlsoftware.com/software/utility/delayexec/)：输出分流、计时、延时执行。
- [**gplist**](http://ntsecurity.nu/toolbox/gplist/) / [**gpresult**](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/gpresult) / [**SrvInfo**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/) / [**uptime**](https://learn.microsoft.com/zh-cn/sysinternals/downloads/)：组策略与服务器状态查询。
- [**openssl**](https://slproweb.com/products/Win32OpenSSL.html)：证书生成、加密与 SSL 调试。〔开源〕

---

## 获取渠道

- [微软 Sysinternals（中文文档）](https://learn.microsoft.com/zh-cn/sysinternals/)：进程、启动项、网络类工具的官方合集，本清单中多款出自这里。
- [NirSoft](https://www.nirsoft.net/)：大量免安装小工具，按用途分类，逐个下载即可。
- [PortableApps](https://portableapps.com/)：现成的便携版软件打包。
- [Gitee](https://gitee.com/) 等开源托管站：优先认准官方仓库的发布页，别用来路不明的整合包。

## 国内用户常备补充

经典清单偏向老系统，日常在 Win 10 / 11 上，建议再带上这些更贴合国内使用习惯的工具：

| 用途 | 常用工具 | 说明 |
| --- | --- | --- |
| 秒搜文件 | [Everything](https://www.voidtools.com/zh-cn/) | 按文件名瞬时检索，比系统搜索快得多 |
| 压缩解压 | [7-Zip](https://www.7-zip.org/) / [Bandizip](https://www.bandisoft.com/) | 格式全、无广告，注意从官网下载 |
| 文本编辑 | [Notepad++](https://notepad-plus-plus.org/) | 看日志、改配置比记事本顺手 |
| 截图贴图 | [Snipaste](https://zh.snipaste.com/) | 截图后钉在屏幕上对照，效率很高 |
| 系统清理 | [Dism++](https://www.chuyu.me/zh-Hans/) | 空间回收、启动项与更新管理 |
| 安全防护 | [火绒安全](https://www.huorong.cn/) | 轻量，弹窗与流氓软件拦截好用 |
| 办公文档 | [WPS](https://www.wps.cn/) / [福昕 PDF](https://www.foxit.com/pdf-reader/) | 兼容国产文档格式与常见版式 |
| 硬盘健康 | [CrystalDiskInfo](https://crystalmark.info/en/software/crystaldiskinfo/) | 看 SMART 与通电时间，判断硬盘寿命 |
| 硬件检测合集 | [图吧工具箱](https://www.bing.com/search?q=%E5%9B%BE%E5%90%A7%E5%B7%A5%E5%85%B7%E7%AE%B1+%E5%AE%98%E7%BD%91) | 验机、跑分、屏幕检测一站齐 |
| 系统维护盘 | [微 PE 工具箱](https://www.wepe.com.cn/) | 系统进不去时，用 U 盘启动做抢救与重装 |

> 工具不在多，顺手就好。建议先按 ★ 装一个最小集合，用熟了再按自己的活儿慢慢加。
