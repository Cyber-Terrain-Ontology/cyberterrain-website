# cyberterrain.org

The WordPress site for the STONES and STONEWORK ontologies: their namespace files and
documentation under `ns/`, papers under `papers/`, and the site's pages. The repository's
root is the site's web root, and a merge to `main` deploys it to Bluehost.

[docs/runbook-deploy.md](docs/runbook-deploy.md) covers deploying files, publishing an
ontology release, and changing pages.

## Rules

- **A merge to `main` is a production deploy.** Work on a branch, and have a person
  review the pull request and choose to merge it.
- **Everything uploaded is public.** The workflow removes `.git`, `.github`, `.gitignore`,
  `docs/`, `CLAUDE.md` and `local-xdebuginfo.php` before uploading, and `.htaccess` blocks
  the same paths. Anything else in the repository goes live. Keep those two lists in step,
  and never commit secrets, drafts or debug files.
- **The deploy never deletes.** A file removed from the repository stays on the server
  until someone deletes it there.
- **Pages and posts live in the WordPress database, not here.** They're edited in the Local
  copy and moved over with All-in-One WP Migration, and that import replaces the live
  database.
- **Keep the WIDOCO introduction and abstract.** `ns/*/doc/sections/introduction-en.html`
  and `abstract-en.html` are hand-written; regenerating the docs must not overwrite them.
- **Purge Bluehost's cache after every deploy** (WP admin → Caching → Purge All).
- This repository is public.
