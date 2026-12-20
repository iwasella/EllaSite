# Version 4: Jekyll site

Version 4 was a Jekyll portfolio based on the Agency Bootstrap theme.

- **Tag:** `archive-ver4` (the repository has no tag named `ver4`).
- **Commit:** `7409379f868c70539eebcb974e6eb5d00b2f6d6b`
- **Commit date:** 2026-07-31
- **Annotated tag date:** 2026-12-19

The tag contains both `_config.yml` and `Gemfile`. Its README documents these local run steps:

```sh
git checkout archive-ver4
bundle install
bundle exec jekyll serve
```

## Jekyll files in Version 4

- Root: `Gemfile`, `Gemfile.lock`, `_config.yml`, `index.html` (Jekyll front matter), `feed.xml` (Liquid), and `style.css` (Jekyll front matter).
- `_data/`: `template.yml`.
- `_includes/`: `about.html`, `aboutme.html`, `clients.html`, `contact.html`, `css/agency.css`, `css/bootstrap.min.css`, `footer.html`, `head.html`, `header.html`, `js.html`, `modals.html`, `portfolio_grid.html`, `services.html`, and `team.html`.
- `_layouts/`: `default.html`, `feed.xml`, and `style.css`.
- `_plugins/`: `hex_to_rgb.rb`.
- `_posts/`: `2026-04-18-project-1.markdown`, `2026-04-18-project-2.markdown`, `2026-04-18-project-3.markdown`, and `2026-07-31-project-4.markdown`.

The Jekyll theme also uses files under `css/font-awesome/`, `js/`, and `img/`. The tag additionally contains `mail/contact_me.php`.

Version 5 removes the Jekyll configuration, Liquid templates, plugin, and posts from `main`. They were removed from the `redesign` branch on 2026-12-19; the date this change is merged into `main` is **[TODO]**. The Version 4 files remain available from the `archive-ver4` tag.
