# Structure Viewer（結晶構造ビューア）

**Structure Viewer** は、選択した結晶をOpenGLを使って3次元的に描画します。

[](https://user-images.githubusercontent.com/44538886/225242717-879da50c-0e84-487f-aace-eb6ed835dcc4.mp4)

---

## メインエリア

画面上部に結晶構造が描画されます。左上に光源の方向、左下に結晶軸の方向、右側に原子の凡例が表示されます。

### マウス操作

| 操作 | 動作 |
|------|------|
| 左ドラッグ | 回転 |
| 中ドラッグ | 平行移動 |
| 右ドラッグ / ホイール | ズーム |
| 左ダブルクリック | 原子の選択/解除 |
| 右クリック | コンテキストメニュー |
| Ctrl + 右ダブルクリック | 透視投影/正射投影の切替 |
| Ctrl + 右ドラッグ | 透視の度合いを調整 |

---

## メニューバー

![メニューバー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.menuStrip1.png)

### ファイルメニュー

![ファイルメニュー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.menuStrip1.saveImageToolStripMenuItem.png)

| メニュー項目 | 説明 |
|-------------|------|
| 画像を保存 | 描画画像をファイルに保存 |
| メイン画像をクリップボードにコピー | 画像をコピー（Ctrl+Shift+C でも可） |
| ムービーを保存 | 回転アニメーションをMP4で保存（回転速度・時間・方向を設定） |
| ショートカットヒント | キーボードショートカットを表示 |

### ツールメニュー

![ツールメニュー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.menuStrip1.toolToolStripMenuItem.png)

---

## タブメニュー

### 描画範囲 (Bounds)

![Bounds タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageBounds.png)

結晶の描画範囲を指定します。2つのモードがあります。

**単位格子で定義 (Bounds defined by cell)**
- a, b, c軸の単位格子を単位とした描画範囲
- **Center**: 中心の分率座標
- **Range**: 各軸の上限/下限
- よく使う値のプリセットボタンあり

**結晶面で定義 (Bounds defined by crystal planes)**
- 結晶面で描画領域を定義
- 面が閉じた領域を形成しない場合は自動的に1単位格子に設定

### 原子 (Atoms)

![Atoms タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageAtom.png)

原子の座標と外観を設定します。

- **原子リスト**: 追加・置換・削除。チェックボックスで一時的に非表示
- **元素と位置**: ラベル、元素、分率座標 (X, Y, Z)、占有率
- **Origin shift**: プリセットまたはカスタム値で原子位置をシフト
- **外観**: 半径、色、マテリアル（テクスチャ）の設定
- **同じ元素に適用**: 同じ元素のすべての原子に外観設定を適用

> **重要**: 変更を永続保存するには、メインウィンドウの**Add**または**Replace**を押してください。

### 結合と多面体 (Bonds & Polyhedra)

![Bonds タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageBond.png)

結合と配位多面体を定義します。

### 単位格子 (Unit cell)

![Unit Cell タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageUnitCell.png)

- **Translation**: 空間群のデフォルト原点からの移動量
- **格子面の表示**: 6つの格子面の描画
- **辺の表示**: 格子の辺を描画

### 格子面 (Lattice plane)

![Lattice Plane タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageLatticePlane.png)

ミラー指数で指定した格子面を描画します。

### 配位情報 (Coordinate information)

![Coordinate Information タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageCoordinateInformation.png)

原子の配位情報を表示します。

### Information

![Information タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageInformation.png)

### 投影法 (Projection)

![Projection タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageProjection.png)

正射投影または透視投影。奥行きフェードアウト、描画品質、透明度モードの設定。

### その他 (Misc.)

![Misc タブ](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.splitContainer1.tabControl.tabPageMisc.png)

- **アクセサリパネル**: サイズ設定。「元素でグループ化」で凡例表示を切替
- **ラベル**: 原子ラベルのフォントサイズと色

### 対称要素 (Symmetry Elements)

**対称要素**タブは、空間群の対称操作を3Dモデル上に直接描画します（ツールバーの **対称要素** ボタンで表示/非表示を切替）。要素の種類ごとに個別に表示できます。

- **回転軸** と **らせん軸**
- **鏡面** と **映進面**
- **反転中心** と **回反軸**

各種類について、記号サイズ・線幅・色を調整できます。

---

## ツールバー

![ツールバー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormStructureViewer.toolStrip1.png)

| ボタン | 説明 |
|--------|------|
| Crystal Axes | 結晶軸の方向を表示（サイズは格子定数を反映） |
| 光源 | ドラッグで光源方向を変更 |
| 凡例 | 原子の凡例を表示（ラベルまたは元素名） |
| Like Vesta | Vestaソフトウェア風の原子色・サイズ・結合設定に変更 |
| 角度をリセット | 初期方位に戻す |
| 原子 / ラベル | 原子オブジェクト／原子ラベルの表示切替 |
| 単位胞 | 単位格子の辺の表示切替 |
| 対称要素 | 対称要素オーバーレイの表示切替（上記参照） |

> ウィンドウ右上の **Size (W×H)** ボックスで、画像の保存・コピー時のピクセルサイズを指定します。
