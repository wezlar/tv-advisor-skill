# tv-advisor

A skill that helps you choose a TV. It works like a good shop assistant with nothing to sell: it asks a few short questions, checks current prices and reviews, then gives you 3 to 5 options with one clear best fit.

Prices and shops are for the UK.

I built it after replacing my own TV and finding the choice harder than it should be.

## What it does

- Asks two or three questions at a time: budget, size, what you watch or play, how bright the room is, and what you like about your current TV.
- Compares all brands unless you rule some out, and always covers Amazon alongside other shops.
- Keeps its main pick within your budget. A TV just over it can appear as one to consider, marked "Over budget by £X".
- Looks for three independent reviews of its main pick, and says so if it finds fewer.
- Explains screen types like QLED, Mini LED, Micro RGB and OLED in plain words.
- If you've already fallen for a TV that doesn't suit you, it says why once, then respects your choice.

It needs an AI tool that can search the web. Some shops block that, so it can miss prices or see old ones. Check the price and the full model code before you buy.

## Use it with Claude Code

```
/plugin marketplace add wezlar/tv-advisor-skill
/plugin install tv-advisor@tv-advisor-skill
```

Then ask something like "help me choose a new TV".

## Use it with Claude (claude.ai)

1. Build the package from the repo folder:
   ```sh
   git archive --prefix=tv-advisor/ -o tv-advisor.zip HEAD:skills/tv-advisor
   ```
2. In claude.ai, open Settings and find the Skills section.
3. Upload `tv-advisor.zip`.

## What's in the repo

| Path | What it is |
| --- | --- |
| [`skills/tv-advisor/SKILL.md`](skills/tv-advisor/SKILL.md) | The instructions |
| [`skills/tv-advisor/references/tv-types.md`](skills/tv-advisor/references/tv-types.md) | Guide to screen types, only read when needed |
| [`evals/`](evals) | Three test shoppers, with the checks each reply should pass |
| `.claude-plugin/` | Lets Claude Code install it |

## How I tested it

I wrote three test shoppers: one who doesn't know where to start, one with a bright room and a firm budget, and one who loves a TV that doesn't suit them. Each was run with and without the skill, and the replies marked against a list of checks.

| Round | With the skill | Without it | What changed next |
| --- | --- | --- | --- |
| 1 | 12/16 | 4/16 | It recommended a £999 TV to someone with £950. Added a rule to judge the budget at the till, and to start with price comparison sites. |
| 2 | 16/16 | 4/16 | It passed everything, but picked TVs without reading a review. Added the three-review rule and harder checks. |
| 3 | 17/19 | 5/19 | It picked a TV that was out of stock. My first fix made it recommend nothing in budget, so I rewrote the rule and ran that shopper again. |

The two checks it still fails: it found only one current price for its best fit in one test, and in another it didn't say to check who the Amazon seller is.

Treat the scores as a guide, not proof. There was one counted run per shopper per round, the checks are based on the skill's own rules, and Claude marked the replies as well as helping write the skill. Prices also change daily, so the same test can give a different TV.

To run the tests yourself with Claude Code:

```sh
claude plugin eval . --allow-tools WebFetch
```

## Built with

I decided how it should behave and corrected it after each round. Claude helped with the writing, testing and marking.

## Licence

[MIT](LICENSE)
