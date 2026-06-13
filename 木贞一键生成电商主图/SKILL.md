---
name: 木贞一键生成电商主图
description: Generate ecommerce main product images from a provided product photo plus requirements. Use when the user asks for 电商主图, 商品主图, 产品主图, 商品海报, 产品场景图, Amazon/Taobao/Tmall/Shopify listing image, background replacement for a product photo, or wants Codex to turn one product image and selling-point requirements into a polished ecommerce-ready raster image.
---

# 木贞一键生成电商主图

Create polished ecommerce main images by composing the user's product photo, selling points, and platform constraints through the built-in `$imagegen` workflow.

## Core Workflow

1. Treat the user's product image as the product reference or edit target. If it is a local file, inspect it with `view_image` before generating.
2. Extract the product category, visible materials, shape, colors, and any brand/package details from the image.
3. Parse the user's requirements into:
   - platform or use case
   - aspect ratio and size expectation
   - target audience
   - visual style
   - required text, selling points, and avoid list
4. If the user gives no ratio, default to a square 1:1 main image suitable for ecommerce listings.
5. Use `$imagegen` for the actual raster generation or edit. Do not replace it with SVG, HTML, or placeholder graphics.
6. Preserve the real product's identity: silhouette, color, material, package shape, logo placement, and important visible details.
7. Generate a clean commercial composition: product dominant, readable hierarchy, controlled background, no watermark, no fake platform UI.
8. Validate the output for product fidelity, composition, text accuracy, commercial polish, and platform suitability. Iterate once with a targeted correction if an important requirement fails.

## Prompt Pattern

Use this structure for image generation:

```text
Use case: product-mockup
Asset type: ecommerce main product image
Product reference: use the provided product image as the exact product identity reference.
Primary request: create a polished ecommerce main image for <platform/use case>.
Composition/framing: <ratio>, product large and centered or slightly offset, clear negative space for optional selling points.
Background/scene: <clean studio / premium gradient / lifestyle scene / category-specific setting>.
Lighting/mood: professional commercial lighting, crisp edges, realistic shadows, premium but not overdecorated.
Text: "<exact text>", placed <location>, readable, no extra text.
Constraints: preserve product shape, color, material, logo/package details, and edges; no watermark; no unrelated objects; no misleading features.
Avoid: clutter, cheap poster effects, excessive glow, distorted packaging, fake buttons, unreadable text.
```

## Defaults

- Ratio: 1:1 unless the user specifies another ratio.
- Style: premium clean studio ecommerce visual.
- Product size: occupy roughly 65-80 percent of the frame for a main listing image.
- Text: avoid adding text unless the user explicitly provides exact wording.
- Background: simple commercial background, not pure decoration.
- Output: save the final selected image into the current workspace when it is meant as a deliverable.

## Style Selection

- Use a white or very light background for strict marketplace main images.
- Use a soft gradient or premium studio set for domestic ecommerce banners and social commerce.
- Use a lifestyle scene only when the user asks for scene-based selling or the product category benefits from context.
- For Amazon-style main images, keep the product itself dominant on a clean white background and avoid promotional text.
- For Taobao/Tmall/JD/Xiaohongshu-style main images, allow stronger selling-point text and richer backgrounds when requested, but keep the product readable first.

## Main Image Recipes

### Marketplace White Background

Use for Amazon-style or strict listing images.

```text
Create a clean ecommerce marketplace main image from the provided product photo. Preserve the exact product identity, silhouette, colors, material, packaging proportions, and logo placement. Place the product on a pure white or near-white studio background with realistic soft shadow. Product should fill most of the square frame while leaving clean margins. No text, no watermark, no badges, no props, no extra accessories unless visible in the source product photo.
```

### Premium Studio Main Image

Use for Taobao/Tmall/JD/Shopify/social commerce when the user wants a polished commercial look.

```text
Create a premium studio ecommerce main image from the provided product photo. Preserve the exact product identity and visible details. Use a refined commercial set with soft dimensional background, realistic contact shadow, crisp edge lighting, and restrained accent colors that complement the product. Product is the hero and occupies 65-80 percent of the frame. Add only the exact user-provided selling-point text, with clean modern typography and strong readability.
```

### Lifestyle Scene

Use when context helps sell the product.

```text
Create a realistic ecommerce lifestyle main image using the provided product as the exact identity reference. Place the product in a relevant usage environment that communicates the requested selling point. Keep the product large, sharp, and commercially lit. Scene should support the product, not compete with it. Preserve product shape, color, material, packaging details, and logo placement. No unrelated objects, no fake features, no watermark.
```

## Text Handling

- Add text only when the user supplies exact wording.
- Quote the exact text in the image prompt.
- Keep Chinese selling points short: 2-8 characters per phrase when possible.
- Specify placement, for example top-left badge, right-side vertical stack, bottom ribbon, or empty-space headline.
- If text is critical, generate/iterate specifically for text accuracy.

## Requirement Intake

When details are missing, proceed with conservative defaults unless the missing detail blocks the job.

Useful fields:

- Product category
- Platform: Amazon, Taobao, Tmall, JD, Shopify, Xiaohongshu, Douyin, generic
- Ratio: 1:1, 4:5, 3:4, 16:9, or custom
- Background preference
- Required exact text
- Selling points
- Avoid list
- Brand color or visual style

## Output Checks

Check before finishing:

- The product still looks like the source product.
- Product proportions and packaging are not distorted.
- No invented logo, fake certification, fake UI, or watermark appears.
- Text, if present, matches the exact requested wording.
- Product is dominant and readable at thumbnail size.
- Background supports the commercial use case.
