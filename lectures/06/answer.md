# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：

app/mcp_server.pyにget_lecture_summaryの行を追加して公開する

- 結果：

[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
モデルに見えているツール: 2 個
[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}
[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

-> glossary_get_lecture_summaryが追加されていることを確認した。

[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、「**ファインチューニングとLoRA**」について学びます。
主な内容は以下の通りです：
1. **事前学習とファインチューニング**
   - 違いや、ファインチューニングが向く場面・向かない場面を理解します。
2. **SFT（教師あり微調整）**
   - 入力と望ましい出力のペアを使った学習方法を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新せず、小さな低ランク行列のみを学習することでGPUメモリや容量を削減する仕組み（LoRA）を学びます。
4. **過学習への注意**
   - 検証データを用いて性能を確認することの重要性を扱います。
5. **演習**
   - Google Colab上で小さなモデル（Qwen3.5-0.8B）を使い、FAQデータでLoRA学習を体験します。
（第2回）
--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
## この回のねらい
- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 1,276 tokens / 出力 226 tokens / モデル応答 2 回

-> glossary_get_lecture_summaryがcallされていることが確認できた。

- 気づき・疑問

サーバー側の変更を行うことができたが、実際にどのようなことを実施されているかをコードを見て確認したい。
