# 回折シミュレータ (Crystal Diffraction)

**Crystal Diffraction** は、単結晶X線回折および電子線回折パターンをシミュレーションします。

![回折シミュレータ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.png)

[](https://user-images.githubusercontent.com/44538886/225580329-849f129b-a4c1-485f-9ae3-b64509b5b415.mp4)

---

## メインエリア

画面中央に回折パターンがシミュレーションされます。

### マウス操作

| 操作 | 動作 |
|------|------|
| 左ドラッグ | 回転 |
| 中ドラッグ | 平行移動 |
| 右ドラッグ | ズームイン |
| 右クリック | ズームアウト |
| 左ダブルクリック | 選択スポットの詳細情報表示 |

**マウス位置**: カーソル位置に対応する情報が表示されます。**More details** をチェックするとより詳細な情報を表示。

---

## ファイルメニュー

![ファイルメニュー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.menuStrip1.fileToolStripMenuItem.png)

| メニュー項目 | 説明 |
|-------------|------|
| Save / Save detector area | 表示画像/検出器領域画像を保存 |
| Copy / Copy detector area | 表示画像/検出器領域画像をコピー |

### プリセット

![プリセット](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.menuStrip1.presetToolStripMenuItem.png)

---

## ツールバー

![ツールバー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.toolStrip3.png)

| ボタン | 説明 |
|--------|------|
| Spots | 回折スポットの表示/非表示 |
| Kikuchi lines | 菊池線の表示/非表示 |
| Debye rings | デバイリングの表示/非表示 |
| Scale | スケール線の表示/非表示 |
| Index / d / Distance / Excit. Err / \|Fg\| | スポットラベルの選択 |

---

## モニター / 検出器ジオメトリ

### モニター

![モニター](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.groupBoxMonitor.png)

- **Resolution**: 1ピクセルのサイズ (mm)。表示スケールのパラメータであり、マウスズームで変化。
- **Size (W×H)**: 描画領域のピクセル数 (幅×高さ)。
- **中心をセット / 中心を固定**: パターン中心の設定・固定。
- **水平反転 / 垂直反転 / ネガティブ画像**: パターンの反転・白黒反転。
- **逆空間表示**: エワルド球と逆格子ベクトルを描画。

### その他

![その他](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.panelDetectorAndMisc.groupBoxMisc.png)

- **回転の感度**: マウスドラッグ時の回転量。
- **TEM ホルダーシミュレーション**: ホルダー連動シミュレーションウィンドウを開く（下記参照）。

### TEM ホルダーシミュレーション

回折図形をダブルティルト（または回転）の **TEMホルダー** と連動させるウィンドウを開きます。ホルダーの傾斜角を設定するとパターンと結晶方位が更新され、到達可能な方位をステレオネット上に表示できます（ver4.914 で追加）。

![TEMホルダーシミュレーション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulatorHolder.png)

### 検出器ジオメトリ

![検出器ジオメトリ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.panelDetectorAndMisc.groupBoxDetectorGeometry.png)

- **Camera length 2**: 試料から検出器までの距離 (mm)。
- **Detailed geometry**: 光学系設定ウィンドウを開く。

---

## タブメニュー

### 一般設定 (General)

![一般設定タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageGeneral.png)

スポット、ラベル、菊池線等の色を設定。

### 菊池線 (Kikuchi lines)

![菊池線タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageKikuchi.png)

ツールバーで菊池線が有効の場合にアクティブ。
- **Threshold**: この値以上の *d* 値を持つ菊池線を計算。

### デバイリング (Debye rings)

![デバイリングタブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageDebye.png)

デバイリングが有効の場合にアクティブ。

### スケール (Scale)

![スケールタブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageScale.png)

---

## スポット特性 (Spot property)

ツールバーで **Spots** が有効の場合にアクティブ。

### 波長

![波長](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelWaveLength.png)

### 入射ビーム

![入射ビームモード](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelBeamMode.png)

| モード | 説明 |
|--------|------|
| **Parallel** | 平行入射ビーム |
| **Precession** | 歳差電子回折 (PED)。自動的に動力学理論に設定 |
| **Convergence** | 収束ビーム (CBED)。自動的に動力学理論に設定、CBED設定ウィンドウが開く |

### 強度計算

![強度計算](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelIntensity.png)

| 方法 | 説明 |
|------|------|
| **Only excitation error** | エワルド球と逆格子点の幾何学的距離に基づく強度 |
| **Kinematical & excitation error** | 励起誤差に加え結晶構造因子を反映 |
| **Dynamical theory** | ブロッホ波法（電子線のみ） |

### 外観

![外観](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelAppearance.png)

### ブロッホ波パラメータ（動力学理論）

![ブロッホ波パラメータ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelBethe.png)

- **No. of Bloch waves**: 動力学計算に含めるブロッホ波の数
- **Thickness**: 試料の厚さ

### 歳差パラメータ

![歳差パラメータ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelPED.png)

- **Semi-angle**: 歳差の半角
- **Step**: サンプリングするビーム方向数

---

## 検出器ジオメトリ（詳細）

### 検出器ジオメトリ設定

![検出器ジオメトリ設定](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulatorGeometry.panelDetectorGeometry.png)

### 検出器領域と重畳画像

![検出器領域と重畳画像](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormDiffractionSimulatorGeometry.panelDetectorAreaAndOverlappedImage.png)

[[検出器座標系|ja.Appendix A2. Detector Coordinate System]] も参照。

---

## 回折スポット情報

ベーテの動力学理論で計算されたスポットの詳細情報。記号の意味は模式図で確認できます。
