# Runbook: the cyberterrain.org website

The site is WordPress on Bluehost. It has two halves, published in different ways:

| Half | What | How it reaches the live site |
|---|---|---|
| **Files** | the ontology namespace files (`ns/`), their WIDOCO documentation, papers (`papers/`), themes and plugins (`wp-content/`), `.htaccess` | this repository: a merge to `main` runs `.github/workflows/deploy.yml`, which uploads the repository over SFTP |
| **Content** | pages, posts, menus and media | the WordPress database, edited in a local copy of the site (the Local app), then moved to the live site with All-in-One WP Migration |

## Deploying files

1. Change files on a branch, and open a pull request into `main`.
2. **Merging is deploying.** The workflow uploads the whole repository to the site. It
   doesn't delete files on the server (`delete_remote_files: false`), so a file removed
   from the repository stays live until it's deleted on the server.
3. The upload takes up to about 15 minutes. Follow it under the repository's Actions tab.
4. **Purge Bluehost's cache:** WP admin → Caching → Purge All. Without that, old files can
   be served for up to a day: `.ttl` files are cached for 24 hours, redirects for 2.
5. Check with a cache-busting query string and a full browser user agent. The host's
   firewall refuses a bare `Mozilla/5.0` with 406:
   ```bash
   curl -s -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0 Safari/537.36" \
     "https://cyberterrain.org/ns/stonework.ttl?nc=$RANDOM" | grep -m1 owl:versionInfo
   ```
   For the namespace's content negotiation, test both an RDF `Accept` header (a 303 to
   `.ttl`) and a browser's (a 303 to `.html`).

**What's never published:** the workflow deletes `.git`, `.github`, `.gitignore`, `docs/`,
`CLAUDE.md` and `local-xdebuginfo.php` before uploading, because the SFTP action ignores
its own `exclude` setting. `.htaccess` also answers 404 for those paths. Keep both lists
in step when adding anything that mustn't go live. `wp-config.php` isn't in the
repository at all.

## Publishing an ontology release

After a STONEWORK or STONES release (each repository has its own release runbook):

1. **Pull first**, so you start from what's live: `git checkout main && git pull`.
2. **The ontology file:**
   - STONEWORK: `bash tools/build-merged.sh` in the stonework repository, at the release
     tag, then copy `build/stonework-merged.ttl` to `ns/stonework.ttl`;
   - STONES: its `tools/build-merged.sh`, to `ns/stones-merged.ttl`, plus its module
     files.
3. **The documentation:** WIDOCO 1.4.25, into an empty temporary folder:
   ```bash
   java -jar widoco-1.4.25-jar-with-dependencies_JDK-17.jar -ontFile <merged.ttl> \
     -outFolder <tmp> -getOntologyMetadata -webVowl -rewriteAll -lang en
   ```
   Copy the result over `ns/<name>/doc/`. **Keep the hand-written
   `sections/introduction-en.html` and `sections/abstract-en.html`:** don't overwrite
   them. A regeneration once wiped STONEWORK's real introduction. Copy only files the site
   already publishes, unless you mean to add one.
4. **The namespace page** (`ns/stonework.html` or `ns/stones.html`): the version badge,
   the version IRI, and the release link.
5. Open a pull request, merge it to deploy, purge the cache, and check as above.

Done this way for STONEWORK 0.24.2 on 2026-12-29: 12 files.

## Changing content (pages and posts)

1. **Bring the live site into Local first,** so you don't overwrite changes made on the
   live site. Compare `wp-json/wp/v2/pages`, `posts` and `media` on both sites.
2. Edit in Local.
3. Export with All-in-One WP Migration, using **"Do not export plugins"**: the live site
   already has them, and a full export has been too big to import. Import it on the live
   site. **An import replaces the live database.**
4. Purge the cache.

## Don't

- Don't commit `wp-config.php`, credentials, database dumps, or debug files from the
  Local app.
- Don't put drafts or private notes in a folder that gets uploaded: everything not on the
  "never published" list goes live.
