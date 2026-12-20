# QNAP-QPKG-Tools

QNAP NAS（QTS）QPKG 工具包归档仓库。

## 工具列表

| 工具 | 说明 | 目录 |
|---|---|---|
| MediaOrganizer | 媒体归类整理工具：按「类型 \ 年 \ 月」把照片、视频、音频、文档、邮件等复制归档到目标目录 | `MediaOrganizer/` |

## 版本目录约定

```
MediaOrganizer/
└── <版本号>/
    ├── MediaOrganizer_<版本号>_x86_64.qpkg   # QTS 安装包
    ├── 优化清单.md                            # 该版本改动清单
    └── 预览页_<版本号>.html                    # 静态说明页（仅供查看）
```

- 所有历史版本**并存保留**，不删除旧版本，可按需下载任意版本。
- 每个版本包内附该版本的改动清单与静态预览页。

## MediaOrganizer 版本

| 版本 | 日期 | 要点 | 安装包 |
|---|---|---|---|
| 1.2.26 | 2026-12-07 | 中英语言切换；科技感界面美化；12 项体验/安全/容错优化 | [下载](MediaOrganizer/1.2.26/MediaOrganizer_1.2.26_x86_64.qpkg) |
| 1.2.27 | 2026-12-08 | 第 3 天 10 项优化（5 美化 / 3 安全 / 2 脑洞）；同版本修正代理 301 与自愈、双斜杠容错，保留双语界面 | [下载](MediaOrganizer/1.2.27/MediaOrganizer_1.2.27_x86_64.qpkg) |
| 1.2.28 | 2026-12-09 | 第 4 天 10 项优化（5 美化 / 3 安全 / 2 脑洞）：::selection 选中态、占位符统一、标题竖条、按压反馈、只读态统一；用户名限长、检查点数字转义、两个纵深防御响应头；快捷键无障碍标注、点遮罩关闭弹窗（防拖选误关）；UI 专家团把关 + 主理人源码裁定，核心未改 | [下载](MediaOrganizer/1.2.28/MediaOrganizer_1.2.28_x86_64.qpkg) |
| 1.2.29 | 2026-12-10 | 第 5 天 10 项优化（5 美化 / 3 安全 / 2 脑洞）：表格数值等宽字体、徽标柔光、停止按钮红调反馈、目录行高、提示行高；密码/用户名/路径框 HTML 属性加固；进度条与阶段徽标无障碍实时播报；UI 专家团把关，核心未改 | [下载](MediaOrganizer/1.2.29/MediaOrganizer_1.2.29_x86_64.qpkg) |
| 1.2.34 | 2026-12-17 | 第二轮第 3 天 10 项优化（5 美化 / 3 安全 / 2 脑洞）：顶部语言/停止/告警/弹窗按钮字距与 range 手型光标；主路径框 autocomplete 与输入法加固、X-XSS-Protection:0 响应头；日志 aria-atomic 与统计区 role=group 无障碍增强；1.2.24 核心未改，build_qpkg 72 断言/check_sync 35/35/自建验证 64/64 全过 | [下载](MediaOrganizer/1.2.34/MediaOrganizer_1.2.34_x86_64.qpkg) |
| 1.2.37 | 2026-12-20 | 第二轮第 6 天 10 项优化（5 美化 / 3 安全 / 2 脑洞）：`#extHint`/`#btnStart`/`.pill.done`/`.warn-act`/`.extarrow` 字距；登录表单 accept-charset=UTF-8、三路径框与登录框 enterkeyhint 输入法加固；空间告警 aria-atomic、弹窗区 role=group 无障碍增强；1.2.24 核心未改，build_qpkg 72 断言/check_sync 35/35/自建验证 64/64 全过；真机热部署端到端 17/17 + 新指纹 8/8 通过 | [下载](MediaOrganizer/1.2.37/MediaOrganizer_1.2.37_x86_64.qpkg) |

### 1.2.26 校验和

- 文件：`MediaOrganizer_1.2.26_x86_64.qpkg`
- 大小：33,861,925 字节
- MD5：`7599156e81ee57f4aa024a55891afe96`

### 1.2.27 校验和

- 文件：`MediaOrganizer_1.2.27_x86_64.qpkg`
- 大小：33,862,622 字节
- MD5：`d4a76c72fc5fff7fe3a71e4b30e6140b`

### 1.2.28 校验和

- 文件：`MediaOrganizer_1.2.28_x86_64.qpkg`
- 大小：33,862,995 字节
- MD5：`67c704e1c3c3caf144cfa985c4f9eb41`

### 1.2.29 校验和

- 文件：`MediaOrganizer_1.2.29_x86_64.qpkg`
- 大小：33,863,190 字节
- MD5：`e04601ca7a8d9b46a92ae36d63cb2618`

### 1.2.34 校验和

- 文件：`MediaOrganizer_1.2.34_x86_64.qpkg`
- 大小：33,863,940 字节
- MD5：`68534dc715689d43c4517611fb651c99`

### 1.2.37 校验和

- 文件：`MediaOrganizer_1.2.37_x86_64.qpkg`
- 大小：33,864,178 字节
- MD5：`fececc153f57e1d5ca27bb6f2e607475`

## 安装方式（QNAP QTS）

1. 打开 QTS **App Center** → 右上角「安装手动安装包」；
2. 选择对应版本的 `.qpkg` 文件上传安装；
3. 安装完成后从主菜单或桌面任务栏打开 MediaOrganizer。

> 说明：仓库内的 `预览页_*.html` 是纯静态说明页，仅供查看该版本改动清单，
> **不会在浏览器内执行文件扫描、归类或复制**；实际归类由 NAS 上的应用完成。

## 兼容性

- QTS 5.x（x86_64），固件最低要求 5.0.0。
