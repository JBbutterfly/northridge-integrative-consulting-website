# AI visibility audit: northridgeintegrative.solutions

Audited December 26, 2026. Scope: live site, this repo, public DNS, and web search spot checks.
Status: findings below describe the site as audited. First-round fixes are on the branch `claude/ai-visibility-audit` and are not live.

## Update: what the branch changes

| Finding | Status on the branch |
|---|---|
| 1. Dead domain | Fixed. `.solutions` is the current address. A move to `.com` is planned for next year |
| 2. Missing offers | Fixed. Small business focus, training formats, custom builds, knowledge management |
| 4. Privacy page | Corrected. Three `[JEFF: ...]` placeholders remain |
| 5. Structured data | Added: business, founder, website, four services |
| 6. Page tags | Fixed, with a new social sharing image |
| 7. Internal files | Blocked with `staticwebapp.config.json`, tested in the Azure emulator |
| 8. Entity details | Legal name added to the footer and structured data. Phone removed at the owner's request, email is primary. No profiles exist yet |
| 9. Questions | Seven added. No `FAQPage` markup, since Google no longer shows it |
| 12, 13. Source note, em dashes | Removed |
| 3, 10, 11, 14 | Open: accounts, separate service pages, `www`, `llms.txt` |

**When the domain changes:** update the canonical, Open Graph, JSON-LD, robots.txt, and sitemap addresses together, then permanently redirect every old `.solutions` address to its `.com` match. Keep the old domain registered.

## The short version

AI crawlers can already get in, and all of the main text is readable without JavaScript. Two things hold the site back:

1. **The site tells search engines it lives somewhere else.** `robots.txt` and `sitemap.xml` point to `www.northridgeintegrative.com`, which does not resolve.
2. **The site does not say what you sell.** Deep dive training and custom builds are missing, Power Platform gets one passing mention, and there is no structured data on any page.

Nobody can make an AI tool recommend a business. This work makes the site easy to find, read, and describe correctly.

## How the site is built

| Item | Finding |
|---|---|
| Framework | None. Plain HTML, CSS, and one small script for the mobile menu |
| Build command | None. Files are served as they are |
| Hosting | Azure Static Web Apps |
| Deploy | GitHub Actions. Every push to `main` goes live |
| Pull requests | Opening one to `main` also runs the deploy workflow, which normally creates a separate public preview URL |
| Pages | `index.html`, `privacy.html`, `404.html` |
| Repo and live site | `index.html` and `privacy.html` match the live site exactly |

**Everything in the repo root gets published.** `https://northridgeintegrative.solutions/DEPLOY.md` is live now, and this `docs/` folder would be too after a merge. Fix 7 covers it.

## Ranked findings

Impact: High = blocks discovery or states something wrong. Medium = weakens how well the site is understood. Low = worth doing, not urgent.
Effort: Small = under an hour. Medium = a set of edits or a page rewrite. Large = new pages.

| # | Finding | Impact | Effort | Evidence |
|---|---|---|---|---|
| 1 | Sitemap and robots.txt point to a dead domain | High | Small | Well supported |
| 2 | Core offers missing or vague in the copy | High | Medium | Well supported |
| 3 | Business not found in web search spot checks | High | Medium, mostly your accounts | Well supported |
| 4 | Privacy page has public TODOs and a wrong statement | High | Small, needs your facts | Accuracy issue |
| 5 | No structured data | Medium | Small | Supported for search, unproven for AI answers |
| 6 | Title, description, canonical, and Open Graph gaps | Medium | Small | Well supported |
| 7 | Internal files are published | Medium | Small | Housekeeping |
| 8 | Entity details are incomplete or split | Medium | Small, needs your facts | Reasonable practice |
| 9 | No visible questions and answers | Medium | Medium | Content helps, special FAQ treatment does not |
| 10 | One page covers every service | Medium | Large | Well supported if each page has real content |
| 11 | `www` address does not resolve | Low | Small, DNS | Well supported |
| 12 | Unfinished note in public page source | Low | Small | Housekeeping |
| 13 | Em dashes in site copy | Low | Small | Your style rule |
| 14 | No `llms.txt` | Low | Small | Speculative |

### 1. Sitemap and robots.txt point to a dead domain

- `robots.txt` lists `https://www.northridgeintegrative.com/sitemap.xml`. Both sitemap entries use that domain too.
- `www.northridgeintegrative.com` does not exist in DNS. `northridgeintegrative.com` has mail records (Microsoft 365) but no website address.
- **Fix:** use `https://northridgeintegrative.solutions/` everywhere. Later, you could redirect the `.com` to the site. That is a DNS change and needs your OK.

### 2. Core offers missing or vague

| Offer | On the site today |
|---|---|
| Microsoft 365 and Copilot training | One card, titled "Workforce Development" |
| Copilot adoption | "Copilot readiness and rollout", titled "AI Enablement" |
| AI workflow consulting | Not named. Closest: "Custom agents and prompt libraries" |
| Power Platform | One mention in "Process Optimization", one in your bio |
| Custom builds | Not mentioned |
| Deep dives (2 to 4 hours, one app or workflow) | Not mentioned. The site says "short sessions" |

