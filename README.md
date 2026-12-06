# website-watchlist

A static HTML/CSS/JS site for movie and TV show watchlists, with a stash for titles you have already watched.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

## What is this

The first, static version of the WatchList idea: a multi-page front-end prototype with no framework and no backend. The idea was later rebuilt as a Vue 3 app in [watchlist](https://github.com/JakubIvacek/watchlist).

## Pages

- `home.html`: landing page
- `watch.html`: watchlists, with a search field and an "add to watchlist" dialog
- `stash.html`: watched titles with filters, sorting and ratings
- `closeup.html`: detail page for a single title
- `admin.html`: admin page
- `login.html`, `signup.html`: authentication forms (with a show/hide password toggle)
- `about.html`: about page

A shared contact dialog is loaded from `contact_modal.html` by `contact.js`.

## Tech stack

Plain HTML, CSS and JavaScript, with Bootstrap 5 (CSS and JS bundled in `css/` and `js/`).

## Run locally

There is no build step. Serve the folder over HTTP, because the contact dialog is loaded with `fetch` and will not work from `file://`:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/home.html.

## Related

- [watchlist](https://github.com/JakubIvacek/watchlist): the newer Vue 3 + TypeScript rewrite
