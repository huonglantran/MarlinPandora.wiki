**SC does not work well al small energies, mostly because at small energies the number of hits in HCAL is small**

Try to track down the effect of default energy corrections. 
Here are updated JER numbers when using:
- Standard calibration numbers (Timing cut = 100ns, No HCal cell truncation)
- Weights optimised with corrected cell sizes (CellSize0 x CellSize1 x CellThickness) and applied to SC energy correction in the same way
- Set of events contains one PFO, one clusters. Hits inside cluster include the isolated calo hits. 

| Configuration | 91 GeV | 200 GeV | 360 GeV | 500 GeV | Comments |
| --- | --- | --- | --- | --- | --- |
| **(0)** No plugin, no HCAL truncation | 4.14227 | 3.33292 | 3.12054 | 3.25568 |  |
| **(1)** CleanClusters, ScaleHotHadrons, **No** HCal cell truncation | 3.8675 | 3.18535 | 3.07789 | 3.22187 |  |
| **(2)** CleanClusters, ScaleHotHadrons, **With** HCal cell truncation *(Steve's numbers)* | 3.7867 *(3.76878)* | 2.96877 *(2.97645)* | 2.97832 *(2.87917)* | 3.05657 *(3.01961)* | **Ref. - best achieved.** Hcal cell truncation calib constants. |
| **(2a)** Only HCal cell truncation (NO CleanClusters, ScaleHotHadrons) | 4.06545 | 3.26938 | 3.18212 | 3.31492 | Same calib constant as for **(1)** |
| **(3)** Software compensation (for all clusters in reclustering) | 3.98574 | 3.04699 | 2.81573 | 2.88016 | Same calib constant as for **(1)** |
| **(4)** Software compensation for clusterE>10, cluster<10 using ScaleHotHadrons | 3.89989 | 3.00249 | 2.78644 | 2.88382 | Same calib constant as for **(1)** |
| **(5)** Software compensation for clusterE>10, cluster<10 using CleanClusters&ScaleHotHadrons | 3.87589 | 2.97186 | 2.78343 | 2.86628 | Same calib constant as for **(1)** |
| **(6)** Software compensation for HCal hits and CleanClusters for ECal hits | 3.73131 | 2.90024 | 2.76173 | 2.86211 | Same calib constant as for **(1)** |

