# Changelog

- 2027-01-02: Add 187 contracts from the first quarter of 2023 to the licensing contract table, which now has 2,499. That quarter is still coming in: 88% of its filings have been checked, and the rest follow later. The pages say so next to the period, which is now about four years of filings (2023-01-03 to 2026-10-27). No contract left the table. Of these, 300 contracts have a value in every column, up from 276. Readers went through every contract file that the program had set aside, and read every new contract in full.

- 2026-12-31: Add 204 contracts from the second quarter of 2023 to the licensing contract table, which now has 2,312. The period is now about three and a half years of filings (2023-04-03 to 2026-10-27). No contract left the table. Of these, 276 contracts have a value in every column, up from 266. Readers went through every contract file that the program had set aside, and read every new contract in full. Counts of earlier deals rose for some older contracts, because more early contracts are now visible. The pages now take the period from the data, so the next quarter needs no change of text.

- 2026-12-29: Start the contract explorer with one plain table of all 27 columns. Number columns show mean, spread, median and range; category columns show their most common values; names and links show how many different values they hold. Every column also shows how many contracts have a value, no such term, or a hidden value. It opens with the 266 contracts that have a value in every column, and one choice in the filter row switches every view, chart and table between these and all contracts. The data analysis page has the same tables.

- 2026-12-28: Make the interactive contract charts easier to read and to use. Each chart now opens with one sentence that gives the result, then the number of contracts behind it and what is left out. Three main filters stay in view and the others open on request. A view can be saved on the device and opened again in a meeting, the browser's back button returns to the last view, and every table has its own download. Groups with fewer than 30 contracts are hollow gray dots. The table of two columns now adds up to 100% in each row: the first version said so but showed only the eight largest groups. The nine pictures on the data analysis page follow the new design.

- 2026-12-28: Add interactive charts and descriptive statistics for the licensing contracts of the latest three years of filings. The new page shows any column as a distribution, a cumulative curve or groups, puts two columns against each other, and builds the three statistics tables for any filter. A click on a mark lists the contracts behind it with their SEC files, and the address keeps the view for a meeting. The data analysis page now holds the same results as 12 tables with 9 pictures. Analysis reports can carry pictures from now on.

- 2026-12-28: Add 17 contracts to the licensing contract table, which now has 2,108. They come from 4,055 files of the third quarter of 2023 that were downloaded later; the period stays the latest three years of filings (2023-07-03 to 2026-10-27). No contract left the table. Readers went through every contract file that the program had set aside and found 6 of the 17.

- 2026-12-26: Explain every column of the main licensing contract table: meaning, the rule used to decide it, the unit and a real example, in both languages. The guide stands on the pipeline page and in the field notes. Five columns now say their unit in the name: license_fee_orig_ccy, milestone_total_orig_ccy, has_milestone_payment, licensor_prior_deals_count and licensee_prior_deals_count. No value changed.

- 2026-12-26: Give every project of the workspace its own folder. The programs, tests, catalog and documents of this site now stand in one folder. The contract collection, the shared royalty data, the mindful index, the local-news models and the literature each have their own folder with programs, data, documents and tests. One small settings file tells the site where the other projects are. Links, tests and the build follow the new places, and the content of this site stays the same. Each Stata project now needs one line for its folder, and the news models are one complete do-file instead of two templates. Files that no program uses are kept apart in a list with their size and the reason. The public README now gives the current number of tables and columns.

- 2026-12-26: Cut the main licensing contract table further, from 33 to 27 columns, so that rarely filled columns do not make it look empty. Six-digit CUSIP, gvkey and permno move to the detail table. The local file now has the same columns as the public download. Correct the yearly fee of 31 contracts in the detail table.

- 2026-12-26: Cut the main licensing contract table from 44 to 33 columns. It keeps the requested fields and four company codes for each side: CIK, six-digit CUSIP, gvkey and permno. The other 11 columns, among them the payment note, LEI and Capital IQ id, move to the detail table unchanged. The public download now has 27 columns.

- 2026-12-26: Let the mindful index run for one product type at a time. One line in the settings file chooses the product types, and a run replaces only their rows in the result files. The settings, words, brands and single corrections of each product type now stand in one block that the Stata editor can fold. A new do-file computes the index a second time with the method of the reference paper, as far as its text describes it, and puts both series next to each other. The automated test checks this file by hand-calculated shares, and checks that a run with one product type leaves all other results unchanged. In the check of the largest buyers, households exactly at the one percent limit now always stay in, so every run gives the same numbers.

- 2026-12-26: Settle the open choices of the ten-category mindful index. Milk now includes coconut milk drinks, which the data provider files under juice. Canned coconut milk for cooking stays out, also when the provider calls it a milk alternative. Deodorants with alum are regular products, because alum is an aluminum compound. One shampoo brand leaves the list, because the date of its formula change is unknown. The paper products index carries a flag for the years since 2021, when recycled wording is no longer visible, so it is a lower bound there. The settings can now take a few mindful products from a product module that belongs to another category. A new do-file computes other versions of the index, each with one changed rule. The check file now also looks at outliers: products with an unusual price per unit, the largest buyers and households with one purchase. The automated test covers these parts.

- 2026-12-26: Fill the missing cells of the licensing contract table. They fall from 4,293 to 539: 1,456 now hold a value, and 2,264 are confirmed as not existing (NA). Most of what is left are amounts that 262 contracts black out and no public document prints. The table has 2,091 contracts in the latest three years of filings, after 14 repeated filings were merged and one wrong merge was split. Royalty form, contract type, role of the filer and company codes are corrected. A new section of the pipeline page shows where each kind of value was found and how to check it.

- 2026-12-25: Extend the mindful index workflow to all ten product categories of the reference paper: milk, eggs, cereal, laundry detergent, paper products, deodorant, diapers, pads, shampoo, and packaged apples and tomatoes. Every category uses the same ordered rule, and a new category still needs only new settings. The package-size check now compares prices within one product module and year, and old multipacks take the number of packs from the product name. The yearly table also shows how many households bought a mindful product. The automated test covers six categories with fictional data.

