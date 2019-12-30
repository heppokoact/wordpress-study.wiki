

| 関数名 | 説明 | 備考 | 
| ---- | ---- | ---- |
| wp_head | スタイルシートの読み込みなど、HTMLヘッダを出力する。 | |
| wp_footer | HTMLフッターを出力する。 | |
| wp_enqueue_style | ヘッダーに出力するスタイルを登録する。 | |
| get_stylesheet_uri | テーマ専用のstyle.cssのURLを取得する。 | |
| add_action | 指定した関数をアクションフックに登録する。 | |
| language_attributes | htmlタグのlang属性を出力する。 | |
| bloginfo | 引数で指定したサイトの情報を表示する。 | 'charset', 'name', 'description' |
| add_theme_support | 様々な機能をテーマに追加する。 | 'title-tag', 'post-thumbnails', 'html5' |
| body_class | CSSによる装飾のためにbodyタグ用のclass属性を追加する。 ||
| get_theme_file_uri | テーマフォルダのパスを取得する。 ||
| add_image_size | 画像の大きさを登録する。 ||