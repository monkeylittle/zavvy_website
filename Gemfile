# Local-preview tooling only. The live site is built by GitHub Pages
# from `main` — no local build step is required to ship. This Gemfile
# just lets a contributor render the site locally:
#
#   bundle install
#   bundle exec jekyll serve   # http://localhost:4000
#
# The plugins mirror _config.yml's `plugins:` list.
source "https://rubygems.org"

gem "jekyll", "~> 4.4"
gem "jekyll-seo-tag", "~> 2.9"
gem "jekyll-sitemap", "~> 1.4"

# Ruby 3+ dropped webrick from the standard library; `jekyll serve`
# needs it for the local dev server.
gem "webrick", "~> 1.9"
