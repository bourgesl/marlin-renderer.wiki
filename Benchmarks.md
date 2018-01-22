[Latest Geoserver benchmarks: Geoserver 2.12 + Marlin 0.8.2]
(https://gmf-test.sig.cloud.camptocamp.net/ms_perfs/)

[Latest MapBench results: JDK 8 Marlin 0.7.2 vs 0.7.1 vs 0.7.0 (longer shared profile)](https://bourgesl.github.io/marlin-0.7.1/marlin-072.htm)

[Latest MapBench results: JDK 8 ductus vs OpenJDK8 pisces vs JDK 8 Marlin 0.5.6 (longer shared profile)](https://bourgesl.github.io/marlin-0.5.6/longer_shared/perf_summary.htm)

[Latest MapBench results: JDK 8 ductus vs JDK 8 Marlin 0.3 to 0.5.4 (default profile)](https://bourgesl.github.io/marlin-0.5.4/default/compareResults_ductus_marlin0.4.x.htm)

[Latest MapBench results: JDK 8 ductus vs JDK 8 Marlin 0.3 to 0.5.4 (shared profile)](https://bourgesl.github.io/marlin-0.5.4/shared/compareResults_shared_ductus_marlin0.4.x.htm)

[Latest MapBench results: JDK 8 ductus vs OpenJDK 8 Pisces vs OpenJDK 8 Marlin 0.3](https://bourgesl.github.io/marlin-0.3/compare/compareResults.htm)

[MapBench results for Marlin 0.3 options (CLQ, TL, Tile)](https://bourgesl.github.io/marlin-0.3/marlinOptions/compareMarlinOptions.htm)

FOSDEM 2016: Marlin vs Pisces vs Ductus benchmark results:
==========================================================

See my slides about [Marlin renderer, a successful fork and join the OpenJDK 9 project](https://bourgesl.github.io/fosdem-2016/slides/fosdem-2016-Marlin.pdf)

[Complete benchmark datasets](https://github.com/bourgesl/bourgesl.github.io/tree/master/fosdem-2016/data)

It uses 1T to 4T with the longer shared profile (10s per test + create only one image per test) using MapBench 0.4:
<img src="https://bourgesl.github.io/fosdem-2016/slides/fosdem-with-marlin.png"/>

*New MapDemo results (4T)*
<img src="https://bourgesl.github.io/fosdem-2016/slides/fosdem-demo-fps.png"/>


JDK 8 Ductus vs Marlin release 0.7.2 vs 0.7.1 and 0.7.0 (TL):
=============================================================

It uses the shared 1T profile (10s per test + create only one image per test) using MapBench 0.4:

*Performance summary*
<img src="https://bourgesl.github.io/marlin-0.7.1/marlin-0.7.2_htm_b0125d7a.png"/>

Details:
[Latest MapBench results: JDK 8 Marlin 0.7.2 vs 0.7.1 vs 0.7.0 (longer shared profile)](https://bourgesl.github.io/marlin-0.7.1/marlin-072.htm)


JDK 8 Ductus vs Pisces vs Marlin release 0.5.6 (TL):
====================================================

It uses the longer shared profile (10s per test + create only one image per test) using MapBench 0.4:

*Performance summary*
<img src="https://bourgesl.github.io/marlin-0.5.6/longer_shared/perf_summary_htm_5a26bbf0.png"/>

*Individual tests*
<img src="https://bourgesl.github.io/marlin-0.5.6/longer_shared/perf_summary_htm_dcc180d.png"/>


JDK 8 Ductus vs Marlin releases (CLQ):
=====================================

- default profile (create one image per iteration):

*Ductus vs Marlin 0.5.4*:
<img src="https://bourgesl.github.io/marlin-0.5.4/default/compareResults_ductus_marlin0.4.x_htm_4c71e6dc.png"/>

*Timings vs Marlin release*:
<img src="https://bourgesl.github.io/marlin-0.5.4/default/compareResults_ductus_marlin0.4.x_htm_1ecfd585.png"/>


- shared profile (create only one image per test):

*Ductus vs Marlin 0.5.4*:
<img src="https://bourgesl.github.io/marlin-0.5.4/shared/compareResults_shared_ductus_marlin0.4.x_htm_m7e5b123b.png"/>

*Timings vs Marlin release*:
<img src="https://bourgesl.github.io/marlin-0.5.4/shared/compareResults_shared_ductus_marlin0.4.x_htm_438dedd9.png"/>

*Marlin 0.5.4 vs Marlin 0.3*:
<img src="https://bourgesl.github.io/marlin-0.5.4/shared/compareResults_shared_ductus_marlin0.4.x_htm_12e8e337.png"/>


## **Marlin 0.5.4 is 17% to 25% faster than marlin 0.3 and is as fast as Oracle ductus !**


OpenJDK 8 Pisces vs Marlin 0.3 (CLQ):
=====================================

score small:
<table>
<tr><th>threads</th><th>ops</th><th>Tavg</th><th>Tmed</th><th>stdDev</th><th>rms</th><th>Med+Stddev</th><th>min</th><th>max</th></tr>
<tr><td>1</td><td>20</td><td>163,28%</td><td>163,16%</td><td>200,84%</td><td>163,15%</td><td>163,61%</td><td>162,12%</td><td>163,18%</td></tr>
<tr><td>2</td><td>40</td><td>162,93%</td><td>162,81%</td><td>226,31%</td><td>162,88%</td><td>164,11%</td><td>174,93%</td><td>164,67%</td></tr>
<tr><td>4</td><td>80</td><td>164,92%</td><td>165,17%</td><td>131,88%</td><td>164,61%</td><td>160,93%</td><td>162,63%</td><td>135,70%</td></tr>
</table>

score big:
<table>
<tr><th>threads</th><th>ops</th><th>Tavg</th><th>Tmed</th><th>stdDev</th><th>rms</th><th>Med+Stddev</th><th>min</th><th>max</th></tr>
<tr><td>1</td><td>20</td><td>327,59%</td><td>328,14%</td><td>2271,16%</td><td>328,15%</td><td>329,71%</td><td>325,38%</td><td>317,66%</td></tr>
<tr><td>2</td><td>40</td><td>372,77%</td><td>371,30%</td><td>1980,47%</td><td>372,06%</td><td>390,73%</td><td>348,08%</td><td>463,78%</td></tr>
<tr><td>4</td><td>80</td><td>391,64%</td><td>391,56%</td><td>1093,80%</td><td>392,10%</td><td>405,49%</td><td>379,69%</td><td>408,51%</td></tr>
</table>

<img src="https://bourgesl.github.io/marlin-0.3/compare/compareResults_htm_475d5760.jpg"/>


JDK 8 Ductus vs Marlin 0.3 (CLQ):
=====================================

score small:
<table>
<tr><th>threads</th><th>ops</th><th>Tavg</th><th>Tmed</th><th>stdDev</th><th>rms</th><th>Med+Stddev</th><th>min</th><th>max</th></tr>
<tr><td>1</td><td>20</td><td>96,28%</td><td>95,91%</td><td>373,40%</td><td>96,77%</td><td>99,21%</td><td>93,94%</td><td>168,33%</td></tr>
<tr><td>2</td><td>40</td><td>134,03%</td><td>133,29%</td><td>849,22%</td><td>134,87%</td><td>148,01%</td><td>118,85%</td><td>304,92%</td></tr>
<tr><td>4</td><td>80</td><td>186,95%</td><td>187,17%</td><td>203,95%</td><td>187,89%</td><td>189,31%</td><td>119,99%</td><td>204,58%</td></tr>
</table>

score big:
<table>
<tr><th>threads</th><th>ops</th><th>Tavg</th><th>Tmed</th><th>stdDev</th><th>rms</th><th>Med+Stddev</th><th>min</th><th>max</th></tr>
<tr><td>1</td><td>20</td><td>128,67%</td><td>128,96%</td><td>477,55%</td><td>128,97%</td><td>129,25%</td><td>128,56%</td><td>122,42%</td></tr>
<tr><td>2</td><td>40</td><td>164,76%</td><td>164,02%</td><td>688,18%</td><td>164,22%</td><td>170,35%</td><td>171,94%</td><td>193,23%</td></tr>
<tr><td>4</td><td>80</td><td>386,80%</td><td>386,87%</td><td>1702,14%</td><td>388,32%</td><td>412,97%</td><td>335,93%</td><td>420,85%</td></tr>
</table>

<img src="https://bourgesl.github.io/marlin-0.3/compare/compareResults_htm_124f6e78.jpg"/>
