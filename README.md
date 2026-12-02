# asembodiedaisyst.github.io

This repository is the root of <https://asembodiedaisyst.github.io/>. It holds only the files that must sit at the root of the domain.

| File | Purpose |
| --- | --- |
| `robots.txt` | Allows all crawlers and names the sitemap of the asFinger site. |
| `llms.txt` | Entry point for language models. It links to the `llms.txt` of each project. |
| `index.html` | Redirects to the [asFinger site](https://asembodiedaisyst.github.io/asFinger/). |

The asFinger site itself is built from [asEmbodiedAISyst/asFinger](https://github.com/asEmbodiedAISyst/asFinger). When another project gets a site under this domain, add it to `llms.txt` and add its sitemap to `robots.txt`.
