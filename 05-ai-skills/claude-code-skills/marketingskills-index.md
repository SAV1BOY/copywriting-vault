# Marketing Skills for Claude Code

> **Repository**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
> **Author**: Corey Haines ([@coreyhaines](https://corey.co)) -- Conversion Factory, Swipe Files, Magister
> **Stars**: 9,100+
> **License**: MIT
> **Skills**: 29 specialized marketing agent skills
> **Companion Guide**: [Coding for Marketers](https://codingformarketers.com)

---

## Overview

Marketing Skills is the most popular collection of AI agent skills for marketing tasks. Built for technical marketers and founders who want Claude Code (or similar AI coding assistants) to help with conversion optimization, copywriting, SEO, analytics, and growth engineering.

Each skill is a markdown file (SKILL.md) that gives AI agents specialized knowledge and workflows for specific tasks. When added to your project, Claude Code recognizes when you are working on a marketing task and applies the right frameworks and best practices automatically.

The `product-marketing-context` skill serves as the foundation -- every other skill checks it first to understand your product, audience, and positioning before doing anything.

---

## Installation

### Option 1: CLI Install (Recommended)

```bash
# Install all skills
npx skills add coreyhaines31/marketingskills

# Install specific skills
npx skills add coreyhaines31/marketingskills --skill page-cro copywriting

# List available skills
npx skills add coreyhaines31/marketingskills --list
```

This automatically installs to your `.claude/skills/` directory.

### Option 2: Claude Code Plugin

```bash
# Add the marketplace
/plugin marketplace add coreyhaines31/marketingskills

# Install all marketing skills
/plugin install marketing-skills
```

### Option 3: Clone and Copy

```bash
git clone https://github.com/coreyhaines31/marketingskills.git
cp -r marketingskills/skills/* .claude/skills/
```

### Option 4: Git Submodule

```bash
git submodule add https://github.com/coreyhaines31/marketingskills.git .claude/marketingskills
```

### Option 5: Fork and Customize

Fork the repository, customize skills for your needs, then clone your fork.

### Option 6: SkillKit (Multi-Agent)

```bash
npx skillkit install coreyhaines31/marketingskills
```

Works across Claude Code, Cursor, Copilot, and other agents.

---

## Complete Skills List (29 Skills by Category)

### Conversion Optimization (6 skills)

| Skill | Description |
|-------|-------------|
| **page-cro** | Optimize, improve, or increase conversions on any marketing page -- homepage, landing pages, pricing pages, feature pages, or blog posts. Use when someone says "CRO," "conversion rate optimization," "this page isn't converting," or "improve conversions." |
| **signup-flow-cro** | Optimize signup, registration, account creation, or trial activation flows. Covers signup conversions, registration friction, signup form optimization, free trial signup, and reducing signup dropoff. |
| **onboarding-cro** | Optimize post-signup onboarding, user activation, first-run experience, or time-to-value. Covers onboarding flows, activation rate, first-run experience, empty states, onboarding checklists, and aha moments. |
| **form-cro** | Optimize any form that is NOT signup/registration -- lead capture forms, contact forms, demo request forms, application forms, survey forms, or checkout forms. Covers form optimization, form friction, and form completion rates. |
| **popup-cro** | Create or optimize popups, modals, overlays, slide-ins, or banners for conversion. Covers exit intent, popup conversions, modal optimization, lead capture popups, email popups, and announcement banners. |
| **paywall-upgrade-cro** | Create or optimize in-app paywalls, upgrade screens, upsell modals, or feature gates. Focuses on in-product upgrade moments where the user has already experienced value. Distinct from public pricing pages. |

### Content & Copy (5 skills)

| Skill | Description |
|-------|-------------|
| **copywriting** | Write, rewrite, or improve marketing copy for any page -- homepage, landing pages, pricing pages, feature pages, about pages, or product pages. Expert conversion copywriter that gathers page purpose, audience context, and product/offer details before writing. |
| **copy-editing** | Edit, review, or improve existing marketing copy through multiple focused passes. Covers copy feedback, proofreading, polishing, and systematic copy sweeps. |
| **cold-email** | Write B2B cold emails and follow-up sequences that get replies. Covers cold outreach emails, prospecting emails, cold email campaigns, sales development emails, SDR emails -- subject lines, opening lines, body copy, CTAs, personalization, and multi-touch follow-up sequences. |
| **email-sequence** | Create or optimize email sequences, drip campaigns, automated email flows, or lifecycle email programs. Covers welcome sequences, nurture sequences, re-engagement emails, onboarding emails, and email automation. |
| **social-content** | Create, schedule, or optimize social media content for LinkedIn, Twitter/X, Instagram, TikTok, Facebook. Covers content calendars, social scheduling, engagement optimization, and viral content strategies. |

### SEO & Discovery (5 skills)

| Skill | Description |
|-------|-------------|
| **seo-audit** | Audit, review, or diagnose SEO issues on a site. Covers technical SEO, on-page SEO, meta tags review, and SEO health checks. |
| **ai-seo** | Optimize content for AI search engines, get cited by LLMs, or appear in AI-generated answers. Covers AI SEO, AEO (Answer Engine Optimization), GEO (Generative Engine Optimization), LLMO, AI Overviews, and optimization for ChatGPT/Perplexity. |
| **programmatic-seo** | Create SEO-driven pages at scale using templates and data. Covers template pages, directory pages, location pages, comparison pages, and integration pages for scaled page generation. |
| **competitor-alternatives** | Create competitor comparison or alternative pages for SEO and sales enablement. Covers four formats: singular alternative, plural alternatives, you vs competitor, and competitor vs competitor. |
| **schema-markup** | Add, fix, or optimize schema markup and structured data. Covers JSON-LD, rich snippets, schema.org, FAQ schema, product schema, review schema, and breadcrumb schema. |

### Paid & Distribution (3 skills)

| Skill | Description |
|-------|-------------|
| **paid-ads** | Help with paid advertising campaigns on Google Ads, Meta (Facebook/Instagram), LinkedIn, Twitter/X. Covers PPC, paid media, ROAS, CPA, ad campaigns, retargeting, and audience targeting. Campaign strategy, targeting, and optimization. |
| **ad-creative** | Generate, iterate, or scale ad creative -- headlines, descriptions, primary text, or full ad variations for any paid advertising platform. Covers bulk ad copy, creative testing, ad performance optimization, and enforcing platform character limits. |
| **social-content** | (Cross-listed) Social media scheduling and strategy across all platforms. |

### Measurement & Testing (2 skills)

| Skill | Description |
|-------|-------------|
| **analytics-tracking** | Set up, improve, or audit analytics tracking and measurement. Covers GA4, Google Analytics, conversion tracking, event tracking, UTM parameters, Tag Manager, GTM, and tracking plans. |
| **ab-test-setup** | Plan, design, or implement A/B tests or experiments. Covers split tests, experiment design, variant copy, multivariate tests, and hypothesis creation. |

### Retention (1 skill)

| Skill | Description |
|-------|-------------|
| **churn-prevention** | Reduce churn, build cancellation flows, set up save offers, recover failed payments, or implement retention strategies. Covers voluntary churn (cancel flows, save offers, exit surveys) and involuntary churn (dunning, payment recovery). |

### Growth Engineering (2 skills)

| Skill | Description |
|-------|-------------|
| **free-tool-strategy** | Plan, evaluate, or build a free tool for marketing purposes -- lead generation, SEO value, or brand awareness. Covers engineering-as-marketing, calculators, generators, interactive tools, and lead gen tools. Bridges engineering and marketing. |
| **referral-program** | Create, optimize, or analyze a referral program, affiliate program, or word-of-mouth strategy. Covers program design, incentive structure, and growth optimization. |

### Strategy & Monetization (5 skills)

| Skill | Description |
|-------|-------------|
| **marketing-ideas** | 139 proven marketing approaches organized by category for SaaS and software products. Use when someone asks for marketing ideas, growth ideas, marketing strategies, or ways to promote. |
| **marketing-psychology** | 70+ mental models organized for marketing application. Apply psychological principles, cognitive biases, persuasion techniques, and behavioral science to marketing. |
| **launch-strategy** | Plan a product launch, feature announcement, or release strategy. Covers phased launches, channel strategy, Product Hunt, beta launches, early access, waitlists, and ongoing launch momentum. |
| **pricing-strategy** | Help with pricing decisions, packaging, or monetization strategy. Covers pricing research, tier structure, freemium, free trial, packaging, price increases, Van Westendorp, and willingness to pay. |
| **product-marketing-context** | Create or update the product marketing context document. Creates `.claude/product-marketing-context.md` that all other marketing skills reference. The foundation skill. |

---

## How Skills Work Together

Skills reference each other and build on shared context:

```
                      product-marketing-context
                     (read by all skills first)
                              |
  SEO & Discovery --- CRO --- Content & Copy --- Paid & Distribution
      |                 |           |                    |
  seo-audit        page-cro    copywriting          paid-ads
  ai-seo          signup-cro   copy-editing        ad-creative
  programmatic    onboarding    cold-email         social-content
  competitor      form-cro     email-sequence
  schema          popup-cro
                  paywall
```

Cross-references: `copywriting <-> page-cro <-> ab-test-setup`, `seo-audit <-> schema-markup <-> ai-seo`, `cold-email <-> email-sequence`

---

## Usage Examples

```
"Help me optimize this landing page for conversions"  -> page-cro
"Write homepage copy for my SaaS"                     -> copywriting
"Set up GA4 tracking for signups"                     -> analytics-tracking
"Create a 5-email welcome sequence"                   -> email-sequence
"Why isn't my page ranking?"                          -> seo-audit
"Build me a referral program"                         -> referral-program
"What psychological principles apply here?"           -> marketing-psychology
```

You can also invoke skills directly: `/page-cro`, `/email-sequence`, `/seo-audit`

---

## Also Includes: 51 CLI Tools

The repo includes 51 zero-dependency Node.js CLI tools in `tools/clis/` with integration guides for GA4, Stripe, Mailchimp, Google Ads, Resend, Zapier, and more. Tools are referenced by skills for implementation.

---

*Source: [github.com/coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)*
