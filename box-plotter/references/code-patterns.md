# 代码范式参考

生成箱线图/小提琴图脚本时，从这里选取需要的代码片段。

## box_plotter 核心函数（含 box / violin 双模式）

```python
def box_plotter(
    data: pd.DataFrame,
    x: str,
    y: str,
    hue: str | None = None,
    *,
    kind: str = "box",          # "box" 或 "violin"
    title: str | None = None,
    xlabel: str | None = None,
    ylabel: str | None = None,
    figsize: tuple[float, float] = (12, 6),
    palette: str | list[str] = "Set2",
    box_width: float = 0.6,
    linewidth_box: float = 1.0,
    linewidth_median: float = 1.5,
    linewidth_whisker: float = 0.8,
    show_means: bool = False,
    mean_marker: str = "D",
    mean_color: str = "#E74C3C",
    mean_size: int = 5,
    show_outliers: bool = False,
    outlier_marker: str = "o",
    outlier_size: float = 3,
    outlier_alpha: float = 0.35,
    outlier_color: str = "#E74C3C",
    scale: str = "linear",
    log_base: int = 10,
    rot: float = 45,
    grid: bool = True,
    grid_alpha: float = 0.3,
    tick_direction: str = 'in',
    label_fontsize: float = 12,
    title_fontsize: float = 14,
    save_path: str | None = None,
    dpi: int = 300,
    show: bool = True,
    orient: str = "v",
    order: list[str] | None = None,
    hue_order: list[str] | None = None,
    legend: bool = True,
    xscale: str = "linear",
) -> plt.Figure:
    """绘制箱线图或小提琴图，支持分组、对数坐标。"""
    fig, ax = plt.subplots(figsize=figsize)
    ax.tick_params(axis='both', which='both', direction=tick_direction)

    if kind == "violin":
        sns.violinplot(
            data=data, x=x, y=y, hue=hue,
            palette=palette, width=box_width,
            split=True, inner="quartile", density_norm="width", cut=0,
            linewidth=linewidth_box,
            order=order, hue_order=hue_order,
            ax=ax,
        )
        # 中位线加粗
        for i in range(len(ax.lines)):
            if i % 3 == 1:
                ax.lines[i].set_linewidth(1.5)
                ax.lines[i].set_linestyle('-')
    else:
        flierprops = dict(
            marker=outlier_marker, markersize=outlier_size, alpha=outlier_alpha,
            markerfacecolor=outlier_color, markeredgecolor=outlier_color,
        ) if show_outliers else dict(alpha=0)

        sns.boxplot(
            data=data, x=x, y=y, hue=hue,
            palette=palette, width=box_width,
            showfliers=show_outliers, flierprops=flierprops,
            boxprops=dict(linewidth=linewidth_box),
            whiskerprops=dict(linewidth=linewidth_whisker),
            capprops=dict(linewidth=linewidth_whisker),
            medianprops=dict(linewidth=linewidth_median),
            order=order, hue_order=hue_order,
            ax=ax,
        )

    if scale == "log":
        ax.set_yscale("log", base=log_base)
        ax.yaxis.set_major_formatter(LogFormatterSciNotation())
    if xscale == "log":
        ax.set_xscale("log", base=log_base)
        ax.xaxis.set_major_formatter(LogFormatterSciNotation())

    if grid:
        ax.grid(True, alpha=grid_alpha, axis="y")

    if xlabel:
        ax.set_xlabel(xlabel, fontsize=label_fontsize)
    if ylabel:
        ax.set_ylabel(ylabel, fontsize=label_fontsize)
    if title:
        ax.set_title(title, fontsize=title_fontsize)

    if rot:
        ax.set_xticklabels(ax.get_xticklabels(), rotation=rot, ha="right")

    if hue and not legend:
        leg = ax.get_legend()
        if leg:
            leg.remove()

    fig.tight_layout()

    if save_path:
        fig.savefig(save_path, dpi=dpi, bbox_inches="tight")
        print(f"已保存: {save_path}")
    if show:
        plt.show()
    else:
        plt.close(fig)

    return fig
```

