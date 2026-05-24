# EBSDシミュレーション (EBSD Simulation)

**EBSDシミュレータ** は、走査電子顕微鏡（SEM）で得られる電子線後方散乱回折（EBSD）パターン（菊池パターン）を、第一原理的にシミュレーションします。後方散乱電子（BSE）の方位・エネルギー・侵入深さの分布をモンテカルロ法で求め、結晶の動力学回折（ブロッホ波法）による **マスターパターン** を計算し、現在の結晶方位に対して検出器面へ投影します。

![EBSDシミュレータ](cap-ja-auto/FormEBSD.png)

ウィンドウは3列で構成されます。

- **左列** — シミュレーション条件。タブで **Geometry**（試料・検出器の幾何条件と3Dビュー）、**BSE Distribution**（後方散乱電子分布）、**Overlays**（菊池線などの補助図形）を切り替えます。
- **中央列** — 現在の結晶方位に対するEBSD（菊池）パターン。
- **右列** — 方位に依存しないマスターパターン（2D投影・3D球）。

---

## シミュレーションの流れ

**Build Master Pattern** を押すと、以下が順に実行されます。

1. **モンテカルロBSEシミュレーション** — 現在の結晶組成・密度・加速電圧・試料傾斜を使い、約250万本の電子を試料中で追跡します（弾性散乱: Mott/NIST 断面積、非弾性散乱: 誘電応答モデル）。後方散乱電子の「侵入深さ × 射出方位 × 射出エネルギー」の同時分布が得られます。
2. **レンジの自動決定** — 上記分布から、動力学計算に使うエネルギー範囲（入射エネルギーからエネルギー損失の約80パーセンタイルまで）と深さ範囲（侵入深さの約99パーセンタイルまで）が自動的に設定されます。
3. **マスターパターンの構築** — 各エネルギー・各深さについて動力学回折（ブロッホ波法）を解き、モンテカルロ分布で重み付けして全方向（球面）の後方散乱回折強度を積算します。結果は等面積（Rosca–Lambert）格子に格納されます。
4. **検出器面への投影と重み付け** — 現在の結晶方位に対して、検出器の各画素が見込む方向の強度をマスターパターンから引き、菊池パターンとして描画します。必要に応じてBSEの方位・エネルギー分布で重み付けします。

エネルギー範囲・深さ範囲などはステップ1・2で自動設定されますが、構築前に手動で調整することもできます。

---

## SEM・試料条件

![SEM・試料条件](cap-ja-auto/FormEBSD.tabControl1.tabPage1.groupBoxSampleCondition.png)

- **Energy** — 入射電子線の加速電圧（keV）。
- **Wavelength** — 電子線の波長（Å）。Energy と連動します。
- **Sample tilt** — 試料の傾斜角（通常70°）。EBSDでは試料を大きく傾けることで後方散乱電子の収量を高めます。

---

## 検出器ジオメトリ

![検出器ジオメトリ](cap-ja-auto/FormEBSD.tabControl1.tabPage1.groupBoxEBSDGeometry.png)

- **Detector tilt** — 検出器（蛍光板）の傾き。
- **Detector radius** — 検出器の半径（mm）。描画されるパターンの視野角を決めます。
- **Detector center** — 照射点を原点とした検出器中心の位置（Y, Z）（mm）。

幾何条件は **Geometry** タブの3Dビューで確認できます。

![3Dジオメトリ](cap-ja-auto/FormEBSD.tabControl1.tabPage1.panelGeometry.png)

灰色の板が試料、緑の円筒/円錐が検出器、紫の **+Z (=beam)** が入射電子線です。試料に固定された結晶の **a / b / c** 軸も表示されます。**Bird's-Eye View**・**Surface Normal**（表面法線方向）・**X Axis (Rotation Axis)**（試料回転軸）・**Z Axis (Beam Direction)**（電子線入射方向）のボタンで標準的な視点に切り替えられます。座標系の定義は [[Appendix A2. 検出器座標系|ja.Appendix A2. Detector Coordinate System]] を参照してください。

---

## 後方散乱電子（BSE）分布

![BSE分布](cap-ja-auto/FormEBSD.tabControl1.tabPage2.png)

**BSE Distribution** タブには、モンテカルロで求めた後方散乱電子の分布が表示されます。**Simulate** で再計算できます。

- **ステレオネット** — 後方散乱電子の角度分布（射出方向のヒストグラム）。中心が表面法線方向で、黄/橙の枠は検出器が見込む領域を示します。**Draw axes** で結晶軸を重ねられます。色スケール（Min/Max・分解能・カラー）を調整できます。
- **ΔE (keV)** — 後方散乱電子のエネルギー損失分布。
- **Depth (nm)** — 後方散乱電子の最終的な侵入（脱出）深さ分布。

