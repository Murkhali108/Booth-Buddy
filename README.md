# Booth Buddy

Conversation tools for the people, and the kiosk, behind the **Sri Sri Tattva USA (SST)** booth.

## IKIC skill

Most people who stop at a booth can tell you what they want. Fewer can tell you why, and the
why is where the real conversation lives. Someone asks for "something for sleep." Four gentle
questions later, it turns out they want to be patient with their children again.

[`.claude/skills/ikic`](.claude/skills/ikic/SKILL.md) is a guide to
having that conversation in three to five minutes. It takes the "5 Whys," a tool built for
diagnosing machines, and uses it as an act of attention instead. It finds the root of what a
visitor is after, offers it back to them in a single sentence, and only then reaches for the
SST USA catalog. Even then it suggests no more than three things: a supplement for a concern,
something for daily care, a dosha kit or Ayurveda consultation, or a gift.

Start it in Claude Code with `/ikic`. It works in two modes:
- **Kiosk:** Claude talks with the visitor directly.
- **Coach:** booth staff type what the visitor said and get the next question to ask. Staff
  can also ask for a role-play to practise, with a short mentor's note afterwards.

| File | What's in it |
|---|---|
| [SKILL.md](.claude/skills/ikic/SKILL.md) | The method: five movements (welcome, surface want, the ladder, reflection, match) and the rules of character, privacy and stepping aside |
| [catalog.md](.claude/skills/ikic/catalog.md) | SST USA products arranged by human concern, website prices, the products that call for a medicine question first, and the language of honest claims |
| [question-bank.md](.claude/skills/ikic/question-bank.md) | Question wordings, field notes on sample conversations, and a printable staff card |
| [training/deep-slp-founder-story.md](.claude/skills/ikic/training/deep-slp-founder-story.md) | A practice story: a startup founder on sleeping pills asks about Deep-SLP. Includes honest answers to common Deep-SLP questions |
| [training/chyawanprash-playbook.md](.claude/skills/ikic/training/chyawanprash-playbook.md) | How to find the visitors Chyawanprash honestly fits, what to say and avoid, and the website's own cautions |
| [training/phone-habit-sleep-roots.md](.claude/skills/ikic/training/phone-habit-sleep-roots.md) | Finding the root when a visitor can't sleep, keeps checking their phone and can't break the habit |
| [training/henna-shikakai-playbook.md](.claude/skills/ikic/training/henna-shikakai-playbook.md) | How to find the visitors the Henna Shikakai Shampoo honestly fits, what to say and avoid, and when to step aside |

*The voice and ideas are inspired by David Brooks, especially* How to Know a Person *(2023).
Not written or endorsed by him.*

> The skill informs choices. It does not give medical advice.

## IKIC Helper Guide for a Grade 4 volunteer

[`docs/IKIC-Helper-Guide-Grade-4.pdf`](docs/IKIC-Helper-Guide-Grade-4.pdf) is an 11-page,
printable version of IKIC written for a 4th-grade booth volunteer. It teaches five steps (say
hi, listen, ask "why" kindly, say it back, bring a grown-up), so the child listens and then hands
every product, health and money question to their grown-up partner. It includes role-play cards,
a star check, a ready check for the grown-up to sign, and a pocket card to cut out.

## Booth price list

[`docs/SST-Booth-Price-List.pdf`](docs/SST-Booth-Price-List.pdf) is a two-page, letter-size price
list by category, with website prices from **2026-12-15**. The front has personal care, kitchen and
gifts. The back has the herbs and supplements, with the medicine question at the top and the
heart, kidney and hormone products in a separate "Ask your doctor first" box. The holiday gift-card
bonus line expires on Dec 31, 2026; reprint after that.

## Keeping faith with the facts

The catalog was read from srisritattvausa.com on **2026-12-12**. Prices move and seasonal
bundles come and go. Before each event, check `catalog.md` against the website and the booth
packing list. When they disagree, the booth wins.

## The booth app

`app/index.html` is the IKIC skill as a live chat coach for reps at the booth. The rep types or speaks what the visitor just said, and the guide answers in real time with the next line to say. Nothing is scripted ahead of time.

It follows the five movements: welcome, hear the want, ask kind whys, say it back, then two or three honest options with website prices. It asks the medicine question before any supplement and steps aside to a doctor or pharmacist when it should. It uses only the products and facts in the IKIC catalog.

Open it in the Claude app or at claude.ai, since the replies come from Claude. **New visitor** clears the conversation. The page saves nothing. Reps shouldn't type names.
