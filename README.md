# CulturAqui

CulturAqui is a cultural discovery project for Salvador, Bahia, Brazil. We're building a website and Android app in Brazilian Portuguese to help residents and visitors find local events and give independent organizers a way to reach new audiences.

## Why we're building it

Details about a free workshop, a neighborhood fair, or a performance at a small venue often live on separate social feeds, venue calendars, and ticketing pages. CulturAqui brings those listings together so people can compare dates, locations, prices, and accessibility information in one place.

## First release

We're preparing a public calendar that visitors can browse without an account. Listings will show the date, neighborhood, venue, price, and accessibility information when available. We'll check details against sources from organizers or venues and link to those sources so visitors can confirm information, register, or buy tickets where available.

The calendar is designed for both free and paid events, with an emphasis on independent productions, workshops, exhibitions, and neighborhood fairs. Organizers will be able to have their events listed at no cost and keep using the registration or ticketing services they already use.

## Development and production

*Status as of November 28, 2026.*

The website, API, and staff moderation panel are running in a staging environment, where we test changes before making them available to the public. The Android app is also in pre-launch testing. Preparing the production database and validating the public deployment are part of the work before launch.

The calendar-only changes have passed code review in the private repository. The next steps are to integrate them, verify public browsing and staff access in staging, finalize the privacy review, and check the experience on Android devices.

## Recent development

We merged **40 pull requests** into the private development repository from November 14 through 27, 2026 (UTC), including **6 on November 26 and 27**. This work includes changes to the product, automated tests, infrastructure preparation, and documentation.

- **Event discovery and curation.** Improved how listings handle multi-day and canceled events and prepared a staff workflow for previewing curated listings.
- **Website and Android.** Improved what happens when a signup form fails, updated account recovery, and maintained compatibility with the Android build tools.
- **Ticketing and release preparation.** Added code to match test payments to orders and calculate organizer payouts. Prepared deployment instructions and automated checks for database updates.

We also prepared six candidate event listings for editorial review and identified 30 local organizers and venues from public sources for future outreach. After the calendar launches, we'll measure which neighborhoods are represented and how people use the listings to find events.

## Estimated launch plan

| Phase | Estimated work | Target window | What needs to be ready |
| --- | --- | --- | --- |
| Public calendar | About 10–15 business days across engineering, review, and testing | December 11–18, 2026 | Production setup, privacy review, web and Android checks, and the first curated listings |
| In-app ticketing pilot | About 40–67 business days of backend work, with about 22–34 business days of website and app work in parallel | Late January to mid-March 2027 | Tested Pix payments and refunds, organizer payouts, ticket transfers, offline QR-code check-in, and the required reviews before real payments |

The second phase starts with a small group of events and adds free registration, paid tickets, and tools for organizers to check people in.

These are planning estimates from late November. They include review and testing time and exclude time spent waiting for external approvals. Both launch windows can move as the remaining checks are completed.

## About this repository

This repository contains the public project overview. CulturAqui's application source code is hosted in a separate, private repository.
