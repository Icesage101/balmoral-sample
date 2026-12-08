# Balmoral Convention Centre: sample website notes

## Business (verified facts only)
- Balmoral Convention Centre, part of the Balmoral Group, a 360 degree event management company in Lagos, Nigeria
- Flagship address: Federal Palace Hotel, 6 to 8 Ahmadu Bello Way, Victoria Island, Lagos
- Other branches: Balmoral Convention Centre, Sheraton Lagos Hotel, Ikeja; The Haven, Ikeja GRA; Balmoral Hall, Federal Palace, Victoria Island; Balmoral Hall, Kudirat Abiola Way, Oregun, Ikeja
- Hotline: +234 916 982 6990 (published on the business's own homepage)
- Tours: 0700 700 6000 (published on the business's own Convention Centre page)
- Email: info@balmoral.com.ng
- Instagram: @balmoralevents
- Experience: 16 years, 5,045 events implemented (stated on the business's own homepage)
- Victoria Island Convention Centre: 2,100 sqm facility, expandable to 5,000 sqm; sits between 2,000 and 3,500 guests depending on floor plan; Theatre 3,500 to 4,000, Hollow Square 2,000 to 2,800, Banquet 1,500 to 2,500, Cocktail 1,500 to 2,500 (all from balmoral.com.ng)
- Balmoral Hall, Oregun: 1,200 sqm; banquet about 800 to 850 guests, theatre 1,500 guests; Theatre 1,000 to 1,500, Hollow Square 750 to 1,000, Banquet 650 to 800, Cocktail 1,200 to 1,500 (all from balmoral.com.ng)
- Event types the business lists: corporate events, exhibitions, conferences, seminars, weddings, comedy shows, annual general meetings, music concerts, kiddies entertainment, festivals, graduations, fashion shows, birthday parties, fundraisers, trade shows, conventions, banquets, product luncheons, sporting events, galas, lectures
- Past events named on the business's own homepage: Lagos Cocktail Week (Desperados), Lagos Bridal Fashion Week 2018, Buju live with Wizkid, Burna Boy and Omah Lay, Campari Passion Project, ART X Lagos 2022
- Booking gap the sample is built around: the live site pushes a WhatsApp chat widget and phone calls for enquiries, with no online availability calendar and no published hall prices, so every booking starts with a phone or WhatsApp conversation. This sample adds the booking system the business is missing.
- Sources checked 2026-12-08: https://balmoral.com.ng (homepage, read in full), https://balmoral.com.ng/why-us/balmoral-convention-centre-vi/ (capacities, tour line), https://balmoral.com.ng/why-us/the-balmoral-hall-oregun/ (Oregun capacities)

## Archetype
F6 Horizontal Journey, from ~/workspace/brainstorm/FORMAT-LIBRARY.md. Vertical scrolling drives a pinned wide canvas where the five halls glide past horizontally, ending in the booking desk panel. The sideways motion is the experience.

## References studied (2026-12-08)
1. Iventions case study, Hon Tran (Awwwards Site of the Day, CSS Design Awards Website of the Month October 2025), an events and experiential company site: https://www.hontran.dev/blog/iventions-award-winning-events-website-case-study . Took from it the spotlight idea: each space gets its turn centre stage with bold type and motion that reinforces the space, not decoration around it.
2. SITCON 2026, Elvis Mao (Awwwards Nominee), an interactive conference website: https://elvismao.com/work/sitcon-2026/ . Took from it the horizontal schedule idea, sessions laid out side by side along a timeline so more can be compared at once, and the continuous marquee behind the ticket section.
3. Pilot Republic, Communication Arts Webpick (Awwwards Site of the Day): https://www.commarts.com/webpicks/pilot-republic . Took from it the horizontal scrolling section as the core navigation idea, with a simple nav and large background images carrying the story.
- Note: godly.website now redirects to recent.design (the gallery rebranded as Recent). The case studies above were used instead. Jiro was not used; it is paid.

## One big idea
One road, five halls. The visitor drives down one road from Victoria Island to the mainland, and each Balmoral hall is a stop on that road, biggest first, ending at the booking desk. The journey is the sales pitch: you see the scale shrink as the guest list shrinks, and the hall that fits is the one you stop at.

## Palette
One palette, one accent, chosen to differ from recent samples (deep teal/sand/brass, charcoal/champagne, warm clay/cream/deep green, sage/ivory/plum, warm white/teal/coral, midnight green/brass, jade/ivory, black/warm white/signal orange, porcelain/deep plum, warm paper/ink/ultramarine, deep burgundy/cream/brass, warm paper/ink/oxblood, ink navy/warm white/buoy red, pale lilac grey/charcoal/soft rose):
- Deep plum charcoal #2A1E2E (ink, dark chapters, nav text)
- Blush #F3E3DC (light chapters, journey intro panel)
- Warm paper #FBF7F2 (page background)
- Chartreuse accent #C6E14E (the one accent: buttons, marquee band, hall numbers, booking panel)
- Muted mauve grey #6E5F6B (secondary text)
- Hard 2px ink borders with 4 to 6px offset shadows, 20px card radii.

## Type pairing
- Display: Anton, uppercase, condensed billboard sizes (hero up to 150px). Chosen for the road sign feel; the hall names read like signs you drive past.
- Body and labels: Inter, for copy, chips, form text and the running booking summary. The plain grotesque keeps the huge display type readable.

## Motion
Motion floor (runs on load, no scroll or hover needed):
- Continuous slow Ken Burns zoom on the hero photo (26s ease-in-out infinite alternate).
- Continuous scrolling marquee strip (28s linear infinite), content duplicated in JS for a seamless loop.
- Floating "16 yrs, 5,045 events" badge (3.6s ease-in-out infinite).
Plus, at least three visible effects from the standard: card image zoom on hover (hall cards and past event cards scale 1.05), button shine sweep plus 0.96 press, smooth FAQ opening (grid-template-rows animation), count-up numbers (16 years, 5,045 events, 5 halls, 5,000 sqm), gentle parallax on the past events photos via GSAP ScrollTrigger.
- GSAP 3.12.5 + ScrollTrigger via jsdelivr CDN, used only for the pinned horizontal journey (desktop, 901px and up) and the parallax. On mobile the journey becomes a swipeable horizontal scroller with scroll snap. Initial animation states are set in JS only (gsap.fromTo), so content stays visible if the CDN fails. prefers-reduced-motion fully respected: CSS loops stop, GSAP is skipped, count-ups jump to final values, smooth scroll becomes instant.
- Finishing pass: better-ui and better-motion numerical rules applied as polish only: press scale 0.96 on every button over 150ms ease-out, enter 300ms ease-out with 12px translateY, exits 150ms, hover styles gated behind @media (hover: hover), 1px image outlines in oklch black/white 10 percent.

## Booking flow
Shaped to the archetype: the journey ends at the booking desk panel, which leads to the full booking form below.
- Hall picker (all five real halls, plus "Not sure yet, advise me"), event type picker (the business's own event types), date picker (past dates blocked), guest count stepper (50 to 5,000), seating layout picker (Theatre, Banquet, Cocktail, Hollow square).
- Name and phone (required), optional notes.
- Running summary panel beside the form, updated live as choices change.
- Route: the business's own site publishes a WhatsApp chat widget and the hotline +234 916 982 6990, so WhatsApp is the route, as the task directs. Submitting composes a WhatsApp message to wa.me/2349169826990 with the full booking and opens it, and shows the booking reference on screen in the confirmation panel.
- Booking reference format: BAL-YYMMDD-XXXX (for example BAL-261208-4821), four random digits, generated on submit.
- Email info@balmoral.com.ng is shown in the Visit section as a contact route, not as the booking route.
- "Book this hall" on any journey panel or hall card preselects that hall in the form and scrolls to it.

## Honesty notes
- No prices invented anywhere. Every hall says "Confirm price on WhatsApp", and the FAQ explains why Balmoral does not publish hall prices.
- No testimonials or reviews section: the business's site publishes no client quotes, so none were invented. The homepage stats (16 years, 5,045 events) are shown only because they appear on the business's own site.
- Capacities: the Victoria Island Convention Centre and Oregun Hall figures are from balmoral.com.ng itself. The Sheraton Ikeja, The Haven and Balmoral Hall Federal Palace capacities are from published venue guides (1,500 to 3,500 for The Haven, 800 to 1,500 for Balmoral Hall Federal Palace, theatre up to 3,000 for Sheraton), and the page presents them as published capacities, not as figures from the business's own site.
- No opening hours invented: none are published, so none are stated.
- No staff names: the chairman is named on the business's site but is not part of the booking experience, so no staff picker exists.
- Past events are only the ones named on the business's own homepage: Lagos Cocktail Week, Buju live, Lagos Bridal Fashion Week 2018, ART X Lagos 2022.
- Photos are generic Unsplash event, concert, conference and wedding photos, all verified returning HTTP 200 on 2026-12-08, captioned in the footer as illustrative stock images, not photos of Balmoral halls.
- Footer credit: "Sample website built by Villesage" as plain text, no link.
- No em dashes or en dashes anywhere in the copy.

## Sample v2 checklist
- Sticky nav with blur background and working mobile menu: yes.
- Service filter tabs that work (All, Weddings, Concerts, Conferences, Exhibitions): yes, filtering the hall index grid.
- Working FAQ accordion (one open at a time, aria-expanded): yes.
- Booking form that composes a message: yes, WhatsApp with reference.
- Floating contact button: yes, WhatsApp button bottom right.
- Testimonials/reviews sections: omitted deliberately, none real exist.
- Scroll animations: yes, GSAP horizontal pin and parallax, plus IntersectionObserver reveals.
- Mobile menu: yes.
- Meta and OG tags: yes, plus theme color and inline SVG favicon.
- Single self-contained index.html, only external requests are Google Fonts, Unsplash images and the GSAP CDN.

## Deploy
- Repo: https://github.com/Icesage101/balmoral-sample
- Live: https://icesage101.github.io/balmoral-sample/
