[[セットアップ]]  
[[プラグイン]]

# ページの構築

[[サイト全体]]  
[[HTMLヘッダー・フッター]]  
[[functions.php]]  
[[本文]]  
[[バージョン管理]]  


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


