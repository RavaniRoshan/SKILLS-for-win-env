---
name: build-web-apps-landing-page
description: Craft high-conversion landing pages with clear storytelling
---

# Build Web Apps Landing Page

## Purpose
Provides a repeatable framework for designing and building landing pages that guide visitors toward a single conversion goal through compelling narrative, visual hierarchy, and performance-optimized delivery.

## When to Use
- Creating a campaign-specific landing page for a product launch or promotion
- Redesigning an existing landing page that has below-target conversion rates
- Building a sign-up, waitlist, or lead-generation page for a new feature
- A/B testing variations of headline, hero image, or call-to-action placement

## When Not to Use
- Building a multi-purpose homepage or documentation site (not focused on a single conversion)
- The page must serve multiple audiences with different conversion goals simultaneously
- Content is purely informational with no call-to-action

## Inputs
- Single conversion goal (e.g., sign-up, purchase, demo request)
- Value proposition and key differentiators
- Target audience personas and their primary objections
- Brand assets (logo, color palette, approved imagery, tone of voice)
- Legal/compliance requirements (privacy policy, cookie consent, terms)

## Outputs
- Production-ready landing page with responsive layout and optimized assets
- Hero section with headline, subheadline, and primary CTA
- Social proof section (testimonials, logos, metrics)
- Feature/benefit section explaining the value proposition
- Final CTA section with urgency or risk-reversal (guarantee, trial)

## Rules
- Page must load and become interactive in under 2.5 seconds on 3G – lazy-load below‑the‑fold assets
- Only one primary CTA per viewport; secondary actions must be visually subordinate
- Every section must serve the conversion goal – remove any content that doesn't
- Above the fold must clearly answer "What is this?" and "What do I do next?" within 3 seconds
- All forms must include inline validation and clear error messages

## Failure Modes
- Too many CTAs competing for attention, diluting the primary conversion action
- Slow load times caused by uncompressed images or render-blocking scripts
- Weak or missing social proof, leaving visitors without trust signals
- CTA button blends into the background due to poor color contrast
- No mobile optimization – forms are unusable on small screens

## Checklist
1. Define the single conversion goal and target success metric
2. Draft headline and subheadline, test for clarity within 3 seconds
3. Select or create hero imagery that reinforces the value proposition
4. Build section order: Hero → Social Proof → Problem → Solution → Features → Final CTA
5. Implement a single primary CTA per section, with contrasting color
6. Optimize all images (WebP/AVIF, responsive srcset, lazy loading)
7. Add form validation and error states for any lead-capture forms
8. Test page load speed with Lighthouse or WebPageTest (target < 2.5s on 3G)
9. Verify analytics tracking on all CTAs and form submissions
