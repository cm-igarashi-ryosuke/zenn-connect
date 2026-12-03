---
title: "【チュートリアル】Microsoft Fabric の試用版で、ダミーデータから売上グラフを作る"
emoji: "☕"
type: "tech"
topics: ["microsoftfabric", "powerbi", "sql", "データ分析"]
published: true
publication_name: team_zenn
---

## はじめに

[Microsoft Fabric の記事投稿コンテスト](https://zenn.dev/contests/microsoft-fabric-2026)では、架空のコーヒーチェーン「Contoso Coffee」のダミーデータを配布しています。

この記事では、このダミーデータを使って、Fabric の試用版で最初のデータ分析をするまでの手順を説明します。CSV をアップロードしてテーブルにし、SQL で集計してグラフにするところまでです。

Fabric をはじめて触る方を対象にしています。

:::message
画面は 2026年12月時点のものです。Fabric は頻繁に更新されるので、名前や位置が変わっているかもしれません。
:::

## 準備

- Microsoft Fabric にサインインできる、職場・学校のアカウント（Microsoft Entra ID のアカウント）
- [Contoso Coffee のダミーデータ（ZIP）](https://static.zenn.studio/permanent/contest/microsoft-fabric-2026/contoso-coffee-dummy-data.zip)を展開したもの

試用版の始め方は、Microsoft Learn の[Fabric 試用版](https://learn.microsoft.com/ja-jp/fabric/fundamentals/fabric-trial)のページにまとまっています。

ここで言うアカウントは、`@outlook.com` などの個人の Microsoft アカウントではありません。個人のメールアドレスしかない場合は、Azure の無料アカウントを経由して試用版を始める手順が用意されています。

https://learn.microsoft.com/ja-jp/fabric/fundamentals/free-trial-account-personal-email

:::message
職場・学校のアカウントでも、組織の管理者が Fabric の試用版を許可していないと始められないことがあります。
:::

## 1. 試用版のワークスペースを作る

[Fabric のホーム](https://app.fabric.microsoft.com/)を開いて、［新しいワークスペース］を選びます。

![Fabric のホーム](/images/articles/fabric-contoso-quickstart/01-home.jpg)

:::message
ホームの「Fabric の詳細を表示」にある **ジャンプスタート** には、すぐに動かせるデモやチュートリアルがあります。自分のデータを入れる前に、操作の雰囲気をつかむのに使えます。
:::

右側に「ワークスペースの作成」が開くので、名前を入れます（ここでは `contoso-coffee-tutorial`）。

![ワークスペースの作成](/images/articles/fabric-contoso-quickstart/02-new-workspace.jpg)

下にスクロールすると、**ワークスペースの種類** があります。

![ワークスペースの種類で Fabric 評価版を選ぶ](/images/articles/fabric-contoso-quickstart/03-fabric-trial-type.jpg)

:::message alert
既定では「Power BI Pro」が選ばれています。このままだと、レイクハウスなどの Fabric の機能が使えません。**［Fabric 評価版］** を選んでから［適用］を押してください。
:::

［適用］を押すと、Power BI の有料機能の試用を始めるか聞かれることがあります。ここは［無料で試す］を選びます（ご契約条件への同意が必要です）。

![Power BI の無料試用版を始めるダイアログ](/images/articles/fabric-contoso-quickstart/04-powerbi-trial-dialog.jpg)

空のワークスペースができます。

![作成したワークスペース](/images/articles/fabric-contoso-quickstart/05-workspace-created.jpg)

## 2. レイクハウスを作る

レイクハウスは、ファイル（CSV など）とテーブルをまとめて置いておく場所です。

［新しい項目］を押して、右上の検索欄に「レイクハウス」と入れると見つかります。

![新しい項目でレイクハウスを探す](/images/articles/fabric-contoso-quickstart/06-new-lakehouse.jpg)

名前を入れて（ここでは `contoso_lh`）、［作成］を押します。名前には英数字とアンダースコアが使えます。

![レイクハウスの名前を入れる](/images/articles/fabric-contoso-quickstart/07-lakehouse-name.jpg)

レイクハウスが開きます。左のエクスプローラーにある **Tables** がテーブル、**Files** がファイルの置き場所です。

![作成したレイクハウス](/images/articles/fabric-contoso-quickstart/08-lakehouse-created.jpg)

## 3. CSV をアップロードする

この記事では、展開したフォルダーの `data/01_retail_ec/` から次の2つを使います。

| ファイル | 中身 |
|---|---|
| `stores.csv` | 店舗の一覧（直営16店舗とオンラインストア） |
| `orders/orders_2026.csv` | 2026年1〜10月の注文（約20MB） |

エクスプローラーの［Files］を選び、［データを取得］から［ファイルのアップロード］を開きます。

![データを取得のメニュー](/images/articles/fabric-contoso-quickstart/09-get-data-menu.jpg)

フォルダーのアイコンから2つのファイルを選んで、［アップロード］を押します。

![アップロードするファイルを選んだところ](/images/articles/fabric-contoso-quickstart/10-upload-files.jpg)

Files に2つの CSV が入ります。

![アップロードが終わったところ](/images/articles/fabric-contoso-quickstart/11-upload-done.jpg)

## 4. CSV をテーブルにする

CSV のままでは SQL で扱えないので、テーブルに読み込みます。

`stores.csv` の［…］から、［テーブルに読み込む］、［新しいテーブル］の順に選びます。

![テーブルに読み込むのメニュー](/images/articles/fabric-contoso-quickstart/12-load-to-table-menu.jpg)

テーブル名は `stores` のままで構いません。［列名にヘッダーを使用する］にチェックが入っていることを確認して、［読み込み］を押します。このデータの CSV は、どれも1行目が列名です。

![stores を新しいテーブルに読み込む](/images/articles/fabric-contoso-quickstart/13-load-stores.jpg)

読み込みは1つずつしかできません。前の読み込みが終わるまでは、メニューが灰色になって選べません。

![前の読み込みが終わるまで待つように表示される](/images/articles/fabric-contoso-quickstart/14-wait-for-job.jpg)

Tables に `stores` が表示されたら、`orders_2026.csv` を同じ手順で読み込みます。テーブル名はファイル名から `orders_2026` になるので、`orders` に変えておくと後の SQL が読みやすくなります。

![orders を新しいテーブルに読み込む](/images/articles/fabric-contoso-quickstart/15-load-orders.jpg)

Tables に `orders` と `stores` がそろいます。

![2つのテーブルがそろったところ](/images/articles/fabric-contoso-quickstart/16-tables-loaded.jpg)

テーブル名を選ぶと、中身を確認できます。注文ごとに、日時、チャネル、店舗 ID、税込の合計金額（`total_incl_tax`）などが入っています。

![orders テーブルのデータ プレビュー](/images/articles/fabric-contoso-quickstart/17-orders-preview.jpg)

## 5. SQL で集計して、グラフにする

右上の［以下を使用してデータを分析する］から、［SQL 分析エンドポイント］を選びます。

![SQL 分析エンドポイントを開く](/images/articles/fabric-contoso-quickstart/18-open-sql-endpoint.jpg)

［新規 SQL クエリ］を押して、次の SQL を実行します。完了した注文だけを対象に、店舗ごとの注文数と売上を集計します。

```sql
SELECT
  s.store_name,
  COUNT(*) AS order_count,
  SUM(o.total_incl_tax) AS sales
FROM dbo.orders AS o
JOIN dbo.stores AS s ON o.store_id = s.store_id
WHERE o.order_status = '完了'
GROUP BY s.store_name
```

:::message
開いた直後は「ウェアハウスが空です」と表示されることがあります。そのまま SQL を実行すれば動きます。
:::

結果が表示されます。

![SQL の実行結果](/images/articles/fabric-contoso-quickstart/19-sql-result.jpg)

### グラフにする

エディターで **SQL の文を全部選択してから**、結果の上にある［このデータを探索する（プレビュー）］を押します。右の「データ」で `store_name` と `sales` にチェックを入れると、棒グラフが表示されます。グラフの種類は、上のアイコンで縦棒・横棒などに切り替えられます。

:::message alert
SQL の文を選択せずに押すと、「結果を視覚化できません」と表示されます。また、SQL に `ORDER BY` があると、「このビジュアルのデータのフェッチ中にエラーが発生しました」になります。並べ替えは、グラフの［並べ替え］で行います。
:::

![店舗別の売上の棒グラフ](/images/articles/fabric-contoso-quickstart/20-chart.jpg)

### グラフから読み取れること

- オンラインストアの売上は約2億1500万円で、実店舗のトップ（京都四条店の約2300万円）の約9倍
- 実店舗では、京都四条店と渋谷店が上位

## おわりに

ここまでで、「ファイルを入れる、テーブルにする、SQL で集計する、グラフにする」という Fabric の基本の流れを一通りたどりました。

ダミーデータには、このほかにも製造 IoT のセンサー値、営業、人事、エネルギー、問い合わせ、Excel の日報、アプリの操作ログが入っています。ZIP の中の `docs/analysis_ideas.md` に分析のアイデアが、`docs/fabric_quickstart.md` にノートブックで読み込む手順がまとまっています。次のような分析にも広げられます。

- 2024年・2025年の注文も読み込んで、店舗ごとの伸びを比べる（`orders/` フォルダーごと「テーブルに読み込む」と、1つのテーブルにまとまります）
- 気象庁の過去の気象データと結び付けて、雨の日に売上が落ちる店舗を探す（`stores.csv` に最寄りの観測所の番号が入っています）
- Power BI のレポートにして、日別・チャネル別に掘り下げる

ぜひご自身でいろいろな分析をしてみてください。分析の切り口や、そこから得られた発見などの知見でもいいですし、Fabric の機能で特に気に入った点でも構いません。ご自身なりの「Fabric のここがおもしろい」を発見して、[コンテスト](https://zenn.dev/contests/microsoft-fabric-2026)に応募してください。
