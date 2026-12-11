# Theory-Guided Translation

[中文说明](README.zh.md)

Only for translations that are important, complex or demanding in style. Through pre-translation analysis, checks on terminology and context, and targeted revision, it aims to be accurate and natural while keeping the source's tone, structure and genre features.

It suits literary works and criticism, academic articles, news reports, policy documents, legal texts and the like. Each gets a different approach: literary texts focus on the author's voice, rhythm and rhetoric; news on information hierarchy, sourcing and factual qualification; legal texts on terminology, scope of obligations and ambiguity. Provide the source text and, if you can, the language direction, purpose, target readers and the kind of output you want.

**It is best for people who care about the translation process**: who want to see the initial judgements, the evidence checked, the reasons for each trade-off and what remains uncertain, not just a finished text. For example, translation students and teachers, or translators who must justify choices to an editor or client.

You don't need it to get the gist, handle everyday email, or translate general text in a pair machine translation already handles well.

## What it does

1. **Analyses** the text: type, readers, difficulties, what may be sacrificed
2. **Drafts**, with explicit rules for word order, dialogue and reference
3. **Verifies** terms, names and quotations (needs web search; otherwise it lists what to check)
4. **Annotates** the key translation techniques
5. **Revises**, reporting problems and fixes in a table
6. **Delivers** the final text, marks uncertainties and lists context notes separately
7. **Exports** a glossary on request

After the full translation it offers editing suited to the genre. The translation itself adds no explanations.

## More than one job: choose what you need

Besides refined translation, it can write English in a chosen style and adapt news.

| You want | Say |
|---|---|
| Plain English (after the GOV.UK style guidance) | Translate into plain English |
| Academic English with a vocabulary table | Into English, academic style |
| Technical, news or everyday English; British or American spelling | News style, British spelling |
| A translation theory for literary text (Nida, Venuti, Benjamin, Nabokov, Berman, Yan Fu, Fu Lei and others) | Use Venuti's foreignization |
| A glossary or name dictionary applied | Attach the file |
| Contract and legal clauses | These are contract clauses |
| News adaptation: headline and lead, cuts and restructuring, short brief, background, with a change list | Then adapt it into a 150-word brief |
| Other post-editing (literary, official, contracts) | Pick from the options offered after the translation |

## Without installing the skill

[`prompts.txt`](prompts.txt) has short step-by-step prompts (Chinese and English). Copy the ones you need.

## Install

The skill is one file: `theory-guided-translation/SKILL.md`.

**Claude app:** zip the `theory-guided-translation` folder (the folder itself must be at the top of the ZIP), then go to Customize > Skills > "+" > Create skill > Upload a skill. Code execution must be enabled.

**Claude Code:** copy the folder to `~/.claude/skills/`.

**Codex:** copy the folder to `~/.agents/skills/`.

## Use

Ask for a refined or theory-guided translation, in your own language:

> Refined translation into English, British spelling, for a news site: ...

> 精校翻译，西译中，文学，傅雷“神似”：……

In Claude Code you can also type `/theory-guided-translation`; in Codex, `$theory-guided-translation`.

You can also specify a regional variety, a glossary or reference files, or say "concise" if you don't want to see every step.

## Limits

- Informally tested by one person, mainly between Chinese, English and Spanish. It is written for any language pair, but others are barely tested.
- Output quality depends on the model. The same skill gave noticeably different results in different tools.
- Revision by the same model misses things. Have a person check anything that matters.
- Not a certified translation and not legal advice.
- The full workflow is long and uses many more tokens than a plain request.

## References

Material studied while building and revising the skill (some only in part):

- 蔡力坚. 《公文翻译：译·注·评》. 北京：清华大学出版社, 2016.
- 常福良. 《西班牙语和汉语中的形象用法及有关翻译问题》. 北京：首都师范大学出版社, 2003.
- 李长栓、陈达遵. 《联合国文件翻译教程》. 北京：中国对外翻译出版有限公司, 2014.
- 马会娟、苗菊（编著）. 《当代西方翻译理论选读》. 北京：外语教学与研究出版社, 2009.
- 尚京华、李新宇（编著）. 《国际新闻编译》. 北京：中国传媒大学出版社, 2016.
- 王东风. 《文学翻译译注评》. 北京：清华大学出版社, 2017.
- Hervey, S., Higgins, I. & Haywood, L. M. (1995). *Thinking Spanish Translation: A Course in Translation Method: Spanish to English*. London: Routledge.
- Robinson, D. *Western Translation Theory: From Herodotus to Nietzsche* (2nd ed.). Routledge.

Other theories and guides named in the rules: Reiss's text types, skopos theory, Molina and Hurtado Albir (2002), Berman's deforming tendencies, Joan Pinkham's *The Translator's Guide to Chinglish* and GOV.UK writing guidance.

These are distilled into working rules; read the originals for the arguments. None of the material is included in this repository.

## Feedback

Issues are welcome, especially a source text, the output, and what a good translator would have done. Only share text you have the right to share.

## Author and licence

**Author:** Rong Wang

Drafted and revised with the assistance of Claude (Anthropic); the author set the direction, tested it and made the decisions. December 2026.

© 2026 Rong Wang. Released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (full text in `LICENSE`). You may use and adapt it, including commercially, if you give credit and indicate any changes.