- 2026-12-25: Connect the local-news models to the main mindful index. A new do-file follows the same counties and households over the measured newspaper directory years, and tests whether county size or earlier trends explain a link.

- 2026-12-25: Read all 221,533 excluded files again, which adds 143 licensing contracts (2,104 in all). The main table shrinks from 95 to 44 columns, and the most complete contracts come first. The other fields stay in the detail table.

- 2026-12-25: Extend the mindful index checks. The workflow now tests every yearly change against its sampling error and against the change of the same households, and lists the products behind each clear drop. A sixth do-file draws the new index next to an older version and compares it with a published chart. The check file cites public price data and published studies for the 2019 pause in cage-free eggs.

- 2026-12-25: Recheck the licensing contract dataset from the SEC index to the main table. It grows from 1,459 to 1,962 contracts, from 39,638 candidate files in the latest three years of filings. New sources are filings downloaded since the first list, exhibit types never screened before, and files the first screening had dropped. Every cell now has a value, NA (no such term) or missing (hidden or not found). Every contract in the main table was read again field by field; a sample of 110 shows 88% to 100% correct by field. Contract dates, company countries, company codes and repeated contracts are corrected. Public payment terms move into the main fields with a source column, so the dictionary has 208 fields.

- 2026-12-25: Add a five-file Stata workflow that builds the household mindful index for any product category. All categories share one ordered rule: provider class, product name, other products, related labels, then regular products. A narrower version without related labels is saved for comparison. A settings file holds the modules, words and units, so a new category needs no code change. The workflow follows products across barcode changes, treats lasting and changeable product traits differently, checks package sizes with prices, links county codes and prints the same checks for every category. A fictional test covers each rule with shares calculated by hand.

- 2026-12-24: Point the household residence-code do-file to the corrected all-year index. Document how to check trends across a change in product-text format, and require a full rerun after a rule change so every related column stays consistent.

- 2026-12-24: Add a dataset download beside the field-definition export on the EDGAR · Technology Licensing Contracts page. It is one CSV table with one row per contract. Codes from data vendors are left out; CIK and LEI are kept.

- 2026-12-24: Read the SEC reports of the filers for hidden payment terms: 1,935 reports from 8-Ks to prospectuses. Public terms now cover 506 of the 633 contracts that hide an amount, up from 204, including 432 of the 540 hidden royalties. Add yearly fees and the kind of source; the dictionary grows to 213 fields. Correct the licensor and licensee of three contracts. The local site offers the complete contract dataset as one ZIP file; the public site does not include it, because it holds licensed company codes.

- 2026-12-24: Add public payment terms and more company codes to the technology licensing contracts. News releases, company pages and news reports give terms for 204 of the 633 contracts that hide an amount; each figure keeps its link and sentence. Company codes now include LEI, PermID, FactSet, Revelio, BoardEx, MSCI, RepRisk, RavenPack, Datastream, I/B/E/S, OptionMetrics, DealScan, SEDOL, registration numbers and ROR ids. The dictionary grows to 209 fields in seven tables. Five misread licence fees and one contract date are corrected, and companies listed under two names are merged.

- 2026-12-24: Add company identifiers to the technology licensing contracts: gvkey, permno, permco, ticker, CUSIP, ISIN, Capital IQ id and current parent, with the matching rule for each company. The dictionary grows to 160 fields; examples of licensed codes are made up. Correct registrant CIKs that had been given to counterparties.

- 2026-12-23: Add the EDGAR · Technology Licensing Contracts dataset: 1,459 contracts from 34,066 candidate files in the latest three years of filings (Q3 2023 to Q3 2026), with 131 documented fields in six tables and six summary tables with underlined subtotals and totals.

- 2026-12-23: Publish the contract database pipeline in separate English and Traditional Chinese pages. They list the rules, keywords and file counts at each stage, accuracy checks, update steps and next improvements.

- 2026-12-22: Document the EDGAR screening rules, keywords, counts at each step and treatment of overlapping matches. Keep the one-page overview and offer a separate print option for the full method.

- 2026-12-22: Add a printable bilingual flowchart below the EDGAR screening table. It shows how the two passes contribute to the final counts and explains how the five one-way examples were chosen.

- 2026-12-22: Label the EDGAR exhibit subtotal and grand total with their components. Mark the subtotal with a single underline and the grand total with a double underline.

- 2026-12-22: Display the five-row EDGAR screening table and coverage notes directly in the analysis page in English and Traditional Chinese. Remove the separate PDF download.

- 2026-12-22: Restrict the five featured cases to one-way technology licences. Show the licensor and licensee on each card. The screening table still covers all candidates.

- 2026-12-22: Add a one-page English summary of technology licensing candidates in SEC exhibits, with five bilingual cases on software, patents and manufacturing. Each case links the filed agreement and separates the filing date from the contract date.

- 2026-11-24: Remove the category legend above the B2B case highlights.

- 2026-11-24: Reread the five B2B licence agreements in full. Add an original-sentence column to every case table and two governance rows on infringement enforcement and use after the licensee ends the contract; correct several terms, spell out English abbreviations at first use and refresh bundled font coverage.

- 2026-11-24: Group Data analysis entries under collapsible date headings. Present the five B2B licence cases with dated titles, tagged gov, perf and attr highlights, folded clause evidence and collapsed tables; remove repeated rows and generic fields.

- 2026-11-24: Pin the five B2B case highlights to exact excerpts and clause locations. Identify each case’s distinctive contract terms and label companion filings by the evidence they provide.

- 2026-11-23: Add five bilingual company-to-company EDGAR licence cases covering pharmaceuticals, embedded software, industrial recycling, solar equipment and diagnostics. Include royalty bases, use rights, governance, outcome evidence and companion exhibits.

- 2026-11-17: Place opening highlights on the standalone Navy–DarkPulse licence analysis and simplify its bilingual explanations while preserving source passages and contract terms.
- 2026-11-17: Add bilingual opening highlights to the EDGAR contract comparison and simplify its explanations, with direct source links and preserved clause evidence.

