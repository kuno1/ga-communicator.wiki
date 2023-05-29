NOTICE: このページの内容は新しいGA4に対応していません。

Requires: Version 1.1.0 and over

## データの登録

カテゴリー別一覧を作るには、カスタムディメンションを登録する必要があります。
今回はカスタム定義のスロット2にカテゴリーを登録します。
カスタム定義の登録の作業はGoogle Analytics上で行う必要があります。

## フィルターの登録

いくつかのプレースホルダーが用意されていますが、カテゴリーは用意されていません。
プレースホルダーをフィルターで追加してください。今回のケースでは、重複を想定し、次のようなデータの形になることを目指します。

```
ga( 'set', 'dimension2', '_2_, _3_, _4_,_102_' );
```

この変わったデータ形式は、正規表現でうまくIDを扱うためです。たとえば、上記を `2,3,4,102` として登録してしまった場合、「カスタムディメンションに10を含む」で検索した場合、マッチしてしまいます。これを防ぐために `_` を前後に付与しています。もちろん、これは一つの実装例ですので、もっとよい形式がありえるなら、それでも構いません。

登録は `ga_communicator_placeholders` フィルターフックを利用します。

```php
add_filter( 'ga_communicator_placeholders', function( $placeholders ) {
    $placeholders[] = [
        'name'        => 'category_ids',
        'description' => 'CSV list of category ids.',
        'callback'    => function() {
            if ( ! is_singular() ) {
                return '';
            }
            $terms = get_the_category( get_queried_object_id() );
            if ( ! $terms || is_wp_error( $terms ) ) {
                return '';
            }
            return implode( ',', array_map( function( $term ) {
                 return sprintf( '_%d_', $term->term_id );
            }, $terms ) );
        },
    ];
    return $placeholders;
} ); 
```

## 設定

設定 > Googleアナリティクス設定 > 追加のスクリプト

で、次のように設定してください。

```
ga('set', 'dimension2', %category_ids%);
```

これですべてのページビューにカテゴリーのCSVが紐づけられます。

## データの取得

カテゴリー別のページビューランキングを取得するには、ディメンションにカテゴリーIDを、メトリクスにPVとパスを指定します。

```
$authors = Kunoichi\GaCommunicator::get_instance()->get_report( [
	'dimensions' => [
		[
			'name' => 'ga:dimension2',
		],
		[
			'name' => 'ga:pagePath',
		],
	],
	'dimensionFilterClauses' => [
		[
			'operator' => 'AND',
			'filters' => [
				[
					'dimensionName' => 'ga:dimension2',
					'operator' => 'REGEXP',
					'expressions' => [
						'_1_', // カテゴリーID1を含むもののみ
					],
				],
			],
		],
	];
] );
```

上記により、カテゴリーID1に属する投稿のみのランキングが作成できます。
注意点としては、カテゴリーを途中で変更したときに重複したデータが作成されうることです。
