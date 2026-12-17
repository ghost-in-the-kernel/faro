# Automated site review: faro.ai

45 pages of `https://faro.ai` (and 1 address that answered an error), read on 2026-12-17 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (2)

Each of these links answered an error or did not answer. A person is to look at every one, whatever the site means by it: nothing here is cleared by a rule. A link leaves this list only when the team lists it, with the status it answers, in the suite's expected-links block.

- `/why-faro` answered 500; linked from /, /terms-of-use, /newsroom, /blog/the-next-chapter-of-digital-clinical-development-what-we-heard-from-industry-leaders, /study-design and 40 more; broken; in the menu Why Faro (SITE-02)
- `https://farohealth.com/company/trust-center/` answered 404; linked from /blog/faro-health-achieves-iso-27001-certification-raising-the-bar-on-security; broken (SITE-33)

**2 major, 4 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 37 ran on this crawl; 4 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 104 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (4 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 62 addresses. 0 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/blog/*` 48 listed, 32 read, 16 linked but not read, 0 not seen
- `/*` 11 listed, 11 read, 0 linked but not read, 0 not seen
- `/newsroom/*` 2 listed, 2 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-02 1 broken link: the site links to an address that answers an error

**Why it matters.** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix.** Point each link at a page that exists, or bring the page back \(or redirect its old address to where it went\).

<details open>
<summary>1 link</summary>

- `/why-faro` answered 500; linked from /, /terms-of-use, /newsroom, /blog/the-next-chapter-of-digital-clinical-development-what-we-heard-from-industry-leaders, /study-design and 40 more; in the menu Why Faro

</details>

## major SITE-33 1 link to another site leads nowhere: the page is gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>1 link</summary>

- `https://farohealth.com/company/trust-center/` answered 404; linked from /blog/faro-health-achieves-iso-27001-certification-raising-the-bar-on-security

</details>

## minor SITE-04 6 different pages share one title

**Why it matters.** Search results, bookmarks and browser tabs show the title: pages that share one can't be told apart, and a page without one shows its address.

**Likely fix.** Give each page a title of its own that names what it shows \(in a single-page app, set it on each route\).

<details open>
<summary>6 pages</summary>

- `/` titled \`Faro \| The AI Platform for Clinical Development\`, shows \`The AI platform for accelerated clinical development\`
- `/blog/automating-clinical-trials-with-ai` titled \`Faro \| The AI Platform for Clinical Development\`, shows \`Automating Clinical Trials With AI\`
- `/blog/faro-named-finalist-in-2026-fierce-ai-innovation-awards` titled \`Faro \| The AI Platform for Clinical Development\`, shows \`Faro Named Finalist in 2026 Fierce AI Innovation Awards\`
- `/blog/faro-live-at-dpharm-2026-agentic-ai-as-a-design-partner` titled \`Faro \| The AI Platform for Clinical Development\`, shows \`Faro live at DPHARM 2026: Agentic AI as a Design Partner\`
- `/blog/how-pharma-can-match-its-ai-speed-with-smarter-risk-management` titled \`Faro \| The AI Platform for Clinical Development\`, shows \`How Pharma Can Match Its AI Speed With Smarter Risk Management\`
- `/blog/how-ai-is-replacing-the-microsoft-word-protocol` titled \`Faro \| The AI Platform for Clinical Development\`, shows \`How AI is Replacing the Microsoft Word Protocol\`

</details>

## minor SITE-15 1 page has no main heading; 1 page has several main headings \(h1\)

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details open>
<summary>2 pages</summary>

- `/newsroom` no h1 with words shown
- `/blog/faro-live-at-dpharm-2026-agentic-ai-as-a-design-partner` 2 h1: \`Faro live at DPHARM 2026: Agentic AI as a Design Partner\`, \`Faro Heads to DPHARM 2026: Two Sessions on Structured Protocols and Agentic AI\`

</details>

## minor SITE-41 1 form field on 1 page has no visible label, only a placeholder

**Why it matters.** A screen reader reads the placeholder out, so the field is named; but the placeholder vanishes once typing starts, so a visitor who looks back cannot see what the field was for, and placeholder text is often too faint to read. Accessibility audits flag it.

**Likely fix.** Give each field a visible \<label for="its id"\>; keep the placeholder, if at all, as an example of what to type.

<details open>
<summary>1 form field</summary>

- `/blog` \`\<input type="text"\>\`

</details>

## minor SITE-28 The sitemap lists 1 address that is broken or moved

**Why it matters.** A sitemap tells search engines every page to index, and how fresh each is; without one they find pages only by following links, and one listing wrong addresses spends their visits on errors.

**Likely fix.** Correct the sitemap: leave out each address that answers an error, and list each one that redirects at its final address \(a sitemap a site builder or CMS writes is rebuilt from its pages: fix the page, or its setting\).

<details open>
<summary>1 address</summary>

- `/sitemap.xml` lists /why-faro, which answers an error

</details>

## minor SITE-24 3 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Content-Security-Policy.

<details open>
<summary>3 missing headers</summary>

- `/` no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- `/` no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)
- `/` no page of the site sends X-Content-Type-Options: nosniff \(without it, a browser may guess a file's type from its content\)

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## info SITE-39 2 links to other sites did not answer the crawler: unconfirmed \(many sites block automated visitors\); open each in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>2 links</summary>

- `https://www.unite.ai/patrick-leung-cto-of-faro-health-interview-series/` answered 520, asked twice; linked from /newsroom
- `https://theconferenceforum.org/conferences/disruptive-innovations-us/overview/` answered 530, asked twice; linked from /blog/faro-health-inc-recognized-as-winner-of-dpharm-idol-disrupt-at-the-13th-annual-dpharm

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