How the page answers a buyer's basic questions:

| Question | Answered? |
|---|---|
| Who is it for? | Only "organizations". No size, industry, or role |
| What is the result? | Partly. Runbooks and handoff are clear. Service outcomes are general |
| Where do you work? | Yes, by region: Northwest Indiana and Chicagoland. No counties or towns, and on-site or remote is not stated |
| How do I get started? | Yes. Booking form, phone, and email |
| What does it cost? | No |

The H1, "Operational excellence, built on the tools you already own," never says Microsoft 365, training, or consulting.

There are good quotable lines already, such as "The person who scopes the work is the person who does it." What is missing is plain fact. Example using only what you have told me: "A deep dive is a 2 to 4 hour hands-on team session focused on one app or workflow."

- **Fix:** add a plain sentence saying who, what, and where near the top. Rename or subtitle the cards with words buyers use. Add deep dives and custom builds. Keep the current headline and voice.

### 3. Business not found in web search spot checks

One search tool, one run each, December 26, 2026. Results vary by run and by tool, so treat this as a snapshot, not a ranking. I did not test inside ChatGPT, Perplexity, Copilot, or Google AI Overviews.

| Search | NorthRidge appeared? | What came back |
|---|---|---|
| "NorthRidge Integrative Consulting" Indiana | No | Other Northridge firms, a high school, a health practice |
| Microsoft Copilot training consultant northwest Indiana | No | National trainers and universities. No clearly local provider |
| Hands-on Microsoft 365 and Power Platform training near Valparaiso | No | Microsoft, State of Indiana, and national trainers |
| Site address plus your name and town | No | Unrelated consultants |

Two things to take from this. The name is crowded, so always use the full name. The local results also looked thin, with no clear Northwest Indiana provider.

- **Fix (yours, in your accounts):** verify the site in Google Search Console and Bing Webmaster Tools, then submit the sitemap. Check that the site is included in Google's generative AI features in Search Console. Claim or complete a Google Business Profile and LinkedIn company page with matching details. Verification may need a DNS record, so I will ask first. I could not see whether any of these already exist.

### 4. Privacy page problems

- Three public TODO notes: effective date, hosting provider and log retention, and legal entity or jurisdiction.
- It says "Book a consultation" opens your email app. That was true on the privacy and 404 pages, but the same button on the home page opens a Microsoft Form, so those submissions go to Microsoft Forms.
- **Fix:** correct the form statement and replace the TODOs with your facts. Consider a legal read, since this is a policy.

### 5. No structured data

- No JSON-LD on any page.
- **Fix:** one connected block on the home page: `LocalBusiness` (schema.org has deprecated the general `ProfessionalService` type), `Person` for you as founder, and a `Service` for each offer shown on the page. Only mark up facts that are visible and true.
- **Honest limit:** Google says structured data is not required for its AI features and there is no special markup for them. The case for it is clear facts and normal search, not a promised AI boost.

### 6. Page basics

| Check | Home | Privacy | 404 |
|---|---|---|---|
| Title length | 94 characters, likely cut off | 50, fine | 50, fine |
| Description | 184 characters, likely cut off | 53, fine | None, fine |
| Canonical | Missing | Missing | Not needed |
| Open Graph | Missing | Missing | Not needed |
| One H1 | Yes | Yes | Yes |
| Alt text | Present. Decorative images correctly left blank | Same | Same |

Heading order is sound. The home page answers at both `/` and `/index.html`, and `/privacy` and `/privacy.html` both work, so canonical tags are useful. With no Open Graph tags, shared links have no controlled title or image.

### 7. Internal files are published

- `DEPLOY.md` is publicly reachable on the live site.
- **Fix:** return 404 for `/docs/*` and `/DEPLOY.md` with an Azure `staticwebapp.config.json` file in the repo. This is a hosting setting, so it needs your OK. The GitHub repo is also public, so anything pushed there can be read by anyone.

### 8. Entity consistency

| Detail | Finding |
|---|---|
| Name | "NorthRidge" spelled the same everywhere. No "Northridge" found |
| Legal name | "LLC" appears nowhere |
| Phone and email | Same everywhere |
| Domain | Email uses `.com`, website uses `.solutions`. Workable, but it splits the identity |
| Location | "Westville, Indiana" is consistent. "Office: By appointment" gives no address |
| Your role | "Founder" and "Owner & Head Consultant" both used. Fine, but pick one for profiles |
| Profiles | No links to LinkedIn or any other profile |

- **Fix:** put the legal name in the footer once, and link official profiles from the page and the structured data.

### 9. No visible questions and answers

- **Fix:** add a short FAQ with questions buyers ask: who it is for, what a deep dive is, where you work, whether you need Copilot licenses first, and how to start.
- Google stopped showing FAQ rich results in May 2026. Do this for readers. `FAQPage` markup is optional and low value.

### 10. One page covers every service

All services share one page, so there is no specific page to link to or cite for "Copilot training" or "Power Platform."

