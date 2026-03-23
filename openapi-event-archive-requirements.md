I have made a change. 

# Requirements: OpenAPI Initiative Event Archive Website

## Overview

The goal is to transform an existing archive of OpenAPI Initiative track events (currently in human-readable Markdown) into a structured, branded static website. This site will provide a clear overview of past events, enable easy addition of new events, and include a consolidated speaker index. The implementation will be based on **Hugo**, a static site generator, and will be designed to support future enhancements.

---

## Objectives

- Create a **single source of truth** for OpenAPI Initiative track events.
- Present events in a **consistent, text-focused layout** that can later be branded with OpenAPI Initiative design elements.
- Make event and speaker data **machine-readable** to support future integrations and automation.
- Provide **low-friction workflows** for adding new events and maintaining data quality.
- Perform a **one-time migration** from the old Markdown format to the new structured format, after which the old repository is retired and all future updates use the new format.

---

## Content Model

### Events

Each event represents a track (or tracks) that the OpenAPI Initiative hosted at another conference.

**Required data:**
- Event title
- Event dates (start, optional end)
- Host event name and link (prominently displayed)
- Location (venue, city, country)
- Tracks, each containing sessions

### Sessions

Each session belongs to a track.

**Required fields:**
- Time
- Title
- Speaker(s):
  - Name
  - Affiliation

**Optional fields:**
- Abstract
- Link to slides
- Link to video

---

## Site Structure

### Homepage

- Lists all events grouped by **year**.
- Displays:
  - Event title
  - Event date(s)
  - Event location
- Clicking an event leads to its dedicated event page.

### Event Pages

- Show:
  - Title, dates, and location
  - Prominent link to the **host event** site
  - Tracks and sessions (with optional abstract/slides/video links)

### Speaker Index

- Dedicated page listing **all speakers** alphabetically:
  - Name + affiliation
  - Links to all presentations they gave (with title and link to event page)

- Speaker data is **statically generated** during migration and kept up to date with future additions.

---

## Data Quality

- Migration/build process should:
  - Warn about **similar speaker names** (potential typos/duplicates)
    - Use fuzzy matching with a similarity threshold.
    - Output warnings with name pairs and similarity score.
  - Allow review but not block build (configurable later if needed).

---

## Design

- Minimal, text-focused layout initially.
- Future branding:
  - Incorporate OpenAPI Initiative colors, typography, and logo.
  - Maintain consistent styling across homepage, event pages, and speaker index.

---

## Workflow

1. Perform **one-time migration** of all legacy event files to new structured Markdown format.
2. Retire the old repository and store migrated files in the new Hugo-based repository.
3. Add new events by creating structured `index.md` files in the proper folder structure.
4. Build process regenerates speaker index and validates data quality.

---

## Deployment

- Hosted on **GitHub Pages**.
- GitHub Actions workflow:
  - Runs migration script (once for initial migration).
  - Builds site with Hugo.
  - Deploys `public/` folder to `gh-pages` branch.

---

## Future Enhancements

- Search and filtering (by year, speaker, topic).
- Improved branding and layout customization.
- Speaker profile pages (beyond index).
- Automated tests for data consistency.

---

## Open Questions

- Should speaker affiliations be versioned (e.g., if they change over time)?
- Should events be tagged by topics to enable future filtering?
- Should abstracts and slide/video links be normalized into separate resources for reuse?
