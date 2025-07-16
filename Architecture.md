## Top-Level Architecture

<img alt="architecture" src="https://github.com/user-attachments/assets/7c51fa38-f6b4-4ab3-bc62-8f872ad6b959" />

## Scraper

### Data Model

The scraper exposes the scraped data in a very simplified form, abstracting away most of the underlying complexity:

<img alt="scraper-model" src="https://github.com/user-attachments/assets/a5714561-b141-4fd5-9d24-a53f347e19a6" />

### Data Ingestion

Getting the data requires combining data scraped continuously and on-demand from both [TUMOnline (Campus API)](https://campus.tum.de/tumonline/) and the [TUM Nat Webservices (Nat API)](https://api.srv.nat.tum.de/public)

<img alt="scraper-dataflow" src="https://github.com/user-attachments/assets/e7cfcf7e-bc95-490c-8909-5669d5981650" />

## Schedule-Manager

### Data Model

The schedule-manager simplifies the data even further, but uses an ephemeral schedule store to only store schedules as long as needed:

<img alt="schedule-manager-model" src="https://github.com/user-attachments/assets/96541c2c-0e8c-4cd8-abb3-cb25641310ca" />




