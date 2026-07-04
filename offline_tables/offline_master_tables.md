# 離線 Doppler 分析總表

## 1. 場景與假設

本資料模型針對以下場景設計：

- modem log recorded on HST high speed train in China
- TDD 為主，DL/UL 使用相同或近似相同 carrier frequency
- train 在固定軌跡上高速移動，短時間內速度近似固定
- log 來源可能包含 L1、L3、RRC、OTA、vendor modem trace
- 常見欄位包含 ARFCN/EARFCN/NR-ARFCN、beam index、SSB index、CSI-RS index、RSRP、SINR、CFO/frequency offset

最重要的邊界條件：同一 carrier/BWP 內不同 SSB/CSI-RS beam 通常不是「原生頻率不同」。不同 beam 的 CFO 差異多半來自 path angle、NLOS、phase tracking、estimator bias、QCL/TCI context 或量測時間差。離線分析不能把 raw beam index 當成 native Doppler source。

## 2. 離線 Pipeline

```text
raw modem log
-> carrier_context
-> rs_resource_context
-> beam_context
-> measurement_observation
-> cfo_observation
-> common_cfo_estimate
-> doppler_observation
-> beam_bias
-> doppler_track
-> speed / geometry estimate
```

建議的主 join key：

| layer | primary key | joins |
| --- | --- | --- |
| carrier | `carrier_key` | all downstream tables |
| RS resource | `rs_context_key` | `carrier_key` |
| beam | `beam_key` | `carrier_key`, `rs_context_key` |
| measurement | `measurement_key` | `carrier_key`, `rs_context_key`, `beam_key` |
| CFO | `cfo_obs_key` | `carrier_key`, `rs_context_key`, `beam_key` |
| residual Doppler | `doppler_obs_key` | `cfo_obs_key`, `common_cfo_key` |
| final track | `track_key` | `carrier_key`, `trajectory_key` |

## 3. 頻率換算

NR-ARFCN 使用全域 raster：

```text
F_REF_MHz = F_REF_Offs_MHz + DeltaF_Global_MHz * (N_REF - N_REF_Offs)
```

lookup 檔：`nr_arfcn_global_raster.csv`

LTE EARFCN 使用 band-specific offset：

```text
F_MHz = F_low_MHz + 0.1 * (EARFCN - N_Offs)
```

lookup 檔：`lte_earfcn_band_lookup.csv`

中國高鐵 TDD 常見 band 快查：

```text
china_tdd_band_reference.csv
```

注意：operator allocation 可能比 3GPP band 範圍更窄。離線分析應以 RRC/log 裡的 ARFCN、band、SCS、BWP 為真實來源。

## 4. CFO 到 Doppler

實際 modem 量到的 raw CFO 通常是 total frequency offset：

```text
raw_cfo_hz = doppler_hz + oscillator_common_hz + residual_cfo_hz + phase_noise_hz + estimator_error
```

所以 `raw_cfo_hz` 不能直接當作 train speed Doppler。建議先估 common CFO：

```text
residual_doppler_hz = raw_cfo_hz - common_cfo_hz
norm_doppler_ppm = residual_doppler_hz / f_ref_hz * 1e6
```

TDD UL 預補償在理想同一路徑下可用反向值：

```text
ul_precomp_hz ~= -doppler_dl_hz
```

但這只適用於 Doppler component，不適用於混有 oscillator error 的 raw CFO。

## 5. RSRP、SINR 與 Doppler Tracking

不要每 frame 硬切成 RSRP max 或 SINR max beam 後直接取其 CFO。這會讓 Doppler offset 在 beam ranking 改變時上下跳。

| 目的 | 建議指標 |
| --- | --- |
| cell search / rough beam discovery | SS-RSRP / CSI-RSRP |
| scheduling / link adaptation | SINR / CQI / BLER prediction |
| Doppler tracking | phase stability、LOS probability、QCL match、TRS/CSI-RS/DMRS/PTRS quality |
| beam switch stability | filtered RSRP/SINR + hysteresis + beam bias correction |

建議的 observation 權重：

```text
weight = g(SINR, RSRP, phase_stability, QCL_match, LOS_probability, age)
```

預設 policy 放在 `selection_weight_policy.csv`。它不是標準規定，而是離線分析起點；實際權重應依 vendor log 欄位品質調整。

## 6. Beam Bias Correction

在 beam overlap window 內估計 beam-to-reference bias：

```text
bias_ppm_i_to_ref = median(norm_ppm_i(t) - norm_ppm_ref(t))
corrected_ppm_i(t) = norm_ppm_i(t) - bias_ppm_i_to_ref
```

final Doppler track 不應由新 beam observation 覆蓋，而應由 filter 更新：

```text
track_ppm(t) = alpha * track_ppm(t-1) + (1 - alpha) * weighted_corrected_ppm(t)
```

若使用 Kalman / alpha-beta filter，state 至少建議包含：

```text
[doppler_hz, doppler_slope_hz_per_s, common_cfo_hz, common_cfo_slope_hz_per_s]
```

## 7. 固定軌跡速度估測

若已知軌道最近點與基站距離 `d`，車速 `v`，carrier frequency `f_c`：

```text
x(t) = v * t
r(t) = sqrt(x(t)^2 + d^2)
v_r(t) = -v * x(t) / sqrt(x(t)^2 + d^2)
f_D(t) = f_c / c * v_r(t)
```

最近點 `t=0` 附近：

```text
df_D/dt at t=0 = -v^2 * f_c / (c * d)
v = sqrt(abs(df_D/dt) * c * d / f_c)
```

若只知道遠處最大 Doppler：

```text
v = abs(f_D_max) * c / f_c
```

若不知道幾何角度，只能先估 radial speed：

```text
v_radial = f_D * c / f_c
```

幾何 context 放在 `trajectory_context.csv`。

## 8. 表格填寫順序

1. 從 RRC/L3 解析 `carrier_context.csv`。
2. 從 RRC/DCI/L1 解析 `rs_resource_context.csv`，保留 TCI/QCL validity interval。
3. 從 vendor L1 log 建立 `beam_context.csv`，不要假設 raw beam id 等於 SSB index。
4. 寫入 RSRP/SINR 到 `measurement_observation.csv`。
5. 寫入 raw CFO/frequency offset 到 `cfo_observation.csv`。
6. 用 serving/TRS/DMRS/PTRS 或 robust window 估 `common_cfo_estimate.csv`。
7. 產生 `doppler_observation.csv`，把 residual Hz normalize 成 ppm。
8. 在 overlap window 建 `beam_bias.csv`。
9. 融合 observation，輸出 `doppler_track.csv`。
10. 用 `handover_beam_switch.csv` 審計 HO/beam switch 前後是否有非物理跳變。

## 9. 最低可用資料

若 log 很少，最低限度仍需要：

- `timestamp`
- `rat`
- `cell_id` 或 `pci`
- `dl_arfcn` 或 `ssb_arfcn`
- `scs_khz`
- `raw_cfo_hz` 或 equivalent frequency offset
- `rsrp_dbm` 或 `sinr_db`
- 可追溯的 `raw_beam_index` / `ssb_index` / `cri` 其中至少一種

若沒有 TCI/QCL，仍可做 Doppler track，但 confidence 必須降低，且 beam switch 後要更依賴 overlap/bias correction。

