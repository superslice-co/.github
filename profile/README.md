<p align="center">
  <a href="https://superslice.co/?ref=github-org-readme"><img src="banner.png" alt="Superslice: instant 3D print quotes from the real slicer" width="100%"></a>
</p>

<h3 align="center">Instant 3D print quotes from the real slicer.</h3>

<p align="center">
Superslice is a slicing API for 3D print quotes: send a model and get print time, filament use and a price from the real Bambu Studio, PrusaSlicer, Creality Print or ElegooSlicer engine.<br>
The API is a hosted service. The libraries and docs we build on top of it are open source, and they are all here.
</p>

<p align="center">
  <a href="https://docs.superslice.co">Docs</a> ·
  <a href="https://docs.superslice.co/api/post-slices">API reference</a> ·
  <a href="https://app.superslice.co/keys">Get an API key</a> ·
  <a href="https://status.superslice.co">Status</a>
</p>

```bash
curl https://api.superslice.co/v1/slices \
  -H "Authorization: Bearer $SUPERSLICE_API_KEY" \
  -F file=@bracket.stl \
  -F 'request={"slicer":"bambu-studio","printer":"Bambu Lab A1 0.4 nozzle","process":"0.20mm Standard @BBL A1","filament":"Bambu PLA Basic @BBL A1","plate_type":"Textured PEI Plate"}'
```

### Libraries

| Language | Repo | Install |
|---|---|---|
| Node.js | [superslice-node](https://github.com/superslice-co/superslice-node) | `npm install @superslice-co/node` |
| Python | [superslice-python](https://github.com/superslice-co/superslice-python) | `pip install superslice` |
| Go | [superslice-go](https://github.com/superslice-co/superslice-go) | `go get github.com/superslice-co/superslice-go` |
| PHP | [superslice-php](https://github.com/superslice-co/superslice-php) | `composer require superslice-co/superslice-php` |
| Ruby | [superslice-ruby](https://github.com/superslice-co/superslice-ruby) | `gem install superslice` |
| .NET | [superslice-dotnet](https://github.com/superslice-co/superslice-dotnet) | `dotnet add package Superslice` |
| Java | [superslice-java](https://github.com/superslice-co/superslice-java) | `co.superslice:superslice-java:1.1.0` |
| Rust | [superslice-rust](https://github.com/superslice-co/superslice-rust) | `cargo add superslice-sdk` |

All eight share one version number, the API version they cover.

### More

| Repo | What it is |
|---|---|
| [superslice-docs](https://github.com/superslice-co/superslice-docs) | The docs at docs.superslice.co |
| [superslice-skills](https://github.com/superslice-co/superslice-skills) | Agent skill and Claude Code plugin that teach your coding agent the API |
| [superslice-mcp](https://github.com/superslice-co/superslice-mcp) | MCP server: docs search, catalogue names and the whole API from your coding agent |
| [superslice-legacy](https://github.com/superslice-co/superslice-legacy) | Where it started: a PrusaSlicer estimation API, MIT |

Questions or a slice that looks wrong: [hello@superslice.co](mailto:hello@superslice.co).
