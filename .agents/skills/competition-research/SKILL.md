---
name: competition-research
description: >-
  Conducts structured competition research for Turtle Moto's two business lines:
  (1) motorcycle garages and (2) motorcycle trailers. Produces feature & pricing
  comparison matrices, SWOT analyses, and positioning & differentiation
  recommendations.
---

# Competition Research Skill

Use this skill when researching competitors for **Turtle Moto** (`https://turtle-moto-6.track-hub.com/`).
Always separate the research into two distinct tracks—**Garages** and **Trailer**—so each business line has its own focused analysis.

## Workflow

1. **Gather Baseline Context**
   - Read the full `_data/garages.yml`, `pages/garages.html`, and `pages/trailer.html` (rather than partial grep searches) so all offerings, availability, and prices (in `евро`, `EUR`, `€`) are accurately captured.
   - Clarify target geography, customer segment, or specific competitors if not already specified.

2. **Research Sources**
   - You can use, but are not limited to:
     - https://www.olx.bg/
     - https://www.alo.bg/
     - https://bazar.bg/
     - Facebook
   - Pay extra attention to **Motohub**: https://www.facebook.com/motohubplovdiv/

3. **Track 1: Garages Competition Research**
   - Identify local/regional competitors offering motorcycle storage, parking, or garage spaces.
   - Research each competitor's pricing, location/accessibility, security features, amenities (e.g., power, maintenance space, 24/7 access), and availability.

4. **Track 2: Trailer Competition Research**
   - Identify competitors offering motorcycle trailer rentals or sales (e.g., single-bike/multi-bike trailers, ramp/loading systems, hitch requirements).
   - Check van prices on https://alfa-rent.bg/ and the Bultraco trailer listing (https://www.bultraco-plovdiv.bg/motocikleti_s_probeg/remarke-pod-naem).
   - Research each competitor's pricing (daily/weekend/weekly), deposit/insurance terms, capacity, ease of loading, and pickup/delivery options.

5. **Synthesize Deliverables (for each track separately)**
   - **Feature & Pricing Comparison Matrix**: A structured table comparing Turtle Moto against key competitors across price, key features, terms, and target audience.
   - **SWOT Analysis**: Strengths, Weaknesses, Opportunities, and Threats for Turtle Moto relative to the researched competitors.
   - **Positioning & Differentiation Recommendations**: Actionable recommendations on messaging, pricing, bundles, or website copy (`pages/*.html`) to highlight Turtle Moto's competitive advantages.

## Output Guidelines

- Present **Track 1: Garages** and **Track 2: Trailer** in clearly separated sections.
- Write the result in Bulgarian.
- Export the result to `_tmp/competition-{date}.html` in the root of the project.
- Clearly indicate the availability status of Turtle Moto's garages/spots (from `_data/garages.yml`) using subtle background colors or familiar status badges (e.g., green for available, red/muted for busy).
- Cite sources/URLs for all competitor data gathered from web research.
- Keep recommendations concrete and tied to Turtle Moto's actual offerings.
