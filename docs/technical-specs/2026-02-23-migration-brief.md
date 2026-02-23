---
created: "2026-02-23"
updated: "2026-02-23"
record_type: "Migration brief"
stage: "draft"
---

# Migration brief

Move keylinktransport.ca off the template and onto a build we control. Domain, articles and search history stay.

## The case, measured

| Measure | Now | Target |
| --- | --- | --- |
| Homepage transferred | 4.2 MB | under 400 kB |
| LCP, 3G | 9.8 s before the cover fix, 3.1 s after | under 2.5 s |
| Editor scripts | 41 requests | none |
| Quote form completion on 3G | does not complete | completes |
| Careers URL | /contact-6 | /careers |

## What replaces what

| Template block | Replacement |
| --- | --- |
| Quote form | HTML form, same eight fields, posted to a function |
| Booking calendar | Folded into the quote form, February decision |
| Blog | Static pages generated from the existing Markdown |
| Careers form | Static page, three roles, mailto with a subject line |

## Schedule constraint

74 article URLs earn nearly all the organic traffic. Each keeps its address or gets a 301, or the migration costs more than the template does.

## Kept

Domain, DNS, article URLs, form field order, the header phone number.

## Not carried

Template markup, editor scripts, gallery blocks, numbered URLs, the calendar block.
