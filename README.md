# <img src="docs/about/mark.svg" width="36" height="36" alt="" align="center"> Rawshan | روشن

<!-- film -->
![Ten seconds of Rawshan: an invented organisation marks its four backup controls, then shows what is left](docs/about/flow-en.gif)

Assess Saudi Arabia’s Essential Cybersecurity Controls and see what is left.

**[Open it](https://rawshan.3li.info/)** | [How it works](https://rawshan.3li.info/about/en/) | [بالعربية](#بالعربية)
<!-- /film -->

The controls are the ECC-2:2024 of the National Cybersecurity Authority (NCA). Rawshan runs in the browser, in Arabic and English, and comes with an MCP server.

## How to use it

1. **Assess the controls.** The 108 controls sit in 4 domains and 28 subdomains. Each has a summary in both languages and its page number in the NCA document. Mark it as implemented, partially implemented, not implemented or not applicable, and add a note.
2. **Read the result.** Readiness is worked out for each domain and overall, with a level from initial to managed.
3. **See what else applies to you.** The ECC is the minimum. The applicability tab says who needs the NCA controls for critical systems, operational technology, cloud, data and telework.
4. **Look up a standard.** The crosswalk lists the ISO 27001 and NIST CSF 2.0 references for each subdomain. The MCP server can also start from one of those references.
5. **Check the privacy law.** The PDPL tab lists the main duties in the Saudi Personal Data Protection Law that sit beside the controls.
6. **Keep the result.** Print the report, or export the assessment as JSON. The MCP server reads that file and scores it.

Everything stays in the browser. There is no server, no account and no tracking, and the assessment leaves the device only when you export it.

![The readiness report in English: overall readiness, counts and readiness by domain](media/report-en.png)

## How readiness is worked out

Readiness is the score over the controls you have assessed, leaving out the ones you mark as not applicable.

| Status | Score |
| --- | --- |
| Implemented | 1 |
| Partially implemented | 0.5 |
| Not implemented | 0 |
| Not applicable | left out |

Below 30 percent the level is initial, from 30 developing, from 60 defined and from 85 managed.

## Sources

| Source | Used for |
| --- | --- |
| NCA Essential Cybersecurity Controls, ECC-2:2024 | Control numbers, domain and subdomain titles, page numbers |
| Saudi Personal Data Protection Law (PDPL) | The data protection duties |
| NIST Cybersecurity Framework 2.0 and ISO/IEC 27001 | The crosswalk |
| NCA National Cryptographic Standards (NCS-2:2026, issued 13 December 2026) | Referenced by the cryptography controls |
| NCA schedule of cybersecurity violations and penalties, October 2026 | What it costs to ignore the controls |

The repository does not copy the NCA's wording. Control numbers, titles and page numbers follow its official English text, and the Arabic titles are the NCA's own. The summaries, the crosswalk and the notes are our own work and are kept apart from the official text. Rawshan is not affiliated with or endorsed by the NCA.

## MCP server

A read-only server with no dependencies that works offline from the bundled data.

```json
{
  "mcpServers": {
    "rawshan": { "command": "npx", "args": ["-y", "github:SiteQ8/Rawshan"] }
  }
}
```

From a clone, run `node mcp/server.mjs`. To try it without a client, run `npm run selftest`.

| Tool | What it returns |
| --- | --- |
| `ecc_overview` | The four domains, counts and official sources |
| `ecc_list_domains` | The 4 domains with subdomain and control counts |
| `ecc_list_subdomains` | The 28 subdomains with titles, objectives and counts |
| `ecc_get_control` | One control: summary, subdomain, official page and mappings |
| `ecc_search_controls` | Controls matching words in English or Arabic, by domain |
| `ecc_crosswalk` | An ECC subdomain to ISO 27001 and NIST CSF 2.0, or the reverse |
| `ecc_pdpl_obligations` | The main PDPL duties, by word |
| `ecc_families` | The NCA control families and who each applies to |
| `ecc_readiness_report` | Readiness, levels and the gaps by priority for a saved assessment |
| `ecc_sources` | The official sources and the provenance note |

## Work on it

```sh
npm run build       # put docs/data/bundle.json together from data/src
npm run check       # fail if the committed bundle is out of date
npm test            # the tests
npm run preflight   # build, guards and tests together
```

The site is plain HTML, CSS and JavaScript under `docs/`. The data lives in `data/src/` as small JSON files, and the site and the server both read the one `bundle.json` made from them.

## The name

A rawshan (روشن) is the carved wooden window of old houses in the Hijaz. People inside can see the street, and nobody in the street can see in.

## بالعربية

<div dir="rtl">

<!-- film-ar -->
![عشر ثوان من روشن، جهة مختلقة تحدد حالة ضوابط النسخ الاحتياطي الأربعة ثم تعرض ما بقي عليها](docs/about/flow.gif)

قيم جهتك على الضوابط الأساسية للأمن السيبراني في السعودية، واعرف ما بقي عليك منها.

**[افتحها](https://rawshan.3li.info/)** | [شرحها](https://rawshan.3li.info/about/)
<!-- /film-ar -->

الضوابط هي الإصدار ECC-2 لعام 2024 الصادر عن الهيئة الوطنية للأمن السيبراني وعددها 108، ويعمل روشن في المتصفح بالعربية والإنجليزية ومعه خادم MCP.

### كيف تستخدمه

1. حدد حالة كل ضابط من الضوابط الموزعة على 4 مكونات و28 مكونا فرعيا، مطبق أو مطبق جزئيا أو غير مطبق أو غير منطبق، واكتب ملاحظتك، ومع كل ضابط ملخص بالعربية والإنجليزية ورقم صفحته في وثيقة الهيئة.
2. اقرأ النتيجة لكل مكون وللسجل كله، ومعها مستوى من مبدئي إلى محكم.
3. اعرف ما يلزمك سواها، فقسم قابلية التطبيق يبين من تنطبق عليه ضوابط الأنظمة الحساسة والأنظمة التشغيلية والحوسبة السحابية والبيانات والعمل عن بعد.
4. ارجع إلى المقابلة لتعرف ما يقابل كل مكون فرعي في ISO 27001 وNIST CSF 2.0.
5. راجع أهم التزامات نظام حماية البيانات الشخصية التي ترافق الضوابط.
6. اطبع التقرير، أو احفظ التقييم في ملف JSON يقرؤه خادم MCP ويحسب نتيجته.

ويبقى كل ما تكتبه في متصفحك، فلا حسابات ولا تتبع، ولا يخرج التقييم من جهازك إلا إذا صدرته.

### كيف تحسب الجاهزية

تحسب الجاهزية من الضوابط التي قيمتها وحدها، فللمطبق منها نقطة كاملة وللمطبق جزئيا نصف نقطة، ولا يدخل غير المنطبق في الحساب، والمستوى مبدئي دون 30 بالمئة، وقيد التطوير من 30، ومحدد من 60، ومحكم من 85.

### المصادر

الضوابط ملك للهيئة الوطنية للأمن السيبراني، وأرقامها وأرقام صفحاتها من نصها الإنجليزي الرسمي، وعناوينها بالعربية كما تسميها الهيئة، أما الملخصات والمقابلة والملاحظات فمن عملنا ومفصولة عن النص الرسمي، ولا صلة لروشن بالهيئة ولم تعتمده.

</div>

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The essential controls are part of the chapter on laws and standards in my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), and their match in ISO 27001 is part of the chapter on architecture. When the Authority issued its schedule of violations and penalties in 2026, I added it to the register first and then to the book.

Rawshan is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## في كتابي

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

الضوابط الأساسية من موضوعات فصل الحوكمة في كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/)، وما يقابلها في ISO 27001 في فصل المعمارية، وحين أصدرت الهيئة في 2026 جدول المخالفات والعقوبات أضفته إلى السجل أولا ثم إلى الكتاب الإنجليزي.

روشن من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## License

MIT. The Essential Cybersecurity Controls belong to the NCA. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
