# SkinDecoded v2 starter website

A responsive, static website for beginner-friendly, science-led skincare education.

## Files
- `index.html` — complete single-page website with responsive navigation, ingredient lookup and beginner routine builder.
- `PUBLISHING-PLAN.md` — positioning, revenue model, first 10 article briefs, 4-week schedule and launch checklist.

## Run locally
Open `index.html` in a browser. No build tools or paid software are required.

## Before publishing
1. Check that the SkinDecoded name is available and does not conflict with existing brands or trademarks.
2. Replace `hello@skindecoded.example` with a real contact address.
3. Add appropriate Privacy, Terms, Contact and editorial policy pages before collecting personal data or adding analytics/newsletter forms.
4. Fact-check and add reliable references to every educational article before publishing it as editorial content.
5. No affiliate links are live. Apply to a programme, obtain approval, add the actual tracking URL, and clearly label the related content and links **Ad** before a reader engages with them.

## Free static hosting
GitHub Pages can publish static HTML, CSS and JavaScript from a GitHub repository. Create a repository, upload the contents of this folder (with `index.html` at the repository root), then enable Pages in repository settings. GitHub Pages sites are publicly accessible, so do not upload private data. See https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages and https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site.

This is a front-end prototype, not a live hosted website, email collection system or affiliate account. The routine builder is educational only and does not diagnose or provide medical advice.

## Adding approved affiliate offers
In `index.html`, find `const affiliateOffers=[];`. After a programme approves the site, add objects in this shape (replace all example values with real, verified information):

```js
const affiliateOffers = [
  {
    title: "Verified product name",
    description: "Short factual description based on checked product information.",
    retailer: "Retailer name",
    url: "https://your-approved-tracking-url.example"
  }
];
```

The site renders each offer with an **Ad** label and `rel="sponsored nofollow"`. Do not add ordinary product URLs and imply they are affiliate links; only use the tracking URLs supplied by the programme after approval. Check current programme terms and product information before publishing.