- 2026-11-17: Add a bilingual standalone patent-licence example in Data analysis and repair Chinese text in the earlier comparison.

- 2026-11-17: Keep the paper's egg description rule as the main specification; normalize standalone hyphenated abbreviations with brand-boundary checks and retain unsmoothed annual diagnostics.

- 2026-11-17: Clarify original-versus-expanded classification comparisons and record source, quantity, weighting and category-scope checks; preserve existing numerical results and private audit evidence.

- 2026-11-16: Export reviewed before/after trend figures and annual comparison tables from completed Stata rule-comparison results; preserve the original reports.

- 2026-11-16: Add a reproducible all-year rule-comparison workflow with separate original and revised household indices, quantity reconciliation and sample checks.

- 2026-11-16: Record annual trend diagnostics and primary-method checks; keep conditional classification sensitivities separate from the original index results.

- 2026-11-16: Add a step-by-step Stata workflow for linking annual household residence codes to existing indices, with preserved observations and explicit match checks.

- 2026-11-10: Add reproducible county/state concentration summaries, cumulative-share charts and ranked tables to the local descriptive report; align page order and measurement labels.

- 2026-11-10: Label descriptive report pages, figures and table columns with their measurement units; place county counts before decline rates and remove redundant introductory paragraphs.

- 2026-11-10: Remove the remaining figure-reading paragraph from the local descriptive report; retain data, formulas and audit records.

- 2026-11-10: Clarify sample counts, annual trip ratios and county-versus-newspaper units; add explicit percentage-rate exports and streamline report charts, tables and formula footnotes. Preserve existing audit logs during rendering.

- 2026-11-10: Consolidate local descriptive figures and tables into one dated, self-contained TeX/PDF report.

- 2026-11-10: Extend annual input adapters and summary exports; add reproducible TeX/PDF descriptive figures with consistent styling and preserved local checks.

- 2026-11-10: Refresh bundled font coverage for the latest reviewed text and verify interface style checks.

- 2026-11-10: Add reproducible local descriptive summaries with explicit observation intervals, change definitions and saved data outputs.

- 2026-11-09: Add a bilingual two-contract royalty comparison with field-level source evidence, grant status and related-document limits in Data analysis.

- 2026-11-07: Isolate stale private work claims while preserving ownership checks and resumable records.

- 2026-11-05: Use consistent mindful-index package names and update the documentation links.

- 2026-11-05: Prepare a portable Stata handoff with concise instructions, shared settings and source-reuse checks; preserve prior local analysis records. Keep the package folder and documentation aligned. Complete the build-test fixture for bundled fonts.

- 2026-11-05: Preserve private diagnostics during local contention and bound incomplete background maintenance.

- 2026-11-05: Use one visual vocabulary for sources, AI verification, unresolved items and data scope across the dictionary, methods, readings and contract excerpts.

- 2026-11-05: Complete English interface coverage for local-only pages; published pages are unchanged.

- 2026-11-05: Serve Inter and Noto Sans TC with the site so text renders consistently and Chinese stays legible at small sizes; both fonts are licensed under the SIL Open Font License 1.1.

- 2026-11-05: Describe the site's content on the landing page and make dataset card links quieter.

- 2026-11-05: Enlarge interface reading sizes, raise small control targets and shorten the sticky header on every page in both languages.

- 2026-11-05: Raise interface text contrast to at least 4.5:1 and reduce interface font weights to two levels across both languages.

- 2026-11-05: Show dictionary headings and dataset fact labels in the selected language, and write English section labels in sentence case.

- 2026-11-05: Add a repeatable interface style audit and update browser checks for wide-table lazy rendering; published pages are unchanged.

- 2026-11-05: Number the five data sources and match diagram text to body text in both language versions of the methods handout.

- 2026-11-05: Compact private reading-document footnotes and verify the resulting pagination.

- 2026-11-05: Simplify private reading-document front matter and reference formatting while retaining the complete bibliography.

- 2026-11-05: Refine private reading-format conventions and verify the final document layout; reviewed public research content remains unchanged.

- 2026-11-05: Refine private reading-artifact layout and document reusable bilingual editorial conventions; preserve reviewed research metadata.

- 2026-11-05: Add a bilingual advertising-demand methods handout, source-linked equations and an interactive research workflow; verify formula rendering, language switching and pipeline geometry while preserving source-scope limits.

- 2026-11-04: Isolate private maintenance work from transfer scheduling while retaining integrity checks and resumable records.

- 2026-11-03: Clarify licensing parties and the governance-to-performance framework; simplify the three-IV tables while retaining source excerpts and coding conditions.

- 2026-11-03: Name the three EDGAR governance constructs and clarify their framework classification in both languages; preserve clause evidence and measurement rules.

- 2026-11-03: Clarify bilingual explanations of the three EDGAR governance IVs while preserving original excerpts, coding rules, source links and prior evidence.

- 2026-11-03: Add a reviewed EDGAR comparison for three governance IVs, with original clause excerpts, coding rules, outcome-linkage limits and bilingual source tables; preserve earlier analyses.

- 2026-11-03: Refine private clause-based variable definitions with explicit conditions, source checks and missing-information states; reviewed public analyses remain unchanged.

- 2026-11-02: Complete private literature measurement records and source-integrity checks; preserve equation-specific roles, unresolved source details and the existing reviewed public comparison.

- 2026-11-02: Add a reviewed, source-linked comparison of contractual control terms, with explicit selection and performance-measurement limits; preserve the existing agreement study.

- 2026-11-02: Extend the private analysis walkthrough with explicit model definitions, complete assumption records and reproducible sensitivity audits; outputs remain local.

- 2026-11-02: Add a private geographic analysis walkthrough with fixed specifications, source-timing checks and separate causal-design limits; numerical results remain local.

- 2026-11-02: Add a private source-figure comparison with explicit reading precision and sample distinctions; published research summaries are unchanged.

