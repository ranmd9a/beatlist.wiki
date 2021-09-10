# Saved Beatmaps

## ヘッダー

<p>
  <img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/saved_beatmaps_header.png" alt="header" width="75%"/>
</p>

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/headers_selection.png" alt="headers selection" width="461px" /></p> | - | テーブルに表示する列を選択します。|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/refresh_icon.png" alt="refresh" width="24px"/></p> | Refresh ボタン | テーブルの内容を再取得します。<br>このボタンを押しても表示されない場合は[Settings]画面から[UPDATE LIBRARY]を実行してください。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/search_box.png" alt="search box" width="208px"/></p> | 検索ボックス | 表示されている曲の検索条件を入力します。 |

## テーブル

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/trash_icon.png" alt="trash" width="24px"/></p> | 削除ボタン | 表示されている曲を CustomLevels ディレクトリから削除します。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/add_playlists_icon.png" alt="add playlists to" width="24px"/></p> | プレイリスト追加/削除ボタン | 表示されている曲を playlist に追加、または playlist から削除するためのダイアログを開きます。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/copy_bsr_icon.png" alt="copy bsr" width="24px"/></p> | BSRコピーボタン | twitch などで配信者のかたにプレイ曲をリクエストする際の BSR をクリップボードにコピーします。 |

## フッター

<p>
  <img src="https://github.com/ranmd9a/beatlist/wiki/images/tips/saved_beatmaps_footer.png" alt="footer" width="75%"/>
</p>

| ボタン/アイコン | 名前(仮称) | 説明 |
|:-:|:--|:--|
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/filter_icon.png" alt="filter" width="24px"/></p> | Filter ボタン | 表示されている列のフィルター条件を指定します。<br>検索ボックスでの条件とは別に絞り込むことができます。<br>注) beatsaver.comから削除された曲は「Key, Up Votes, Down Votes, Rating, Downloads, Uploaded」での絞り込みでは常に抽出されます。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/rows_per_page.png" alt="rows per page" width="162px" /></p> | 1ページあたりの行数 | 1ページあたりの表示行数を選択します。<br>5, 10, 15, 20, 25, 50, 100, all が選択可能ですが all は曲が大量にある場合、色々遅くなります。 |
| <p><img src="https://github.com/ranmd9a/beatlist/wiki/icons/pagination.png" alt="pagination" width="224px" /></p> | ページ表示およびページ移動ボタン | 現在表示している曲の行番号と総曲数の表示、およびページ移動用のボタンです。<br>ボタンは順に、先頭に移動、前のページに移動、次のページに移動、最後に移動、です。 |

### フィルター例
| 項目名 | 入力例 | 抽出されるデータ |
|:--|:--|:--|
| Song Name/Artist/Mapper | NIGHT | 該当項目に "NIGHT" を含む曲<br>※大文字小文字の区別なし |
| Difficulties | Easy のみ暗転 | Easy以外のいずれかの難易度を持つ曲(Easyのみの曲は表示されない) |
| Down Votes/Up Votes/Downloads | From: 10, To: 100 | 10以上、100以下の曲 |
| Plays | - | 現在 beatsaver.com 側で集計されておらず常に 0 なので条件指定しても無視されます。 |
| Rating | From: 0.5, To: 0.8 | 50%以上、80%以下の曲 |
| Uploaded | From: 2021/02/01,<br>To: 2021/02/28 | 2021/02/01 0:00 (GMT) から 2021/02/28 0:00 (GMT) までにアップロードされた曲(※2021/02/28 23:59までではない)。<br>※各曲の Uploaded に表示されている日付は現地時間に変換されていますが、絞り込みはGMTで行っている模様。<br>なので「From: 2021/04/01, To: 2021/04/02」だと抽出される曲は日本時間なら 2021/03/31 15:00 から 2021/04/01 15:00 までにアップロードされた曲になります。 |
| Key, Hash | 2b | 該当項目に "2b" を含む曲<br>※大文字小文字の区別なし |
