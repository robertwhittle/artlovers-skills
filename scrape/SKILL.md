---
name: scrape
description: "Scrape artwork and artist data from Wikipedia and other sources into Google Sheets for review. Use when: 'scrape artworks', 'scrape artists', 'find wikipedia for artworks', 'enrich artwork data', 'scrape <url>'. Supports single URLs, bulk Wikipedia list pages, and DB enrichment workflows."
---

# Scrape Skill — Art Data Collection

Scrape artwork and artist information from Wikipedia and other art sources, stage it in Google Sheets for human review, then import approved rows into the ArtLovers database.

## Tools Available

This skill uses:
- **WebFetch** / **WebSearch** — to fetch and search web pages
- **Google Sheets MCP** — to read/write the staging spreadsheet
- **Database** (via `node -e` with pg) — to check existing data and import approved rows

## Staging Spreadsheet

**Spreadsheet ID:** `1u_FhJMfl0SbWcdgx6ZCPfRao5UaJ5agXNmrtMKkZ1qk`
**URL:** https://docs.google.com/spreadsheets/d/1u_FhJMfl0SbWcdgx6ZCPfRao5UaJ5agXNmrtMKkZ1qk/edit?gid=2037304616#gid=2037304616

**Default behavior:** When starting a new scrape session, always check the Artworks sheet first for rows with titles/artist names already populated but missing data (empty columns). Fill those in before scraping new content. The user often pre-populates title + artist columns and expects the skill to enrich the rest.

**Priority columns to fill (in order):**
1. **Descriptions (T, U)** — `description_en` and `description_es` are critical. Always fill these when empty. Fetch the Wikipedia URL (column Y) and write original 2-3 paragraph descriptions based on the facts found. NEVER copy text verbatim.
2. **Locations (R, S)** — When the location column is empty, look up the artwork's current museum/gallery from Wikipedia or other sources. Match against DB locations (use `slug ✓` format) or mark as `[NEW] Museum Name` with `new_location? = Y`. Add any [NEW] locations to the Locations sheet.
3. **Artists (F)** — When artist is `[NEW]`, add to the Artists sheet with full biographical data.
4. **Other empty columns** — Fill remaining empty fields (year, technique, mediums, genres, movements, dimensions, etc.) from available sources.

### Artworks Sheet — Column Layout (A–AC)

| Col | Header | Description |
|-----|--------|-------------|
| A | status | `pending` / `approved` / `imported` |
| B | scrape_url | Source URL that was scraped |
| C | title | Artwork title (English) |
| D | title_es | Artwork title (Spanish) |
| E | original_title | Original title if different language |
| F | artist_name | Matched slug `✓` or `[NEW] Name` |
| G | year | Creation year |
| H | year_end | End year (for ranges like 1503–1519) |
| I | circa | `TRUE` if date is approximate |
| J | technique | Raw technique/materials (e.g., "Oil on canvas") |
| K | mediums | Matched slugs `✓` or `[NEW] value` (comma-separated) |
| L | genres | Matched slugs `✓` or `[NEW] value` (comma-separated) |
| M | movements | Matched slugs `✓` or `[NEW] value` (comma-separated) |
| N | height | Height in cm |
| O | width | Width in cm |
| P | depth | Depth in cm (sculptures) |
| Q | dim_unit | `cm` or `inches` |
| R | location | Matched slug `✓` or `[NEW] Museum Name` |
| S | new_location? | `Y` = need to create, `N` = don't create, `?` = ask |
| T | description_en | Full description (English) — Gemini-rewritten, NOT copied |
| U | description_es | Full description (Spanish) — Gemini-rewritten |
| V | featured_desc_en | 1-2 sentence hook for card display |
| W | featured_desc_es | Same in Spanish |
| X | image_url | URL of image to download |
| Y | wikipedia_url | Wikipedia article URL |
| Z | source_url | Alternative source URL |
| AA | ranking | Display ranking (integer) |
| AB | slug | URL slug (auto-generated from title if blank) |
| AC | review_flags | Notes about issues or things to check |