- 2026-11-02: Rename the private data workspace, link field and classification references, and keep primary measures separate from source-evidence sensitivities.

- 2026-11-02: Correct shared private product classification and sample handling, retain quantity diagnostics and strengthen paired-year regression checks; prior runs remain preserved.

- 2026-11-02: Decode private source package-size representation, validate converted counts and verify absolute quantities in paired-year Stata checks while preserving raw caches and prior runs.

- 2026-11-02: Clarify separate classification, quantity and sample-selection diagnostics for the private Stata workflow; retain prior runs and published research summaries.

- 2026-11-02: Preserve full product text and normalize equivalent unit labels in the common private Stata workflow.

- 2026-11-02: Add year-specific input normalization and paired-year checks while keeping a common private Stata analysis specification.

- 2026-11-02: Extend the private Stata workflow with reviewed category mapping, explicit module comments and separate construction diagnostics while retaining earlier execution evidence.

- 2026-11-02: Fix repeat execution of private Stata preparation while preserving completed inputs and prior logs.

- 2026-11-02: Consolidate private Stata entry points and shared analysis steps while preserving historical execution evidence.

- 2026-11-02: Clarify the purpose and expected inputs and outputs at the start of private Stata walkthroughs.

- 2026-11-02: Add concise, reviewed private Stata walkthroughs with reusable preparation and explicit saved-output steps; published research summaries are unchanged.

- 2026-11-02: Refine private input discovery and checkpoint resilience, preserving stepwise execution and prior run evidence.

- 2026-11-02: Add private offline preparation tools and checked, stepwise Stata workflows; public research summaries are unchanged.

- 2026-11-02: Update private acquisition priorities while retaining deferred work and source records.

- 2026-11-01: Support private acquisition priorities across calendar boundaries while preserving resumable records.

- 2026-10-30: Record private transport evaluation and retain source-integrity boundaries.

- 2026-10-30: Improve private transfer exception handling, shared limits and resumable source records.

- 2026-10-30: Add private acquisition interval completion checks and preserve resumable scheduling.

- 2026-10-29: Name the datasets each step uses in the second research design's pipeline, in its handout and on the research design page, with short dataset names defined in the handout's data section.
- 2026-10-30: Improve private acquisition ordering while preserving resumability and source checks.

- 2026-10-29: Extend private historical-source compatibility with independent provenance and integrity checks.

- 2026-10-29: Add a second research design to Research design & methods, with its complete bilingual handout, ten new methods and twelve study implementations, and a pipeline whose steps show checks against the paper, expected sample sizes in green and colour marks for details the article leaves open.
- 2026-10-29: Reduce redundant private transfer bookkeeping while preserving shared limits and stop checks.

- 2026-10-29: Add to every step of the same private handout's method pipeline the sample sizes and summary values the article reports, with expected sample sizes in green bold, so a replication can compare its counts; published research summaries are unchanged.
- 2026-10-29: Improve private acquisition scheduling, resumability and exception checks.

- 2026-10-29: Mark in blue bold, in the same private handout's method pipeline, the details the article leaves open that a replication can settle by trying a few choices; published research summaries are unchanged.

- 2026-10-29: Mark in red bold, in the private handout's method pipeline, the quantities whose construction the article never describes; published research summaries are unchanged.

- 2026-10-29: Improve private source-reference validation and preserve exception records.

- 2026-10-29: Improve private transfer compatibility and offline integrity checks.

- 2026-10-28: Revise the second private methods handout after an independent review, with the article's equations and notation, numbered pipeline inputs and outputs, and matching updates to its method design page, which now shows numbered inputs and outputs and one column per pipeline step.

- 2026-10-28: Present the 808 wide-table licensing fields as 49 expandable items, with explicit party, time and calculation choices. Load member rows on demand, paginate individual columns, and preserve complete search results and CSV exports.

- 2026-10-28: Add a section listing every equation of the article, with its original symbols and definitions, before the private handout's method pipeline; published research summaries are unchanged.

- 2026-10-28: Number the inputs and outputs in the private handout's method pipeline and give each one's symbol, definition, value type and example; published research summaries are unchanged.

- 2026-10-28: Rewrite the private handout's method pipeline in plain language with explicit inputs and outputs for every step, and add a private checklist of past handout mistakes; published research summaries are unchanged.

- 2026-10-28: Extend publication checks to the explicitly approved additional dataset page; keep unknown files blocked.

- 2026-10-28: Add RoyaltyStat · Technology Licensing as a separate historical research dataset, with 808 fields, reviewed examples, five field categories and linked company financials. Retain the existing WRDS Preview and explain Stata storage types in both languages.

- 2026-10-28: Clarify private identifier-format checks; published dataset content is unchanged.

- 2026-10-28: Preserve private offline data-comparison evidence and clarify source-version guidance; published dataset content is unchanged.

- 2026-10-28: Correct and complete the method pipeline of the private handout after an independent review; published research summaries are unchanged.

- 2026-10-28: Change the Chinese typeface of the private methods handout; published research summaries are unchanged.

- 2026-10-28: Clarify the structure, step order, abbreviations and variable definitions of the private methods handout; published research summaries are unchanged.

- 2026-10-28: Add a private bilingual methods handout for an additional marketing article; published research summaries are unchanged.

- 2026-10-28: Preserve private-storage validation checks; published dataset content is unchanged.

- 2026-10-28: Clarify private data storage and source-preservation guidance; published dataset content is unchanged.

- 2026-10-28: Improve private data-transfer utilities and offline reliability checks; published research summaries are unchanged.

- 2026-10-28: Maintain private offline reporting and bounded workflow checks; published research summaries are unchanged.

- 2026-10-28: Improve private workspace compatibility and preservation checks; published research summaries are unchanged.

- 2026-10-27: Maintain private workspace utilities and offline validation; published research summaries are unchanged.

- 2026-10-27: Add the reviewed eGene-SciBridge source-code license as the 76th main agreement, preserving separate component grants and perpetual terms.

