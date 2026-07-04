可以。下面這份是\*\*無網環境下，用 modem log / L1 / L3 / RRC trace 重建 Doppler analysis context 的總表\*\*。重點是：\*\*不要做 beam index → Doppler 的直覺 mapping；要做 ARFCN/Carrier/RS/Beam/TCI/QCL/measurement-time 的 context table。\*\*



\---



\# 0. 最小結論



你手邊只有：



\* ARFCN / EARFCN / NR-ARFCN

\* beam index / SSB index / CSI-RS index

\* RSRP / SINR / CFO / frequency offset 類 log

\* L1 / L3 / RRC / OTA message



仍然可以做 Doppler 分析，但流程必須是：



\[

\\text{ARFCN} \\rightarrow f\_{\\text{ref}} \\rightarrow \\text{normalized CFO/Doppler} \\rightarrow \\text{beam corrected Doppler track}

]



不要直接用：



\[

\\text{best beam at frame } t \\rightarrow \\text{該 beam 的 CFO}

]



否則 beam 切換時 offset 一定會跳。



\---



\# 1. NR-ARFCN → Frequency 離線總表



NR 的全域 frequency raster 可以直接從 NR-ARFCN 算出 RF reference frequency (F\_{\\text{REF}})。3GPP TS 38.104 定義 NR-ARFCN 範圍為 0 到 3279165，並用 (F\_{\\text{REF-Offs}})、(N\_{\\text{REF-Offs}})、(\\Delta F\_{\\text{Global}}) 換算 RF reference frequency。(\[ETSI]\[1])



\[

F\_{\\text{REF}} =

F\_{\\text{REF-Offs}}

\+

\\Delta F\_{\\text{Global}}

\\times

(N\_{\\text{REF}}-N\_{\\text{REF-Offs}})

]



注意：(\\Delta F\_{\\text{Global}}) 要用 MHz 表示。



|     NR-ARFCN 範圍 |             頻率範圍 | (\\Delta F\_{\\text{Global}}) | (F\_{\\text{REF-Offs}}) MHz | (N\_{\\text{REF-Offs}}) | 離線公式                         |

| --------------: | ---------------: | -------------------------: | ------------------------: | --------------------: | ---------------------------- |

|        0–599999 |       0–3000 MHz |                      5 kHz |                         0 |                     0 | (F=0+0.005(N-0))             |

|  600000–2016666 |   3000–24250 MHz |                     15 kHz |                      3000 |                600000 | (F=3000+0.015(N-600000))     |

| 2016667–3279165 | 24250–100000 MHz |                     60 kHz |                  24250.08 |               2016667 | (F=24250.08+0.06(N-2016667)) |



範例：



\[

N\_{\\text{REF}}=620000

]



\[

F=3000+0.015(620000-600000)=3300\\text{ MHz}

]



\---



\# 2. LTE EARFCN → Frequency 離線總表



如果 trace 是 LTE / EN-DC anchor，也可能看到 EARFCN。LTE 的 EARFCN 不是用 NR 全域公式，而是 band-specific offset。ETSI/3GPP TS 36.102 給的公式是：(\[ETSI]\[2])



\[

F\_{DL}=F\_{DL,low}+0.1(N\_{DL}-N\_{Offs-DL})

]



\[

F\_{UL}=F\_{UL,low}+0.1(N\_{UL}-N\_{Offs-UL})

]



常用 LTE band 快查表：



| LTE Band | Duplex | DL low MHz | DL EARFCN offset | DL EARFCN range | UL low MHz | UL offset | UL EARFCN range |

| -------: | ------ | ---------: | ---------------: | --------------: | ---------: | --------: | --------------: |

|       B1 | FDD    |       2110 |                0 |           0–599 |       1920 |     18000 |     18000–18599 |

|       B3 | FDD    |       1805 |             1200 |       1200–1949 |       1710 |     19200 |     19200–19949 |

|       B7 | FDD    |       2620 |             2750 |       2750–3449 |       2500 |     20750 |     20750–21449 |

