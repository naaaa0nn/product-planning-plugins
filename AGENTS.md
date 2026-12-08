> 共通の規約は /Users/naoya-nakamoriq/Documents/Github/harness-pluginsv2/AGENTS.md にある。ここには、この repository だけの規則を置く。

# product-planning

この repository は、見えない課題の発見と、Product North Star と Product Strategy の立案と反証を扱う。インストール対象は package `product-planning`（`./plugins/product-planning`）だけで、公開入口は `skills/discover-hidden-problem`、`skills/set-product-north-star`、`skills/set-product-strategy` の三つである。内部 skill は置かず、各入口は自分の `SKILL.md`、`references/`、`assets/` だけで完結する。課題と価値仮説、Product North Star、Product Strategy の資料のテンプレートと見本は、それぞれを書く入口の `assets/templates/` と `assets/examples/` が持つ。

利用者に問うときは `grill` を、資料を保存するときは `write-doc` を呼び、どちらも同梱しない。文章の書き方と図の描き方は `write-doc` の書くときの規範と図解ガイドが持ち、ここへ写さない。設定ファイルは置かず、保存先は依頼で受け取る。