- 2026-10-27: Expand the reviewed EDGAR analysis to 75 main agreements, adding cooler and speaker technology licenses with source-linked terms and separate payment conditions.

- 2026-10-27: Technology-license analysis now covers 73 main agreements, adding semiconductor and turbine-driven equipment licenses. Separate perpetual rights from time-limited exclusivity, retain conditional grants, and keep repeated filings and unsigned or incomplete candidates outside the main-agreement count.

- 2026-10-27: Technology-license analysis now covers 71 main agreements. Added microRNA and antibody collaborations with linked amendments, separating current licenses, approval-dependent rights, research stages and complete project quantities.

- 2026-10-27: Reviewed embedded images in nine existing EDGAR agreements. Corrected Yale–Rib-X’s available development plan and clarified Penn’s blank royalty form and ESPRE’s product diagram. The sample remains 68 main agreements; prior versions are retained.

- 2026-10-27: 技術授權分析增至68份主約，新增ADC、microRNA合作及客服軟體案例。說明全球授權與實際服務地區的差別，分開研究權、商業選擇權及交付後才開始的權利；同約重訂及修訂來源可逐列查看。

- 2026-10-27: 技術授權分析增至64份主約，新增神經電刺激裝置專利及電信計費軟體案例。保留前後受讓公司、修訂日期矛盾與未公開期間；擔保債權用途的專利文件另存，不混入這次樣本。

- 2026-10-27: 補強合約修訂的來源紀錄：每段條款保留其主約或修訂文件的身分，同一合約仍只計一次。現有62份分析結果不變。

- 2026-10-27: 技術授權分析增至62份主約，新增SGN-40抗體、GB261、Garnet作業系統及aminocandin技術資料案例。各列補上對應文件，說明權利生效條件、前後受讓公司及具名公司與商業方的差別。

- 2026-10-27: 技術授權分析增至58份主約，新增抗生素、基因治療、DRAM及企業軟體等案例。更新逐列SEC來源與83家具名公司等統計；區分當下授權、尚未行使的選擇權及未確認的核准條件，保留先前版本。

- 2026-10-27: 恢復技術授權合約累積，加入UC Berkeley–4D的AAV2技術授權，現有51份不同主約。更新公司／組織數、敘述統計及逐列文件連結；保留原50份內容與Cue–LG範例，舊累計版本移至內部封存。

- 2026-10-27: 新增第三個主題「研究問題與貢獻」，提供可搜尋與摺疊的雙語文獻、Davis十二類、AMJ九宮格、精簡想題指引及IJRM發表4P。建立文獻全文與筆記資料夾；公開網站只顯示選定摘要與來源連結。

- 2026-10-26: 新增中英文用詞與完整句子的修改前後對照文件，補上文件索引及按日期保存對照的維護規則。

- 2026-10-26: 逐句重寫英文授權及專案說明，統一中英文的條件與未知資訊；補清材料交付與研發專案的分類差別，簡化代理指標、量尺及方法庫用詞，並補上概念架構出處。

- 2026-10-26: 授權案例補上公司與技術說明，改寫50份專案說明、統計解讀及授權狀態定義；Cue–LG新增逐步文件原句與條款位置。移除介面內部流程用語，新增白話用字維護規則；中英文同步。

- 2026-10-26: Cue–LG 操作示例的原始文件集中至展開後第一行，移除步驟重複來源欄；其他分析表來源欄改為「文件原文／Original document」，保留預設收合與原條款位置。
- 2026-10-26: 示例標題改為交代 Cue Biopharma、LG Chem 與授權技術的「資料實例」；移除示例前言及指定的樣本提醒句，英文同步。

Release notes for Arvin Research Studio. This public-safe file is maintained in
the research source repository and copied to the public website repository.

## 2026-10-26 — Sample-count bullets and collapsible source documents

- Added bilingual sample bullets:50 main agreements,73 named contracting-company identities,17 other organizational roles,3 individual licensors,39 SEC filers by CIK and51 source documents. Definitions distinguish aliases, affiliates, named roles and independent legal entities.
- Added corresponding source documents to every report row, including aggregate rows. Source labels include actual filenames and SEC links; each list starts collapsed and expands on request.
- Added an offline, decision-bound party-count audit and regression coverage. The50-agreement sample and existing contract statistics are unchanged; research remains paused.

## 2026-10-26 — Simplify analysis labels and clarify the sample unit

- Removed execution-actor and normal completion badges from analysis cards in both languages. Execution metadata remains recorded; failed/partial records retain their status indicators.
- Clarified that N=50 counts distinct main agreements, with amendments, restatements and repeated filings counted once per underlying agreement. It is not a count of50 companies; one company can appear in multiple contracts.
- Updated local/public documentation and interface checks. The50-contract sample and its statistical results are unchanged; research remains paused.

## 2026-10-26 — Show only the fifty-agreement record

- Consolidated EDGAR Data analysis into one fifty-agreement record. The six earlier cumulative cards are archived internally and excluded from both site builds.
- Integrated the existing Cue–LG five-step worked example into the current record, preserving its content and original SEC source. The report now has90 rows; sample membership and statistics are unchanged.
- Updated navigation checks and maintenance guidance. Research remains paused; this release adds no new contract reading or coding.

## 2026-10-26 — Fifty reviewed license agreements

- Added eight reviewed main families to the cumulative EDGAR analysis: 50 agreements, 85 bilingual report rows and 51 official sources, including a supporting parent filing. All previous runs and the worked example remain available; batches publish as ready.
- Preserved the prior 42 records and independently checked nine corrections plus 317 documented coding-format patches. Kept the MI diagnostic and therapeutic families distinct, with their connected licensing chain.
- Six comparable initial license terms have median 4 years and range 3–20. PCT's ten-year agreement period remains separately recorded because its core rights survive perpetually; its signature/date uncertainty and related-party separation context elsewhere remain explicit.
- Nineteen agreements support defined work packages or source-reported initiated programs, seven partial positive evidence and twenty-four remain unresolved. Complete project duration and total headcount remain unavailable. Updated both dashboard versions and maintenance documentation.

