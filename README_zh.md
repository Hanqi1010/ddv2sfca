[English](README.md) | **简体中文**

# ddv2sfca：数据驱动的分区 V2SFCA

本仓库提供一个基于 Python 的 notebook，用分区 V2SFCA 测度**空间可达性**，并逐步讲解每一步的计算。

采用的方法是可变搜寻半径两步移动搜索法（V2SFCA）的一种数据驱动扩展：距离衰减函数和搜寻半径不再人为假定，而是从观测到的出行流量中标定，并且按地区类型（area-specific）分别设定。

它适用于任何"**需求**分布在空间单元、**供给**分布在设施点"的场景，例如公共服务、生活设施、就业岗位或零售。

方法出自以下论文：

> Li, H., Wang, F., Zhang, R., Qin, A., Javan, E., Reddy, R., Harper, L., Hung, P., & Kang, Y. (2026).
> Measuring maternal healthcare accessibility in Florida by a data-driven extension of V2SFCA.
> *Health & Place*, 98, 103608. https://doi.org/10.1016/j.healthplace.2026.103608

## 为什么要分区

传统的移动搜索法假设所有人使用同一个距离衰减函数和同一个搜寻半径。但现实中，不同类型地区的出行行为差别很大：城市化程度较低地区的居民，日常能接受的出行距离远大于都市区居民。

在分区 V2SFCA 中，每一种**地区类型**有自己的衰减函数和搜寻阈值。每个"需求单元—设施"组合的权重，由*需求单元*所属地区类型的函数和阈值决定，并且两步计算使用同一个权重。这样可以保持**供需平衡**：需求加权的平均可达性等于总供给除以总需求。

## 仓库内容

```
ddv2sfca/
├── area_specific_v2sfca.ipynb   # 分析流程，逐步讲解
├── parameters.csv               # 每种地区类型的衰减函数与阈值
├── data/
│   ├── demand.csv               # 需求单元
│   ├── supply.csv               # 设施
│   └── od.csv                   # 每个需求单元到每个设施的出行成本
├── outputs/
│   └── accessibility.csv        # notebook 输出的结果
├── requirements.txt
├── CITATION.cff
└── LICENSE
```

说明：notebook 中的说明文字和代码注释均为英文。

## 快速开始

```bash
git clone https://github.com/Hanqi1010/ddv2sfca.git
cd ddv2sfca
pip install -r requirements.txt   # numpy、pandas、matplotlib
jupyter lab                       # 或在 VS Code 中打开 notebook
```

打开 `area_specific_v2sfca.ipynb`，从头到尾运行。它依次完成：

1. 读入数据和参数；
2. 给每个"需求单元—设施"组合赋权重；
3. 计算每个设施的供需比（第一步）；
4. 计算每个需求单元的可达性（第二步）；
5. 检验供需平衡；
6. 汇总并保存结果。

## 参数文件

`parameters.csv` 中每种地区类型占一行，可以用任何文本编辑器或表格软件修改。

| 列 | 含义 |
|---|---|
| `area_type` | 地区类型的名称，与 `demand.csv` 中的写法一致 |
| `function` | 距离衰减函数的名称 |
| `beta` | 该函数的摩擦系数 |
| `d_min` | 最小出行成本：不超过该值时权重为 1 |
| `d0` | 搜寻阈值：超过该值时权重为 0 |

```
area_type,function,beta,d_min,d0
Metropolitan,lognormal,0.1965,1.92,95.18
Micropolitan,normal,0.0008,6.20,173.83
Small Town,normal,0.0017,11.52,164.25
Rural,lognormal,0.1962,19.85,141.61
```

文件中提供的数值是 Li et al. (2026) 报告的实证估计，在该论文中由观测到的出行流量标定得到，出行成本以分钟计。请根据你自己的研究替换成合适的数值。

### 距离衰减函数

不同的地区类型可以使用不同的函数。记调整后的出行成本为 `x = travel_cost - d_min`：

| 名称 | 公式 |
|---|---|
| `power` | `f(x) = (x + 1)^(-beta)` |
| `exponential` | `f(x) = exp(-beta * x)` |
| `sqrt_exponential` | `f(x) = exp(-beta * sqrt(x))` |
| `normal` | `f(x) = exp(-beta * x^2)` |
| `lognormal` | `f(x) = exp(-beta * ln(x + 1)^2)` |

一个组合的权重：当 `travel_cost <= d_min` 时为 1，在 `d_min` 与 `d0` 之间按 `f` 计算，当 `travel_cost > d0` 时为 0。

**使用自定义函数。** 其他任何函数形式都可以在 notebook 的第 2 节用一行代码加入，然后在 `parameters.csv` 中按名称使用：

```python
DECAY_FUNCTIONS["my_logistic"] = lambda x, beta: 1.0 / (1.0 + beta * x ** 1.5)
```

函数接收调整后的出行成本 `x`（NumPy 数组，`x >= 0`）和系数 `beta`，返回 0 到 1 之间的权重，并且在 `x = 0` 时等于 1。

## 输入数据

| 文件 | 每行代表 | 列 |
|---|---|---|
| `demand.csv` | 一个需求单元 | `unit_id`、`demand`、`area_type` |
| `supply.csv` | 一个设施 | `facility_id`、`capacity` |
| `od.csv` | 一个"需求单元—设施"组合 | `unit_id`、`facility_id`、`travel_cost`、`flow` |

* `od.csv` 必须包含**所有**"需求单元—设施"组合及其 `travel_cost`（单位不限，示例中为分钟）。notebook 不计算出行成本，请用你常用的路径规划工具事先算好。
* `area_type` 是允许拥有各自出行行为的分组。示例使用四类：Metropolitan、Micropolitan、Small Town、Rural。
* `flow` 是模拟的各组合出行次数。notebook **不使用**这一列；它用来说明可以据以标定衰减参数的观测流量数据是什么样子，标定方法见论文。

### 关于示例数据

`data/` 中的数据是**合成数据**，按真实供需系统的结构模拟生成：300 个需求单元（四类地区分别为 180 / 60 / 30 / 30 个）、20 个设施，以及每个组合之间的出行成本。需求单元和设施只是抽象编码，没有坐标。这些数据的作用是让 notebook 可以直接运行，其中的数值没有现实含义。

## 使用你自己的数据

1. 用你自己的表替换 `data/` 中的三个文件，保持列名不变（`flow` 列可以没有）。
2. 修改 `parameters.csv`：你的 `demand.csv` 中出现的每种地区类型各占一行。
3. 如果需要内置之外的衰减函数，在 notebook 的第 2 节加入。
4. 从头到尾运行 notebook。

## 环境要求

Python 3.9 或更高版本，以及 `numpy`、`pandas` 和 `matplotlib`。另需 Jupyter（JupyterLab、Jupyter Notebook 或 VS Code）来打开 notebook。

## 引用

如果你使用了本流程，请引用上面的论文。引用信息见 `CITATION.cff`。

## 许可证

以 MIT 许可证发布，见 `LICENSE`。
