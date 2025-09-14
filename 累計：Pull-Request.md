GitHub 上で **累計で何件の Pull Request がマージされたか** を確認する方法はいくつかあります。

---

## ✅ 方法1: GitHub の検索機能を使う

リポジトリのページで検索バーに以下を入力すると、マージ済み PR が一覧できます。

```
is:pr is:merged
```

* `is:pr` → Pull Request に絞る
* `is:merged` → マージ済みに絞る

検索結果の上部に **件数 (e.g. “1,234 merged pull requests”)** が表示されるので、それが累計数です。

👉 例:
`https://github.com/<owner>/<repo>/pulls?q=is%3Apr+is%3Amerged`

---

## ✅ 方法2: GitHub API を使う

REST API や GraphQL API で統計を取得できます。

### REST API の例

```bash
curl -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/<owner>/<repo>/pulls?state=closed"
```

この結果から `merged_at` が `null` でないものをカウントすれば「マージ済み PR 数」がわかります。

### GraphQL の例

```graphql
{
  repository(owner: "<owner>", name: "<repo>") {
    pullRequests(states: MERGED) {
      totalCount
    }
  }
}
```

👉 `totalCount` が累計マージ数。

---

## ✅ 方法3: GitHub Insights (有料/一部リポジトリのみ)

* 大規模プロジェクトや Enterprise プランでは **Insights → Pull Requests** から統計が見られます。
* 期間ごとの推移グラフも見られるので便利です。

---

## 🔹まとめ

* すぐに確認したいなら **検索 `is:pr is:merged`**
* 自動集計したいなら **GitHub API (GraphQL が便利)**
* 組織的に分析したいなら **GitHub Insights**

---