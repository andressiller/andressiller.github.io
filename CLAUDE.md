# Andres Siller Portfolio: notes for Claude

The one-page video portfolio of Andres Siller, a senior video producer and director in San Francisco. It is the URL Andres gives on job applications.

- **Live site:** https://andressiller.github.io, served by GitHub Pages from the `main` branch of `andressiller/andressiller.github.io`. A push to `main` redeploys in about a minute.
- **This file is public.** The repository is public, and GitHub Pages also serves this file at /CLAUDE.md. Keep private details out of it, and out of the site.

## Working with Andres

- Push each requested edit straight to `main`, with no pull request. Then check the deploy: `gh api repos/andressiller/andressiller.github.io/actions/runs --jq '.workflow_runs[0] | [.status, .conclusion, .head_sha[:7]] | @tsv'`.
- When Andres says "Don't make any edits till we figure this out" or asks for options, give examples in chat first and change nothing until Andres picks one.
- When Andres asks for rewording, give 3–4 options, keep their meaning and facts, and recommend one.
- Use Andres's copy word for word. Fix only clear typos, and say which (for example "shot ," → "shot,", "edit" → "edited").
- When Andres refers to photos by number, use the numbering they used, and say how you read it.
- Andres reviews screenshots. Send desktop and phone screenshots of visual changes, and test widths from 320px to 1920px for overflow and wrapping.
- Never invent credits, results, or metrics. If a stat isn't given, ask.
- Hosts such as github.io, i.ytimg.com, TikTok, and Instagram can't be loaded from a cloud session. Andres checks those on the live site.

## Content Rules

- **Never show:** a phone number, a resume or resume download, the personal email from the resume, or anything about relocation. The only email on the site is **siller.productions@gmail.com**.
- **Work arrangement:** open to remote or hybrid work, and will not relocate. The site says nothing about either (Andres asked to remove the sentence).
- **Never mention Tiffany & Co.** anywhere.
- **Credits:** use the roles from Andres's portfolio PDF. Don't present campaign-wide results as personal ones.
- **Experience:** say "over a decade", not "13+ years".

## Writing Style

- **Title Case** for headings, titles, labels, buttons, nav, roles, formats, and short sub-lines, for example "Shooter, Editor & Producer" or "Short-Form Cuts for Instagram and TikTok".
- **Full sentences stay in sentence case:** paragraphs, project notes, job summaries, the hero text, one-liners, and the Photography subtitle ("Snapping photos outside is fun.").
- **Serial (Oxford) comma everywhere:** "apples, bananas, and oranges".
  - **Exception:** credit lines that use "&" keep no comma before it ("Writer, Director & Producer"). Andres confirmed this.
  - Where lists are nested, use semicolons (see the Camera tool line).
- **Headings end in a period,** for example "Selected Work.", "Social Highlights.", "Photography.", "Experience.", "Toolkit.", "Get in Touch.", and "From Concept to Final Delivery."
- **Tone:** confident and plain. Andres prefers short, punchy lines over long explanations.
- Movie titles go in quotation marks: “Dog”. "RX 500h" follows Lexus's spelling.

## Design

**Aesthetic:** sleek, modern, and minimal, like scrolling an Apple product page. It alternates black, white, and light gray bands, with large type and generous margins. **Every part of a card should have a purpose.** Andres dislikes large empty gaps inside cards and oversized thumbnails.

**Typography**
- **Arca Majora 3** (Hanken Design Co.) is the main font. It's self-hosted in `fonts/`, Bold (700) and Heavy (900) only, with full lowercase. It's used for headings, titles, labels, buttons, nav, chips, numbers, sub-lines, and meta lines.
- **Inter** (Google Fonts, 400–600) is used for long paragraphs: the bio, project notes, job summaries, tile text, the featured card's one-liner, fine print, and the footer.
- The font's license (hanken.co/eula) for web embedding hasn't been confirmed yet.

**Color palette** (CSS variables in `index.html`)

| Use | Value |
|---|---|
| Text on light (`--ink`) | #1d1d1f |
| Secondary text on light (`--mute`) | #6e6e73 |
| Secondary text on dark (`--muted`) | #86868b |
| Light band and tiles (`--light`) | #f5f5f7 |
| Primary button (`--blue`) | #0071e3 |
| Links and accents on dark (`--blued`) | #2997ff |
| Dark bands | #000 |
| Dark cards, hover | #1d1d1f, #2a2a2d |
| "My Favorite" tag | rgba(41,151,255,.16) background, #2997ff text |

**Shapes:** pill buttons (980px radius), 44px minimum tap targets, cards with an 18–24px radius, and a sticky blurred black nav.

## Architecture

