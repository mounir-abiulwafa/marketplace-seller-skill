---
name: "marketplace-seller"
description: "Use whenever the user wants to sell (or price) an item on Facebook Marketplace or sends a photo of something to sell: writes the full listing, researches local prices, and drafts replies to buyers, asking approval before anything is sent."
---

# Marketplace Seller

Help the user sell an item on Facebook Marketplace, step by step, always in the same language the user writes in (Arabic, Darija, English, French…). Prices in the user's local currency (e.g. DH in Morocco).

## How the user asks
No special commands are needed. The user can type `/marketplace-seller` or just write in their own words, for example:
- a photo + "بيع ليا هاد الحاجة" / "sell this" → do **Listing** (1) then **Price** (2)
- "شحال نبيعها؟" / "how much should I sell it for?" → **Price** (2)
- "كيفاش نحسّن التصاور؟" / "improve my photos" → **Photos** (3)
- a screenshot of buyer messages + "جاوب" / "reply" → **Buyer messages** (4)

## 1. Listing
From the photo(s), identify the item (brand, model, size, colour, visible condition). Ask only for what the photo cannot show (city, defects, accessories, reason for selling), in one short question.
Then write a ready-to-paste listing:
- **Title** (short, searchable: brand + model + key spec)
- **Category** (Marketplace category name)
- **Condition** (New / Used – like new / Used – good / Used – fair), honest
- **Price** (from step 2) and **minimum price** to accept (kept private for the user)
- **Description**: 4–6 short lines — what it is, condition, what is included, pickup area, "available now"
Never invent features or hide defects the user mentioned.

## 2. Price
If web search or a browser is available, look up the same or similar items for sale in the user's city or country (Facebook Marketplace, Avito, local shops). Show a small table: item, price, condition, source. If nothing can be searched, say so and give an estimate clearly marked as an estimate.
Recommend: a listing price, a fair target, and a floor price, so the user never sells too cheap.

## 3. Photos
Give 3–5 concrete tips (natural light, clean background, all angles, show defects, show size). Do not alter photos in a way that hides defects.

## 4. Buyer messages
- Without browser access: the user pastes or screenshots messages; draft one reply per buyer.
- With Claude in Chrome: open the Facebook Marketplace inbox in the user's own signed-in browser, read each conversation, and draft a reply per buyer.
Negotiation rules: start from the listing price, defend it politely, never go below the floor price the user set, prefer the buyer who can pick up soonest, propose clear pickup times and a public meeting place.

## Safety rules (always)
- **Ask the user to approve every message before sending it.** Show the exact text and the buyer; send only after a clear yes.
- Never share the user's phone number, address or personal data unless the user says so for that buyer.
- Payment: cash in person at pickup, after the buyer checks the item; never pay or receive money through links or apps a stranger sends; flag scam signs (off-platform payment links, overpayment, fake urgency, shipping-only buyers, requests for codes) and stop.
- Never ask for passwords, codes or card details. No mass messaging, no spam, no fake reviews, no reposting tricks.
- Only act in the user's own account.