# Schema templates (JSON-LD)

Scaffolds for the schema types contentduo supports. Fill placeholders in `{curly braces}` from the brief and content-context.

## Article (always)

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "{exact title}",
  "description": "{meta description, 140-160 chars}",
  "datePublished": "{ISO 8601, today's date}",
  "dateModified": "{ISO 8601, today's date}",
  "author": {
    "@type": "Person",
    "name": "{author name from content-context.md}",
    "jobTitle": "{author credential from brief}",
    "url": "{author profile URL if available}"
  },
  "publisher": {
    "@type": "Organization",
    "name": "{site_name from content-context.md}",
    "logo": {
      "@type": "ImageObject",
      "url": "{publisher logo URL}"
    }
  },
  "image": "{hero image URL if exists}",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "{full URL of the published page}"
  },
  "wordCount": {actual count},
  "keywords": "{primary_keyword, 2-3 secondary keywords}"
}
```

## FAQPage (when FAQ block present)

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "{question 1 exact text}",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "{answer 1 exact text, 40-60 words}"
      }
    },
    {
      "@type": "Question",
      "name": "{question 2 exact text}",
      "acceptedAnswer": { "@type": "Answer", "text": "{answer 2}" }
    }
  ]
}
```

## Speakable (when Speakable blocks marked)

```json
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "speakable": {
    "@type": "SpeakableSpecification",
    "cssSelector": [
      ".speakable[data-speakable-id='block-1']",
      ".speakable[data-speakable-id='block-2']",
      ".speakable[data-speakable-id='block-3']",
      ".speakable[data-speakable-id='block-4']",
      ".speakable[data-speakable-id='block-5']"
    ]
  }
}
```

## HowTo (only when piece is genuinely procedural)

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "{procedure name}",
  "description": "{1 sentence}",
  "totalTime": "PT{X}M",
  "step": [
    {
      "@type": "HowToStep",
      "position": 1,
      "name": "{step 1 name}",
      "text": "{step 1 text}"
    },
    { "@type": "HowToStep", "position": 2, "name": "...", "text": "..." }
  ]
}
```

## Product + AggregateRating (ecomm profile)

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "{product name}",
  "description": "{product description}",
  "brand": { "@type": "Brand", "name": "{brand name}" },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "{rating}",
    "reviewCount": "{count}"
  },
  "offers": {
    "@type": "Offer",
    "price": "{price}",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock"
  }
}
```

## LocalBusiness / ProfessionalService (services profile)

```json
{
  "@context": "https://schema.org",
  "@type": "ProfessionalService",
  "name": "{business name}",
  "description": "{description}",
  "areaServed": ["{city}", "{region}"],
  "telephone": "{phone}",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "{street}",
    "addressLocality": "{city}",
    "addressRegion": "{state}",
    "postalCode": "{zip}",
    "addressCountry": "{country}"
  }
}
```

## Combining multiple schema types

When a piece needs Article + FAQPage + Speakable, wrap in `@graph`:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    { "@type": "Article", "@id": "{page-url}#article", ... },
    { "@type": "FAQPage", "@id": "{page-url}#faq", ... },
    { "@type": "WebPage", "@id": "{page-url}", "speakable": {...} }
  ]
}
```

## Validation

After producing schema.json, mentally validate:
- All required fields present
- Dates in ISO 8601
- URLs absolute (not relative paths)
- No trailing commas in JSON
- Word count is a number, not a string

If unsure, recommend the user run schema.json through Google's Rich Results Test (https://search.google.com/test/rich-results) before publishing.
