# 組み込み関数一覧

ReciProマクロで使用可能な組み込みクラスと関数の一覧です。

---

## File クラス

ファイルの読み書きを行います。

| 関数 | 説明 |
|------|------|
| `File.GetDirectoryPath()` | フォルダ選択ダイアログを表示し、選択されたフォルダのパスを返す |
| `File.GetFileName()` | ファイル選択ダイアログを表示し、選択されたファイルのパスを返す |
| `File.GetFileNames()` | 複数ファイル選択ダイアログを表示し、選択されたファイルパスのリストを返す |
| `File.ReadCrystalList()` | 結晶リストファイル (*.xml) を読み込み |
| `File.ReadCrystal()` | CIF/AMC形式の結晶ファイルを読み込み |
| `File.ExportAsCIF()` | 現在選択中の結晶をCIF形式で保存 |
| `File.SaveText()` | テキストデータをファイルに保存 |

---

## Crystal クラス

現在選択中の結晶のプロパティを取得します。

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `Crystal.Name` | string | 結晶名 |
| `Crystal.ChemicalFormula` | string | 化学式 |
| `Crystal.Density` | double | 密度 (g/cm³) |

---

## CrystalList クラス

結晶リストの管理を行います。

| 関数/プロパティ | 説明 |
|----------------|------|
| `CrystalList.SelectedIndex` | 選択中の結晶のインデックス（取得/設定） |
| `CrystalList.Add()` | 現在の結晶をリスト末尾に追加 |
| `CrystalList.Replace()` | 選択中の結晶を現在の結晶で置換 |
| `CrystalList.Delete()` | 選択中の結晶を削除 |
| `CrystalList.ClearAll()` | すべての結晶を削除 |
| `CrystalList.MoveUp()` | 選択中の結晶を上に移動 |
| `CrystalList.MoveDown()` | 選択中の結晶を下に移動 |

---

## Direction クラス

結晶方位の設定・回転を行います。角度の単位に注意してください（ラジアン版とデグリー版があります）。

| 関数 | 説明 |
|------|------|
| `Direction.Euler(phi, theta, psi)` | オイラー角で方位を設定（ラジアン） |
| `Direction.EulerInDegree(phi, theta, psi)` | オイラー角で方位を設定（度） |
| `Direction.EulerInDeg(phi, theta, psi)` | `EulerInDegree` の別名 |
| `Direction.Rotate(axis_x, axis_y, axis_z, angle)` | 任意軸周りに回転（ラジアン） |
| `Direction.RotateInDeg(axis_x, axis_y, axis_z, angle)` | 任意軸周りに回転（度） |
| `Direction.RotateAroundAxis(u, v, w, angle)` | 晶帯軸 [uvw] 周りに回転（ラジアン） |
| `Direction.RotateAroundAxisInDeg(u, v, w, angle)` | 晶帯軸 [uvw] 周りに回転（度） |
| `Direction.RotateAroundPlane(h, k, l, angle)` | 結晶面 (hkl) 法線周りに回転（ラジアン） |
| `Direction.RotateAroundPlaneInDeg(h, k, l, angle)` | 結晶面 (hkl) 法線周りに回転（度） |
| `Direction.ProjectAlongPlane(h, k, l)` | 結晶面 (hkl) の法線をスクリーン垂直方向に設定 |
| `Direction.ProjectAlongAxis(u, v, w)` | 晶帯軸 [uvw] をスクリーン垂直方向に設定 |

---

## DifSim クラス

回折シミュレータを操作します。

### ウィンドウ制御

| 関数 | 説明 |
|------|------|
| `DifSim.Open()` | 回折シミュレータウィンドウを開く |
| `DifSim.Close()` | 回折シミュレータウィンドウを閉じる |

### 波源の設定

| 関数 | 説明 |
|------|------|
| `DifSim.Source_Xray()` | X線源に設定 |
| `DifSim.Source_Electron()` | 電子線源に設定 |
| `DifSim.Source_Neutron()` | 中性子線源に設定 |

### プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `DifSim.Energy` | double | エネルギー (keV) |
| `DifSim.Wavelength` | double | 波長 (Å) |
| `DifSim.Thickness` | double | 試料厚さ (nm) |
| `DifSim.NumberOfDiffractedWaves` | int | ブロッホ波の数 |
| `DifSim.CameraLength2` | double | カメラ長 (mm) |
| `DifSim.SkipRendering` | bool | 描画のスキップ（バッチ処理で高速化） |

