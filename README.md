、# AutoLDM

AutoLDM 是面向器件、工艺与电路协同优化（DTCO）的 Python 工具链，连接版图、Sentaurus 三维建模、寄生提取与 HSPICE 电路验证。

[SRAM 结构](#6t-cfet-sram) · [3D 结构](#3d-结构) · [输入与生成文件](#输入与生成文件) · [HSPICE 测试与结果](#hspice-测试与结果) · [快速开始](#快速开始)

## 6T CFET SRAM

![6T SRAM 的六个晶体管和交叉耦合节点。PG1 和 PG2 接入 BL 与 BLB，由 WL 控制。](docs/readme/sram/01-6t-circuit.svg)

![SRAM 的前侧和背侧版图等比例投影，标出 PG、PD、PU、存储节点和电源轨。](docs/readme/sram/02-layout.svg)

本页文件来自同一个 SRAM 归档案例。[GDS](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test.gds) · [坐标与标签](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test_gds.txt) · [案例目录](https://github.com/Tengfei2002/AutoLDM/tree/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy)

### 3D 结构

[![CFET 三维结构并排展示，左侧为局部结构，右侧为 SRAM 单元整体结构。](docs/readme/sram/02b-3d-structure.png)](docs/readme/sram/02b-3d-structure.png)

## 输入与生成文件

图中行号对应原文件。点击图片可查看原尺寸。

### 版图、工艺与测试输入

[![矩形坐标、层号、物理标签、纳米片位置和测试条件的原始文件节选。](docs/readme/sram/03-input-files.svg)](docs/readme/sram/03-input-files.svg)

[版图文本](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test_gds.txt) · [器件参数](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test_params.txt) · [层叠定义](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test_stacked.txt) · [测试参数](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test_bench/sram1.txt)

### Sentaurus SDE 命令

[![电阻和电容结构的 SDE .cmd 原文，包含接触设置及网格生成指令。](docs/readme/sram/04-sde-cmd.svg)](docs/readme/sram/04-sde-cmd.svg)

[test_r_sde.cmd](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/SDE/test_r_sde.cmd) · [test_c_sde.cmd](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/SDE/test_c_sde.cmd)

### 几何规则与 DRC

[![原始几何规则及 DRC 文本报告节选。](docs/readme/sram/05-drc.svg)](docs/readme/sram/05-drc.svg)

[test_design_rules.txt](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test_design_rules.txt) · [test_drc_report.txt](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/OUTPUT/test_drc_report.txt)

### 寄生 R/C 文件

[![电阻和电容 .spi 文件中保留的元件名、物理端点和数值。](docs/readme/sram/06-rc-spi.svg)](docs/readme/sram/06-rc-spi.svg)

[test_r_cMatrix.spi](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/SDE/test_r_cMatrix.spi) · [test_c_cMatrix.spi](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/SDE/test_c_cMatrix.spi)

### PEX 子电路

[![SRAM 管脚清单与 HSPICE .inc 子电路，展示管脚定义节选与完整子电路。](docs/readme/sram/07-pex-inc.svg)](docs/readme/sram/07-pex-inc.svg)

[test_pin.txt](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/INPUT_MODEL/test_pin.txt) · [test_pex.inc](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/Hspice/test_pex.inc)

## HSPICE 测试与结果

### 测试 deck

[![保持瞬态测试和读静态噪声裕量扫描的两份完整 HSPICE .sp 文件。](docs/readme/sram/08-hspice-sp.svg)](docs/readme/sram/08-hspice-sp.svg)

[test_pex_hold.sp](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/Hspice/sp/test_pex_hold.sp) · [test_pex_rsnm.sp](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/Hspice/sp/test_pex_rsnm.sp)

### 保持测试的原始输出

[![同一次保持测试的原始 HSPICE .lis 输出和导出的波形 CSV。](docs/readme/sram/09-hspice-results.svg)](docs/readme/sram/09-hspice-results.svg)

[test_pex_hold.lis](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/Hspice/results/sram1/raw/test_pex_hold/test_pex_hold.lis) · [test_pex_hold.csv](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/Hspice/results/sram1/data/test_pex_hold.csv)

### RSNM 曲线与测试汇总

[![读静态噪声裕量蝶形曲线与原始 rsnm_butterfly.csv 的列名和数据行。](docs/readme/sram/10-rsnm-results.svg)](docs/readme/sram/10-rsnm-results.svg)

[rsnm_butterfly.csv](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/Hspice/results/sram1/data/rsnm_butterfly.csv)

[![完整 summary_metrics.csv，包含 14 条测试与指标记录及原始状态。](docs/readme/sram/11-summary-metrics.svg)](docs/readme/sram/11-summary-metrics.svg)

[summary_metrics.csv](https://github.com/Tengfei2002/AutoLDM/blob/a025e74dc4a9702109dfb2962c775422ce3ac793/FLOW/test%20copy/Hspice/results/sram1/data/summary_metrics.csv)

## 快速开始

当前版本附带可用 Python 3.10+ 直接运行的最小配置。命令和逐步产物见 [最小生成示例](docs/minimal-inv.md)。[配置说明](docs/configuration.md) · [架构与维护](docs/workflow.md)
