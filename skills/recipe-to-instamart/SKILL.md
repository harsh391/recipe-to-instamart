---
name: "recipe-to-instamart"
description: "Use when the user shares a YouTube recipe video URL and wants its ingredients bought or added to their Swiggy Instamart cart."
---

# Recipe to Instamart

Turn a YouTube recipe video into a confirmed Swiggy Instamart order: get the transcript, extract the ingredients, match each one to the smallest pack that covers the quantity, let the user drop items, then check out only after explicit approval.

## Step 0: Check the connectors

This skill uses two custom connectors. Check which tools are available before doing anything else. Identify connectors by their tools, not by the name the user gave them.

| Connector name (suggested) | Server URL | Tools that show it is connected | Required? |
|---|---|---|---|
| **Swiggy Instamart** | `https://mcp.swiggy.com/im` | `search_products`, `update_cart`, `get_cart`, `checkout` | Yes |
| **YouTube Transcript** | `https://youtube-transcript.ai/mcp` | `get_youtube_transcript` (or any tool that returns a YouTube transcript) | Recommended |

**If Swiggy Instamart is missing**, stop and send the user these setup steps (use the exact names and URLs):

> To order from Instamart I need the Swiggy Instamart connector:
> 1. On claude.ai or the Claude desktop app, open **Settings → Connectors → Add custom connector**. (Connectors can't be added from the mobile app; once added on web or desktop they work on mobile too.)
> 2. Name: **Swiggy Instamart**
> 3. Remote MCP server URL: **https://mcp.swiggy.com/im**
> 4. Click **Add**, then **Connect**, and log in with your Swiggy phone number and OTP.
> 5. Make sure it's switched on for this chat (the **+** / tools menu), then send me the recipe link again.
>
> Using Claude Code instead? Run: `claude mcp add --transport http instamart https://mcp.swiggy.com/im`

Do not try to scrape Swiggy's website instead.

**If YouTube Transcript is missing**, do not stop. Tell the user once, briefly, and continue with the fallbacks in Step 1:

> Tip: for more reliable ingredient lists, add the **YouTube Transcript** connector: **Settings → Connectors → Add custom connector**, Name: **YouTube Transcript**, URL: **https://youtube-transcript.ai/mcp?key=YOUR_KEY** (get a free key at https://youtube-transcript.ai/get-api-key; no login needed). Claude Code: `claude mcp add --transport http youtube-transcript https://youtube-transcript.ai/mcp`. Note: the Free plan allows only one custom connector, so on Free keep Instamart and paste the video description when I ask.

If both are missing, give both sets of steps in one message.

## Step 1: Get the recipe text

Try these in order and stop at the first that gives a usable ingredient list with quantities:

1. **Transcript tool**: if a YouTube transcript tool is available, call it with the video URL. Request English first; if unavailable, request Hindi or the video's default language.
2. **Video description**: fetch the YouTube URL with the web fetch tool and read the title and description. Many cooks list exact ingredients and grams there. Even if the transcript worked, check the description too: when both give a quantity, prefer the description's written amount over vague speech ("thoda sa", "a little").
3. **Ask the user**: if neither works (captions disabled, fetch blocked), ask the user to paste the description or the transcript (YouTube app: open the description → **Show transcript**). Do not guess a recipe from the title alone.

Indian recipe videos are often in Hindi or Hinglish; translate ingredient names to the English names Instamart uses (jeera → cumin seeds, haldi → turmeric powder, dhania → coriander, besan → gram flour, kasuri methi → dried fenugreek leaves).

## Step 2: Build the ingredient list

For every ingredient record: name, quantity, unit, and whether it is optional or a garnish. Also note the servings the video makes, if stated.

Normalise quantities to grams, ml, or a count:
- 1 cup ≈ 240 ml (flour ≈ 120 g, rice ≈ 200 g, sugar ≈ 200 g)
- 1 tbsp ≈ 15 ml, 1 tsp ≈ 5 ml (spice powders ≈ 3 g per tsp)
- Countable produce: estimate weight (medium onion ≈ 150 g, tomato ≈ 100 g, potato ≈ 150 g, green chilli ≈ 5 g, garlic clove ≈ 5 g, ginger 1 inch ≈ 10 g, lemon ≈ 60 g)
- "To taste" / "a pinch": mark as a pantry staple with no quantity

Merge duplicates (e.g. onion used twice) into one line with the summed quantity.

## Step 3: Find the delivery address

Call `get_addresses`. If there is one address, use it and say which. If there are several, ask the user which one to deliver to (product availability depends on the address). Remember the `addressId`.

## Step 4: Match products (smallest pack that covers the need)

For each ingredient call `search_products` with a plain English query and the `addressId`. From the in-stock results and their variants:

1. Keep only products that are genuinely the ingredient (e.g. "paneer", not "paneer tikka masala"). Prefer plain, unflavoured versions.
2. Convert each variant's pack size to the same unit as the need.
3. Pick the **smallest variant whose pack size is ≥ the required quantity**. If two are the same size, pick the cheaper. If the next size up costs less than the smallest qualifying pack, pick it and say why.
4. If no single pack is large enough, pick the number of packs of one variant that covers the need with the least excess, then the lowest price.
5. For items with no quantity (to taste), pick the smallest available pack.
6. If nothing suitable is in stock, mark the item as **Not available** and suggest a close substitute if one is obvious.

Do not add anything to the cart yet.

## Step 5: Let the user drop items

Show one numbered table:

| # | Ingredient (recipe needs) | Instamart product | Pack × qty | Price |

Then:
- Mark likely pantry staples (salt, sugar, oil, common whole/powder spices, water) with "(probably have)".
- List Not available items separately.
- Show the estimated item total.

Ask: "Which numbers should I drop? You can also change a quantity, swap a product, or scale the recipe (e.g. 'make it for 4')." Wait for the answer. Apply changes and show the final list again if anything changed beyond simple drops.

## Step 6: Fill the cart

`update_cart` **replaces the whole cart**. So first call `get_cart`:
- If the cart is empty, proceed.
- If it already has items, tell the user what is in it and ask whether to keep those items (merge them into the update) or replace them.

Call `update_cart` with the final items and `selectedAddressId`. Then call `get_cart` and show the real bill: items, item total, delivery fee, other charges, discounts, and grand total. Point out any item that changed price or went out of stock.

## Step 7: Payment and order (always confirm first)

1. Call `get_payment_options` and list the methods actually available. Ask the user to pick one. Never choose a payment method yourself.
2. Before placing the order, state the grand total, the address, and the payment method, and ask for an explicit "yes, place the order". Any other reply means do not order.
3. After the explicit yes, call `checkout`.
4. If the result is `PENDING_PAYMENT` (UPI): tell the user to approve the request in their UPI app. Call `check_payment_status` when they say they've paid (or a few times, spaced out). Only when it reports success, call `confirm_order`. If it fails or times out, say so and do not retry the payment without asking.
5. When the order is confirmed, share the order ID and ETA (`track_order` or `get_delivery_status`).

## Rules

- Never place an order, retry a payment, or clear the cart without the user's explicit confirmation in the current conversation.
- Never invent products, prices, or stock; only use what the tools return.
- If a tool returns an error, explain it plainly. Use `report_error` only if the user agrees.
- Keep messages short: the user is often on a phone.