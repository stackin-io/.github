<div align="center">
  <img src="https://raw.githubusercontent.com/stackin-io/stackin-python-sdk/master/docs/assets/stackin.png" width="140" />

  # stackin.io

  **Nota fiscal API: issue NF-e and NFS-e from a single API call.**  
  NFe · NFSe · Multi-tenant · Multi-jurisdiction

  [![License](https://img.shields.io/badge/license-MIT-informational?style=flat-square)](https://docs.stackin.io)
  [![Python SDK](https://img.shields.io/pypi/v/stackin-python-sdk?label=python%20sdk&style=flat-square)](https://pypi.org/project/stackin-python-sdk)
  [![Node SDK](https://img.shields.io/npm/v/@stackin-io/stackin-node-sdk?label=node%20sdk&style=flat-square)](https://www.npmjs.com/package/@stackin-io/stackin-node-sdk)
  [![Go SDK](https://img.shields.io/badge/go%20sdk-github.com%2Fstackin--io-00ADD8?style=flat-square)](https://github.com/stackin-io/stackin-go-sdk)
  [![PHP SDK](https://img.shields.io/packagist/v/stackin-io/stackin-php-sdk?label=php%20sdk&style=flat-square)](https://packagist.org/packages/stackin-io/stackin-php-sdk)

  [Docs](https://docs.stackin.io) · [Dashboard](https://app.stackin.io) · [Blog](https://docs.stackin.io/blog)
</div>

---

## What is stackin?

Stackin is a Brazilian fiscal API: emit *nota fiscal eletrônica* (NF-e for goods, NFS-e for services) with REST, official SDKs, an n8n node and an MCP server for AI assistants. Em português: API de nota fiscal para emitir NF-e e NFS-e, consultar, cancelar e receber eventos por webhook.

Every business selling in Brazil has to issue fiscal documents — and the government side of that (tax
authorities, digital certificates, XML schemas, city-by-city rules) is a project on its own. Stackin turns
it into one API key per company:
create the key on the [dashboard](https://app.stackin.io), issue with one call, get a valid document back.
No certificates to manage, no bureaucracy to learn — that's on us.

---

## SDKs

| Language | Package | Install |
|----------|---------|---------|
| Python | [`stackin-python-sdk`](https://github.com/stackin-io/stackin-python-sdk) | `pip install stackin-python-sdk` |
| Node/TS | [`@stackin-io/stackin-node-sdk`](https://github.com/stackin-io/stackin-node-sdk) | `npm install @stackin-io/stackin-node-sdk` |
| Go | [`stackin-go-sdk`](https://github.com/stackin-io/stackin-go-sdk) | `go get github.com/stackin-io/stackin-go-sdk` |
| PHP | [`stackin-php-sdk`](https://github.com/stackin-io/stackin-php-sdk) | `composer require stackin-io/stackin-php-sdk` |
| Java | `stackin-java-sdk` | coming soon |
| Ruby | `stackin-ruby-sdk` | coming soon |
| Rust | `stackin-rust-sdk` | coming soon |
| C# | `stackin-dotnet-sdk` | coming soon |
| Swift | `stackin-swift-sdk` | coming soon |
| Kotlin | `stackin-kotlin-sdk` | coming soon |

No SDK for your language yet? The REST API works with any HTTP client — see the [docs](https://docs.stackin.io).

---

## Integrations

- [`n8n-nodes-stackin`](https://github.com/stackin-io/n8n-nodes-stackin) — n8n community node to issue, consult and cancel NF-e and NFS-e, with a trigger for invoice events. Install `n8n-nodes-stackin` from the n8n community nodes screen.
- [`stackin-mcp-plugin`](https://github.com/stackin-io/stackin-mcp-plugin) — MCP server and plugin to issue nota fiscal (NF-e, NFS-e) from Claude, Claude Code, ChatGPT and Gemini. Docs: [docs.stackin.io/mcp](https://docs.stackin.io/mcp).

---

## Open data

- [`data-source`](https://github.com/stackin-io/data-source) — dados fiscais abertos do Brasil: espelho versionado das publicações oficiais da NF-e (SEFAZ), da NFS-e (ADN nacional), da SVRS, da tabela CEST (Convênio ICMS 142/2018), do CNAE 2.3 (IBGE) e das ocupações do MEI. Entrega [feed Atom](https://raw.githubusercontent.com/stackin-io/data-source/master/data/feed.xml) e [manifest JSON](https://raw.githubusercontent.com/stackin-io/data-source/master/data/manifest.json). Código sob AGPL-3.0.

---

## Links

- [Docs](https://docs.stackin.io) — REST API reference, environments, auth
- [Blog](https://docs.stackin.io/blog) — guides for the REST API and each SDK
- [Dashboard](https://app.stackin.io) — issuing companies, API keys
- [support@stackin.io](mailto:support@stackin.io)
