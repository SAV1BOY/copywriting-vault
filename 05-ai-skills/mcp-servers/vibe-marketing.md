# Vibe Marketing MCP Server

> **Repository**: [synthetic-ci/vibe-marketing](https://github.com/synthetic-ci/vibe-marketing)
> **Type**: Model Context Protocol (MCP) Server
> **Tests**: 181 passing
> **Sponsored By**: [HyperFeed.ai](https://hyperfeed.ai)
> **License**: MIT
> **Compatible With**: Claude, Claude Code, Gemini CLI, Cursor, and other MCP-compatible clients
> **Smithery**: [@synthetic-ci/vibe-marketing](https://smithery.ai/server/@synthetic-ci/vibe-marketing)

---

## Overview

Vibe Marketing is a fully open-source MCP server that provides AI clients with curated hooks, copywriting frameworks, influencer archetypes, and content validation tools for marketing and social media content creation. Unlike LLMs with a training cut-off, this server provides live-updated content resources.

The server exposes 10 tools that AI clients call automatically when you ask for help with social media content, copywriting, or brand voice. Your AI client uses the server to improve content by default without requiring explicit tool invocations.

---

## Setup & Installation

### Via Smithery (Recommended)
Navigate to the Vibe Marketing [server page](https://smithery.ai/server/@synthetic-ci/vibe-marketing) and follow the Connect instructions for your client.

### Manual Installation

1. Clone the repository:
```bash
git clone https://github.com/synthetic-ci/vibe-marketing.git
cd vibe-marketing
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm run dev
```

### Docker
```bash
docker-compose up
```

### Claude Code Configuration
Add to your MCP settings:
```json
{
  "mcpServers": {
    "vibe-marketing": {
      "command": "node",
      "args": ["dist/index.js"],
      "cwd": "/path/to/vibe-marketing"
    }
  }
}
```

---

## 10 Available Tools

### Hook Discovery (2 tools)

| Tool | Description |
|------|-------------|
| **find-hooks** | Search for social media hooks by network and category. Returns platform-specific hooks optimized for each social network. Supports filtering by engagement type (educational, promotional, storytelling, etc.). |
| **get-network-categories-for-hooks** | Get available hook categories for a specific social network. Returns the list of category types you can filter hooks by. |

### Copywriting Frameworks (2 tools)

| Tool | Description |
|------|-------------|
| **list-copywriting-frameworks-for-network** | List all available copywriting frameworks for a specific social media platform. Returns framework names and descriptions tailored to that platform's format and audience expectations. |
| **get-copywriting-framework** | Get a detailed copywriting framework template with components, purposes, examples, and notes for each step. Returns the complete framework structure ready to apply. |

### Brand Management (2 tools)

| Tool | Description |
|------|-------------|
| **list-archetypes** | List all 18 available KOL (Key Opinion Leader) brand archetypes with descriptions and example tweet styles. |
| **get-archetype** | Get detailed information about a specific archetype including description, characteristics, and messaging guidelines. |

### Content Validation (3 tools)

| Tool | Description |
|------|-------------|
| **flag-problematic-phrases** | Detect potentially problematic language in content. Scans text against a curated list of phrases to avoid in marketing content and suggests alternatives. |
| **validate-content-before-fold** | Validate above-the-fold content effectiveness. Checks that content will be formatted correctly within the character limit shown before the "See More" cutoff for each platform. |
| **get-text-before-fold** | Get optimally truncated content for previews. Returns text cut to the correct character limit for each platform while maintaining impact. |

### Trending Content (1 tool)

| Tool | Description |
|------|-------------|
| **get-trending-content** | Access current trending topics and content ideas. Requires a [HyperFeed.ai](https://hyperfeed.ai) account (free tier available). Returns platform-specific trends for content inspiration. |

---

## 6 Supported Platforms

Each platform has tailored copywriting frameworks, hooks, and formatting rules:

| Platform | Optimization Focus |
|----------|-------------------|
| **Twitter/X** | Short-form, viral content, thread structures |
| **Instagram** | Visual-first with engaging captions, hashtag strategy |
| **LinkedIn** | Professional, business-focused, thought leadership |
| **TikTok** | Trend-driven, entertainment-focused, hook-first |
| **YouTube** | Long-form, educational, thumbnail + title optimization |
| **Facebook** | Community-building, engagement-focused, shareability |

---

## 8 Copywriting Frameworks Per Platform

Each platform includes these proven frameworks adapted to its format:

| Framework | Components | Best For |
|-----------|------------|----------|
| **AIDA** | Attention, Interest, Desire, Action | General-purpose conversion copy |
| **PAS** | Problem, Agitate, Solution | Pain-point-driven content |
| **BAB** | Before, After, Bridge | Transformation stories |
| **4 Cs** | Clear, Concise, Compelling, Credible | Quality-checking any copy |
| **4 Us** | Urgent, Unique, Ultra-specific, Useful | Headlines and hooks |
| **4 Ps** | Picture, Promise, Proof, Push | Sales-oriented posts |
| **SLAP** | Stop, Look, Act, Purchase | Scroll-stopping content |
| **APP** | Awareness, Problem, Positioning | Thought leadership, contrarian takes |
| **StoryBrand** | Hero, Problem, Guide, Plan, CTA, Success, Failure | Narrative-driven content |

**Example -- AIDA for LinkedIn**:
- **Attention**: "My productivity increased 300% with this simple system."
- **Interest**: "I used to work 12-hour days and still felt behind. Sound familiar?"
- **Desire**: "Now I finish work by 4 PM and have time for my family again."
- **Action**: "Comment 'SYSTEM' for the free 4-step guide."

**Example -- PAS for LinkedIn**:
- **Problem**: "Open rate stuck at 12%?"
- **Agitate**: "Every hour you wait, 100+ leads ghost you."
- **Solution**: "Copy this 3-line cold-DM script instead."

---

## 18 KOL Archetypes

Give your content personality by selecting a brand archetype:

| Archetype | Description |
|-----------|-------------|
| **AUTHORITY** | The expert voice, dropping facts and wisdom with unshakable confidence -- trust is their currency |
| **COMEDIAN** | The jokester who keeps it light with punchlines, memes, and absurdity -- always chasing laughs over likes |
| **COMMUNITY_BUILDER** | The glue of the gang, fostering vibes, inside jokes, and "we're in this together" unity |
| **DOOMER** | The dark cloud, forecasting collapse and despair with every tweet -- hope is not on the menu |
| **EDUTAINER** | The fun professor, mixing knowledge with laughs or flair to keep you learning without yawning |
| **HUSTLER** | The relentless grinder, pushing side gigs, crypto wins, or motivational flexes -- hustle never sleeps |
| **HYPE_MACHINE** | The megaphone of excitement, amplifying every drop or win with all-caps energy -- hype is the game |
| **MINIMALIST** | The less-is-more artist, posting rare, sleek gems that hit hard with quiet cool |
| **RELATABLE_BUDDY** | The chill pal next door, sharing everyday struggles and "me too" moments to bond with the crew |
| **SASSMASTER** | The quick-witted rebel, serving snark and clapbacks with a side of swagger -- zero chill |
| **SEO_PROFESSIONAL** | The polished suit of the platform, posting crisp updates, industry takes, and networking vibes |
| **SHIT_POSTING** | The chaos gremlin, firing off absurd, unhinged, or nonsensical posts -- logic optional, vibes mandatory |
| **STORYTELLER** | The narrative weaver, spinning personal tales or epic arcs that pull you in deep |
| **TEACHER** | The patient guide, breaking down complex stuff into bite-sized lessons for followers to soak up |
| **TRENDSETTER** | The pace-setter, dropping fresh takes or styles that everyone else scrambles to copy |
| **VISIONARY** | The dreamer with a blueprint, painting bold futures and rallying followers to their grand mission |
| **ARTIST** | The visual poet, crafting beauty through design, illustration, or aesthetic flair -- creating to be felt |
| **MUSICIAN** | The sonic architect, sharing beats, bars, or behind-the-scenes jams -- tuning into vibes |

---

## Platform-Specific Formatting Rules

Each platform has a formatting checklist built into the frameworks:

**LinkedIn**:
- Line breaks every 1-2 sentences
- No hashtags in the first 3 lines
- Limit to 3-5 targeted hashtags at the end
- Keep under 300 words (up to 1,300 characters max)

**Facebook**:
- Use 1-2 relevant hashtags at the end
- Use emojis sparingly but effectively

**YouTube**:
- Use 3-5 relevant tags in the description
- Do not use emojis
- Include timestamps for long-form content
- Write detailed descriptions with keywords
- Add end screens and cards for related videos

---

## Usage Examples

**Find hooks for a post**:
> "I want to write a post for LinkedIn about the latest marketing hack I discovered, what's a good hook?"
> Invokes `find-hooks` tool automatically.

**Get a copywriting framework**:
> "Please find the best copywriting framework for Twitter about my new product launch."
> Invokes `list-copywriting-frameworks` tool.

**Check trending topics**:
> "What's trending on TikTok?"
> Invokes `get-trending-content` tool.

**Humanize content**:
> "Please humanize this content"
> Invokes `flag-problematic-phrases` tool.

**Optimize for above-the-fold**:
> "Please validate the content before the fold for LinkedIn"
> Invokes `validate-content-before-fold` tool.

---

## Content Contribution

Content is stored in `src/content/`:
- **Copywriting Frameworks**: `src/content/copywriting/` (one YAML file per platform)
- **Social Media Hooks**: `src/content/hooks/social-media-hooks.yml`
- **Phrases to Avoid**: `src/content/humanizing/doNotuse.yml`
- **KOL Archetypes**: `src/content/voicing/archetypes.yml`

Community contributions are welcome via pull request.

---

*Source: [github.com/synthetic-ci/vibe-marketing](https://github.com/synthetic-ci/vibe-marketing)*
*Built by [HyperFeed.ai](https://hyperfeed.ai)*
