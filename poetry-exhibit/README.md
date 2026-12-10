# Poetry Across the Partition

A static digital exhibit with an interactive, two-track timeline of history and poetry. No dependencies or build step.

Serve `dist/` with any static web server so the browser can load the timeline JSON.

## Interactive timeline

Serve the static files (the timeline loads its JSON over HTTP):

```sh
python3 -m http.server 8000 --directory poetry-exhibit/dist
```

Then open http://localhost:8000. No dependencies or build step are required.

- `dist/timeline-data.json` holds all timeline cards, references, relationships, and August markers. Edit content here without changing rendering code.
- Each card has a stable `id`, `dateLabel`, `datePrecision`, `track`, `title`, `description`, `referenceIds`, and `relatedCardIds`. Poetry adds separate `composition`, `publication`, and `edition` fields.
- `axisDate` is a numeric chronological sorting coordinate (fractional years for dates within a year). Approximate coordinates are presentation aids, not claims of exact dates. The displayed date and precision are authoritative.
- Optional `dateRange` stores numeric `start` and `end` coordinates and `openEnd`. The displacement endpoint is illustrative and explicitly labeled as open. Span geometry is calculated from the same shared axis as the cards.
- `views.august.markers` defines the expanded day markers. Faiz has one month-level marker; it is never assigned a particular day.
- Related IDs must resolve to existing cards and link back in both directions. Selecting one opens its details and moves focus to its card.
- Desktop uses horizontal scrolling; mobile uses a vertical axis with History left and Poetry right. Tab reaches cards and jump buttons, Enter/Space activates native buttons, arrows scroll a focused timeline, Home/End reach its edges, and Escape closes details and restores focus.
- The overview expands chronological spacing for readability; it does not imply proportional elapsed time. The August view explicitly identifies its expanded scale.

## Editorial status

The references are attached to their cards. The dedicated Punjab annexation source and Allahabad Address text have been added. Unverified references, first-publication dates, and translation/poem selections are marked for review. “Freedom’s Dawn” is presented using the text supplied for the exhibit; other poem texts remain pending. Add verified URLs to reference records when available; references without a URL display their bibliographic citation and editorial note.

## Browser checks

With the server running and Google Chrome installed:

```sh
python3 poetry-exhibit/tests/verify_timeline.py http://127.0.0.1:8000
```

The dependency-free smoke runner checks all cards and reference IDs, reciprocal links, focus movement in all eight requested directions, August marker overlap, mobile track placement, closing details, period jumps, keyboard scrolling, and page overflow. It creates and removes a temporary QA page. Requested window widths are 1440, 390, and 320 pixels; the report includes actual browser width.

## GitHub Pages

The repository's `.github/workflows/deploy-pages.yml` publishes only `poetry-exhibit/dist/` when changes are pushed to `main`. No build step or dependency installation is required.

