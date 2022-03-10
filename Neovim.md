## coc.nvim

Windows では coc-settings.json で指定している rust-analyzer のパスを修正する。

```diff
{
-    "rust-analyzer.server.path": "~/.local/bin/rust-analyzer",
+    "rust-analyzer.server.path": "~/.local/bin/rust-analyzer.exe",
    "rust-analyzer.inlayHints.typeHintsSeparator": "→ ",
    "rust-analyzer.inlayHints.chainingHintsSeparator": "→ ",
    "languageserver": {
        "efm": {
            "command": "efm-langserver",
            "args": [],
            "filetypes": [ "markdown" ]
        }
    }
}

```