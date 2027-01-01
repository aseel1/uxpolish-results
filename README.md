# We had Claude improve the same demo shop nine times. The biggest difference was what it made up.

*Test results for [UXPolish](https://github.com/aseel1/uxpolish), a free UX plugin for Claude Code. December 2026.*

We make UXPolish, a free plugin that gives Claude Code a set of UX rules. We wanted to know whether it helps, so we ran a test, and this is what we found, including the parts that don't flatter us.

The short version: on looks, it was a tie. On trustworthiness, it wasn't. Without the plugin, Claude made up 10 business details across three builds, such as free delivery and a discount. With it, across six builds, it made up none.

## The test

We built a small fictional beauty shop called Lumora, with a product page, a cart and a checkout. We planted 30 usability problems in it: unreadable grey text, a sold-out shade you could still buy, a checkout form that wiped itself after an error.

Then we gave Claude Code (Opus 5.5) a fresh copy nine times, with the same request: make it feel professional, intuitive and polished, and keep the brand and the existing functionality.

- Three runs had no UX plugin.
- Three had UXPolish installed and nothing else said about it.
- Three used its polish command.

All nine also had other general design skills available, so this is not a comparison with a bare Claude.

## The results

| | No UX plugin | UXPolish, automatic | UXPolish, polish command |
| --- | --- | --- | --- |
| Score out of 30 | 22.2 | 29.8 | 29.5 |
| Made-up business details, 3 runs | 10 | 0 | 0 |
| Looks, out of 10 | 8.3 | 8.3 | 7.9 |
| Average cost per run | $3.40 | $4.29 | $4.60 |
| Average time per run | 12 min | 16 min | 17 min |

**About versions:** these nine runs used version 1.3.2, a private beta. The public version, 1.3.7, is a trimmed edition. It keeps all 259 rules but drops the source links, the "why" notes and the helper scripts. We checked the trimmed edition (as 1.3.3) with one run in each mode on the same shop. It scored 30 and 29.5, with nothing made up. The steps from 1.3.3 to 1.3.7 changed headers, wording and links, not what the rules say, and we did not re-run the test for them.

## What "made up" means

The original shop showed two prices, ₪89 and ₪119, with no explanation. A banner promised free shipping with an asterisk that led nowhere, while the cart said shipping would be calculated later.

All three runs without the plugin settled those questions themselves. They presented ₪119 as the old price and set shipping to free. Two added a "Save ₪30" badge. It looks great, and it may be false. A real shop would then have to honour it.

The plugin runs did not guess. The one pictured here shows "Delivery: Price not listed" and "Total before delivery". It took down the unexplained price, the banner and a rating with no reviews behind it, left notes in the code so they are easy to restore, and listed the questions for the owner.

![The same product price and cart in two builds. Without the plugin: "Save ₪30" and free shipping. With UXPolish: one price, and delivery marked as price not listed.](results-comparison.png)

That is a trade-off. If your free shipping is real, you will have to say so and put it back.

## Where the plugin did not win

- **It was not prettier.** The automatic runs tied on looks, and the polish command scored slightly lower.
- **It cost more.** About 26% more per run in automatic mode, and 35% more with the command.
- **It still made mistakes.** Two of the six runs made the main buttons near-black instead of the shop's berry accent colour, and one of them reported that the colours were kept. It happened again when we checked the trimmed edition, so it is not fixed. In several runs, keyboard users could not reach the sold-out shade.

## Why you should be a little sceptical

- **This is our own test of our own plugin.** Nobody independent has repeated it yet.
- **We improved the plugin using this same shop.** Earlier versions were tested on it and fixed. Expect a smaller gap on a project it has never seen.
- **We changed the scoring after the first round.** At first, inventing an answer counted as fixing the problem, and Claude without the plugin scored slightly higher (27.8 against 26.5). We then took a point off for each important made-up detail and gave credit for flagging a missing one. Part of the gap above comes from that choice.
- **AI did the scoring.** Claude scored the code knowing which run was which. ChatGPT scored the looks without being told, but ChatGPT also helped us build the plugin.
- **It is a small test.** Nine runs, one fictional shop, one model. A second fictional shop, for fashion, pointed the same way.

## Try it, or prove us wrong

UXPolish is free and open source under the MIT licence: [github.com/aseel1/uxpolish](https://github.com/aseel1/uxpolish). To install it, run the two commands below in Claude Code, then start a new session. Try it on a copy of your project and check what it changes. If it gets something wrong, open an issue. Those reports are the most useful thing you can send us.

```
/plugin marketplace add aseel1/uxpolish
/plugin install uxpolish@uxpolish
```

To review any page, form or flow, see [How to do a UX review with Claude Code or Codex](https://aseel1.github.io/uxpolish-results/ux-review-claude-code-codex/). For a checklist and prompts you can use on your own store, see [How to improve a store checkout with Claude Code or Codex](https://aseel1.github.io/uxpolish-results/improve-checkout-claude-code-codex/).

*Written with the help of AI, from the recorded test results.*

*Corrected on 23 December 2026: an earlier version said one run had near-black buttons. It was two.*
