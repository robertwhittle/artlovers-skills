---
name: translate
description: "Translate ArtLovers entities (locations, artists, artworks, exhibitions) to Spanish using Gemini. Runs locally to avoid Amplify timeouts. Use when: 'translate', 'translate locations', 'translate the prado', 'translate all artworks', 'retranslate', 'translate missing'."
user-invocable: true
---

# Translate Skill — Spanish Translation via Gemini

Translate ArtLovers entity content (locations, artists, artworks, exhibitions) from English to Spanish using Gemini AI. Runs locally via `npx tsx scripts/translate-missing.ts` to avoid Amplify Lambda timeout limits.

## When to use

- User says "translate", "translate to Spanish", "traducir"
- User asks to translate a specific entity: "translate the Prado", "translate Picasso's artworks"
- User wants to translate all missing: "translate all locations", "translate everything"
- User wants to re-translate: "retranslate the Prado", "update Spanish for..."

## How it works

The script at `scripts/translate-missing.ts` in the artlovers-next project:
1. Queries the database for entities with English content
2. Identifies what needs translating (missing Spanish, or re-translate if requested)
3. Sends content to Gemini for translation
4. Writes translated content to the `*_i18n` tables

## Commands to run

**IMPORTANT:** Always ensure the SSH tunnel to the database is running first:
```bash
lsof -i :6432 || ssh -L 6432:localhost:5432 -N -f prod-pg
```

### Translate all missing Spanish content
```bash
npx tsx scripts/translate-missing.ts
```

### Translate missing for a specific entity type
```bash
npx tsx scripts/translate-missing.ts --type location
npx tsx scripts/translate-missing.ts --type artist
npx tsx scripts/translate-missing.ts --type artwork
npx tsx scripts/translate-missing.ts --type exhibition
```

### Translate/retranslate a specific entity
```bash
# By slug
npx tsx scripts/translate-missing.ts --slug museo-nacional-del-prado --type location

# By ID
npx tsx scripts/translate-missing.ts --id 42 --type artwork

# By name search (partial match)
npx tsx scripts/translate-missing.ts --search "prado" --type location
npx tsx scripts/translate-missing.ts --search "picasso"
```

### Re-translate everything (overwrite existing Spanish)
```bash
npx tsx scripts/translate-missing.ts --all --type location
npx tsx scripts/translate-missing.ts --all  # ALL entity types
```

### Preview without writing to database
```bash
npx tsx scripts/translate-missing.ts --dry-run --limit 5
```

### Limit number of translations
```bash
npx tsx scripts/translate-missing.ts --limit 10
```

## Interpreting user requests

| User says | Command to run |
|-----------|---------------|
| "translate the Prado" | `--search "prado" --type location` |
| "translate all locations" | `--type location` |
| "translate everything" | (no type filter) |
| "retranslate all artists" | `--all --type artist` |
| "translate Picasso" | `--search "picasso" --type artist` |
| "translate Guernica" | `--search "guernica" --type artwork` |
| "translate the first 10 exhibitions" | `--type exhibition --limit 10` |
| "retranslate the Prado description" | `--search "prado" --type location --all` |
| "preview translations for artists" | `--type artist --dry-run --limit 5` |

## Flags reference

| Flag | Description |
|------|-------------|
| `--type <type>` | Filter by entity type: `location`, `artist`, `artwork`, `exhibition` |
| `--slug <slug>` | Target a specific entity by its URL slug |
| `--id <id>` | Target a specific entity by database ID |
| `--search <term>` | Find entities whose name/title contains the search term |
| `--all` | Re-translate even if Spanish already exists |
| `--dry-run` | Preview translations without writing to database |
| `--limit <n>` | Process only the first N entities |

## What gets translated per entity type

| Type | Fields |
|------|--------|
| Location | `name`, `venue_description` |
| Artist | `name`, `biography`, `quote`, `curiosity` |
| Artwork | `title`, `description` |
| Exhibition | `title`, `description` |

## Notes

- HTML formatting (`<p>`, `<strong>`, etc.) is preserved in translations
- `&nbsp;` entities are cleaned before sending to reduce prompt size
- Proper names (museum names, artist names) are generally kept as-is by Gemini
- Rate limited to ~1.5s between translations to be gentle with the API
- The script uses `GEMINI_API_KEY` from `.env.local` (Vertex Express)