## 预取 log10（功率谱等对数正态数据专用）

```python
# 在调用 box_plotter 前，对 y 列预先取 log10
df["value_log"] = np.log10(df["value"])
# 用 log 值画图，linear 坐标，纵轴显示 10^x 标签
box_plotter(df, x="group", y="value_log", ..., kind="violin",
            ylabel=r"PSD [nT$^2$/Hz]")
# 后续在图中用 FuncFormatter 显示科学记数法
# ax.yaxis.set_major_formatter(FuncFormatter(lambda x, _: f"$10^{{{x:.1f}}}$"))
```

## 百分位裁剪（仅 violin 模式）

```python
def _trim_percentiles(arr: np.ndarray, lower: float, upper: float) -> np.ndarray:
    """按列裁剪两端百分位外的极端值。"""
    if lower > 0:
        vmin = np.percentile(arr, lower, axis=0, keepdims=True)
        arr = np.clip(arr, vmin, None)
    if upper > 0:
        vmax = np.percentile(arr, 100 - upper, axis=0, keepdims=True)
        arr = np.clip(arr, None, vmax)
    return arr
```

用法：在预取 log10 之后、传入 box_plotter 之前调用：
```python
y_trimmed = _trim_percentiles(y_log, args.trim_lower, args.trim_upper)
```

## CLI 参数模板

```python
parser = argparse.ArgumentParser(
    description="箱线图/小提琴图绘制",
    formatter_class=argparse.ArgumentDefaultsHelpFormatter,
)

# ── 图类型 ──
parser.add_argument("--kind", type=str, default="box",
                    choices=["box", "violin"],
                    help="box=箱线图, violin=小提琴图")

# ── 数据输入 ──
parser.add_argument("--data-file", type=str, default=None,
                    help="输入 CSV/Excel/HDF5 文件路径")
parser.add_argument("--data-dir", type=str, default=None,
                    help="数据目录（批量读取）")
parser.add_argument("--x", type=str, default="group",
                    help="x 轴列名（类别变量）")
parser.add_argument("--y", type=str, default="value",
                    help="y 轴列名（数值变量）")
parser.add_argument("--hue", type=str, default=None,
                    help="分组着色列名")

# ── 数据筛选 ──
parser.add_argument("--x-range", type=float, nargs=2, default=None,
                    metavar=("XMIN", "XMAX"), help="x 值范围筛选")
parser.add_argument("--y-range", type=float, nargs=2, default=None,
                    metavar=("YMIN", "YMAX"), help="y 值范围筛选")

# ── 视觉定制 ──
parser.add_argument("--palette", type=str, nargs="+",
                    default=["#3498DB", "#E74C3C"],
                    help="颜色（多个颜色代码或调色板名）")
parser.add_argument("--box-width", type=float, default=0.6,
                    help="箱体/提琴宽度")
parser.add_argument("--show-outliers", action="store_true", default=False,
                    help="显示异常值（仅 boxplot）")
parser.add_argument("--show-means", action="store_true", default=False,
                    help="显示均值标记")
parser.add_argument("--scale", type=str, default="linear",
                    choices=["linear", "log"], help="y 轴缩放")
parser.add_argument("--pre-log", action="store_true", default=False,
                    help="对 y 预先取 log10（功率谱等对数正态数据）")

# ── violin 特有裁剪 ──
parser.add_argument("--trim-lower", type=float, default=0.0,
                    help="裁剪下分位百分比（如 1 表示裁掉最小 1%）")
parser.add_argument("--trim-upper", type=float, default=0.0,
                    help="裁剪上分位百分比（如 1 表示裁掉最大 1%）")

# ── 画布 ──
parser.add_argument("--figwidth", type=float, default=12, help="图宽")
parser.add_argument("--figheight", type=float, default=6, help="图高")
parser.add_argument("--label-size", type=float, default=12,
                    help="坐标轴标签字号")
parser.add_argument("--title-size", type=float, default=14,
                    help="标题字号")
parser.add_argument("--rot", type=float, default=45,
                    help="x 轴标签旋转角度")

# ── 输出 ──
parser.add_argument("-o", "--output", type=str, default=None,
                    help="输出 PNG 路径")
parser.add_argument("--no-show", dest="show", action="store_false",
                    default=True, help="不显示图像窗口")
```

