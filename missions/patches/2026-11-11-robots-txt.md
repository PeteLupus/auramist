PATCH: robots-txt
FILE: robots.txt (new, at the repo root beside index.html and sitemap.xml)
CHANGE: Create the file with exactly these four lines and a final newline:

```
User-agent: *
Allow: /

Sitemap: https://auramist.au/sitemap.xml
```

WHY: The live site answers 404 for /robots.txt (seo-ops mission 012, read 10 Nov 2026); the sitemap already exists at that address and nothing points a crawler to it.
VERIFICATION: `cat robots.txt | wc -l` prints `4`, and `grep -c "https://auramist.au/sitemap.xml" robots.txt` prints `1`. Commit by path: `git add -- robots.txt missions/patches/2026-11-11-robots-txt.md` then `git commit -m "[patch] robots-txt" -- robots.txt missions/patches/2026-11-11-robots-txt.md`. No push.
