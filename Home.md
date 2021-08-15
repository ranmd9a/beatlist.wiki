# beatlist (draft)

## 既知の不具合
### v1.2.6-beta2
(未発見)
<br>

### v1.2.6-beta
- **「Beatmap Online via beatsaver」画面で ![Search](https://github.com/ranmd9a/beatlist/wiki/images/search.png)(Search) ![Latest](https://github.com/ranmd9a/beatlist/wiki/images/latest.png)(Latest)で検索した場合、固定で 1-200件のデータが常にある想定にしている。**  
  ※beatsaver.com の仕様変更で検索結果の件数が取れなくなったため。暫定対応としてそういう挙動にしています。
  - 検索結果が何万件とあったとしても10ページ目までしか表示できません。
  - 検索結果が17件とかしかなくても10ページ目までページ移動できてしまいます。
  - 次のバージョンで修正します。→ v1.2.6-beta2 で修正済

- **「Beatmap Online via beatsaver」画面で検索ボックス![SearchBox](https://github.com/ranmd9a/beatlist/wiki/images/searchbox.png)の×ボタンを押して検索文字列を削除すると、**  
  **それ以降検索ボックスが空にも関わらず "null"という文字列で検索が行われる。**
  - 次のバージョンで修正します。→ v1.2.6-beta2 で修正済
  - いったん beatlist を終了して開きなおすと元に戻ります。

- **「Beatmap Online via beatsaver」画面で検索ボックスが空の場合、![Latest](https://github.com/ranmd9a/beatlist/wiki/images/latest.png)(Latest) を指定していても ![Search](https://github.com/ranmd9a/beatlist/wiki/images/search.png)(Relevance)での検索結果が表示されることがある。**
  - 次のバージョンで修正します。→ v1.2.6-beta2 で修正済

- **playlist に beatsaver.com から取得できない曲が含まれている場合、「Settings」画面の「xx beatmaps inside some playlists are invalid.」にエラーとして記録されるが、それが2重にカウントされている。**
  - 次のバージョンで修正します。→ v1.2.6-beta2 で修正済

- **「My Playlists」画面で playlist を選択し、それに含まれる曲の一覧を表示した場合、beatsaver.com から消された曲は CustomLevels ディレクトリに存在していても表示されない。**
  - v1.2.5 で修正したつもりでしたがバグってました。
  - 次のバージョンで修正します。→ v1.2.6-beta2 で修正済
  - 下記制限事項も参照のこと。

## 制限事項
- **「Beatmap Online via beatsaver」画面で ![Search](https://github.com/ranmd9a/beatlist/wiki/images/search.png)(Search)を選択して検索を実行し、2ページ目に移動すると**  
  **1ページ目に出ていた曲が再度出てくることがありますが、それは beatsaver.com の仕様のようです。(2021/08/14時点)**
  - beatsaver.com でソート方法を「Relevance」にして検索し画面をスクロールさせると、同様に同じ曲が出てきます。
  - ![Latest](https://github.com/ranmd9a/beatlist/wiki/images/latest.png)(Latest)を選択してから検索すると大丈夫のようです。
- **「Saved Beatmaps」画面で、beatsaver.com から消されていても CustomLevels ディレクトリに存在している曲は表示できるようにしたつもりですが以下の制限があります。**
  - key (bsr)の値は beatsaver.com から取得できない限りわからない情報なので表示できません。
  - 同様に beatsaver.com にしかない情報(Down Votes, Up Votes, Rating, Downloads, Plays, Uploaded) は表示できません(0 または Invalid Date表示)。
  - 「>」を押して出てくる「Beatmap information」画面は表示できません。
- **「My Playlists」画面で、beatsaver.com から消されていても CustomLevels ディレクトリに存在している曲は表示できるようにしたつもりですが以下の制限があります。(v1.2.6-beta2 以降)**
  - 曲の指定に hash でなく key を指定している playlist では、CustomLevels ディレクトリに存在していても削除された曲の表示はできません。  
     **OK**
     ```json
      {
          "songName": "xxxx",
          "hash": "e88b93c321add01fb43e8b1a705ee3eac17a8fbb"
      },
     ```
     **NG**  
     ※key は beatsaver.com にしかないので beatsaver.com から削除されているとローカルにある曲と紐づけできず表示できない
     ```json
      {
          "songName": "xxxx",
          "key": "2ccb"
      },
     ```
  - 「>」を押して出てくる「Beatmap information」画面は表示できません。

- **v1.2.4 では playlist に記載された曲の一括ダウンロードが可能でしたが beatsaver.com に負荷がかかるので無効にしています。**
  - 別途 ModAssistant かゲーム内部Mod の PlaylistManager を使用してください。
     - ModAssistant の場合
        1. ModAssistant の [Options] 画面を開く
        2. [Tools] の [Install Playlist] ボタンを押して json/bplist ファイルを選択  
        少し待つと json/bplist ファイルが＜BeatSaberインストールディレクトリ＞\Playlists ディレクトリにコピーされ、  
        playlist に含まれている曲が ＜BeatSaberインストールディレクトリ＞\Beat Saber_Data\CustomLevels ディレクトリにダウンロードされます。  
    　※beatsaver.com から消されてたら failed とか表示されますがそれ以外の曲はDLできているはず

     - PlaylistManager の場合
        1. ＜BeatSaberインストールディレクトリ＞\Playlists ディレクトリに json/bplist ファイルを配置
        2. BeatSaber を起動
        3. ゲーム内で該当 playlist のアイコンを選択すると「DOWNLOAD ALL SONGS」というボタンが表示されるので押して待つ
