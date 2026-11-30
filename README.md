# Amazon Image & Product Video Design Skill

English | [日本語](README.ja.md)

Amazon Image & Product Video Design Skill is a Codex skill for planning, analyzing, generating, revising, and reviewing Amazon listing images, short product videos, and ecommerce visuals.

It is designed for Amazon operators, designers, and sellers who need marketplace-aware image plans, competitor-informed creative direction, and strict product fidelity when turning product materials into listing images.

## What It Does

- Creates Amazon image design plans for main images, lifestyle images, infographics, comparison images, size charts, package images, A+ visuals, and ecommerce gallery sets.
- Uses market and competitor research when product categories, reference images, Amazon links, reviews, Q&A, or competitor pages are provided.
- Keeps every image focused on one clear visual message instead of piling up selling points.
- Prioritizes scene-based, immersive ecommerce design where appropriate.
- Applies Amazon image compliance baselines for main images and secondary listing images.
- Enforces strict product fidelity: product shape, color, labels, text, proportions, materials, and functional details must match the user's source image.
- Plans and produces short Amazon product videos from a detailed timed prompt, using ordered product references and one FlowNode video request when the model supports the complete duration.

## Default Output Standards

- Square images: `2000 x 2000 px`
- Vertical 4:5 images: `1600 x 2000 px`
- Other ratios: longest side at least `2000 px`
- Main image: pure white background, product only, no overlays, no props unless included
- Secondary images: lifestyle scenes, concise callouts, size charts, comparison, detail close-ups, and usage steps when truthful and useful

Outputs below 2K quality are treated as unsuitable unless a smaller derivative is explicitly requested.

## Product Fidelity Rules

Product fidelity is the most important rule in this skill.

When a user provides a product image, the product is treated as the locked source of truth:

- Do not deform the product.
- Do not change its color.
- Do not change visible text, labels, logos, ports, seams, stitching, buttons, or functional details.
- Do not invent accessories or included parts.
- Do not change the product function.
- Do not resize the product in a way that makes the scene unrealistic.

If a generated or edited image changes the product's actual appearance, the result is considered unusable and must be revised.

## Amazon Product Videos

For short listing videos, the skill maps real product references, locks the product's appearance and included parts, writes a complete timestamped prompt, and submits the full timeline as one FlowNode API request when supported. It tracks the asynchronous task, downloads the result, and checks delivery metadata. See [`references/product-video-workflow.md`](references/product-video-workflow.md) for the request schema, prompt structure, retry rules, and delivery procedure.

## Provider Routing And Reference-Locked Rebuild

- If the final image contains visible text, typography, labels or packaging copy, use `gpt-image-2`; text accuracy outranks reference fidelity.
- If the final image carries no text and the real product must be preserved, use Banana: `nano-banana-pro`, then `nano-banana-2.1`, then `nano-banana-2`.
- For fidelity-critical rebuilds, `references/product-fidelity-banana-workflow.md` locks the procedure: one attribute per generation, a neutral base image, at most three references, and every prohibition rewritten as a preserved feature or a measurable quantity.
- `scripts/check_palette.py` is the numeric acceptance gate: green deficit within +-2, `R - B` within +-2.5, border pure-white share >= 0.99, nothing clipped by the frame, true-black ratio >= 0.008, exact requested native canvas size.

## Repository Structure

```text
amazon-image-design-skill/
|-- SKILL.md
|-- README.md
|-- README.ja.md
|-- agents/
|   `-- openai.yaml
|-- references/
|   |-- amazon-image-requirements.md
|   |-- product-fidelity-banana-workflow.md
|   `-- product-video-workflow.md
`-- scripts/
    `-- check_palette.py
```

## Installation

Copy the `amazon-image-design` skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse -Force . "$env:USERPROFILE\.codex\skills\amazon-image-design"
```

Then restart Codex so the skill can be discovered.

## Example Prompts

```text
Use amazon-image-design to create a 7-image Amazon gallery plan for this product.
```

```text
Analyze these competitor links and design a 1600x2000 lifestyle image for my product.
```

```text
Create a 2000x2000 Amazon main image. Keep the product exactly the same as the source photo.
```

```text
Generate a scene-based infographic image with one primary selling point and minimal copy.
```

```text
Make one 30-second Amazon product video from these reference photos. Show the product setup, first-use action, and final result. Preserve the product exactly and submit the complete timeline in one video request.
```

## Workflow

1. Confirm the product, marketplace context, image role, ratio, source materials, and any must-use copy.
2. Review Amazon image requirements when upload readiness or main-image compliance matters.
3. Research competitor pages, reference links, reviews, Q&A, and category patterns when available.
4. Propose an original image direction with composition, copy, color, typography, product placement, and compliance notes.
5. Generate or edit the image when requested.
6. Run a quality gate for dimensions, product fidelity, text legibility, visual hierarchy, claim safety, and Amazon compliance.

## Amazon Compliance Reference

The included reference file captures baseline Amazon image requirements and local workspace defaults:

- Pure white main-image background: RGB `255, 255, 255`
- Actual product shown clearly
- Product should fill about 85% or more of the main-image frame
- No badges, borders, watermarks, rating graphics, text overlays, or promotional graphics on main images
- Accepted formats commonly include JPG/JPEG, PNG, and TIFF
- At least 1000 px on the longest side for zoom eligibility
- Category-specific rules may add extra restrictions

For final upload-critical work, verify current Seller Central and category-specific guidance because Amazon requirements and enforcement can change.
