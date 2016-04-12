| Configuration | 91 GeV | 200 GeV | 360 GeV | 500 GeV | Comments |
| --- | --- | --- | --- | --- | --- |
| **(0)** No plugin, no HCAL truncation | 4.14227 | 3.33292 | 3.12054 | 3.25568 |  |
| **(1)** CleanClusters, ScaleHotHadrons, **No** HCal cell truncation | 3.8675 | 3.18535 | 3.07789 | 3.22187 |  |
| **(2)** CleanClusters, ScaleHotHadrons, **With** HCal cell truncation (Steve's numbers) | 3.7867 (3.76878) | 2.96877 (2.97645) | 2.97832 (2.87917) | 3.05657 (3.01961) | **Ref. - best achieved.** Hcal cell truncation calib constants. |
| **(3)** Software compensation (only for charged cluster in reclustering) | 4.14056 | 3.25208 | 3.02554 | 3.11682 | Same calib constant as for **(1)** (to be checked)|
| **(4)** Software compensation (for all clusters in reclustering) | 4.054 | 3.21115 | 3.06533 | 3.09738 | Same calib constant as for **(1)** (to be checked) |
| **(5)** Software compensation (only for charged cluster inreclustering, neutral PFOs at the end) | | | | |  |
| **(6)** Software compensation (only for charged cluster **with energy>10 GeV** in reclustering, neutral PFOs at the end) | 4.0658 | 3.07628 | 2.84607 | 2.93315 | Run previously, might have to double check |
|  |  |  |  |  |  |