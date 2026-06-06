# Scientific Plotting Skills

一组 Claude Code 科研绘图技能包，帮助你在终端中快速生成出版物级别的科研图表。

## 技能列表

| 技能 | 目录 | 说明 |
|------|------|------|
| **box-plotter** | `box-plotter/` | 箱线图和小提琴图绘制，支持分组对比、对数坐标、数据裁剪 |

## 安装

### 方式一：本地安装

```bash
git clone https://github.com/jammingming/Scientific-plotting-skills.git
```

然后在 Claude Code 中使用：

```
/skill <path-to-repo>/box-plotter
```

### 方式二：从 GitHub 直接引用

在 Claude Code 中通过 /skill 命令引用 GitHub 上的技能。

## 使用示例

在 Claude Code 中直接输入需求，技能会自动触发。例如：

- "帮我画一个箱线图，X 轴是分组，Y 轴是表达量"
- "画一个小提琴图，按 condition 分组对比"
- "画箱线图，Y 轴用对数坐标"
- "画小提琴图，裁掉上尾 1% 的极端值"

技能会先询问你的具体需求（数据类型、分组方式、视觉偏好），然后生成完整的 Python 绘图脚本。

## 系统要求

- [Claude Code](https://claude.ai/code)（终端版）
- Python 3.8+（运行生成的绘图脚本所需）
- matplotlib、seaborn、pandas、numpy、scipy

## License

MIT
