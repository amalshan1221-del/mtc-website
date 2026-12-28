# Content Guide

How to update the MTC website.

## Text

Each text is written twice, in English and Arabic. Always update both.

```html
<h2>
  <span lang="en">Company news</span>
  <span lang="ar">أخبار الشركة</span>
</h2>
```

Form hints and other attributes use `data-ar-…` for the Arabic version, for example `data-ar-placeholder`.

## Products

`assets/js/products-data.js` is generated from the product spreadsheet. Do not edit it by hand. Update the spreadsheet, then run the build script kept with it.

Categories: `beverages`, `confectionery`, `rice-grains`, `edible-oils`, `canned`, `dairy`, `spices`, `household`, `foodstuffs`, `frozen`.

## Brands

Everything is in `assets/js/brands-data.js`.

- **Directory:** add the brand name to its category list.
- **Featured logo:** save a PNG on a white background, about 640 px wide, in `assets/img/brands/`, then add it to `featured`.

The homepage logo slider is in `index.html`, in the *Brands* section.

## News

In `news.html`, copy one `<article class="news-card">` block, place it first and update its text. Update the three news cards in `index.html` to match.

## Branches

In `network.html`, copy one `<div class="branch">` block and update it. Adjust the "+9" card and the branch list in `contact.html`.

## Contact details

| Detail | Where |
|---|---|
| WhatsApp number and email | Top of `assets/js/main.js`, and all HTML pages |
| Phone number | All HTML pages |
| Address and working hours | `contact.html`, `index.html` and the page footers |

## Images

| Type | Shape | Recommended size |
|---|---|---|
| Page photos | 3:2 | 1600 px wide, JPG, under 300 KB |
| Category photos | 5:4 | 1600 px and 800 px wide, WebP |
| Brand logos | Any | About 640 px wide, PNG on white |

To replace an image, use the same file name and no code needs to change.

## Colours

Brand colours are defined at the top of `assets/css/style.css`.

| Colour | Value |
|---|---|
| Green | `#187043` |
| Dark green | `#0E4D2F` |
| Gold | `#C19A48` |
| Charcoal | `#1F2933` |