- **Fix (second phase):** add pages only where you have real detail. Suggested order: Copilot and Microsoft 365 training with deep dives, Power Platform and custom builds, then AI workflow consulting. Thin pages would not help.

### 11 to 13. Smaller items

- **11:** `www.northridgeintegrative.solutions` does not resolve. Fixing it means DNS and Azure changes, so your OK first.
- **12:** a source comment on the home page says the "how we work" steps are "DRAFTED, not sourced from any approved copy." Please confirm that section is accurate so I can remove the note.
- **13:** em dashes appear in all three pages (13, 6, and 2). I would replace them while editing copy.

### 14. No llms.txt

Returns 404 today. See the speculative section below. My recommendation is to skip it for now.

## What already works

- **Crawler access.** `User-agent: *` with `Allow: /` covers every bot, with no blocks by name.
- **No JavaScript needed.** All main text is in the HTML. With JavaScript off, only the mobile menu button stops working, and the footer links still cover it.
- **HTTPS.** Plain HTTP redirects, and missing pages return a real 404.

| Bot | Purpose | robots.txt | Test request |
|---|---|---|---|
| OAI-SearchBot | ChatGPT search | Allowed | 200 |
| ChatGPT-User | Fetches when a user asks. May not follow robots.txt | Allowed | 200 |
| GPTBot | OpenAI training | Allowed | 200 |
| PerplexityBot | Perplexity search | Allowed | 200 |
| ClaudeBot | Anthropic training | Allowed | 200 |
| Claude-SearchBot | Claude search | Allowed | 200 |
| Claude-User | Fetches when a user asks | Allowed | 200 |
| Bingbot | Bing and Copilot | Allowed | 200 |
| Googlebot | Google Search, including AI Overviews | Allowed | 200 |
| Google-Extended | Control token for Google AI use, not a separate crawler | Allowed | Not applicable |

The test requests used each bot's name from a cloud server. They show no blocking by name, but cannot prove how the host treats the real bots' addresses.

**Your choice:** GPTBot and ClaudeBot are for training. You can block them and still allow the search bots. I would leave them open, since this is public marketing copy.

## What is proven and what is not

**Well supported (vendor documentation or basic search practice)**

- Let search bots in. OpenAI says sites that block OAI-SearchBot will not be shown in ChatGPT search answers.
- Be indexed. Google requires a page to be indexed and eligible for a snippet before it can appear in AI features.
- Give correct sitemap and canonical URLs, readable HTML, and clear, useful content.
- Keep a complete Google Business Profile. Google says it can help visibility in both AI responses and search.

**Reasonable, but the AI benefit is not proven**

- Structured data as an aid to AI answers.
- Question and answer formatting, and short quotable facts. Google says no special writing style is needed.
- Matching business details across the web, as a way to help tools tell you from other Northridge firms.

**Speculative**

- `llms.txt`. Google says it is not needed and Search ignores it. An Ahrefs study of 137,000 sites found 97% of these files got no requests in May 2026. I found no statement from OpenAI, Anthropic, or Google that they use it for search.
- Any "AI visibility score," or a promise of placement in AI answers.

**Do not do**

- Hidden text, instructions aimed at AI tools, fake reviews, or made-up credentials.

## Recommended first round

1. Correct the domain in `robots.txt` and `sitemap.xml` (finding 1).
2. Add canonical and Open Graph tags, and shorten the home title and description (6).
3. State who, what, and where, and add deep dives, Power Platform, and custom builds (2, 13).
4. Add JSON-LD that matches the visible copy (5, 8).
5. Correct the privacy page (4).
6. Add a short FAQ (9).
7. Block internal files from the public site and remove the source note (7, 12).

Separate service pages (10) would be round two. Findings 3 and 11 need your accounts or DNS.

## What I need from you

1. Is `northridgeintegrative.solutions` the permanent address? I recommend yes.
2. Who do you serve: company size, industries, or roles?
3. Which counties or towns should be named, and do you work on site, remotely, or both?
4. What are examples of custom builds you are happy to describe publicly?
5. Is the four-step "how we work" section accurate?
6. Privacy page: effective date and jurisdiction.
7. Links to your LinkedIn profile, company page, and Google Business Profile, if they exist.
8. Do you want to publish any pricing? Optional.

Anything unanswered becomes a marked `[JEFF: ...]` placeholder on the branch. Those must be filled before merging, because a merge goes live.

## Method and limits

Steps: read the repo and deploy workflow, compare it with the live HTML, request the site under each bot's name, load the page with JavaScript off, check DNS, extract page tags and headings, run search spot checks, then check claims against vendor documentation.

Not checked: Search Console, Bing Webmaster Tools, Google Business Profile, server logs, page speed, or live answers inside each AI product.

## Sources

- OpenAI crawlers: https://developers.openai.com/api/docs/bots
- Perplexity crawlers: https://docs.perplexity.ai/guides/bots
- Anthropic crawlers: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Google crawlers: https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers
- Google, optimizing for generative AI features: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google, FAQ rich result removal: https://developers.google.com/search/docs/appearance/structured-data/faqpage
- Ahrefs llms.txt study (vendor research): https://ahrefs.com/blog/llmstxt-study/
