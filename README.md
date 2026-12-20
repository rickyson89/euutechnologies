# euutechnologies.com

The website for Euu Technologies Inc. and its brands: Euucharge, Euustations, Euumobility and Euubike.

It's a plain static site made of HTML, CSS and a little JavaScript, with no build step. Any static host can serve it as it is, including Cloudflare Pages, Vercel, Netlify and GitHub Pages.

## Structure

| Path | Page |
| --- | --- |
| `index.html` | Home |
| `euucharge/` | Euucharge: how it works, pricing, station sizes, venue form, FAQ |
| `investors/` | Investors: seed round, projections, deck request |
| `euustations/`, `euumobility/`, `euubike/` | Phase 4 brand pages |
| `privacy-policy/`, `terms/` | Legal |
| `404.html` | Not-found page |
| `assets/css/site.css` | All styles and brand colors |
| `assets/js/site.js` | Mobile menu, Brands dropdown and email forms |
| `assets/img/` | Logos and the social share image |

## Brand

- Colors: navy `#000218`, cyan `#00D7D7`, white
- Fonts: Geologica for headings and Inter for body text, both loaded from Google Fonts

## Forms

For now, the forms open the visitor's email app with the details filled in. Venue requests go to business@euutechnologies.com and investor requests go to investors@euutechnologies.com. To collect submissions directly instead, connect a form service or a serverless function in `assets/js/site.js`.

## Team photos

On the home page, each team member is a `.person` block with initials. To add a photo, replace the initials inside `.avatar` with `<img src="/assets/img/team/NAME.jpg" alt="NAME">`.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
