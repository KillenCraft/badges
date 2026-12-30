# KillenCraft Badges

Cozy and compact badges for KillenCraft Minecraft mods, in the [Devin's Badges](https://github.com/intergrav/devins-badges) style.

<p>
  <img alt="Supported on Forge" src="assets/cozy/supported/forge_vector.svg">
  <img alt="Supported on Fabric" src="assets/cozy/supported/fabric_vector.svg">
  <img alt="Requires Stope" src="assets/cozy/requires/stope_vector.svg">
</p>
<p>
  <img alt="KillenCraft" src="assets/compact/brand/killencraft_vector.svg">
</p>

## Available badges

| Badge                          | Style   | Path                                   |
| ------------------------------ | ------- | -------------------------------------- |
| Supported: Forge               | Cozy    | `cozy/supported/forge`                 |
|                                | Compact | `compact/supported/forge`              |
| Supported: Fabric              | Cozy    | `cozy/supported/fabric`                |
|                                | Compact | `compact/supported/fabric`             |
| Built on Stope                 | Cozy    | `cozy/requires/stope`                  |
|                                | Compact | `compact/requires/stope`               |
| Report issues on GitHub        | Cozy    | `cozy/support/issues`                  |
|                                | Compact | `compact/support/issues`               |
| KillenCraft                    | Cozy    | `cozy/brand/killencraft`               |
|                                | Compact | `compact/brand/killencraft`            |
| Works with Ancient Trees       | Cozy    | `cozy/works-with/ancienttrees`         |
|                                | Compact | `compact/works-with/ancienttrees`      |
| Works with Beneficiate         | Cozy    | `cozy/works-with/beneficiate`          |
|                                | Compact | `compact/works-with/beneficiate`       |
| Works with But Why Not?        | Cozy    | `cozy/works-with/whynot`               |
|                                | Compact | `compact/works-with/whynot`            |
| Works with Commonplace         | Cozy    | `cozy/works-with/commonplace`          |
|                                | Compact | `compact/works-with/commonplace`       |
| Works with Delver's Tally      | Cozy    | `cozy/works-with/delverstally`         |
|                                | Compact | `compact/works-with/delverstally`      |
| Works with Elsewood            | Cozy    | `cozy/works-with/elsewood`             |
|                                | Compact | `compact/works-with/elsewood`          |
| Works with Hereabouts          | Cozy    | `cozy/works-with/hereabouts`           |
|                                | Compact | `compact/works-with/hereabouts`        |
| Works with Kith & Kin          | Cozy    | `cozy/works-with/kith`                 |
|                                | Compact | `compact/works-with/kith`              |
| Works with Munroe              | Cozy    | `cozy/works-with/munroe`               |
|                                | Compact | `compact/works-with/munroe`            |
| Works with Outcrop             | Cozy    | `cozy/works-with/outcrop`              |
|                                | Compact | `compact/works-with/outcrop`           |
| Works with Someone Else        | Cozy    | `cozy/works-with/someoneelse`          |
|                                | Compact | `compact/works-with/someoneelse`       |
| Works with Strength In Numbers | Cozy    | `cozy/works-with/strengthinnumbers`    |
|                                | Compact | `compact/works-with/strengthinnumbers` |
| Works with Sure Footing        | Cozy    | `cozy/works-with/surefooting`          |
|                                | Compact | `compact/works-with/surefooting`       |
| Works with Telltale Signs      | Cozy    | `cozy/works-with/telltale`             |
|                                | Compact | `compact/works-with/telltale`          |
| Works with TrailWright         | Cozy    | `cozy/works-with/trailwright`          |
|                                | Compact | `compact/works-with/trailwright`       |
| Works with Upcast              | Cozy    | `cozy/works-with/upcast`               |
|                                | Compact | `compact/works-with/upcast`            |

Every badge comes in two formats:

- `<name>.png` for CurseForge and anywhere SVG isn't reliably displayed
- `<name>_vector.svg` for GitHub, Modrinth, and other sites that display SVG

PNGs are exported at 2x. Set the `height` attribute when you use them, or they will display at double size.

## Using a badge

Link to the files through jsDelivr, pinned to the major version:

```
https://cdn.jsdelivr.net/gh/KillenCraft/badges@1/assets/<style>/<category>/<name>.png
```

### Requires Stope

If your mod depends on [Stope](https://www.curseforge.com/minecraft/mc-mods/stope), you're welcome to use this badge on your own page.

**Raster (CurseForge):**

```markdown
[![Built on Stope](https://cdn.jsdelivr.net/gh/KillenCraft/badges@1/assets/cozy/requires/stope.png)](https://www.curseforge.com/minecraft/mc-mods/stope)
```

**Vector (GitHub, Modrinth):**

```markdown
[![Requires Stope](https://cdn.jsdelivr.net/gh/KillenCraft/badges@1/assets/cozy/requires/stope_vector.svg)](https://www.curseforge.com/minecraft/mc-mods/stope)
```

Stope is required on both Forge and Fabric. If your mod also needs Fabric API, say "Fabric only" next to that badge so players don't mix up the two.

## Versioning

Releases are tagged with semantic versions (`1.0.0`, `1.1.0`, ...). jsDelivr resolves `@1` to the newest `1.x.x` tag.

- **Minor releases** add badges. Existing files are never renamed, moved, or deleted, so pinned links keep working.
- **Major releases** change the look of the whole set. Pages pinned to the old major version are unaffected until you update them.

Don't link to `@main`. It follows every commit and is cached only briefly.

## Credits

Badge design is based on [Devin's Badges](https://github.com/intergrav/devins-badges) by intergrav, released under CC0 1.0. The Forge and Fabric badges are copied unchanged from that project. The Forge and Fabric logos belong to their respective projects.

## License

The badges in this repository are released under [CC0 1.0](LICENSE). No attribution is required.

Third-party art used inside the badges, if any, is listed in [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) under its own license.
