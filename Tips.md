# ■ Saved Beatmaps

## ヘッダー

<p>
  <img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/saved_beatmaps_header.png" alt="header" width="75%"/>
</p>

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/headers_selection.png" alt="headers selection" width="461px" /></p> | - | テーブルに表示する列を選択します。|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/refresh_icon.png" alt="refresh" width="24px"/></p> | Refresh ボタン | テーブルの内容を再取得します。<br>v1.3.8以降ではダウンロード日時も再取得します。<br>このボタンを押しても表示されない場合は[Settings]画面から[UPDATE LIBRARY]を実行してください。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_box.png" alt="search box" width="208px"/></p> | 検索ボックス | 表示されている曲の検索条件を入力します。 |

## テーブル

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/trash_icon.png" alt="trash" width="24px"/></p> | 削除ボタン | 表示されている曲を CustomLevels ディレクトリから削除します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/add_playlists_icon.png" alt="add playlists to" width="24px"/></p> | プレイリスト追加/削除ボタン | 表示されている曲を playlist に追加、または playlist から削除するためのダイアログを開きます。 |
| (～v1.3.7)<br><p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/copy_bsr_icon.png" alt="copy bsr" width="24px"/></p>(v1.3.8～)<br><p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/twitch_icon.png" alt="copy bsr" width="24px"/></p> | BSRコピーボタン | twitch などで配信者のかたにプレイ曲をリクエストする際の BSR をクリップボードにコピーします。 |

## フッター

<p>
  <img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/saved_beatmaps_footer.png" alt="footer" width="75%"/>
</p>

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/filter_icon.png" alt="filter" width="24px"/></p> | Filter ボタン | 表示されている列のフィルター条件を指定します。<br>検索ボックスでの条件とは別に絞り込むことができます。<br>**※検索ボックスに文字を入力していると反映されません。**<br>注) beatsaver.comから削除された曲は「Key, Up Votes, Down Votes, Rating, ~~Downloads~~, Uploaded」での絞り込みでは常に抽出されます。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/rows_per_page.png" alt="rows per page" width="162px" /></p> | 1ページあたりの行数 | 1ページあたりの表示行数を選択します。<br>5, 10, 15, 20, 25, 50, 100, all が選択可能ですが all は曲が大量にある場合、色々遅くなります。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/pagination.png" alt="pagination" width="224px" /></p> | ページ表示およびページ移動ボタン | 現在表示している曲の行番号と総曲数の表示、およびページ移動用のボタンです。<br>ボタンは順に、先頭に移動、前のページに移動、次のページに移動、最後に移動、です。 |

### フィルター例
| 項目名 | 入力例 | 抽出されるデータ |
|:--|:--|:--|
| Song Name/Artist/Mapper | NIGHT | 該当項目に "NIGHT" を含む曲<br>※大文字小文字の区別なし |
| Difficulties | Easy のみ暗転 | Easy以外のいずれかの難易度を持つ曲(Easyのみの曲は表示されない) |
| BPM<br>(v1.4.0以降) | From: 100, To: 150 | BPM が 100以上、150以下の曲 |
| Requirements<br>(v1.4.0以降) | Chroma, NoodleをON | Easy/Normal/Hard/Expert/ExpertPlus の少なくともひとつに Chroma、Noodle が指定されている曲 |
| Download Date<br>(v1.3.8以降)| From: 2022-04-07,<br>To: 2022-04-07 | 現地時間で 2022/04/07 0:00 から 23:59 までにダウンロードした譜面 |
| Playlists | [Not in playlists]: ON | どの playlist にも含まれていない曲 |
| Down Votes/Up Votes| From: 10, To: 100 | 10以上、100以下の曲 |
| ~~Downloads~~ | - | v1.4.0で削除<br>2021年10月末あたりから beatsaver.com の応答が常に 0 になったので絞り込みは無意味です。 |
| ~~Plays~~ | - | v1.4.0で削除<br>現在 beatsaver.com 側で集計されておらず常に 0 なので条件指定しても無視されます。 |
| Rating | From: 0.5, To: 0.8 | 50%以上、80%以下の曲 |
| Uploaded | From: 2021-02-01,<br>To: 2021-02-28 | ■v1.3.7以前<br>2021/02/01 0:00 (GMT) から 2021/02/28 0:00 (GMT) までにアップロードされた曲<br>(※2021/02/28 23:59までではない)。<br>※各曲の Uploaded に表示されている日付は現地時間に変換されていますが、絞り込みはGMTで行っている模様。<br>なので「From: 2021/04/01, To: 2021/04/02」だと抽出される曲は日本時間なら 2021/03/31 15:00 から 2021/04/01 15:00 までにアップロードされた曲になります。<br>■v1.3.8以降<br>2021/02/01 0:00(現地時間) から 2021/02/28 23:59(現地時間) までにアップロードされた曲 |
| Key, Hash | 2b | 該当項目に "2b" を含む曲<br>※大文字小文字の区別なし |

