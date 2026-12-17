# Hiyori: A BangDream Nihongo Tool

非官方 BanG Dream! 日语学习工具「日和 LIVE」的 Windows x64 离线版发布仓库。

> 本软件为个人制作的非官方学习工具，与 BanG Dream! 官方及演员无隶属关系。角色、官方图像、声音和模型等权利归各自权利人所有；提供者未取得相关官方授权，请勿用于商业用途或冒充本人。

## Windows 下载

**Hiyori LIVE 3.2（Windows x64 离线学习版）** 见 [v3.2 发布页](/atwb1975/Hiyori-A-BangDream-Nihongo-Tool/releases/tag/v3.2)。

完整压缩包为 `Hiyori-LIVE-3.2-Windows-x64.zip`，大小 9,709,416,494 字节（约 9.7 GB）。需要 Windows 10/11 64 位、Intel 或 AMD 处理器，建议 16 GB 或更多内存；磁盘空间要求见下方安装说明。

由于 GitHub 单个 Release 附件上限为 2 GiB，压缩包拆成 6 个分卷：

- `Hiyori-LIVE-3.2-Windows-x64.zip.001`
- `Hiyori-LIVE-3.2-Windows-x64.zip.002`
- `Hiyori-LIVE-3.2-Windows-x64.zip.003`
- `Hiyori-LIVE-3.2-Windows-x64.zip.004`
- `Hiyori-LIVE-3.2-Windows-x64.zip.005`
- `Hiyori-LIVE-3.2-Windows-x64.zip.006`

请将全部 6 个分卷下载到同一个文件夹。发布页另附 `README-zh.txt`、原始校验文件和 `SHA256SUMS.txt`。

## 合并分卷并校验

在 Windows 上打开 PowerShell，进入 6 个分卷所在文件夹，运行：

```powershell
$base = "Hiyori-LIVE-3.2-Windows-x64.zip"
$out = [System.IO.File]::Create((Join-Path (Get-Location) $base))
foreach ($i in 1..6) {
    $part = "{0}.{1:000}" -f $base, $i
    $in = [System.IO.File]::OpenRead((Join-Path (Get-Location) $part))
    $in.CopyTo($out, 16MB)
    $in.Close()
}
$out.Close()
Get-FileHash ".\$base" -Algorithm SHA256
```

合并后 `Hiyori-LIVE-3.2-Windows-x64.zip` 的 SHA-256 应为：

```text
4d99dbfb4920452388b4eb94bf6a4e66d5cfb0782645fc3c1b94459f29f9ff8c
```

也可以在同一文件夹的命令提示符中运行：

```bat
cmd /c copy /b Hiyori-LIVE-3.2-Windows-x64.zip.001+Hiyori-LIVE-3.2-Windows-x64.zip.002+Hiyori-LIVE-3.2-Windows-x64.zip.003+Hiyori-LIVE-3.2-Windows-x64.zip.004+Hiyori-LIVE-3.2-Windows-x64.zip.005+Hiyori-LIVE-3.2-Windows-x64.zip.006 Hiyori-LIVE-3.2-Windows-x64.zip
```

各分卷的 SHA-256 见 [SHA256SUMS.txt](SHA256SUMS.txt)。

## 安装

1. 将合并后的 ZIP 全部解压到较短路径，例如 `D:\Hiyori`，保留 `Setup.exe` 与旁边的 `Data` 文件夹。
2. 双击 `Setup.exe`，按提示安装。安装程序未做 Windows 代码签名，请先核对来源与 SHA-256。
3. 安装完成后可从桌面或开始菜单打开 **Hiyori Live**。

完整安装与使用说明请阅读 [README-zh.txt](README-zh.txt)；压缩包内也有同一份说明。请从下载前算起预留约 35 GB 空间（下载、合并、解压和安装会占用多份空间），并优先选择 NTFS 等可保存大文件的磁盘。合并并校验成功后，可以删除 6 个分卷（约 9.7 GB）；若保留分卷，请额外预留约 9.7 GB。
