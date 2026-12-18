---
title: "Jグランツの補助金APIをMCPサーバーにした：AIに「うちが使える補助金」を探させる"
emoji: "💴"
type: "tech"
topics: ["mcp", "cloudflare", "claude", "javascript", "api"]
published: false
---

デジタル庁の補助金電子申請システム「Jグランツ」には、補助金の情報を取れる公開APIがあります。これをMCPサーバーにして、ClaudeやChatGPTなどのAIから「東京都の従業員20人の会社が使える、募集中の省エネの補助金は？」と聞けるようにしました。

- MCPサーバーのURL：`https://smoke-lab.ebs-lab.workers.dev/mcp/hojokin`
- 紹介ページ（追加ボタンつき）：https://smoke-lab.ebs-lab.workers.dev/mcp-servers/japan-subsidies/

無料・登録不要です。Cloudflare Workersの無料枠で動かしています（構成は[前回の記事](https://zenn.dev/ebslab/articles/cloudflare-workers-mcp-6-servers)に書きました）。

この記事では、作る途中で気づいたAPIの癖と、その吸収のしかたを書きます。API自体はキー不要で手軽に使えますが、そのままAIに渡すと結果が欠けるところがありました。

## できること

ツールは3つです。

| ツール | 内容 |
|---|---|
| `search_japan_subsidies` | キーワード・都道府県・従業員数・利用目的・業種・上限額・締切までの日数で、募集中の補助金を探す。締切が近い順に、上限額・募集期間・残り日数・公式ページを返す |
| `get_japan_subsidy_detail` | 1件の詳細。目的・概要、補助率、募集回ごとの期間と状況、公募要領などのファイル名 |
| `list_japan_subsidy_search_options` | 検索に使える利用目的・業種・都道府県の一覧 |

AIへの頼み方の例：

- 東京都の従業員20人の会社が使える、省エネ設備の補助金で募集中のものは？
- 30日以内に締切が来る、IT導入向けの補助金を上限額の大きい順に
- この補助金の補助率と募集期間を教えて：https://www.jgrants-portal.go.jp/subsidy/（ID）

Claude Codeなら次の1行で追加できます。

```bash
claude mcp add --transport http japan-subsidies https://smoke-lab.ebs-lab.workers.dev/mcp/hojokin
```

## Jグランツの公開API

[APIの利用概要](https://www.jgrants-portal.go.jp/open-api)によると、次のとおりです。

- 利用申請なし、認証なし
- 呼び出し回数の上限は 10回／秒
- 一覧取得（`/v1/public/subsidies`）と詳細取得（`/v1/public/subsidies/id/{id}`、`/v2/...`）の2種類

仕様はOpenAPI（[APIドキュメント](https://developers.digital.go.jp/documents/jgrants/api/)からリンクされている `jgrants-api.yaml`）で公開されています。一覧取得では `keyword`・`sort`・`order`・`acceptance`（募集期間内に絞るか）の4つが必須です。

```bash
curl "https://api.jgrants-portal.go.jp/exp/v1/public/subsidies?keyword=補助&sort=created_date&order=DESC&acceptance=1"
```

## 癖1：並べ替えの指定で、件数が変わる

最初は「締切が近い順」で取ろうとして `sort=acceptance_end_datetime&order=ASC` を指定していました。ところが、並べ替えの指定ごとに件数を比べると、結果が揃いませんでした（`keyword=補助`、`acceptance=1`、2026年12月18日に確認）。

| sort / order | 件数 |
|---|---|
| created_date / DESC | 189 |
| created_date / ASC | 139 |
| acceptance_end_datetime / ASC | 139 |
| acceptance_end_datetime / DESC | 139 |
| acceptance_start_datetime / DESC | 139 |

`acceptance=0`（締切済みも含む）で全件を取り、募集期間から「今募集中」のものを数えると190件でした。全部そろうのは `created_date / DESC` だけで、ほかの指定では約4分の1が欠けていました。返ってくる順番も、指定した締切順にはなっていませんでした。

対応として、**取得は常に `created_date / DESC` にし、並べ替えはサーバー側で行う**ようにしました。

```js
const q = new URLSearchParams({keyword: word, sort: 'created_date', order: 'DESC', acceptance: open ? '1' : '0'});
// ……取得後に、締切順・新しい順・金額順をこちらで並べ替える
if (sort === 'deadline') rows.sort((p, q) => endT(p) - endT(q));
```

## 癖2：都道府県で絞ると「全国」の補助金が出てこない

`target_area_search=東京都` で絞ると49件でした。そのうち対象地域に「全国」を含むものは2件だけです。一方、対象地域が「全国」だけの募集中の補助金は76件ありました。

国の補助金の多くは「全国」が対象です。東京の会社が探すときに、これが出てこないのは困ります。そこで、地域はAPIでは絞らずに取得し、サーバー側で次のどれかに当てはまるものを残しています。

- 対象地域に「全国」を含む
- その都道府県を含む
- その都道府県が属する地方（「関東・甲信越地方」など）を含む

対象地域が未記載のものは、除外せずに含めたうえで、その旨を `notes` で伝えます。

従業員数も同じくサーバー側で判定しています。Jグランツの区分は「300名以下」「20名以下」などの文字列なので、会社の従業員数を数値で受け取り、条件を満たさないものを外します。

## 癖3：キーワードが必須で、空白を含められない

`keyword` は必須で、2文字以上・空白不可です。AIは「省エネ 設備」のように複数語で投げてくることが多いので、語ごとに取得して、全部に含まれるものだけを残しています（最大3語）。

キーワードなしで「大阪で今月締切のもの」のように探したい場合もあります。そのときは、広く当たる語で取得して和集合を取っています。

どの語を使うかは実測で決めました。Jグランツのキーワード検索は補助金の名前以外の項目も対象にしているようで、「補助」だけでは189件でした。12語で試した結果は次のとおりです（募集中、2026年12月18日）。

| 使った語 | 和集合の件数 |
|---|---|
| 補助・助成・支援・事業 | 261 |
| 上の4語 ＋ 奨励・交付 | 276 |
| 上の6語 ＋ 給付・公募・申請・制度・令和・年度 | 276 |

6語で増えなくなったので、この6語にしました。同時に呼ぶのは6回で、上限の10回／秒の内側です。それでも全件の保証はないので、その旨を `notes` で返しています。

## 癖4：詳細には添付PDFがbase64で入っていて、数MBになる

詳細取得APIの応答には、公募要領・交付要綱・申請様式のPDFが、base64のまま入っています。

```json
"application_guidelines" : [ { "name" : "公募要領.pdf", "data" : "JVBERi0xLjcK……（数MB）" } ]
```

試した範囲では、1件で2〜3MBのものがありました。Workersの無料プランはCPU時間の上限が厳しく、3MBのJSONを丸ごと `JSON.parse` すると手元の計測で約11msかかります。

使いたいのはファイル名だけです。そこで、**レスポンスをストリームで読みながら `"data":"…"` の中身を捨ててから**パースしています。base64には `"` が出てこないので、`"data":"` を見つけたら次の `"` まで読み飛ばすだけで済みます。

```js
async function readWithoutAttachments(res) {
  const reader = res.body.getReader();
  const dec = new TextDecoder();
  const out = [];
  const RE = /"data"\s*:\s*"/g;
  let buf = '', skip = false;
  const pump = final => {
    let i = 0;
    while (i < buf.length) {
      if (skip) {                        // base64 の中：次の " まで捨てる
        const q = buf.indexOf('"', i);
        if (q < 0) { i = buf.length; break; }
        out.push('"'); skip = false; i = q + 1; continue;
      }
      RE.lastIndex = i;
      const m = RE.exec(buf);
      if (!m) {                          // チャンクの境目にかかる分は次回に回す
        const keep = final ? buf.length : Math.max(i, buf.length - 24);
        out.push(buf.slice(i, keep)); i = keep; break;
      }
      out.push(buf.slice(i, m.index), '"data":"'); skip = true; i = m.index + m[0].length;
    }
    buf = buf.slice(i);
  };
  for (;;) {
    const {done, value} = await reader.read();
    if (done) break;
    buf += dec.decode(value, {stream: true});
    pump(false);
  }
  buf += dec.decode();
  pump(true);
  return JSON.parse(out.join(''));   // data が空文字になった、小さな JSON
}
```

同じ3MBの応答で、CPU時間は約3msになりました。本番でも2.4MBの補助金の詳細を問題なく返せています。

文字列の中に `"data"` という語があっても、JSONの中では `\"data\"` とエスケープされます。そのため、この正規表現には当たりません。

## 利用規約への対応

[API利用規約](https://fs2.jgrants-portal.go.jp/API%E5%88%A9%E7%94%A8%E8%A6%8F%E7%B4%84.pdf)では、APIを使ったサービスに出典を書くこと、加工した場合はその旨と「国・自治体が保証するものではない」旨を書くことが求められています。また、短時間の大量アクセスは禁止されています。

対応は次のとおりです。

- **出典と注意書き**：すべての応答に `attribution: "出典：Jグランツ"` と、規約の記載例に沿った注意書きを入れています。AIがユーザーに見せるときにも出典と公式URLを添えるよう、`how_to_show` で指示しています。
- **添付PDFの扱い**：公募要領などは第三者が著作権を持つことがあると規約にあります。そのため中身は返さず、ファイル名と公式ページのリンクだけにしています（癖4の処理は、この点でも都合がよかったです）。
- **呼び出しの抑制**：一覧は1時間（締切済みを含む検索は6時間）、詳細は6時間、Cloudflareのキャッシュに保存して、同じ問い合わせでAPIを呼ばないようにしています。

また、Jグランツに載っていない補助金（多くの市区町村のものなど）は対象外です。この点もツールの説明と応答に書いて、AIが「補助金はこれで全部」と言い切らないようにしています。

## まとめ

- Jグランツの公開APIは、キー不要ですぐ使えます。
- そのままAIに渡すと、並べ替えの指定で結果が欠けたり、「全国」の補助金が漏れたりしました。取得は欠けない条件で行い、絞り込みと並べ替えはサーバー側でやるのが確実でした。
- 応答が大きいAPIは、ストリームで要らない部分を捨ててからパースすると、Workersの無料枠でも扱えました。

APIの挙動は2026年12月時点の確認です。変わる可能性があるので、使う場合はご自身でも確かめてください。

ほかにも、法令（e-Gov）、郵便番号、取適法・フリーランス法のチェック、賃貸の初期費用チェックなどのMCPサーバーを公開しています。一覧は https://smoke-lab.ebs-lab.workers.dev/mcp-servers/ にあります。

自社のサービスやデータをMCPサーバーにしたい方向けに、構築も受けています。詳しくは https://smoke-lab.ebs-lab.workers.dev/mcp-kouchiku/?utm_source=zenn をご覧ください。
