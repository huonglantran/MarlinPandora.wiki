| Configuration | 91 GeV | 200 GeV | 360 GeV | 500 GeV | Comments |
| --- | --- | --- | --- | --- | --- |
| **(0)** No plugin, no HCAL truncation | 4.14227 | 3.33292 | 3.12054 | 3.25568 |  |
| **(1)** CleanClusters, ScaleHotHadrons, **No** HCal cell truncation | 3.8675 | 3.18535 | 3.07789 | 3.22187 |  |
| **(2)** CleanClusters, ScaleHotHadrons, **With** HCal cell truncation (Steve's numbers) | 3.7867 (3.76878) | 2.96877 (2.97645) | 2.97832 (2.87917) | 3.05657 (3.01961) | **Ref. - best achieved.** Hcal cell truncation calib constants. |
| **(3a*)** Software compensation (for all clusters in reclustering) | 4.1075 | 3.22146 | 3.03685 | 3.08382 | Same calib constant as for **(1)** |
| **(3**)** Software compensation (for all clusters in reclustering) | 4.2292 | 3.36868 | 3.21554 | 3.22996 | Same calib constant as for **(1)** |
| **(4)** Software compensation (only for charged cluster in reclustering) | 4.1942 | 3.19951 | 2.91147 | 3.01677 | Same calib constant as for **(1)**|
| **(5)** Software compensation (only for charged cluster inreclustering, neutral PFOs at the end) | 4.08637 | 3.15198 | 2.99682 | 3.05321 | Same calib constant as for **(1)** |
| **(6)** Software compensation (only for charged cluster **with energy>10 GeV** in reclustering, neutral PFOs at the end) | 4.0658 | 3.07628 | 2.84607 | 2.93315 | Run previously, might have to double check |
|  |  |  |  |  |  |

**Remarks:** 

*Conf (3a): cellvolume=0.3x0.3x0.265 in both SC weight determination and energy plug-in 

**Conf (3) and (4) and (5):  cellvolume=0.3x0.3x0.265 in SC weight determination and cellvolume=CellSize0xCellSize1x0.265 in energy plug-in

*** Until now the weights are determined with normal configuration, which means using CleanClusters and ScaleHotHadrons --> Bad! 