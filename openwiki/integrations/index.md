# Files

- [Bifrost Gateway Integration](bifrost.md) - Cross-cutting Bifrost LLM-gateway support — the util-layer Bifrost helper (BIFROST_API_KEY virtual key as bearer token plus x-bf-vk header, BIFROST_URL), provider-prefixed model names, cacheModelName prefix stripping so Bifrost shares cache files and Redis keys with native OpenAI, the chat branch of ChatModelProvider and BifrostEmbeddingCreator over the OpenAI-compatible API, and the credential-gated BifrostIntegrationTest with its bifrost.yml CI workflow.