- Capped this release at50 in the existing review order at the user’s request. Further reading and collection are paused pending their post-meeting decision; additional unpublished preparation is preserved locally.

## 2026-10-26 — Capacity for growing reviewed analyses

- Increased reviewed-report capacity to 1,000 sources and 1,000 rows per section, supporting the 450-agreement target plus supplementary evidence. Oversized metadata is rejected rather than truncated; section/column limits and all privacy/reference checks remain.
- Added synthetic 450-source / 450-row round-trip and browser coverage, including the last row, both languages, source links, folding and mobile scrolling. Synthetic cases stay outside the research catalog and published artifacts.
- Kept the 42 accepted agreements and all prior analysis runs unchanged. Updated local/public maintenance guidance; capacity is not research progress or automatic acceptance.

## 2026-10-26 — Forty-two reviewed license agreements

- Expanded cumulative EDGAR analysis to 42 reviewed main families, with 77 bilingual report rows and 42 official sources. Previous runs and the worked example remain available; 408 agreements remain toward the 450 target.
- Preserved the previous 33 records. Explicitly reviewed twelve corrections, distinguishing nonexclusive collaboration from license exclusivity, superseded grants from the reviewed version, and reserved third-party rights from actual grants.
- Eighteen agreements support defined work packages or source-reported initiated programs, three have partial positive evidence and twenty-one remain unresolved. Five comparable fixed initial license terms are unchanged; complete project duration and total headcount remain unavailable.
- Added an overlapping food-technology category and kept source-reported program initiation separate from independent evidence of performance. Updated both dashboard versions and maintenance documentation.

## 2026-10-26 — Thirty-three reviewed license agreements

- Expanded the cumulative EDGAR analysis to 33 reviewed main families, with 67 bilingual report rows and 33 official sources. Previous runs and the worked example remain available; the 450 target continues.
- Preserved coexclusive rights as a distinct category, existing third-party rights and unverified future grant transitions. Four independently reviewed scope corrections were explicitly adjudicated; prior 25 records are unchanged.
- Distinguished named contracting/signature roles from independent legal persons. Thirteen agreements support defined work packages, two have partial positive evidence and eighteen remain unresolved; complete project duration/headcount remain unavailable.
- Updated both dashboard versions and documentation; clarified that the Argus grant trigger concerns signing the separate R&D contract, not performing its research.
- Fixed same-day analysis ordering to use recorded execution instants, so the latest cumulative run appears first. Added timezone/legacy-fallback regression checks; private provenance remains outside the public artifact.

## 2026-10-26 — Twenty-five reviewed license agreements

- Expanded the cumulative EDGAR analysis from 17 to 25 reviewed main-agreement families, with 58 report rows and 25 official sources. Earlier runs and the Cue–LG walkthrough are preserved; the 450 target continues.
- Incorporated independent checks of 80 new feature decisions, including 26 corrections/completions. Distinguished exclusive fabrication from IP exclusivity, research grants from commercial options, and limited joinders from equal collaboration roles.
- Five disclosed fixed initial license terms range from 3 to 20 years (median 3). Missing plans, activation conditions and company-type uncertainty remain explicit; no complete project duration or total headcount is inferred.
- Updated local/public summaries and maintenance documentation. Raw source texts and full coding remain outside the public artifact.

## 2026-10-26 — Seventeen reviewed license agreements

- Added eight independently checked main-agreement families to the cumulative EDGAR analysis (N=17), preserving the nine-agreement and two-case runs. The 450-agreement target continues; overlapping runs are not additive.
- Published 50 reviewed report rows with 17 official sources, grant-status comparisons, feature missingness, technology areas and concise case summaries. Five clause/scope corrections were explicitly adjudicated before acceptance.
- Separated fixed initial license terms (three observations) from project duration and actual relationship length. Partial project evidence and unverified grant triggers remain visible; complete project duration and total headcount are still unavailable.
- Added validation for grant categories and scoped initial-term statistics; updated both dashboard builds and maintenance guidance.

## 2026-10-26 — Nine-agreement analysis and measurement states

- Added a cumulative nine-agreement EDGAR analysis after independent checks of seven new main agreements. Preserved the two-case pilot and Cue–LG walkthrough; the 450-agreement target remains in progress. The new 36-row report shows scoped licensing counts, project evidence, information states, technology areas and official source links.
- Hide an entirely empty source column in aggregate report sections; keep evidence links in source-linked sections and retain mobile scrolling.
- Clarified that an executed substantive main license can have unverified activation conditions. Preserve conditional grants separately from known operative rights; options and unsigned forms do not automatically qualify.
- Added distinct partial-project and co-exclusive categories, overlapping technology domains and agreement-family duplicate checks to offline analysis.
- Require explicit quantity units and planned/observed scope; keep partial horizons, milestones and staffing subsets out of complete duration/headcount summaries. Preserve earlier inputs and results.

## 2026-10-26 — Reproducible contract collection and review

- Added explicit, paced SEC archive collection with response hashes, resumable caches, exact official exhibit-type checks and saved failure states. Search and download hits remain candidates.
- Added offline exact/near-text duplicate hints and review-format normalization. Preserve original coding, conflicting variants, partial evidence and missingness; require separate agreement-family and coding decisions before analysis.
- Documented the acquisition and review stages and added offline regression checks. The published two-agreement pilot remains the current completed analysis while the larger sample is reviewed.

## 2026-10-26 — First technology-license analysis

- Added an EDGAR descriptive pilot covering two distinct technology-license agreements, with six license features, four project features and a five-step Cue–LG worked example. The target remains 450 agreements; collection and coding are ongoing.
- Added collapsible bilingual analysis tables with clause locations and official source links, separate from private result files. Show contract-level denominators and preserve unknown, unstated, redacted and inapplicable values.
- Distinguished overlapping license grants, contract/project periods, signatories and other partners, and governance seats or support capacity from total project headcount. Counts describe the two selected cases, not industry prevalence or verified contract performance.

