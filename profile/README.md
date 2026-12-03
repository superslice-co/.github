<p align="center">
  <a href="https://superslice.co/?ref=github-org-readme"><img src="banner.png" alt="Superslice: instant print quotes from the real slicer" width="100%"></a>
</p>

<h3 align="center">Price a 3D print before anyone opens a slicer.</h3>

<p align="center">
Send a model, get back the print time, the filament and your price, worked out by the real Bambu Studio, Creality Print, ElegooSlicer or PrusaSlicer engine.<br>
The API is closed. The libraries, examples and docs we build on top of it are open, and they are all here.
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
| Node.js | [superslice-node](https://github.com/superslice-co/superslice-node) | `npm install github:superslice-co/superslice-node` |
| Python | [superslice-python](https://github.com/superslice-co/superslice-python) | `pip install "git+https://github.com/superslice-co/superslice-python.git"` |
| Go | [superslice-go](https://github.com/superslice-co/superslice-go) | `go get github.com/superslice-co/superslice-go@v0.1.0` |
| PHP | [superslice-php](https://github.com/superslice-co/superslice-php) | composer, see the README |
| Ruby | [superslice-ruby](https://github.com/superslice-co/superslice-ruby) | `gem "superslice", git: "…/superslice-ruby.git"` |
| .NET | [superslice-dotnet](https://github.com/superslice-co/superslice-dotnet) | project reference, see the README |
| Java | [superslice-java](https://github.com/superslice-co/superslice-java) | Maven, see the README |
| Rust | [superslice-rust](https://github.com/superslice-co/superslice-rust) | `cargo add --git https://github.com/superslice-co/superslice-rust` |

None are on the package registries yet, so each installs from GitHub.

### More

| Repo | What it is |
|---|---|
| [superslice-docs](https://github.com/superslice-co/superslice-docs) | The docs at docs.superslice.co |
| [superslice-examples](https://github.com/superslice-co/superslice-examples) | Callback receivers in Node.js, Python, PHP and Go |
| [superslice-legacy](https://github.com/superslice-co/superslice-legacy) | Where it started: a PrusaSlicer estimation API, MIT |

Questions or a slice that looks wrong: [hello@superslice.co](mailto:hello@superslice.co).
