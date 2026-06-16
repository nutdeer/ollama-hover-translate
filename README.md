# Ollama Hover Translate

这是一个 VS Code 扩展，用本地的 Ollama 模型实现鼠标悬停翻译功能：
- 悬停或选中单词/文本 → 调用本地 Ollama API → 返回翻译（中英互译）
- 默认模型 phi3，API 地址 http://127.0.0.1:11434/api/generate

代码由 claude 4.8 生成

## Use

1. Make sure Ollama is running:

   ```sh
   ollama serve
   ```

2. Make sure your model is available:

   ```sh
   ollama pull phi3
   ```

3. Open this folder in VS Code, run `npm install`, then press `F5`.

Hover a word or select text. The extension translates English to Chinese and Chinese to English.

To build an installable VSIX:

```sh
npm run package
code --install-extension ollama-hover-translate-0.0.1.vsix
```

If another hover provider appears first, keep the mouse over the word for a moment or select the word. VS Code merges hover providers, and this extension also triggers `editor.action.showHover` after mouse selection.

## Settings

- `ollamaHoverTranslate.model`: default `phi3`
- `ollamaHoverTranslate.endpoint`: default `http://127.0.0.1:11434/api/generate`
- `ollamaHoverTranslate.autoShowHoverOnSelection`: default `true`
- `ollamaHoverTranslate.maxTextLength`: default `120`
