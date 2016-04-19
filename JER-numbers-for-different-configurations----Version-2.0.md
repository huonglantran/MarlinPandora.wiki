Here are updated JER numbers when using:
- Standard calibration numbers (Timing cut = 100ns, No HCal cell truncation)
- Weights optimised with corrected cell sizes (CellSize0 x CellSize1 x CellThickness) and applied to SC energy correction in the same way
- Set of events contains one PFO, one clusters. Hits inside cluster include the isolated calo hits. 

| Configuration | 91 GeV | 200 GeV | 360 GeV | 500 GeV | Comments |
| --- | --- | --- | --- | --- | --- |
| **(0)** No plugin, no HCAL truncation | 4.14227 | 3.33292 | 3.12054 | 3.25568 |  |
| **(1)** CleanClusters, ScaleHotHadrons, **No** HCal cell truncation | 3.8675 | 3.18535 | 3.07789 | 3.22187 |  |
| **(2)** CleanClusters, ScaleHotHadrons, **With** HCal cell truncation *(Steve's numbers)* | 3.7867 *(3.76878)* | 2.96877 *(2.97645)* | 2.97832 *(2.87917)* | 3.05657 *(3.01961)* | **Ref. - best achieved.** Hcal cell truncation calib constants. |
| **(2a)** Only HCal cell truncation (NO CleanClusters, ScaleHotHadrons) | 3.7867 | 3.26938 | 3.18212 | 3.31492
  | Same calib constant as for **(1)** |
| **(3)** Software compensation (for all clusters in reclustering) | 3.98574 | 3.04699 | 2.81573 | 2.88016 | Same calib constant as for **(1)** |
| **(4)** Software compensation Software compensation (only for charged cluster inreclustering, neutral PFOs at the end) | 3.97181 | 3.04848 | 2.83115 | 2.90766 | Same calib constant as for **(1)** |
| **(5)** Software compensation (for all clusters in reclustering, **with clusterE>10GeV**) | 4.05536 | 3.08737 | 2.82107 | 2.91861 | Same calib constant as for **(1)** |
| **(6)** Software compensation (for all clusters in reclustering, **with clusterE>3GeV**) | 3.97462 | 3.04102 | 2.8124 | 2.88104 | Same calib constant as for **(1)** |
