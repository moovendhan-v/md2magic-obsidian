# Md2Magic for Obsidian

Open the files in your vault as finished pages: slides you can present, animated architecture diagrams, database docs and API docs. The files stay plain text.

![A note with a diagram and slides in it, as an Md2Magic page](.github/media/page.png)

## What it does

| In your vault | In Obsidian |
| --- | --- |
| A note with `md2arch`, `md2slides` or `dbml` blocks | The blocks are drawn inside the note. As a page, it can be presented and can read itself aloud |
| A `.dbml` file | A diagram and documentation of the database |
| An OpenAPI or Swagger file (`.yaml`, `.json`) | API docs with a "Try it" button |

## Start

1. Open a note, a `.dbml` file or an OpenAPI file.
2. Press the sparkles icon at the left, or run **Md2Magic: Open this file as a page**.

Try it with this in a note:

````md
```md2arch
user "Reader" [icon: user]
api "API" [icon: server]
db "Database" [icon: database]

1. user -> api : asks
2. api -> db : looks it up
```
````

**Md2Magic: Copy what to tell your AI agent** gives you a prompt, so that the agent you already use can write such files for you.

[How to write the files](https://md2magic.cybertechmind.com/docs)

## Install

In Obsidian, open **Settings → Community plugins → Browse**, search for **Md2Magic**, install it and turn it on. Or start from [its page in the directory](https://community.obsidian.md/plugins/md-to-magic).

It runs on desktop and mobile. On iPhone and iPad it needs iOS 16.4 or later.

## What goes over the network

There is no account, no payment, no advertising and no telemetry. Database pages and API pages are made inside Obsidian. These things use the network:

- **Diagrams and slides.** A `md2arch` block is drawn by `md2arch.cybertechmind.com`, and a `md2slides` block by `md2slides.cybertechmind.com`, in a frame that is given the text of that block. Without a connection they are not drawn. You can turn off drawing inside notes in the settings.
- **"Try it" in API docs.** The request goes to the server that you chose, when you press **Send**.
- **Pictures** that a file links to on the web are loaded from there.
- **Links** open in your browser when you click them.

## Build it

The plugin is made in [Md2Magic](https://github.com/moovendhan-v/Md2Magic/tree/main/apps/obsidian), in `apps/obsidian`, and issues and pull requests go there too. This repository holds its releases, because Obsidian installs the plugin from here.

## Updates

Every day, a [GitHub job](.github/workflows/release.yml) builds the plugin from the newest Md2Magic. When that changes the plugin, it is tested in Obsidian and released with the next version.

## Licence

[MIT](LICENSE)
