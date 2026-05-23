# HRTEM / STEMシミュレータ

**HRTEM simulation** は、選択した結晶と方位に対するTEM格子縞像をシミュレーションします。**Simulate image** ボタンで実行します。

![HRTEM/STEMシミュレータ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.png)

[HRTEM simulation](https://user-images.githubusercontent.com/44538886/224967658-41df6d2c-1247-4c45-84e8-210b8e5bb263.mp4)

---

## ファイルメニュー

![ファイルメニュー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.menuStrip1.fileToolStripMenuItem.png)

### ヘルプメニュー

![ヘルプメニュー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.menuStrip1.helpToolStripMenuItem.png)

---

## 画像モード / 試料特性

![画像モード](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.flowLayoutPanelModeSelection.groupBoxImageMode.png)

**HRTEM**、**Potential**、**STEM** モードから選択。

![試料特性](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.flowLayoutPanelModeSelection.groupBoxSampleProperty.png)

---

## 光学特性 (Optical property)

### TEM条件

![TEM条件](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxOpticalProperty.groupBoxTEMConditions.png)

- **Acc. Vol.**: 加速電圧。相対論補正波長が右に表示。
- **Defocus**: デフォーカス値。シェルツァーデフォーカスが下に表示。

### HRTEM固有パラメータ

![HRTEM固有パラメータ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxOpticalProperty.groupBoxHREMoption1.png)

Cs, Cc, beta, delta-E。レンズ関数（PCTF、空間・時間コヒーレンスエンベロープ）。対物絞り。

### STEM固有パラメータ

![STEM固有パラメータ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxOpticalProperty.groupBoxSTEMoption1.png)

---

## シミュレーション特性

### HRTEMシミュレーションオプション

![HRTEMオプション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.groupBoxHREMoption2.png)

- **Max Bloch waves**: 計算に使用するブロッホ波の最大数
- 部分コヒーレンスモデル: 準コヒーレント（高速）またはTCC（正確）
- Single / Serial モード

### STEMシミュレーションオプション

![STEMオプション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.groupBoxSTEMoption2.png)

### ポテンシャルオプション

![ポテンシャルオプション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.groupBoxPotentialOption.png)

### 画像特性

![画像特性](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.panelImageProperties.groupBoxImageProperty.png)

### 回折波

![回折波](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.panelImageProperties.groupBoxDiffractedWaves.png)

---

## シミュレーション実行

![シミュレーション実行](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.panelSimulationActions.png)

---

## 表示設定

### 調整

![調整](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxAdjust.png)

### 正規化

![正規化](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxNormalization.png)

### 表示オプション

![表示オプション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxDisplay.png)

ラベル（厚さ・デフォーカス）、スケールバー、単位格子グリッドの設定。

### STEM表示オプション

![STEM表示オプション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxSTEMoption3.png)

---

## STEMシミュレーション

[](https://user-images.githubusercontent.com/44538886/225196071-ff81d19f-ef3b-4238-a7aa-0804203b0f13.mp4)

| 検出器 | 範囲 | 主な寄与 |
|--------|------|---------|
| BF, ABF | 収束角内 | 弾性散乱 |
| LAADF, HAADF | 収束角外 | 非弾性散乱 (TDS) |

> **重要**: 非弾性散乱強度の計算には、原子の温度因子をゼロ以外に設定する必要があります。不明な場合は B = 0.5 Å² に設定してください。

[Dr. Probe GUI (v.1.10) と ReciPro (v.4.854) のSTEMシミュレーション比較](https://github.com/seto77/ReciPro/files/10976084/ComparisonSTEMsimulations.pdf)
![STEM comparison](https://user-images.githubusercontent.com/44538886/225209007-2c39080d-d402-4d39-8178-836bd5abee67.png)
