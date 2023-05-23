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

## 関数リファレンス

`ga_communicator_get_report_ga4()` はrunReportをラップしたものです。リクエストに含められるプロパティは[ドキュメント](https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/runReport?hl=ja#request-body)で確認できます。代表的なプロパティをいかに例示します。

```php
// 今日の日付を取得
$now        = new DateTime( 'now', new DateTimeZone( wp_timezone_string() ) );
// 1日前の日付を取得
$start_date = $now->sub( new DateInterval( 'P1D' ) )->format( 'Y-m-d' );
// リクエストを実行
$result = ga_communicator_get_report_ga4( [
	'dimensions' => [
		[
			'name' => 'pagePath',
		],
		[
			'name' => 'customEvent:author', // カスタムディメンションで登録したプロパティ。
		],
	],
	'dateRanges'      => [
		[
			'startDate' => $start_date,　// デフォルトは30日前
			'endDate'   => $now->format( 'Y-m-d' ), // デフォルトは今日の日付
		],
	],
	'dimensionFilter' => [ // デフォルトは指定なし
		'filter' => [
			'fieldName'    => 'pagePath',
			'stringFilter' => [
				'matchType' => 'PARTIAL_REGEXP',
				'value'     => '^/news/article/',
			],
		],
	],
	'limit' => 20, // デフォルトは10
] );
```

- デフォルト値は[Ga4Connector](https://github.com/kuno1/ga-communicator/blob/master/src/Kunoichi/GaCommunicator/Services/Ga4Connector.php)で確認できます。
    - ディメンジョンは　`pagePath`　と `pageTitle`
    - メトリックスは `screenPageViews`
    - 表示順は `screenPageViews` の降順
- ディメンジョンフィルターは複数条件を指定できますが、単数か複数かで指定方法が変わるので、ドキュメント[FilterExpression](https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/FilterExpression?hl=ja)を参照してください。
- [ディメンジョンおよびマトリックス](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema?hl=ja#dimensions)を参照し、利用できるものを選んでください。カスタムディメンションはプロパティとして定義したものを利用します。以前のように `ga:dimension1` などの指定では取れません。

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

## カスタマイズ

- [Author Ranking](./Author-Ranking)
- [Category Ranking](./Category-Ranking)