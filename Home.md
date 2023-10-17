Welcome to the shortcode-like-button-plugin wiki!

**PHP**

プラグイン情報:
プラグイン情報（プラグインの名前、説明、バージョン、作者など）はプラグインファイルの冒頭に配置されています。

スクリプトのエンキュー:
custom_like_button_enqueue_scripts 関数はWordPressにスクリプトを読み込むように指示します。この部分では、jQueryとカスタムスクリプトが読み込まれ、また、wp_localize_script 関数を使用してスクリプト内のデータが提供されています。

ショートコードの処理:
custom_like_button_shortcode 関数では、ショートコード [custom_like_button] の処理を行います。この部分でいいねボタンが生成され、いいねの数が表示されます。また、投稿のIDを取得し、カウントを初期化します。

ショートコードの登録:
add_shortcode 関数を使用して、ショートコード [custom_like_button] を custom_like_button_shortcode 関数に関連付けています。

AJAX処理:
いいねボタンのカウントを増やすためのAJAX処理が increment_likes 関数で定義されています。この部分では、セキュリティチェックが行われ、カウントが増やされて、新しいいいねの数が返されます。また、wp_ajax_increment_likes および wp_ajax_nopriv_increment_likes を使用して、AJAXアクションを登録しています。

カウントの初期化:
init_like_count 関数は投稿のカウントを初期化します。wp フックでこの処理が実行されます。
