---
title: "Cheaper chips, longer reign? My take on H100 rental prices and GPU-backed loans"
date: 2026-11-24
summary: "I think chips must get cheaper for today's AI winners to keep their lead. But H100 rental prices went back up in 2026, and loans backed by GPUs add a real risk."
cover: /images/20261124-chip-price-ai-era/01-h100.webp
---

I think chips need to get **cheaper** for the companies making money today to hold their lead for a long time. But when I looked up the numbers, chip prices in 2026 were actually rising again. This is my personal view, not a proof.

![NVIDIA H100](/images/20261124-chip-price-ai-era/01-h100.webp)

(Photo: Geekerwan, CC BY 3.0, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:NVIDIA_H100_(%E6%9E%81%E5%AE%A2%E6%B9%BEGeekerwan)_011.png))

## Chip prices fell, then started rising again

Renting an H100 cost about $8 an hour right after launch, then fell to $1–2 ([Crypto Briefing](https://cryptobriefing.com/nvidia-h100-gpu-rental-costs-surge/)). From October 2025 it started climbing again.

| When | H100 rent per hour | Source |
|---|---|---|
| Right after launch | about $8 | [Crypto Briefing](https://cryptobriefing.com/nvidia-h100-gpu-rental-costs-surge/) |
| Oct 2025 | $1.70 (1-year contract) | SemiAnalysis, [Akash](https://akash.network/the-bid/h100-rental-price-2026-cost-per-hour/) |
| Mar 2026 | $2.35 (1-year contract) | same |
| Oct 2026 | $2.88 (Silicon Data index) | [FourWeekMBA](https://fourweekmba.com/ai-nvidia-h100-rent-hits-2-88-an-hour-up-44-since-december/) |

![Chart of H100 rental prices. The methods differ, so read it as a trend](/images/20261124-chip-price-ai-era/02-h100-대여료.webp)

Demand outran supply, so prices rose again. So my view is not "chips are getting cheaper" but "**chips need to get cheaper, and they are not yet**."

## Cheaper chips make it harder to enter

Chips take a huge upfront investment that is paid back over years. A company that already has the factories and customers can survive lower prices.

A newcomer cannot. When prices are high, the math works: pay the big upfront cost and earn it back someday. When prices drop, that math breaks. The payback period gets longer, and the leaders move on to the next generation in the meantime. So the cheaper chips get, the fewer new rivals appear, and today's winners stay on top longer.

## Cheaper chips grow the whole market

Lower prices also grow the market. Companies and countries that hesitated over compute costs come in, and each one adds chip demand again.

**Physical AI**, robots that move in the real world, also needs cheap chips. NVIDIA announced at GTC 2026 that it is taking physical AI into the real world with robotics partners ([NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world)). Every machine needs its own chips, so without lower prices it is hard to leave the lab.

![NVIDIA's robotics and physical AI ecosystem image](/images/20261124-chip-price-ai-era/03-피지컬-AI.webp)

(Photo: [NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world))

## The risk on that path: money borrowed against chips

Some AI infrastructure companies bought expensive chips and **borrowed money using those chips as collateral**. CoreWeave is the best-known case.

| Item | Details | Source |
|---|---|---|
| Mar 2026 loan | $8.5B, the largest chip-backed loan of its kind, tied to Meta contracts worth at least $19B | [Bloomberg](https://www.bloomberg.com/news/articles/2026-03-31/coreweave-crwv-raises-8-5-billion-gpu-loan-backed-by-meta-deal) |
| Aug 2026 loan | $2.6B at a wider spread; about 5-year term while customer contracts average about 3 years | [The Energy Mag](https://theenergymag.com/news/2026-08-11/coreweave-ai-2-6-billion-wider-spread/) |
| Rates by customer | Same chips: +2.25pt for strong customers, +4.5–5.5pt for weaker ones | [Wing VC](https://www.wing.vc/content/how-the-gpu-became-collateral) |

![How chips and customer contracts are bundled as collateral](/images/20261124-chip-price-ai-era/04-칩-담보-구조.webp)

The number that bothers me most is "5-year loan, 3-year contracts." For two years after the contracts end, those chips must keep earning to repay the debt. If chip prices fall or a new generation makes old chips worth less, lenders will ask for more collateral or pull money back. Companies short on cash would have to borrow again at higher rates, and if AI companies fall one after another, the whole market could shake.

So cheaper chips are good for the leaders and dangerous for companies that borrowed against chips.

| If chip prices fall | My view |
|---|---|
| New rivals | Fewer, because the payback math fails |
| Companies and countries using AI | More, demand grows again |
| Physical AI | Closer |
| Chip-backed loans | Collateral loses value, rates rise, weaker firms shake first |

## Still a win in the short and long run

I think lower chip prices pay off for the leaders both short and long term. There may be one round of financial pain, but cutting off rivals and taking the bigger demand is worth more.

Right now, though, prices are rising, and I do not know how big or when the pain will be. This is less a conclusion than a note of what is in my head now. I plan to come back later and check whether I was right.