これらの分布は [[電子飛程|ja.13. Electron trajectory]] と同じモンテカルロエンジンで計算され、マスターパターンの重み付けに使われます。

---

## マスターパターン

![マスターパターン](cap-ja-auto/FormEBSD.groupBoxMasterPattern.png)

マスターパターンは、方位に依存しない全方向の後方散乱回折強度です。**Build Master Pattern** で動力学理論により計算します。

- **2D表示**（左） — 半球の等面積投影。**Hemisphere** で投影する半球（+Z / −Z）を選びます。
- **3D表示**（右） — 強度をマッピングした球。マウスで回転でき、右上のインセットに結晶軸（a/b/c）が同期表示されます。**Axis Labels** / **Axis Arrows** で軸ラベル・軸矢印の表示を切り替え、**View Along** で指定したゾーン軸 [u v w] 方向から眺めます。
- **Min / Max・Polarity・Color** — 表示強度の範囲、ネガ/ポジ、カラースケール。
- **Energy / Depth** スライダー — 表示するエネルギー・深さスライスを選択します。
- いずれの図も **Copy** でクリップボードへコピーできます。

### 動力学計算のパラメータ

![動力学計算のパラメータ](cap-ja-auto/FormEBSD.groupBoxMasterPattern.groupBoxSimulationParameters.png)

- **Number of diffracted waves** — ブロッホ波計算に取り入れる回折波（ビーム）の本数。多いほど精密ですが計算時間が増えます。
- **Grid** — マスターパターン格子の分解能（既定256）。
- **Energy from … to … with step of …** — 積算するエネルギー範囲とステップ（keV）。モンテカルロ結果から自動設定されます。
- **Thickness from … to … with step of …** — 積算する深さ範囲とステップ（nm）。同じく自動設定されます。
- **Use non-local absorption model** — 非局所形式の吸収モデルを使う。
- **Include TDS background intensities** — 熱散漫散乱（TDS）由来のバックグラウンド強度を含める。

---

## EBSDパターン

![EBSDパターン](cap-ja-auto/FormEBSD.groupBoxEBSDPattern.png)

中央パネルに、現在の結晶方位に対するEBSD（菊池バンド）パターンが表示されます。

- **動力学EBSDパターンを表示（要マスターパターン構築）** — 構築済みのマスターパターンを検出器面へ投影します。
- **補助図形を表示** — 菊池線・指数などのオーバーレイ（下記）を重ねます。
- **出力パラメータ**
  - **後方散乱電子のエネルギー・方位分布を考慮して画像を合成** — チェックすると、単一スライスではなくBSE分布（エネルギー・深さ・方位）で重み付けして合成します。
  - **Energy / Depth** — 上記をオフにしたとき、表示するエネルギー・深さスライスを指定します。
  - **Brightness（Min/Max）・Polarity・Color** — 明るさの範囲、ネガ/ポジ、カラースケール。
- **コピー** — パターンをクリップボードにコピーします。

---

## オーバーレイ

![オーバーレイ](cap-ja-auto/FormEBSD.tabControl1.tabPage3.png)

**Overlays** タブで、パターンに重ねる補助図形を設定します。

- **Background color** — 背景色。
- **Detector outline** — 検出器の輪郭。**Show circle**（外周円）・**Show mesh**（格子）。
- **Show Kikuchi lines** — 菊池線を描画。**Line Width**（線幅）・**Color**（色）、**Apply structure factors to Kikuchi line intensity**（構造因子を菊池線の強度に反映）。
- **Show Kikuchi line indices** — 菊池線（バンド）の指数表示。
- **Show zone axis indices** — ゾーン軸の指数表示。
- **Kikuchi line criteria** — 描画する菊池線の選定基準。**Structure factor**（構造因子の大きい上位 N 本）または **1/d Cutoff**（1/d がしきい値以下）を選びます。
- **Text settings** — 指数ラベルの **Text Size**（文字サイズ）・**Color**（色）。

---

## 関連項目

- [[電子飛程|ja.13. Electron trajectory]] — 方位・エネルギー・深さの重み付けに用いるモンテカルロ電子飛程（BSE）シミュレーション。
- [[回折シミュレータ|ja.7. Diffraction simulator]] — 動力学（ブロッホ波法）電子回折。
- [[Appendix A2. 検出器座標系|ja.Appendix A2. Detector Coordinate System]] — 試料・検出器の座標系の定義。