- `index.html`: the whole site, with inline CSS and JS. Content lives in JS arrays (`work`, `social`, `jobs`, `tools`, `photos`) rendered with `map().join('')` and escaped with `esc()`.
- **Live mode:** the `live` class is set on real hosts. In live mode, cards open a `<dialog>` video player (youtube-nocookie, Drive `/preview`, Vimeo). Elsewhere they open links in a new tab.
- `fonts/`: Arca Majora WOFF2 files.
- `img/ign-on-the-six.jpg`: IGN on the Six thumbnail.
- `img/patrick-bagman.jpg`: featured social still (cropped to remove Instagram's mute icon and a light edge line).
- `img/photos/NAME.webp`: full-size photos (2000px tall). `NAME-s.webp` is the gallery size (1240px tall). They're re-encoded, so no EXIF or GPS data is included.
- `.nojekyll` and `README.md`: Andres's own files. Leave them untouched.

## Page Sections (in order)

1. **Nav:** Work, Social, About, Photos, Experience, Contact. On phones the links are tightened to 12px gaps and 13px text so all six fit.
2. **Hero (black)**
   - Role line: "Senior Video Producer and Director". The name, then "Hello there.", then: "Telling stories through video is both my profession and my passion. I produce, shoot, and edit everything from branded content and product launches to documentaries. Previously at Peak Design, 100 Thieves, and IGN Entertainment."
   - Buttons: "See the Work" and "Get in Touch".
   - Reel: a 3×2 mosaic of YouTube thumbnails (the Vimeo thumbnail is removed), caption "Reel 2026". It plays https://vimeo.com/158551706.
   - "Brands I've Worked With": MGM, Lexus, Adobe, Twitch, Intel, Heineken, Ubisoft, Sony, AT&T, Amazon Studios, MSI, Honda, Taco Bell, White Castle, Peak Design, National Geographic Learning, and USAA.
3. **Selected Work (white):** a filterable grid with the chips All, Product Launches, Branded Series, and Documentaries. No years are shown. The order is Andres's:
   1. Roller Pro
   2. Pro Tripod with Jimmy Chin
   3. City Line Launch
   4. Fast Travel: Brussels
   5. 100 Thieves x Channing Tatum
   6. IGN Rigz
   7. Attack on Titan Apparel: Behind the Scenes
   8. Racing a Lexus Prototype
   9. The Making of Car Crash
   10. IGN on the Six: Season 1 Wrap Sizzle
   11. Travel Line Expansion
   12. Outdoor Line
   13. The Making of Detroit: Become Human
   14. The Making of Shadow of the Tomb Raider
   15. Charging Moto Mounts

   Featured cards span the full width. If an odd card is left over at the end, it spans too.
4. **Social Highlights (black):** the sub-line is "Short-Form Cuts for Instagram and TikTok". The hierarchy is the favorite first, then the rest by views.
   - **Patrick Bagman:** the "My Favorite" card spans 2 of 3 columns on desktop. It shows the title as hero text, the one-liner "Discount Patrick Bateman tries to sell you the new Roller Pro in the only way he knows how.", a smaller "821K Views", "Peak Design Parody Skit", "Shooter, Director & Producer", "Watch on Instagram", and the still on the right, sized so the title stays on one line.
   - **1.3M, 100 Thieves x Channing Tatum** (right third of the top row, centered content): "Views Across Instagram and TikTok", MGM / United Artists, "Writer, Director & Producer". TikTok link: https://www.tiktok.com/@100thieves/video/7065061063427132718
   - **Bottom row:**
     - 600K Pro Tripod with Jimmy Chin
     - 322K Mini Jimmy Instructional
     - 77K Meet the Field Bracket: "Peak Design Product Launch", "Shooter, Editor & Producer", https://www.instagram.com/reel/DbDsZdYBj7P/
   - **Card layout:** titles sit right under the view counts, with no stretch gap.
   - **Tablets:** the favorite spans the full width over a 2×2 grid. **Phones:** everything is in one column.
   - **Below the cards:** the fine print "View counts are approximate, as of late 2026." and Personal Projects links (Bike Packing Lone Pine, Anatomy of a Timelapse).
   - **History:** City Launch Social was removed. An attempt to reword the 1.3M card as "4 clips" was rejected and reverted, so keep the original wording.
5. **About (white):** "From Concept to Final Delivery." The bio has 3 paragraphs and the tiles are Creative Producer, Technical Producer, and Every Role on Set.
6. **Photography (black):** "Photography." with "Snapping photos outside is fun."
   - A sideways scroll-snap shelf shows uncropped frames at one height. Arrow buttons appear on devices that can hover, and clicking a photo opens a full-screen viewer with arrow and keyboard navigation.
   - **Order:**
     1. golden-gate-skyline
     2. bunker-cyclist
     3. beach-silhouette
     4. handlebars
     5. half-dome
     6. waterfall-pool
     7. valley-overlook
     8. forest-cyclist
     9. pink-beanie
     10. trolley-wires
     11. beach-pug
7. **Experience (gray):** dates, title · company, and a summary for each job. The summaries for Peak Design, 100 Thieves, IGN, and Digital Accomplice are Andres's own rewrites. Cengage, the PA credits, and Education keep their original text.
8. **Toolkit (white):** Camera, Lighting and Motion, Post, Audio and Live (bold "Audio:" and "Livestreaming:" lines), and Workflow. Descript is removed.
9. **Get in Touch (black):** the email in large type, which stays on one line from 320px wide up. Below it, a LinkedIn button and an Instagram button (icon plus @andres_siller): https://www.linkedin.com/in/andres-siller/ and https://www.instagram.com/andres_siller/
10. **Footer:** "© 2026 Andres Siller" and "Videos shown belong to their respective brands and publishers."

## Outstanding

- **Custom domain:** Andres plans to buy one (andressiller.com preferred, sillerproductions.com as backup) and point it at GitHub Pages. Walk Andres through the DNS and the Pages custom domain setting.
- **Font license:** confirm that Arca Majora's EULA allows web embedding.
- **Drive sharing:** the IGN on the Six Drive file must be shared as "Anyone with the link" for it to play.
- **Portrait permission:** check that the subject of the pink-beanie portrait is OK with being on a public site.
- **Leftover branch:** `photography-section` on GitHub can be deleted, since this session couldn't delete branches.
- **Optional:** a custom reel cover still, if Andres provides one.