## 数据加载模式

### 从 CSV 加载

```python
df = pd.read_csv(args.data_file)
```

### 从 Excel 加载

```python
df = pd.read_excel(args.data_file, sheet_name="Sheet1")
```

### 从目录批量加载

```python
def load_from_dir(data_dir: Path):
    chunks = []
    for f in sorted(data_dir.glob("*.csv")):
        chunks.append(pd.read_csv(f))
    return pd.concat(chunks, ignore_index=True)

df = load_from_dir(Path(args.data_dir))
```

### 从 HDF5 加载（含频率分箱）

```python
def load_bindex_data(data_dir: Path):
    chunks_main = []
    file_row_counts = []
    freq_edges = None
    files = sorted(data_dir.glob("*.h5"))
    for f in files:
        df_bindex = pd.read_hdf(f, key="bindex")
        chunks_main.append(df_bindex)
        file_row_counts.append(len(df_bindex))
        if freq_edges is None:
            freq_edges = pd.read_hdf(f, key="freq_bin_edges").values
    df_main = pd.concat(chunks_main, ignore_index=True)
    return df_main, freq_edges, files, file_row_counts
```

## main() 示例

```python
def main():
    parser = argparse.ArgumentParser(
        description="箱线图绘制",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter,
    )
    # ...（粘贴 CLI 参数模板）...
    args = parser.parse_args()

    # 数据加载
    df = load_from_dir(Path(args.data_dir))

    # 数据筛选
    if args.x_range:
        x_col = args.x if args.x != "group" else df.columns[0]
        df = df[(df[x_col] >= args.x_range[0]) & (df[x_col] <= args.x_range[1])]
    if args.y_range:
        df = df[(df[args.y] >= args.y_range[0]) & (df[args.y] <= args.y_range[1])]

    # 绘图
    box_plotter(
        df,
        x=args.x,
        y=args.y,
        hue=args.hue,
        title=args.title,
        xlabel=args.xlabel,
        ylabel=args.ylabel,
        figsize=(args.figwidth, args.figheight),
        palette=args.palette,
        box_width=args.box_width,
        show_outliers=args.show_outliers,
        show_means=args.show_means,
        scale=args.scale,
        rot=args.rot,
        label_fontsize=args.label_size,
        title_fontsize=args.title_size,
        save_path=args.output,
        show=args.show,
    )
```

## 常用视觉定制组合

### 对数坐标 + 科学计数法 tick

```python
from matplotlib.ticker import LogFormatterSciNotation

box_plotter(df, x="group", y="value", scale="log", ...)
# 函数内部自动处理：
# ax.set_yscale("log")
# ax.yaxis.set_major_formatter(LogFormatterSciNotation())
```

### Tick 方向控制

```python
# 所有 tick 朝内（默认行为）：
ax.tick_params(axis='both', which='both', direction='in')

# 所有 tick 朝外：
ax.tick_params(axis='both', which='both', direction='out')
```

### 显示均值标记

```python
box_plotter(df, x="group", y="value", show_means=True,
            mean_marker="D", mean_color="#E74C3C", mean_size=5)
```

### 显示异常值

```python
box_plotter(df, x="group", y="value", show_outliers=True,
            outlier_marker="o", outlier_size=3, outlier_alpha=0.35)
```

### 自定义调色板

```python
# 颜色代码列表
box_plotter(df, ..., palette=["#3498DB", "#E74C3C", "#2ECC71"])

# seaborn 调色板名
box_plotter(df, ..., palette="husl")
box_plotter(df, ..., palette="Set2")
```
