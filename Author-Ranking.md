Requires: Version 1.1.0 and over

## データの登録

著者別一覧を作るには、カスタムディメンションを登録する必要があります。
今回はカスタム定義のスロット1に投稿者IDを登録します。
この登録の作業はGoogle Analytics上で行う必要があります。

設定 > Googleアナリティクス設定 > 追加のスクリプト

で、次のように設定してください。

```
ga('set', 'dimension1', %author_id%);
```

これですべてのページビューに投稿者IDが紐づけられます。

## データの取得

投稿者別のページビューランキングを取得するには、ディメンションにカステム定義1を、メトリクスにPVを指定します。

```
$authors = Kunoichi\GaCommunicator::get_instance()->get_report( [
	'dimensions' => [
		'name' => 'ga:dimension1',
	],
] );
```

上記により、投稿者一覧のPVランキングが取得できます。投稿者IDが0の場合は除外するなどすれば、よりわかりやすいランキングが作成できるでしょう。
