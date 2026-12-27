# Skills for people who sell homes, cars and luxury

Twelve free [Agent Skills](https://agentskills.io) for real estate agents, car dealers and people who sell watches, jewelry and other luxury pieces. They work out the numbers, fill in the paperwork and explain the rules in plain words.

They're plain text files. They run no code and need no account or key.

## Use it

- **In Claude:** add the plugin and you have all twelve. Then ask your question, and Claude picks the skill that fits.
- **One skill:** open its page below, download the file for Claude and add it under your skills.
- **In another AI tool:** run `npx skills add elitice/skills` and choose the ones you need.

## Try it

- "I sold a home for $640,000 at 2.5% and my split is 70/30. What do I take home?"
- "Is it cheaper to lease or buy a $45,000 car if I keep it for six years?"
- "I want to sell used cars from a small lot in Ohio. What do I need?"
- "Fill in a consignment agreement for a steel watch I'm selling for a client."

## What's in it

### Real estate

| Skill | What it does | On the web |
| --- | --- | --- |
| [Real estate commission calculator](skills/elitice-real-estate-commission-calculator/SKILL.md) | What an agent takes home after splits, fees and tax | [Open](https://www.elitice.com/tools/real-estate-commission-calculator) |
| [Home sale proceeds calculator](skills/elitice-home-sale-proceeds-calculator/SKILL.md) | What a seller keeps, as a net sheet | [Open](https://www.elitice.com/tools/home-sale-proceeds-calculator) |
| [Price per square foot calculator](skills/elitice-price-per-square-foot-calculator/SKILL.md) | What recent sales say a home is worth | [Open](https://www.elitice.com/tools/price-per-square-foot-calculator) |
| [Open house sign-in sheet](skills/elitice-open-house-sign-in-sheet/SKILL.md) | The sheet, and a follow-up for everyone who signed | [Open](https://www.elitice.com/templates/open-house-sign-in-sheet) |
| [The buyer agency agreement](skills/elitice-buyer-agency-agreement/SKILL.md) | The US agreement in plain words, and a check of your draft | [Open](https://www.elitice.com/guides/buyer-agency-agreement) |
| [Cash on cash return calculator](skills/elitice-cash-on-cash-return-calculator/SKILL.md) | What a financed rental earns on the cash you put in | [Open](https://www.elitice.com/tools/cash-on-cash-return-calculator) |

### Cars

| Skill | What it does | On the web |
| --- | --- | --- |
| [How to get a dealer license](skills/elitice-how-to-get-a-dealer-license/SKILL.md) | A plan for a US dealer license, for one state and address | [Open](https://www.elitice.com/guides/how-to-get-a-dealer-license) |
| [Car dealership calculator](skills/elitice-car-dealership-break-even-calculator/SKILL.md) | How many cars a lot has to sell each month | [Open](https://www.elitice.com/tools/car-dealership-break-even-calculator) |
| [Lease vs buy car calculator](skills/elitice-lease-vs-buy-car-calculator/SKILL.md) | Which one costs less over the same months | [Open](https://www.elitice.com/tools/lease-vs-buy-car-calculator) |

### Watches, jewelry and other luxury

| Skill | What it does | On the web |
| --- | --- | --- |
| [Consignment agreement](skills/elitice-consignment-agreement-template/SKILL.md) | Fills in an agreement for one piece, or checks someone else's | [Open](https://www.elitice.com/templates/consignment-agreement-template) |
| [How consignment works](skills/elitice-how-consignment-works/SKILL.md) | Buying a piece or selling it for the owner, with the amounts | [Open](https://www.elitice.com/guides/how-consignment-works) |

### Any small business

| Skill | What it does | On the web |
| --- | --- | --- |
| [Employee cost calculator](skills/elitice-employee-cost-calculator/SKILL.md) | What a US employee costs in a year | [Open](https://www.elitice.com/tools/employee-cost-calculator) |

## What happens with your numbers

- The skills only give Claude instructions and reference text. They connect to nothing, store nothing and send us nothing.
- Seven calculators can write a link to the same calculator on elitice.com, with your numbers in it. Nothing happens until someone opens that link. Then the page fills in those numbers. Don't want a link? Say so.
- The dealer license skill links to a page for each state. Claude opens one only if you say yes.
- What we do with visits to the site is in our [privacy policy](https://www.elitice.com/privacy).

## Before you rely on it

- The results are estimates from the numbers you give. They aren't legal, tax or financial advice.
- Rules on commissions, contracts, licenses and tax differ from place to place, so check what applies to you.
- Have a lawyer in your state read an agreement before anyone signs it.
- An AI can get things wrong. Read what it writes before you send it to a client, and tell them AI helped.

## If something doesn't work

- **Claude doesn't use the skill:** name it, for example "use the Elitice lease vs buy calculator".
- **A result looks wrong:** ask which numbers it assumed, and give your own.
- **Something is wrong or out of date:** open an issue here, or write to hello@elitice.com. Use that address for security problems too.

## Who made this

[Elitice](https://www.elitice.com), a library and chat for people who sell homes, cars and luxury. The same tools are free to use there without an AI.

## License

Free to use in your own work. Please don't resell the files or publish them as your own. See [LICENSE.md](LICENSE.md). The open house sign-in sheet is the exception: that one is under the [MIT License](skills/elitice-open-house-sign-in-sheet/LICENSE.txt).