### Artists Sheet — Column Layout (A–T)

| Col | Header | Description |
|-----|--------|-------------|
| A | status | `pending` / `approved` / `imported` |
| B | scrape_url | Source URL that was scraped |
| C | name | Artist name (English) |
| D | name_es | Artist name (Spanish, usually same as English) |
| E | nationalities | Matched nationality slugs `✓` or `[NEW] value` |
| F | birth_year | Year of birth |
| G | death_year | Year of death (blank if alive) |
| H | is_deceased | `TRUE` / `FALSE` |
| I | gender | `male` / `female` / `non_binary` / `other` |
| J | mediums | Matched medium slugs `✓` or `[NEW] value` (comma-separated) |
| K | movements | Matched movement slugs `✓` or `[NEW] value` (comma-separated) |
| L | biography_en | Full biography (English) — Gemini-rewritten, NOT copied |
| M | biography_es | Full biography (Spanish) — Gemini-rewritten |
| N | featured_bio_en | 1-2 sentence hook for card display |
| O | featured_bio_es | Same in Spanish |
| P | wikipedia_url | Wikipedia article URL |
| Q | website_url | Artist's official website |
| R | instagram_url | Instagram profile URL |
| S | slug | URL slug (auto-generated from name if blank) |
| T | review_flags | Notes about issues or things to check |

### Locations Sheet — Column Layout (A–Q)

| Col | Header | Description |
|-----|--------|-------------|
| A | status | `pending` / `approved` / `imported` |
| B | scrape_url | Source URL that was scraped |
| C | name | Location name (English) |
| D | name_es | Location name (Spanish) |
| E | location_type | Matched type slug (e.g., `art-museum`, `commercial-gallery`) |
| F | city | City name — matched to DB or `[NEW]` |
| G | new_city? | `Y` = need to create, `N` = exists |
| H | country | Country name |
| I | street_address | Full street address |
| J | latitude | Decimal latitude |
| K | longitude | Decimal longitude |
| L | description_en | Venue description (English) — Gemini-rewritten |
| M | description_es | Venue description (Spanish) — Gemini-rewritten |
| N | website_url | Official website |
| O | wikipedia_url | Wikipedia article URL |
| P | slug | URL slug |
| Q | review_flags | Notes |

## Workflows

### Job 1: Find Wikipedia URLs for existing artworks

When the user says "find wikipedia URLs" or "enrich artworks":

1. **Query the database** for artworks missing `wikipedia_url`:
   ```sql
   SELECT a.id, a.slug, ai.title, arti.name as artist_name, a.wikipedia_url
   FROM artworks a
   JOIN artwork_i18n ai ON a.id = ai.artwork_id
   JOIN languages l ON ai.language_id = l.id AND l.code = 'en'
   LEFT JOIN artists art ON a.artist_id = art.id
   LEFT JOIN artist_i18n arti ON art.id = arti.artist_id AND arti.language_id = l.id
   WHERE a.deleted_at IS NULL AND (a.wikipedia_url IS NULL OR a.wikipedia_url = '')
   ORDER BY ai.title
   ```

2. **For each artwork**, search Wikipedia:
   - Use WebSearch: `"<artwork title>" "<artist name>" site:en.wikipedia.org`
   - If a clear match is found, record the URL
   - If ambiguous or not found, add to the sheet with `status = pending` and a `review_flags` note asking the human to provide the URL

3. **Write results** to the Google Sheet with `status = pending`

4. **Report** to the user: how many found, how many need manual review

### Job 2: Scrape a single Wikipedia artwork page

When the user provides a URL like `/scrape https://en.wikipedia.org/wiki/...`:

1. **Fetch the page** using WebFetch
2. **Extract structured data** using Gemini (via the existing AI extract pattern):
   - Title, original title, artist
   - Creation year (parse ranges and "circa")
   - Technique (verbatim, e.g., "Oil on poplar panel")
   - Dimensions (parse height × width, convert to cm if needed)
   - Current location/museum
   - Description (craft from the article, not just copy — 2-3 paragraphs)
   - Genre, art movement, medium (map to existing DB taxonomy slugs)
   - Image URL from the Wikipedia infobox
