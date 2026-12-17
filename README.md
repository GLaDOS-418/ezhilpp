# EzhilPP

Clean and minimal personal blog and portfolio theme for Hugo. Forked from [Ezhil](https://github.com/vividvilla/ezhil).

## Demo

[View the theme in use](https://glados-418.github.io/)

![Screenshot](images/screenshot-light.png "Ezhil light theme")
![Screenshot](images/screenshot-dark.png "Ezhil dark theme")

## Features

* Clean and minimal
* Dark mode (auto-detect from OS + manual toggle with persistence)
* Responsive
* Supports tags (with bordered pills and post count)
* Social media links
* Google Analytics integration
* Syntax highlighting (Chroma, class-based for light/dark theme switching)
* Twitter cards and opengraph tags support
* Disqus and Giscus comments
* Hugo RSS feeds
* Custom CSS/JS
* Social media sharing buttons
* Default `og:image` and `twitter:image` values
* MermaidJS diagram support with pan-and-zoom and **hand-drawn sketch style**
* **Dashed borders** around code blocks, mermaid diagrams, and images
* **Toolbar copy buttons** on code blocks and mermaid diagrams
* **Notes section** - short technical entries
* **Reading time** display on posts and notes
* **Last updated date** shown when content has been modified
* **Sticky header** with bottom border
* **Sticky heading breadcrumb trail** on posts and notes (tracks h2/h3 hierarchy)
* **Sticky footer** pushed to viewport bottom on short pages

## Installation

This setup has been tested with Hugo 0.172.3. To create a site, run:

```sh
hugo new site my-blog
cd my-blog
git clone https://github.com/GLaDOS-418/ezhilpp.git themes/ezhil
```

## Configuration

Replace the contents of `hugo.toml` with this starter configuration. Set `baseURL` to your site's URL before you publish.

```toml
baseURL = "https://example.org/"
locale = "en-us"
title = "My personal blog"
theme = "ezhil"

copyright = "© Copyright notice"

summaryLength = 20

[pagination]
pagerSize = 10

[markup.highlight]
codeFences = true
guessSyntax = true
noClasses = false

[params]
    # Blog subtitle which appears below blog title. Supports markdown.
    subtitle = "Clean and minimal personal [blog theme for Hugo](https://github.com/GLaDOS-418/ezhilpp.git)"

    # Content types which are included in home page recent posts list.
    mainSections = ["posts"]

    # Number of recent notes to show on the homepage (Optional). Defaults to 5.
    # notesOnHomepage = 5

    # Keep comments off standalone pages by default.
    disableCommentsTypes = ["page"]

    # If social media links are enabled then enable this to fetch icons from CDN instead of hosted on your site.
    featherIconsCDN = true

    # Specify favicon (icons/i.png maps to static/icons/i.png). No favicon if not defined.
    # favicon = "icons/myicon.png"

    # Switch to dark mode or auto detect mode from OS (Optional).
    # "auto" will follow OS preference, user can toggle manually (persisted in localStorage).
    # Use dark to start with the dark stylesheet.
    mode = "auto"

    # Custom CSS added to default styles. Files added to `static` folder is copied as it is to
    # root by Hugo. For example if you have custom CSS file under `static/css/custom.css` then
    # you can specify custom css path as `css/custom.css`.
    # customCSS = "css/custom.css"
    # Custom CSS added to dark mode style.
    # customDarkCSS = "css/custom-dark.css"

    # Custom list of Javascript files to load. Just like custom CSS you can place js files under
    # `static/js` folder and specify path here as `js/script-name.js`. You can also specify full url,
    # for example you may want to include external JS library.
    # customJS = ["js/abc.js"]

    # default value for og:image and twitter:image attributes of meta tags
    # featureImage = "/images/feature.jpg"

[params.shareButtons]
size = "small"
networks = ["reddit", "email"]

# Main menu which appears below site header.
[[menu.main]]
name = "Home"
pageRef = "/"
weight = 1

[[menu.main]]
name = "All posts"
pageRef = "/posts"
weight = 2

[[menu.main]]
name = "Notes"
pageRef = "/notes"
weight = 3

[[menu.main]]
name = "Series"
pageRef = "/series"
weight = 4

[[menu.main]]
name = "Tags"
pageRef = "/tags"
weight = 5

[[menu.main]]
name = "About"
pageRef = "/about"
weight = 6

# Social media links which shows up on site header.
# Uses feather icons for icons. You can [search icon names from here](https://feathericons.com/).
[[params.social]]
name = "Github"
icon = "github"
url = "https://github.com/GLaDOS-418/ezhilpp.git"

[[params.social]]
name = "Twitter"
icon = "twitter"
url = "https://twitter.com/gohugoio"

# Enable tags.
[taxonomies]
   tag = "tags"
   series = "series"
```

Use `pageRef` for links to pages in your site. The theme hides links to missing pages and empty sections or taxonomies. About appears when `content/about.md` is available in the build. Series appears when the build includes a post in a series. Use `url` for external links.

Create a test post and note, then start the preview with drafts enabled:

```sh
hugo new content posts/hello.md
hugo new content notes/first-note.md
hugo server --buildDrafts
```

Open the URL Hugo prints. Set `comments: false` in a draft's front matter if you want to hide the comment widget until you configure it. For a production build, set `draft: false` in the content you want to publish, then run `hugo --minify`.

To enable Google Analytics, add your GA4 measurement ID:

```toml
[services.googleAnalytics]
ID = "G-XXXXXXXXXX"
```

## Content type

You can specify content type with field `type` in your content. For example static pages can be set as type `page` which are excluded from recent posts and all posts page. You can use site params `mainSections` and `disableCommentsTypes` to control which page types are excluded from recent posts and Disqus comments respectively.

```md
---
title: "About"
date: 2019-04-19T21:37:58+05:30
type: "page"
---

This is some static page where you can write about yourself.
```

## Comments

The theme selects Giscus by default. Use the repository and discussion settings from [the Giscus setup page](https://giscus.app/) in `[params.giscus]`. The theme reads the reactions option as `restrictionsEnabled`.

```toml
[params.giscus]
repo = "owner/repo"
repoId = "YOUR_REPOSITORY_ID"
category = "Announcements"
categoryId = "YOUR_CATEGORY_ID"
mapping = "pathname"
strict = "1"
restrictionsEnabled = "1"
emitMetadata = "0"
inputPosition = "top"
theme = "light_high_contrast"
lang = "en"
loading = "lazy"
crossorigin = "anonymous"
```

To use Disqus, set `shortname` under `[services.disqus]` in `hugo.toml` and add `commentsApp: disqus` to the page's front matter.

You can also disable comments (disqus/giscus) from contents selectively or for all contents with certain content type. Use content field `comments` to disable comments from certain contents.

```md
---
title: "Content without comments"
date: 2019-04-19T21:37:58+05:30
comments: false
---

This is a content without comments.
```

You can also disable comments for certain content types by using site param `disableCommentsTypes`. You can check config section above for example.

## Social Media Sharing Buttons

See [hugo-share-buttons](https://github.com/Stals/hugo-share-buttons) for more information.

## Default `og:image` and `twitter:image`

If no `ogImage` or `twitterImage` tag is defined in the front-matter, the values fallback to the `featureImage` param from the site config.

See [this article](https://www.freecodecamp.org/news/what-is-open-graph-and-how-can-i-use-it-for-my-website/) for more information on `og:image`.

## Sample front-matter of a page
``` md
---
title: "page title"
description: "page description which also shows up as a short not on index page"
date: 2021-04-19T17:18:54+05:30
tags: [tag-1,tag-2]
ogImage: '/path/to/image/for/og_graph_image.jpg'
twitterImage: '/path/to/image/for/twitter_image.jpg'
draft: false
socialshare: true
---
```

## Shortcodes

- use `{{< toc >}}` anywhere in the markdown to render table of contents like:
```
# Outline
- header 1
    - inner header 1
- header 2
```

## Syntax Highlighting

Hugo uses [Chroma](https://github.com/alecthomas/chroma) for server-side syntax highlighting. This theme uses **class-based** highlighting (`noClasses = false`) so that light/dark themes can be toggled via CSS.

### Configuration

```toml
[markup.highlight]
  codeFences = true     # Enable fenced code blocks
  guessSyntax = true    # Auto-detect language
  noClasses = false     # Use CSS classes (required for theme switching)
```

> **Note:** Changing `noClasses` requires a full Hugo server restart.

### Highlighting Options

Use Hugo's [highlight processing instruction](https://gohugo.io/content-management/syntax-highlighting/#highlight-processing-instruction) in fenced code blocks:

````markdown
```go {linenos=true, hl_lines=["3-5", 8], linenostart=10}
package main

import "fmt"

func main() {
    fmt.Println("Hello")
    fmt.Println("World")
    fmt.Println("!")
}
```
````

Available options:

| Option | Description | Example |
|--------|-------------|---------|
| `linenos` | Show line numbers | `linenos=true` |
| `linenostart` | Starting line number | `linenostart=42` |
| `hl_lines` | Highlight specific lines (relative to block, not linenostart) | `hl_lines=["2-4", 7]` |
| `lineanchors` | Add anchor IDs to each line for linking | `lineanchors=mycode` |
| `anchorlinenos` | Make line numbers clickable anchors (requires `lineanchors`) | `anchorlinenos=true` |
| `hl_inline` | Inline highlighting (no block wrapper) | `hl_inline=true` |

You can also use the `highlight` shortcode for more control:

```markdown
{{</* highlight python "linenos=table, hl_lines=2" */>}}
def hello():
    print("highlighted line")
    return True
{{</* /highlight */>}}
```

### Changing Syntax Themes

Generate new theme CSS with:

```sh
# Light theme
hugo gen chromastyles --style=modus-operandi > static/css/syntax-light.css

# Dark theme (wrap output in @media and data-theme selectors — see existing file)
hugo gen chromastyles --style=onedark > /tmp/dark-tokens.css
```

Browse all available themes: https://xyproto.github.io/splash/docs/all.html

### Visual Enhancements

Code blocks are wrapped in a **dashed border** with a **toolbar strip** at the top containing a copy-to-clipboard button. These styles adapt to dark mode automatically.

## SVG diagrams using MermaidJS
draw SVG diagrams using [MermaidJS]( https://mermaid.js.org/) v11. Theme used is *'forest'* with a **hand-drawn sketch style** (`look: 'handDrawn'`) for a more organic, Excalidraw-like appearance. A fixed seed (`handDrawnSeed: 42`) ensures diagrams render consistently across page loads.
You can draw as many diagram as possible.

Pan-and-Zoom of these diagrams is enabled via [bumbu/svg-pan-zoom]( https://github.com/bumbu/svg-pan-zoom ),
since these features are neither supported by Hugo nor by MermaidJS ([#1860](https://github.com/mermaid-js/mermaid/issues/1860)).

Above two scripts are loaded only when there's at least one `mermaid` diagram.

Add a Mermaid diagram to a post with a fenced code block:

````markdown
```mermaid
---
title: Simple sample
---
stateDiagram-v2
    [*] --> Still
```
````

Here's how the above will look:

![mermaidjs-stateDiagram-screenshot](images/screenshot-mermaidjs-stateDiagram.png "sample mermaidjs statediagram")

## Excalidraw diagrams

Place a transparent SVG at `static/images/excalidraw/example.svg` and put the Obsidian embed on its own line in a post:

```markdown
![[Excalidraw/example.excalidraw.md|A description of the diagram]]
```

The theme uses the part after `|` for alt text and displays the matching SVG. Supply the SVG before you run Hugo. The theme inverts the drawing colors in dark mode, which works well for monochrome diagrams. The blog's export workflow is documented in the [vault README](https://github.com/GLaDOS-418/vault_blog_mirror#add-an-excalidraw-drawing).

## Theme TODO

- [ ] Support separate light and dark Excalidraw SVG exports for colored diagrams. Display the export that matches the active theme so colors keep their intended meaning.

## Images and links

Put regular post images under `static/images/` and link to them with Markdown, for example `![Example](images/example.png)`. The theme adds the leading slash. When you link to another post, use its published URL or Hugo's `relref` shortcode.

The theme omits the HTML `<base>` tag so links such as `#section` jump to headings on the current page. The image render hook resolves paths such as `images/example.png` from the site root. [Hugo issue #811](https://github.com/gohugoio/hugo/issues/811)

## Notes section

Notes are short technical entries. They have their own list and page templates and appear under "Recent notes" on the homepage.

### Setup

1. Create `content/notes/` in your site
2. Add a menu entry in your site config:
```toml
[[menu.main]]
name = "Notes"
pageRef = "/notes"
weight = 3
```
3. Create a note with Hugo:
```sh
hugo new content notes/my-first-note.md
```

### Front-matter

```md
---
title: "Something I learned today"
date: 2024-01-01
description: "A short description shown on the list page"
tags:
  - cpp
draft: false
socialshare: true
---
```

The homepage shows the latest 5 notes by default. Configure via `notesOnHomepage` param:
```toml
[params]
    notesOnHomepage = 10
```

Hugo auto-generates a separate RSS feed at `/notes/index.xml`. Tags are shared across posts and notes.

## Post series

Add `series = "series"` to `[taxonomies]` in `hugo.toml`. In each article’s front matter, set the series name and reading order.

```yaml
Series: Queue Design
series_weight: 10
```

Hugo groups series names regardless of letter case. Write the name as you want it to appear and give each part a different weight. Hugo lists smaller weights first. Weights such as 10, 20, and 30 leave room to insert an article later.

The theme shows a **Series** block before the article body. The series name links to its page, and the ordered list marks the current post with *You Are Here*. The block uses the theme’s red in light and dark mode. The article’s table of contents stays where you put it.

Hugo lists the series at `/series/`. To add an introduction to **Queue Design**, create `content/series/queue-design/_index.md` and write it below the front matter.

## Dark Mode Toggle

When `mode = "auto"`, the theme follows the OS color scheme preference on first visit. A toggle button (moon/sun icon) appears in the navigation bar, allowing users to manually switch between dark and light mode. The preference is persisted in `localStorage`.

The toggle cycles between dark and light. To reset to system default, clear `localStorage` or use browser devtools.

## Heading Breadcrumb Trail

On posts and notes, a sticky breadcrumb trail appears below the header as you scroll. It tracks the current `h2` and `h3` headings:

```
Section > Subsection
```

Each breadcrumb item is clickable to jump to that heading. The trail disappears when scrolled back to the top.

## Credits

* [Ezhil](https://github.com/vividvilla/ezhil) - the original theme by Vivek R
* [Feather Icons](https://feathericons.com/) - for icons
* [Zen habits](https://zenhabits.net/) - for demo content
* [Giscus](https://giscus.app/) - for comments
* [MermaidJS](https://mermaid.js.org/) - for diagrams
* [hugo-share-buttons](https://github.com/Stals/hugo-share-buttons) - for social media share buttons
* [svg-pan-zoom](https://github.com/bumbu/svg-pan-zoom) - for pan-and-zoom of MermaidJS diagrams
