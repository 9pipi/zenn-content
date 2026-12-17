---
title: "Cloudflare Workersの無料枠で、日本向けのMCPサーバーを6本作って公開した"
emoji: "🔌"
type: "tech"
topics: ["mcp", "cloudflare", "claude", "llm", "javascript"]
published: true
---

ClaudeやChatGPTから使えるMCPサーバーを、Cloudflare Workersの無料枠で6本作り、公式のMCPレジストリに登録しました。どれも日本の業務まわりの「AIが間違えやすいこと」を、決まった計算やデータで返すものです。

この記事では、作ったもの、無料枠で動かすための工夫、AIに正しく使われるためのツール設計、レジストリへの自動登録、そして公開して最初に来たアクセスの中身（ほぼbotでした）をまとめます。

## 作ったもの

| サーバー | エンドポイント | 中身 |
|---|---|---|
| japan-payment-terms | `/mcp` | 支払期日（締め日・支払日）、60日ルール、営業日・祝日、振込名義の全銀カナ変換 |
| llm-api-prices | `/mcp/llm-prices` | LLMのAPI料金をプロバイダー別に比較。毎日自動更新 |
| japan-postal-code | `/mcp/postal` | 郵便番号⇄住所の検索と照合。日本郵便のデータを毎月自動更新 |
| japan-laws | `/mcp/laws` | 法令の条文取得・法令検索・全文検索（e-Gov 法令API v2） |
| japan-subcontract-check | `/mcp/torihiki` | 取適法（旧下請法）・フリーランス法の取引条件チェック |
| japan-rental-move-in-costs | `/mcp/chintai` | 賃貸の初期費用の見積もりチェック、仲介手数料の上限計算 |

すべて `https://smoke-lab.ebs-lab.workers.dev` 配下で、認証なしで誰でも接続できます。Claude Codeなら次のように追加できます。

```bash
claude mcp add --transport http japan-laws https://smoke-lab.ebs-lab.workers.dev/mcp/laws
```

Claude（Web・デスクトップ）なら、設定のコネクタから「カスタムコネクタを追加」でURLを入れます。

## 構成：1つのWorkerに、ステートレスなStreamable HTTP

6本とも、1つのCloudflare Workerの中でパスを分けて動かしています。SDKは使わず、JSON-RPCを直接処理する小さなハンドラを共通化しました。

```js
// サーバーごとの設定（名前・ツール・説明）からハンドラを作る
export function makeMcpHandler(cfg) {
  return async function (request, env, ctx) {
    if (request.method === 'OPTIONS') return new Response(null, {status: 204, headers: CORS});
    // ステートレスなのでSSEのGETは受けない
    if (request.method !== 'POST') return new Response(null, {status: 405, headers: {...CORS, allow: 'POST'}});
    const body = await request.json();
    const msgs = Array.isArray(body) ? body : [body];
    const results = [];
    for (const m of msgs) {
      const r = await handleMessage(m, cfg, env, ctx); // initialize / tools/list / tools/call / ping
      if (r) results.push(r);
    }
    if (!results.length) return new Response(null, {status: 202, headers: CORS}); // 通知だけのとき
    return Response.json(Array.isArray(body) ? results : results[0], {headers: CORS});
  };
}
```

セッションを持たないステートレス構成にしたので、Workersのどのインスタンスに当たっても同じように動きます。`tools/call` の結果は、`content`（テキスト）と `structuredContent`（JSON）の両方で返しています。

公式のTypeScript SDKのクライアントから、6本すべてで `initialize` → `tools/list` → `tools/call` が通ることを確認しています。

## 無料枠で動かすための工夫

### 大きなデータは、小さな静的ファイルに分けて置く

郵便番号のデータは、住所12.4万件と事業所2.2万件で、gzip圧縮しても約3MBあります。Workerのコードに埋め込むと、起動のたびに全部を読むことになり、無料プランのCPU時間の上限にかかります。

そこでビルド時に、郵便番号の上3桁ごと（951ファイル）と市区町村ごと（1,892ファイル）に分けて静的アセットとして置き、必要なファイルだけを読むようにしました。

