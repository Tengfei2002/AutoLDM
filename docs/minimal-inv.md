# AutoLDM 最小 INV 示例

[返回 SRAM 展示](../README.md)

AutoLDM 是面向器件、工艺与电路协同优化（DTCO）的 Python 工具链。它从带层号和物理标签的版图生成 Sentaurus SDE 命令和几何规则报告，再将寄生 R/C 数据映射为 HSPICE 子电路和标准单元测试 deck。

[快速开始](#快速开始) · [INV 输入与输出](#inv-输入与输出) · [扩展工作流](#扩展工作流) · [框架与维护](#框架与维护)

![AutoLDM 工作流。版图和规则生成 SDE 命令及 DRC 报告，寄生数据经 PEX 转为 HSPICE 子电路和测试 deck。](readme/00-workflow.svg)

## 快速开始

在仓库根目录用 **Python 3.10+** 运行内置的 CFET 反相器。默认模式使用随包提供的**人工 R/C 矩阵**，可以在没有 Sentaurus 和 HSPICE 的环境中生成示例产物。

![最小 INV 快速开始。终端依次列出配置、验证 minimal_inv@1 并运行，返回 Status generated。](readme/01-quickstart.svg)

<details>
<summary>可复制命令</summary>

~~~sh
python -B ldm.py list
python -B ldm.py validate configs/minimal_inv/profile.json
python -B ldm.py run configs/minimal_inv/profile.json
~~~

Windows 上也可使用 [Run-LDM.ps1](../Run-LDM.ps1) 作为入口。例如在 PowerShell 中执行 `.\Run-LDM.ps1 run configs/minimal_inv/profile.json`。

</details>

默认结果写入相邻的 `../LDM_local/runs/minimal_inv/<run-id>/`。以下各图取自同一配置包及其默认生成和 `dry-run` 结果。配置、规则、deck 和报告均展示关键行，完整输入可在仓库中查看。[最小 INV 配置包](../configs/minimal_inv)

## INV 输入与输出

### 1. 配置输入文件

`profile.json` 按角色绑定版图、工艺、模型、连接、矩阵和测试文件，并记录各文件的 SHA-256。`validate` 检查必需角色、实际路径及校验值。这个示例开启 `sde`、`drc`、`pex` 三个阶段。[完整 profile.json](../configs/minimal_inv/profile.json)

![配置清单中的 id、version、cell、stages、files 和 layout 的完整 SHA-256。](readme/02-profile.svg)

### 2. 描述版图与物理标签

每行用两个角点定义一个轴对齐矩形，并给出层号和标签。下图从示例坐标直接绘制前侧与背侧掩模。两图使用相同的坐标系，前侧 M0 包含 `A`、`Y` 和 `VSS`，背侧 BM0 包含 `VDD`。[版图文本](../configs/minimal_inv/inputs/layout.txt)

![同一 CFET 反相器的前侧和背侧掩模投影，带 20 nm 比例尺及对应的 layout.txt 输入行。](readme/03-layout.svg)

<details>
<summary>GDS 与矩形文本互转</summary>

![GDS 和矩形文本互转的命令及回读结果，18 条矩形和标签记录一致。](readme/03b-gds-roundtrip.svg)

~~~sh
python -B core/txt2gds.py configs/minimal_inv/inputs/layout.txt ../inv_demo.gds
python -B core/gds2txt.py ../inv_demo.gds ../inv_demo_layout.txt
~~~

这两个脚本可独立使用。配置包的几何阶段读取 `layout.txt`。示例命令生成一个 GDS 文件，并将其转换回可读的矩形与标签记录。

</details>

### 3. 生成 R/C 三维建模命令

几何生成器读取矩形版图、器件参数、层叠和设计规则。`params.txt` 给出纳米片、材料和网格设置，`stack.txt` 规定层号、材料及 Z 向区间。预检查通过后分别生成 `sde/cell_r_sde.cmd` 和 `sde/cell_c_sde.cmd`，供外部 Sentaurus 环境建模。[器件参数](../configs/minimal_inv/inputs/params.txt) · [层叠定义](../configs/minimal_inv/inputs/stack.txt) · [SDE 生成器](../core/gen_sde.py)

![器件参数和 Z 向层叠输入，以及分别面向电阻和电容结构的两份 SDE 命令。](readme/04-sde.svg)

### 4. 查看 DRC 结果

`drc.txt` 汇总项目已实现的宽度、间距、包围和接触等检查，并逐项记录实测值、阈值和裕量。图中栅宽规则的要求和实测值均为 12 nm，间距规则报告当前版图没有可比较的形状对。结果适用于配置内给定的规则集。[规则文件](../configs/minimal_inv/inputs/rules.txt) · [DRC 生成器](../core/gen_drc_report.py)

![栅宽规则输入与实际 DRC 报告，汇总为 0 ERROR、0 WARNING、1 INFO、26 PASS。](readme/05-drc.svg)

### 5. 提供寄生 R/C 数据

使用真实版图时，在外部工具中执行 SDE 建模与寄生提取，再将结果整理为 PEX 可读的 R/C 文件。`r_matrix.spi` 与 `c_matrix.spi` 以元素名、两个物理端点及数值描述寄生，电阻单位为 Ω，电容单位为 F。内置 INV 直接使用人工设定的数值，验证文件格式和节点映射。[电阻输入](../configs/minimal_inv/inputs/r_matrix.spi) · [电容输入](../configs/minimal_inv/inputs/c_matrix.spi)

![外部寄生提取的交接位置，以及内置人工 R/C 记录的端点和数值示例。](readme/06-rc-handoff.svg)

### 6. 生成 PEX 子电路

`pin.txt` 中的 `(R)` 和 `(C)` 定义要映射的节点对，`(FET)` 定义各晶体管的 S/G/D/B 连接，`(PORT)` 定义子电路端口顺序。生成的 `outputs/minimal_inv_pex.inc` 以 `A Y VDD VSS` 为端口。图中 `A` 到 `N1_G_A` 的支路由输入记录映射为 8 Ω，`A` 到 `Y` 的耦合为 0.9 fF。生成器也将数值化结果写入 `outputs/minimal_inv_pin_spice.txt`。[连接清单](../configs/minimal_inv/inputs/pin.txt) · [PEX 生成器](../core/gen_pex.py)

![pin.txt 中的连接请求、器件管脚和端口，对应生成的 HSPICE 子电路及 R/C 数值。](readme/07-pex.svg)

### 7. 生成反相器测试 deck

INV 适配器读入 `bench.txt` 的供电、负载、激励和阈值。示例以 0.7 V 供电驱动 5 fF 的外部负载，生成 DC 扫描、两种输入状态的泄漏测试和瞬态测试，共四个 deck，位于 `outputs/sp/inv/`。另有 `outputs/minimal_inv_pex_validate.sp` 用于编译和零偏置检查。[测试参数](../configs/minimal_inv/inputs/bench.txt) · [INV 适配器](../adapters/inv.py)

![bench.txt 的供电与负载、四个生成的 deck 文件，以及瞬态 deck 的 include、脉冲、DUT 和 .tran 指令。](readme/08-test-decks.svg)

### 8. 检查调度并运行 HSPICE

`--dry-run` 检查编译验证与测试的调度顺序，并写出 `run_status.csv`、`data/summary_metrics.csv` 和适配器的 `run_manifest.json`。图中的 `not_analyzed` 表示该用例未执行 HSPICE 分析。若配置了 HSPICE 可执行文件和许可证，可用 `--simulate` 执行。运行后的清单、原始 `.lis`、指标和可解析的波形 CSV 位于 `outputs/results/inv/`，零偏置检查另存于 `outputs/results/inv_pex_validation/`。本次展示使用默认生成和调度检查。[单元执行入口](../core/run_cell.py)

![真实 dry-run 返回 dry_run_completed，生成的 summary_metrics.csv 中用例标为 not_analyzed。](readme/09-simulation.svg)

<details>
<summary>可复制命令</summary>

~~~sh
python -B ldm.py run configs/minimal_inv/profile.json --dry-run
python -B ldm.py run configs/minimal_inv/profile.json --simulate --hspice-cmd /path/to/hspice.com
~~~

按本机环境替换 HSPICE 路径。许可证通过机器环境中的 `SNPSLMD_LICENSE_FILE` 配置。

</details>

### 9. 追溯本次运行

每次运行固化输入和框架快照。`manifest.json` 保存阶段状态与运行模式，阶段日志可用于定位失败。使用 `python -B ldm.py catalog --kind runs` 查询本地 SQLite 索引。`generated` 表示产物已生成，`dry_run_completed` 表示调度检查已完成，物理和电路性能需结合实际工具输出判定。[配置与记录实现](../tools/workspace.py)

![运行目录包含输入、框架、SDE、输出、日志和 manifest.json，目录数据库显示此次 generated 运行。](readme/10-run-records.svg)

## 扩展工作流

### 建立配置变体

用 `fork` 创建独立配置包，再用 `validate` 核对。加入 `--set r_matrix=/path/to/r_matrix.spi` 等参数，可在复制时替换输入并重新计算相应的校验值。[输入角色、继承和替换规则](configuration.md)

![fork 命令创建 inv_variant 配置，随后对新 profile.json 执行验证并得到 VALID。](readme/11-variant.svg)

<details>
<summary>可复制命令</summary>

~~~sh
python -B ldm.py fork configs/minimal_inv/profile.json ../LDM_local/configs/inv_variant --id inv_variant
python -B ldm.py validate ../LDM_local/configs/inv_variant/profile.json
~~~

</details>

### 更换标准单元

资源库提供 30 种组合标准单元的连接清单、测试参数与适配脚本。NAND2 示例增加了 `B` 端口，配置新单元时需让 `cell`、适配器、连接清单以及版图和矩阵中的节点一致。资源包使用时需补齐匹配的物理输入。[标准单元资源库](../resources/standard_cells/README.md) · [NAND2 连接清单](../resources/standard_cells/sdc_pin/nand2.txt)

![NAND2 目录条目展示端口、逻辑功能、器件数量及三类模板路径。](readme/12-cell-library.svg)

### 标定 Verilog-A 器件模型

独立拟合入口以参考 $I_d$–$V_g$ CSV 和 N/P 模型模板为输入，对 CPP 44 nm 和 48 nm 的器件模型分别拟合。输入 CSV 的前两列为 `Vg,Id`，电流密度单位为 A/μm。商业工具运行后可得到拟合模型、`fit_report.json` 和 `fit_comparison.png`，经核对后可将模型填入配置包的 `n_va`、`p_va` 角色。下图中的 CSV 数值仅说明输入格式，拟合范围为 DC $I_d$–$V_g$。[拟合脚本](../core/fit_hspice_va.py) · [可选依赖](../requirements-optional.txt)

![参考曲线 CSV 的格式示例、拟合命令，以及预期的 Verilog-A、JSON 与 PNG 输出文件。](readme/13-fitting.svg)

<details>
<summary>可复制命令</summary>

~~~sh
python -B core/fit_hspice_va.py --ref-dir ../iv_reference --n-va configs/minimal_inv/inputs/n_va.va --p-va configs/minimal_inv/inputs/p_va.va --output-dir ../LDM_local/fitting --hspice /path/to/hspice.com
~~~

</details>

## 框架与维护

| 位置 | 用途 |
| --- | --- |
| [core/](../core) | 版图转换、SDE 与 DRC 生成、PEX、电路执行和器件拟合 |
| [configs/minimal_inv/](../configs/minimal_inv) | 可独立运行的 INV 配置及人工 RC |
| [adapters/](../adapters) | 单元接口、测试 deck 生成和结果解析 |
| [resources/standard_cells/](../resources/standard_cells) | 组合逻辑单元目录及生成资源 |
| [tools/](../tools) | 配置、运行索引、发布检查及归档 |

详细架构、五类流程框图和归档命令见 [框架与维护](workflow.md)。开发检查与历史迁移见 [开发与提交说明](contributing.md) 和 [历史文件说明](history.md)。
