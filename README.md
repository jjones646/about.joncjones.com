# about.joncjones.com

[![Build Status](https://travis-ci.com/jjones646/joncjones.com.svg?token=66obJcyszSPDZ5hfAzfP)](https://travis-ci.com/jjones646/joncjones.com?token=66obJcyszSPDZ5hfAzfP)

This repo contains my personal website, which is hosted at <http://about.joncjones.com>. It's a [Jekyll](https://jekyllrb.com/) site that GitHub Pages builds and publishes from the `gh-pages` branch.

## Run Locally

Here's how to run the static site locally.

### Install dependencies

```
# make sure we're in the repo's root
cd about.joncjones.com

# install everything from Gemfile
bundle install
```

### Build and Serve

```
# serve the site locally
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

## Edit the Site

| To change | Edit |
| --- | --- |
| Name, tagline, and contact links | `_config.yml` |
| Menu | `_data/navigation.yml` |
| Projects | `_data/projects.yml` (`featured: true` shows one on the homepage) |
| Homepage and bio text | `index.html` and `bio.html` |
| Colors and fonts | the top of `static/css/main.css` |

### Add a Blog Post

Create `_posts/YYYY-MM-DD-some-name.md`. It shows up on the Blogs page, the homepage, and the RSS feed, and is published at `/some-name`.

```
---
title: My New Post
description: One sentence that shows up in the blog list.
tags:
  - Homelab
# optional picture for the blog list
image:
  path: /static/img/my-picture.jpg
  alt: What the picture shows
---

Write the post here in Markdown.
```