```js
// 郵便番号 100-0005 なら z/100.json だけを読む
const res = await env.ASSETS.fetch(`https://assets.local/data/postal/z/${zip.slice(0, 3)}.json`);
```

一番大きいファイルでも130KBほどなので、1回の呼び出しで読む量は小さく済みます。

### 外部APIの結果は、Cache APIに1日置く

法令はe-Govの法令API v2を中継しています。同じ条文が何度も呼ばれる前提で、レスポンスを `caches.default` に1日置き、相手のAPIに負荷をかけないようにしています。

```js
const cache = caches.default;
let res = await cache.match(key);
if (!res) {
  res = await fetch(url, {signal: AbortSignal.timeout(9000)});
  if (res.ok) ctx.waitUntil(cache.put(key, withMaxAge(res.clone(), 86400)));
}
```

### データの更新はGitHub Actionsで

LLMの料金は毎日、郵便番号は毎月、GitHub Actionsでデータを取り込んでコミットし、Cloudflareの自動デプロイで反映しています。中身が変わらなかったときにコミットを作らないよう、取り込み処理で前回と比べています。

### 呼び出し回数の制限

ツールの呼び出し（`tools/call`）だけに、WorkersのRate Limitingで1IPあたり1分120回の制限をかけています。AIサービスは同じIPからまとめて来ることがあるので、緩めにしています。

## AIに正しく使われるためのツール設計

作ってみて一番効いたのは、ツールの説明と入出力の作り方でした。

### 1. 「いつ使うべきか」を説明に書く

モデルは説明文でツールを選びます。何ができるかだけでなく、「記憶で答えずにこれを使う場面」を書きました。

> Use this instead of quoting laws from memory; returns caption, structured paragraphs/items and a source URL.

### 2. 入力のゆれを受け止める

ユーザーの書き方はばらばらです。条文番号は「36」「第三十六条」「32条の2」「第三十二条の二第四項」のどれでも受け付け、法令名は「労基法」「下請法」「フリーランス法」のような通称でも引けるようにしました。

ちなみに下請法は2026年1月から「取適法」に名前が変わっています。通称の対応表に入れておかないと、「下請法」で検索したときに別の政令が引っかかりました。

### 3. エラーは「どの引数が、どう悪いか」を返す

```
Invalid parameter postal_code: give 7 digits (e.g. 100-0005), or 3-6 digits to list codes with that prefix
```

`isError: true` と一緒に直し方を返すと、モデルが自分で引数を直して呼び直してくれます。

### 4. 断定できないことは、断定しない

取適法・フリーランス法のチェッカーでは、判定の根拠を e-Gov の条文・政令・公正取引委員会規則で確認しました。一方で、振込手数料の扱いなど運用基準に依存する点は、一次資料を確認できなかったものを「check（要確認）」として返しています。結果は `violation` / `likely_violation` / `check` / `ok` の4段階で、それぞれに条文番号を付けています。

### 5. 読み取り専用であることを明示する

全ツールに `annotations` で `readOnlyHint: true` などを付けています。クライアントが確認なしで呼んでよいかを判断する材料になります。

## 公式MCPレジストリへの自動登録

公式のMCPレジストリ（registry.modelcontextprotocol.io）には、`server.json` を置いてGitHub Actionsから登録しています。認証はGitHubのOIDCなので、`io.github.<ユーザー名>/...` の名前空間ならシークレットの登録はいりません。

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.9pipi/japan-laws",
  "description": "Official current text of Japanese laws via e-Gov: articles by number, law search, full-text, TOC.",
  "version": "0.1.0",
  "remotes": [{"type": "streamable-http", "url": "https://smoke-lab.ebs-lab.workers.dev/mcp/laws"}]
}
```

ワークフローでは、`mcp-publisher` をcosignで検証してから `login github-oidc` し、まだ登録されていない版だけを `publish` します。`server-*.json` を増やして push するだけで、新しいサーバーが登録されます。

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - run: ./mcp-publisher login github-oidc
  - run: |
      for f in server.json server-*.json; do
        # 同じ名前・同じ版が登録済みなら飛ばす
        ./mcp-publisher publish "$f"
      done
```

`description` は100文字以内という制限があります。

## 公開して最初に来たのは、ほぼbotだった

レジストリに登録すると、数時間のうちにアクセスが来ます。ただし公開初日の約490件は、ほぼすべてディレクトリや検証サービスのクローラーによる `initialize` と `tools/list` でした（User-Agentやclient名に、カタログや検証サービスの名前が入っています）。

人やAIエージェントが実際に使った呼び出しは、まだほとんどありません。レジストリへの登録は「見つけてもらえる状態」にはしてくれますが、利用者を連れてきてはくれない、というのが正直な感想です。

ほかに分かったこと:

- client名とUser-Agentを記録しておくと、botと実際の利用をあとで分けやすいです
- 2026年10月末でSmitheryがArcadeに統合され、自分で登録できる窓口がなくなりました。ディレクトリの情報は古くなりやすいので、登録先は最新の状況を確認したほうがよいです

## まとめ

- Cloudflare Workersの無料枠でも、ステートレスなStreamable HTTPならMCPサーバーを複数本まとめて動かせる
- 大きなデータは小さな静的ファイルに分け、外部APIはキャッシュすれば、CPU時間の制限にかからない
- 効くのは、ツールの説明（いつ使うべきか）、入力のゆれへの対応、直し方つきのエラー
- レジストリ登録は自動化できるが、それだけでは使われない

---

自社のAPIやデータ、業務ルールをMCPサーバーにして、ClaudeやChatGPTから使えるようにする構築も受託しています。ご興味があれば[こちら](https://smoke-lab.ebs-lab.workers.dev/mcp-kouchiku/?utm_source=zenn)からご相談ください（相談・見積もり無料）。
