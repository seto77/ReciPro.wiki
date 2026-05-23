# 電子軌道 (Electron Trajectory)

**電子飛程シミュレータ** は、試料内部の電子の軌跡を **モンテカルロ法** で計算します。入射電子は弾性・非弾性散乱を受け、後方散乱電子の分布（方向・エネルギー・侵入深さ）が集計されます。これらの分布は [[EBSDシミュレーション|ja.14. EBSD simulation]] の方位・エネルギー・深さの重み付けにも利用されます。

![電子軌道](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormTrajectory.png)

---

## 計算条件

![計算条件](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormTrajectory.panelCalculationConditions.png)

ビームエネルギー、入射電子数、試料・物質、その他のモンテカルロパラメータ。

---

## ステレオネットオプション

![ステレオネットオプション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormTrajectory.panelStereonetOptions.png)

ステレオネット投影に描画する角度分布の表示オプション。

---

## 統計

![統計](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormTrajectory.groupBoxStatistics.png)

後方散乱率・平均自由行程・侵入深さなど、計算結果の要約。

---

## 方向分布

![方向分布](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormTrajectory.groupBoxDirectionDistribution.png)

後方散乱電子の角度分布。

---

## プロファイル

![プロファイル](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormTrajectory.flowLayoutPanelProfiles.png)

電子の深さ・エネルギープロファイル。

### エネルギー分布

![エネルギー分布](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormTrajectory.flowLayoutPanelProfiles.groupBoxEnergyDistribution.png)
