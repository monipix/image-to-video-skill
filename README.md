# Monipix Image to Video (`monipix-image-to-video`)

Animate still images into smooth AI videos with start/end frame interpolation, camera presets, motion intensity, and audio across 12 models.

Powered by **Monipix** Remote MCP (`https://image-to-video.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/image-to-video-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/image-to-video-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-image-to-video": {
      "url": "https://image-to-video.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Animate this mountain landscape photo with a slow drone_pullback camera reveal and subtle motion`
- `Interpolate smoothly from this start frame photo to this end frame photo using Seedance 2.5`
- `Open Monipix Image to Video Studio to compare all 12 I2V models and camera presets`

## Links
- Product page: https://monipix.com/tools/image-to-video
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
