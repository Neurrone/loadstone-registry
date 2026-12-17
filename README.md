# Neurrone's Loadstone registry

The list of my accessibility mods for the [Loadstone mod manager](https://github.com/bradjrenshaw/loadstone).

- [Songs of Conquest Access](https://github.com/Neurrone/soc-access)

## Adding a mod

Each mod's manifests and releases are in its own repository. Once a mod has a release with a `loadstone-release.json`, add a link file here as `loadstone-packages/<mod id>.json`, naming the mod's package and its game's:

```json
{
  "kind": "link",
  "source": "github:Neurrone/<repository>",
  "packages": ["<mod id>", "<game id>"]
}
```
