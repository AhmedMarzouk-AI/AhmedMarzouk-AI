# Ahmed Marzouk

AI and data science student in Egypt. I build computer vision and Arabic-language systems, and I care most about the part after the notebook: measuring what a model actually does, including the results that came out badly.

**Start here** — the five that show the work best

- **[autonomous-rover-3d-mapping](https://github.com/AhmedMarzouk-AI/autonomous-rover-3d-mapping)** — a four-wheel-drive rover that maps a room from ultrasound alone and drives to a point you tap on a screen: no camera, no GPS, no cloud. The planner matches a Dijkstra optimum on all 24 maps it solves and expands 5.8× fewer cells.
- **[arabic-token-tax](https://github.com/AhmedMarzouk-AI/arabic-token-tax)** — the same Arabic text costs 2.68× the tokens of its English translation on GPT-4's tokenizer and 1.25× on GPT-4o's. The tax is the tokenizer, not the dialect: Egyptian costs 1.00× MSA.
- **[Arabic dialect identification](https://ahmedmarzouk-ai.github.io/portfolio/reports/arabic-dialect-id/)** — five country dialects on 29,249 held-out tweets: 86.6% accuracy, calibrated confidence, and the confusion matrix that shows Egypt is a sink. (Report; the code is private.)
- **[leakage-audit](https://github.com/AhmedMarzouk-AI/leakage-audit)** — finds the mistakes that inflate a score. 58 of 60 injected leaks found and nothing else flagged; on real bank data the split itself costs 0.224 AUC, twice the documented leak.
- **[nile-delta-landcover](https://github.com/AhmedMarzouk-AI/nile-delta-landcover)** — how much farmland around Tanta became buildings between 2019 and 2024, from free Sentinel-2 imagery. Cropland and built-up reach IoU 0.83 and 0.77, and the five classes that score zero are stated instead of hidden.

## Arabic NLP

- **[arabic-rag-qa](https://github.com/AhmedMarzouk-AI/arabic-rag-qa)** — question answering over 5,545 Arabic Wikipedia passages, evaluated on 6,037 held-out questions: recall@10 72.8% and MRR@10 0.532 when BM25 is fused with a dense arm, which still loses to the lexical retriever alone at rank 1.
- **[nested-arabic-ner](https://github.com/AhmedMarzouk-AI/nested-arabic-ner)** — 18.7% of the entity mentions in the corpus are nested, which a flat BIO tagger cannot represent. Measures what that costs, then closes it with layered CRFs.
- **[arabic-diacritization](https://github.com/AhmedMarzouk-AI/arabic-diacritization)** — per-character diacritic prediction with hashed context features and a linear model, no transformer: 9.75% diacritic error on a held-out Tashkeela split.
- **[egyptian-text-corpus-eda](https://github.com/AhmedMarzouk-AI/egyptian-text-corpus-eda)** — what is inside 1.9M Egyptian Arabic texts: 130M tokens, the register split, the dialect markers, code-switching, and what every cleaning decision costs.
- **[arabic-document-ocr-bench](https://github.com/AhmedMarzouk-AI/arabic-document-ocr-bench)** — CER, WER and runtime per page for Tesseract, EasyOCR and PaddleOCR on real Arabic documents, with an error taxonomy for what breaks specifically in Arabic.
- **[arabic-doc-intake-platform](https://github.com/AhmedMarzouk-AI/arabic-doc-intake-platform)** — upload an Arabic scan, get structured fields back, and correct them next to the page with the extracted box drawn on it. OCR plus a rule engine, with a human in the loop.
- **[arxiv-arabic-digest](https://github.com/AhmedMarzouk-AI/arxiv-arabic-digest)** — a daily Arabic digest of new arXiv papers in Arabic NLP and computer vision. Template-based Arabic, no LLM, stateful, and it runs itself on a schedule.

## ML systems and evaluation

- **[arabic-nlp-serving](https://github.com/AhmedMarzouk-AI/arabic-nlp-serving)** — Arabic sentiment on ONNX int8 behind FastAPI, with Prometheus metrics and a load test on one vCPU: int8 is 2.6× faster and costs 5.1 points of macro F1, which the README makes the headline instead of the speedup.
- **[driftwatch-ml-monitoring](https://github.com/AhmedMarzouk-AI/driftwatch-ml-monitoring)** — drift detection inside the request path, with what it buys measured: a 50% case-mix shift is caught in 400 requests, and the conventional PSI threshold of 0.20 caught a 25% shift in only 2 of 10 runs.
- **[esc50-audio-cnn-from-scratch](https://github.com/AhmedMarzouk-AI/esc50-audio-cnn-from-scratch)** — mel filterbank and training loop written by hand, no pretrained weights, one CPU core: 0.649 accuracy across the five official folds against 0.02 chance.
- **[readmission-risk-honest-validation](https://github.com/AhmedMarzouk-AI/readmission-risk-honest-validation)** — 30-day readmission on 99,343 hospital encounters with the validation protocol as the subject: PR-AUC 0.228 against a 0.114 base rate, and the patient leakage everyone warns about turned out to be worth 0.003.
- **[household-load-forecasting](https://github.com/AhmedMarzouk-AI/household-load-forecasting)** — day-ahead electricity load on four years of real meter data: MASE 0.947 against 1.107 for seasonal naive, and worse than naive at hour 24.
- **[quant-matrix](https://github.com/AhmedMarzouk-AI/quant-matrix)** — cross-sectional factors on 49 US industry portfolios, walk-forward with costs: momentum earns 5.7% a year net with a t of 3.17, one-month reversal loses 10.9%, and an equal-weight blend is worse than either.
- **[movielens-ranking-recsys](https://github.com/AhmedMarzouk-AI/movielens-ranking-recsys)** — five recommenders ranked over the full catalogue: EASE reaches NDCG@10 0.0525 against 0.0195 for most-popular, in 4.7 seconds of training on one CPU.
- **[ml-experiment-automation](https://github.com/AhmedMarzouk-AI/ml-experiment-automation)** — resumable hyper-parameter sweeps with a plain-file run registry: kill it at any point and the next run carries on from the last finished trial.

## Analysis, vision and the web

- **[egypt-power-transition](https://github.com/AhmedMarzouk-AI/egypt-power-transition)** — Egypt's electricity mix, how far it is from its own 42%-by-2035 renewable target, and a backtested forecast with its error stated. Every number and chart is generated by `make all`.
- **[cv-classical-pipelines-canny-harris-sift-ransac](https://github.com/AhmedMarzouk-AI/cv-classical-pipelines-canny-harris-sift-ransac)** — Canny, Harris, SIFT and RANSAC from scratch in NumPy, validated against OpenCV on real images, wired into the pipeline that uses them.
- **[internship-radar](https://github.com/AhmedMarzouk-AI/internship-radar)** — watches five public job boards for AI/ML internships in Egypt or remote, filters, dedupes across boards and writes a ranked daily digest. A real run fetched 1,456 postings and kept 17 in 3.9 seconds.
- **[khan-store](https://github.com/AhmedMarzouk-AI/khan-store)** — a storefront over 6,670 real products from three open catalogues, with BM25 search computed in the browser. [Live](https://ahmedmarzouk-ai.github.io/khan-store/).
- **[marzouk](https://github.com/AhmedMarzouk-AI/marzouk)** — the server-rendered sibling: FastAPI, Jinja2 and SQLite, 45 tests, and a measured route-by-route latency table on one vCPU.

## Elsewhere

- **Portfolio:** [ahmedmarzouk-ai.github.io](https://ahmedmarzouk-ai.github.io/) · [CV](https://ahmedmarzouk-ai.github.io/portfolio/Ahmed-Marzouk-CV-2026.pdf)
- **Email:** ahmedgoucodj@gmail.com
- `ROUD-MAPS-` is a 2025 experiment, archived.

---

## عربي

طالب ذكاء اصطناعي وعلوم بيانات في مصر. أبني أنظمة للرؤية الحاسوبية وللغة العربية، وأهتم أكثر بالجزء الذي يأتي بعد دفتر التجارب: قياس ما يفعله النموذج فعلًا، بما في ذلك النتائج التي جاءت ضعيفة.

**ابدأ من هنا** — الخمسة التي تُظهر العمل أفضل

- **[autonomous-rover-3d-mapping](https://github.com/AhmedMarzouk-AI/autonomous-rover-3d-mapping)** — روفر بأربع عجلات يرسم خريطة للغرفة بالموجات فوق الصوتية وحدها ويقود إلى نقطة تختارها على الشاشة: بلا كاميرا، بلا GPS، بلا سحابة. المخطِّط يطابق الحل الأمثل في 24 خريطة من 24 ويستكشف خلايا أقل 5.8 مرة.
- **[arabic-token-tax](https://github.com/AhmedMarzouk-AI/arabic-token-tax)** — النص العربي نفسه يكلّف 2.68 ضعف التوكِنات التي تكلّفها ترجمته الإنجليزية على مُرمِّز GPT-4، و1.25 ضعف على GPT-4o. العبء في المرمِّز لا في اللهجة: المصرية تكلّف 1.00 ضعف الفصحى.
- **[التعرّف على اللهجات العربية](https://ahmedmarzouk-ai.github.io/portfolio/reports/arabic-dialect-id/)** — خمس لهجات على 29,249 تغريدة محجوزة: دقة 86.6%، وثقة معايَرة، ومصفوفة تشويش تُظهر أن مصر مركز جذب للأخطاء. (تقرير، والشيفرة خاصة.)
- **[leakage-audit](https://github.com/AhmedMarzouk-AI/leakage-audit)** — يكشف الأخطاء التي تنفخ النتيجة: وجد 58 من 60 تسريبًا مزروعًا ولم يتّهم غيره، وعلى بيانات بنك حقيقية كان خطأ التقسيم نفسه يكلّف 0.224 AUC، أي ضعف التسريب الموثّق.
- **[nile-delta-landcover](https://github.com/AhmedMarzouk-AI/nile-delta-landcover)** — كم من أراضي طنطا الزراعية تحوّل إلى مبانٍ بين 2019 و2024، من صور Sentinel-2 المجانية. الفئة الزراعية والمبنية تبلغان IoU 0.83 و0.77، والخمس فئات التي تسجل صفرًا مذكورة لا مخفية.

**معالجة اللغة العربية**

- **[arabic-rag-qa](https://github.com/AhmedMarzouk-AI/arabic-rag-qa)** — أسئلة وأجوبة على 5,545 مقطعًا من ويكيبيديا العربية، بتقييم على 6,037 سؤالًا: recall@10 72.8% وMRR@10 0.532 عند دمج BM25 مع مسار كثيف، وهو ما يزال يخسر أمام المسترجع المعجمي وحده عند المرتبة الأولى.
- **[nested-arabic-ner](https://github.com/AhmedMarzouk-AI/nested-arabic-ner)** — 18.7% من الكيانات في المدونة متداخلة، وهو ما لا يمثّله وسم BIO المسطّح. يقيس الخسارة ثم يغلقها بطبقات CRF.
- **[arabic-diacritization](https://github.com/AhmedMarzouk-AI/arabic-diacritization)** — تشكيل حرفًا بحرف بميزات سياق مجزّأة ونموذج خطي، بلا محوّل: خطأ تشكيل 9.75% على تقسيم محجوز من تشكيلة.
- **[egyptian-text-corpus-eda](https://github.com/AhmedMarzouk-AI/egyptian-text-corpus-eda)** — ما داخل 1.9 مليون نص مصري: 130 مليون توكِن، وتوزيع السجلات، وعلامات اللهجة، والتبديل اللغوي، وتكلفة كل قرار تنظيف.
- **[arabic-document-ocr-bench](https://github.com/AhmedMarzouk-AI/arabic-document-ocr-bench)** — CER وWER وزمن الصفحة لـ Tesseract وEasyOCR وPaddleOCR على مستندات عربية حقيقية، مع تصنيف للأخطاء الخاصة بالعربية.
- **[arabic-doc-intake-platform](https://github.com/AhmedMarzouk-AI/arabic-doc-intake-platform)** — ارفع مسحًا عربيًا واسترجع الحقول منظمة، وصحّحها بجانب الصفحة مع رسم مربع الحقل عليها. OCR ومحرك قواعد، وبشري داخل الحلقة.
- **[arxiv-arabic-digest](https://github.com/AhmedMarzouk-AI/arxiv-arabic-digest)** — ملخّص عربي يومي لأوراق arXiv الجديدة في معالجة العربية والرؤية الحاسوبية. عربية بقوالب بلا نموذج لغوي، ويعمل بجدولة ذاتية.

**أنظمة التعلّم الآلي وتقييمه**

- **[arabic-nlp-serving](https://github.com/AhmedMarzouk-AI/arabic-nlp-serving)** — تحليل مشاعر عربي على ONNX int8 خلف FastAPI، مع مقاييس Prometheus واختبار حِمل على نواة واحدة: int8 أسرع 2.6 مرة ويثمن 5.1 نقطة من macro F1، وهو الرقم الذي يجعله الـREADME العنوان لا السرعة.
- **[driftwatch-ml-monitoring](https://github.com/AhmedMarzouk-AI/driftwatch-ml-monitoring)** — كشف الانزياح داخل مسار الطلب، مع قياس ما يشتريه فعلًا: تحوّل 50% في تركيب الحالات يُكتشف خلال 400 طلب، وعتبة PSI التقليدية 0.20 لم تكتشف تحوّلًا 25% إلا في مرتين من عشر.
- **[esc50-audio-cnn-from-scratch](https://github.com/AhmedMarzouk-AI/esc50-audio-cnn-from-scratch)** — بنك مرشّحات ميل وحلقة تدريب مكتوبتان يدويًا، بلا أوزان مسبقة، على نواة واحدة: دقة 0.649 على الطيّات الخمس الرسمية مقابل 0.02 للصدفة.
- **[readmission-risk-honest-validation](https://github.com/AhmedMarzouk-AI/readmission-risk-honest-validation)** — خطر إعادة الدخول خلال 30 يومًا على 99,343 زيارة، والتحقق نفسه هو الموضوع: PR-AUC 0.228 مقابل 0.114 كأساس، وتسرّب المريض الذي يُحذَّر منه دائمًا قيمته 0.003.
- **[household-load-forecasting](https://github.com/AhmedMarzouk-AI/household-load-forecasting)** — حمل الكهرباء ليوم قادم على أربع سنوات من بيانات عدّاد حقيقي: MASE 0.947 مقابل 1.107 للنموذج الساذج، وأسوأ منه عند الساعة 24.
- **[quant-matrix](https://github.com/AhmedMarzouk-AI/quant-matrix)** — عوامل مقطعية على 49 قطاعًا أمريكيًا، بتقييم يمشي مع الزمن وبعد التكاليف: الزخم يربح 5.7% سنويًا صافيًا بـ t = 3.17، والانعكاس الشهري يخسر 10.9%، وخلط الثلاثة أسوأ من كليهما.
- **[movielens-ranking-recsys](https://github.com/AhmedMarzouk-AI/movielens-ranking-recsys)** — خمسة نماذج توصية مرتّبة على الكتالوج كله: EASE يبلغ NDCG@10 0.0525 مقابل 0.0195 للأكثر شيوعًا، بتدريب 4.7 ثانية على نواة واحدة.
- **[ml-experiment-automation](https://github.com/AhmedMarzouk-AI/ml-experiment-automation)** — مسوح فرط معاملات قابلة للاستئناف بسجل تشغيل نصي: أوقفه في أي لحظة ويستأنف التشغيل التالي من آخر تجربة منتهية.

**تحليل ورؤية وويب**

- **[egypt-power-transition](https://github.com/AhmedMarzouk-AI/egypt-power-transition)** — مزيج الكهرباء المصري، ومسافته عن هدفه في الطاقة المتجددة 42% بحلول 2035، وتنبؤ مُختبَر بخطئه معلنًا. كل رقم وكل رسم يولّده `make all`.
- **[cv-classical-pipelines-canny-harris-sift-ransac](https://github.com/AhmedMarzouk-AI/cv-classical-pipelines-canny-harris-sift-ransac)** — Canny وHarris وSIFT وRANSAC من الصفر بـ NumPy، مقارَنة بـ OpenCV على صور حقيقية، وموصولة بالمسار الذي يستخدمها.
- **[internship-radar](https://github.com/AhmedMarzouk-AI/internship-radar)** — يراقب خمسة مواقع توظيف عامة لتدريب AI/ML في مصر أو عن بعد، ويصفّي ويزيل التكرار ويكتب ملخّصًا يوميًا مرتّبًا. تشغيل حقيقي جلب 1,456 وظيفة وأبقى 17 في 3.9 ثانية.
- **[khan-store](https://github.com/AhmedMarzouk-AI/khan-store)** — متجر على 6,670 منتجًا حقيقيًا من ثلاثة كتالوجات مفتوحة، ببحث BM25 يعمل في المتصفح. [مباشر](https://ahmedmarzouk-ai.github.io/khan-store/).
- **[marzouk](https://github.com/AhmedMarzouk-AI/marzouk)** — الشقيق المُخدَّم على الخادم: FastAPI وJinja2 وSQLite، و45 اختبارًا، وجدول زمن استجابة مقيس لكل مسار على نواة واحدة.

**روابط**

- **الموقع:** [ahmedmarzouk-ai.github.io](https://ahmedmarzouk-ai.github.io/) · [السيرة الذاتية](https://ahmedmarzouk-ai.github.io/portfolio/Ahmed-Marzouk-CV-2026.pdf)
- **البريد:** ahmedgoucodj@gmail.com
- `ROUD-MAPS-` تجربة من 2025، مؤرشفة.