|       B8 | FDD    |        925 |             3450 |       3450–3799 |        880 |     21450 |     21450–21799 |

|      B28 | FDD    |        758 |             9210 |       9210–9659 |        703 |     27210 |     27210–27659 |

|      B38 | TDD    |       2570 |            37750 |     37750–38249 |       同 DL |      同 DL |            同 DL |

|      B40 | TDD    |       2300 |            38650 |     38650–39649 |       同 DL |      同 DL |            同 DL |

|      B41 | TDD    |       2496 |            39650 |     39650–41589 |       同 DL |      同 DL |            同 DL |



\---



\# 3. Doppler 計算需要的主表：Carrier Context Table



這張表是第一優先。沒有這張，後面的 beam Doppler 都會不穩。



| 欄位                                   | 來源             | 說明                             | 是否必要 |

| ------------------------------------ | -------------- | ------------------------------ | ---- |

| `timestamp`                          | L1 / modem log | slot/frame/subframe/SFN        | 必要   |

| `rat`                                | L1/L3          | NR / LTE / EN-DC               | 必要   |

| `cell\_id / pci`                      | L1/L3          | 區分 serving / neighbor          | 必要   |

| `band`                               | RRC / log      | n78、n41、B3 等                   | 強烈建議 |

| `duplex`                             | band 推得        | TDD / FDD                      | 必要   |

| `dl\_arfcn`                           | RRC / L1       | DL carrier ARFCN               | 必要   |

| `ul\_arfcn`                           | RRC / L1       | FDD/SUL 時重要                    | 建議   |

| `ssb\_arfcn` / `absoluteFrequencySSB` | RRC            | SSB reference frequency        | 強烈建議 |

| `absoluteFrequencyPointA`            | RRC            | NR Point A，不一定是 carrier center | 建議   |

| `scs`                                | RRC            | 15/30/60/120 kHz               | 必要   |

| `bwp\_id`                             | RRC/L1         | active BWP                     | 建議   |

| `n\_size\_grid`                        | RRC            | carrier/BWP RB 數               | 建議   |

| `f\_ref\_mhz`                          | 由 ARFCN 算      | Doppler normalization 用        | 必要   |



如果只有 `absoluteFrequencyPointA`，可以近似還原 carrier/BWP center：



\[

F\_{\\text{center}}

\\approx

F\_{\\text{PointA}}

\+

(\\text{offsetToCarrier}+N\_{\\text{sizeGrid}}/2)

\\times 12 \\times SCS

]



單位注意：SCS 用 MHz，例如 30 kHz = 0.03 MHz。



\---



\# 4. Beam / RS Context Table



3GPP NR 裡真正有意義的不是「beam index 自己的頻率」，而是 SSB / CSI-RS / TRS / DMRS / PTRS 這些 reference signal 與 TCI/QCL context。38.214 裡的 L1-RSRP reporting 可以回報 SSBRI/CRI 與 L1-RSRP；L1-SINR reporting 也可以針對 SSB 或 NZP CSI-RS resources 計算。(\[ETSI]\[3]) (\[ETSI]\[3])



| 欄位                  | 來源         | 說明                                    |

| ------------------- | ---------- | ------------------------------------- |

| `beam\_index\_raw`    | L1 log     | vendor log 裡的 beam id，不一定等於 SSB index |

| `ssb\_index / SSBRI` | L1/RRC     | SSB beam/resource identity            |

| `cri`               | CSI report | CSI-RS resource indicator             |

| `rs\_type`           | RRC/L1     | SSB / CSI-RS / TRS / DMRS / PTRS      |

| `tci\_state\_id`      | RRC/DCI/L1 | DL/UL beam indication context         |

| `qcl\_source\_rs`     | RRC        | Doppler/delay/spatial property 來源     |

| `rx\_panel\_id`       | vendor log | UE antenna panel                      |

| `rx\_beam\_id`        | vendor log | UE Rx beam                            |

| `tx\_beam\_id`        | inferred   | gNB Tx beam；常不可直接得知                   |

