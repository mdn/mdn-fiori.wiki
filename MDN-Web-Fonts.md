Web fonts make up the bulk of the weight for the MDN site (70% of the weight for the /en-US/ pages) and contribute to slowing the page down in less than ideal connection scenarios.

## Quick Summary of Ideas to Consider
1. Remove Open Sans and replace it with a system font ([More details](https://github.com/mdn/mdn-fiori/wiki/_new#using-a-system-font))
2. Alternatively, remove the italic versions of both Zilla Slab and Open Sans ([More details](https://github.com/mdn/mdn-fiori/wiki/_new#font-synthesis))

So, we did a little digging to see if we can reduce the number of web fonts being used. We'll also be doing subsetting and a few other optimizations to reduce the performance impact, but first we wanted to see if we could eliminate a few of the files altogether.

## What's Being Used
Currently the `/en-US/` version of the pages loads 6 font files:

1. Zilla Slab (67.4kb)
2. Zilla Slab Bold (67.1kb)
3. Zilla Slab Italic (62.0kb)
4. Open Sans (46.5kb)
5. Open Sans Italic (55.9kb)
6. Open Sans Semibold (47.0kb)

Here's how they're being used in various parts of the home and article pages.

### Header
![](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/55c669a0-e2dd-46a5-8832-720e5583181f)

### Footer
![](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/e134fceb-2321-4839-b3c7-73d330d6ca8c)

### Homepage
![](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/4626fb6d-c929-4ad4-aafe-afcb68c21131)

### Article
![](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/04785156-dabb-4783-bc60-94cdf1d5f2f0)
![](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/2b801031-82fc-4187-ae38-37b17d7705ed)

## Using a system font
Zilla Slab is integral to branding. It's used in the logo and gives MDN a distinctive character. Removing it doesn't seem like the right decision.

Open Sans feels significantly less important to branding. After playing around with [Font Style Matcher](https://meowni.ca/font-style-matcher/), it looks like Verdana may be the most seamless replacement.

![Screenshot of Font style matcher comparison of Verdana and Open Sans](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/fedf1437-2ef2-4e09-b7ea-a8f7807e92ad)

Here's a side-by-side shot of the JavaScript page with Verdana (left) and Open Sans (right).

![Screenshot of MDN JavaScript page using Verdana (left) and Open Sans (right)](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/81e62028-340d-413d-9e74-0466c06dfa02)

## Verdana

## Font Synthesis
To get an idea of how well various browsers will synthesize each font (if a variant is removed), we fired up a simple test page. The test page had two iframes, side by side. The first iframe included all the font variants currently used (regular, italic and bold). The second iframe included only the regular font variant for both Zilla Slab and Open Sans, and then let the browser synthesize italic and bold.

It appears the italic versions of the fonts synthesize much better than the bold versions in Chrome. The other browsers tested did admirably for both bold and italic.

### Chrome
![Screenshot of font synthesis test in Chrome](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/1e4b9d71-f470-4153-ba4f-88c59ca6e93f)

### Safari
![Screenshot of font synthesis test in Safari](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/fdea4e83-2eb6-465c-b663-71b6b26cba74)

### Firefox
![Screenshot of Font Synthesis test in Firefox](https://images.zenhubusercontent.com/5a0ca0078a75884b908794ed/4a450878-71f3-4f09-9399-12f9570811d7)