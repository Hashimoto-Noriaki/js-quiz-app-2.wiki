### addEventListener
JavaScriptで```ユーザーの操作（イベント）```に***反応する処理を登録するためのメソッド***です。

### window
ブラウザが提供している、***あらゆる機能や情報をまとめた最上位のオブジェクト***です。
JavaScriptでは、***すべてのグローバルな機能（alert、console、setTimeout など）は windowの中に入っています***。

### 例：こういう構造になっている
```js
window.alert();      // アラートを出す
window.console.log(); // コンソール出力
window.setTimeout();  // 一定時間後に実行
window.document;      // HTMLそのもの（DOM）
```

### window は省略できる
```js
alert('正解‼︎'); // OK（実は内部的には window.alert）
```
JavaScript では、グローバルオブジェクトのプロパティ（window.alert など）は省略可能。
だから、普段は alert() だけで済むんです。

### 補足：Node.jsにはwindowがない
window は ブラウザ専用のオブジェクト。
Node.js などサーバーサイド環境では代わりに global を使います。

<img width="822" alt="スクリーンショット 2025-06-15 15 44 46" src="https://github.com/user-attachments/assets/5d89c6ac-b459-4a21-8349-0729da55c864" />





