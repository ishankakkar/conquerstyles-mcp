---
name: social-and-ads
description: Make social posts, carousels, stories, covers and ad sets in the user's saved style at the right size for each platform. Use when asked for Instagram, LinkedIn, X, Facebook, TikTok or YouTube graphics, an ad set, banners or a carousel that should match the brand.
---

# Social and ads

A set of graphics that look like one brand, sized for where they run.

## When to use
- A post, carousel, story or cover for a social platform.
- A set of ad sizes from one idea.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first. For a ready logo, icon and share card, `launch_assets` with `style_id` and `site_name`.
2. For share images and short clips of a live page, `launch_media` with `url`, `style_id`, `site_name` and `outputs`.
3. Sizes (pixels): square post 1080 x 1080; portrait post 1080 x 1350; story or reel cover 1080 x 1920; landscape link card 1200 x 630; LinkedIn banner 1584 x 396; X header 1500 x 500; YouTube thumbnail 1280 x 720. Check the platform's current size if the user names another.
4. Keep important text and faces inside the safe zone: about 10 percent in from every edge, and for stories keep the top 250 and bottom 340 pixels clear of text.
5. One message per graphic, with a clear first read: headline large, one supporting line, one call to action. Headline at least 64 px on a 1080 canvas. Carousel: slide one is the hook, each next slide one idea, the last slide the action; same grid on every slide.
6. Build as HTML at the exact size using the style's tokens (from `get_style`), then screenshot to PNG. No tool exports a social graphic directly; do not invent one.
7. Copy and numbers from the user only. Ad copy follows the platform's rules and makes no claim the user cannot back. Run `anti-slop` on the set.

## Self-check loop
1. Every graphic is at the exact pixel size; text sits inside the safe zone.
2. Shrink each image to phone size and read it: is the headline still readable?
3. All colours and faces are in the style; the logo is the same on every one; spacing and grid match across the set.
4. A generated or photo image passes `check_image` with `style_id` and the image.
5. Fix, then check again.

## Tell the user
- Files made, with sizes and which platform each is for.
- What is a placeholder: photos, numbers, handles.
- That captions and posting are theirs; nothing was posted.
