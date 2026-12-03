# 史莱姆亚马逊设计 Skill · Sorftime 本地版

用 Sorftime MCP 获取 Amazon 商品、竞品、评论和流量证据，制作主图、副图与 A+，把分析、提示词、样图、成品和质检保存到本地。改版基于 [上游 `v1.0.2`](https://github.com/knight9629/slime-amazon-design-skill/releases/tag/v1.0.2)，保留六个 Skill 及核心工作流 `1.0.0`。

## 使用

在 Codex 中打开商品项目文件夹。提供目标站点和商品 ASIN、Amazon 商品链接或公开品名，最好说明链接属于自家还是竞品。正式出图还需要已授权使用的实拍、当前变体的规格以及交付范围。已确认的范围和风格可以继续使用。

```text
使用 $amazon-ai-design-workflow-orchestrator 的 Sorftime 本地版。
为当前项目制作指定站点的主图和 A+。先用 Sorftime MCP 获取我提供的 ASIN 的商品内容和竞品证据。
参考自家实拍和规格完成图位与提示词，按流程选风格后出图。所有成果保存到当前项目的输出目录。
```

只查竞品时可调用 `$amazon-competitor-creative-research`。有授权的现成素材时可以补充到研究；Sorftime 不可用时，记录缺失并使用用户提供的本地证据继续。具体取数口径见 [Sorftime 取数与本地成果](skills/amazon-competitor-creative-research/references/sorftime-research.md)。

## 成果位置

每次运行以 `active_run.json` 的 `run_output_root` 为准，默认保存到当前商品项目的 `输出/<运行名>/`。

```text
输出/<运行名>/
  research/                   Sorftime 数据快照、竞品分析、产品卖点、设计案例
  reference_library/          白底参考图及检查记录
  style_samples/              风格提示词与 A/B/C 小样
  full_production/<风格>/     生产提示词、原图、主图、A+ 成品及 preview 质检清单
```

只做小样或单图修订时使用独立的 `quick_task/` 或 `revisions/<修订名>/`。流程状态及根目录确认文件由原有脚本管理。设计收藏默认在当前项目的 `design-references/favorites/`。素材进入生图工具以任务和素材授权为限；成品交付使用项目内的文件。

## 本地环境

- Codex 或兼容宿主已连接 Sorftime Amazon MCP。正式出图另需能引用本地素材的生图工具。
- Python 3.10+，图像脚本需要 `requirements.txt` 里的 Pillow。安装器只复制六个 Skill 文件，不安装依赖或连接器。

在本目录检查包和运行环境，Windows 可将 `python3` 换成 `py -3` 或实际的 Python 路径。

```bash
python3 verify_package.py
python3 install.py --check
```

如需加入 Codex 的技能列表，运行 `python3 install.py`。已有同名 Skill 时安装器默认拒绝覆盖；明确要切换版本时使用 `--backup`。`--dest` 可指定独立的技能目录用于测试。检查通过只说明包完整且能加载本地图像依赖，MCP 访问和生图权限由运行环境提供。
