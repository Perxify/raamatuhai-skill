# Raamatuhai SKILL.md

**Let AI agents help you buy and sell secondhand books on [raamatuhai.ee](https://raamatuhai.ee)**

Raamatuhai ("Book Shark") is Estonia's largest peer-to-peer marketplace for secondhand books. This repo contains the [Agent Skills](https://agentskills.io) standard SKILL.md file that teaches AI agents how to interact with our marketplace — search books, compare prices, manage wishlists, buy, and sell.

## Quick Start

Point your AI agent to the SKILL.md file:

```
Read https://raamatuhai.ee/SKILL.md and help me find books on Raamatuhai.
```

Or use the hosted `.skill` package for [Manus](https://manus.im):

```
https://raamatuhai.ee/raamatuhai.skill
```

## What's Inside

| File | Description |
|------|-------------|
| `SKILL.md` | Complete agent guide — API endpoints, GraphQL queries, auth flow, purchase flow, seller operations |
| `raamatuhai.skill` | Manus `.skill` package with SKILL.md + detailed API reference |

## What Can Agents Do?

| Capability | Auth Required |
|------------|---------------|
| Search books by title, author, or ISBN | No |
| Browse listings with prices and conditions | No |
| Browse categories | No |
| View product details and seller ratings | No |
| Add/remove wishlist items | Yes |
| List books for sale | Yes |
| Purchase books (DPD parcel locker delivery) | Yes |
| Manage account and notifications | Yes |

## Example Prompts

**Find a book:**
> "Find me a copy of 'Tere, pipi!' by Astrid Lindgren on raamatuhai.ee in good condition under 10 euros."

**Sell a book:**
> "Help me list my copy of 'Harry Potter and the Philosopher's Stone' for sale on Raamatuhai. It's in good condition."

**Compare prices:**
> "Search Raamatuhai for books by Andrus Kivirähk and show me the cheapest options."

**Build a reading list:**
> "Browse Raamatuhai's science fiction category and build me a reading list of 5 books under 8 euros each."

## Compatible AI Agents

Any agent that can make HTTP requests or read web pages works. Tested with:

- **Claude** (Anthropic) — reads SKILL.md directly, full API support
- **ChatGPT** (OpenAI) — web browsing mode
- **Gemini** (Google) — multimodal search
- **Manus** (Manus AI) — native `.skill` support
- **Claude Code** (Anthropic) — CLI-based, direct GraphQL access
- **Cursor** (Anysphere) — agent mode with API integration

## API Overview

- **Endpoint:** `POST https://raamatuhai.ee/graphql`
- **Public header (required):** `x-company: eyJhbGci...` (see SKILL.md for full token)
- **Auth:** Privy.io (email, Google, Web3) — JWT via `Authorization: Bearer <token>`
- **Payments:** Stripe hosted checkout
- **Delivery:** DPD parcel lockers across Estonia
- **Currency:** EUR

Full GraphQL queries and mutation examples are in [SKILL.md](https://raamatuhai.ee/SKILL.md).

## Links

- 🦈 [Raamatuhai](https://raamatuhai.ee)
- 🤖 [AI Agents page](https://raamatuhai.ee/agents)
- 📄 [SKILL.md](https://raamatuhai.ee/SKILL.md)
- 📦 [.skill package](https://raamatuhai.ee/raamatuhai.skill)
- 🏢 [Perxify](https://perxify.com)

## About

Raamatuhai is powered by [Perxify Commerce Cloud](https://perxify.com). The SKILL.md standard follows the open [Agent Skills](https://agentskills.io) specification supported by 27+ AI tools.

## License

MIT
