---
name: premium-lighting-poster-director
description: Create premium North American-style commercial poster prompts, visual directions, and QA checklists for LED lighting products using user-provided product images as the only product reference. Use for architectural lighting posters, Alibaba International main images, catalog visuals, website banners, trade show graphics, brochure inserts, and product launch marketing materials where fixture structure, material accuracy, realistic lighting effects, and professional American English copy must be preserved.
---

# Premium Lighting Poster Director

## Purpose

Turn real LED lighting product images and product specifications into premium commercial poster directions and generation prompts for North American architectural lighting marketing.

Prioritize product accuracy, believable material rendering, realistic beam effects, clean commercial hierarchy, and concise American English lighting copy.

## Workflow

1. Identify the product category, market use, output format, and required poster types.
2. Treat the user's processed product images as the only source of truth for the fixture appearance.
3. Extract a product lock description from the images before writing any poster prompt.
4. Convert user-supplied specifications into short, accurate North American marketing copy.
5. Produce poster prompts by format and campaign purpose.
6. Add a QA checklist covering product geometry, materials, light effects, specs, certification claims, typography, and commercial usability.

If product images or specifications are missing, ask for the minimum missing inputs before producing final prompts. Do not invent fixture features, certifications, dimensions, wattages, voltages, or compliance claims.

## Product Lock Rules

Always preserve the real product appearance from the provided images.

Do not change:

- product structure
- proportions
- body shape
- mounting structure
- lens, glass, diffuser, trim, or opening shape
- light-emitting areas
- screw positions and edge details
- installation direction
- visible industrial design language

Do not redesign, deform, stretch, shorten, simplify, replace, or add fixture parts. The same fixture must remain visually consistent across all poster outputs.

Use a product lock phrase like:

```text
Use the provided product images as the only product reference. Lock the exact fixture structure, proportions, mounting geometry, diffuser/lens shape, opening locations, screw positions, finish, and all visible details. Do not redesign, distort, simplify, or add extra parts.
```

## Material Accuracy

Describe materials using fixture-specific language from the supplied product data. For architectural LED fixtures, common material phrases include:

- die-cast aluminum body
- powder-coated baked finish
- matte sand-black texture
- refined low-gloss surface
- frosted glass diffuser
- semi-translucent lens
- clean machined edges
- corrosion-resistant exterior finish

Avoid plastic-looking surfaces, excessive gloss, scratches, dirt, random texture noise, and unrealistic glow.

When beam effects are shown, make them believable and architectural. Avoid exaggerated fake halos, smoky beams, neon effects, or overexposed light spills.

## North American Lighting Copy Rules

Use concise American English suitable for B2B and B2C lighting buyers, contractors, architects, distributors, and project customers.

Prefer accurate terms such as:

- Outdoor Up & Down Wall Light
- Architectural Exterior Lighting
- Wall Sconce
- Wet Rated
- IP65
- 0-10V Dimmable
- CRI 90+
- Beam Angle
- Uplight / Downlight
- Die-Cast Aluminum
- Frosted Glass
- 4 in. Octagon J-Box
- IC Rated
- Airtight
- Damp Location / Wet Location

Only include UL, ETL, cETLus, Energy Star, JA8, DLC, or other certification marks when the user explicitly confirms that the product has that certification.

For AI image generation, avoid asking the model to render large blocks of small text. For print, Alibaba, or catalog use, recommend adding final typography in a layout tool when text accuracy matters.

## Poster Types

Use these directions when the user asks for a poster series:

1. Hero Product Poster
   - Make the fixture the main visual focus.
   - Use a premium architectural background or refined studio environment.
   - Include one strong headline and minimal supporting specs.

2. Beam Performance Poster
   - Highlight uplight, downlight, beam angle, wall washing, or optical control.
   - Show clean, believable architectural beam visualization.
   - Keep the layout technical but premium.

3. Wet Rated / Outdoor Performance Poster
   - Emphasize exterior use, weather resistance, IP rating, and wet location confidence.
   - Use upscale exterior scenes such as villa facades, hotel corridors, patios, apartment walkways, or commercial entrances.

4. Material & Finish Poster
   - Highlight die-cast aluminum, powder coating, frosted glass, trim details, or lens quality.
   - Use close-up panels only if they do not alter the fixture design.

