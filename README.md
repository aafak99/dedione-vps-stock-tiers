# DediOne Special VPS Plans: Which Annual Tier Is Actually in Stock, What “Unlimited” Really Caps Out At, and When the $25.99 Plan Beats Waiting for $12.99

DediOne's Special VPS Plans page starts at $12.99 a year, and every plan at that price currently shows **0 available**. What you can order today is the two 2 vCore / 2GB China-optimized plans at $25.99/year (Los Angeles and Kansas City) and the 1 vCore / 2GB CMIN2 plan at $39.99/year. Everything below is built around the questions that decide the purchase: what the full list looks like, what the port speeds do to “unlimited” transfer, how the three China routes differ, and what the page does not tell you about refunds and renewal.

> **Quick pick for most readers:** the $25.99/year, 2 vCore / 2GB plan. Los Angeles gives 40GB SSD with 200Mbps unmetered; Kansas City gives 50GB NVMe at the same price and the same port speed. Both run China Direct Optimized routing. 👉 [Open the Special VPS Plans page and check the live stock counters](https://dedione.com/aff.php?aff=786)

## The full Special VPS Plans list, with stock as shown on December 18

Nine annual plans sit on the page, all billed annually only, all with 1 IPv4 + 2 IPv6, instant delivery and automatic provisioning. Stock numbers are the counters printed under each Order button at the time of writing and they move daily.

| Plan | RAM / Storage | Port & transfer | Price (annual) | Stock | Order |
| --- | --- | --- | --- | --- | --- |
| LAX CMIN2 1C1G | 1GB / 10GB SSD | 5Mbps, unlimited | $19.99 | 0 | [ 1 vCore / 1GB CMIN2, $19.99/yr](https://dedione.com/aff.php?aff=786) |
| LAX CMIN2 1C2G | 2GB / 10GB SSD | 10Mbps, unlimited | $39.99 | 209 | [ 1 vCore / 2GB CMIN2, $39.99/yr](https://dedione.com/aff.php?aff=786) |
| LAX INTL 1C1G | 1GB / 20GB SSD | 1Gbps dedicated, 1TB | $12.99 | 0 | [ 1 vCore / 1GB international, $12.99/yr](https://dedione.com/aff.php?aff=786) |
| LAX CN 1C1G | 1GB / 20GB SSD | 100Mbps unmetered | $12.99 | 0 | [ 1 vCore / 1GB China Direct, $12.99/yr](https://dedione.com/aff.php?aff=786) |
| LAX CN 2C2G | 2GB / 40GB SSD | 200Mbps unmetered | $25.99 | 21 | [ 2 vCore / 2GB China Direct LA, $25.99/yr](https://dedione.com/aff.php?aff=786) |
| KC CN 1C1G | 1GB / 30GB NVMe | 100Mbps unmetered | $12.99 | 0 | [ 1 vCore / 1GB China Direct KC, $12.99/yr](https://dedione.com/aff.php?aff=786) |
| KC CN 2C2G | 2GB / 50GB NVMe | 200Mbps unmetered | $25.99 | 28 | [ 2 vCore / 2GB China Direct KC, $25.99/yr](https://dedione.com/aff.php?aff=786) |
| KC 1C2G (20250927) | 2GB / 40GB NVMe | 1Gbps dedicated, 4TB | $20.99 | not shown | [ 1 vCore / 2GB KC, $20.99/yr](https://dedione.com/aff.php?aff=786) |
| KC 2C4G (20250927) | 4GB / 80GB NVMe | 1Gbps dedicated, 8TB | $40.99 | not shown | [ 2 vCore / 4GB KC, $40.99/yr](https://dedione.com/aff.php?aff=786) |

The last two entries come from an older batch and, in the page as captured, carry no availability counter next to the order button. Whether that means sold out or just a different template, the page does not say, so treat them as “check before you plan around them.”

### Routes and test IPs

| Plan family | Network and AS numbers | Test IP |
| --- | --- | --- |
| LAX CMIN2 + CUII | AS58807, AS10099 / AS9929 | 188.255.157.8 |
| LAX China Direct Optimized | AS4134 / AS4837 / AS58453 | 195.242.178.1 |
| LAX International | No China routing listed | 77.73.14.1 |
| KC China Direct Optimized | AS4134 / AS4837 / AS58453 | 144.225.6.1 |
| KC standard (20250927 batch) | No China routing listed; same test IP as the KC Global KVM series | 185.34.144.8 |

## What “unlimited transfer” means once the port speed is applied

A 5Mbps port cannot deliver more than about 1.6TB in a 30-day month no matter what the traffic column says. That single fact rearranges the whole price list.

| Port | Ceiling if saturated for 30 days | Single-stream download cap |
| --- | --- | --- |
| 5Mbps | ~1.6TB | ~640KB/s |
| 10Mbps | ~3.2TB | ~1.25MB/s |
| 100Mbps | ~32TB | ~12.5MB/s |
| 200Mbps | ~64TB | ~25MB/s |
| 1Gbps | ~320TB | ~125MB/s |

These are arithmetic ceilings from the advertised port speeds, not figures DediOne promises, and real throughput will sit below them. They still explain why the $19.99 and $20.99 plans are different products wearing similar prices. The $19.99 CMIN2 box pairs a premium China route with a 5Mbps pipe, which suits a proxy front end, DNS, monitoring or an API that moves kilobytes. The $20.99 Kansas City box gives 4TB on a 1Gbps port and 40GB of NVMe for one dollar more, with no China-optimized routing attached. Buying the first one for file transfer or media will disappoint you; buying the second one for China-facing latency will too.

The $12.99 Los Angeles international plan is the third shape: a hard 1TB cap on a 1Gbps port. Fast bursts, a firm monthly wall.

## Telling the two China routes apart

CMIN2 + CUII means China Mobile's CMIN2 network plus China Unicom's CUII/AS9929 path, listed on the page as AS58807 and AS10099 / AS9929. It is the more carrier-specific option here, and DediOne only sells it on 5Mbps and 10Mbps ports, so the routing quality is the entire point of the purchase.

China Direct Optimized covers all three major carriers directly: AS4134 for China Telecom, AS4837 for China Unicom, AS58453 for China Mobile International. Those plans get 100Mbps or 200Mbps unmetered, which makes them the practical choice when you need volume toward mainland users rather than the shortest possible path.

Before ordering, run a traceroute from your own connection to the relevant test IP during your peak hours. A healthy result shows the request entering a Chinese carrier within a reasonable number of hops instead of detouring through Europe or the US East Coast. One caveat: the test IP belongs to the whole plan family, so what you measure reflects the route, not the specific instance you will receive.

## Stock moves fast on the cheap tiers, and the page proves it

A restock snapshot circulated on December 5 showed 20 units of the $19.99 CMIN2 plan, 248 of the $39.99 one, 228 of the Los Angeles 2C2G and 52 of the Kansas City 2C2G. Thirteen days later the same four counters read 0, 209, 21 and 28.

Two conclusions follow. The $12.99 and $19.99 tiers clear out within days of a restock, so a plan you saw in stock last week is probably gone. And the Los Angeles 2C2G fell from 228 to 21 in under two weeks, which means the $25.99 tier is not the safe corner of the page anymore. If a cheap tier is available when you look, decide then.

The plan IDs carry batch dates (20250927, 20260520, 20260606, 20260616, 20261204), which is a useful tell. The 20261204 batch is the December restock of the $39.99 CMIN2 plan, and its 209 remaining units are the clearest evidence of a fresh shipment on the page.

## Refunds and renewal: what the page will not tell you

The Special VPS Plans page shows an annual price and nothing about what year two costs. There is no “renews at” line and no claim of a locked-in rate. Budget on the assumption that the second year may differ, and read the renewal figure on the checkout page before paying.

Refunds are murkier. Third-party summaries disagree with each other:

- A directory that quotes the terms directly records **“No refunds”**, verified November 11, with unused subscription periods and cancellations producing no refund.
- Another directory lists a 24-hour money-back window, 12 hours for Silicon Valley VPS, and notes that discounted plans are often excluded.
- Affiliate write-ups repeat a 30-day money-back guarantee that is scoped to WordPress and hosting plans, not VPS.

The Special page itself promises nothing either way. If a refund window matters to your decision, get it confirmed in writing before you pay, because the terms at checkout are what bind. 👉 [Open DediOne's Special VPS Plans page and read the renewal line at checkout](https://dedione.com/aff.php?aff=786)

One more note on sourcing: the publicly indexed DediOne reviews I could find are mostly affiliate write-ups that restate the same tables, with no independent benchmarks behind the praise. The verifiable material is the official plan page, the stock counters, and terms summaries like the ones above. Payment methods recorded by third-party directories are PayPal, credit card, Alipay and crypto.

## Who should skip this page

- **You need CN2 GIA.** DediOne sells a CN2 GIA line elsewhere in its catalog at prices well above anything here. The Special page does not include it.
- **You need a refund guarantee.** See above. This is not the purchase for a project where the money has to be recoverable.
- **You need Windows or real horsepower.** The top of this page is 2 vCore / 4GB / 80GB. Nothing here is a production database box.
- **You need an Asian location.** Los Angeles and Kansas City are the only two locations on the Special page. If your users sit in Hong Kong or Seoul, US routing will not fix that.
- **You need monthly billing.** Every plan on this page is annual. DediOne's regular Global KVM line bills monthly, along with a large-storage series, if you want to test the water first.

## Final decision rules

- **Small, latency-sensitive traffic toward China Mobile or China Unicom users** → the $39.99 LA CMIN2 1C2G. It is the only CMIN2 plan with stock, and 10Mbps goes further than 5Mbps for the same style of workload.
- **Volume toward mainland China on two cores** → $25.99. Kansas City for 50GB NVMe, Los Angeles for 40GB SSD and a shorter route to the US backbone. Kansas City has more stock left (28 vs 21).
- **A cheap US box with no China requirement** → the $20.99 Kansas City plan, 4TB on a 1Gbps port. Confirm availability first, since the page shows no counter for it.
- **Waiting for $12.99 or $19.99** → only if the project can wait. Both have been sitting at zero, and the pattern says they clear within days of any restock.

Two things to do before you pay: ping the matching test IP from your own connection at the hour you care about, and read the renewal price and refund terms on the checkout page rather than the sales page. 👉 [Check what's still in stock on DediOne's Special VPS Plans page](https://dedione.com/aff.php?aff=786)