3. **Translate** title and description to Spanish using Gemini
4. **Write a row** to the Google Sheet with `status = pending`
5. **Tell the user** what was extracted and ask them to review in the sheet

### Job 3: Scrape a Wikipedia list page (bulk)

When the user provides a list page like `List_of_paintings_by_...`:

1. **Fetch the list page** using WebFetch
2. **Extract all artwork links** from the page
3. **For each linked artwork**:
   - Check if it already exists in the DB (match by title + artist or wikipedia_url)
   - If not, scrape it (Job 2 flow)
   - Add a row to the sheet
4. **Report** total found, already in DB, newly scraped, any failures

### Job 4: Import approved artwork rows from sheet to DB

When the user says "import approved" or "import from sheet":

1. **Read the Artworks sheet** for rows where `status = approved`
2. **For each approved row**:
   - Check if artwork already exists in DB (by slug or title + artist)
   - If new: INSERT into `artworks` + `artwork_i18n` (EN and ES)
   - If existing: UPDATE fields that are currently empty
   - Link taxonomy items: match medium/genre/movement slugs to existing DB records
   - Download image from `image_url`, upload to S3, create `entity_images` record
   - Generate embedding (call the embedding script logic)
   - Update `status` to `imported` in the sheet
3. **Report** results to user

---

## Artist Workflows

### Job 5: Find Wikipedia URLs for unmatched artists

When the user says "scrape artists" or artists appear as `[NEW]` in the Artworks sheet:

1. **Check the Artists sheet** for rows with `status = pending` and no `scrape_url`
2. **For each artist**, search Wikipedia:
   - Use WebSearch: `"<artist name>" artist Wikipedia`
   - Use the Wikipedia API to fetch article wikitext: `https://en.wikipedia.org/w/api.php?action=parse&page=<page>&prop=wikitext&format=json`
3. **Write the Wikipedia URL** to `scrape_url` and `wikipedia_url` columns

### Job 6: Scrape a single Wikipedia artist page

When enriching an artist row or given a URL:

1. **Fetch the Wikipedia article** via the API (wikitext format)
2. **Extract structured data** from the infobox and article:
   - Full name, birth/death years, nationality, gender
   - Is deceased (TRUE/FALSE)
   - Mediums they work in (map to DB taxonomy slugs)
   - Art movements (map to DB taxonomy slugs)
   - Website, Instagram URLs if mentioned
   - Key facts for biography writing (5-8 facts)
3. **Use Gemini to write original biography** (NOT copied from Wikipedia):
   - `biography_en`: 2-3 paragraphs, engaging, plain text
   - `biography_es`: Same in Spanish
   - `featured_bio_en`: 1-2 sentence hook
   - `featured_bio_es`: Same in Spanish
4. **Match linked fields** against DB:
   - Nationalities: query `nationalities` table
   - Mediums: query `mediums` table
   - Movements: query `art_movements` table
   - Use `slug ✓` for matches, `[NEW] value` for unmatched
5. **Write the row** to the Artists sheet with `status = pending`

### Job 7: Bulk scrape artists from Artworks sheet

When the user says "scrape all new artists":

1. **Scan the Artworks sheet** for all `[NEW]` entries in column F (artist_name)
2. **Deduplicate** (e.g., Damien Hirst appears twice)
3. **Check the Artists sheet** — skip if already listed
4. **For each new artist**, run Job 6 flow
5. **Report** total found, already in sheet, newly scraped

### Job 8: Import approved artist rows from sheet to DB

When the user says "import approved artists":

1. **Read the Artists sheet** for rows where `status = approved`
2. **For each approved row**:
   - Check if artist already exists in DB (by name match)
   - If new: INSERT into `artists` + `artist_i18n` (EN and ES)
   - Link nationalities, mediums, movements via junction tables
   - Update `status` to `imported` in the sheet
