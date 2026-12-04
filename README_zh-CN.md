<div align="center">

# SyncBot

**DOORS 中文维基的模板、模块与词表同步工具**

[English](README.md) | **简体中文**

[![License](https://img.shields.io/badge/License-CC%20BY--SA%204.0-B96C00?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-2F1B15?style=flat-square)](#安装)
[![Backends](https://img.shields.io/badge/Sync-Wiki%20%7C%20Grist%20%7C%20Tencent%20Docs-5C3A21?style=flat-square)](#功能)

[功能](#功能) · [安装](#安装) · [配置](#配置) · [常用命令](#常用命令) · [许可](#许可)

</div>

<br>

## 功能

用于在英文维基、中文维基、腾讯文档和 Grist 之间同步模板、模块、成就、物品译名与修饰符数据。本项目由社区维护，与 LSPLASH、Roblox 或 DOORS 官方无隶属关系。

- 英文站 `Template:`、`Module:` 和重定向同步到中文站。
- `Module:BadgeData`、`Module:ItemNames`、`Module:TranslationNotes` 和 `Module:ModifierData` 的双向或单向同步。
- 腾讯文档到 Grist 的镜像，以及 Grist 到中文维基的回写。
- 同步前生成计划，默认 dry-run；发生双端冲突时停止自动覆盖。

```text
英文维基  ->  中文维基
腾讯文档  ->  Grist  <->  中文维基
```

## 安装

需要 **Python 3.10+**：

```bash
git clone https://github.com/DOORS-Chinese-Wiki/syncbot.git
cd syncbot
python -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Windows 下虚拟环境的 Pip 路径为 `.venv\Scripts\pip.exe`。

## 配置

仓库不包含账号或密钥。按需在本地创建以下文件并确保不被提交（可参考 `tencent_docs.env.example` 与 `deploy/grist/.env.example`）：

| 文件 | 用途 |
| :--- | :--- |
| `user-config.py` | Pywikibot 站点与账号 |
| `user-password.py` | Pywikibot 密码或 bot password |
| `tencent_docs.env` | 腾讯文档认证和表格 ID |
| `grist.env` | Grist 地址、文档 ID 和 API Key |

## 常用命令

```bash
# 检查成就同步计划
python scripts/achievements_sync.py sync --backend grist

# 物品译名与翻译说明
python scripts/item_names_sync.py sync --backend grist
python scripts/translation_notes_sync.py --backend grist

# 修饰符
python scripts/modifiers_sync.py sync

# 腾讯文档 -> Grist
python scripts/tencent_grist_bridge.py

# 英文站模板与模块同步；先检查，再加 --apply
python scripts/sync_templates.py --check-only
python scripts/sync_templates.py --apply
```

写操作默认关闭，确认 dry-run 结果后再为支持 `--apply` 的脚本加上该参数。完整脚本清单见 [scripts/README.md](scripts/README.md)，推送清单见 [manifests/README.md](manifests/README.md)。

<details>
<summary>展开查看离线测试与部署说明</summary>

### 离线测试

```bash
python scripts/test_achievements_sync.py
python scripts/test_item_names_sync.py
python scripts/test_translation_notes_sync.py
```

这些测试只使用本地样例，不会访问维基、腾讯文档或 Grist。

### 部署

`deploy/` 提供 systemd、timer 和 Grist Docker 配置示例（详见 `deploy/grist/README.md`）。部署前请修改示例中的路径、账号和环境文件。

</details>

## 许可

代码采用 [CC BY-SA 4.0](LICENSE)。从 DOORS Wiki 同步的文本和模板同样遵循 CC BY-SA 4.0；游戏素材不包含在本仓库中。
