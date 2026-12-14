# 作って学ぶ TSF4 Preview API

プロセス分離が進んでいないと思われがちな Windows の IME 実装ですが、1st party IME に関しては既に分離が完了しています (TSF3)。

この仕組みは長らく非公開 API という状態が続いていましたが、2025 年 7 月 公開の [Windows SDK 10.0.26100.4654](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/release-notes#build-100261004654) で `Windows.UI.Input.Preview.Text` としてついに姿を現しました (TSF4)。

同 API は Limited Access Feature に分類され (2026年12 月時点) 、使用するには Microsoft への届け出と許可が必要です。
とはいえ 25 年ぶりぐらいの Windows IME API の大更新です。手元で今すぐ何か試してみたいという方もいらっしゃるでしょう。
そこでお勧めしたいのが、公開済みの API (TSF1) の上に `Windows.UI.Input.Preview.Text` と同型の API を再実装してみるという実験です。作ってみる過程で、プロセスをまたぐテキスト編集の何が難しいのかが良く分かりますし、うまく動けば TSF4 の一般リリースを待つことなく自作 IME を新しいテキスト編集モデルの上で構築することも可能になります。

という流れから、お手元の Coding Agent と気軽に実験を始められるサンプルプロンプトを用意してみました。
面白い実験結果が得られたら、ぜひ fork の形で研究結果を公開したり、自作の IME への統合に挑戦してみてください。

追加課題として、Chromium の改良や、Android IME API の改良につながるサンプルプロンプトも載せておきました。あわせてお楽しみください。

> [!NOTE]
> 以下のプロンプトですが、Antigravity では明示的な `/swarm` モードでの実行に向いているかもしれません

### 想定環境

 * Windows 向け C++ 開発環境が導入済み
 * Windows 向け C# 開発環境が導入済み
 * 最新 Windows SDK が導入済み
 * Coding Agent が導入済み

## 第一段階

以下のプロンプトを Coding Agent に丸投げしてみてください。

```
このリポジトリでは、TSF1 API の上に実装されたDLLを用いて、TSF4のテキスト編集プロトコルの独自実装を試みることで、OOP型のIMEで重要なリモートテキスト編集プロトコルの知見を高めることを目的としています。

背景としては [docs/tsf3_tsf4.md](docs/tsf3_tsf4.md) となります。なお、この文章はカレントディレクトリが github.com/ciceroaware/tsf4-experiment-guide またはその fork であることを想定して書かれました。プロンプトだけ貼り付けられている場合は、[オリジナルの該当ファイル](https://github.com/ciceroaware/tsf4-experiment-guide/blob/main/docs/tsf3_tsf4.md) で代用してしてください。

参照されている "Remote Desktop Protocol: Text Input Virtual Channel Extension" は、以下のページで PDF および DOCX 方式で公開されています。機械処理しやすい方を参照してください。
 * https://learn.microsoft.com/en-us/openspecs/windows_protocols/MS-WINPROTLP/e36c976a-6263-42a8-b119-7a3cc41ddd2a
`Windows.UI.Input.Preview.Text` に関して、ローカルの Windows SDK により新しい定義が見つかった場合、新しい方を優先してください。

C++ を用いる場合のコーディングスタイルは Google スタイルを、C# を用いる場合のコーディングスタイルは Microsoft のものを用いてください。Go や Python、Rust を用いる場合は言語標準のスタイルで問題ありません。

まずは、TIP DLL を用いずに、テスト用の C++ アプリと、変換サーバーに相当する C# アプリの間の通信という形で、TSF1 ベースのアプリケーションと、TSF4 の非同期処理 API の上に書かれた変換サーバープロセスの間を埋める実装について独自の研究・検証を行います。
クライアントアプリと exe サーバーの間の通信方式は、双方向パイプ通信といった低レベルのプロトコルの上に作ることで、本質的な制約を独自に検証しやすくしましょう。`tsf3_tsf4.md` で引用されていた TSF3 ベースのリモートデスクトッププロトコルの例にあるように、本質的には同一マシン制約のないプロトコルになるはずです。一本の通信路の上に疑似的な多重化された通信路を実装するのも本質的には可能でしょう。いずれにせよ TIP DLL への移植時には、互換性および安定性上の理由からCOMやWinRTといった重いライブラリを任意のプロセスに持ち込むのを避ける必要があります。
TSF1 ランタイムに強制される TextStore および EditSession の制約を取り込むため、テスト用 C++ アプリは完全な TextStore を備えた TSF-aware なアプリケーションとして作りましょう。その上で、「仮に TIP DLL を用いて変換サーバーに通信するとしたらどうなるか」という制約下でプロトコル設計、`EditSession` 実装、通信、および変換サーバーの実装とテストを行ってください。実装にあたっては、以下の点に注意してください。

 * 最終的な TIP DLL は、さまざまなスタイルで実装されたアプリケーションおよび TextStore に対応する必要がある
   * 例えば Mozc の `TipTransitoryExtension::AsFullContext` の実装にある3分類を参照のこと
   * https://github.com/google/mozc/discussions/1472 にあるように、同期 EditSession 不可のキーイベントハンドラで `pEaten` をどう扱うか?
   * https://github.com/google/mozc/issues/1415 にあるように、`OnTestKeyDown` は呼ばれないケースもある
 * TSF Runtime により保証される動作もある
   * 非同期 `ITfContext::RequestEditSession` と同期 `ITfContext::RequestEditSession` は順序が逆転しうる
     * https://learn.microsoft.com/en-us/windows/win32/api/msctf/nf-msctf-itfcontext-requesteditsession#remarks
   * 複数の非同期 `ITfContext::RequestEditSession` は、TSF Runtime がキューイングし、一回のドキュメントロックでまとめて処理される
 * TIP DLL にも自由度はかなりあり `EditSession` 外でも以下のようなことが可能
   * バックグラウンドスレッド作成
   * TSF からのコールバックを起点としたコード実行
   * メッセージ処理用 Window を作成し Win32 メッセージ経由でタスク実行 (`WM_TIMER` 等)
   * パフォーマンス上のプロトコル自由度:
     * ユーザーが不満に感じない範囲での EditSession 中のタイムアウト付きブロッキング IPC
     * キーイベント確認直後 EditSession をまたずに投機的にキーイベントを変換サーバーに送信
 * TSF4 由来の非同期処理で新たに生まれる実装自由度については未知数
   * API のシグネチャ上許される処理を、どのような実装に対応させるか?
 * 変換サーバー視点では、「にほん」→「日本」を越えた様々な処理が必要になる
   * 周辺文字列に基づいたより高度な変換処理
     * 周辺文字列だけを先に得ることによる投機的高速化
   * 複数文節対応、特定文節のみの候補差し替え、先頭文節のみ確定 (部分確定)
   * 確定取り消し、再変換
   * アプリケーション由来の非自発的コンポジション中断

最終成果物はソースコードと英語による技術文章となることを念頭においておいてください。途中の発見や中間で得られた定理などは記録しておくと技術文章執筆時の資料として役立つかもしれません。あとで最適化が見込める部分の単純な速度ベンチマークより、レイテンシとエラーレートの関係の定式化、システムの健全性、理論限界の導出といった側面から、現状のPreview APIの評価や改善案などを議論したいと思います。

英語で詳細をまとめたのち、日本語でその解説を行ってください。
```

## 第二段階

以下のプロンプトを Coding Agent に丸投げしてみてください。

```
実際に動く TIP DLL の作成を含む end-to-end 実験には、https://github.com/ciceroaware/tip で公開されている `tip` コマンドを用い、初回・最後のみの管理者権限操作を行い、それ以外は通常権限で開発・実験を行いましょう。https://github.com/ciceroaware/tip/blob/main/skills/tip/SKILL.md も必要に応じて参照してください。

まずスタブとなる TIP DLL の作成を C++ で行い、`tip` コマンドで登録を行います。管理者権限の承認は人間が行えます。`tip` コマンドをインストールする前に、その出自と、なぜ一部の操作に管理者権限が必要なのかの説明を行ってください。

登録が終わったら、管理者権限なしで開発ループが回せるはずです。先ほどつくったプロトタイプをもとに、自由に議論を進めてください。

今回も、最終成果物はソースコードと英語による技術文章となることを念頭においておいてください。途中の発見や中間で得られた定理などは記録しておくと技術文章執筆時の資料として役立つかもしれません。あとで最適化が見込める部分の単純な速度ベンチマークよりは、レイテンシとエラーレートの関係の定式化、健全性や完全性の証明、理論限界の導出といった理論的側面から、現状のPreview APIの評価や改善提案などを議論したいと思います。

英語で詳細をまとめたのち、日本語でその解説を行ってください。
```

## 発展研究 1

以下のプロンプトを Coding Agent に丸投げしてみてください。

```
Chromium も、ブラウザプロセスとレンダラープロセスの間でスナップショットベースの協調的テキスト編集を行っています。(Windows 版ではさらに `TsfTextStore` との間でも)。Chromium 独自の制約に注意しつつ、これまでに得られた知見からなにかフィードバックできるアイディアはないか探索してください。
```

## 発展研究 2

以下のプロンプトを Coding Agent に丸投げしてみてください。

```
Android の IME API は、`InputConnection#getHandler()` や `EditorInfo#getInitialSurroundingText()` といった細かい改良こそ行われてきましたが、リリース直後から存在する `InputConnection#beginBatchEdit()`, `InputConnection#commitText()`, `InputConnection#getSurroundingText()` といった API は当初のセマンティクスを保ったままとなっています。

アプリケーション側は `InputConnection` の仕様を維持したまま、`InputMethodService` により優れたテキスト編集 API を公開できるでしょうか? これまでに得られた知見からなにかフィードバックできるアイディアはないか探索してください。必要に応じて、AOSP の `frameworks/base` や CTS の IME 関係のテストのコミット履歴を参照し、`InputConnection` のプロセス間通信層の変更がどのような互換性問題に直面したかも調査すると良いでしょう。
```