3. **After import**, update the Artworks sheet: replace `[NEW] Artist Name` with the new `slug ✓`
4. **Report** results to user

## Location Workflows

### Job 9: Populate Locations sheet from Artworks [NEW] entries

When the user says "add new locations" or locations appear as `[NEW]` with `new_location? = Y` in the Artworks sheet:

1. **Scan the Artworks sheet** for all `[NEW]` entries in column R (location) where column S = `Y`
2. **Deduplicate** (e.g., Brooklyn Museum appears in multiple artwork rows)
3. **Check the Locations sheet** — skip if already listed
4. **Check the DB** — skip if already exists (query `locations` + `location_i18n`)
5. **For each new location**, run Job 10 flow
6. **Report** total found, already in sheet/DB, newly scraped

### Job 10: Scrape a single location

When enriching a location row or given a location name:

1. **Search Wikipedia** for the location (museum, gallery, venue)
2. **Extract structured data**:
   - Official name (English and Spanish)
   - Location type (match to DB taxonomy: `art-museum`, `contemporary-art-museum`, `commercial-gallery`, `public-gallery`, `cultural-center`, etc.)
   - City + Country (match city to DB `cities` table, flag `[NEW]` if not found)
   - Street address, latitude, longitude
   - Website URL, Wikipedia URL
3. **Write original description** (NOT copied from Wikipedia):
   - `description_en`: 2-3 paragraphs, engaging
   - `description_es`: Same in Spanish
4. **Match linked fields** against DB:
   - City: query `cities` table joined with `countries`
   - Location type: query `location_types` table
   - Use matched value for existing, `[NEW]` for unmatched
5. **Write the row** to the Locations sheet with `status = pending`

### Job 11: Import approved location rows from sheet to DB

When the user says "import approved locations":

1. **Read the Locations sheet** for rows where `status = approved`
2. **For each approved row**, run this import sequence via `node -e` with pg:

#### Step 1: Resolve city_id

```sql
-- Check if city exists
SELECT c.id FROM cities c
JOIN city_i18n ci ON c.id = ci.city_id
JOIN languages l ON ci.language_id = l.id AND l.code = 'en'
WHERE LOWER(ci.name) = LOWER($1);
```

If city doesn't exist (`new_city? = Y`), create it:

```sql
-- Find country_id first
SELECT id FROM countries WHERE slug = $1;  -- e.g., 'united-states'

-- Insert city (id is auto-generated via cities_id_seq)
INSERT INTO cities (country_id, slug) VALUES ($1, $2) RETURNING id;

-- Insert city_i18n for EN (language_id=1) and ES (language_id=2)
INSERT INTO city_i18n (city_id, language_id, name) VALUES ($1, 1, $2);
INSERT INTO city_i18n (city_id, language_id, name) VALUES ($1, 2, $3);
```

#### Step 2: Resolve location_type_id

```sql
SELECT id FROM location_types WHERE slug = $1;  -- e.g., 'art-museum'
```

#### Step 3: Insert location

```sql
-- Insert location (id is auto-generated via locations_id_seq)
INSERT INTO locations (
  slug, street_address, city_id, latitude, longitude,
  website_url, location_type_id
) VALUES ($1, $2, $3, $4, $5, $6, $7) RETURNING id;
```

#### Step 4: Insert location_i18n (EN + ES)

```sql
-- English (language_id = 1)
INSERT INTO location_i18n (location_id, language_id, name, venue_description)
VALUES ($1, 1, $2, $3);

-- Spanish (language_id = 2)
INSERT INTO location_i18n (location_id, language_id, name, venue_description)
VALUES ($1, 2, $2, $3);
```

#### Step 5: Update sheet status + Artworks references

- Set `status = imported` in the Locations sheet
- Scan the Artworks sheet for rows referencing this location as `[NEW]`
- Replace with `new-slug ✓` and set `new_location? = N`

3. **Report** results to user: how many imported, cities created, any errors

### DB Schema Reference

