# Recipe → Instamart 🍳🛒

A Claude skill that turns a YouTube recipe video into a ready-to-order **Swiggy Instamart** cart.

Paste a recipe link, and Claude:

1. Reads the video's ingredient list (description or transcript)
2. Converts quantities (cups, spoons, "3 onions") into grams and ml
3. Finds the **smallest Instamart pack that covers each amount** at your address
4. Lets you drop anything you already have
5. Fills your cart and shows the real bill
6. Places the order **only after you pick a payment method and say "yes, place the order"**

> **Why I built this:** every time I wanted to cook something from YouTube, I had to skim the video, note down every ingredient and quantity, then search and add each one in the app by hand. Now it's one link.

---

## How it works

```
YouTube URL
   │
   ▼
Claude (with this skill)
   ├── YouTube Transcript connector ─► transcript / description
   │     (fallback: web fetch, or you paste the description)
   └── Swiggy Instamart connector (official MCP)
         get_addresses → search_products → update_cart
         → get_payment_options → checkout (after your OK)
```

- **The skill** (`skills/recipe-to-instamart/SKILL.md`) is just instructions: the workflow, unit conversions, pack-matching rules and safety rules. It contains no credentials.
- **The connectors** are MCP servers. Each user connects their **own** Swiggy account, so items go into *their* cart for *their* address.

---

## Setup (about 5 minutes)

### 1. Add the Swiggy Instamart connector (required)

On **claude.ai** or the **Claude desktop app** (connectors can't be added from the mobile app, but once added they work on mobile too):

1. Open **Settings → Connectors → Add custom connector**
2. Name: `Swiggy Instamart`
3. Remote MCP server URL: `https://mcp.swiggy.com/im`
4. Click **Add**, then **Connect**, and log in with your Swiggy phone number + OTP

### 2. Add the YouTube Transcript connector (recommended)

1. Get a free API key at <https://youtube-transcript.ai/get-api-key>
2. **Settings → Connectors → Add custom connector**
3. Name: `YouTube Transcript`
4. URL: `https://youtube-transcript.ai/mcp?key=YOUR_KEY`

> On the **Free** plan you can add only one custom connector. Keep Instamart; the skill falls back to reading the video description, or asks you to paste it.

### 3. Add the skill

1. Download this repo as a ZIP, or zip the `skills/recipe-to-instamart` folder
2. In Claude, go to **Customize → Skills → + → Upload a skill** and upload the zip
3. Make sure the skill is toggled **on**

### 4. Use it

Start a new chat, make sure both connectors are switched on (**+** → Connectors), and send:

```
/recipe-to-instamart https://youtu.be/<video-id>
```

or just:

```
Add the ingredients from this recipe to my Instamart cart: https://youtu.be/<video-id>
```

### Claude Code users

```bash
claude mcp add --transport http instamart https://mcp.swiggy.com/im
claude mcp add --transport http youtube-transcript "https://youtube-transcript.ai/mcp?key=YOUR_KEY"
mkdir -p ~/.claude/skills && cp -r skills/recipe-to-instamart ~/.claude/skills/
```

---

## Example run

**Video:** Paneer Pepper Fry (Your Food Lab), serves 3–4

| # | Recipe needs | Instamart pick | Pack | ₹ |
|---|---|---|---|---|
| 1 | Paneer 350 g | Heritage Fresh Paneer | 200 g × 2 | 178 |
| 2 | Onions 450 g | Onion | 1 kg | 61 |
| 3 | Garlic ~120 g | nectr Hill Garlic | 200 g | 79 |
| … | … | … | … | … |

**13 items, ₹589 + ₹12 handling = ₹601.** Cart filled in about a minute; order placed only after confirmation.

*(Prices are from one test run in Bengaluru and will differ by location and date.)*

---

## Safety rules built into the skill

- Never places an order, retries a payment or clears the cart without your explicit confirmation
- Never chooses a payment method for you
- Warns you before overwriting an existing cart (`update_cart` replaces the whole cart)
- Only uses products, prices and stock returned by Swiggy, never invented ones

---

## Limitations

- India only (Swiggy Instamart delivery areas)
- Quantities in videos are often vague ("thoda sa", "to taste"), so check the list before confirming
- Videos with captions turned off and no ingredient list in the description need you to paste the recipe
- The YouTube Transcript connector is a third-party service with a free daily limit

---

## Roadmap

- [ ] Publish as a plugin (skill + connectors in one install)
- [ ] Weekly meal plan → one combined cart
- [ ] Scale servings automatically
- [ ] Support other quick-commerce apps with official MCP servers

---

## Repo structure

```
recipe-to-instamart/
├── README.md
└── skills/
    └── recipe-to-instamart/
        └── SKILL.md
```

## Disclaimer

This is an independent project and is not affiliated with Swiggy, Instamart, YouTube or Anthropic. It uses Swiggy's public MCP server. You are responsible for every order you confirm.
