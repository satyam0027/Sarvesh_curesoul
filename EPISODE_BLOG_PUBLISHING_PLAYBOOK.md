# Episode Blog Publishing Playbook

This workflow helps you publish every new episode blog for both channels:

- `The Inner Wealth` (guest-based 7-day series)
- `The Sarvesh Mishra Show` (episode-by-episode)

## 1) Gather inputs first

- YouTube URL
- Transcript (raw text is fine)
- Guest name
- Episode number or day number
- Channel name
- Primary keywords (guest + topic)

## 2) Pull YouTube metadata (title + thumbnail)

Use oEmbed:

- `https://www.youtube.com/oembed?url=<YOUTUBE_URL>&format=json`

Take:

- `title` -> use exact YouTube title in the iframe/kicker/watch line (Show H1 comes from the Word/brief)
- `thumbnail_url` or `https://i.ytimg.com/vi/<VIDEO_ID>/maxresdefault.jpg`
- fallback -> `https://i.ytimg.com/vi/<VIDEO_ID>/hqdefault.jpg`

## 3) Channel-specific publishing flow

### A) The Inner Wealth

1. Update `blog-the-inner-wealth.html` (guest card)
2. Update/create guest hub: `inner-wealth-series-<guest>.html`
3. Add day page: `writings/inner-wealth-<guest>-day-<n>.html`
4. Link day card -> day blog page

### B) The Sarvesh Mishra Show

1. Update `blog-sarvesh-mishra-show.html` (new episode card)
2. Add blog page: `writings/the-sarvesh-mishra-show-<guest>-<topic>.html`

## 4) SEO checklist (mandatory per blog page)

- Unique `<title>`
- `<meta name="description">`
- `<meta name="keywords">`
- `<link rel="canonical">`
- Open Graph tags
- Twitter tags
- JSON-LD:
  - `Article` with `isPartOf` pointing at `PodcastSeries` `@id` `https://www.thesarveshmishra.com/#the-sarvesh-mishra-show` (sameAs: YouTube, Spotify `https://open.spotify.com/show/1xErC0MBUOURRbuzDU11Dy`, IMDb `https://www.imdb.com/title/tt54263946/`)
  - `VideoObject`
  - `FAQPage`
  - `BreadcrumbList` (recommended)

## 5) Recommended content structure

1. Intro + exact YouTube title in the watch line
2. **Video: image only, no embed, no play-button overlay.** Full-width 16:9 image (YouTube `maxresdefault.jpg`, or a custom episode cover). Wrap it in a link to the YouTube watch URL (`target="_blank"`). Use:

```html
<figure class="episode-yt" style="margin-bottom:8px">
 <a href="https://www.youtube.com/watch?v=VIDEO_ID" target="_blank" rel="noopener noreferrer">
 <img src="https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg" alt="Watch EXACT_YOUTUBE_TITLE on YouTube" width="1280" height="720" onerror="this.onerror=null;this.src='https://i.ytimg.com/vi/VIDEO_ID/hqdefault.jpg'" />
 </a>
 </figure>
```

Do not use a YouTube `<iframe>` on Show episode blogs. Keep `VideoObject.embedUrl` in JSON-LD if useful for schema; the visible page is image + link only.
3. Quick summary bullets
4. Detailed transcript-based sections
5. Actionable takeaways
6. CTA to video + back links

## 6) Internal links (always keep both-way links)

Each new blog should link to:

- its channel hub page
- `writings.html`
- its series hub (for Inner Wealth)

Each hub should link forward to the newly created blog.

## 7) Naming convention

Use lowercase and hyphens only.

Examples:

- `writings/inner-wealth-shivam-yogi-day-2.html`
- `writings/the-sarvesh-mishra-show-guest-topic.html`

## 8) Pre-publish QA

- [ ] Title/H1 from Word/brief; watch line uses exact YouTube title
- [ ] Video block is a full-width image linking to YouTube (no iframe, no play button)
- [ ] Card thumbnail loads (maxres + fallback, or custom cover)
- [ ] Canonical URL correct
- [ ] JSON-LD valid
- [ ] Mobile: image fills content width
- [ ] Hub -> blog -> hub links working

## 9) Reusable template trick

Keep one starter HTML template for each channel and only replace:

- title/meta/JSON-LD
- video ID
- guest/day fields
- transcript-based body

This keeps output fast, consistent, and SEO-safe.
