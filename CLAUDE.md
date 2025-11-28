# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Hexo-based blog using the Butterfly theme. It's a static site generator built with Node.js that generates HTML files from Markdown content.

## Key Commands

```bash
# Install dependencies
pnpm install

# Start local development server
pnpm server
# or
hexo server

# Generate static files for deployment
pnpm build
# or
hexo generate

# Clean generated files and cache
pnpm clean
# or
hexo clean

# Deploy to GitHub (configured for GitHub Pages)
pnpm deploy
# or
hexo deploy

# Create a new post
hexo new "Post Title"

# Create a new page
hexo new page "Page Title"

# Create a new draft
hexo new draft "Draft Title"
```

## Configuration Files

### Main Hexo Configuration
- `_config.yml` - Main Hexo configuration (site title, URL, deployment settings, etc.)
- Site is configured to deploy to GitHub Pages via `hexo-deployer-git`
- Post permalink format: `:year/:month/:day/:title/`

### Theme Configuration
- `themes/butterfly/_config.yml` - Butterfly theme configuration (extensive customization options)
- `_config.landscape.yml` - Landscape theme configuration (unused, kept as placeholder)

## Directory Structure

```
source/_posts/        # Blog posts (Markdown files)
public/              # Generated static site (auto-generated, don't edit)
themes/butterfly/    # Butterfly theme files
scaffolds/           # Templates for new posts/pages/drafts
db.json             # Hexo database cache
.deploy_git/        # Git deployment cache
```

## Post Format

Posts use YAML frontmatter:

```markdown
---
title: Post Title
date: YYYY-MM-DD HH:mm:ss
categories: [category1, category2]
tags: [tag1, tag2]
---

Post content in Markdown...
```

## Theme Details

Butterfly theme is highly customizable with features including:
- Dark mode support
- TOC (Table of Contents) generation
- Code block themes and copy functionality
- Social media integration
- Multiple comment systems (Disqus, Gitalk, Valine, Waline, etc.)
- Analytics integration (Google Analytics, Baidu Analytics, etc.)
- Search functionality (Algolia, local search)
- Background effects and animations
- PWA support

## Deployment

The blog is configured to deploy to GitHub Pages:
- Repository: https://github.com/DoChaoing/myblog.git
- Branch: main
- Deploys using `hexo-deployer-git` plugin

Before deployment, ensure changes are committed to the source repository.

## Package Manager

This project uses **pnpm** (not npm or yarn). Always use `pnpm` commands for installing dependencies.

## Important Notes

- Always run `hexo clean` if you encounter cache issues or unexpected rendering problems
- The `public/` directory is auto-generated and should not be edited directly
- Theme files in `themes/butterfly/` can be modified, but consider theme updates when making changes
- Images and assets should be placed in `source/` or theme's `source/` directories
