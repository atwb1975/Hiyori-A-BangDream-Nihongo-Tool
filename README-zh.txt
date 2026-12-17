日和 LIVE 3.2　Windows x64 离线学习版
===================================

安装

1. 使用 Windows 10/11 64 位的 Intel 或 AMD 电脑。建议配备 16 GB 或更多内存。若压缩包、解压目录和安装位置在同一盘，从下载前算起请预留 35 GB，下载完成后再留约 24 GB。请选择可保存大文件的磁盘，例如 NTFS。
2. 在文件管理器中将 ZIP 全部解压到较短的路径，例如 D:\Hiyori。保留 Setup.exe 旁的 Data 文件夹。请勿直接在压缩包预览中运行。
3. 双击 Setup.exe，确认安装。无需另装 Python、显卡驱动或下载模型。安装会核验全部数据文件，解包期间请耐心等待。完成后可以从桌面或开始菜单打开 Hiyori Live。
4. 这是个人制作、未做 Windows 代码签名的安装程序。请先向分享者核实来源和校验值。如系统或学校设备策略阻止，请联系设备管理员，不要关闭系统保护。

按当前用户安装到 %LOCALAPPDATA%\HiyoriLive\App。若未出现快捷方式，可直接打开该目录下的 Hiyori.exe。安装成功并验证可用后，可自行移走解压目录。
升级前请先退出日和。可从 Windows 的「已安装的应用」卸载，也可运行 %LOCALAPPDATA%\HiyoriLive\Uninstall.exe。卸载保留当前用户的学习记录。安装包中没有原用户的历史记录、个人对话、收藏或账号。

从这里开始

· 「7 日计划」从第一天开始，完成每一部分后点标题打卡。五十音图包含 104 组清音、浊音、半浊音和拗音。
· 「常用词汇」包含 300 个词，「情景会话」含 360 句。点星号收藏，听音测验自动收集错题。
· 「三语翻译」优先使用课程词库。其他短句由本机 M2M-100 模型翻译，可能误译或省略内容，自动罗马音不一定准确。中文和英语朗读需要 Windows 安装对应本地语音。
· 「导入训练计划」可输入「准备 JLPT N3 考试，14 天，每天 40 分钟」，或试试录音课示例。N5 至 N1 每级 12 项，作为备考练习。自定义文件请用 UTF-8 文本。
· 「乐队剧场」含 26 段双人对话和 12 段多人对话。选「多人剧场」或按乐队、难度筛选。可选择扮演的角色，遮住台词后接话。播放整段固定使用角色录音，速度按钮可切换常速和慢速。「听力文件」可打开 38 段完整音轨。
· 左下角语音包可选离线日语、系统日语、64 个角色音色或随机角色。五十音、Mortis 和剧场已有预录音。未预录的角色台词使用 CPU 加载模型并合成，首句、长句和跨模型切换可能需要几分钟。关闭其他高内存程序可减少压力。「离线日语」可快速朗读，无需安装系统日语语音。
· Mortis 默认显示在窗口旁。单击听一句，按住拖动，右键选择台词、切换置顶、静音和大小。使用四张静态同人立绘和 12 句配音。
· 配音均为非官方 AI 合成或教学用合成语音。模型可能出现误读或音色偏差。软件不需要登录，无需将学习内容发到云端。

参考与许可

这是非官方学习工具，与 BanG Dream! 官方及演员无隶属关系。角色、官方图像和标志归各权利人所有。提供者未取得角色、声音或模型的官方授权，请勿用于商业用途或冒充本人。转交前请核查素材和模型的使用说明及相关授权。
https://huggingface.co/starrydark/BanG_Dream_Qwen3_TTS#rights-and-responsible-use
https://bang-dream.com/bdp-guideline/
https://huggingface.co/mydubber-org/m2m100-418M-ct2-int8
https://github.com/HELPMEEADICE/BANDORI-PET-REV
HTS Voice “Mei” by MMDAgent Project Team, Nagoya Institute of Technology, CC BY 3.0.
The model card, credits and licenses are included under resources\app\Credits, resources\translation, resources\runtime and the application directory.
