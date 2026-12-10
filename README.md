# 三维硅 NMOS 仿真

本项目使用 COMSOL Multiphysics 6.4，包含同一器件的两个模型版本。

| 模型 | 离散公式 |
| --- | --- |
| [mosfet_3d.mph](mosfet_3d.mph) | 有限体积法 |
| [qf-fermi-dirac.mph](qf-fermi-dirac.mph) | 有限元准费米能级，线性形函数 |

准费米能级版在费米–狄拉克统计和原设计掺杂下完成了零偏半导体平衡计算。

## 输出特性

![不同栅压下的漏极电流与漏源电压曲线](./Output%20Characteristics.png)

图中数据来自原模型文件保留的早期准费米能级扫描。