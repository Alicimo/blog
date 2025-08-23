# Blog

A Hugo static site blog using the Ananke theme, deployed to https://www.alistair-martin.com/blog/

## Development

```bash
# Start local development server
nix-shell --run "hugo server"
# Or: hugo server

# Create new post
hugo new posts/post-name.md

# Build for production
hugo
```

## Structure

- `content/posts/` - Blog posts (Markdown)
- `static/` - Static assets
- `themes/ananke/` - Hugo theme (submodule)
- `hugo.toml` - Configuration