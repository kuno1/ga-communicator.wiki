Google Analytics 4の「サイト内検索」から人気のキーワードを取得します。
設定を有効にしていると、 `search_term` にサイト内での検索クエリが格納されます。

https://support.google.com/analytics/answer/9234069?hl=ja&sjid=7996390855030599071-AP

```php
$keywords = Kunoichi\GaCommunicator::get_instance()->ga4_get_report( [
	'dimensions' => [
		[
			'name' => 'searchTerm', // 検索キーワード
		],
	],
	'metrics'         => [
		[
			'name' => 'eventCount', // イベントの発生件数
		]
	],
	'dimensionFilter' => [
		'filter' => [
			'fieldName'    => 'searchTerm',
			'stringFilter' => [
				'matchType' => 'PARTIAL_REGEXP',
				'value'     => '\S',     // デフォルトは空白（検索なし）も入ってくるので除外
			],
		],
	],
	'orderBys' => [
		[
			'desc'   => true,
			'metric' => [
				'metricName' => 'eventCount',
			],
		],
	],
], function( $row ) {
	$r = [];
	foreach ( [ 'dimension' => 'strval', 'metric' => 'intval' ] as $key => $callback ) {
		if ( ! empty( $row[ $key . 'Values'] ) ) {
			foreach( $row[ $key . 'Values' ] as $value ) {
				$r [] = call_user_func( $callback, $value[ 'value' ] );
			}
		}
	}
	return $r;
} );
```