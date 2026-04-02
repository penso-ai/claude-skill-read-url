---
name: read-url
description: Fetch a web page (WeChat articles, Zhihu, blogs, etc.) using Playwright headless browser and summarize the content. Use when the user shares a URL and asks to read or summarize it.
argument-hint: "<url>"
allowed-tools: "Bash, Read"
---

## Purpose

Read and summarize web page content using Playwright in headless mode. Supports JavaScript-rendered pages like WeChat public account articles, Zhihu, and other modern web pages.

## Instructions

When the user provides a URL via `$ARGUMENTS`:

### Step 1 — Locate Playwright

Find a working Playwright installation. Try these in order:

```bash
node -e "require('playwright')" 2>/dev/null
```

If not found, try common project directories that may have Playwright installed. If still unavailable, install it:

```bash
cd /tmp && npm install playwright 2>/dev/null
```

### Step 2 — Fetch the page

Run the following Node.js script via Bash, replacing `TARGET_URL` with the user's URL:

```javascript
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage();
  await page.goto('TARGET_URL', { waitUntil: 'networkidle', timeout: 30000 });

  const url = page.url();

  // Platform-specific selectors
  let title = '', author = '', content = '';

  if (url.includes('mp.weixin.qq.com')) {
    // WeChat article
    title = await page.textContent('#activity-name').catch(() => '');
    author = await page.textContent('#js_name').catch(() => '');
    content = await page.textContent('#js_content').catch(() => '');
  } else if (url.includes('zhihu.com')) {
    // Zhihu
    title = await page.textContent('.QuestionHeader-title').catch(() => '')
         || await page.textContent('.Post-Title').catch(() => '');
    author = await page.textContent('.AuthorInfo-name').catch(() => '');
    content = await page.textContent('.RichContent-inner').catch(() => '');
  } else {
    // Generic: try common selectors
    title = await page.title();
    author = await page.$eval('meta[name="author"]', el => el.content).catch(() => '')
          || await page.$eval('[rel="author"]', el => el.textContent).catch(() => '');
    content = await page.textContent('article').catch(() => '')
           || await page.textContent('main').catch(() => '')
           || await page.textContent('body').catch(() => '');
  }

  console.log('=== TITLE ===');
  console.log((title || '').trim());
  console.log('=== AUTHOR ===');
  console.log((author || '').trim());
  console.log('=== CONTENT ===');
  // Limit to 15000 chars to avoid overwhelming context
  console.log((content || '').trim().substring(0, 15000));

  await browser.close();
})();
```

**IMPORTANT**: Always use `headless: true`. Never use `--headed` mode.

### Step 3 — Summarize

Summarize the fetched content. Structure:

1. **Title + Source** (author/publication, date if available)
2. **Core argument / theme** in 1-2 sentences
3. **Key points** as a numbered list (3-6 items)
4. **Conclusion / takeaway**

Match the language of the article (Chinese article = Chinese summary, English = English).

### Error handling

- If Playwright is not available and cannot be installed, fall back to `curl` and extract text, but warn that JS-rendered content may be missing.
- If the page fails to load, report the error clearly.
- If content is empty, try waiting longer or using alternative selectors.
