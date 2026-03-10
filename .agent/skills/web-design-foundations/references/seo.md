# SEO & Meta Foundations Reference

Every website must ship with these SEO foundations. Missing any of these is
a preventable mistake that costs organic traffic.

---

## HTML Meta Tags (Required on Every Page)

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Page Title — Brand Name</title>  <!-- 50–60 characters -->
  <meta name="description" content="Compelling description of the page content."> <!-- 150–160 characters -->
  <link rel="canonical" href="https://example.com/current-page">
  <meta name="robots" content="index, follow">
</head>
```

### Title Tag Rules
- **Length**: 50–60 characters (Google truncates at ~60)
- **Format**: `Primary Keyword — Brand Name` or `Brand Name | Page Description`
- **Unique**: Every page must have a different title
- **Front-load keywords**: Put the most important words first

### Meta Description Rules
- **Length**: 150–160 characters
- **Compelling**: Write it like ad copy — include a value prop and implied CTA
- **Unique**: Every page must have a different description
- **Include primary keyword** naturally — Google bolds matched search terms

---

## Open Graph Tags (Required on Every Page)

These control how the page appears when shared on social media:

```html
<meta property="og:title" content="Page Title">
<meta property="og:description" content="Description for social sharing.">
<meta property="og:image" content="https://example.com/og-image.jpg"> <!-- 1200x630px -->
<meta property="og:url" content="https://example.com/current-page">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Brand Name">
```

### OG Image Rules
- **Dimensions**: 1200x630px (2:1.05 ratio)
- **Format**: JPEG or PNG (not WebP — some platforms don't support it in OG)
- **File size**: Under 1MB
- **Content**: Include brand name, page title, and a visual — not just text
- **Every page** should have a unique OG image where possible. At minimum, have a default site-wide OG image.

---

## Twitter Card Tags

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Page Title">
<meta name="twitter:description" content="Description for Twitter.">
<meta name="twitter:image" content="https://example.com/twitter-image.jpg">
<meta name="twitter:site" content="@brandhandle">
```

---

## Canonical URL

Every page must include a canonical URL to prevent duplicate content issues:

```html
<link rel="canonical" href="https://example.com/page-slug">
```

- Always use the **absolute URL**
- Always use the **preferred version** (with or without trailing slash — pick one and be consistent)
- For paginated content, each paginated page has its own canonical pointing to itself

---

## Structured Data (JSON-LD)

Add JSON-LD structured data in `<head>` or `<body>`. Use these schema types:

### Organization (Every Site)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Brand Name",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "sameAs": [
    "https://twitter.com/brand",
    "https://linkedin.com/company/brand",
    "https://github.com/brand"
  ]
}
</script>
```

### WebSite (Homepage)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Brand Name",
  "url": "https://example.com",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://example.com/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
</script>
```

### BreadcrumbList (Multi-Level Pages)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com" },
    { "@type": "ListItem", "position": 2, "name": "Blog", "item": "https://example.com/blog" },
    { "@type": "ListItem", "position": 3, "name": "Article Title" }
  ]
}
</script>
```

### LocalBusiness (Local Clients)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Business Name",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main St",
    "addressLocality": "City",
    "addressRegion": "State",
    "postalCode": "12345"
  },
  "telephone": "+1-555-555-5555",
  "openingHoursSpecification": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
    "opens": "09:00",
    "closes": "17:00"
  }
}
</script>
```

---

## Sitemap.xml

### When To Generate
- Any site with more than 5 pages
- Any site with dynamic content (blog, products)
- All sites submitted to Google Search Console

### Configuration
For Next.js, create `app/sitemap.ts`:
```typescript
import { MetadataRoute } from 'next';

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    { url: 'https://example.com', lastModified: new Date(), changeFrequency: 'weekly', priority: 1 },
    { url: 'https://example.com/about', lastModified: new Date(), changeFrequency: 'monthly', priority: 0.8 },
    { url: 'https://example.com/pricing', lastModified: new Date(), changeFrequency: 'monthly', priority: 0.9 },
  ];
}
```

For static sites, generate manually or use a build plugin.

---

## Robots.txt

### Baseline Configuration
```
User-agent: *
Allow: /
Disallow: /api/
Disallow: /admin/
Disallow: /_next/

Sitemap: https://example.com/sitemap.xml
```

- Never block CSS or JS files (search engines need them for rendering)
- Block private routes (admin, API endpoints, staging)
- Always include the sitemap URL

---

## Heading Hierarchy for SEO

### Rules
- **One `<h1>` per page** — it must contain the primary keyword for that page
- **H2s** for major sections — these inform search engines about page structure
- **H3s** for subsections within H2 blocks
- **Never skip levels** for visual styling — use CSS for sizing, HTML for structure
- Heading text should be descriptive, not generic ("Our Features" → "Deployment Automation Features")

### Alignment with Design Hierarchy
The visual size of headings must match their semantic level:
- H1 must be the largest text on the page
- H2 must be visually smaller than H1 but larger than body
- If design requires a large text block that is NOT the page topic, use a `<p>` with large styling, not an `<h1>`

---

## Image Alt Text for SEO

Alt text serves double duty: accessibility and SEO.

### Rules for SEO-Optimized Alt Text
- **Include relevant keywords** naturally — don't force them
- **Be descriptive**: "Dashboard showing real-time analytics with revenue chart" > "Dashboard"
- **Be concise**: Under 125 characters
- **Don't keyword-stuff**: "best cheap dashboard software analytics tool SaaS" is spam
- **Decorative images**: Use `alt=""` — don't waste SEO value on background textures

---

## Page Speed as SEO Signal

Google uses Core Web Vitals as a ranking signal. Connect this to the
[performance.md](performance.md) reference:

- **LCP < 2.5s** — directly affects search ranking
- **INP < 200ms** — responsive sites rank higher
- **CLS < 0.1** — stable pages rank higher
- Mobile performance matters more than desktop for SEO (Google uses mobile-first indexing)
- Use PageSpeed Insights to check the "Origin Summary" — this shows site-wide performance in Google's CrUX dataset

---

## SEO Pre-Launch Checklist

- [ ] Every page has a unique `<title>` tag (50–60 chars)
- [ ] Every page has a unique meta description (150–160 chars)
- [ ] Every page has Open Graph tags (title, description, image, URL)
- [ ] Every page has a canonical URL
- [ ] Twitter Card tags present on all pages
- [ ] Structured data (JSON-LD) on homepage (Organization + WebSite)
- [ ] Structured data on relevant pages (BreadcrumbList, LocalBusiness, Product, etc.)
- [ ] `sitemap.xml` generated and submitted to Google Search Console
- [ ] `robots.txt` configured correctly
- [ ] Heading hierarchy is semantic (one H1, no skipped levels)
- [ ] All meaningful images have descriptive alt text
- [ ] Page loads under 2.5s LCP on mobile
- [ ] No broken links (run a link checker before launch)
- [ ] HTTPS enabled and HTTP redirects to HTTPS
- [ ] Mobile-friendly (passes Google Mobile-Friendly Test)
