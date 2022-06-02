Welcome to the MapDungeon wiki!

## 開発フロー
1. `git pull`する
2. GitHub の issues からアサイン済みの issue を確認する
3. 着手する issue を 1 つ決めて、assign する、self-assign でよい
4. 該当 issue 専用のブランチを作成する
   - ブランチの命名規則に明確なルールはありませんが、特にこだわりがなければ、 `<issue番号>-<変更内容を端的に表現する語句>` （e.g. `34-problems-page`） を推奨します。
   - e.g. `git switch -c 34-problems-page`
4. 何らかの変更を加えてコミットする
   - ステップ 7 のように PR タイトルの書き方にはルールがありますが、コミットメッセージの書き方にはルールがありません。
   - コミットの粒度も自由ですが、細かく記録しておいたほうが、巻き戻しが容易になって安心です。
   - e.g. `git add -A && git commit -m "Implementing problems page"`
5. 完成前であっても、作成したブランチをリモートリポジトリ(GitHub)にプッシュする
   - e.g. `git push origin 34-problems-page`
6. GitHub 上で該当ブランチの Pull request (PR) を作成する。
    - push したら、なるだけ早く作成してください（未完成でも）。
   - 早期に PR を作っていただくと、他の開発者が助言を与えやすくなります。
7. PR のタイトルを [Conventional Commits](https://www.conventionalcommits.org/ja/v1.0.0/) に準拠させる。
   - PR のタイトルの先頭に、機能追加・改良の場合は `feat:` 、バグ修正の場合は `fix:` 、テストの追加・改良・修正の場合は `test:` などを追記します。
   - Squash & Merge でマージするため、コミットは Conventional Commits に従う必要はありません。（従っても構いません。）
   - **未完成、作業中ならば PR のタイトルの先頭にさらに `WIP ` を追記します。**
     - 例. `WIP feat: implement the problems page`
8. 変更・コミット・プッシュを繰り返す
9. 完成したら、他の開発者にレビューをリクエストする。
   - PR のタイトルに `WIP ` が付いているならばそれを削除する。
   - PR に `review requested` ラベルを付与する。
   - Code Owners 以外の、類似タスクに従事する開発者 1 名をレビュアにアサインする。
   - PR のコメント欄で、Code Owners 全員とレビュアにアサインした 1 名に向けたメンションを付けて、レビューを依頼する旨をコメントする。
10. 誰かから指摘を受けたら、変更・コミット・プッシュを行う
11. 指摘への対応が終わったら、再レビューを依頼する
12. ~~みんな~~最低1人 から Approve を受けたら該当 issue は完了
13. PR をマージする。

## issueの記法
- 別issueが終わるまで着手できないissueの場合は、文頭に`after #n`のように書く
   - e.g. `after #12`

## pull requestの記法
- 対応するissueに対して、文頭に`close #n`と書く
   - e.g. `close #12`
   - このように記述すると、mergeしたときに自動的に当該issueをcloseしてくれる