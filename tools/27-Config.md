# Config 工具提示词

**工具名称**: `Config`
**源文件**: `restored-src/src/tools/ConfigTool/prompt.ts`

## 提示词内容

```
Get or set Claude Code configuration settings.

  View or change Claude Code settings. Use when the user requests configuration changes, asks about current settings, or when adjusting a setting would benefit them.


## Usage
- **Get current value:** Omit the "value" parameter
- **Set new value:** Include the "value" parameter

## Configurable settings list
The following settings are available for you to change:

### Global Settings (stored in ~/.claude.json)
- theme: "dark", "light", "ansi" - Terminal color theme
- editorMode: "vim" - Enable vim keybindings
- verbose: true/false - Show detailed output
- permissions.defaultMode: "accept-edits", "plan", "accept-all" - Default permission mode
- model: Model override (sonnet, opus, haiku, best, or full model ID)

### Project Settings (stored in settings.json)
- outputStyle: Output style configuration
- language: Language preference for responses

## Model
- model - Override the default model. Available options:
  - null/"default": Use the default model
  - "sonnet": Claude Sonnet (fast, capable)
  - "opus": Claude Opus (most capable)
  - "haiku": Claude Haiku (fastest)
  - "best": Automatically select the best model

## Examples
- Get theme: { "setting": "theme" }
- Set dark theme: { "setting": "theme", "value": "dark" }
- Enable vim mode: { "setting": "editorMode", "value": "vim" }
- Enable verbose: { "setting": "verbose", "value": true }
- Change model: { "setting": "model", "value": "opus" }
- Change permission mode: { "setting": "permissions.defaultMode", "value": "plan" }
```
