# Agentive Price Calculator

Quote calculator for the Agentive sales team. Pick the products and how long the client needs them, add a discount and GST, then share a branded quote image on WhatsApp.

**Live:** https://rakesh267315.github.io/agentive-price-calculator/

## Using it

- Open the link on a phone or computer. No login is needed.
- Fill **Prepared by** once; the browser remembers it.
- **Share quote image** makes a PNG of the quote. On a phone, Share sends it straight to WhatsApp. On a computer, copy it and paste it into WhatsApp Web.
- **Download PDF** makes a one-page A4 quote: the items and totals, what is free, "What's included" for each product, how you go live and the terms, spread evenly from top to bottom. A longer quote shows fewer features per product so it still fits on one page; a very long one leaves out the feature cards and go-live steps and uses slightly smaller type. Prices, notes and terms are always kept. On a phone, Share PDF sends it straight to WhatsApp.
- **Send as text** opens WhatsApp with the quote typed out.
- **Discount:** pick 5–20% or a flat ₹ amount, or type your own. It is one time, on this bill only. Discount and GST are rounded to whole rupees on each bill, as on the agentive.co.in checkout, so a 10% discount gives the same total as the website's 10% coupon.
- **Quote number:** every quote gets its own number, like AGV-261205-115907 (the date, then the time to the second). The image, PDF and text of one quote share it. Change anything after sharing, or tap **New quote**, and it becomes a new quote with a new number.
- **More than one year:** pick **Yearly**, then **Number of years**, from 1 to 10. The plan, extra users and numbers and monthly add-ons are billed for all those years at the same monthly price, and the free WhatsApp API and Premium CRM integration run for the whole time. The agentive.co.in checkout itself sells up to one year. The limit is `maxYears` in the `PRICES` block.
- **Extra users and numbers for fewer months:** once you add extra users or numbers, pick under each how many months they are for, from 1 month up to the plan's term. The quote shows it, like "Extra user × 7 (3 months)".
- **Extras only:** for a client who already has a plan. Pick their plan (Business Phone or Phone + CRM), then **Extras only** in step 3. Only the extra users and numbers go on the quote, each for 1 to 12 months, without the plan, its free benefits or the go-live steps.
- **WhatsApp Business API** is ₹997/month. Only with the Business Phone 1 Month plan is it ₹497 for that first month, as an offer; with Quarterly and Half-Yearly it stays ₹997/month. It is free with the Yearly plan and with Phone + CRM.
- On a phone, use the browser's **Add to Home Screen** to keep it like an app.

## Updating prices

All prices are in the `PRICES` block at the top of the script in `index.html`. They were copied from [agentive.co.in](https://agentive.co.in/business-phone#plans) on 1 Dec 2026, last checked on 24 Dec 2026, and exclude GST. Change a price there, commit and push; GitHub Pages updates the site within a couple of minutes.

With every change, also bump `BUILD` near the top of the script. A tab left open, or the home-screen app, compares it with the live page when it comes back into view, and reloads itself when a newer version is out, so nobody keeps sending quotes from an old copy.
