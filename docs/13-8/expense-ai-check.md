先に解決したい食い違い

1. 差し戻し理由をどこで入力するかが一致していません。
   画面項目定義では、理由は「差し戻された申請を書き直すときだけ表示」とあります。一方、入力チェック表ではSC-05の理由を「差し戻すときは必須」としています。ワイヤーフレームのSC-03には理由の表示欄がありますが、承認者が理由を入力する欄は見当たりません。承認者が入力する場所と、申請者が見る場所を決める必要があります。
   [画面項目定義 (line 8)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-screen-items.md:8)・[入力チェック表 (line 8)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-input-check.md:8)・[ワイヤーフレーム](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-wireframe.png)
2. 誰の申請が、どの承認者の一覧に出るかが未確定です。
   確認事項Q-01が未回答ですが、画面一覧には「自分あて」の申請を表示するとあります。テーブル定義には承認者かどうかを示す項目はありますが、申請者と承認者の担当関係をどう登録・保持するかは見当たりません。Q-02の「承認者本人の申請を誰が見るか」も未回答です。
   [確認事項リスト (line 3)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-questions.md:3)・[画面一覧 (line 6)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-screen-list.md:6)・[テーブル定義 (line 3)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-table.md:3)
3. ロールごとにできる操作が資料間で揺れています。
   機能一覧ではF-01の利用者は申請者ですが、権限マトリクスでは承認者も申請できます。F-02の申請状況確認も、機能一覧では申請者のみ、権限マトリクスでは申請者・承認者の両方です。F-05は状態遷移表では「出した本人だけ」ですが、権限マトリクスでは両ロールに△が付いています。承認者も自分の経費を申請できるのか、承認者も申請状況を確認できるのかをそろえたいです。
   [機能一覧 (line 4)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-feature-list.md:4)・[権限マトリクス (line 4)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-permission-matrix.md:4)・[状態遷移表](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-state-table.md)
   実装前に確認・補足したい点

- 入力ルールに未確認の想定があります。 用途100文字、差し戻し理由200文字は設計側で決めた数字だと書かれていますが、確認事項リストにはありません。立替日の未来日不可、金額は1円以上、5万円が税込かどうかも、仕様の根拠や確認状況を明確にしたいです。
  [入力チェック表 (line 4)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-input-check.md:4)・[確認事項リスト (line 7)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-questions.md:7)
- 申請一覧・申請詳細画面の項目が足りません。 ワイヤーフレームは申請作成画面だけで、申請者の一覧や承認者の一覧・詳細の表示項目、差し戻し操作のUIが定義されていません。画面一覧と画面項目定義を対応させる必要があります。
  [画面一覧](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-screen-list.md)・[画面項目定義](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-screen-items.md)
- API-02・API-03の詳細がありません。 一覧・詳細で誰の申請を返すか、申請中だけか全状態か、403と404をどう使い分けるかが分かりません。API-04は申請者の再提出と承認者の判断を同じPUTにまとめていますが、役割ごとの条件や送信内容の形が必要です。
  [API設計書 (line 4)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-api.md:4)
- 再申請時に差し戻し理由や判断記録をどう扱うかが未定義です。 再申請で状態は「申請中」に戻りますが、前回の理由・承認者・判断日時を残すのか消すのか、再度差し戻された場合に前の理由を履歴として見せるのかが決まっていません。現在のテーブルには理由を1つ保存する欄だけがあります。
  [状態遷移表](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-state-table.md)・[テーブル定義 (line 23)](/Users/andoyuko/laravel-practice/laravel-practice/docs/13-8/expense-table.md:23)
  最初に、①差し戻し理由の入力・表示場所、②承認者への割り当て方法、③ロール権限、④未確認の入力ルールを決めると、画面・API・テストの設計もそろえやすくなります。