## 2026-10-26 — Separate IV and DV summary bullets

- Split each dataset's potential-variable summary into three nested bullets: IV, DV and External DVs. Bold only these labels, preserve the explanatory text and show one language at a time.
- Kept the four main All fields bullets and the three scope bullets for individual tables; verified desktop and mobile layouts in both versions.

## 2026-10-26 — Field semantics, focused catalogue and navigation

- Adopted small, independently verified website releases, with source and public commits and deployment checks after each completed stage instead of waiting for a long collection or analysis task to finish.

- Reviewed categorical and range semantics across all 505 active fields, including text categories, flags, ordinal levels, probabilities, scores, exceptional codes and interval endpoints. Added supported plain-language meanings while keeping missing provider definitions, domains and thresholds explicit.
- Retired the fully contained Supply Chain subset from both websites and active metadata; preserved its internal archive and historical evidence, and prevented re-import. The active catalogue now contains 42 tables and 505 fields, with Supply Chain limited to its 14-column main table.
- Added an always-visible Home / 首頁 link beside the top menu, preserving language and wrapping on mobile.
- Added a fourth concise All fields summary for potential IVs, measurable DVs and identifiers for external-DV linkage, with conditional measurement limits rather than generated research topics.
- Added the full publisher-checked Farronato–Zervas citation and DOI below the research-design section. Preserved the original article title in both languages and kept bibliography verification separate from the handout's methodological and empirical claims.
- Added an EDGAR-only Key content page for the two EX-10 agreements, with short original quotations, clause locations, bilingual explanations and interpretation limits. Kept source hashes and an explicit offline quotation check separate from ordinary metadata builds; excerpts do not add dictionary fields or analysis records.
- Linked EX-10 sample cards to their contract content and moved the Use and date scope fold below the cards, retaining collected-file dates above them. Original quotations stay English; source links open the full SEC documents.

- Removed the execution-versus-mastery reminder from Data analysis in both languages.
- Moved the two preparation-audit records out of Data analysis without changing their metadata or evidence references. The internal archive is excluded from both website versions; no analyses are currently registered.
- Clarified that Data analysis includes substantive descriptive statistics, distributions, trends, associations and model results. Coverage, storage, access, schema and data-quality checks remain preparation; analysis does not require a causal claim or a publication-ready study.
- Added a bilingual dictionary search-scope selector: All, Column names only, or Other information. Changing scope preserves the query and existing filters; visible fields, accessible announcements and CSV share the same results.
- Explained non-exclusive, exclusive and sole licensing in RoyaltyStat measurement notes, including licensor self-use and contractual scope. Preserved the original definition and observed code associations; general terminology does not resolve the provider's unknown -1 code.

## 2026-10-26 — Shorter Studio home

- Removed the introductory paragraph from Studio home in both languages. Kept the title, short tagline, catalogue counts and two topic entrances; updated local and public maintenance guidance.

## 2026-10-26 — Studio home, B2B categories and SEC contract examples

- Applied the same five categories to RoyaltyStat, FactSet Revere, InfraClear and Supply Chain, with bilingual field-level reasons and complete, nonoverlapping coverage.
- Added dataset-wide references for multi-table categories so identical column names in different tables retain separate classifications and notes. Category filters, table selection, search and CSV exports share the same scope.
- Kept empty categories and unresolved measurement meanings explicit. Generic extracted values do not automatically establish governance or performance; Supply Chain's historical subset adds no independent coverage.
- Removed the duplicate dataset switcher from the sidebar and the field-result counter beside dictionary search. Retained the top dataset selector and All fields/category counts.
- Added a separate Studio home with two topic entrances and metadata-derived dataset, method and research-design counts; the dataset listing remains a separate page.
- Replaced positioned arrow symbols in the research-design pipeline with measured connectors that attach to the corresponding card borders, with longer spacing and responsive updates in both the design view and complete handout.
- Added verified EX-10 technology-license and collaboration agreements alongside the original EX-11 examples. Preserved source descriptions, document hashes and filing identities in a general exhibit manifest.
- Clarified that EX-11/EX-12 requirements ended on 2018-11-05 and their numbers remain vacant. Show collected-document filing dates separately from regulatory dates and unaudited whole-category coverage.
- Added a concise bilingual academic/non-commercial internal-reference notice and a non-rendered external-AI access/use policy. These express restrictions and do not implement access control.
- Updated both versions, classification checks, browser verification and maintenance guidance.

## 2026-10-26 — Separate dataset and methods navigation

- Reduced the main sidebar to exactly two independent topics on every page: All datasets and Research design & methods. Dataset child links remain in the upper dataset navigation.
- Limited the persistent page links to dataset sections. Methods uses its own Method catalogue and Research design pipelines controls, without dataset links or a blank navigation row.
- Preserved language switching, dataset section links and dynamic header offsets; updated both versions and maintenance guidance.
- Hid redundant Schema filters for datasets with only one registered schema, while preserving original identifiers and multi-schema filtering.

## 2026-10-26 — Direct section navigation and complete field categories

- Added persistent links for switching between available workspace sections without opening the sidebar, with an active-page indicator and mobile horizontal scrolling. Global pages retain only the two global destinations; private sections remain local.
- Added Other to RoyaltyStat's field categories for time/source metadata and unresolved fields. The five groups contain 13 identifiers, 7 transaction attributes, 11 governance fields, 0 direct performance measures and 5 other fields, totaling all 36 columns exactly once.
- Kept original definitions, examples and financial-linkage notes; retained the unresolved DOI-number namespace instead of assuming a verified document identifier.
- Simplified dictionary counts to fields only and removed the table-index count badge, retaining category counts for comparison with All fields.
- Updated both versions, classification validation, navigation checks and maintenance guidance.

## 2026-10-26 — Explicit search scopes

