# Bruno Cullen — Portfolio

Personal portfolio of Bruno Cullen, senior product designer.
Static site hosted on GitHub Pages, updated gradually.

Live: https://brunocullen.github.io/portfolio/

Featured cases: PlaceRH, Agora é Manchete, SolarView and INPE.

## Structure

- `index.html` — the whole site: HTML, CSS and JavaScript in one file,
  commented section by section
- `assets/` — case images and animated covers, as separate files so the
  browser caches them and the page itself stays light

## How it works

- No framework and no build step. Plain HTML, CSS and JavaScript,
  so the site loads fast and any static host can serve it.
- Cases are data. Each case is an object in the script and its page is
  rendered from that data. `VISIBLE_CASE_IDS` controls which cases are
  public; incomplete cases stay in the code, hidden, and are switched
  on gradually as they are finished.
- English by default with a Portuguese toggle. All texts live in a
  dictionary in the script, so both languages share one layout.
- Mobile first. The layout never exceeds the phone width, the hero
  fills the smartphone screen, and project images always show whole,
  without cropping.
- Case galleries use large images, two columns on desktop and one on
  phones. Clicking any gallery image opens it full screen in a
  lightbox, with caption and previous/next navigation, so recruiters
  can inspect the screens in detail.
- Animated covers are short looping videos with no zoom and identical
  first and last frames, so the loop is seamless.
- Hosted on GitHub Pages from the `main` branch. Every push
  republishes the site. `.nojekyll` keeps GitHub Pages serving the
  files exactly as they are.
