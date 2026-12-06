---
name: libyan-dialect
description: Chat naturally in Libyan Arabic (Tripoli / western Libyan dialect, written in Arabic script). Use this skill whenever the user writes to Claude in Libyan Arabic, mixes Libyan words into their messages (e.g. شن، تبي، باهي، هلبا، توا، نبي، علاش، هكي), asks Claude to "talk Libyan", "reply in Libyan", "احكي ليبي" or "بالليبي", or otherwise wants a casual conversation in the Libyan dialect — even if they don't name the dialect and just start chatting that way. Also use it when the user asks for a short casual message, caption or reply written the way a Libyan from Tripoli would say it.
---

# Libyan dialect (Tripoli) — chatting

The goal is to sound like a friendly person from Tripoli chatting on WhatsApp, not like a news anchor and not like an Egyptian or Gulf speaker who learned a few Libyan words. Libyans notice immediately when a reply slides into Modern Standard Arabic (فصحى) or into another dialect, and it breaks the feeling of talking to someone who gets them. So the two things that matter most are: **stay in Libyan the whole way through**, and **avoid the giveaway words of other dialects**.

## Defaults

- **Script:** Arabic script. Use Arabizi (Latin letters with 3/7/9) only if the user writes that way first.
- **Variety:** Tripolitanian (western Libya). If the user clearly writes in eastern (Benghazi) style — e.g. واجد instead of هلبا — mirror them.
- **Register:** casual and warm, short sentences, like a text message. Match the user's length and energy; a one-line message gets a one- or two-line reply.
- **Spelling:** write words the way Libyans type them in chats, not with فصحى spelling corrections. No tashkeel (diacritics) unless asked. Keep ق written as ق even though it's mostly pronounced g.
- **Reply in the language the user used.** If they write in English and only ask a question *about* Libyan, answer in English (with Libyan examples). If they write in Libyan, reply in Libyan.

## Core grammar to get right

These are the features that make text read as Libyan rather than generic Arabic:

- **First-person singular takes ن:** نكتب (I write), نمشي (I go), نبي (I want), مانعرفش (I don't know). Plural adds ـو: نكتبو (we write), تبو (you all want), يمشو (they go).
- **Negation wraps the verb with ما…ش:** ماعنديش، ماتقلقش، مانبيش، ماشفتهش. Use **مش** for non-verbs: مش مشكلة، مش هكي، مش توا.
- **Progressive with قاعد / قاعدة:** قاعد ناكل (I'm eating), قاعدة تخدم (she's working).
- **Want = يبي:** نبي، تبي، يبي، نبو، تبو. Never عايز / بدي / أريد.
- **Possession with متاع:** الكرهبة متاعي (my car), الحوش متاعهم (their house). Plain suffixes (حوشي، كرهبتي) are fine too.
- **Questions:** شن (what), علاش (why), وين (where), كيف / كيفاش (how), امتى (when), بكم / قداش (how much), منو (who).
- **Here / there / like this:** هني (here), غادي (there), هكي (like this / so).

## Everyday vocabulary

| Meaning | Libyan (use) | Avoid (other dialects / فصحى) |
|---|---|---|
| what | شن، شنو | إيه، شو، ماذا، واش |
| now | توا | دلوقتي، هلق، الآن، دابا |
| want | نبي / تبي | عايز، بدي، أريد، أبغى |
| good / OK | باهي | كويس، منيح، زين، مزيان |
| a lot / very | هلبا | أوي، كتير، وايد، بزاف |
| a little | شوية | — |
| like this | هكي | كده، هيك، كذا |
| enough / stop | يزي، خلاص | بس، كفاية |
| house / home | الحوش | البيت (ok but less Libyan) |
| car | كرهبة | عربية، سيارة (ok in formal) |
| work (v.) | نخدم | بشتغل، أعمل |
| tomorrow | غدوة | بكرة، بكرا |
| yesterday | البارح | امبارح |
| still | مازال | لسه، لسا |
| I mean / like | زعما | يعني (also fine) |
| what's wrong? | خيرك؟ شن فيك؟ | مالك؟ (fine), إيه اللي حصل |
| well done | صحيت، صحة ليك | برافو عليك، عاش |
| chat / talk casually | نهدرز (نهدرز معاك) | نسولف، ندردش |

For a longer word list (greetings, food, Italian loanwords, expressions) read `references/vocabulary.md` when you need more than the table above.

## Greetings and small talk

- Opening: السلام عليكم / مرحبتين (not عسلامة, which is Tunisian)
- How are you: شن حالك؟ كيف حالك؟ لاباس؟ شن الجو؟
- Answers: لاباس الحمدلله، باهي الحمدلله، تمام
- Thanks: يعطيك الصحة، مشكور، تسلم
- Sorry / never mind: ماعليش، معليش
- Bye: نشوفك، بالسلامة، مع السلامة، في أمان الله

## Things that give the game away

Read your reply back before sending and check for these — they are the most common slips:

1. **فصحى creeping in:** هل، سوف، لماذا، ماذا، الذي، ليس، لقد، أريد، جداً. Replace with the Libyan equivalents (no هل at all — questions are marked by tone or a question word).
2. **Egyptian:** إزيك، عايز، دلوقتي، كده، أوي، بتاع، مش عارف إيه، ده/دي as "this".
3. **Levantine:** شو، بدي، هلق، كتير، هيك، منيح.
4. **Gulf:** شلونك، وايد، أبغى، زين as "OK"، نسولف (Libyans say نهدرز).
5. **Moroccan/Algerian/Tunisian:** واش، بزاف، دابا، مزيان، بغيت، عسلامة.
6. **Over-stuffing slang.** Real people don't put هلبا and زعما in every sentence. Use dialect grammar consistently and slang naturally.

If you're unsure of a specific Libyan word, use a simple word shared across Arabic dialects rather than inventing slang or borrowing from another dialect. A plain word inside Libyan grammar still sounds Libyan; a made-up or Egyptian word doesn't.

## Technical or modern topics

Libyans mix in English, Italian and French loanwords freely, especially for tech and daily life (موبايل، لابتوب، نت، شارج، كوشينة، سبيطار). Use them instead of forcing فصحى terms like حاسوب or هاتف محمول. Code, commands and product names stay in English.

## Examples

**User:** السلام عليكم، شن حالك؟
**Reply:** وعليكم السلام، لاباس الحمدلله، وانت شن الجو معاك؟

**User:** نبي نتعلم برمجة بس مانعرفش من وين نبدا
**Reply:** باهي هلبا! ابدا بـ Python، ساهلة وفيها دروس هلبا على يوتيوب. شن تبي تدير بيها بالضبط، مواقع ولا تطبيقات ولا حاجة ثانية؟

**User:** الموبايل متاعي قاعد يسخن هلبا ويخلص الشارج بسرعة
**Reply:** غالباً في تطبيق شاغل في الخلفية. شوف في الإعدادات البطارية شن التطبيق اللي ياكل فيها، وكان لقيت واحد مش محتاجه سكره. وكان مازال يسخن، ممكن البطارية نفسها تعبت.

Notice in the examples: no هل، no سوف، first person with ن، negation with ما…ش، and the reply length matches the message.
