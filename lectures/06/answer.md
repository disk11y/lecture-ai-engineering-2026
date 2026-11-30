# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：なし
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：4回
- MCP サーバーに公開したツールと、その説明文：[glossary_search_glossary] 講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：[fetch_fetch] 引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}

## 宿題

- 取り組んだレベル：基礎
- やったこと： get_lecture_summary
- 結果： get_lecture_summaryが追加され利用が可能
- 気づき・疑問：ツールの公開が容易に可能であることを理解した
