# Humpback plugins

The plugin index for [Humpback](https://github.com/joakimkingstrom/humpback). Every plugin listed here shows in Settings → Services → Plugins on Humpback servers, ready to add.

A plugin is one JSON file that describes a source: which address to ask, and where the answer's fields are. No code of a plugin runs. Plugins can supply gigs, album ratings, lyrics, texts, news, and pictures. To learn how to write one, read [Plugins](https://gethumpback.app/plugins/) in Humpback's docs.

## What's here

- `plugins/<id>.json`: each plugin, named after its `id`.
- `index.json`: the list Humpback servers read. Each entry has its file's SHA-256, so a server adds exactly the file listed. When a file changes, servers offer it as an update. Nothing updates by itself.

## Add a plugin

1. Clone Humpback beside this repository, for its checker. (uv can't fetch it straight from GitHub, because its repository uses SHA-256 objects.)

   ```sh
   git clone --depth 1 --branch staging https://github.com/joakimkingstrom/humpback ../humpback
   ```

2. Write your plugin as `plugins/<id>.json`, and check it:

   ```sh
   uvx --from ../humpback/backend humpback plugin check plugins/<id>.json
   ```

3. Build the index again:

   ```sh
   uvx --from ../humpback/backend humpback plugin index . > index.json
   ```

4. Open a pull request. Its check builds the index again and compares it with yours.

A plugin is listed when:

- The source's terms allow it. Keep `most_per_day` within the source's limits.
- It names only the hosts it needs.
- It holds no key. A plugin that needs one says so in `key`, and each admin gives their own.
- `shared.may_pass_on` is `true` only when the source's terms say its data may go to others.

## Change a plugin

Raise its `version`, and build the index again. Servers that added it tell their admins about the update, and each admin chooses when to take it.

## Keep your own index

Fork this repository, and set `PLUGIN_INDEX_URL` on your server to the raw address of your `index.json`. To use no index at all, set it to nothing.

## Licence

The plugins and the index are in the public domain ([CC0 1.0](LICENSE)).
