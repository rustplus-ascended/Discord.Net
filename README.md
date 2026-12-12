# Discord.Net (rustplus-ascended)

A fork of [Discord.Net](https://github.com/discord-net/Discord.Net) that publishes one patched package, `Discord.Net.Rest`,
for the RustPlus Ascended bot. Everything else (Discord.Net.Core, Discord.Net.WebSocket) is used from nuget.org as it is.

This branch (`rpa`, the default) holds only the patches and the workflow that builds them; the upstream branches are
left as they were forked.

## Patches

| Patch | Why |
|---|---|
| [`0001-interpret-the-endpoint-expression.patch`](patches/0001-interpret-the-endpoint-expression.patch) | `DiscordRestApiClient` builds every request's endpoint from a new expression (a closure over its ids) and compiled it with `Compile()`, which emits and JITs a dynamic method used once. The bot measured it at several percent of its CPU. The patch interprets the expression (`Compile(preferInterpretation: true)`), which gives the same string without emitting anything. |

## Releases

[`rpa-release`](.github/workflows/rpa-release.yml) runs every day (and by hand, with a tag). For the latest upstream
release `X.Y.Z` that has no release `rpa-X.Y.Z` here yet, it:

1. clones the upstream tag;
2. applies the patches. If one no longer applies, it opens an issue and publishes nothing;
3. builds `Discord.Net.Rest` as version `X.Y.Z.1` with the SDK image the bot uses, pinned by digest. The package depends on `Discord.Net.Core` `X.Y.Z`, which comes from nuget.org;
4. publishes the release `rpa-X.Y.Z` with the `.nupkg` and its SHA-256. Its notes name the upstream commit and the patches.

Version `X.Y.Z.1` is above `X.Y.Z`, so it satisfies the `Discord.Net.Rest >= X.Y.Z` dependency of `Discord.Net.WebSocket X.Y.Z`.

The bot keeps the package in its repository, checked against the SHA-256 of the release, and restores it from a local
source mapped to that package alone.

## License

Discord.Net is MIT licensed: see [the upstream license](https://github.com/discord-net/Discord.Net/blob/dev/LICENSE).
The patches are under the same license.
