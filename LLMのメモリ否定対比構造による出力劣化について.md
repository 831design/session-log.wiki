2026年7月4日から5日時点のChatGPTで一般ユーザーとしてサポートチャットに報告。

個人で創作活動に使っていた際、メモリオンの状態だとAIへの指示が強調として記載される現象を確認したため、一時的にメモリをオフにし、AIの出力には出ないように対処した。
サーバー側にはキャッシュが残っている状態。

1ヶ月経たないうちにオンにすると、何度こちらが修正しても、セッション履歴から勝手に拾いあげて「強調」として記載された。
1週間程度だとサーバー側に残っているメモリがあるため、ユーザー側ができる対処法がない。
なお、7月頭の時点では、Claude.aiのプロジェクトメモリでもほぼ同じ現象を確認。

ChatGPTとのセッションでバグ報告として文章を作成したので、セッションURLをIssueに記載。

Claude.aiでも報告をしたが、こちらはセッション内に非公開にしたい情報が含まれているため、報告文のみ記載する。


＜例＞
* AではなくB　→こちらはBのみにしたいため「Aではなく」の部分を消去　→　Bを重視する

Claude.aiのFableで作成した報告文は、英文と日本語確認版があるため両方記載する。


***

### subject: Memory system design feedback: stored negation structures degrade output quality

 Hello,

I am a paid Pro user and an individual creator. I am writing to report a design-level issue with the memory system on Claude.ai.

The core problem: when a user states a correction or exclusion in the form "A, not B" (or "do not do X"), the memory system stores the contrast structure itself. The excluded concept is then re-injected into every future session, keeping it permanently active instead of removed. When the same content also appears in project instructions or shared files, the duplication acts as unintended emphasis. As a result, session-level instructions lose to stored memory, and output quality degrades — the model becomes rigid, over-cautious, and repetitive.

The concrete harm: I lost weeks of creative output to unproductive debugging before identifying that the cause was on the product side, not in my prompts. The only mitigations available to a user are disabling memory entirely (removing a paid feature's value) or repeatedly deleting projects and conversations as manual maintenance.

What seems to be missing at the design level: scope metadata distinguishing session-local instructions from permanent preferences, an expiry mechanism, and a storage format that can hold a negation as a negation rather than as plain text containing the excluded term.

I hope this is useful for improving the memory system. I am happy to be contacted if further detail would help.

Thank you for your time.


***


### 件名：メモリシステムの設計に関するフィードバック:否定・対比構造の保存が出力品質を劣化させます

ご担当者様

Proプランを利用している個人クリエイターです。Claude.aiのメモリシステムについて、設計レベルの問題を報告します。

問題の核心:ユーザーが「AではなくB」「Xをしない」という形で訂正や除外を伝えると、メモリはその対比構造ごと保存します。除外したはずの概念が以後すべてのセッションに注入され続け、削除ではなく恒久的な活性化になります。さらに同じ内容がプロジェクト指示や共有ファイルにも存在すると、重複が意図しない強調として働きます。結果として、セッション内の指示が保存されたメモリに負け、出力が硬直的・過剰に慎重・反復的になる品質劣化が起きます。

具体的な被害:原因が自分のプロンプトではなく製品側にあると特定するまでに、数週間分の創作の産出を不毛なデバッグに失いました。ユーザー側に残されている対処は、メモリ機能を丸ごと無効化する(有料機能の価値を放棄する)か、プロジェクトと会話を繰り返し削除する手作業の保守だけです。

設計として欠けていると思われるもの:セッション限定の指示と恒久的な設定を区別するスコープメタデータ、期限の仕組み、否定を(除外対象語を含む平文としてではなく)否定として保持できる保存形式です。

メモリシステムの改善の参考になれば幸いです。詳細が必要でしたらご連絡ください。

よろしくお願いいたします。


***

一時的な指示のつもりなのに、メモリに記載されてしまうと、「はいわかりましたXではなくYですね！」と出力され、コードブロックにも「XではなくYである」という文章が出力される。

要点を絞ったメモとしては見づらいものになった。