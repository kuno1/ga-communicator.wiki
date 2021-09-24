## Ga Communicator について

このプラグインはGoogle Analyticsと連携して、データを取得します。

「どのようにデータを取得したいか？」という要件はサイトごとに異なります。したがって、このプラグインでは提供する主な機能は以下の2つのみです。

- 人気ランキングウィジェット
- 設定画面

カスタムの要件に対しては、以下の関数 `Kunoichi\GaCommunicator::get_instance()->get_report( $array )` によって様々なデータを取得することが主な目的です。

```
$response = Kunoichi\GaCommunicator::get_instance()->get_report( [
	'dimensions' => [
		'name' => 'ga:dimension1',
	],
] );

```

## はじめに

ga-communicator は「認証のための設定」および「データ取得の関数」を提供します。ここで関数に渡すべき設定値は以下のドキュメントを参考にしてください。

https://developers.google.com/analytics/devguides/reporting/core/v4/rest/v4/reports/batchGet?hl=ja

その上で、ディメンション（分析軸）とメトリックス（指標）という概念をよく理解してください。

たとえば、「人気のあるページをPV順にほしい」という場合、必要なディメンションとメトリックスは以下になります。

|　ディメンション | メトリックス |
| --------- | -------- |
| ga:PagePath | ga:Pageviews |

これで上記の関数を実行すると、ページビューのリストが届きます。あとはWordPress側でそのページパスから投稿IDを突き止める必要があります。

また、注意点として、「ページパス＝特定のページ」とならないケースが多くあることに注意しましょう。AMPのURLや、複数ページに渡る投稿など、例外はいくらでも存在します。

このような場合はカスタムディメンションを用意し、投稿IDなどをシングルページのみで出力するようにしましょう。

|　ディメンション | メトリックス |
| --------- | -------- |
| ga:dimension1 | ga:Pageviews |

こちらではより正確なデータが取得できます。

ページビューではなく、セッション数や直帰率などを使うこともできます。

## Customization

- [Author Ranking](./Author-Ranking)
- [Category Ranking](./Category-Ranking)