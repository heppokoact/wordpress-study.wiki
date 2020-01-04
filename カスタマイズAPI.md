# 概要

テーマオプションを提供し、外観→カスタマイズから設定で内容を変更できるようにする。

# オプションの定義

functions.php

```php
function easiestwp_customize_register($wpc) {
    // セクション（カスタマイザーメニューの1項目）を定義する
    $wpc->add_section('theme_options', array(
        'title' => 'Theme Options',
        'priority' => 130,  // 表示順
    ));
    // DBに登録する値を定義
    $wpc->add_setting('front_page_content', array(
        'default' => false, // 登録するデフォルト値
        'sanitize_callback' => 'absint' // 入力値をサニタイズする関数
    ));
    // カスタマイザーで値を入力するコントロールを定義
    // settingと名前を同じにすると勝手に紐づく
    $wpc->add_control('front_page_content', array(
        'label' => 'Front Page Content',
        'section' => 'theme_options',
        'type' => 'dropdown-pages', // 固定ページがドロップダウンで選べる
        'allow_addition' => true, // カスタマイザーに「新規固定ページを追加」を表示するかどうか
    ));
}
add_action('customize_register', 'easiestwp_customize_register');

// front-page.phpを用意するとカスタマイザーのホームページ設定で「最新の投稿」を選択した場合でもfront-page.phpが使用される。
// そのため、ホームページでは空文字を返してindex.php（home.phpがあればそれ）が使用されるようにする。
// ホームページ設定で「固定ページ」を選択している場合はis_home()は常にfalseとなる。
function easiestwp_front_page_template($template) {
    return is_home() ? '' : $template;
}
add_action('frontpage_template', 'easiestwp_front_page_template');
```

# 設定値の使用

front-page.php

```php
<?php 
// 設定値の有無を確認
if (get_theme_mod('front_page_content')) {
    // 投稿内容を取得してsetup_postdata()に引き渡し。
    // これによってthe系の関数等で投稿内容を表示できるようになる。
    // the_post()相当？
    $post = get_post(get_theme_mod('front_page_content'));
    setup_postdata($post);

    // 投稿ページかどうかを判定
    $page_id = get_the_ID();
    if ($page_id === (int) get_option('page_for_posts')) {

        // 投稿ページなら最新の投稿内容を自力で取得する必要がある
        // setup_postdata()で設定した投稿内容にはダミーの固定ページの内容しか入っていない？
        $blog_posts = new WPQuery(array(
            'post_per_page' => 5,
            'post_type' => 'post',  // 投稿タイプの指定
            'post_status' => 'publish',
            'no_found_rows' => true,  // MySQLのFOUND_ROWS()を実行するか否か。実行すれば行数が取得できる。ページャー用
        ));
        if ($blog_posts->have_posts()) {
            while ($blog_posts->have_posts()) {
                $blog_posts->the_post();
?>
    <!-- ここに記事を表示するHTML+PHPコード -->
<?php
            }
        }

    } else {
        // 投稿ページでなければsetup_postdata()で設定した投稿の内容を表示
        the_content();
    }
?>
  
<?php 
    // setup_postdata()で設定した投稿内容をリセットする。
    // setup_postdata()が設定したグローバル変数の開放？
    wp_reset_postdata();
} 
?>
```