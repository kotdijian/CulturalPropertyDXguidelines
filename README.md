# CulturalPropertyDXguidelines
## 文化財DXガイドラインのための国際比較資料

このリポジトリは、**日本の文化財DXガイドラインの構成と内容を検討するための資料集**です。韓国、英国、イタリア、欧州委員会、Europeanaの5資料群を対象に、文化遺産や考古学調査のデジタル記録、アーカイブの構築、保存・公開・再利用をどのような章立てで扱っているかを比較しました。

[公益社団法人日本文化財保護協会](https://www.n-bunkazaihogo.jp/)の[DX推進委員会](https://www.n-bunkazaihogo.jp/info/bunkazai-dx/854.html)による[文化財DXの取り組み](https://www.n-bunkazaihogo.jp/activities/bunkazai-dx/)の一環です。ここに掲載する共通目次は、ガイドライン策定に向けた検討案です。

**[共通目次・5資料対照表（CSV）](./common-toc.csv)　｜　[280語の全体図](https://kotdijian.github.io/CulturalPropertyDXguidelines/#all)　｜　[一次接続図](https://kotdijian.github.io/CulturalPropertyDXguidelines/#term)　｜　[ワードクラウド](https://kotdijian.github.io/CulturalPropertyDXguidelines/#cloud)**

## 比較対象と原資料

| 資料群 | 原資料・邦訳 | 比較の着眼点 |
| --- | --- | --- |
| 韓国・国立中央博物館 | [文化遺産デジタルアセット標準ガイドライン2024（문화유산 디지털 애셋 표준 가이드라인 2024）](https://www.museum.go.kr/MUSEUM/contents/M0611000000.do?arcId=22900&catCustomType=report&catId=126&schM=view) | 資料の取扱い、撮影・計測、後処理、作業記録票と評価 |
| 英国・Archaeology Data Service（ADS）／米国・Digital Antiquity | [Guides to Good Practice](https://archaeologydataservice.ac.uk/help-guidance/guides-to-good-practice/) ／ [奈良文化財研究所研究報告 第31冊『考古学・文化財デジタルデータのGuides to Good Practice』邦訳版（PDF）](https://sitereports.nabunken.go.jp/files/attach/45/45588/115623_1_%E8%80%83%E5%8F%A4%E5%AD%A6%E3%83%BB%E6%96%87%E5%8C%96%E8%B2%A1%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AEGuidestoGoodPra.pdf) | 考古学調査の計画、データ種別ごとの記録、寄託と長期保存 |
| イタリア文化省・Digital Library（ICDP） | [文化遺産デジタル化ガイドライン（Linee guida per la digitalizzazione del patrimonio culturale、2022年6月版）](https://docs.italia.it/italia/icdp/icdp-pnd-digitalizzazione-docs/it/v1.0-giugno-2022/) | 実施体制、取得仕様、メタデータ、費用、発注と検収 |
| 欧州委員会 | [有形文化遺産の3Dデジタル化の品質に関する調査（Study on quality in 3D digitisation of tangible cultural heritage）](https://digital-strategy.ec.europa.eu/en/library/study-quality-3d-digitisation-tangible-cultural-heritage) | 対象物と工程の複雑さ、利用目的に応じた技術選定と品質評価 |
| Europeana | [Europeana Publishing Framework](https://pro.europeana.eu/files/Europeana_Professional/Publications/europeana-publishing-framework-v1.1.pdf) ／ [Publishing guide](https://europeana.atlassian.net/wiki/spaces/EF/pages/2059763713) | データの集約、権利表示、公開品質、相互運用と再利用 |

ADSのウェブ版は分冊ごとに更新されるため、邦訳版とは収録範囲や版が異なります。Europeanaについては、公開方針から実装仕様までを扱う次の文書群を一つの比較対象としました。

<details>
<summary>Europeanaの参照資料一覧（本編20件・関連事例2件）</summary>

**データガバナンスと公開方針**

- [Data Governance for the Common European Data Space for Cultural Heritage: Strategy and Plan](https://pro.europeana.eu/files/Europeana_Professional/Publications/DS4CH_v1.3_Data%20Governance%20Strategy%20and%20Plan.pdf)
- [Europeana Publishing Framework](https://pro.europeana.eu/files/Europeana_Professional/Publications/europeana-publishing-framework-v1.1.pdf)
- [Publishing guide](https://europeana.atlassian.net/wiki/spaces/EF/pages/2059763713)

**権利とデータ提供契約**

- [The Europeana Public Domain Charter](https://pro.europeana.eu/post/the-europeana-public-domain-charter)
- [Europeana Licensing Framework](https://www.dataspace-culturalheritage.eu/en/news/europeana-licensing-framework)
- [Europeana Data Exchange Agreement](https://pro.europeana.eu/files/Europeana_Professional/Publications/Europeana%20Data%20Exchange%20Agreement.pdf)
- [How to select an accurate rights statement](https://pro.europeana.eu/index.php/page/selecting-a-rights-statement)

**Europeana Data Model（EDM）**

- [EDM – Mapping guidelines](https://europeana.atlassian.net/wiki/spaces/EF/pages/987791389)
- [edm:ProvidedCHO](https://europeana.atlassian.net/wiki/spaces/EF/pages/2106294284)
- [edm:WebResource](https://europeana.atlassian.net/wiki/spaces/EF/pages/2106392591)
- [ore:Aggregation](https://europeana.atlassian.net/wiki/spaces/EF/pages/2106032160)

**公開品質と画像配信**

- [Content & Metadata Tiers](https://europeana.atlassian.net/wiki/spaces/EF/pages/2059829253)
- [Tier A–C requirements](https://europeana.atlassian.net/wiki/spaces/EF/pages/1969979393)
- [Content Tier 2–4: Image type](https://europeana.atlassian.net/wiki/spaces/EF/pages/2060386364)
- [IIIF to EDM profile](https://europeana.atlassian.net/wiki/spaces/EF/pages/2189262856)

**3Dコンテンツの公開**

- [Publishing guide for 3D content](https://europeana.atlassian.net/wiki/spaces/EF/pages/2365227031)
- [Content Tier 1: 3D type](https://europeana.atlassian.net/wiki/spaces/EF/pages/2059796518)
- [Content Tier 2–4: 3D type](https://europeana.atlassian.net/wiki/spaces/EF/pages/3270115340)
- [3D content in EDM (definitions)](https://europeana.atlassian.net/wiki/spaces/EF/pages/3294363660)
- [Providing 3D content in EDM (guidelines)](https://europeana.atlassian.net/wiki/spaces/EF/pages/3255468048)

**関連事例**

- [3D-ICONS Guidelines and Case Studies（2014年、PDF）](https://pro.europeana.eu/files/Europeana_Professional/Projects/Project_list/3D-ICONS/Deliverables/3D-ICONS%20Guidelines%20and%20Case%20Studies.pdf)
- [EUreka3D: Good Practices for the 3D Digitisation of Cultural Heritage（2024年、PDF）](https://eureka3d.eu/wp-content/uploads/2024/12/EUreka3D-FinalBooklet.pdf)

</details>

## 文化財DXガイドラインの構成案

各資料の章番号や階層は異なるため、扱う内容を基準に対応する見出しをまとめました。第1階層は、記録の目的を定める段階から、取得したデータを次の調査や研究に生かす段階までを、全8章と補編で構成しています。

| 章 | 第1階層 | この章で決めること |
| --- | --- | --- |
| 1 | 目的・対象と基本概念 | 何を、誰のために、どのような記録として残すか。 |
| 2 | 事業計画・実施体制と権利 | 担当者、予算、工程、仕様、権利処理、公開条件を決める。 |
| 3 | 資料の取扱いとデータ取得 | 資料の状態と現場条件を把握し、撮影・計測方法と取得条件を選ぶ。 |
| 4 | データ処理・分析と成果物の作成 | 原データから補正画像、点群、モデル、図面などを作る手順と履歴を定める。 |
| 5 | ファイル形式・識別とメタデータ | ファイルの命名、形式、識別子、対象とデータの関係、作成履歴の記述方法を定める。 |
| 6 | 品質評価・検証と検収 | 計測の正確さ、欠落、処理結果、記述の整合性、公開要件を用途に応じて検証する。 |
| 7 | 納品・寄託と長期保存 | 保存対象、受入れ先、引渡し方法、完全性の確認、バックアップと維持管理の責任を定める。 |
| 8 | 公開・共有と再利用 | 公開範囲、利用条件、検索・閲覧方法、外部連携と二次利用の仕組みを決める。 |
| 補編 | 事例・用語・様式・参考資料 | 事例、記録票、仕様例、用語集、参考文献を各章から参照できるようにする。 |

### 共通目次・5資料対照表の読み方

[common-toc.csv](./common-toc.csv) は「第2・第3階層｜共通目次案」シートの書き出しです。第2階層は25項目、第3階層は77項目です。たとえば、**5.3.6「作業記録・パラデータと来歴」**の行を横に読むと、各資料で作業過程や判断の根拠を扱う箇所を比較できます。

- **第1〜第3階層**の3列に共通目次を、続く5列に対応する原資料の見出しの日本語表記を収録しています。
- **無印**は直接対応、**△**は関連する見出し、**—**は対応する見出しを特定できなかった箇所です。本文での言及の有無までは示しません。
- **〔数字行〕**は比較作業用に作成した資料別目次シートの行番号です。原資料を探す際は併記した見出しを手掛かりにしてください。範囲表示では先頭の見出しを掲載しています。
- **用語数**はその第3階層に分類した用語集の収録語数です。全項目の合計は280語です。
- CSVはUTF-8、全9列です。複数の見出しを含むセルには引用符で囲んだセル内改行があります。表計算ソフトやCSV対応の読み込み機能で開いてください。

### 追加50語の出典

[追加語彙と出典一覧（CSV）](./additional-sources.csv) に、一般的な文化遺産デジタルアーカイブの解説に必要な50語の定義、共通目次上の位置、出典とURLを収録しています。元の5資料群で掲載を確認した22語は該当箇所を併記しました。残る28語の出現スコアは0です。外部の指針・規格等はスコアに加算しません。HTMLの用語カードからも追加出典を開けます。

## 用語の可視化と操作方法

[HTML版を開く](https://kotdijian.github.io/CulturalPropertyDXguidelines/)。画面上部のボタンで3つの表示を切り替えられます。[index.html](./index.html) をダウンロードし、ブラウザで直接開くこともできます。

### [ワードクラウド](https://kotdijian.github.io/CulturalPropertyDXguidelines/#cloud)

- **文字の大きさ**は、その語の出典を確認した資料群の数（0〜5）を表します。同じ資料群で複数回登場しても1件です。下線は比較対象の5資料群で出典未確認、色は共通目次の第1階層を表します。
- 日本語・英語、分類、出現スコアの下限を選べます。図中の語を選ぶと、その語を中心とした一次接続図が開きます。

### [280語の全体ネットワーク図](https://kotdijian.github.io/CulturalPropertyDXguidelines/#all)

- 280語を結ぶ**意味関係317件**と**定義内の言及108件**を表示します。色は第1階層、文字の大きさは直接つながる相手の語数を表します。
- ホイールで拡大・縮小、ドラッグで移動します。画面上の「＋」「−」も使えます。日本語・英語・略語で検索し、候補から語を選ぶと、その位置を拡大します。
- 語を選択すると直接の接続を強調し、図の下に定義と関係名を表示します。「一次接続図で開く」で個別の関係を詳しく読めます。「全体に戻る」で選択を解除します。

### [一次接続ネットワーク図](https://kotdijian.github.io/CulturalPropertyDXguidelines/#term)

- 中心語を選び、左から右へ矢印をたどります。左側には中心語に向かう関係、右側には中心語から他の語へ向かう関係が並びます。
- たとえば「点群」を中心にすると、「レーザースキャニング → 生成する → 点群」と「点群 → 形状復元に使う → メッシュ」を続けて読めます。
- 関連語を選ぶとその語を中心に描き直します。日本語・英語の切り替えと、関係の種類による絞り込みができます。

### 関係の読み分け

**青緑の線**は「生成する」「格納できる」「検証に使う」など、用語の定義と実務上の用途から編集時に整理した意味関係です。**橙の線**は、ある語の定義・用例欄に別の語の名称や別名が登場することを示し、言及する語から言及される語へ向かいます。一次接続図では、同じ方向に両方の関係がある場合に橙の丸を添えています。

原資料本文での単語の出現頻度、語同士の共起頻度、文献間の引用関係は集計していません。CSVとHTMLはいずれも作成時点のデータを収録しており、元の表の変更は自動反映されません。
