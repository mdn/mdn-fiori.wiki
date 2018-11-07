As we look at adding a step in the build process to strip out unused CSS, we wanted to run a few tests to see the potential impact. We particularly wanted to see the impact on layout, as MDN spends a long time in the layout process. We built static versions of the forEach page, with different variations:

* Normal - https://developer.mozilla.org/static/layout-tests/normal.html
* Raw HTML - https://developer.mozilla.org/static/layout-tests/raw-html.html
* Unused CSS removed and remaining CSS inline - https://developer.mozilla.org/static/layout-tests/unused-css.html
* Inline JS removed - https://developer.mozilla.org/static/layout-tests/no-inline-js.html
* Inline JS and external JS removed - https://developer.mozilla.org/static/layout-tests/no-js.html

## Results
Those pages are being tested in SpeedCurve (https://speedcurve.com/mozilla-add-ons/mdn/favorite/?d=3&db=35630&de=1&ds=1) and we also fired them up in WebPageTest (https://www.webpagetest.org/video/compare.php?tests=181106_ZA_ac65faeaf2be486dd59f08f00ae3a6d4,181106_ES_558301cfb06dd439799257d33a6a5f31,181106_8M_1530ee5676b1a603df437619f80c70ee,181106_HA_ef0b67586077b6518ddb500f0c288e1a,181106_9W_dfb72cee2844883320fb14a580822fc2), with 3X throttling applied.

Removing unused CSS and inlining the remaining had the biggest impact on start render time (the video shows it well). This makes sense given that we're removing one critical request, as well as reducing some of the work the browser needs to do to perform layout.

In production, we may be able to see an even bigger improvement in start render if we inlined only the critical CSS for a given page, lazy-loading the rest in.

Removing unused CSS also had the biggest impact on layout reduction (outside of the raw HTML page of course). The normal version of the page spent 1.7s on the median performing layout during page load. The page with unused CSS spent 1.1s on the median (a 35% reduction).

It is worth noting that it was a slim win. The No JS (1.2s) and No Inline JS (1.3s) versions had similar timings.

More importantly, unused CSS did appear to have an impact on Time to Complete for JS Interactive Examples as well...improving that metric by 600ms (16%).

## Next Steps
* **Get a step for removing unused CSS into our build process.** There's definitely enough evidence to conclude that this optimization is worth pursuing.
* **Test each variation without the interactive example iframe** We can likely strip this out in WPT itself, or we can do a deploy of those versions.

## Suggestion for a possible way to attack the unused CSS problem

1. We have not inlined the locale CSS yet have we? We can probably also strip this down to only the locales we plan to support. I know there is a plan(maybe it has already been done) to strip down the number of locales we support.
2. Write a high level overview of our CSS and break into logical page components (~3-4 days work)
3. Define common page types along with three examples of each. (1 day)
4. Use dev tools to gather a initial example of unused CSS for each of the above pages (1 day)
5. Remove the first 60% of styles that looks to be the most impactful and safest
6. Deploy, test, gather data to determine impact
7. Remove another 20%
8. Repeat step 6
9. Remove remainder if possible
10. Repeat step 6