# preview

An unindexed preview build of the BI Migrations site draft. It is not the live site.

- Live site: https://bimigrations.com (repo BIMigrations/www, branch main).
- This preview: https://preview.bimigrations.com, built from the www branch `amy/site-draft-2` (PR BIMigrations/www#13).
- Every page carries `noindex, nofollow`. There is no sitemap, no analytics, the forms are switched
  off and the dashboard is a stub. It is not password protected: anyone with the link can open it.
- Do not edit files here. The whole tree is generated and replaced on every publish by
  `scripts/publish-preview.sh` in the amyloomis repo, which builds the branch with
  `_config.preview.yml` layered over `_config.yml`.
