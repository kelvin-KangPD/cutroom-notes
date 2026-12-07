---
title: "Feeling the compute shortage firsthand: I broke the review bottleneck, then hit a 17-hour GPU render queue"
date: 2026-12-07
summary: "Once reasoning broke through the bottleneck of human judgment, the graphics card became the new bottleneck."
cover: /images/20261207-gpu-bottleneck/01-병목이동.webp
---

Once reasoning broke through the bottleneck of human judgment, the graphics card became the new bottleneck.

![The bottleneck moving from human judgment to the GPU, and next to power](/images/20261207-gpu-bottleneck/01-병목이동.webp)

## The bottleneck was always my eyes

Until now, the slowest part of my video work was human judgment.

When AI made a video, I played each preview one by one, found what was wrong, asked for fixes, and checked again. I had to see with my own eyes whether subtitles had drifted, whether a cut felt awkward, whether an object had slipped off screen. Finishing one episode meant repeating this several times.

In the end, my speed was set by how fast I could watch and decide.

## Lint and a phone review page broke through it

The first change was a lint check. It catches the errors I used to hunt for by eye before anything is rendered, so the fixes needed at review time dropped fast. As the model's reasoning improved, more videos came out right the first time.

The second change was how I review. Before, to look at one video I had to open its work chat, check the result and type up the fixes. With many videos, just hopping between chats took a whole day.

So I connected to my home desktop with Tailscale and built a review page that opens straight on my phone.

![The review page on a phone: 23 videos waiting, with "request fix" and "render" buttons](/images/20261207-gpu-bottleneck/02-시사페이지.webp)

That day, 23 videos were waiting for review. If a scene looks off, I type a comment right there and send a "request fix". If it looks fine, one "render" button starts the render.

![Scrolling through the review page](/images/20261207-gpu-bottleneck/03-시사-넘기기.gif)

No more opening chats, no more sitting at the desk. I can finish reviews on my phone from the sofa or on the move.

![Review workflow before and after](/images/20261207-gpu-bottleneck/04-전후비교.webp)

If lint cut down what needed fixing, the review page cut the time spent checking. Together they broke the human-side bottleneck. The price: every press of "render" added one more slot to the render queue.

## Then the GPU choked

Once review got faster, finished work piled up in the render queue. Ten, twenty at a time. When I ran the backlog all at once, more than ten Blender instances were open. I asked Claude in another chat how long was left, and it estimated **over 17 hours**.

I used to be slow and the GPU sat idle. Now the GPU is slow and I wait.

So I decided to pull in my laptop's graphics card too. I turned on an SSH server on the laptop and linked it with Tailscale so the desktop could drive the laptop directly. This is different from TeamViewer-style screen sharing. The Claude on the desktop hands a whole task over to the laptop by command and runs it there. I set up the laptop side from my phone, by asking the Claude session attached to the laptop (Remote Control).

![Asking the laptop's Claude to set up SSH from a phone (account name and IPs blurred)](/images/20261207-gpu-bottleneck/05-노트북SSH.webp)

That did not shrink the 17 hours. What changed was the **order**. Instead of more than ten Blender jobs running at once, only two run at a time and the rest wait in line. Jobs that were all crammed onto one GPU, tripping each other up, now flow through one after another.

Adding one more computer widens the bottleneck; it does not remove it. The queue grows faster than my GPUs do.

## The GPU shortage from the news reached my desk

This is not just me. All through 2026, "GPU shortage" was a news regular.

| News | Details |
|---|---|
| Gaming GPU supply cut | A report that Nvidia told board partners gaming GPU supply would fall 20–30% from November 2026 to January 2027, to shift volume toward AI server chips (Android Headlines; not officially confirmed by Nvidia) |
| Graphics card prices rising | A report that MSI called 2026 its "most difficult" year and plans to raise RTX 50 series prices by 15–30% (Wccftech). Memory shortages and AI demand were named as the causes |
| Memory shortage too | Reports continued that as production shifted to high-bandwidth memory (HBM) for AI, memory prices for ordinary graphics cards rose as well |

The better AI gets, the more physical compute it takes to turn its output into real video files. The "compute shortage" I had only heard about in data center stories, I felt directly through one graphics card.

## Is power next?

If the GPU bottleneck breaks too, power might be next.

![IEA outlook: data centre electricity from 485 TWh to 950 TWh](/images/20261207-gpu-bottleneck/06-데이터센터전력.webp)

The International Energy Agency (IEA) expects global data centre electricity use to nearly double, from 485 TWh in 2025 to about 950 TWh in 2030. That would be about 3% of world electricity demand in 2030. I made the chart myself from the IEA figures.

At a personal scale, though, power does not look like a bottleneck yet. Adding one laptop will not run my house out of electricity. For now, my bottleneck is not the power bill but the price of graphics cards.

So this is where I am. I climbed out of the judgment bottleneck and fell into the **graphics card swamp**.

## Sources

| Topic | Link |
|---|---|
| Gaming GPU supply cut report | [Android Headlines](https://www.androidheadlines.com/2026/11/nvidia-cuts-rtx-50-series-gpu-supply.html) |
| MSI price increase report | [Wccftech](https://wccftech.com/msi-calls-2026-the-most-difficult-year-as-it-faces-severe-memory-and-gpu-shortages/) |
| Data centre electricity outlook | [IEA, Key Questions on Energy and AI](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary) |