| `l1\_rsrp`           | L1         | beam strength                         |

| `l1\_sinr`           | L1         | beam quality under interference       |

| `phase\_stability`   | L1 derived | Doppler tracking 更重要                  |

| `age\_ms`            | derived    | 量測是否過期                                |

| `validity`          | derived    | usable / stale / suspicious           |



\---



\# 5. Doppler Observation Table



這張表存「每個 observation」，不要直接當最終 Doppler。



| 欄位                    | 公式 / 來源                              | 說明                       |

| --------------------- | ------------------------------------ | ------------------------ |

| `timestamp`           | log                                  | 時間                       |

| `cell\_id`             | log                                  | cell                     |

| `rs\_context\_id`       | join                                 | SSB/CSI-RS/TRS context   |

| `beam\_context\_id`     | join                                 | beam table               |

| `f\_ref\_hz`            | ARFCN 換算                             | reference frequency      |

| `raw\_cfo\_hz`          | L1 log                               | raw CFO / freq offset    |

| `common\_cfo\_hz`       | estimated                            | oscillator/common offset |

| `residual\_doppler\_hz` | (raw-common)                         | 比較接近 Doppler             |

| `norm\_doppler\_ppm`    | (\\frac{residual}{f\_{ref}}\\times10^6) | 跨 carrier / beam 比較用     |

| `rsrp`                | log                                  | weighting feature        |

| `sinr`                | log                                  | weighting feature        |

| `confidence`          | derived                              | Doppler confidence       |

| `used\_for\_track`      | derived                              | 是否納入 final track         |



核心 normalization：



\[

d\_{\\text{ppm}}

==============



\\frac{f\_{\\text{offset,Hz}}}{f\_{\\text{ref,Hz}}}

\\times 10^6

]



速度反推：



\[

v

=



\\frac{|f\_D|c}{f\_c|\\cos\\theta|}

]



若不知道 (\\theta)，只能算 radial speed：



\[

v\_r

===



\\frac{f\_D c}{f\_c}

]



\---



\# 6. RSRP 最強 vs SINR 最好：總表



| 問題                      | 建議選擇                                  | 原因                               |

| ----------------------- | ------------------------------------- | -------------------------------- |

| beam discovery          | RSRP                                  | 找能量最強                            |

| scheduling / throughput | SINR / CQI                            | 干擾會影響 MCS/BLER                   |

| Doppler tracking        | phase-stable RS + QCL-consistent beam | Doppler 是相位變化率，不是單純功率            |

| 高鐵/高速移動                 | TRS / PTRS / DMRS 優先                  | 比 SSB beam ranking 更連續           |

| beam switch             | 不硬切                                   | 要 hysteresis / offset correction |



結論：\*\*Doppler 不應每 frame 取 RSRP max 或 SINR max。\*\*

應該建立一條 global Doppler state，beam 只提供 observation。



\---



\# 7. Beam 切換防跳動校正表



| 步驟 | 做法                                   |

| -- | ------------------------------------ |

| 1  | 把每個 beam 的 CFO 轉成 `norm\_doppler\_ppm` |

| 2  | 對每個 beam 建立短期 median / EMA           |

| 3  | 找 beam overlap window                |

| 4  | 估 beam-to-beam bias                  |

| 5  | 切 beam 時扣掉 bias                      |

| 6  | final Doppler 用 filter，不用瞬間替換        |



beam bias：



\[

b\_{i\\rightarrow ref}

====================



median(

d\_i(t)-d\_{ref}(t)

)

]



校正後：



\[

d\_i^{corr}(t)=d\_i(t)-b\_{i\\rightarrow ref}

]



final track：



\[

\\hat d(t)

=========



\\alpha \\hat d(t-1)

\+

(1-\\alpha)

\\sum\_i w\_i d\_i^{corr}(t)

]



權重：



\[

w\_i

===



f(

SINR,\\ RSRP,\\ phase\\ stability,\\ QCL\\ match,\\ age

)

]



實務上可以先用：



