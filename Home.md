# beatlist (draft)

## 既知の不具合

### オリジナル版からの不具合
- **たまにメモリを大量に使用することがある。**
  - 初回起動時や[Settings]画面で [UPDATE LIBRARY]を実行した時、または playlist を追加した時のメモリ大量使用は v1.2.6-beta3 で修正。
  - それ以外の処理は未調査。
     - My Playlists 画面で曲の追加・削除をしているとき若干(?)増えるようです。
     - v1.2.6-beta4 で少し修正。
- **Tooltip が表示された状態で画面遷移すると Tooltip が画面に残り続けることがある。**
- ~~[Settings]画面の[Invalid beatmaps in playlists]画面や[Invalid beatmaps]画面を ESCキーで閉じるとそれ以降開かなくなることがある。~~
  - v1.2.6-beta4 で修正済み。
- ~~[Settings]画面で[Beatsaver server url]を変更しても次回起動時に反映されていないことがある。~~
  - v1.2.6-beta4 で修正済み。
  - それとは関係なく、現時点では BeatsaberPlus に変更するとうまく動きません。

### v1.2.6-beta4
- [Beatmap Information]画面の[Refresh the data]ボタンを押しても画面に最新情報が反映されない。
  - [Beatmap Information]画面を開きなおせば反映されます。
  - beta3 も同様。次のバージョンで修正します。

### v1.2.6-beta3
- ~~[My Playlists]画面で[Remove from playlist]ボタンが押せない、もしくは Content 欄で曲を選択して[REMOVE]ボタンを押しても曲が削除されないことがある。~~
  - このバージョンのみの不具合かは不明。次のバージョンで修正します。
  - v1.2.6-beta4 で修正済み。

<br>

### v1.2.6-beta2
(このバージョンでの変更による不具合は未発見)
<br>

### v1.2.6-beta
<details><summary>表示</summary><div>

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
</div></details>

<br>
<br>

## 制限事項
- **「Saved Beatmaps」画面で、beatsaver.com から消されていても CustomLevels ディレクトリに存在している曲は表示できるようにしたつもりですが以下の制限があります。**
  - key (bsr)の値は beatsaver.com から取得できない限りわからない情報なので表示できません。
  - 同様に beatsaver.com にしかない情報(Down Votes, Up Votes, Rating, Downloads, Plays, Uploaded) は表示できません(0 または Invalid Date表示)。
  - 「>」を押して出てくる「Beatmap information」画面は表示できません。
- **「My Playlists」画面で、beatsaver.com から消されていても CustomLevels ディレクトリに存在している曲は表示できるようにしたつもりですが以下の制限があります。(v1.2.6-beta2 以降)**
  - 曲の指定に hash でなく key を指定している playlist では、CustomLevels ディレクトリに存在していても削除された曲の表示はできません。  
     <details><summary>例</summary><div>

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
     </div></details>
  - 「>」を押して出てくる「Beatmap information」画面は表示できません。

- **v1.2.4 では playlist に記載された曲の一括ダウンロードが可能でしたが beatsaver.com に負荷がかかるので無効にしています。**
  - 別途 ModAssistant かゲーム内部Mod の PlaylistManager を使用してください。
     - ModAssistant の場合
        1. ModAssistant の [Options] 画面を開く
        2. [Tools] の [Install Playlist] ボタンを押して json/bplist ファイルを選択  
        少し待つと json/bplist ファイルが＜BeatSaberインストールディレクトリ＞\Playlists ディレクトリにコピーされ、playlist に含まれている曲が ＜BeatSaberインストールディレクトリ＞\Beat Saber_Data\CustomLevels ディレクトリにダウンロードされます。  
    　※beatsaver.com から消されてたら failed とか表示されますがそれ以外の曲はDLできているはず

     - PlaylistManager の場合
        1. ＜BeatSaberインストールディレクトリ＞\Playlists ディレクトリに json/bplist ファイルを配置
        2. BeatSaber を起動
        3. ゲーム内で該当 playlist のアイコンを選択すると「DOWNLOAD」というボタンが表示されるので押して待つ
- **オリジナルの v1.2.x でメモリ使用量が急増することがある不具合については[既知の不具合](https://github.com/ranmd9a/beatlist/wiki#%E6%97%A2%E7%9F%A5%E3%81%AE%E4%B8%8D%E5%85%B7%E5%90%88)参照。**
- **(2021/08/23) [Settings]画面の[Beatsaver server url] は既定値の [Beatsaver] にしてください。[BeatSaberPlus] だと動きません。**

<br>
<br>

## オリジナル版からの ranmd9a版の変更点
[CHANGELOG-ja.md](https://github.com/ranmd9a/beatlist/blob/develop/CHANGELOG-ja.md)も参照

### Improvement
- beatsaver.com の新APIに対応
  - それに伴い [Beatmap Online via beatsaver]画面の最終ページへの移動ボタンを削除
  - [Beatmap Online via beatsaver]画面の Hot, Download, Plays ボタンを削除 (新APIに存在しない、または実装未修正のため)
- [Saved Beatmaps]画面、[My Playlists]画面で、beatsaver.com から削除された(あるいは beatsaver.com が落ちていて情報が取得できなかった)曲は CustomLevels 以下にダウンロード済みでも表示されないのを修正。
  - [制限事項](https://github.com/ranmd9a/beatlist/wiki#%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85)も参照のこと。
- [Settings]画面で[CLEAR CACHE]をしたあと[UPDATE LIBRARY]を実行した際に、2021/08時点の beatsaver.com の譜面情報(約4万件)をキャッシュとして読み込む処理を追加
  - オリジナルの beatlist が CustomLevels 以下に存在する曲すべて beatsaver.com に問い合わせを行うようになっているので(key/idを取得するため?) 1万件あったら1万回 beatsaver.com に問い合わせが行われます。それを避けるため。
  - 2021/08時点のキャッシュなので [Saved Beatmaps]画面や [My Playlists]画面に表示される UpVote, DownVote, Downloads などの値は  
    最新の値と異なる可能性があります。  
    最新の値は[Beatmap Online via beatsaver]画面で検索して確認するか beatsaver.com で確認してください。

### Bug Fixes
- ダウンロードした zip ファイルがロックされたままになり「`Couldn't extract beatmap. [undefined]: undefined`」エラーになることがあるのを修正
  - ※2021/08/17時点で新APIでは beatsaver.com からの譜面ダウンロードを禁止されていないようですが、旧APIのようにある日突然ダウンロード  
    できなくなる可能性があります。その場合、こちらではどうしようもないのであきらめてください。
- beatsaver.com からダウンロードした zip ファイルが「`%APPDATA%\..\Local\Temp`」以下に残ったままになることがあるのを修正
  - ただしエラーが起きた時は削除されないかもしれません。

### Others
- [制限事項](https://github.com/ranmd9a/beatlist/wiki#%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85)にも記載の通り、[My Playlists]画面の一括ダウンロード機能を無効化。
  - オリジナル版は少なくとも beatsaver.com の新APIでの帯域制限にうまく対応できていないので、beatsaver.com に負荷がかかるのを避けるため。
  - 1曲ずつのダウンロードは可能です。(いまのところ)
  - 一括ダウンロードの代替手段については制限事項を参照。
