# Agentive Price Calculator

Quote calculator for the Agentive sales team. Pick the products and how long the client needs them, add a discount and GST, then share a branded quote image on WhatsApp.

**Live:** https://rakesh267315.github.io/agentive-price-calculator/

## Using it

- Open the link on a phone or computer. No login is needed.
- Fill **Prepared by** once; the browser remembers it.
- **Share quote image** makes a PNG of the quote. On a phone, Share sends it straight to WhatsApp. On a computer, copy it and paste it into WhatsApp Web.
- **Send as text** opens WhatsApp with the quote typed out.
- **Coupon:** type the team coupon code to take the same discount as the agentive.co.in checkout. The quote shows only "Special discount", never the code. Discounts are one time and never more than 10%. Totals match the website bill: discount and GST are rounded to whole rupees on each bill.
- On a phone, use the browser's **Add to Home Screen** to keep it like an app.

## Updating prices

All prices are in the `PRICES` block at the top of the script in `index.html`. Coupons are stored there as a hash, never as the code itself. They were copied from [agentive.co.in](https://agentive.co.in/business-phone#plans) on 1 Dec 2026 and exclude GST. Change a price there, commit and push; GitHub Pages updates the site within a couple of minutes.
