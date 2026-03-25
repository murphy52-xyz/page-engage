# Page Engage — Static Site Rebuild

## Source
- **Original:** https://pageengage.homeasap.com/
- **Platform:** WordPress + Divi Theme + Divi Child Theme
- **Goal:** Pixel-perfect static recreation, fast, maintainable by coding agent

## Stack
- HTML5 + Tailwind CSS (CDN) + vanilla JS
- Google Fonts: Lato (primary), Oswald & Montserrat (promo banner only)
- Hosting TBD (likely Cloudflare Pages)

## Design Tokens (extracted from source)
- **Font:** Lato (all weights: 100-900)
- **Body text color:** #64748b
- **Heading color:** #0f2d7a
- **Primary blue:** #1a56db
- **Hero bg:** #0062e0 with gradient overlay
- **CTA button green:** #42a000 (hover: darker)
- **CTA button text:** #fff
- **CTA border-radius:** 60px (pill shape)
- **Section alt bg:** #e8e8e8
- **FAQ/Reviews bg:** dark (from Divi dark layout)
- **Body font-size:** 18px
- **Line-height:** 1.6em
- **Max content width:** 1240px (rows use 85% width)
- **Heading font-weight:** bold

## Page Structure (top to bottom)

### 1. Top Utility Bar
- Dark blue bg (#223a49)
- Left: Phone numbers (Sales + Support)
- Right: Search Directory, Agent Login, Join Directory links
- Small text, white

### 2. Main Header
- White bg, logo left, nav right
- Logo: PE-Logo-Horiz-Dark.svg (from WP uploads)
- Nav: Customer Log In | Contact Us | Try Now (button style)
- Mobile: hamburger menu

### 3. Hero Section
- Blue gradient bg with background image
- Left column: H2 headline, paragraph, bullet list, CTA button, promo pricing text
- Right column: Browser mockup image (from embed.homeasap.com — KEEP AS CMS REFERENCE)
- Promo text: strikethrough $89.99, $45/year, coupon code badge

### 4. Feature Sections (ping-pong layout, 3 sections)
- **Section A** (text left, image right): "More Comments, Likes and Shares"
- **Section B** (image left, text right): "You Still Have Full Control"  
- **Section C** (text left, image right): "Look Like a Social Media Pro"
- Each has: H2, body text, CTA button
- Alt bg (#e8e8e8) with border

### 5. New Feature Section
- Different bg with gradient
- Left: H3 "NEW FEATURE:", H2, body text, CTA
- Right: Phone mockup image

### 6. Video + How It Works
- Left: Vimeo embed (ID: 117618543)
- Right: H2, H4, body text, CTA

### 7. Brokerage Logos Bar
- "Used by agents in these brokerages & more"
- Full-width logo strip image

### 8. Sample Posts Section
- "Fresh Content Handpicked by Our Team"
- 3 clickable images in a row (lightbox on original, can be simple links)
- CTA button

### 9. Checkout Section
- Left (60%): Checkout form
  - H2 "Checkout", product/plan info
  - **STRIPE PLACEHOLDER** — just render the form shell, no Stripe integration
  - Fields: First Name, Last Name, Email, Coupon code + Apply button
  - Total amount display
  - "Pay with Card" button (placeholder)
  - Stripe/CC icons, ToS text, security seal
- Right (40%): Company info sidebar
  - Home ASAP logo
  - Phone numbers, email addresses
  - Business hours, address
  - Terms of Use link
  - Money-back guarantee badge + text

### 10. FAQ Section
- Dark bg
- H2 "Frequently Asked Questions"
- 2-column layout, 4 Q&A items (blurb cards)

### 11. Customer Reviews Section
- Dark bg
- H2 "Customer Reviews"
- 2-column layout, 14 review cards with ratings

### 12. Contact Form Section
- Divider at top
- Left: H2 "Contact Us", form (Name, Email, Message, Submit + honeypot)
- Right: Same company info sidebar as checkout

### 13. Footer
- Copyright with dynamic year
- Privacy Policy + Terms of Service links

### 14. Floating Promo Banner (OptinMonster recreation)
- Fixed top position
- "SPRING FLASH SALE - 50% OFF!"
- Pricing: strikethrough $89.99, Now $45/year
- Countdown timer (JS)
- "copy code: SPRINGFLASH" button
- Close button

## Images to Download
### From pageengage.homeasap.com:
- PE-Logo-Horiz-Dark.svg (header logo)
- PE-POSTS_WITH_LIKES.png
- PE-customize-UI-1030x683-reduced.png
- PE-categories-graphic-phone-tidy-1.png
- brokerage-logos-gray-mobile.png
- guarantee-2-compressed.png
- Powered-by-Stripe-blurple.svg
- CC-icons.svg
- Secure-Site-Seal-AlphaSSL.webp
- READ-HOMEASAP-LOGOS_Home-ASAP.svg
- favicon-36x36.png / favicon.png

### From embed.homeasap.com (CMS — reference only, hotlink):
- PE-HEADER_3-BROWSER_WITH_POSTS.png
- PE-post-examples.png
- PE-POST-example_1.png
- PE-POST-example_2.png
- PE-POST-example_3.png

## Functional Elements
1. **Smooth scroll** — CTA buttons → #checkout-container
2. **Mobile hamburger menu** — toggle nav
3. **Countdown timer** — configurable target date, vanilla JS
4. **Promo banner** — dismissible (close button, persist in sessionStorage)
5. **Contact form** — HTML form, POST target TBD
6. **Lightbox** — sample post images (optional, can skip for v1)
7. **Vimeo embed** — responsive iframe

## Notes
- embed.homeasap.com images should remain as hotlinks (loaded from CMS)
- Stripe checkout is a placeholder — David will supply new embed method
- Contact form action TBD — just build the form markup
- No WordPress, no PHP, no database
- No tracking scripts (GTM, Hotjar, New Relic, etc.) — can add later
- No OptinMonster SDK — recreate the banner natively
