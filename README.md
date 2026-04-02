# claude-skill-read-url

A Claude Code skill that reads and summarizes web pages using Playwright headless browser.

## What it does

`/read-url <url>` fetches a web page using a headless Chromium browser (via Playwright), extracts the main content, and provides a structured summary.

### Supported platforms

- **WeChat articles** (`mp.weixin.qq.com`) — full JS-rendered content extraction
- **Zhihu** (`zhihu.com`) — questions and posts
- **Generic web pages** — uses `<article>`, `<main>`, or `<body>` selectors

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- Node.js 18+
- Playwright (`npm install playwright`)

## Installation

### Option 1: Clone to personal skills directory

```bash
git clone https://github.com/BitTheDust94/claude-skill-read-url.git
cp -r claude-skill-read-url/read-url ~/.claude/skills/
```

### Option 2: Add as project skill

```bash
git clone https://github.com/BitTheDust94/claude-skill-read-url.git
cp -r claude-skill-read-url/read-url .claude/skills/
```

## Usage

```
/read-url https://mp.weixin.qq.com/s/example-article
/read-url https://www.zhihu.com/question/123456
/read-url https://example.com/blog/post
```

## How it works

1. Launches headless Chromium via Playwright
2. Navigates to the URL and waits for content to load
3. Uses platform-specific CSS selectors to extract title, author, and body
4. Summarizes the content in the article's language

## License

MIT
