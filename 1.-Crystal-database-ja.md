# 結晶データベース

**結晶データベース** は、2つのデータソースから結晶構造を検索・インポートできます。**AMCSD** と **COD** のチェックボックスで切り替えます。

- **AMCSD** — 内蔵の [American Mineralogist Crystal Structure Database](http://rruff.geo.arizona.edu/AMS/amcsd.php)（約21,000件）。
- **COD** — [Crystallography Open Database](https://www.crystallography.net/cod/)。初回利用時にデータベースファイルが自動でダウンロードされ、更新もできます。

AMCSD を使用する際は、以下の文献を必ず引用してください：

> Downs, R.T. and Hall-Wallace, M. (2003) The American Mineralogist Crystal Structure Database. *American Mineralogist* **88**, 247–250.

![結晶データベース](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormCrystalDatabase.png)

[結晶データベースの検索方法](https://user-images.githubusercontent.com/44538886/218979766-b9596f88-79d0-4b1f-b234-4288e62393c7.mp4)

---

## テーブル

![結晶テーブル](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormCrystalDatabase.crystalDatabaseControl.png)

データベースに含まれる結晶が表示されます。検索条件を入力している場合は、条件に合う結晶のみが表示されます。

テーブル中の結晶を選択すると、メインウィンドウの **Crystal Information** に情報が転送されます。**Crystal List** に追加するには **Add** または **Replace** ボタンを押してください。

---

## 検索オプション

![検索オプション](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormCrystalDatabase.panelSearch.searchCrystalControl.png)

検索条件を入力後、**検索**ボタンまたはEnterキーを押してください。

| 条件 | 説明 |
|------|------|
| **名前** | 結晶の名称 |
| **元素** | **周期表**ボタンで元素選択ウィンドウを開く。各元素のボタンは「含んでもよい」「必ず含む」「必ず含まない」を切替 |
| **文献** | 論文名、雑誌名、著者名 |
| **結晶系** | 結晶系を選択 |
| **格子定数** | 格子定数と許容誤差 |
| **d値** | 強い回折のd-spacingと許容誤差 |
| **密度** | 密度と許容誤差 |

### 格子定数検索

![格子定数検索](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-ja/FormCrystalDatabase.panelSearch.searchCrystalControl.flowLayoutPanel1.groupBoxCellParameter.png)
