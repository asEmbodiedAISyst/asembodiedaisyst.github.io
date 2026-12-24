# asembodiedaisyst.github.io

This repository is the root of <https://asembodiedaisyst.github.io/>. It holds only the files that must sit at the root of the domain.

| File | Purpose |
| --- | --- |
| `robots.txt` | Allows all crawlers. |
| `llms.txt` | Entry point for language models. It links to the `llms.txt` of each project. |
| `index.html` | Redirects to the [asFinger site](https://asfinger.projects.weijinqi.com/). |
| `google456cba31eb876753.html` | Google Search Console verification of the site. Do not remove it, or the property loses its verification. |

The asFinger site is built from [asEmbodiedAISyst/asFinger](https://github.com/asEmbodiedAISyst/asFinger) and has its own domain, <https://asfinger.projects.weijinqi.com/>, with its own `robots.txt`, sitemap and `llms.txt`. GitHub Pages redirects the old address `https://asembodiedaisyst.github.io/asFinger/` there. When a project gets a site under this domain, add it to `llms.txt` and add its sitemap to `robots.txt`.
