# degoog-the-world extensions

[degoog](https://github.com/degoog-org/degoog) extensions - plugins, engines, and themes.

Currently: [linkding](https://github.com/sissbruecker/linkding) bookmark integrations and a locally-served dictionary card.

## Extensions

| Extension | Type | What it does | Minimum Degoog |
| --- | --- | --- | --- |
| [linkding](plugins/linkding-slot) | Plugin (slot) | Panel of matching bookmarks alongside normal search results | 1.0.0 |
| [linkding Engine](engines/linkding-engine) | Engine | Dedicated linkding results tab and the `!ld` bang | 1.0.0 |
| [Dictionary](plugins/define-slot) | Plugin (slot) | Definitions, pronunciation, synonyms/antonyms and etymology from a self-hosted dictionary server ([dic-ser](https://github.com/rorotheworld/dic-ser)) with PowerThesaurus enrichment. Adapted from [SoPat712/degoog-toolkit](https://github.com/SoPat712/degoog-toolkit). | 1.0.0 |

Each extension is independent. Install any of them alone or all together.

## Notes

**They are configured separately.** Degoog keeps plugins and engines in separate registries,
so the linkding base URL and API token are entered twice - once under Settings → Plugins,
once under Settings → Engines. There is no shared configuration between the two.

**They each query linkding once per search.** The panel and the engine issue their own
requests; no cache is shared between the plugin and engine registries.

**Which tabs a panel appears on is a setting now.** Since degoog 0.26.0 the server decides
this before calling the panel, and each slot gets a **Search types** dropdown. It defaults to
the web tab, so the bookmarks panel does not repeat the results on the dedicated linkding tab.

**Disabling or uninstalling an extension deletes its saved settings.** Since degoog 1.1.0 the
linkding URL and token have to be entered again after either action.

**Panels have a hard time limit.** degoog aborts a slot panel after 10 seconds. The linkding
panel stops its own request after 3 seconds, inside that limit.

**If Degoog routes its traffic through a VPN or proxy**, point the extensions at an address
the Degoog container can reach directly (its container name on a shared Docker network) rather
than a public hostname, which would be sent out through the exit node and fail with
`CONNECT tunnel failed`. The plugin then takes a separate `publicUrl` for its browser-facing
links.

## Credit

The architecture here comes from [ced_degoog_plugins](https://github.com/cedhuf/ced_degoog_plugins) by Cedhuf, whose Karakeep
plugin and engine are the closest analogue to this problem - a self-hosted bookmark manager
surfaced inside Degoog as both a results panel and a search engine. The slot/engine split, the
settings schema shape, the string-coercion helpers and the panel stylesheet are all adapted
from that work. If you run Karakeep or Hister, use their extensions.

Differences from that template:

- **No "First mode" interceptor.** These extensions never redirect a search. The panel renders
  alongside your results; the engine gives you a tab and a bang, and nothing hijacks where you
  land.
- **A separate `publicUrl` setting**, for deployments where Degoog and your browser reach
  linkding at different addresses — e.g. Degoog fetching over an internal Docker network while
  you open the public hostname.
- **A URL scheme allowlist.** Escaping an `href` stops attribute breakout but leaves the scheme
  intact, so a bookmark saved with a `javascript:` URL would otherwise render as a clickable
  link running in Degoog's own origin. Non-`http(s)` URLs are dropped.
- **A request deadline on the panel.** Plugins get no `timeoutMs` setting from Degoog, so the
  panel aborts after 3s and briefly caches the failure rather than letting a hung linkding
  stall every search.

## Licence

MIT. See [LICENSE](LICENSE), which carries Cedhuf's copyright notice alongside ours as the
MIT terms of the original require.
