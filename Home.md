After years of using Micro.blog, I decided to migrate to a self-hosted Hugo site. Here's how I did it, the challenges I faced, and the tools I built to automate the process.

## Why Migrate?

Micro.blog is excellent for its simplicity and community, but I wanted:

- Full control over my site's structure and URLs
- The flexibility to use any theme or layout
- A Git-based workflow for content management
- The ability to customize every aspect of the publishing pipeline

## The Migration Process

### Step 1: Export from Micro.blog

Micro.blog provides several export options in your account settings. You'll need to export **two files** for a complete migration:

1. **"Export theme and Markdown"** (.zip file) - Contains Hugo-formatted markdown posts with TOML frontmatter
2. **"Export new archive"** (.bar file) - Contains all images and uploads

After downloading and extracting both archives, I had:

- 331 posts in Hugo-ready Markdown format (from the .zip)
- All images preserved in an uploads folder (from the .bar)
- Post metadata (dates, categories)
- Clean starting point for Hugo migration

### Step 2: Choose a Theme

I forked the mnml theme from Micro.blog and adapted it for Hugo as [mnml-hugo](https://github.com/shawnyeager/mnml-hugo). This gave me a familiar aesthetic while allowing customization.

### Step 3: Clean Up the Mess

The exported content had several issues:

- Filenames prefixed with dates (`2024-01-15-my-post.md`)
- Inconsistent frontmatter formatting
- Empty title and slug fields
- Date-based permalink structure

This is where automation became essential.

## The Refactoring Scripts

I created a set of Python scripts to automate the cleanup. You can run them individually for granular control, or use the wrapper script for a one-command migration:

```bash
# One-command migration with safety checks
python3 migrate.py --dry-run  # Preview changes
python3 migrate.py            # Run migration
```

The individual scripts:

### 1. Standardize Frontmatter

The export had inconsistent TOML formatting:

```toml
title = ""
date = 2024-01-15T10:30:00-05:00
categories = [ "Writing" ]
```

The script cleaned this to:

```toml
date = "2024-01-15T10:30:00-05:00"
categories = ["Writing"]
```

Removing empty fields and quoting dates made the frontmatter cleaner and more consistent.

### 2. Simplify Filenames

Date prefixes in filenames were redundant since Hugo already tracks dates in frontmatter. The script removed `YYYY-MM-DD-` prefixes from 328 files:

- `2024-01-15-my-post.md` → `my-post.md`

This made the content directory much easier to navigate.

### 3. Generate Slugs

The most challenging part: creating URL-friendly slugs for 331 posts. Micro.blog used date-based URLs, but I wanted clean, readable slugs.

The script uses different strategies:

- **For titled posts:** Slugify the title (`"My Great Post"` → `my-great-post`)
- **For notes:** Extract the first 6 words (`"First six words of the post..."` → `first-six-words-of-the`)

It handles collisions by appending numbers and includes all words (even short ones like "of" and "the") for readability.

### 4. Permalink Configuration

With slugs in place, I simplified Hugo's permalink structure:

```toml
[permalinks]
  post = "/:slug/"
```

This changed URLs from:

- `https://shawnyeager.org/2024/01/15/my-post/`

To:

- `https://shawnyeager.org/my-post/`

Cleaner, more memorable, and easier to share.

## Image Processing

One of Hugo's most powerful features is built-in image processing. The migration scripts now include a tool to enable this for your images.

### The Problem

Exported Micro.blog images are placed in `static/images/` by default. These are served as-is without any processing - large file sizes, no responsive images, no modern formats.

### The Solution

Hugo can automatically process images placed in `assets/images/`:

- **WebP conversion** - Modern format with better compression
- **Responsive srcsets** - Multiple sizes (400w, 800w, 1200w)
- **Lazy loading** - Images load only when needed
- **Proper dimensions** - Width/height attributes prevent layout shift

### How It Works

The migration toolkit includes `migrate_images.py`:

```bash
# Preview what would change
python3 migrate_images.py --dry-run

# Migrate images from a specific year
python3 migrate_images.py --year 2024

# Migrate all images
python3 migrate_images.py
```

The script moves images from `static/images/` to `assets/images/`. The markdown paths stay the same (`images/2024/photo.jpg`), but Hugo automatically detects and processes images from `assets/`.

### What Gets Processed

- **Images** - JPG, PNG, GIF converted to WebP with responsive srcsets
- **Videos** - Stay in `static/` (videos aren't processed by Hugo)

### Requirements

- **Hugo Extended** - Required for image processing support
- **Theme support** - Your theme needs image render hooks or shortcodes

The [mnml-hugo](https://github.com/shawnyeager/mnml-hugo) theme includes both:

- Custom render hooks that automatically process markdown images
- An `img` shortcode for manual control

### Migration Strategy

I recommend a gradual approach:

1. **Start with recent images** - `python3 migrate_images.py --year 2024`
2. **Test thoroughly** - Run `hugo server` and check your site
3. **Verify WebP generation** - Check the `public/images/` directory for WebP files
4. **Continue by year** - Migrate 2023, 2022, etc.

This lets you catch any issues early without migrating everything at once.

## Setting Up a CMS

Static sites are great, but editing Markdown in a text editor isn't always convenient. I evaluated several headless CMS options:

### Tina CMS

Looked promising but felt heavy and complex for my needs.

### Decap CMS (formerly Netlify CMS)

Solid option but development has slowed.

### Sveltia CMS

A modern, lightweight alternative to Decap with better UX and active development. **This is what I chose.**

Setting up Sveltia required:

1. Creating a GitHub OAuth app
2. Configuring OAuth in Netlify
3. Adding a CMS config file

Now I can create and edit posts through a clean web interface while content stays in Git.

## The Results

The migration was successful:

- 331 posts migrated with clean URLs
- Simplified permalink structure
- Standardized, maintainable frontmatter
- Modern CMS for content editing
- Full Git-based workflow

## Open Source Tools

I've released the migration scripts as an open-source project: [microblog-to-hugo](https://github.com/shawnyeager/microblog-to-hugo)

The toolkit includes:

- **One-command migration** with `migrate.py` wrapper script
- **Individual scripts** for granular control
- **Image migration** with `migrate_images.py`
- **Dry-run mode** to preview changes safely
- **Comprehensive documentation** with examples

Use cases:

- Micro.blog to Hugo migrations
- General Hugo content refactoring
- Slug generation
- Frontmatter standardization
- Image optimization

## Lessons Learned

1. **Automate repetitive tasks** - Manually editing 331 files would have been error-prone and time-consuming. The migration scripts saved hours of work.
2. **URLs matter** - Choose a permalink structure you'll be happy with long-term. Changing URLs later is painful.
3. **Git is your friend** - Every change was committed to a branch, making it easy to test and revert if needed.

## Should You Migrate?

Micro.blog remains an excellent platform. Consider migrating if you:

- Want full control over hosting and infrastructure
- Need advanced customization beyond what Micro.blog offers
- Prefer a Git-based publishing workflow
- Want to experiment with different static site generators

Stay with Micro.blog if you:

- Value simplicity and "it just works"
- Appreciate the integrated community features
- Don't want to manage hosting and deployments
- Prefer the managed, hassle-free experience

## What's Next?

With the migration complete, I'm focused on:

- Writing more frequently (easier now with the CMS)
- Refining the CMS workflow
- Adding Micropub support for posting from mobile apps
- Integrating with [Indie Book Club](https://indiebookclub.biz/documentation) for book tracking

The migration took effort, but I now have a publishing platform that's exactly what I want.

---

**Tools mentioned:**

- [Hugo](https://gohugo.io) - Static site generator
- [Micro.blog](https://micro.blog) - Hosted microblogging platform
- [Sveltia CMS](https://github.com/sveltia/sveltia-cms) - Modern headless CMS
- [mnml-hugo](https://github.com/shawnyeager/mnml-hugo) - Minimalist Hugo theme
- [microblog-to-hugo](https://github.com/shawnyeager/microblog-to-hugo) - Migration scripts
- [Netlify](https://netlify.com) - Hosting and deployment

**Questions? Feedback?** [Open an issue](https://github.com/shawnyeager/microblog-to-hugo/issues) or reach out.