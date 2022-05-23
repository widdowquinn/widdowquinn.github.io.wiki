## Installation

- Using the `Minimal Mistakes` theme
    - [https://jekyllthemes.io/theme/minimal-mistakes](https://jekyllthemes.io/theme/minimal-mistakes)

- Fork the theme to own repo, and clone
    - [https://github.com/mmistakes/minimal-mistakes](https://github.com/mmistakes/minimal-mistakes)

```bash
cd <DEVELOPMENT DIRECTORY>
git clone git@github.com:<GITHUB USER>/<NEW REPO NAME>
cd <NEW REPO NAME>
```

- Edit `Gemfile` as instructed:

```ruby
source "https://rubygems.org"

gem "github-pages", group: :jekyll_plugins
```

- Add `jekyll-include-cache` to the `plugins` array of `_config.yml` - if necessary

```yaml
# Plugins (previously gems:)
plugins:
  - jekyll-paginate
  - jekyll-sitemap
  - jekyll-gist
  - jekyll-feed
  - jekyll-include-cache
```

- Fetch and update bundled gems

```bash
bundle
```

- Add remote_theme: `"mmistakes/minimal-mistakes@4.18.1"` to the `_config.yml` file.
    - Remove any other `theme:` or `remote_theme:` entry.

- Remove the following folders and files:
    - `.editorconfig`
    - `.gitattributes`
    - `.github`
    - `/docs`
    - `/test`
    - `CHANGELOG.md`
    - `minimal-mistakes-jekyll.gemspec`
    - `README.md`
    - `screenshot-layouts.png`
    - `screenshot.png`

- Update `Gemfile`

```ruby
source "https://rubygems.org"

# Hello! This is where you manage which Jekyll version is used to run.
# When you want to use a different version, change it below, save the
# file and run `bundle install`. Run Jekyll with `bundle exec`, like so:
#
#     bundle exec jekyll serve
#
# This will help ensure the proper Jekyll version is running.
# Happy Jekylling!

# gem "github-pages", group: :jekyll_plugins

# To upgrade, run `bundle update`.

gem "jekyll"
gem "minimal-mistakes-jekyll"

# The following plugins are automatically loaded by the theme-gem:
#   gem "jekyll-paginate"
#   gem "jekyll-sitemap"
#   gem "jekyll-gist"
#   gem "jekyll-feed"
#   gem "jekyll-include-cache"
#
# If you have any other plugins, put them here!
group :jekyll_plugins do
    gem "github-pages"
end
```

- Install gems

```bash
bundle install
```

## Serve the site locally

- Serve site

```bash
$ bundle exec jekyll serve
Configuration file: <DEVELOPMENT DIRECTORY>/<NEW REPO NAME>/_config.yml
            Source: <DEVELOPMENT DIRECTORY>/<NEW REPO NAME>
       Destination: <DEVELOPMENT DIRECTORY>/<NEW REPO NAME>/_site
 Incremental build: disabled. Enable with --incremental
      Generating... 
Invalid theme folder: _sass
      Remote Theme: Using theme mmistakes/minimal-mistakes
       Jekyll Feed: Generating feed for posts
   GitHub Metadata: No GitHub API authentication could be found. Some fields may be missing or have incorrect data.
                    done in 20.58 seconds.
 Auto-regeneration: enabled for '<DEVELOPMENT DIRECTORY>/<NEW REPO NAME>'
    Server address: http://127.0.0.1:4000
  Server running... press ctrl-c to stop.
[2020-02-16 17:50:30] ERROR `/favicon.ico' not found.
```

- Then open the local site in your browser

## Configure the site

- See [https://mmistakes.github.io/minimal-mistakes/docs/configuration/](https://mmistakes.github.io/minimal-mistakes/docs/configuration/)

- Edit `Site Settings`
    - `locale`
    - `title`
    - `name`
    - `description`
    - `url`
    - `repository`
    - `teaser`
    - `logo`

- Edit `Social Sharing`
    - `twitter`

- Edit `Site Author`
    - `name`
    - `avatar`
    - `bio`
    - `location`
    - `email`
    - `links`
        - Email, Website, Twitter, GitHub

- Edit `timezone`

- Edit `Site Footer`
    - Twitter, GitHub
    - Add `LinkedIn`

```yaml
    - label: "LinkedIn"
      icon: "fab fa-fw fa-linkedin"
      url: "https://www.linkedin.com/in/leighton-pritchard-7b05111/"
```

- Change the `skin`
    - `minimal_mistakes_skin: "dark"`