- Limited EDGAR submission-type search to official type codes, with literal token boundaries so 8-K does not also match 18-K. Added result counts and a clear empty state.
- Audited all four dashboard search controls. Replaced whole-object method searching with an explicit list of displayed method and study-implementation fields; excluded internal IDs, metadata keys, paths and unrelated source text.
- Made dictionary and literature search scopes explicit and bilingual matching independent of the selected presentation language. Preserved literal punctuation and stopped phrases matching across unrelated fields.
- Aligned dictionary result counts, accessibility announcements and CSV exports with the selected table and current filters. Kept schema, field-category, journal and method-category filters combined with text search.
- Made local CSV variable-use annotations follow the chosen language and included the previously omitted control-variable reason; source definitions and identifiers remain unchanged.
- Updated both versions, documented search semantics and added scope, negative-match, language and export regression checks.

## 2026-10-26 — Simpler example labels

- Show actual field examples directly without repetitive observed-value labels in either language. Keep explicit labels and explanations for fictional or modified examples; retain ellipses for excerpts.
- Preserve example values and provenance metadata, and apply the presentation change to both local and public versions.

## 2026-10-26 — EDGAR documents and financial-data mapping

- Added SEC EDGAR as a separate dataset, with an EX-11 section and three verified historical earnings-per-share exhibits. Its eleven dictionary fields describe a document manifest, not extracted financial observations.
- Added reproducible R edgar collection and offline registration with source-document type, accession, byte-length and SHA-256 checks. Public pages expose reviewed document metadata and official links; downloads and request logs remain local.
- Added fifteen bilingual form-use categories, a searchable official submission-type registry, current and historical exhibit meanings, and scoped file-size evidence. The registry includes nonpublic and historical labels; it is not a count of public datasets. Whole-archive and per-category sizes remain unmeasured.
- Distinguished historical EX-11 earnings-per-share exhibits from EX-10 material contracts, and bulk filing-history / XBRL ZIP sizes from full filing documents.
- Expanded RoyaltyStat's identifier notes with documented financial-data mapping routes and their limits, without claiming that a crosswalk was executed.
- Updated both versions, maintenance instructions and verification for six datasets.

## 2026-10-26 — RoyaltyStat field categories

- Added identifiers, transaction attributes, governance and performance as logical field categories within the RoyaltyStat dictionary, with bilingual descriptions and a rationale for each field.
- Grounded the distinction in Mooi and Ghosh's 2010 Journal of Marketing article, read through the user's Zotero API. The article provides a conceptual reference; it did not use RoyaltyStat.
- Retained an explicitly empty performance category because contractual royalty rates and payment terms do not measure realized performance or the article's contracting-cost outcomes.
- Kept the original SQL table, field definitions and examples intact. Category selection filters the existing dictionary and export instead of inventing new database tables.
- Renamed the second definition bullet to AI verification / AI查核 while preserving the original source definition and unresolved measurement limits.

## 2026-10-26 — Field examples and plain-language datatype help

- Replaced the public dictionary's local-only messages with reviewed examples for every registered field. Personal identifiers and identifying text are anonymized, and transformed values or short excerpts are explicitly labeled.
- Kept reviewed field examples separate from coherent sample rows, query records and private analysis results. Public builds read only the curated example registry.
- Added a short bilingual explanation and concrete example in parentheses at the first visible occurrence of each SQL datatype family in a dataset. Explanations update after filtering, table selection, collapsing and language changes; original SQL type labels and CSV exports stay unchanged.
- Updated both local and public versions, maintenance instructions and validation.

## 2026-10-25 — Live measurement checks and selectable method formulas

- Rechecked the registered WRDS tables with read-only schema and aggregate queries. Updated preview SQL types, category descriptions, Supply Chain currency/source links and its historical table's observed subset relationship.
- Added dated aggregate scope facts for Revelio: exact counts where queries completed, estimates where large scans timed out, verified date extrema and server storage with partitions counted once. Kept missing provider definitions and inaccessible codebooks explicit.
- Corrected the old Compustat sample description: its current selection includes USD and CAD reporting currencies, so the sales threshold is not uniformly a US-dollar threshold.
- Typeset method, article-variant and pipeline formulas as selectable MathML. Added Copy LaTeX to formulas, including the full HTML handout, with controls that appear on hover or keyboard focus.
- Added one concise practical scenario in each language for all 12 methods. Updated both versions, validation and maintenance instructions.

## 2026-10-25 — Research design, methods and analysis records

- Added Research design & methods as the second, global navigation item, organized by method with expandable article-specific variants.
- Seeded 12 methods from the authored Farronato–Zervas handout, with purposes, inputs/outputs, assumptions, diagnostics and implementation choices.
- Converted both handout languages into HTML with native mathematical notation, the full comparison table and footnotes. Rebuilt its branching research-design pipeline as interactive HTML.
- Added dataset-scoped Data analysis with two documented existing assistant-run audits, execution details and separate local result snapshots. Datasets without recorded analyses remain empty.
- Kept actual analysis results local; the public version displays only reviewed summaries. Added source-hash checks, record validation and maintenance instructions for future additions.

## 2026-10-25 — Dataset navigation and table controls

- Added a dataset selector beside the language selector on dataset pages. Switching datasets preserves the current section and language.
- Aligned table-index and CSV-export buttons with the column-width controls.
- Added Expand all / Collapse all in All fields view, scoped to the current search and filter results.
- Kept both selectors usable on mobile, including while the sidebar is open.
- Established a maintenance rule: update this changelog and relevant README guidance, rebuild and check the local and public versions, then sync both repositories and verify the published pages.

## 2026-10-25 — Public bilingual studio

- Published a metadata-only website with five dataset entries, dictionaries, measurement notes and literature cases.
- Added English and Traditional Chinese, with English as the first-visit default.
- Split each field definition into its verbatim original and verified measurement details, with unresolved points clearly marked.
- Added concise time-coverage, sample-size and file-size bullets; removed redundant single-table index entries.
- Added smooth sidebar motion, column-width controls and a floating horizontal scrollbar.
- Simplified dataset titles and entry links, explained Preview availability, and moved the maintenance date to the bottom-right footer.
- Kept licensed observations and private practice records in the local version.
