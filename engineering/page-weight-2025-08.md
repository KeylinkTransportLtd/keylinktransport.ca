---
created: "2025-08-20"
updated: "2025-08-20"
record_type: "Technical test"
---

# Page weight, August 2025

Measured because two shippers said the site "takes a while" and one abandoned the quote form on a phone.

## Method

Chrome, Fast 3G, cache cleared between runs, three runs and the middle one kept. Once from the office, once from the yard on LTE.

## Homepage

| Run | Requests | Transferred | Load |
| --- | --- | --- | --- |
| Fast 3G, office | 74 | 4.1 MB | 9.8 s |
| Fast 3G, yard | 74 | 4.2 MB | 10.4 s |
| LTE, yard | 74 | 4.2 MB | 3.9 s |

Largest item is the hero at 1.7 MB, served at full resolution to a 390 px viewport. Template scripts are 41 of the 74 requests and 1.9 MB.

## Fixes

Hero replaced with a 240 kB version set per breakpoint. Two unused gallery blocks removed. Font weights cut to two.

LCP 6.4 s before, 3.1 s after. Target is 2.5 s.

## What cannot be fixed

Editor scripts load on every page whether or not it is edited. Deferred, they still arrive. The template costs roughly 2 MB before any content, which on a yard phone is a lost form.
