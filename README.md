<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/about/logo-dark.svg">
    <img src="docs/about/logo.svg" height="84" alt="Rawshan">
  </picture>
</p>
<!-- /logo -->

# Rawshan | روشن

A working register for Saudi Arabia's Essential Cybersecurity Controls (ECC-2:2024), issued by the National Cybersecurity Authority (NCA). Set the status of each of the 108 controls and see readiness for each of the four domains and overall. It runs in the browser in Arabic and English, and comes with an MCP server.

Open it at **https://rawshan.3li.info**

[بالعربية](#بالعربية)

![The register in Arabic: the readiness summary, the list of domains and the controls](media/register-ar.png)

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

The repository does not copy the NCA's wording. Control numbers, titles and page numbers follow its official English text. The summaries, the crosswalk and the notes are our own work and are kept apart from the official text. Rawshan is not affiliated with or endorsed by the NCA.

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

روشن سجل عمل للضوابط الأساسية للأمن السيبراني في المملكة العربية السعودية، وهي الإصدار ECC-2 لعام 2024 الصادر عن الهيئة الوطنية للأمن السيبراني، فتحدد حالة كل ضابط من الضوابط وعددها 108، وترى الجاهزية لكل مكون من المكونات الأربعة ثم الجاهزية الإجمالية.

### كيف تستخدمه

1. قيم الضوابط، ولكل ضابط ملخص بالعربية والإنجليزية ورقم صفحته في وثيقة الهيئة، فاختر له مطبق أو مطبق جزئيا أو غير مطبق أو غير منطبق، واكتب ملاحظتك.
2. اقرأ النتيجة لكل مكون وللسجل كله، ومعها مستوى من مبدئي إلى محكم.
3. اعرف ما يلزمك غيرها، ففي قسم قابلية التطبيق على من تنطبق ضوابط الأنظمة الحساسة والأنظمة التشغيلية والحوسبة السحابية والبيانات والعمل عن بعد.
4. ارجع إلى المقابلة لتعرف ما يقابل كل مكون فرعي في ISO 27001 وNIST CSF 2.0.
5. راجع أهم التزامات نظام حماية البيانات الشخصية التي ترافق الضوابط.
6. اطبع التقرير، أو صدر التقييم في ملف JSON يقرؤه خادم MCP ويحسب نتيجته.

ويبقى كل ما تكتبه في متصفحك، فلا حسابات ولا تتبع، ولا يخرج التقييم من جهازك إلا إذا صدرته.

### كيف تحسب الجاهزية

تحسب الجاهزية من الضوابط التي قيمتها وحدها، فللمطبق منها نقطة كاملة وللمطبق جزئيا نصف نقطة، ولا يدخل غير المنطبق في الحساب، والمستوى مبدئي دون 30 بالمئة، وقيد التطوير من 30، ومحدد من 60، ومحكم من 85.

### المصادر

الضوابط ملك للهيئة الوطنية للأمن السيبراني، وأرقامها وعناوينها وأرقام صفحاتها من نصها الإنجليزي الرسمي، أما الملخصات والمقابلة والملاحظات فمن عملنا ومفصولة عن النص الرسمي، ولا صلة لروشن بالهيئة ولم تعتمده.

</div>

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

Rawshan is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). In 2026 the Saudi authority issued a schedule of penalties and a new edition of its cryptographic standards. Each went into the register with its link and date, and then into the book. It adds:

- Which NCA framework applies to which kind of organisation (chapter 3, National Cybersecurity Governance)
- The 108 essential controls of Saudi Arabia (chapter 4, Laws, Regulations, and Standards)
- The main duties in the Saudi Personal Data Protection Law (chapter 10, Data Protection and Privacy Engineering)
- What each subdomain matches in ISO 27001 and NIST CSF, the base of a control matrix (chapter 11, Security Architecture in Practice)

The [About page](https://rawshan.3li.info/about/en/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

روشن سجل عمل للضوابط الأساسية للأمن السيبراني في السعودية، تقيم به كل ضابط وتعرف ما بقي عليك.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

في 2026 أصدرت الهيئة السعودية جدول المخالفات والعقوبات ونسخة جديدة من المعايير الوطنية للتشفير، فدخل كل منهما السجل برابطه وتاريخه ثم وصل إلى الكتاب.

- الضوابط السعودية الأساسية وعددها 108، ملخصة بالعربية والإنجليزية (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- أي أطر الهيئة الوطنية للأمن السيبراني ينطبق على أي جهة (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- أهم التزامات نظام حماية البيانات الشخصية السعودي (الفصل 11، أمن البيانات والخصوصية)
- ما يقابل كل مكون فرعي في ISO 27001 وNIST CSF، وهو نواة مصفوفة الضوابط في المعمارية (الفصل 13، المعمارية الأمنية)

في [صفحة عن الأداة](https://rawshan.3li.info/about/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## License

MIT. The Essential Cybersecurity Controls belong to the NCA. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
