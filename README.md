# AIVIZEX Tools (20 standalone HTML tools)

## Files
- `index.html` — searchable 4-column tools directory.
- Each `*.html` file is a standalone tool containing its own HTML, CSS and JavaScript.

## Before publishing
1. Upload all files to one static hosting project (for example GitHub Pages).
2. Keep all HTML files in the same published folder.
3. Replace `https://YOUR-TOOLS-DOMAIN/` in canonical URLs with the actual public base URL:
   - On each tool page: canonical should point to that tool's exact URL.
   - On index.html: canonical should point to the directory homepage.
4. Test every page on mobile and desktop.
5. Submit `sitemap.xml` to Google Search Console after hosting (create it using the final URLs).
6. Ensure hosting does not add `noindex` and that robots.txt does not block pages.

## Blogger iframe integration
Use the directory URL for the Tools home screen:
```html
<iframe
  src="https://YOUR-TOOLS-DOMAIN/"
  title="AIVIZEX Free Online Tools"
  loading="lazy"
  style="width:100%;height:85vh;border:0;border-radius:18px"
  allow="clipboard-read; clipboard-write"
></iframe>
```
For a direct individual tool:
```html
<iframe
  src="https://YOUR-TOOLS-DOMAIN/age-calculator.html"
  title="AIVIZEX Age Calculator"
  loading="lazy"
  style="width:100%;height:85vh;border:0"
></iframe>
```

## Important SEO notes
- Each tool has a unique title, description, H1 and canonical placeholder.
- Replace canonical placeholders with the actual domain before publishing.
- The tools are standalone HTML pages and can be crawled individually when publicly accessible and indexable.
- An iframe does not guarantee that the Blogger parent URL will rank for the embedded tool. The tool's own URL is independently eligible for indexing.
- Add helpful original instructions, examples, and FAQs; verify search demand and competition before prioritizing keywords. No ranking is guaranteed.

## Tool list
- Blogger SEO Preview — `blogger-seo-preview.html`
- Blog Reading Time Calculator — `blog-reading-time.html`
- Affiliate Commission Calculator — `affiliate-commission.html`
- YouTube RPM & Earnings Estimator — `youtube-rpm-estimator.html`
- Thumbnail Safe Zone Checker — `thumbnail-safe-zone.html`
- Image Resizer & Compressor — `image-resizer.html`
- Image to WebP Converter — `image-to-webp.html`
- YouTube Tags Character Counter — `youtube-tags-counter.html`
- Social Bio Character Counter — `social-bio-counter.html`
- Blog Internal Link Planner — `internal-link-planner.html`
- Percentage Calculator — `percentage-calculator.html`
- Age Calculator — `age-calculator.html`
- EMI Calculator — `emi-calculator.html`
- BMI Calculator — `bmi-calculator.html`
- Word & Character Counter — `word-counter.html`
- Simple Loan Calculator — `loan-calculator.html`
- Discount Calculator — `discount-calculator.html`
- Profit Margin Calculator — `profit-margin-calculator.html`
- Length & Weight Converter — `unit-converter.html`
- Date Difference Calculator — `date-difference.html`