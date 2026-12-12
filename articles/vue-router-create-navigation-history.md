---
title: "Vue Router 5.7.0の実験的なNavigation APIサポート"
emoji: "🧭"
type: "tech"
topics: ["Vue", "VueRouter", "NavigationAPI", "Web標準"]
published: true
published_at: 2026-12-12 12:00
publication_name: "comm_vue_nuxt"
---

## History APIの次に来た履歴実装

Vue RouterのHTML5モードは、`createWebHistory()` がHistory APIの `pushState` と `popstate` を包む形でページ遷移を扱ってきました。

https://router.vuejs.org/guide/essentials/history-mode.html

ブラウザには、そのHistory APIに代わる[Navigation API](https://developer.mozilla.org/ja/docs/Web/API/Navigation_API)があります。ナビゲーションの開始や傍受、履歴エントリの走査を、同じドキュメントの遷移として扱えるAPIです。2026年1月には[Baseline Newly Available](https://web-platform-dx.github.io/web-features-explorer/features/navigation)になっています。

Vue Router 5.7.0では、このAPIを履歴実装に使う `createNavigationHistory()` がExperimentalとして入りました。[Eduardo San Martin Morote](https://github.com/posva)さん（[@posva](https://x.com/posva)）によるPRです。

https://github.com/vuejs/router/pull/2999

5.7.0はv6前の最後のminorとされていて、リリース告知でも実験的なNavigation API対応が挙げられています。

https://github.com/vuejs/router/releases/tag/v5.7.0

https://x.com/posva/status/2131069242925633751

今回は `createNavigationHistory()` が何を置き換え、どこまで `createWebHistory()` と同じに見えるのかを、実装とE2Eから紹介します。

## `createNavigationHistory` とは何か

`vue-router/experimental` からexportされる履歴アダプタです。安定版の `createRouter()` に渡せます。サーバ設定はHTML5 Historyモードと同じです。

```ts
import { createRouter, createWebHistory, type RouterHistory } from 'vue-router'
import { createNavigationHistory } from 'vue-router/experimental'

const history = (
  'navigation' in window
    ? createNavigationHistory()
    : createWebHistory()
) as RouterHistory

export const router = createRouter({
  history,
  routes: [
    // ...
  ],
})
```

戻り値の型は `EXPERIMENTAL_RouterHistory` です。安定版の `RouterHistory` が持つ `base` と `state` を持たないため、上の例では `as RouterHistory` しています。E2Eでも同じキャストです。実験的ルーターの `experimental_createRouter()` なら、この型をそのまま受け取れます。

ソースのJSDocには、次の制約が書かれています。

- ルーターが使う面だけを実装する
- `router.push()` に渡した `state` は `navigation.currentEntry.getState()` に入る
- `window.history.state` は `null` になる
- ほかのエントリは `navigation.entries()` で見る
- Navigation APIが無いブラウザは非対応なので、`createWebHistory()` へフォールバックする
- `base` に `#` は含められない。ハッシュモードは `createWebHashHistory()` のまま

https://github.com/vuejs/router/blob/v5.7.0/packages/router/src/history/navigation.ts

`base` の初期値は `createWebHistory()` と同じく、引数が無ければ `<base>` 要素か `/` です。

## 基本的な挙動

E2Eでは、同じドキュメントのまま次が確認されています。

- `push` と `replace`
- ブラウザの戻る・進む、および `router.go()`
- `<RouterLink>` のクリック
- `#bottom` のようなフラグメントだけの遷移
- エントリごとのスクロール位置の復元
- ナビゲーションガードが戻る操作を拒否したとき、URLを拒否前へ戻す
- リロード後も、Navigation API側のエントリの `state` が残る

stateの置き場所だけはHistory APIと違います。`{ path: '/foo', state: { a: 1 } }` のように渡した値は `navigation.currentEntry.getState()` から読めます。同じタイミングで `history.state` は `null` です。

https://github.com/vuejs/router/blob/v5.7.0/packages/router/e2e/specs/navigation-history.spec.ts

## `createWebHistory` との違い

| | `createWebHistory` | `createNavigationHistory` |
| --- | --- | --- |
| 土台 | History API | Navigation API |
| export元 | `vue-router` | `vue-router/experimental` |
| stateの場所 | `history.state` | `navigation.currentEntry.getState()`。`history.state` は `null` |
| ハッシュをbaseに含める | `createWebHashHistory` が別 | 含められない |
| 未実装のブラウザ | そのまま使える | 非対応。フォールバックが必要 |
| スクロールとフォーカス | ルーターが管理 | 自前の `navigate` は `scroll` と `focusReset` を `manual` にする |
| 安定性 | 安定したAPI | Experimental |

自前の遷移は `navigation.navigate()` です。`history` オプションに `'push'` か `'replace'` を渡します。URLが変わらない `replace` で `state` だけ更新するときは、`navigation.updateCurrentEntry()` を使います。

戻る・進むでは、対象が現在の履歴の中にあれば `navigation.traverseTo()` です。範囲の外や `go(0)` の再読み込みは、従来の `history.go()` に落ちます。

ルーター以外が起こした戻る・進むと、ハッシュだけの変更は、これまで `popstate` で受け取っていたのと同じくリスナーへ通知します。通知の種類は `NavigationType.pop` です。前後はエントリの `index` の差で決めています。

`navigate()` の `Promise` が `AbortError` 以外で失敗したときは、`location.assign()` か `location.replace()` へフォールバックします。新しい遷移で中断された場合は無視します。

Firefoxでは `navigate()` に渡した `state` がリロードで落ちることがある、とコメントされています。エントリの `id` が変わったときは `updateCurrentEntry()` で書き戻す実装です。E2Eは、リロード後も `state` が残ることを見ています。

## フォーカスはブラウザに任せない

Navigation APIの `NavigateEvent.intercept()` は、遷移後のスクロールとフォーカスをブラウザへ任せられます。`createNavigationHistory()` は、自分が起こした遷移に対して両方を `manual` にしています。コメントには、スクロールとフォーカスはルーターが扱う、とあります。

```ts
event.intercept({ scroll: 'manual', focusReset: 'manual' })
```

ブラウザ標準のフォーカス移動は、この指定では起きません。スクリーンリーダーへページ遷移を伝えることや、遷移先へフォーカスを移すことは、この対応だけでは増えません。そこはこれまで通り、アプリケーション側の仕事です。

スクロールも同様です。`push` の前に現在位置を保存し、進む側の古い位置は捨てます。`scrollBehavior` を渡したE2Eでは、エントリごとに別のスクロール位置へ戻ります。

## 注意点

Experimentalです。v6までに形が変わる前提で見た方がよいと思います。本番の既定にする判断は、まだ早いです。

サーバーには `navigation` がありません。`createNavigationHistory()` はグローバルの `navigation` を直接触るので、SSRのサーバー側はこれまで通り `createMemoryHistory()` を使ってください。切り替えるのはブラウザ側だけです。

`history.state` を直接読んでいるコードは、この履歴実装では値を取れません。Vue Router自身が載せる状態は、Navigation APIのエントリへ移ります。

ソースには、既知のずれも残っています。`go(delta, false)` でリスナーを止めた走査の途中に、別のナビゲーションが入るとURLとルートがずれる、というTODOです。コメントでは、WebKitではその走査が中断され、ChromiumとFirefoxでは遅れてコミットされる、と書かれています。ガードが履歴移動を拒否したあとの復元は、この一時停止でエミュレートしています。ルーターがナビゲーションの復元を自分で持つまでの暫定、という位置づけです。

## ほかのフレームワークでの対応

Vue RouterだけがこのAPIを触っているわけではありません。2026年12月時点で、公開されているリポジトリを読んだ範囲をまとめます。各アプリケーションを起動して確かめた結果ではありません。

| プロダクト | ブラウザのNavigation API |
| --- | --- |
| Angular | Experimental。`withExperimentalPlatformNavigation()` |
| Remix 3 | クライアント遷移のドライバとして使用中。History API版を別途試作 |
| React Router | 議論のみ。本体の履歴実装には未採用 |
| Next.js | 履歴の更新はHistory APIのまま。取りこぼした戻る操作の検知にだけ使用 |
| SvelteKit | 2022年に将来の採用へ言及。履歴の実装はHistory APIのまま |
| Nuxt | Vue Routerに乗る。独自対応は見当たらない |

### Angular

Angularはv21.1から、`withExperimentalPlatformNavigation()` をExperimentalとして公開しています。`provideRouter()` に渡すと、ロケーション戦略がNavigation APIになります。ドキュメントには、本番では使わないように、と書かれています。

プレーンな `<a>` をルーターが横取りしてSPA遷移にできること、スクロールとフォーカスを `manual` と `after-transition` で選べることが利点として挙げられています。`focusReset` は、この機能を有効にしたときだけ効きます。

https://angular.dev/api/router/withExperimentalPlatformNavigation

対応Issueは完了として閉じられています。[atscott](https://github.com/atscott)さんは2026年9月に、experimentalの次はdev previewへ上げる、と書いています。この記事の時点の公開ドキュメントは、まだExperimentalのままです。

https://github.com/angular/angular/issues/53321

### Remix

ここでのRemixは、React Routerへ統合された旧Remixではなく、Remix 3です。`remix@3.0.0-beta.6` の `packages/ui/src/runtime/navigation.ts` は、`window.navigation.navigate()` と `navigate` イベントでフレーム遷移を駆動しています。`navigate()` の `Promise` は、Navigation APIの遷移が終わると完了します。

https://github.com/remix-run/remix/blob/remix@3.0.0-beta.6/packages/ui/src/runtime/navigation.ts

同じファイルには、Safari向けの回避が残っています。サブドメインへの遷移で `canIntercept` が真になること、履歴の走査で `destination.getState()` が `null` になること、2026年8月時点では `precommitHandler` が無いことです。

2026年8月のIssueでは、Navigation APIが外側のドライバであり、`window.navigation` が無い環境向けにHistory APIのドライバを試作する、と書かれています。

https://github.com/remix-run/remix/issues/11749

React Routerのメンテナである[brophdawg11](https://github.com/brophdawg11)さんは、2026年10月に、Remix 3ではNavigation APIを使っているがSafariとFirefoxではまだ不具合が多い、と書いています。

https://github.com/remix-run/react-router/discussions/11046#discussioncomment-19152518

### React Router

React Router本体への提案は、2023年11月からのDiscussionにあります。[ryanflorence](https://github.com/ryanflorence)さんは2024年2月に、実用的になった時点で使う、と書いています。[brophdawg11](https://github.com/brophdawg11)さんは2024年10月に、Safariへ入るまでは本腰を入れにくい、両方の実装を配るとコードが膨らむ、と書いています。

Safari対応のあとの2026年10月の返信は、React Routerへの採用時期ではなく、Remix 3で使ってみて不具合が残っている、という内容です。`createBrowserHistory` は、引き続き `history.pushState` を使う実装です。

https://github.com/remix-run/react-router/discussions/11046

### Next.js

2023年8月に、当時のコラボレータである[dvoytenko](https://github.com/dvoytenko)さんが、`window.navigation` があるブラウザだけで実験的なルーター実装を使う提案を出しています。返信はありません。

https://github.com/vercel/next.js/discussions/54011

canaryのApp Routerは、履歴の追加と置換を `history.pushState` と `history.replaceState` で行い、戻る進むは `popstate` で受けています。その書き込みの直前には、`Use Navigation API if available` というTODOが残っています。外から `pushState` されたときも、Navigation APIがあるなら `navigation.navigate()` を使うよう警告したい、というTODOです。

一方で、ハイドレーション前に戻る進むが起きたかを見る処理だけは、`navigation.activation` と `navigation.currentEntry` の `key` を比べています。ルーターそのものをNavigation APIへ載せ替える実装ではありません。

https://github.com/vercel/next.js/blob/canary/packages/next/src/client/components/app-router.tsx

リポジトリ内の「navigation API」という語は、多くの場合 `next/navigation` のことで、ブラウザのNavigation APIではありません。

### SvelteKit

[Rich Harris](https://github.com/Rich-Harris)さんは2022年7月のIssueで、履歴のstateは不変にしたい、Navigation APIはいずれ採用したい、と書いています。

https://github.com/sveltejs/kit/issues/5478

そのIssueは2026年8月に閉じられました。閉じた理由は、`page.state` と `snapshot` がHistory APIの上に載ったためです。クライアント遷移を `navigation.navigate()` へ切り替える実装や、採用を遅らせると書いた新しいIssueは、今回の調査では見つかりませんでした。

「導入に慎重」という最近の発言としては確認できません。確認できるのは、2022年の「いずれ採用したい」と、2026年までHistory APIのまま履歴機能を足していることです。

### Nuxt

Nuxtのクライアント遷移はVue Routerです。`createNavigationHistory()` をNuxtが既定で有効にする記述は、今回見た公開Issueにはありませんでした。使うなら、Vue Router側で履歴実装を差し替える話になります。

## まとめ

Vue Router 5.7.0で、History APIを包んでいた履歴実装の横に、Navigation API版の `createNavigationHistory()` が実験的に加わりました。`push` や `replace`、戻る・進む、フラグメント、エントリ単位のスクロール復元は、E2Eでは同じドキュメント内の遷移として扱われています。

違うのは状態の置き場所と、Navigation APIが無い環境では動かないことです。ほかのフレームワークも、Experimentalで載せるもの、Remix 3のようにドライバへ使っているもの、議論のままのものに分かれています。`vue-router/experimental` からの利用に留め、対応ブラウザで挙動を見ながら、v6でどう安定するかを待ちたいです。

## 参考情報

- [Vue Router v5.7.0](https://github.com/vuejs/router/releases/tag/v5.7.0)
- [feat(experimental): createNavigationHistory](https://github.com/vuejs/router/pull/2999)
- [Navigation API - MDN](https://developer.mozilla.org/ja/docs/Web/API/Navigation_API)
- [Different History modes](https://router.vuejs.org/guide/essentials/history-mode.html)
- [createNavigationHistory の実装](https://github.com/vuejs/router/blob/v5.7.0/packages/router/src/history/navigation.ts)
