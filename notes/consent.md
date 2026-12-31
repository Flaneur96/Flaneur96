[← Damian Januszyk](../README.md)

# Which tags fire before the first click?

An analytics audit can miss the most interesting part of a page load. By the time the consent banner appears, the browser may already have sent several requests.

In [Analytics Crawler](https://github.com/Flaneur96/analytics-crawler/blob/main/src/crawler.js), the order of operations matters. Start listening before navigating to the page.

## A small Playwright experiment

Here’s a minimal JavaScript example for a page you control. It records only the phase and the destination host. Use the actual button label from your test page.

```js
import { chromium } from 'playwright';

const browser = await chromium.launch();
try {
  const page = await browser.newPage();
  let phase = 'initial load';
  const events = [];

  page.on('request', request => {
    const { hostname } = new URL(request.url());
    if (hostname) events.push({ phase, hostname });
  });

  await page.goto(process.env.TEST_URL);
  const accept = page.getByRole('button', { name: 'Accept all', exact: true });
  await accept.waitFor({ state: 'visible' });
  await page.waitForTimeout(3000);
  phase = 'consent interaction';
  await accept.click();
  await page.waitForTimeout(3000);

  console.table(events);
} finally {
  await browser.close();
}
```

The two three-second windows are observation periods. They can miss delayed requests. The second phase starts immediately before the click so it includes requests triggered synchronously by the button.

## Reading the result

An early request to an analytics host is a lead. It might carry a consent state, fetch a script or send a measurement event. The hostname alone can’t distinguish those cases.

For a second run, use a fresh browser context and choose the rejection option. Compare the events and consent signals in both runs. Reusing the first session can silently turn the second test into a visit from a returning user.
