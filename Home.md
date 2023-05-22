## Ga Communicator について

このプラグインは[Google Analytics Data API](https://developers.google.com/analytics/devguides/reporting/data/v1?hl=ja) を利用して、Google Analytics4(GA4)　のデータを取得します。

主に利用している機能は runReport リクエストです。
https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/runReport?hl=ja

「どのようにデータを取得したいか？」という要件はサイトごとに異なります。したがって、このプラグインでは提供する主な機能は以下の2つのみです。

- 人気ランキングウィジェット
- 設定画面

カスタムの要件に対しては、以下の関数によって様々なデータを取得することが主な目的です。composerとしてインストールした場合はクラスメソッドでしか利用できませんが、プラグインとしてインストールした場合は関数が利用できます。

```
// 関数
$response = ga_communicator_get_report_ga4( [
	'limit' => 20,
] );

// クラスメソッド
$response = Kunoichi\GaCommunicator::get_instance()->get_ga4_report( [
	'limit' => 20,
] );

```

## はじめに



その上で、ディメンション（分析軸）とメトリックス（指標）という概念をよく理解してください。

たとえば、「人気のあるページをPV順にほしい」という場合、必要なディメンションとメトリックスは以下になります。

|　ディメンション | メトリックス |
| --------- | -------- |
| ga:PagePath | ga:Pageviews |

これで上記の関数を実行すると、ページビューのリストが届きます。あとはWordPress側でそのページパスから投稿IDを突き止める必要があります。

また、注意点として、「ページパス＝特定のページ」とならないケースが多くあることに注意しましょう。AMPのURLや、複数ページに渡る投稿など、例外はいくらでも存在します。

- 

上記のURLを別のものと考えるべきでしょうか。通常は集計したいと思うはずです。このような場合はカスタムディメンションを用意し、投稿IDなどをシングルページのみで出力するようにしましょう。

|　ディメンション | メトリックス |
| --------- | -------- |
| ga:dimension1 | ga:Pageviews |

こちらではより正確なデータが取得できます。

ページビューではなく、セッション数や直帰率などを使うこともできます。

## Customization

- [Author Ranking](./Author-Ranking)
- [Category Ranking](./Category-Ranking)