**Language IDs:** `1=en, 2=es, 3=fr, 4=de, 5=it, 6=pt`

**Country IDs (commonly used):**
| ID | Slug | Name |
|----|------|------|
| 55 | germany | Germany |
| 69 | japan | Japan |
| 107 | spain | Spain |
| 120 | united-states | United States |

**Location Type IDs:**
| ID | Slug | Parent |
|----|------|--------|
| 1 | museum | — |
| 2 | gallery | — |
| 3 | cultural-center | — |
| 6 | alternative-space | — |
| 7 | art-fair | — |
| 8 | auction-house | — |
| 9 | art-museum | museum |
| 10 | contemporary-art-museum | art-museum |
| 11 | modern-art-museum | art-museum |
| 12 | history-museum | museum |
| 14 | commercial-gallery | gallery |
| 15 | public-gallery | gallery |
| 16 | private-gallery | gallery |
| 17 | arts-center | cultural-center |
| 18 | design-museum | museum |
| 20 | photography-center | cultural-center |
| 21 | art-foundation | — |

**Slug generation:** lowercase, replace spaces/special chars with hyphens, remove accents
- "Brooklyn Museum" → `brooklyn-museum`
- "König Galerie Berlin" → `konig-galerie-berlin`
- "Casa Batlló" → `casa-batllo`

### City Matching

Query existing cities (221 total):
```sql
SELECT c.id, c.slug, ci.name as city_name, co.id as country_id, co.slug as country_slug, coi.name as country_name
FROM cities c
JOIN city_i18n ci ON c.id = ci.city_id
JOIN languages l ON ci.language_id = l.id AND l.code = 'en'
JOIN countries co ON c.country_id = co.id
JOIN country_i18n coi ON co.id = coi.country_id AND coi.language_id = l.id
ORDER BY ci.name;
```

**Key cities already in DB:** new-york, london, paris, berlin, tokyo, barcelona, amsterdam, chicago, los-angeles, washington-dc, rome, madrid, vienna, zurich, copenhagen, stockholm, seoul, etc.

If a city doesn't exist, flag it in `new_city?` column as `Y` and include the country in column H. During import (Job 11), the city will be created first with its country link.

---

## Linked Field Matching

Five fields must be matched against existing DB records. Use this notation in the sheet:
- **Matched**: `oil-painting ✓` (the DB slug + checkmark)
- **New/unmatched**: `[NEW] Egg tempera` (flagged for human to create or map)
- **Multiple values**: `oil-painting ✓, tempera ✓, [NEW] gold leaf` (comma-separated)

### How to match

Before writing rows, query the DB for all current values in each linked table. Then for each scraped value, find the best match using fuzzy/semantic matching. If no confident match exists, use `[NEW]`.

```sql
-- Artists (63 records)
SELECT a.slug, ai.name FROM artists a JOIN artist_i18n ai ON a.id = ai.artist_id JOIN languages l ON ai.language_id = l.id AND l.code = 'en' WHERE a.deleted_at IS NULL;

-- Locations (438 records)
SELECT l.slug, li.name FROM locations l JOIN location_i18n li ON l.id = li.location_id JOIN languages lang ON li.language_id = lang.id AND lang.code = 'en' WHERE l.deleted_at IS NULL;

-- Mediums (33 records)
SELECT m.slug, mi.name FROM mediums m JOIN medium_i18n mi ON m.id = mi.medium_id JOIN languages l ON mi.language_id = l.id AND l.code = 'en';

-- Genres (31 records)
SELECT g.slug, gi.name FROM genres g JOIN genre_i18n gi ON g.id = gi.genre_id JOIN languages l ON gi.language_id = l.id AND l.code = 'en';

-- Art Movements (81 records)
SELECT am.slug, ami.name FROM art_movements am JOIN art_movement_i18n ami ON am.id = ami.movement_id JOIN languages l ON ami.language_id = l.id AND l.code = 'en';

-- Nationalities (for Artists sheet)
SELECT n.id, ni.name FROM nationalities n JOIN nationality_i18n ni ON n.id = ni.nationality_id JOIN languages l ON ni.language_id = l.id AND l.code = 'en' ORDER BY ni.name;
```

