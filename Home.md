# セットアップ

## プラグイン

| 名前 | 説明 |
| --- | --- |
| WP Multibye Patch | 【必須】マルチバイト文字のサポート |
| Akismet Anti-Spam | 【必須】スパムフィルター |
| WP Total Hacks | よくある拡張のセット |
| Simple Map | レスポンシブ対応のGoogleMap |
| Jetpack | 様々な拡張機能を一気に導入できる |
| Contact Form 7 | お問い合わせフォーム |
| Advanced Automatic Update | メジャーアップデートやプラグインのアップデートも自動化できる |
| SiteGuard WP Plugin | ログイン周りのセキュリティ強化 |
| WP Mail SMTP | SMTPの設定を行う |


## メール

デフォルトではWPはlocalhostのSMTPサーバーを使用しようとする。SMTPサーバーが他にある場合はWP Mail SMTPプラグインで設定する。

## デバッグ

```php
// wp-config.php
define('WP_DEBUG', true);
```

# 関数

## functions.php

サイト画面、管理画面のどちらでも最初に実行してくれる。ユーザー関数の定義やフックの登録などに使用する。関数を定義する際は、WP等の関数と名前が被らないように適当なプレフィクスを付けるのが良い。

## ビルトイン関数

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

## フック

### アクションフック

[アクションフック一覧](https://wpdocs.osdn.jp/%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3_API/%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%95%E3%83%83%E3%82%AF%E4%B8%80%E8%A6%A7#.E4.B8.80.E8.88.AC.E7.9A.84.E3.83.AA.E3.82.AF.E3.82.A8.E3.82.B9.E3.83.88.E4.B8.AD.E3.81.AB.E5.AE.9F.E8.A1.8C.E3.81.95.E3.82.8C.E3.82.8B.E3.82.A2.E3.82.AF.E3.82.B7.E3.83.A7.E3.83.B3)

| フック名 | 説明 |
| ---- | ---- |
| wp_enqueue_scripts | このフック内でJSやCSSの読み込みを行うことが推奨される。ハンドル名を指定することで重複読み込みの回避のメリットがある。 |
| after_setup_theme | テーマの初期化を行う。add_theme_support()はここで呼ぶべき。 |
| widgets_init | |

# 記事一覧

## 基本

```php
<?php if (have_posts()) { ?>
  <?php while (have_posts()) { ?>
    <?php the_post(); ?>
  <?php } ?>
<?php } ?>
```

## the系関数

| 関数名 | 説明 |
| ---- | ---- |
| the_post | 次の投稿を読み込む |
| the_title | |
| the_permalink ||
| the_category | 引数に区切り文字を指定 |
| the_tags | 引数を指定せずとも区切り文字が入る |
| the_date | 投稿日を出力するが、同一日の投稿が複数あると２つ目からは何も出力しない |
| get_the_date | 普通に投稿日を出力する。引数にフォーマットを取る（省略可） |
| the_posts_pagination | 一覧ページ用のページャ |
| the_post_navigation | 個別ページ用の前へ次へ |
| the_post_thumbnail | アイキャッチ画像を出力する |
| has_post_thumbnail | アイキャッチ画像があるかどうかチェックする |
| the_content | 本文を出力する |
| the_author_posts_link | 投稿者名を出力し、それをその投稿者の全投稿へのリンクにする |


get_the系関数はechoしないとHTMLに出力されない。

## メニュー

```php
register_nav_menus(array(
  'global' => 'Global Menu'
));
```
物理名 => 表示名 の形式でメニューを定義。  
メニューに何を表示するかは外観→メニューで設定。

```php
// 'global'にメニューが登録されているかどうか
<?php if (has_nav_menu('global')) { ?>
  <?php wp_nav_menu(array(
    'theme_location' => 'global',
    'menu_id' => 'global-menu',  // メニューのタグのID
    'container' => 'nav'  // div or nav
    'container_class' => 'global-nav'  // コンテナのclass属性
  )); ?>
<?php } ?>
```

## サイドバー

名前はサイドバーだが、サイドに有る必要はない。

```php
function my_widgets_init() {
  register_sidebar(array(
    'name' => 'Sidebar',
    'id' => 'sidebar'
  ));
}
add_action('widgets_init', 'my_widgets_init');
```

```php
<?php if (is_active_sidebar('sidebar')) { ?>
  <?php dynamic_sidebar('sidebar'); ?>
<?php } ?>
```

## テンプレート

### テンプレート階層

表示するページの種類によって使用するテンプレートが異なっており、予め定められた優先順位でテンプレートを検索して使用する。
index.phpは他のすべてのテンプレートが見つからなかった場合に使用される。

### テンプレートパーツ

複数のページで使い回せるよう切り出した部品。特にheader.php, footer.php, sidebar.phpは専用の呼び出し関数get_header(), get_footer(), get_sidebar()がある。

## 個別ページ

個別ページも一覧ページと同様にループのコードが必要。

```php
<?php while (have_posts()) { ?>
  <?php the_post(); ?>
<?php } ?>
```

## コメント

テンプレート呼び出し側

```php

<?php 
// コメントが許可されているまたは１つ以上のコメントが投稿されている
if (comments_open() || get_comments_number() {
  comments_themplate();
} 
?>
```

テンプレート

```php
// パスワード入力を必要とする投稿では、パスワード未入力状態ではコメントを表示しない
<?php
if (post_password_required()) {
  return;
}
?>

<?php if (have_comments()) { ?>
  <?php
    wp_list_comments(array(
      'avatar_size' => 130
    ));
  ?>
?>

// コメントが許可されていれば
<?php if (comments_open()) { ?>
  <?php comment_form(); ?>
<?php } ?>
```

# バージョン管理

WPは下記の理由で単純にバージョン管理をすることができない。

* 管理画面から様々な変更を行うことができ、それによってファイルが変更される。
* 本番だけでプラグインをインストールするとリポジトリとの同期が崩れる。
* 自動アップデートによって、知らない間にファイルが変更される。
* WPコアファイルが多すぎてバージョン管理に含めづらい。

この問題に対しては皆それぞれの方法で立ち向かっている模様。

* themeの下だけバージョン管理する。
  * theme以外はAll-In-One Migration


