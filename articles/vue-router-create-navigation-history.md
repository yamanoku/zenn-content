---
title: "Vue RouterのNavigation APIサポートと最近のフレームワーク対応状況"
emoji: "🧭"
type: "tech"
topics: ["Vue", "VueRouter", "NavigationAPI", "Web標準"]
published: true
published_at: 2026-12-12 12:00
publication_name: "comm_vue_nuxt"
---

## History APIの後継API、Navigation API

Vue RouterのHTML5モードは、`createWebHistory()` がHistory APIの `pushState` と `popstate` を包む形でページ遷移を扱ってきました。

https://router.vuejs.org/guide/essentials/history-mode.html

Web APIには、そのHistory APIに代わる[Navigation API](https://developer.mozilla.org/ja/docs/Web/API/Navigation_API)が存在しています。ナビゲーションの開始や傍受、履歴エントリの走査を、同じドキュメントの遷移として扱えるAPIです。2026年1月には[Baseline Newly Available](https://web-platform-dx.github.io/web-features-explorer/features/navigation)になっています。

12/11にリリースされた[Vue Router 5.7.0](https://github.com/vuejs/router/releases/tag/v5.7.0)では、このAPIを履歴実装として扱う `createNavigationHistory()` がExperimentalとして入りました。[@posva](https://github.com/posva)氏によるPRです。

https://github.com/vuejs/router/pull/2999

5.7.0はv6前の最後のminorアップデートとされていて、リリース告知でも実験的なNavigation API対応が挙げられています。

https://x.com/posva/status/2131069242925633751

今回は `createNavigationHistory()` が何を置き換え、どこまで `createWebHistory()` と同じように扱えるのかを、現時点での実装とE2Eテスト観点から紹介します。

## `createNavigationHistory` とは何か

`vue-router/experimental` からexportされる履歴操作アダプタで `createRouter()` に設定できます。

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
})
```

戻り値の型は `EXPERIMENTAL_RouterHistory` です。

https://github.com/vuejs/router/blob/v5.7.0/packages/router/src/history/common.ts#L150-L159

安定版の `RouterHistory` が持つ `base` と `state` を持たないため、上の例では `as RouterHistory` として型キャストしています。`experimental_createRouter()` なら、この型をそのまま受け取れます。

ソースには、次のルールが書かれています。

- ルーターが使う面だけを実装する
- `router.push()` に渡した `state` は `navigation.currentEntry.getState()` へ
- `window.history.state` は `null` となる
- ほかのエントリは `navigation.entries()` より確認する
- Navigation APIが無いブラウザは非対応なので、`createWebHistory()` へフォールバックする
- `base` に `#` は含められない
  - ハッシュモードは `createWebHashHistory()` からしか使えない
  - `base` の初期値は `createWebHistory()` と同じく、引数が無ければ `<base>` 要素か `/` です。

https://github.com/vuejs/router/blob/v5.7.0/packages/router/src/history/navigation.ts


## 基本的な挙動

E2E上では、次の挙動がテストされています。

