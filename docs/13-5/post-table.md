posts(投稿)

|カラム名|データ型|制約|説明|
|id|BIGINT|PRIMARY KEY, AUTO_INCREMENT|投稿を1件ずつ区別する番号|
|user_id|BIGINT|NOT NULL,FOREIGN KEY|誰が書いた投稿か|
|category_id|BIGINT|NOT NULL,FOREIGN KEY|どのカテゴリーに属するか|
|title|VARCHAR(255)|NOT NULL|投稿のタイトル|
|comment|TEXT|NOT NULL|投稿の本文|
|created_at|TIMESTAMP|-|日付と時刻|登録した日時|
|updated_at|TIMESTAMP|-|最後に書き換えた日時|