### 入射ビームモード

| 関数 | 説明 |
|------|------|
| `DifSim.Beam_Parallel()` | 平行ビーム |
| `DifSim.Beam_PrecessionXray()` | X線歳差 |
| `DifSim.Beam_PrecessionElectron()` | 電子線歳差 (PED) |
| `DifSim.Beam_Convergence()` | 収束ビーム (CBED) |

### 計算モード

| 関数 | 説明 |
|------|------|
| `DifSim.Calc_Excitation()` | 励起誤差のみ |
| `DifSim.Calc_Kinematical()` | 運動学的理論 |
| `DifSim.Calc_Dynamical()` | 動力学的理論 |

### 画像設定

| プロパティ/関数 | 説明 |
|----------------|------|
| `DifSim.ImageResolutionInMM` | 解像度 (mm/pixel) |
| `DifSim.ImageResolutionInNMinv` | 解像度 (nm⁻¹/pixel) |
| `DifSim.ImageWidth` / `ImageHeight` | 画像サイズ (pixel) |
| `DifSim.ImageSize(w, h)` | 画像サイズを設定 |

### 検出器パラメータ

| プロパティ | 説明 |
|-----------|------|
| `DifSim.Tau` / `TauInDeg` | 検出器傾斜角 τ（ラジアン/度） |
| `DifSim.Phi` / `PhiInDeg` | 検出器回転軸方向 φ（ラジアン/度） |
| `DifSim.Foot(x, y)` | Foot位置のピクセル座標 |

### 出力

| 関数 | 説明 |
|------|------|
| `DifSim.SaveAsPng()` | 現在の回折パターンをPNGファイルとして保存 |
| `DifSim.SpotInfo()` | スポット情報をCSV形式で取得 |

---

## HRTEM クラス

HRTEMシミュレーションを操作します。

| プロパティ/関数 | 説明 |
|----------------|------|
| `HRTEM.AccVol` | 加速電圧 (kV) |
| `HRTEM.NumberOfDiffractedWaves` | ブロッホ波の数 |
| `HRTEM.ImageWidth` / `ImageHeight` | 画像サイズ (pixel) |
| `HRTEM.ImageResolution` | 解像度 (pm/pixel) |
| `HRTEM.Beta` | 照射半角 (mrad) |
| `HRTEM.ApertureSemiangle` | 対物絞り (mrad) |
| `HRTEM.ApertureShiftX` / `ApertureShiftY` | 絞りシフト (mrad) |
| `HRTEM.OpenAperture` | 絞りの開放 |
| `HRTEM.Mode_LinearImage()` | 準コヒーレントモデル |
| `HRTEM.Mode_TCC()` | TCCモデル |

---

## STEM クラス

STEMシミュレーションを操作します。

| プロパティ/関数 | 説明 |
|----------------|------|
| `STEM.AccVol` | 加速電圧 (kV) |
| `STEM.NumberOfDiffractedWaves` | ブロッホ波の数 |
| `STEM.ImageWidth` / `ImageHeight` | 画像サイズ (pixel) |
| `STEM.ImageResolution` | 解像度 (pm/pixel) |
| `STEM.ConvergenceAngle` | 収束角 (mrad) |
| `STEM.DetectorInnerAngle` / `DetectorOuterAngle` | 検出器角度範囲 (mrad) |
| `STEM.EffectiveSourceSize` | 有効光源サイズ (pm) |
| `STEM.AngularResolution` | 角度分解能 (mrad) |
| `STEM.SliceThickness` | スライス厚さ (nm) |
| `STEM.DisplayBoth()` | 弾性+TDS表示 |
| `STEM.DisplayElastic()` | 弾性のみ表示 |
| `STEM.DisplayTDS()` | TDSのみ表示 |

---

## グローバル関数

| 関数 | 説明 |
|------|------|
| `Sleep(ms)` | 指定ミリ秒だけ待機 |

---

## 関連項目

- [[マクロ|ja.20. Macro]]
- [[マクロの使用例|ja.20.2. Examples]]
