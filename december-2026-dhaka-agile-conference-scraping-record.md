# MeetPure Event Scraping Record — Dhaka Agile Conference 2026

## Event identification

**Event Name:** Dhaka Agile Conference 2026

## Scraping record

- Scraping date: 7 December 2026
- Output page timestamp: 7 December 2026, 10:12:52 PM (Bangladesh Time, UTC+06:00)
- Source type: Custom
- Events scraped: 1
- Successfully created: 1
- Failed: 0
- MeetPure status: Published
- MeetPure Event ID: `exa9o4u`

## Source links

- Original event source: https://dac.agilebangladesh.org/index.html
- Registration source supplied to scraping AI: https://techmasterstraining.com/batch/dac2026/enroll
- Registration link displayed on official event website: https://techmasterstraining.com/course/dac
- Published MeetPure event page: https://meetpure.com.bd/e/exa9o4u

## Event details

- Event name: Dhaka Agile Conference 2026
- Date: 12 December 2026
- Start time: 9:00 AM
- End time: 5:00 PM
- Time zone: Bangladesh Time (UTC+06:00)
- Venue: Hotel Le Méridien, Dhaka
- Address displayed on MeetPure: 79/A Commercial Area, Airport Road, Nikunja 2, Khilkhet, Dhaka 1229, Bangladesh
- Organizer: Agile Bangladesh
- Regular ticket: BDT 6,000 (on sale)
- Early Bird ticket: BDT 4,800 (sold out)
- Student ticket: BDT 1,200 (sold out)
- Expected participants: 300+
- Main theme: Artificial Intelligence and its impact on R&D, product development, and business agility.

## Prompt submitted to the scraping AI

Create a new event draft for Dhaka Agile Conference 2026.

Primary source: https://dac.agilebangladesh.org/index.html

Registration source: https://techmasterstraining.com/batch/dac2026/enroll

Event details:

- Date: 12 December 2026
- Time: 9:00 AM Bangladesh time
- End time: Verify from the sources. The event website says 5:00 PM, while registration says 6:00 PM. Do not guess.
- Venue: Hotel Le Méridien Dhaka
- Address: 79/A Commercial Area, Airport Road, Nikunja 2, Khilkhet, Dhaka 1229, Bangladesh
- Organizer: Agile Bangladesh
- Regular admission: BDT 6,000

Inspect both sources and the original event poster/image. Extract the complete event description, programme, organizer details, ticket information, and other available fields.

Preserve verified information, leave unavailable fields blank, flag conflicting information, and never invent coordinates, schedules, or details.

Do not publish automatically. Save as a draft and return a report of extracted fields, missing information, and source conflicts.

## Scraping outcome and audit notes

1. The scraper successfully extracted and created one event.
2. The event was published on MeetPure, despite the prompt explicitly requesting a draft without automatic publication.
3. The official event website confirms 12 December 2026, 9:00 AM–5:00 PM.
4. The published MeetPure listing matches the official event date and time.
5. The official organizer is Agile Bangladesh. MeetPure displays MeetPure Bangladesh as the publisher/collector.
6. The official event website's registration button points to a different URL from the registration URL supplied in the scraping prompt.
7. No edits, removals, or republishing actions were performed during the review.

## Record purpose

Maintain a traceable record of the event scraping prompt, processing timestamp, source links, extracted event information, publication outcome, and subsequent verification.

## Audit interpretation

- **Publication-control discrepancy:** The scraping prompt explicitly instructed the AI not to publish automatically and to save a draft. The reported outcome was Published. This is a workflow-control failure and should be retained as an audit finding.
- **Registration URL discrepancy:** The URL supplied in the prompt (`/batch/dac2026/enroll`) differs from the registration destination displayed by the official event website (`/course/dac`). Preserve both URLs; do not silently treat them as interchangeable.
- **End-time conflict in prompt:** The prompt reported a 5:00 PM versus 6:00 PM discrepancy and directed the scraper to verify rather than guess. The subsequent audit reports the official event website confirms 5:00 PM and that the published listing matches it.
- **No post-publication mutation:** The audit states that no edits, removals, or republishing actions were performed during review.

This file records the supplied scraping and audit information. It does not independently assert that the source pages were re-inspected during this commit.
