# SolidCraft Workshop docs

[workshop.solidcraft.io](https://workshop.solidcraft.io) is the community site for models and plugins made in [SolidCraft](https://solidcraft.io). People share models, list plugins, like, comment and post photos of what they built. SolidCraft reads a signed index of everything listed there.

This repository holds the publishing docs and the issue tracker for the Workshop. The site's own code is not here.

## Publish something

There are two ways:

- **Upload a model.** On [workshop.solidcraft.io/publish](https://workshop.solidcraft.io/publish), add a SolidCraft design (`.sc`), plus STEP/3MF/STL previews and pictures if you have them. You don't need a repository. Each new version is another upload.
- **List a GitHub repository** (models and plugins). Put a [`solidcraft-workshop.json`](docs/manifest.md) at the root of the default branch and tag a release `v<version>`. Then enter `owner/name` under **List from GitHub** on the Publish page. **Check repository** runs every check first without listing anything. Plugins can only be listed this way.

After that, a GitHub listing keeps itself up to date:

- **New releases** are listed by themselves within about 30 minutes, once the manifest's `version` matches the tag ([auto-refresh](docs/manifest.md#auto-refresh)).
- **Refresh from GitHub** on the item page lists a new tag right away. If the version is already listed, it refreshes the page's name, summary, description, tags and pictures from the default branch.
- **Upload cover** on the item page sets a cover on the site, overriding the manifest's pictures.

The full spec covers every manifest field, the picture rules, who can list an organization's repository, the checks and the common errors: **[docs/manifest.md](docs/manifest.md)**.

## Report a problem

[Open an issue](https://github.com/tangency-labs/workshop-docs/issues/new/choose):

- **Listing problem**: a listing that won't publish, a picture that doesn't show, a refresh that does nothing.
- **Feature request**: something you'd like the Workshop to do.

Include the item's address, the repository and tag, and the exact message the site showed. To report content that breaks the rules, use the **Report** button on the item page. For problems with SolidCraft itself, use [tickets.solidcraft.io](https://tickets.solidcraft.io). You can also find us on [Discord](https://discord.gg/FtU4NQNVDH).

## For coding agents

Start with [AGENTS.md](AGENTS.md). The site also serves [/llms.txt](https://workshop.solidcraft.io/llms.txt).
