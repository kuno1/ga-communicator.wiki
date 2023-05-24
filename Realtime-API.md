Realtime ReportのデータをAPI経由で取得できます。取得できるディメンションおよびメトリックスは[APIドキュメント](https://developers.google.com/analytics/devguides/reporting/data/v1/realtime-api-schema?hl=en#dimensions)を確認してください。
デフォルトはdimensionsが `country` で、 metricesが `activeUsers,screenPageViews` です。

```php
// 配列で指定します。
$request = [
	'dimensions' => 'unifiedScreenName',
	'metrics'    => 'activeUsers',
];

// グローバル関数
$response = ga_communicator_realtime_report( $request );
// クラスメソッド
$response = Kunoichi\GaCommunicator::get_instance()->ga4_realtime_report( $request );
```