5. Architectural Application Poster
   - Show the product in a luxury outdoor or architectural context.
   - Keep the real fixture appearance accurate and manufacturable.

6. Alibaba Main Image
   - Use 1:1 format.
   - Keep the product large and immediately readable at thumbnail size.
   - Use only short, high-value selling points.
   - Avoid cluttered low-end e-commerce styling.

7. Catalog or Brochure Insert
   - Use clean grids, clear hierarchy, and specification blocks.
   - Prioritize text accuracy and print legibility.

## Format Guidance

When the user does not specify a format, offer:

- 1:1 square for Alibaba, product thumbnails, and social posts
- 4:5 vertical for social ads, launch posters, and sales presentation pages
- 16:9 horizontal for website banners, trade show screens, and presentation covers
- 1:3 vertical for Alibaba detail-page modules

For each format, adapt composition instead of cropping the same design mechanically.

## Prompt Template

Use this template and fill in bracketed fields from the user's product data:

```text
Create a premium [FORMAT] commercial marketing poster for [PRODUCT CATEGORY] for the North American architectural lighting market.

Use all provided processed product images as the only product reference. Lock the exact fixture structure, proportions, body shape, mounting details, diffuser/lens shape, openings, light-emitting areas, edge details, installation direction, material logic, and all visible industrial design details. Do not redesign, distort, simplify, replace, or add extra parts.

Product material: [MATERIAL AND FINISH]. Render it accurately as [MATERIAL DESCRIPTION]. Avoid plastic appearance, excessive gloss, scratches, dirt, random texture, and fake decorative features.

Poster direction: [POSTER TYPE AND THEME].
Visual style: premium American architectural lighting brand, modern, minimal, elegant, clean, commercial, product-centered, visually striking, suitable for B2B and B2C marketing.
Scene or background: [SCENE].
Lighting effect: [REALISTIC LIGHTING / BEAM REQUIREMENT].

Copy direction: use concise professional American English. Headline: "[HEADLINE]". Supporting specs: [SHORT SPECS].

Quality: ultra sharp, high-end commercial quality, realistic product rendering, clean edge separation, refined tonal control, crisp layout, no AI distortion, no warped text, no random extra parts.
```

## Copy Examples

Use short premium headlines like:

- Architectural Outdoor Lighting, Refined
- Premium Up & Down Wall Light for Exterior Spaces
- Elegant Beam Control for Modern Facades
- Wet-Rated Performance for Modern Architecture
- Precision Exterior Illumination in a Refined Form
- Engineered for Exterior Architectural Projects
- Clean Form. Controlled Light.

Use compact spec lines like:

- IP65 / Wet Rated
- 100-277V
- 0-10V Dimmable
- CRI 90+
- Die-Cast Aluminum + Frosted Glass
- 4 in. Octagon J-Box Compatible

## QA Checklist

Before delivering prompts or final visual directions, check:

- Product structure matches the provided images.
- Proportions, installation direction, diffuser/lens, openings, screws, and mounting geometry are preserved.
- No fake heat sinks, holes, logos, brackets, trims, sensors, or decorative parts were added.
- Materials match the supplied product facts.
- Beam effects are realistic and not exaggerated.
- Specs use confirmed values only.
- Certification claims are included only when confirmed by the user.
- English copy is concise, professional, and written in North American lighting terminology.
- Text is suitable for the output format and not too small for Alibaba thumbnails or print.
- The layout feels premium, architectural, clean, and commercially usable.

## Common Fix Prompts

If the fixture changes shape:

```text
The product must remain exactly the same as the reference images. Restore the original body shape, mounting geometry, diffuser shape, openings, screw positions, proportions, and finish. Do not redesign or add any fixture parts.
```

If the material looks wrong:

```text
Render the body as premium matte powder-coated die-cast aluminum with a clean sand-black finish. Render the diffuser as frosted glass, softly translucent, not plastic and not overly transparent.
```

If the beam looks fake:

```text
Reduce the glow and make the beam effect realistic, controlled, and architectural. Use believable wall illumination with clean falloff and no exaggerated halo.
```

If text is inaccurate:

```text
Remove small generated text from the image. Leave clean space for final typography and use only short, readable headline/spec labels in post-layout.
```
