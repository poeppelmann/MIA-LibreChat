# MIA customizations compared to upstream

Manifest for `check.sh`. Every line in the `manifest` block is a check:

- `contains <path> :: <text>`: file contains the text (fixed string)
- `exists <path>`: file exists
- `differs <path>`: file differs from the upstream tag (branding)

New customization? Add it here, otherwise losing it goes unnoticed.

```manifest
# Image generation (palette toggle and backend mapping to gemini_image_gen)
# Since v0.8.9 the composer uses the tool palette; BadgeRow/ToolsDropdown are gone upstream.
contains client/src/hooks/Input/usePaletteEntries.tsx :: MIA: image generation toggle
contains client/src/hooks/Input/usePaletteEntries.tsx :: imageGenerationEnabled
contains client/src/Providers/BadgeRowContext.tsx :: imageGeneration
contains client/src/Providers/BadgeRowContext.tsx :: LAST_IMAGE_GEN_TOGGLE_
contains client/src/hooks/Agents/useAgentCapabilities.ts :: imageGenerationEnabled
contains packages/data-provider/src/config.ts :: image_generation
contains packages/data-provider/src/config.ts :: AgentCapabilities.image_generation
contains packages/data-provider/src/config.ts :: LAST_IMAGE_GEN_TOGGLE_
contains packages/data-provider/src/types.ts :: image_generation
contains packages/data-provider/src/types/tools.ts :: gemini_image_gen
contains packages/api/src/agents/toggles.ts :: Tools.gemini_image_gen
contains packages/api/src/agents/toggles.ts :: 'image_generation'
contains packages/api/src/agents/__tests__/load.spec.ts :: gemini_image_gen

# Image tool size limits and OpenAI image defaults (provider size limits, Azure formats)
contains packages/api/src/files/index.ts :: export * from './images';
contains packages/api/src/files/images.ts :: enforceImageSizeLimit
contains packages/api/src/utils/image.ts :: resolveImageGenOaiDefaults
contains api/app/clients/tools/structured/GeminiImageGen.js :: enforceImageSizeLimit
contains api/app/clients/tools/structured/OpenAIImageTools.js :: enforceImageSizeLimit
contains api/app/clients/tools/structured/OpenAIImageTools.js :: resolveImageGenOaiDefaults
contains api/app/clients/tools/structured/StableDiffusion.js :: enforceImageSizeLimit
contains .env.example :: IMAGE_GEN_OAI_OUTPUT_FORMAT

# Special variable {{conversation_id}}
contains packages/data-provider/src/config.ts :: conversation_id
contains packages/data-provider/src/parsers.ts :: conversationId
contains packages/api/src/agents/initialize.ts :: conversationId
contains packages/chat/src/core/turns/build.ts :: MIA: resolve {{conversation_id}}
contains client/src/hooks/Messages/useSubmitMessage.ts :: replaceSpecialVars({ text, user, conversationId })
contains client/src/components/Prompts/utils/specialVariables.ts :: conversation_id
contains client/src/locales/en/translation.json :: conversation_id

# Branding
exists client/manifest.webmanifest
differs client/index.html
differs client/public/assets/logo.svg
differs client/public/assets/favicon-16x16.png
differs client/public/assets/favicon-32x32.png
differs client/public/assets/icon-192x192.png
differs client/public/assets/maskable-icon.png
differs client/public/assets/apple-touch-icon-180x180.png

# CI: build and push to ACR on push to release
exists .github/workflows/acr-build-and-push-libre-chat.yml
contains .github/workflows/acr-build-and-push-libre-chat.yml :: branches: ["release"]
contains .github/workflows/acr-build-and-push-libre-chat.yml :: Dockerfile.multi
```
