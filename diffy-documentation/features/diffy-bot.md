---
description: "What the Diffy bot is, what it does on your site, and how to identify or allow it."
---

# Diffy bot

Diffy is a visual regression testing service. To compare versions of a website, Diffy runs screenshot workers: headless browsers that open web pages and take full-page screenshots. This page explains how that bot works so site owners and network providers can identify its traffic.

### What the bot does

The Diffy bot opens pages that a Diffy customer has added to their project. For each page it:

1. Loads the page in a headless browser (Chrome or WebKit) at each configured screen width (breakpoint).
2. Waits for the page to render, including JavaScript, CSS, fonts and images.
3. Takes a full-page screenshot.

Diffy then compares these screenshots with earlier screenshots or with screenshots of another environment (for example, production versus staging) and shows the customer what changed visually.

The bot does not submit forms, buy anything, or change content. It only collects screenshots, and the screenshots are visible only to the customer who owns the project.

### Which sites it visits

The bot visits only URLs that a Diffy user has added to their own project, typically their own websites or their clients' websites. It does not crawl the web, index content, or collect data for search engines or AI training.

### When it runs

Screenshots are taken only when a project owner triggers them:

* **Manually** from the Diffy dashboard.
* **On a schedule** that the project owner sets, for example every few hours, daily, or on specific days.
* **From automation**, such as CI/CD pipelines (GitHub Actions, GitLab CI, CircleCI, Jenkins), the [Diffy CLI](https://github.com/DiffyWebsite/diffy-cli) or the Diffy API, usually after a deployment.

### Load on your site

Each run loads every configured page once per breakpoint. Project owners can limit the number of workers that hit their site at the same time, so a run does not overload it.

### How to identify the bot

Every screenshot request includes `DiffyBot/1.0` in the `User-Agent` header, even when a project owner sets a custom browser string. To verify a request from Diffy's infrastructure, look for that token and confirm the [source IP address](#source-ip-addresses) appears in Diffy's published list.

This is the default `User-Agent` header.

```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 DiffyBot/1.0 (+https://docs.diffy.website/features/diffy-bot)
```

See [HTTP headers](http-headers.md) to test device-specific layouts or exclude Diffy from analytics.

### Source IP addresses

The address your site sees depends on the setting under **Project Settings > Advanced > Optimization > IP address**. The [IP list in JSON format](https://diffy.website/ips.json) includes both the screenshot workers and Diffy's single-IP proxy. Use it for automated checks.

#### No proxy

A Diffy screenshot worker connects directly to your site. Different screenshots can come from different workers.

| Worker IPv4 address | Worker IPv6 address |
| --- | --- |
| `94.130.201.185` | `2a01:4f8:13b:2297::2` |
| `136.243.60.238` | `2a01:4f8:212:1be3::2` |
| `136.243.57.253` | `2a01:4f8:212:18c9::2` |
| `142.132.196.22` | `2a01:4f8:261:3e6c::2` |
| `136.243.175.207` | `2a01:4f8:171:24ee::2` |
| `94.130.70.237` | `2a01:4f8:10b:3465::2` |
| `136.243.175.105` | `2a01:4f8:171:2468::2` |

#### Use our single IP address

Diffy routes screenshot requests through its proxy. Your site sees `138.201.56.149` over IPv4 or `2a01:4f8:172:1189::2` over IPv6.

#### Custom proxy

Your site sees the public IP address of the proxy you configured. That address may fall outside Diffy's published IP list.

### Allowing the bot

If you want to allow only one IPv4 and one IPv6 address in your CDN or firewall, [enable **Use our single IP address**](bypass-protection-cloudfront-akamai-incapsula/README.md) and allow the two proxy addresses above. For Cloudflare, see [Allow Diffy screenshots](bypass-protection-cloudfront-akamai-incapsula/bypass-cloudflare-protection.md).

### Contact

Diffy is operated by YG Technology Inc., Vancouver, Canada. If you have questions about Diffy bot traffic on your site, or want it to stop, email [info@diffy.website](mailto:info@diffy.website).
