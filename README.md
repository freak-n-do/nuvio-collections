# Nuvio Collections

Artwork for my Nuvio collections, powered by AIOMetadata. The setup is designed for use alongside
Stremio, with addons managed through AIOManager.

## Contents

```text
styles/
  current/                    Active artwork referenced by my collections
  my-style/                   Copy of the current personal style
```

Artwork is organized by category (`thematic`, `discovery`, `streaming`, `decades`) and then by
concept. Each category can have a `collection-hero` image; concept folders contain assets such as
`cover`, `focus`, `hero` and `logo`, with their appropriate file extensions.

The AIOMetadata catalog and collection configurations are not included in this repository.

## Artwork and styles

The collection configuration points to the raw GitHub URLs under `styles/current/`, for example:

```text
https://raw.githubusercontent.com/freak-n-do/nuvio-collections/main/styles/current/streaming/netflix/focus.gif
```

`styles/my-style/` is a separate copy, not a link. To activate a different style, replace the files
in `styles/current/` with the selected style while keeping the paths and extensions used by the
collection configuration. If paths or extensions change, update that configuration too. Clients and
CDNs may cache images after an update.

## Rights

Artwork, logos and trademarks may belong to their respective owners. Their presence here does not
grant a general license for reuse; check the applicable permissions before redistributing them.