### Matching rules per field

**artist_name** — Match by name (case-insensitive, accent-insensitive). Common variations:
- "Leonardo da Vinci" → `leonardo-di-ser-piero-da-vinci ✓`
- "Van Gogh" → `vincent-van-gogh ✓`
- If not found: `[NEW] Artemisia Gentileschi`

**location** — Match museum/gallery name. Watch for:
- Abbreviations: "MoMA" → `moma-the-museum-of-modern-art ✓`
- Translations: "Musée du Louvre" → `louvre-museum ✓`
- City qualifiers: "National Gallery, London" → `the-national-gallery-london ✓`
- If not found: `[NEW] Galleria Borghese, Rome`

**mediums** — Map the broad technique category, not the specific surface:
- "Oil on canvas" → `oil-painting ✓`
- "Marble" → `sculpture ✓` or `stone-sculpture ✓`
- "Fresco" → `fresco ✓`
- "Tempera and oil" → `tempera ✓, oil-painting ✓`
- "Mixed media on cardboard" → `mixed-media ✓`

**genres** — Infer from subject matter:
- A painting of a person → `portrait ✓`
- A scene from the Bible → `religious-painting ✓`
- A countryside scene → `landscape ✓`

**movements** — Match the art historical movement:
- "Impressionism" → `impressionism ✓`
- "Abstract Expressionism" → `abstract-expressionism ✓`
- "Northern Renaissance" vs "High Renaissance" — be specific

### review_flags

When a `[NEW]` value is written, also add a note in `review_flags` explaining what needs to be created or resolved. Example:
```
[NEW] artist: Artemisia Gentileschi — need to create artist record
[NEW] location: Galleria Borghese, Rome — need to create location + city
[NEW] medium: encaustic — not in taxonomy, closest is mixed-media
```

## Agent Return Format

**IMPORTANT:** When using subagents to scrape artwork data, always instruct them to return results as **JSON**, not pipe-delimited text. Pipe-delimited breaks when descriptions contain `|` characters or span multiple lines.

Instruct agents to return an array of JSON objects:
```json
[
  {
    "title": "...", "title_es": "...", "original_title": "...",
    "artist_slug": "...", "year": 1900, "year_end": null,
    "technique": "...", "mediums": "oil-painting ✓, ...",
    "genres": "portrait ✓, ...", "movements": "impressionism ✓, ...",
    "height": 100, "width": 80, "location_slug": "...",
    "description_en": "...", "description_es": "...",
    "featured_en": "...", "featured_es": "...",
    "wikipedia_url": "...", "slug": "..."
  }
]
```

This format is reliably parseable and avoids the field-boundary issues of pipe-delimited data.

## Important Notes

- **NEVER copy/paste text verbatim** — All descriptions, bios, and text content must be rewritten in our own voice using Gemini. Wikipedia text is a source of facts, not content to copy. Use the existing AI rewrite pattern in `src/lib/ai.ts` or prompt Gemini directly to produce original, engaging descriptions. This applies to `description_en`, `description_es`, `featured_desc_en`, and `featured_desc_es`.
- **Never import without human approval** — always stage in the sheet first
- **Prefer enriching existing records** over creating duplicates — always check the DB first
- **Preserve original language** — if an artwork has a non-English original title (e.g., "La Gioconda"), put it in `original_title`
- **Dimensions**: Wikipedia often uses cm. If inches, convert. Set `dim_unit` accordingly.
- **technique vs mediums**: `technique` is the raw verbatim text ("Oil on canvas"). `mediums` is the mapped taxonomy slug(s) ("oil-painting").
- **Rate limiting**: When doing bulk scrapes, add a brief delay between fetches to be respectful to Wikipedia
- **Database connection**: Use `postgresql://artlovers:artlovers2026pg@localhost:5432/artlovers` (requires SSH tunnel to prod-pg)
