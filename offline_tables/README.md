# Offline Doppler Master Tables

本目錄依照 `request.md` 與 `material.md` 產生，用於中國高鐵 HST 場景的離線 modem log 分析。假設背景是 TDD、固定軌跡、近似固定速度，但表格設計仍保留 cell/beam/RS 切換與 handover 追蹤能力。

核心原則：

- 不直接做 `beam index -> Doppler` 的直覺對照。
- 先建立 `carrier / RS / beam / TCI / QCL / measurement time` context。
- raw CFO 先扣除 common CFO，再 normalize 到 carrier frequency。
- beam 只提供 observation；最後維護一條連續的 Doppler track。

## Files

| file | purpose |
| --- | --- |
| `offline_master_tables.md` | 離線總表說明、join 關係、公式與使用準則 |
| `schema_manifest.csv` | 所有表格的 grain、primary key 與用途 |
| `nr_arfcn_global_raster.csv` | NR-ARFCN 到 RF reference frequency 的全域換算表 |
| `lte_earfcn_band_lookup.csv` | LTE EARFCN band-specific 換算表 |
| `china_tdd_band_reference.csv` | 中國高鐵/商用網常見 TDD band 快查表 |
| `carrier_context.csv` | carrier/BWP/頻率基準主表 schema |
| `rs_resource_context.csv` | SSB/CSI-RS/TRS/DMRS/PTRS 與 TCI/QCL 主表 schema |
| `beam_context.csv` | vendor raw beam、UE panel、RS mapping 主表 schema |
| `measurement_observation.csv` | RSRP/SINR/phase stability 等量測 observation schema |
| `cfo_observation.csv` | raw CFO/frequency offset observation schema |
| `common_cfo_estimate.csv` | common CFO / oscillator component 估測 schema |
| `doppler_observation.csv` | residual Doppler 與 normalized ppm observation schema |
| `beam_bias.csv` | beam-to-reference bias 校正 schema |
| `doppler_track.csv` | 最終連續 Doppler track 與速度估測 schema |
| `trajectory_context.csv` | 固定軌跡、最近點、基站距離等幾何 context schema |
| `handover_beam_switch.csv` | HO / beam switch 事件審計 schema |
| `selection_weight_policy.csv` | RSRP/SINR/QCL/stability weighting policy |
| `validation_rules.csv` | 離線 pipeline 必跑的資料檢查規則 |

CSV schema 檔多數只有 header，目的是作為 parser 輸出格式。lookup/config 類檔案已包含可直接使用的列。

