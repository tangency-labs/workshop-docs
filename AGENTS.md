# AGENTS.md

This is for coding agents that help someone publish on the [SolidCraft Workshop](https://workshop.solidcraft.io). The Workshop's server code is not public. These are your references:

- **Spec:** [docs/manifest.md](docs/manifest.md). The site serves the current copy at <https://workshop.solidcraft.io/docs/publishing.md> and in <https://workshop.solidcraft.io/llms.txt>. When the two differ, the site is right.
- **Public API (JSON, no sign-in):**
  - one item: `GET https://workshop.solidcraft.io/api/items/at/<kind>/<username>/<name>`. `<kind>` is `plugin` or `model`, and the path is the item page's address. The response has `cover`, `customCover`, `repo`, and per version its `gitRef`, `checks` and `files[]` with each file's `role`.
  - newest listings: `GET https://workshop.solidcraft.io/api/items?kind=plugin&sort=new`
  - limits in force: `GET https://workshop.solidcraft.io/api/config` (`limits`)
  - signed app index: `GET https://workshop.solidcraft.io/api/index.json`
- **Listing, refreshing and uploading a cover** need a signed-in person on the site. There is no token API for them, so tell the person which button to press.

## "My picture / listing doesn't show"

Work through these in order. Each step is one request or one file read.

1. **Read the item** with the API call above.
   - `cover: null` means it has no picture.
   - The `files` of `versions[0]` show which pictures (`role: "image"`) were stored.
   - `gitRef` is the tag the version was read at.
2. **Compare with the manifest *at that tag***, not on the default branch. The Workshop reads `solidcraft-workshop.json` on the default branch, but a version's files are read at its release tag. A picture committed after the tag isn't in that version.
3. **Check the picture entry.**
   - It must be in `files` as `{ "path": "docs/cover.png", "role": "image" }` (or `"asset"` for a release asset). There is no top-level `cover`/`icon`/`images` field.
   - It must be `.png`, `.jpg`, `.jpeg`, `.gif` or `.webp`, with content that matches (SVG is not taken), and 10 MB or smaller.
   - The path is case-sensitive and relative to the repository root.
4. **Plugins have no fallback cover.** A model can use the thumbnail inside its `.sc`; a plugin without an `image` entry has no cover.
5. **Fix it**, cheapest first:
   - the picture is on the default branch but the version is already listed: press **Refresh from GitHub** (it refreshes pictures without a new version);
   - or bump `version`, commit, and tag a release. Auto-refresh lists it within about 30 minutes, or press Refresh;
   - or press **Upload cover** on the item page.
6. **Pictures inside the description** only show when their file name matches one of the item's listed pictures. Pictures from other sites are blocked.

For a listing that is refused, the site's message names the field or file and the fix. **Check repository** on <https://workshop.solidcraft.io/publish> shows every problem without listing anything. The spec's "Common errors" table maps each message to its cause.

## Filing an issue

If the steps above don't explain it, [open a Listing problem issue](https://github.com/tangency-labs/workshop-docs/issues/new?template=listing-problem.yml) with:

- the item's address (`https://workshop.solidcraft.io/plugin/<username>/<name>`), or the repository if it never listed;
- the repository, the tag, and the `solidcraft-workshop.json` at that tag;
- the exact message the site showed, word for word, and which button you pressed;
- what you expected and what you saw, plus the API output from step 1 if it helps.

Don't include tokens, cookies or private repository contents.
