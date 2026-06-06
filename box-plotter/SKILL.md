---
name: box-plotter
description: 绘制箱线图和小提琴图的工具。当用户要求画箱线图、boxplot、箱形图、盒须图、violin、violinplot、小提琴图、频率分箱分布对比、功率谱分布可视化时触发。触发后先询问用户想要 boxplot 还是 violin plot，然后生成完整 Python 脚本。支持 matplotlib/seaborn、分组对比、对数/线性坐标。
---

# box-plotter：箱线图 / 小提琴图绘制

根据用户需求生成完整的 Python 绘图脚本。需要详细代码片段时，读取 `references/code-patterns.md`。

## 总体工作流程

0. **询问绘图类型**：先问用户要 **boxplot** 还是 **violin plot**，再继续后续步骤
1. **了解用户需求**：数据类型、x/y 列名、分组方式、坐标缩放、视觉定制
2. **生成脚本**：按骨架和 `references/code-patterns.md` 中的代码片段生成完整 Python 脚本
3. **告知用户**：脚本路径、运行方式

## 脚本模板骨架

```
脚本:
├── imports
├── box_plotter()               # 核心绘图函数，kind 参数控制 box/violin
├── [项目特有数据加载函数]
└── main()
    ├── argparse: --data-file/--data-dir, --x, --y, --hue, --kind, ...
    ├── 数据加载
    ├── 数据筛选
    └── box_plotter() 调用
```

## 生成流程

### Step 0：选择绘图类型

先问用户：**"你要画箱线图（boxplot）还是小提琴图（violin plot）？"**

- **boxplot**：标准 seaborn boxplot，适合展示中位数、四分位距、异常值
- **violin plot**：展示完整概率密度分布，适合大样本量。对于功率谱等对数正态数据，建议配合预取 log10 使用

### Step 1：确定数据来源

| 用户场景 | 生成方式 |
|----------|----------|
| 已有 DataFrame | 直接生成 `box_plotter(df, ...)` 调用代码 |
| CSV/Excel/HDF5 文件 | 生成带 `--data-file` 的 CLI 脚本 |
| 目录下批量文件 | 生成带 `--data-dir` 的 CLI 脚本 |
| 项目特有格式（如 HDF5 多表） | 按需编写加载函数 |

### Step 2：确定分组方式

- **单组** — 全部数据，无对比
- **单分组** — 按一列分箱对比，如 `x='gene', y='expression'`
- **双分组** — 按两列嵌套分组，seaborn 的 `x` + `hue`
- **自定义对比** — 数据无现成分组列，需预处理生成。如 Y+ vs Y-：先根据坐标算出新列，`melt()` 转长格式，再按此列 hue

### Step 3：确定视觉和统计参数

**通用（box 和 violin 共用）**：
- palette、figsize、坐标轴标签、标题、字号
- `scale='linear'/'log'`（自动 `LogFormatterSciNotation`）
- 预取 log10：对功率谱等对数正态数据，预先 `np.log10(y)` 后再画，使统计量在对数空间计算

**Violin 特有参数**：
- `split=True`：两组左右共用一个琴身，视觉对比更直接
- `inner='quartile'`：琴身内部标 Q1/中位数/Q3
- `density_norm='width'`：所有小提琴最宽处归一化
- `cut=0`：裁掉 KDE 细尾
- `--trim-lower` / `--trim-upper`：裁剪两端百分位的极端值（如 `--trim-upper 1` 裁掉最大 1%）

### Step 4：选择输出方式

- 仅显示 → `show=True`
- 保存文件 → 指定 `save_path`（CLI 中 `-o`/`--output`）
- 返回 Figure → `show=False`

## CLI 封装

当用户需要可命令行调用的脚本时，生成 `main()` + argparse。

### 参数映射

| 类别 | CLI 参数 | 说明 |
|------|----------|------|
| 图类型 | `--kind` | box / violin |
| 数据输入 | `--data-file`, `--data-dir` | 数据路径 |
| 列选择 | `--x`, `--y`, `--hue` | 类别/数值/分组列 |
| 数据筛选 | `--x-range`, `--y-range` | 调用前过滤 |
| 视觉 | `--palette`, `--box-width`, `--show-outliers` | 颜色、宽度、异常值 |
| 坐标 | `--scale` | linear / log |
| Violin | `--trim-lower`, `--trim-upper` | 百分位裁剪（仅 violin） |
| 画布 | `--figwidth`, `--figheight` | 图尺寸 |
| 输出 | `-o`, `--no-show` | 保存/显示 |

详细代码见 `references/code-patterns.md`。

### 使用示例

```bash
# 箱线图
python plot.py --data-file data.csv --x group --y value

# 小提琴图
python plot.py --data-file data.csv --x group --y value --kind violin

# 小提琴图 + 预取 log10 + 裁剪上尾
python plot.py --data-file data.csv --x group --y value \
    --kind violin --pre-log --trim-upper 1

# 双分组小提琴对比
python plot.py --data-file data.csv --x gene --y expression \
    --hue condition --kind violin
```

## 生成要求

- CLI 参数名和默认值与 `box_plotter()` 函数签名保持一致
- 值范围筛选在调用 box_plotter 前完成
- `formatter_class=argparse.ArgumentDefaultsHelpFormatter`
- 生成的脚本提示 `pip install matplotlib seaborn pandas numpy scipy`
