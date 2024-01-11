GTMではJavaScriptを自由に書くことができるため、JavaScript経由で利用できるWordPress側のパラメータがあると便利です。これを実現するための機能が、管理画面から設定できるmetaタグです。たとえば、次のように設定するとしましょう。

```
post_id, post_type, blog_id, post_terms
```

上記を設定すると、次のようなmetaタグがシングルページに表示されます。

```html
<meta name="gacommunicator:post_id" value="10" />
<meta name="gacommunicator:post_type" value="post" />
<meta name="gacommunicator:post_terms" value="_1_, _10_" />
<meta name="gacommunicator:blog_id" value="1" />
```

上記の値をGTMなどから登録するために利用できます。利用できる値はカスタムディメンションに定義されているものと同様です。

また、フィルターフックを利用することで、PHPから制御することも可能です。条件付き（アーカイブページや特定の固定ページ）でmetaタグを出力することができます。

```php
add_filter( 'ga_communicator_meta_tags', function( $meta ) {
    // name => value 方式の連想配列です。
    if ( is_page() ) {
        // ページだったら、親投稿のIDを出力する
        if ( get_queried_object()->post_parent ) {
            $meta['gacommunicator:parent'] = get_queried_object()->post_parent;
        }
    }
    return $meta;
}, 10 );
```