Upload and deployment run in separate jobs, with deployment waiting for upload to finish. This avoids the intermittent artifact lookup failure reported in [actions/deploy-pages#451](https://github.com/actions/deploy-pages/issues/451). If deployment fails after a successful upload, rerun only the failed deployment job to reuse the existing artifact.

In the GitHub repository, open **Settings → Pages** and select **GitHub Actions** as the publishing source. Push the workflow to `main`, or run **Deploy exhibit to GitHub Pages** manually from the Actions tab after enabling Pages.

Expected address after a successful deployment: https://syedshazli.github.io/Poetry_Across_Partition/

## Poet introductions

The five short introductions live in `timeline-data.json` under `poets`, with `firstCardId` pointing to each poet’s first timeline entry. Each poem begins with a compact portrait button that opens the poet’s introduction, biography, sources, and available journey map. Timeline name links lead to that button in the first poem. Iqbal’s introduction starts at “Taranah-i-Hindi”; its related-card link opens “Taranah-i-Milli” and vice versa.

## Portrait images

The five poet portraits are stored locally in `dist/images/poets/`. Each poet’s `image` record in `timeline-data.json` holds its alt text, dimensions, focal position, source, creator credit, and license. The cards link to the Commons source pages and license terms. Original image files are preserved (Iqbal uses a Commons thumbnail); monochrome styling and framing are applied with CSS. CC BY-SA portraits remain available under CC BY-SA 4.0.

## Freedom’s Dawn

The Faiz card’s `poem` field contains the supplied translation, stored as five stanzas and 25 separate lines. Wording and ASCII punctuation are preserved; line breaks and stanza spacing follow the linked IIT Kanpur transcription. Each stanza and line has a stable ID. The reader preserves the poem text and translator credit. Optional `poem.annotations` records identify a line ID and exact phrase, plus definition, dictionary source, and interpretation. Highlights are native buttons that reveal notes after their stanza; Close or Escape dismisses a note and restores focus. Keep line IDs stable when adding annotations.

The full poem is rendered once in the permanent **Poems** section immediately below the timeline. The main navigation links to that section; the Faiz timeline details link directly to the poem heading, and the reader links back to the timeline.

The whole-poem analysis is now populated under **Reading the Poem**, connecting the opening question with the final call to keep going. The shared last-stanza highlight opens a note on public celebration, criticism of discontent, medical imagery, and continuing darkness.

## Poet backgrounds

Each poem has a portrait and early-life/background button that opens a native modal dialog. Edit `poets[].background.paragraphs` and `poets[].background.sources` in `timeline-data.json` to update the biography and citations. The popup closes with its Close button, Escape, or a click outside it, and restores focus to the opening button.

The final reading now puts Foster’s quest approach in conversation with Gopi Chand Narang’s “How not to Read Faiz Ahmad Faiz,” translated by Baidar Bakht (2009). `poem.wholePoemAnalysis.sources` holds the secondary citations. The discussion includes printed page references and distinguishes Narang’s own example from the exhibit’s application to “Freedom’s Dawn.”

## Amrita Pritam’s journey map

Her card’s **Explore her journey** button opens the map in the biography dialog. The early-life view overlays Gujranwala and Lahore on a detailed geographic basemap without political borders. The 1947 view shows Lahore, Dehradun, and Delhi with modern boundaries for context. Both images are present-day geography, not historical road maps.

- `poets[].journey` holds verified city reference coordinates, biography details, and source links. Coordinate records link to their OpenStreetMap features.
- `dist/images/maps/pritam-before.png` and `pritam-after.png` are local, high-resolution basemap exports from OpenStreetMap data via OpenFreeMap/OpenMapTiles. Their visible attribution appears below the map.
- `dist/pritam-basemaps.json` records each image’s geographic bounds, projection, and attribution. `dist/pritam-map.js` uses Web Mercator to align journey markers with those images. It needs no network access once the static site loads.
- City labels and marker sizes stay constant on screen while zooming. Panning is constrained to the available map image. Zoom, drag, keyboard panning, city details, mileage toggles, and before/after controls remain available.
- Mileage is an approximate sum of straight-line city-to-city distances. The overlay does not reconstruct her exact road, railway, or border-crossing itinerary. Her account also describes a return journey from Delhi toward Dehradun.

To regenerate the basemaps, run `python3 poetry-exhibit/scripts/generate_pritam_basemaps.py` with Google Chrome, Python requests, and network access. The exporter uses MapLibre GL JS 5.6.2 temporarily, limits upstream requests to four at a time, identifies the project, and enforces a 50 MB download limit. Modern boundary layers and country/state labels are excluded from the early-life export. Runtime map imagery and attribution stay local.

Poet backgrounds now include sourced early-life maps for Faiz and Gulzar alongside Pritam’s map. Each city detail links to the biography or first-person interview supporting it. Faiz’s 1947 view shows his Lahore workplace as one point, without a migration route or inferred journey mileage. Gulzar’s own interviews place Delhi before Partition and Bombay later, so those views distinguish childhood travel from family pressures in its aftermath. Iqbal and Auden instead have sourced upbringing sections.

The shared map renderer reads each poet’s `journey.views`, stop IDs, source IDs, mile interval, and local basemap file from `dist/timeline-data.json`. Political boundaries are removed from early-life basemaps. Miles remain approximate straight-line connections between city reference points, rather than a reconstruction of a train or road journey. Present-day basemaps are identified as such in the popup.

To regenerate the additional basemaps, run `python3 scripts/generate_pritam_basemaps.py faiz` or `python3 scripts/generate_pritam_basemaps.py gulzar` from this directory. The script requires network access, Python requests, and Google Chrome. Export one poet at a time to respect the provider’s parallel-request limit. Maps are served locally and require no runtime tile service.

Poems open as collapsed native disclosures. The introduction and reader order is Iqbal, Faiz, Pritam, Gulzar, then Auden. Timeline entries retain chronological dates. Auden’s original English “Partition” uses the supplied 25 lines in three stanzas of 12, 10, and 3 lines, with no annotations added. Gulzar’s reader is explicitly marked pending until a poem is selected.

Each reader now includes a Publication & edition block sourced through `publicationDetails` on its timeline card. The two Iqbal entries precede Faiz, and To Waris Shah follows Faiz. English texts use the user’s selected translations. Do not silently substitute a translation or present the journal citation as the displayed text. The Iqbal page numbers 83 and 159 refer to the identified 1973 Kulliyat edition and reprints. Faiz’s pp. 122–127 refer to the bilingual 1971 edition. Pritam’s pp. 27–28 refer to the 1968–69 Mahfil translation. Auden’s December 1966 Atlantic version differs from the supplied text, which remains unchanged. Its timeline date now reflects the verified journal appearance.

“To Waris Shah” now selects Amrita Pritam’s self-translation from Selected Poems of Amrita Pritam (Dialogue Calcutta Publications, PDF page 3, reference P19). The complete self-translation is transcribed from the user-supplied scan, preserving 39 lines in five stanza groups. P19 credits Pritam as author and translator, Pritish Nandy as editor, and Dialogue Calcutta Publications as publisher. No year or printed page number is visible, so the citation uses n.d. and distinguishes PDF page 3 from print pagination. The supplied Bajaj–Coppola translation remains complete in the alternative reader, with 52 lines in 13 stanzas and its Mahfil citation. Its original opening annotation is retained in data. The two Iqbal readers, Faiz, Pritam, and Gulzar each have an alternative translation section with a brief comparison and source link. New external translations are represented by short excerpts rather than full transcriptions. Auden remains original English.

Gulzar’s selected poem is now “Karachi” from Footprints on Zero Line, translated by Rakhshanda Jalil. The eight lines in two stanzas follow the user’s photograph. The reader remains collapsed before Auden, and the timeline and introduction identify this selection. The photograph has no visible page number, so the citation does not infer one. No annotations were added.

The previous “An exhibit in progress” section has been replaced by “Reading the six poems together,” with empty overarching-claim and analysis containers. Keep both empty until the user supplies that reading. Sources remain in a separate section below it.

Four local archival photographs appear below the timeline axis, with source links, credits, date notes, full-size links, and collapsible travel accounts. Metadata and captions live in `photographs` in timeline-data.json, while `photographIds` connects relevant timeline cards. Convoy and Ambala railway records carry February 1954 catalogue dates, which are explicitly distinguished from the Partition scenes described in their records. The Delhi photograph is dated September 27, 1947, and the Karachi photograph August 14, 1947. All images retain their full frames, including the Delhi government watermark. Commons records identify them as public domain in their source jurisdictions. Accounts of named travellers are credited separately and do not identify those individuals with the photographed groups.

Karachi’s poem citation now includes p. 36 as confirmed by the user. P17 remains a source for the translator’s introduction, not the poem text.

A fifth archival photograph shows a Punjab refugee camp in 1947, paired with the user-supplied Shergarh passage from Moni Mohsin’s Guardian article. The caption distinguishes the photographed camp from the witness’s village. The Lahore Resolution and Cabinet Mission cards now explain the League’s concerns about majority rule and the failed power-sharing negotiations, with linked primary sources.

The June 3 Partition plan and August 17 boundary cards display a locally stored, licensed overview map directly in their details. Captions distinguish the eventual borders from the June announcement and identify the map’s simplification of smaller princely states. Map attribution and CC BY-SA 4.0 terms appear beneath it.

A dedicated July–December 1946 entry explains the failed united-India negotiations through provincial grouping, the constituent assembly’s powers, Muslim representation, and the unsuccessful December talks. Its linked May–June entry presents the proposed compromise, and the June 1947 entry explains the move to separate transfers of power.

The July 1947 entries cover Radcliffe’s arrival and the boundary hearings in Punjab and Bengal. They explain competing claims, the commissioners’ deadlock, and the August 17 announcement, with links to primary reports and Lucy Chester’s historical account.

The plan, boundary award, and displacement entries share a three-view map comparison. `mapComparisons.partition` holds Punjab’s 1941 district-majority map, the 1909 Gazetteer religious overview based on the 1901 census, and the 1947 border map. Each preserves its own scale, date, legend, and source. Majority areas are distinguished from population percentages and individual migration histories. All assets are local.

Two dated violence entries cover Calcutta on August 16–19, 1946 and the Punjab massacres in August–September 1947. They link the political negotiations to attacks on civilians and refugee journeys, with sources from Sciences Po and the National Army Museum.

All three comparison maps also appear in the standalone “Before and after the border” section immediately after the timeline, with full captions and source links. The shared image renderer and metadata keep those figures consistent with the timeline comparison.

The June plan details explicitly address Mountbatten bringing the transfer-of-power deadline forward from June 1948 to August 15, 1947, and the preparation problems emphasized by Yasmin Khan and Stanley Wolpert. The independence and August 17 entries explain the withheld boundary awards and their effects on an already developing displacement crisis.

Both Iqbal readers now display Ikram Azam’s translations from *Iqbal: The Islamic Futurist*, 2nd edition, Iqbal Academy Pakistan, 2004. “Tarana-e Hindi” is on printed p. 75 (PDF page 83), and “Tarana-e Milli” on printed p. 80 (PDF page 88). Reference P18 links the supplied PDF. Their 20 and 24 printed lines, respectively, preserve the scan’s wording and line wrapping, including apparent typographical errors. The Urdu edition and original publication dates remain separately identified.

Collapsed poem readers show the poet’s name. Each open reader includes a portrait calling card that opens the existing biography dialog and restores focus when closed.

Regional backgrounds open directly on the Partition overview map in a native dialog. `mapBackgrounds` holds the sourced notes, and the overview’s `historyMarkers` refer to `backgroundId`. Map notes cover only post-Partition territorial changes in Kalat (1948), Hyderabad (1948), Goa (1961), and Sikkim (1975). The original Punjab timeline entry remains. Closing a background returns focus to its marker or labeled button.
## Exhibit navigation

The main menu opens one of five destinations at a time. History & journeys links to three separately navigable views: Timeline, Maps & borders, and Historical accounts. Poet introductions are integrated into each poem through a portrait button and biography dialog. On narrow screens, “Explore the exhibit” opens a native disclosure menu. Fragment URLs preserve links to individual poems, poets, timeline cards, photographs, and sources. Browser Back and Forward restore the selected section. Without JavaScript, all sections remain readable on the original page.

`dist/navigation.js` reveals destinations before the timeline's own focus handlers run. The timeline dispatches `exhibit-ready` after rendering its fetched data so initial deep links can resolve. The Poems introduction explains the thematic reading order separately from the timeline's historical dates. Poem text and translations are unchanged.

After these changes, the Chrome smoke checks passed at 1440, 390, and 320 CSS pixels, with 383 assertions per width and native Escape/focus-return checks. These are desktop Chrome and emulated mobile viewports, not physical-device or cross-browser certification. Firefox and Safari remain untested.

## Research notes and map methodology

`research/alternative-translations.json` preserves the selected and alternative translations, comparison paragraphs, and citations for later discussion. Update this research snapshot deliberately when adopting new versions.

The Maps section includes “How was a map turned into a border?” after the three maps. Its data lives in `mapComparisons.partition.methodology`, with sources attached to each subsection. It distinguishes the 1941 census from the dates of maps, explains the rushed boundary-making process and divided infrastructure, and distinguishes Kashmir’s later ceasefire line and Line of Control from the Radcliffe award.

## Introductory Partition context

The home view now explains what Partition was, why negotiations ended in division, and why people fled their homes, with museum sources linked beside the explanation. Each poem’s portrait button opens a biography dialog with the existing sourced `background.partitionContext` summary, distinguishing displacement from earlier moves for work or study and poets who did not experience Partition.

The homepage explanation is paired with a contemporary watercolor flag illustration at `dist/images/partition/flags-illustration.png`, generated with the built-in image generation tool. It stays to the right of the text, with a smaller illustration on narrow screens. Prompt brief: two equal-size Pakistani and Indian flags on separate wooden poles, accurate national symbols, watercolor and graphite on paper, muted green and saffron, quiet reflective mood, no maps, people, or lettering.


## Poetry-first navigation

The main sequence is Home, Poems, History & journeys, Reading together, and Works cited. Home offers “Start reading” and “Explore the history,” alongside direct links to all six poems. Each poem’s portrait button opens its poet’s introduction, background, and journey in a dialog, and the History & journeys overview links to the three dedicated history views. Existing poem, map, timeline, and account fragment links remain valid. Existing fragment URLs still reveal their nested destinations, including links to individual poet introductions.

Each reader begins with translator credit and a brief “Before reading” paragraph stored in `poem.readingContext`. Its sourced introduction links to relevant history or a poet’s biography/journey dialog. Faiz links to attacks on refugee trains, Pritam to her journey, and Auden to maps and boundary-making. Each reader starts with publication details, followed by the poet’s portrait and an early-life/background button. The short introduction and poem background also appear before the verse; publication details appear at the top of the reader. Poem wording, line breaks, annotations, and edition records are preserved.

Works cited displays the central reference records alongside existing citations stored with annotations, dictionary definitions, poem analyses, biographies, and image metadata. Additional entries are deduplicated by URL. Bibliographic wording comes from the existing source records. The writeup maintains its own works cited for the sources it uses.
