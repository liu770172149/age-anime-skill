# age-anime — AGE 动漫查询与下载 skill

把 AGE 动漫站（当前主站 `www.agevod.com`）的**发现 / 搜索 / 解析 / 下载**四件事封装成一条 JSON CLI，
供 AI agent 直接调用。Windows / Linux / macOS 三平台通用。

> 这是一个 [DeepSeek Harness](https://github.com/) 风格的 skill：`SKILL.md` 是给 agent 读的说明书，
> `scripts/` 是可执行实现。人也可以直接当命令行工具用。

---

## 能力一览

| 你想要的 | 子命令 | 示例 |
|---|---|---|
| 看看有什么热门 / 排行 | `hot` | `hot --src 本周排行` |
| 最新入库、可翻页 | `hot` | `hot --src 最新入库 --page 2` |
| 按名字找番 | `search` | `search "命运" --limit 200` |
| 某部番的详细信息 | `detail` | `detail 12537` |
| 有多少集、有哪些线路 | `series` | `series <播放页URL>` |
| 真实片源地址 / 分片 / 码率 | `probe` | `probe <播放页URL> -n 1` |
| 下载某几集 | `download` | `download <播放页URL> -n 1-3 -f mp4 -o ./番剧` |
| 环境体检 | `doctor` | `doctor` |
| 补转遗留 `.raw` | `convert` | `convert ./番剧` |
| 跑单元测试 | `selftest` | `selftest` |

7 个数据源：本周排行 / 本月排行 / 总排行 / 最新入库 / 今日更新 / 新番上架 / 首页更新。

---

## 安装

```bash
git clone https://github.com/liu770172149/age-anime-skill.git age-anime
mkdir -p ~/.dsh/skills && mv age-anime ~/.dsh/skills/     # Linux / macOS
# Windows: move 到 %USERPROFILE%\.dsh\skills\age-anime
```

> 目录名建议就用 `age-anime`（与 `SKILL.md` 里的 `name` 一致）。
> 目录下必须直接是 `SKILL.md` + `scripts/`，中间不要再套一层。

依赖：

```bash
python3 -m pip install requests       # 唯一 Python 依赖
# ffmpeg（只有 download / convert 需要）
sudo apt install ffmpeg               # Debian / Ubuntu
brew install ffmpeg                   # macOS
winget install Gyan.FFmpeg            # Windows
```

装完自检：

```bash
python3 ~/.dsh/skills/age-anime/scripts/agedl_cli.py doctor
python3 ~/.dsh/skills/age-anime/scripts/agedl_cli.py selftest   # 期望 "2/2 套测试通过"
```

---

## 直接用（不装成 skill 也行）

```bash
python3 scripts/agedl_cli.py search "命运" --limit 5
python3 scripts/agedl_cli.py probe "https://www.agevod.com/play/12537-1-1.html" -n 1
python3 scripts/agedl_cli.py download "https://www.agevod.com/play/12537-1-1.html" -n 1 -f mp4 -o ./out -w 24
```

- **stdout** = 一个 JSON 对象；**stderr** = 进度日志。
- 退出码：`0` 全成功 / `1` 参数或环境错误 / `2` 部分集数失败。
- 中文参数乱码时设 `PYTHONIOENCODING=utf-8`。

---

## 这个 skill 解决过的真实问题

代码里有几处看起来"多余"的写法，都是踩过坑之后的必要防御，**改之前请先读 SKILL.md 的「坑」一节**：

| 现象 | 原因 | 代码里的对策 |
|---|---|---|
| 请求全返回手机站/反诈页 | 域名迁移或运营商劫持，HTTP **200** 也会返回假页面 | `discover.resolve_site()` 按页面指纹探测 + `MIRRORS` 后备；`is_blocked_html()` 识别 |
| 搜索永远拿不到结果 | `/search/` 路径被 WAF 拦成滑动验证码 | 只走 `/index.php/ajax/suggest?mid=1&wd=` |
| 下载的视频少了 5 分钟 | 正片本身会被 `#EXT-X-DISCONTINUITY` 切成多段，早期实现误把后段当广告 | `drop_ad_blocks` 按 **源域名** 判定而不是按块序 |
| Windows 上 `.ts` 写出去别的程序读不到 | 企业透明加密层（Trld Enc4）接管 `.ts` | 全链路用 `.seg` / `.raw`，产物只 `.mp4` / `.mkv` |
| ffmpeg 报 `Permission denied` | 受限目录内的可执行文件只能写该目录 | `escaped_ffmpeg()` 自动复制到临时目录重跑 |
| 封装"失败"但产物其实完好 | ffmpeg 中文路径输出被 GBK 解码抛异常 | 一律 `encoding="utf-8", errors="replace"` |
| Linux 上 `ENAMETOOLONG` | 文件名上限是 **255 字节**不是 255 字符 | `platform_compat.safe_filename()` 按字节截断且不切多字节 |

---

## 项目结构

```
age-anime/
├── SKILL.md                  # agent 说明书（路由表 / 流程 / 站点事实 / 坑）
├── DEPLOY.md                 # 部署与跨平台细节（ffmpeg 查找顺序、FAQ、验收清单）
└── scripts/
    ├── agedl_cli.py          # CLI 入口，所有子命令
    ├── core.py               # 播放页解析、m3u8 解析、多线程下载、无损封装
    ├── discover.py           # 榜单 / 搜索 / 详情 / 域名探测
    ├── platform_compat.py    # 唯一的平台差异出口
    ├── test_platform.py      # 52 项跨平台逻辑断言
    └── test_posix_sim.py     # 26 项 POSIX 端到端断言（打桩执行，不需要真 Linux）
```

设计约定：**除 `platform_compat.py` 外，任何模块都不写 `if sys.platform`。**

---

## 已知限制

- 站点无 DRM、无加密，但也**随时可能换域名**——换域名只需改 `discover.MIRRORS`。
- `vod_score` / `vod_total` / `vod_serial` 字段在原站恒为 `0`，不拿它们当集数或评分。
- 最新入库接口忽略一切筛选参数，只能按时间倒序翻页。
- `test_posix_sim.py` 用打桩在非 Linux 上验证 POSIX 分支；**未在真实 Linux 上跑过完整在线下载**，
  首次在 Linux 部署建议先 `probe` 一集确认链路。
- 只做无损封装，不做转码 / 剪辑。

---

## License

MIT — 见 [LICENSE](LICENSE)。

本项目仅用于个人学习与技术研究。内容版权归原站与制作方所有，请勿用于传播或商业用途。
