# Spot ID v2

**Spot ID v2** は [[Spot ID|ja.10. Spot ID]] の強化版で、スポット検出、フィッティングアルゴリズム、指数付けエンジンが改善されています。

![Spot ID v2](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormSpotIDV2.png)

---

## ファイルメニュー

![ファイルメニュー](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormSpotIDV2.menuStrip.fileToolStripMenuItem.png)

---

## スポット検出と操作

![スポットコントロール](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormSpotIDV2.splitContainer1.groupBoxSpot.png)

- **Find spots（スポット検出）**: 局所最大値とバックグラウンド除去を用いた自動スポット検出。
- **Donut filter（ドーナツフィルタ）**: ドーナツ型フィルタを適用してリング状の回折特徴を強調。
- **Delete spot / Clear spots**: 個別またはすべての検出スポットを削除。
- **Reset range for all spots**: すべてのスポットのフィッティング範囲をデフォルトにリセット。
- **Copy to clipboard**: スポット位置と強度をクリップボードにコピー。

---

## 指数付けパネル

![指数付け](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormSpotIDV2.splitContainer1.groupBoxIndex.png)

- **Crystal selection（結晶選択）**: 指数付けの候補として結晶リストのどの結晶を使用するか選択。
- **Search（検索）**: 指数付けアルゴリズムを実行して最適な結晶と晶帯軸を検索。
- **Tolerance（許容誤差）**: 面間隔と角度の許容偏差を設定。
- **Results（結果）**: 最良の一致が結晶名、晶帯軸 [uvw]、各スポットの指数 (hkl) と共に表示。

---

## 光学系パネル

![光学系](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormSpotIDV2.splitContainer1.panel1.groupBoxOptics.png)

---

## v1からの改善点

- スポット検出でのノイズ処理の改善。
- 複数のプロファイル形状に対応した、より堅牢なフィッティングアルゴリズム。
- 最適化された検索アルゴリズムによる高速な指数付け。
- 重なり合うスポットやサテライト反射のサポート。
