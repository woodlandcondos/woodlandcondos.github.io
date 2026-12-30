# Woodland Condominiums website

Website for Woodland Condominiums in Decatur, IL. The user is the board secretary: comfortable following steps, but keep explanations plain.

Live at https://woodlandcondos.github.io. We moved here from Wix because its mobile layout was broken, so check that changes work on phones.

## Working rules
- Pull before editing. The user may have posted through Pages CMS.
- Show changes and get the user's OK before committing or pushing. GitHub Pages builds from `main`, so pushing to `main` changes the live site.
- The repository is public, including hidden posts and past versions of files. Never add private owner information.

## How it works
- Jekyll site built by GitHub Pages.
- News posts are in `_posts`. `published: false` hides a post from the site, but not from the repository.
- `future: true` is set in `_config.yml`, so a post with a future date appears right away.
- About cards, the contact form's subjects and intro text, and the form address are in `_data/site.yml`.
- The contact form stays off until `form_endpoint` has a Formspree address.
- Files in `/documents` (pdf, doc, docx, xls, xlsx, txt) are listed on the home page automatically, using the file name as the title. Dashes and underscores become spaces.
- The user posts through Pages CMS (https://app.pagescms.org), configured in `.pages.yml`. Keep that file in sync when fields change.
- Files that shouldn't be published on the site go in the `exclude` list in `_config.yml`.
