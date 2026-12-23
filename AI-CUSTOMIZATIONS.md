# AI Customizations — SNN Child Theme for Pompeii Alive

This document describes the customizations made to the SNN Bricks child theme AI system for the Discovery Pompeii Alive project.

---

## Updates

This theme is a fork. The built-in updater (`includes/features/auto-update-snn-brx-github.php`) is switched off in the Pompeii block at the end of `functions.php`, because an update from the author's server would overwrite the customizations described here. Do not update the theme from wp-admin: new upstream versions come in by merging `upstream/main` into the `pompeii` branch.

---

## 1. Anthropic Provider Support

Anthropic (Claude) is a provider option alongside OpenRouter and Custom. Since the 0.301 upstream merge every AI call goes through the server-side proxy (`includes/ai/ai-proxy.php`), so the support lives in three files only and the browser code is untouched upstream code.

### Files Modified

| File | Changes |
|---|---|
| `includes/ai/ai-settings.php` | "Anthropic" option in the provider dropdown, `snn_anthropic_api_key` and `snn_anthropic_model` settings, Anthropic panel (API key + model with datalist), JS toggle |
| `includes/ai/ai-api.php` | `anthropic` case: endpoint `https://api.anthropic.com/v1/chat/completions`, default model `claude-sonnet-5-6` |
| `includes/ai/ai-proxy.php` | For the `anthropic` provider, removes the request fields the endpoint rejects |

### How it works

The endpoint is Anthropic's OpenAI-compatible layer: it takes the same request body and `Authorization: Bearer` header as the other providers and answers in the same shape (`choices[0].message.content`). The proxy removes `temperature`, `top_p`, `provider`, `reasoning`, and any `response_format` that is not a strict `json_schema`, because current Claude models answer 400 to them.

Consequences:

- JSON replies (SEO generation) are requested by the prompt only, not enforced by the API.
- Temperature settings in AI Settings have no effect with this provider.
- No prompt caching and no visible thinking. If those become necessary, replace the field stripping with a native `/v1/messages` translation in the proxy.
- Anthropic describes this layer as meant for testing and comparison rather than as a long-term production path. It is documented as stable: https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk

### Note on Image Generation

Image generation uses OpenRouter-specific request formats and does not work when Anthropic is the selected provider.

---

## 2. System Prompts

The SNN AI system uses **two separate system prompts** for different contexts.

### 2.1 Content System Prompt (`snn_system_prompt`)

- **Where to configure:** WP Admin > **AI Settings** > System Prompt
- **WordPress option:** `snn_system_prompt`
- **Used by:**
  - `ai-overlay.php` — AI button in Bricks Builder fields (single + bulk editing)
  - `ai-block-editor.php` — AI panel in the Block Editor (Gutenberg)
  - `ai-seo-generation.php` — SEO title and description generation
- **Purpose:** Instructs the AI on how to create and edit content directly in text fields. Covers brand voice, tone of voice, formatting rules, and content guidelines.

The full prompt text is in `WEBSITE/ai-system-prompt.md` (first section).

### 2.2 Agent System Prompt (`snn_ai_agent_system_prompt`)

- **Where to configure:** WP Admin > **AI Agent Settings** > System Prompt
- **WordPress option:** `snn_ai_agent_system_prompt`
- **Used by:**
  - `ai-agent-and-chat.php` — AI chat overlay in wp-admin
  - `bricks/ai-agent-and-chat-bricks.php` — AI chat overlay inside Bricks Builder
- **Purpose:** Instructs the AI as an operational WordPress agent that can execute abilities (create posts, analyze SEO, manage taxonomies, edit block content, etc.)
- **Important:** At line 1087 of `ai-agent-and-chat.php`, this prompt **overrides** the `systemPrompt` from the global config: `$ai_config['systemPrompt'] = $this->get_system_prompt();`
- **Note:** The code automatically appends ~3,000 tokens of operational instructions after this base prompt (page context, abilities list, execution rules, block generation rules). Keep the base prompt concise.

The full prompt text is in `WEBSITE/ai-system-prompt.md` (second section).

### Data Flow Summary

```
ai-api.php → snn_get_ai_api_config()
  ├── systemPrompt = get_option('snn_system_prompt')
  ├── provider, apiKey, model, apiEndpoint, ...
  │
  ├──→ ai-overlay.php         (uses systemPrompt as-is)
  ├──→ ai-block-editor.php    (uses systemPrompt as-is)
  ├──→ ai-seo-generation.php  (uses systemPrompt as-is)
  │
  ├──→ ai-agent-and-chat.php
  │     └── OVERRIDES systemPrompt with get_option('snn_ai_agent_system_prompt')
  │         then appends: page context + abilities + execution rules
  │
  └──→ ai-agent-and-chat-bricks.php
        └── OVERRIDES systemPrompt with get_option('snn_ai_agent_system_prompt')
            then appends: page context + abilities + execution rules
```

### Quick Reference Table

| Feature | System Prompt Used | Config Source |
|---|---|---|
| AI button in Bricks fields | `snn_system_prompt` | AI Settings |
| AI panel in Block Editor | `snn_system_prompt` | AI Settings |
| SEO generation | `snn_system_prompt` | AI Settings |
| Chat AI in wp-admin | `snn_ai_agent_system_prompt` | AI Agent Settings |
| Chat AI in Bricks Builder | `snn_ai_agent_system_prompt` | AI Agent Settings |
