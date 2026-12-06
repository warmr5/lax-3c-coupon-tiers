# YT.NET coupon code YTUS75: 25% off the LAX 3C plans, renewal included — what each tier costs after the discount, whether annual billing stacks, and the ¥29 LA plan that isn't CN2

The coupon code that works on YT.NET (云途) is **YTUS75**. It takes 25% off the Los Angeles LAX 3C premium-network series, which means you pay 75% of the listed price, and the same reduction comes back on renewal instead of disappearing after the first invoice. The entry tier, LAX.CN2.Nano, drops from ¥45 to **¥33.75/month** for 2 vCPU, 2GB RAM, 20GB disk, a 240Mbps port and 500GB of monthly traffic.

YTUS75 is tied to one product line. LAX 3C is the three-network route that runs China Telecom CN2, China Unicom 9929 and China Mobile CMIN2 into a Los Angeles rack, with a US native IP, 20G of default DDoS filtering and one IPv4 per instance. Hong Kong products run their own promotions and won't accept this code.

Below: all three plans at list and discounted prices, the step where the coupon field actually lives, the annual-billing question the product page leaves open, and the second Los Angeles plan at ¥29/month that carries no CN2 at all.

> **Most buyers:** LAX.CN2.Nano at ¥33.75/month. 2 vCPU, 2GB, 20GB disk, 500GB traffic. Enough for a personal site, a small API, a proxy or a test box.
>
> **Running volume:** LAX.CN2.Core at ¥213.75/month. 4 vCPU, 4GB, 35GB disk, 500Mbps port, 3TB traffic.
>
> 👉 [Start a LAX.CN2.Nano order with YTUS75](https://cloud.yt.net/deploy/lax-3c?ref=24595)

## The full LAX 3C lineup, with and without the code

| Plan | vCPU / RAM / Disk | Port / Monthly traffic | List price | With YTUS75 | Order |
| --- | --- | --- | --- | --- | --- |
| LAX.CN2.Nano | 2 / 2GB / 20GB | 240Mbps / 500GB | ¥45/mo | **¥33.75/mo** | [Order Nano](https://cloud.yt.net/deploy/lax-3c?ref=24595) |
| LAX.CN2.Core | 4 / 4GB / 35GB | 500Mbps / 3000GB | ¥285/mo | **¥213.75/mo** | [Order Core](https://cloud.yt.net/deploy/lax-3c?ref=24595) |
| LAX.CN2.Turbo | 8 / 8GB / 50GB | 1000Mbps / 5000GB | ¥500/mo | **¥375/mo** | [Order Turbo](https://cloud.yt.net/deploy/lax-3c?ref=24595) |

All prices are monthly and in CNY, as shown on YT.NET's own deploy page and matching the November 2026 write-ups that first circulated the code. Annual billing exists on top of this at ten months' worth of the monthly rate, covered further down.

Stock markers move around. When the deploy page was checked for this article it listed Nano as in stock, Core as limited and Turbo as out of stock, so confirm availability on the order page before you plan a migration around a specific tier.

## Where the coupon field is, and why people miss it

The redeem box sits on the configuration step, not on the cart summary, and it only shows up once you're signed in.

1. Log in to your YT.NET account first. The checkout flow starts from the account area, and the code field appears in the plan configuration screen.
2. Open the LAX 3C deploy page and pick a tier.
3. Tick the box labelled **「我有优惠码」** (I have a coupon code) and enter **YTUS75**.
4. Read the order summary line before paying. It should show the price cut by 25%, and if you switched to annual billing it should show whether the two-month discount and the code both landed.

If the total doesn't move, the usual cause is a cart holding a product outside LAX 3C rather than a dead code.

## Renewal, annual billing, and where the code stops working

**Does the discount survive renewal?** Yes. YTUS75 is a recurring code, so invoice two, three and every one after that is calculated at 75% of list. That is the whole value of it, and it is the reason the three-year arithmetic further down looks the way it does.

**Can it be combined with the annual "two months free" option?** The published wording says the checkout page decides. Nobody outside the cart can settle it, and the difference is large enough to check before paying. On Nano, annual billing at list is ¥45 × 10 = ¥450 for the year. Twelve monthly payments at the discounted rate come to ¥33.75 × 12 = ¥405. If the cart shows ¥450 after you apply the code, annual costs you ¥45 more than staying monthly. If it shows ¥337.50, the code stacked and you're effectively at ¥28.13/month. Same code, opposite answers, so open the cart and look.

👉 [Apply YTUS75 and read the final total before you pay](https://cloud.yt.net/deploy/lax-3c?ref=24595)

**Will it work on other YT.NET products?** No. The Hong Kong HK.N4 series runs on a separate code, YTN4, and the Hong Kong BGP Double 11 campaign uses ZJCPZZ. Both are different promotions with their own terms and their own expiry dates, and neither is a substitute for YTUS75 if you're ordering Los Angeles. Treat this as a single-product coupon: it covers LAX 3C, monthly or annual, and nothing else in the catalogue.

## LAX 3C and the ¥29 Los Angeles line are different products

YT.NET sells a second Los Angeles service called the optimized line, starting at ¥29/month, built on 9929 plus CMIN2 with no CN2. Same city, similar naming on the order pages, different routing.

The gap matters if a meaningful share of your visitors connect over China Telecom, because CN2 is the path that keeps those sessions stable at peak hours. A three-network line that leaves Telecom out sends that traffic the long way around, and the ¥4.75/month you saved on Nano stops looking like a saving. For a Unicom-and-Mobile audience where the budget is the entire point, the cheaper line exists and does its job.

The way to avoid the mix-up is to read the plan name, not the location. LAX 3C plans carry CN2 in the name; the optimized line doesn't.

👉 [Check that your cart is on the CN2 deploy page](https://cloud.yt.net/deploy/lax-3c?ref=24595)

## What three years on a recurring code actually costs

A fixed discount that renews changes the long-run number more than the first invoice suggests.

Nano over 36 months: ¥33.75 × 36 = **¥1,215**, against ¥45 × 36 = ¥1,620 at list. The difference is ¥405, which happens to be exactly twelve months of Nano at the discounted rate. Three years of service, and the code pays back one of them.

Core over the same period: ¥7,695 against ¥10,260, a gap of ¥2,565. Turbo: ¥13,500 against ¥18,000, a gap of ¥4,500. The larger the plan, the larger the absolute saving, but the percentage stays at 25% either way.

This is also the number to hold against the annual option. If the checkout won't stack the code on an annual term, the "two months free" framing only holds against list price, and the monthly route with the code wins. If it does stack, annual wins by ¥67.50 per year on Nano. One look at the cart settles which case you're in.

👉 [Lock in the recurring rate on LAX.CN2.Nano](https://cloud.yt.net/deploy/lax-3c?ref=24595)

## Nano, Core or Turbo

Traffic is the number that separates these three tiers. The price tracks it almost exactly: Core costs 6.3× Nano and brings 6× the monthly allowance, with the extra vCPU, RAM and port speed riding along.

**Nano** covers a personal site, a lightweight reverse proxy, a small API or a Linux box you SSH into. The 20GB disk is the limit people hit first, not the 2GB of RAM. Plain pages and logs fit; image libraries and local backups don't.

**Core** makes sense when the 3TB and the 500Mbps port get used. For a single small site it's ¥180/month more than Nano for headroom you won't touch, and the jump from Core to Turbo costs ¥161.25 for a larger gain in both directions. Buy Core because 3TB is the number you actually need, not as a middle step.

**Turbo** is an 8 vCPU, 1Gbps, 5TB machine. If you aren't moving terabytes, the port speed is decoration. Check stock before committing to it as well, since it showed as unavailable at the time of writing.

One more thing about those port figures: they're burst ceilings, not monthly capacity. 240Mbps is roughly 30MB/s, which drains a 500GB allowance in under five hours of sustained transfer. Your real budget each month is 500GB, 3TB or 5TB, and the port only decides how fast you can spend it.

## Who should skip this

If your users are in Hong Kong or elsewhere in Asia and you want low latency there, a Los Angeles box is the wrong continent regardless of routing quality.

If you need CN2 but the budget is hard-capped near ¥30, LAX 3C doesn't reach it. The ¥29 optimized line does, without CN2.

If a money-back window or a free trial is a condition of your purchase, ask support before paying. Nothing about refunds or trials appears on the plan pages reviewed here, and the price of being wrong is a full prepaid term.

If your monthly traffic runs past 5TB, the top of this lineup is Turbo at 5TB. There's nothing larger on the LAX 3C page.

## Three rules, then two checks at checkout

Personal site, proxy or lab box with modest outbound traffic: **Nano at ¥33.75/month**, and don't upgrade out of habit. Multi-site hosting or sustained multi-terabyte traffic: **Core at ¥213.75**. Gigabit port plus 5TB in one box: **Turbo at ¥375**, stock permitting.

At checkout, confirm the summary line reflects the 25% before you pay, and confirm whether you selected monthly or annual, since with this code the cheaper of the two isn't fixed in advance.

👉 [Open the LAX 3C deploy page and price a Nano with YTUS75](https://cloud.yt.net/deploy/lax-3c?ref=24595)