\[

w\_i

===



0.4\\cdot SINR\_{norm}

\+

0.2\\cdot RSRP\_{norm}

\+

0.3\\cdot Stability\_{norm}

\+

0.1\\cdot QCL\_{match}

]



\---



\# 8. 最後應建立的完整資料模型



\## Table A：`carrier\_context`



| key | rat | cell | band | duplex | arfcn | f\_ref\_mhz | scs | bwp | pointA | ssb\_arfcn |

| --- | --- | ---- | ---- | ------ | ----: | --------: | --: | --- | -----: | --------: |



\## Table B：`beam\_context`



| key | cell | raw\_beam | ssb\_index | cri | rs\_type | tci\_state | qcl\_source | rx\_panel |

| --- | ---- | -------: | --------: | --: | ------- | --------- | ---------- | -------- |



\## Table C：`doppler\_observation`



| time | carrier\_key | beam\_key | raw\_cfo\_hz | common\_cfo\_hz | residual\_hz | norm\_ppm | rsrp | sinr | confidence |

| ---- | ----------- | -------- | ---------: | ------------: | ----------: | -------: | ---: | ---: | ---------: |



\## Table D：`beam\_bias`



| cell | from\_beam | to\_ref\_beam | bias\_ppm | valid\_from | valid\_to | samples |

| ---- | --------- | ----------- | -------: | ---------- | -------- | ------: |



\## Table E：`doppler\_track`



| time | cell | ref\_freq\_mhz | final\_norm\_ppm | final\_doppler\_hz | radial\_speed\_mps | selected\_anchor | confidence |

| ---- | ---- | -----------: | -------------: | ---------------: | ---------------: | --------------- | ---------: |



\---



\# 9. 實作判斷準則



1\. \*\*ARFCN 先換 (f\_{\\text{ref}})\*\*。NR 用全域表；LTE 用 band offset。

2\. \*\*beam index 不代表頻率\*\*。同一 carrier 裡不同 beam 基本上共享 carrier frequency。

3\. \*\*不同 beam 的 CFO 差異，多半是 path angle / NLOS / phase tracking / estimator bias，不是 native frequency 不同。\*\*

4\. \*\*Doppler 曲線要用 normalized ppm 接起來\*\*，不要直接接 Hz。

5\. \*\*切 beam 時要做 bias correction\*\*，否則 RSRP/SINR 排名一變，Doppler offset 會跳。

6\. \*\*若有 QCL/TCI 資訊，優先相信 QCL-consistent tracking RS\*\*。38.214 裡 DM-RS/TCI/QCL 關係會涉及 Doppler shift、Doppler spread、average delay、delay spread、spatial RX parameters 等大尺度 channel properties。(\[ETSI]\[3])



最安全的離線 pipeline 是：



\[

\\text{Log}

\\rightarrow

\\text{Carrier Context}

\\rightarrow

\\text{Beam/RS Context}

\\rightarrow

\\text{Raw CFO}

\\rightarrow

\\text{Common CFO removal}

\\rightarrow

\\text{Normalized Doppler}

\\rightarrow

\\text{Beam bias correction}

\\rightarrow

\\text{Continuous Doppler track}

\\rightarrow

\\text{speed estimate}

]



\[1]: https://www.etsi.org/deliver/etsi\_ts/138100\_138199/138104/18.12.00\_60/ts\_138104v181200p.pdf "TS 138 104 - V18.12.0 - 5G; NR; Base Station (BS) radio transmission and reception  (3GPP TS 38.104 version 18.12.0 Release 18)"

\[2]: https://www.etsi.org/deliver/etsi\_ts/136100\_136199/136102/18.09.00\_60/ts\_136102v180900p.pdf?utm\_source=chatgpt.com "TS 136 102 - V18.9.0 - LTE"

\[3]: https://www.etsi.org/deliver/etsi\_ts/138200\_138299/138214/18.02.00\_60/ts\_138214v180200p.pdf "TS 138 214 - V18.2.0 - 5G; NR; Physical layer procedures for data  (3GPP TS 38.214 version 18.2.0 Release 18)"