# ■ Beatmap Online via Beatsaver

## ヘッダー

<p>
  <img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/beatmap_online_header.png" alt="header" width="75%"/>
</p>

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_relevance_button.png" width="28px"/></p> | 検索(Relevance) | 関連性順に表示します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_rating_icon.png" width="28px"/></p> | 検索(Rating) | 評価の高い順に表示します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_latest_icon.png" width="28px"/></p> | 検索(Latest) | 新しい順に表示します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_by_key_icon.png" width="28px"/></p> | 検索(Key) | 検索ボックスに入力したKeyの値で検索します。<br>※完全一致 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_by_hash_icon.png" width="28px"/></p> | 検索(Hash) | 検索ボックスに入力したHashの値で検索します。<br>※完全一致 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_filter_icon.png" width="28px"/></p> | フィルター条件 | フィルター条件を指定するダイアログを表示します。白色表示のときは無効、緑色表示のときは有効です。<br>※検索(Key)、検索(Hash)での検索時は無効 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/search_filter_dialog.png" width="170px"/></p> | フィルター条件指定ダイアログ | フィルター条件を指定します。<br><br>**Ranked**: ON にするとランク曲のみ抽出されます。<br>**Full Spread**: ON にすると Easy から Expert+ まですべての難易度が揃っている曲のみ抽出されます。<br>**Chroma, Noodle, Mapping Extensions, Cinema**: ON にするとそれぞれ対応するプラグインを使用している曲のみ表示されます。<br>[Chroma](https://github.com/Aeroluna/Heck)<br>[Noodle Extensions](https://github.com/Aeroluna/Heck)<br>[Mapping Extensions](https://github.com/Kylemc1413/MappingExtensions)<br>[Cinema](https://github.com/Kevga/BeatSaberCinema) |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/nps_filter_dialog.png" width="170px"/></p> | NPS条件指定ダイアログ | NPS (Notes per seconds, 秒間何件ノーツが飛んでくるか) でのフィルター条件を指定します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/uploaded_filter_dialog.png" width="170px"/></p> | アップロード日時条件指定ダイアログ | 譜面がアップロードされた日時でのフィルター条件を指定します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/headers_selection.png" alt="headers selection" width="461px" /></p> | - | テーブルに表示する列を選択します。|

## テーブル

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/add_playlists_icon.png" alt="add playlists to" width="28px"/></p> | プレイリスト追加/削除ボタン | 表示されている曲を playlist に追加、または playlist から削除するためのダイアログを開きます。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/trash_icon.png" alt="trash" width="28px"/></p> | 削除ボタン | 表示されている曲を CustomLevels ディレクトリから削除します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/download_icon.png" alt="download" width="28px"/></p> | ダウンロードボタン | 表示されている曲を CustomLevels ディレクトリにダウンロードします。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/preview_icon.png" alt="preview" width="28px"/></p> | プレビューボタン | 表示されている曲をプレビューするウェブサイトを開きます。 |
| (～v1.3.7)<br><p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/copy_bsr_icon.png" alt="copy bsr" width="24px"/></p>(v1.3.8～)<br><p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/twitch_icon.png" alt="copy bsr" width="24px"/></p> | BSRコピーボタン | twitch などで配信者のかたにプレイ曲をリクエストする際の BSR をクリップボードにコピーします。 |

