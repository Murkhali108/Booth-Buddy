# Booth Buddy

Conversation tools for staff and kiosks at the **Sri Sri Tattva USA (SST)** booth.

## SST Booth: 5 Whys skill

[`.claude/skills/sst-booth-5-whys`](.claude/skills/sst-booth-5-whys/SKILL.md) guides a three- to
five-minute conversation with a booth visitor. It finds the real reason behind what they ask for
("something for sleep" → "I want to be patient with my kids again"), reflects that back, and
only then matches it to the SST USA catalog. It offers no more than three options: a supplement
for a concern, personal care, a dosha kit or Ayurveda consultation, or a gift bundle.

Start it in Claude Code with `/sst-booth-5-whys`. It works in two modes:
- **Kiosk:** Claude talks with the visitor directly.
- **Coach:** booth staff type what the visitor said and get the next question to ask. Staff can
  also ask for a role-play to practise, with feedback afterwards.

| File | What's in it |
|---|---|
| [SKILL.md](.claude/skills/sst-booth-5-whys/SKILL.md) | The method: five movements (welcome, surface want, the why ladder, reflection, match) and the honesty, privacy and step-aside rules |
| [catalog.md](.claude/skills/sst-booth-5-whys/catalog.md) | SST USA products sorted by need, website prices, products that need a medicine question first, and the claims language to use and avoid |
| [question-bank.md](.claude/skills/sst-booth-5-whys/question-bank.md) | Question wordings, sample conversations for each need, and a printable staff card |

> The skill informs choices. It does not give medical advice.

## Keeping it current

The catalog was read from srisritattvausa.com on **2026-12-12**. Before each event, check
prices, best sellers and seasonal bundles against the website and the booth packing list, and
update `catalog.md`. Booth stock and prices win over the file.
