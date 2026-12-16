# Mind Cache

A small digital library for CSE students: a curated catalog of engineering textbooks, a featured video lecture, and a form to request a book.

**Live:** [mindcache-website-iota.vercel.app](https://mindcache-website-iota.vercel.app)

## Pages

| File | What |
| --- | --- |
| `index.html` | Home: what Mind Cache is, featured books, useful links |
| `catalog.html` | Book catalog of engineering textbooks and a featured video lecture |
| `contact.html` | Request a Book form (client-side validation) |
| `style.css` | Shared styles and colour palette (`--indigo`, `--salvia`, `--gray`) |
| `covers/` | Book front cover images |
| `docs/` | [Top 10 Engineering Books (PDF)](docs/mind-cache-top-10-engineering-books.pdf), a printable catalog of the ten books |

Built with plain HTML and CSS plus Bootstrap 5 from a CDN. No build step.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```
