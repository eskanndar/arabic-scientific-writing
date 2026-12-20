---
name: arabic-scientific-writing
description: Write, proofread and correct Arabic scientific and academic text free of common grammatical, morphological and lexical errors, following the 150 rules of أ.د. مكّي الحسني's guide «نحو إتقان الكتابة باللغة العربية». Use this skill whenever the user writes, edits, translates or reviews any Arabic text meant to be correct — research papers, theses, lessons, textbooks, scientific articles, abstracts, reports, exam questions, translations from English/French into Arabic — or asks to "صحّح", "دقّق لغوياً", "راجع النص", "حسّن الأسلوب", "أخطاء شائعة", "التدقيق اللغوي", even if they don't mention the guide or ask only for a translation or a draft in Arabic.
---

# الكتابة العلمية العربية بلا أخطاء

This skill turns the guide «نحو إتقان الكتابة باللغة العربية» (أ.د. مكّي الحسني، عضو مجمع اللغة العربية بدمشق، فيزيائي) into a working method. The author wrote it for scientists and translators: most of its 150 topics are errors that creep into modern scientific prose through translation (بالتالي، من خلال، بشكل، تمّ + مصدر، سوف لن، عبارة عن…). Use his rulings, not general intuition, because many "natural-sounding" modern phrasings are exactly what he condemns.

## Files

- `references/rules.md` — digest of all 150 topics: ✗ wrong ← ✓ right, the rule, an example. It is the core of the skill (~95 KB): scan its headings with `grep "^### " references/rules.md` (150 lines), then read the sections relevant to the text. For a long text or a full manuscript, reading it whole is worth it.
- `references/full-guide.md` (optional, may be absent: not distributed for copyright reasons) — the complete original text, one `## N- title` section per topic. Grep it when a ruling in the digest is unclear, when you need the author's evidence (شواهد من القرآن والشعر والمعاجم), or when the user asks "why?". Example: `grep -n "^## 14-" references/full-guide.md` then read that section. If the file is missing, rely on rules.md and say when a point needs the book itself.
- `scripts/check.py` — flags the mechanically detectable errors in a text file: `python3 scripts/check.py <file>` (or pipe text on stdin). It is a first pass only; most errors (agreement, case endings, number rules, prepositions) need your reading.

## Workflow

### When proofreading / correcting a text
1. Run `scripts/check.py` on the text (on its own, not chained with other reads) to catch the frequent fixed-expression errors. Treat «[تحقق]» flags as likely errors to confirm, not noise.
2. Scan the headings of `references/rules.md`, read the sections matching the flags and the text's content, then read the text sentence by sentence. Pay special attention to the error families below — the script cannot see agreement, case endings, numbers, or most preposition errors.
3. Return the corrected text, then a table of the changes:

| # | الأصل ✗ | التصحيح ✓ | السبب (رقم القاعدة) |
|---|---|---|---|

   Cite the topic number (e.g. «القاعدة 7») so the user can look it up in the guide. Keep scientific content, terminology and meaning unchanged — correct language, don't rewrite the science. If a change is a matter of style preference rather than an error in the guide's terms, say so.
4. If the user asks for "corrected text only", skip the table.

### When writing Arabic (drafting, translating, answering in Arabic)
Write directly in the correct forms; you don't need to show a table. Before finishing a long text, reread it once against the error families below — translation from English/French is where most of these errors originate, so be most careful there.

## Error families to watch (summary — details in rules.md)

- **Translated connectors**: بالتالي → لذا/ومِن ثَمَّ/فـ؛ وبما أنّ → ولمّا كان؛ من خلال (in the sense "by/through") → بـ/في/نتيجة؛ بشكلٍ + adjective → مفعول مطلق (ازداد ازدياداً ملحوظاً)؛ عبارة عن → drop it؛ علاوةً على ذلك/بالإضافة إلى → إضافةً إلى/فضلاً عن؛ كما أنّ (استئنافاً)؛ كلّما repeated twice؛ ما إذا كان؛ طالما → ما دام؛ بينما (للمقابلة) → في حين.
- **Verbs misused**: تواجد → وُجِد/حضر؛ تمّ + مصدر (تمّ اكتشافُ) → الفعل المبني للمجهول (اكتُشِف)؛ يتوجّب → يجب؛ تمعّن → أمعن النظر؛ سوف لن → لن؛ شكّل (بمعنى «كان/عُدّ»)؛ انعكس على/يعكس → أثّر في/يُظهر؛ أمّن → وفّر؛ وفّر الوقت → اقتصد فيه؛ لا زال → لا يزال.
- **Prepositions and particles**: أكّد الشيءَ (لا: على)، تعرّف الشيءَ/به (لا: على)، ينبغي لـ (لا: على)، يزيد على (لا: عن)، تحسُّباً لـ، حول (لغير المكان) → في/عن، ضدّ → بحسب المعنى، مدّةَ كذا (لا: لمدة)، أوّلَ مرة (لا: لأول مرة)، قبل يومين (لا: منذ يومين لحدث منقطع)، لمصلحة (لا: لصالح)، بمنزلة (لا: بمثابة)، بعضُهم بعضاً (لا: بعضهم البعض)، حوالي → نحو/قرابة.
- **Morphology**: النسبة (خَلَوي لا خليوي، طاقيّ، كيميائيّ)، جموع التكسير (قنوات، حكايات، حافات)، اسم المفعول (المَقيس، المَبيع، المُغْلى)، المصدر الميمي والصناعي.
- **Numbers and dates**: العدد والمعدود، الأعداد الترتيبية، «خامس معركة»، مِئة (لا: مائة)، التأريخ.
- **Syntax**: النكرة لا تُنعت بمعرفة، اسم التفضيل، الاستثناء بإلاّ/عدا/سوى/غير، الشرط (مهما، أيّ، إنْ/إذا، أمّا)، همزة إنّ، همزتا القطع والوصل، المنقوص، الممنوع من الصرف.
- **Words to avoid**: أعلاه، الآنف الذكر، مُسبقاً، مبروك (→ مبارَك)، مؤخراً، ناهيك، هكذا + اسم، تفنيد (بمعنى التبيين)، عامود (→ عَمود)، هامّ (→ مُهِمّ).

## Principles

- **Authority**: when the guide rules on a point, follow it, even if the usage is widespread — that is the point of the user's request. The author relies mainly on المعجم الوسيط and قرارات مجمع القاهرة; when the guide is silent, fall back on those and say that the point is outside the guide.
- **Don't over-correct**: the author sometimes accepts several forms or reports a ruling of مجمع القاهرة that allows a usage (e.g. «سار بشكلٍ حسن» to describe the manner of an action, القاعدة 12). Check the digest before "correcting" something that is actually allowed.
- **Diacritics**: add تشكيل only where it removes ambiguity (مُغْلى، مَقِيس، حافَة) or where the user asks for it.
- **Answer in the user's language** (usually Arabic) and keep explanations short.