- [`push` と `replace`、ブラウザの戻る・進む、`router.go()`、および `<RouterLink>` のクリック](https://github.com/vuejs/router/blob/v5.7.0/packages/router/e2e/specs/navigation-history.spec.ts#L29-L50)
- [リロード後も、Navigation API側のエントリの `state` が残る](https://github.com/vuejs/router/blob/v5.7.0/packages/router/e2e/specs/navigation-history.spec.ts#L52-L67)
- [ナビゲーションガードが戻る操作が拒否されたとき、URLを前へ戻す](https://github.com/vuejs/router/blob/v5.7.0/packages/router/e2e/specs/navigation-history.spec.ts#L69-L97)
- [`#bottom-link` のようなフラグメントだけの遷移](https://github.com/vuejs/router/blob/v5.7.0/packages/router/e2e/specs/navigation-history.spec.ts#L99-L106)
- [履歴ごとのスクロール位置の復元](https://github.com/vuejs/router/blob/v5.7.0/packages/router/e2e/specs/navigation-history.spec.ts#L108-L126)

stateの置き場所だけ、History APIと違う点があります。`{ path: '/foo', state: { a: 1 } }` のように渡した値は `navigation.currentEntry.getState()` から読めます。

## `createWebHistory` との違い

| | `createWebHistory` | `createNavigationHistory` |
| --- | --- | --- |
| API | History API | Navigation API |
| export | `vue-router` | `vue-router/experimental` |
| stateの場所 | `history.state` | `navigation.currentEntry.getState()`。`history.state` は `null` |
| ハッシュをbaseに含める | `createWebHashHistory` が別 | 含めない |
| スクロールとフォーカス | ルーターが管理 | 自前の `navigate` は `scroll` と `focusReset` を `manual` にする |

自前の遷移は `navigation.navigate()` です。`history` オプションに `'push'` か `'replace'` を渡します。URLが変わらない `replace` で `state` だけ更新するときは、`navigation.updateCurrentEntry()` を使います。

戻る・進むでは、対象が現在の履歴の中にあれば `navigation.traverseTo()` です。範囲の外や `go(0)` の再読み込みは、従来の `history.go()` に落ちます。

ルーター以外が起こした戻る・進むと、ハッシュだけの変更は、これまで `popstate` で受け取っていたのと同じくリスナーへ通知します。通知の種類は `NavigationType.pop` です。前後はエントリの `index` の差で決めています。

`navigate()` の `Promise` が `AbortError` 以外で失敗したときは、`location.assign()` か `location.replace()` へフォールバックします。新しい遷移で中断された場合は無視します。

## フォーカスはブラウザに任せない

Navigation APIの `NavigateEvent.intercept()` は、遷移後のスクロールやフォーカスをブラウザへ任せられます。一方で`createNavigationHistory()` は、遷移に対して両方を `manual` にしています。

コメントには、スクロールとフォーカスはルーターが扱う、とあります。

https://github.com/vuejs/router/blob/v5.7.0/packages/router/src/history/navigation.ts#L127-L128

ブラウザ標準のフォーカス移動は、この指定では起きません。スクリーンリーダーへページ遷移を伝えることや、遷移先へフォーカスを移すことは、この対応だけでは増えません。

スクロールも同様です。`push` の前に現在位置を保存し、進んだ場合の古いスクロール位置は削除されます。

## 注意点

`createNavigationHistory()` は**Experimental**です。現時点においてはAPIの形や、挙動が変わる可能性があるのを踏まえ本番で扱うのは控えた方が良いでしょう。

`history.state` を直接読んでいるコードは、この履歴実装では値を取れません。Vue Router自身が載せる状態は、Navigation API側への履歴とされるためです。

ソースには、既知のずれも残っています。`go(delta, false)` でリスナーを止めた走査の途中に、別のナビゲーションが入るとURLとルートがずれる、というTODOコメントがあります。WebKitではその走査が中断され、ChromiumとFirefoxでは遅れてコミットされる、とも書かれています。

https://github.com/vuejs/router/blob/v5.7.0/packages/router/src/history/navigation.ts#L54-L59

ガードが履歴移動を拒否したあとの復元は、この一時停止でエミュレートしています。ルーターがナビゲーションの復元を自分で持つまでの暫定、という位置づけです。

## ほかフレームワークでの対応状況

2026/12/12時点で各フレームワークのNavigation API対応状況をまとめます。

| フレームワーク | Navigation APIの対応状況 |
| --- | --- |
| Angular | `withExperimentalPlatformNavigation()`として実装 |
| Remix 3 | クライアント側の遷移実装で使用中。 |
| React Router | 議論のみ。本体の履歴実装には未採用 |
| Next.js | 履歴の更新はHistory APIのまま。取りこぼした戻る操作の検知にだけ使用 |
| SvelteKit | 2022年に将来の採用へ言及。履歴の実装はHistory APIのまま |
| Nuxt | 未定。独自対応は見当たらない |

### Angular

Angularはv21.1から、`withExperimentalPlatformNavigation()` をExperimentalとして公開しています。

https://angular.dev/api/router/withExperimentalPlatformNavigation

`provideRouter()` に渡すと、ロケーション戦略がNavigation APIになります。プレーンな `<a>` をルーターが横取りしてSPA遷移にできること、スクロールとフォーカスを `manual` と `after-transition` で選べることが利点として挙げられています。`focusReset` は、この機能を有効にしたときだけ効きます。

[atscott](https://github.com/atscott)氏は2026年9月に、experimentalの次はdev previewへ上げる、と[Issue](https://github.com/angular/angular/issues/53321#issuecomment-5542886964)に書いていますが、この記事の執筆時点の公開ドキュメントは、まだExperimentalのままです。

### Remix

ここでのRemixは、React Routerへ統合されたかつてのRemixではなく、ゼロベースで作り直されたRemix 3を差します。

`remix@3.0.0-beta.6` の `packages/ui/src/runtime/navigation.ts` は、`window.navigation.navigate()` と `navigate` イベントでフレーム遷移を駆動しています。`navigate()` の `Promise` は、Navigation APIの遷移が終わると完了します。

https://github.com/remix-run/remix/blob/remix@3.0.0-beta.6/packages/ui/src/runtime/navigation.ts

同じファイルには、Safari向けの回避が残っています。サブドメインへの遷移で `canIntercept` が真になること、履歴の走査で `destination.getState()` が `null` になること、2026年8月時点では `precommitHandler` が無いことです。

https://github.com/remix-run/remix/blob/remix@3.0.0-beta.6/packages/ui/src/runtime/navigation.ts#L106-L109

https://github.com/remix-run/remix/blob/remix@3.0.0-beta.6/packages/ui/src/runtime/navigation.ts#L267-L268

https://github.com/remix-run/remix/blob/remix@3.0.0-beta.6/packages/ui/src/runtime/navigation.ts#L183

2026年8月のIssueでは、Navigation APIを使用しているため、`window.navigation` が無い環境のフォールバックとしてHistory API版を試作する、と書かれています。

https://github.com/remix-run/remix/issues/11749

### React Router

React Router本体への提案は、[2023年11月からのDiscussion](https://github.com/remix-run/react-router/discussions/11046)にあります。[ryanflorence](https://github.com/ryanflorence)氏は2024年2月に、実用的になった時点で使う、と書いています。[brophdawg11](https://github.com/brophdawg11)氏は2024年10月に、Safariへ入るまでは本腰を入れにくい、両方の実装を配るとコードが膨らむ、と書かれていました。

2026年12月現在、SafariではNavigation APIはすでに対応されていますが「Remix 3で使ってみて不具合が残っている」というbrophdawg11氏の返信が最新のステータスとなっています。

### Next.js

2023年8月に、当時のコラボレータである[dvoytenko](https://github.com/dvoytenko)氏が、`window.navigation` があるブラウザだけで実験的なルーター実装を使う提案を出しています。

https://github.com/vercel/next.js/discussions/54011

canary版でのApp Routerは、履歴の追加と置換を `history.pushState` と `history.replaceState` で行い、戻る・進むは `popstate` で受けています。その書き込みの直前には、`Use Navigation API if available` というTODOコメントが残っています。

https://github.com/vercel/next.js/blob/2b11162c804dbff92b5b9e8314ff9de3a3994258/packages/next/src/client/components/app-router.tsx#L133

外から `pushState` されたときも、Navigation APIがあるなら `navigation.navigate()` を使うよう警告したい、というTODOコメントも残されています。

https://github.com/vercel/next.js/blob/2b11162c804dbff92b5b9e8314ff9de3a3994258/packages/next/src/client/components/app-router.tsx#L383-L384

一方で、ハイドレーション前に戻る・進むが発生したかを見る処理においては、`navigation.activation` と `navigation.currentEntry` の `key` を比べています。ルーターそのものをNavigation APIへ載せ替える実装ではありません。

https://github.com/vercel/next.js/blob/2b11162c804dbff92b5b9e8314ff9de3a3994258/packages/next/src/client/components/app-router.tsx#L58-L78

### SvelteKit

[Rich Harris](https://github.com/Rich-Harris)氏は2022年7月のIssueで、履歴のstateは不変にしたい、Navigation APIはいずれ採用したい、と書いています。

https://github.com/sveltejs/kit/issues/5478

しかし、そのIssueは2026年8月にクローズとなりました。クローズされた理由は、[`$page.state` とページ離脱時の状態をキャプチャするスナップショットヘルパーが実装されたため](https://github.com/sveltejs/kit/issues/5478#issuecomment-1911758201)です。

Svelteのコアチームは今現在Navigation APIを採用することに消極的です。古いブラウザに対応しているSvelteKitユーザーがまだ十分に多いため、SvelteKit 3では現実的に変更することはできないと考えています。一方で、SvelteKit 4が出るときに間違いなく採用したいと語っています。

https://github.com/sveltejs/kit/issues/5277#issuecomment-4055076601

### Nuxt

Nuxtのクライアント遷移はVue Routerを扱っています。`createNavigationHistory()` をNuxtが既定で有効にするものは現在見られませんでした。

## まとめ

Vue Router 5.7.0から履歴管理にNavigation APIを扱う `createNavigationHistory()` が実験的に加わりました。`push` や `replace`、戻る・進む、フラグメント、エントリ単位のスクロール復元は、これまでのHistory APIと同様に動作しています。明確な違いは、履歴の状態の置き場所と、Navigation APIが無い環境では動作しない点です。

ほかのライブラリやフレームワークも、Experimentalとしての提供や一部APIを使ってみるもの、プロダクションコードとして使っているもの、議論のままのものに分かれています。

[@posva](https://github.com/posva)氏は、ルーター全体をNavigation APIへ寄せるPRは範囲が広すぎるとして見送り、今回の `createNavigationHistory()` を採ったと書いています。合わせる時期は2027年で、いまはまだBaselineのNewly Availableであり、Safari 2025では未対応だとしています。2027年末には広く使えるようになり、2028年の初めには既定になるかもしれない、という見通しです。

https://github.com/vuejs/router/pull/2551#issuecomment-7583052025

## 参考情報

- [Vue Router v5.7.0](https://github.com/vuejs/router/releases/tag/v5.7.0)
- [feat(experimental): createNavigationHistory](https://github.com/vuejs/router/pull/2999)
- [posva氏による見通し](https://github.com/vuejs/router/pull/2551#issuecomment-7583052025)
- [Navigation API - MDN](https://developer.mozilla.org/ja/docs/Web/API/Navigation_API)
