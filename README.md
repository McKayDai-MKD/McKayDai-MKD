# McKay Dai

I put AI inside the systems companies already run — retrieval, extraction and evaluations
in existing **.NET / Java / Node** codebases. Twenty years of production backends first,
models second.

### Tools I build in the open

**[sim-ai-reader](https://github.com/McKayDai-MKD/sim-ai-reader)** — what an AI summarizer
*actually* reads from your page. It reads a narrow window anchored on your H1, not the whole
page, so a good intro written in the wrong place never gets seen. This restores that window
so you can see what the model saw. Zero dependencies, one file.

**[seo-log-monitor](https://github.com/McKayDai-MKD/seo-log-monitor)** — self-hosted crawler
log monitor. Which bot, when, which URLs — grouped by category, with alerts for disguised
crawlers and 404 storms. Single binary, no database, nothing leaves your machine.

**[dify-strapi-tools](https://github.com/McKayDai-MKD/dify-strapi-tools)** — a Dify plugin that
writes what a workflow generated back into Strapi, paired with the
[pipelines](https://github.com/McKayDai-MKD/dify-workflows) that drive it. Long-form content
generation that ends with a CMS entry instead of a copy-paste.

### Larger work

**[site-engine](https://github.com/McKayDai-MKD/site-engine)** — a Java 17 / Micronaut
rendering engine that serves many production websites from one JVM. A site is data, not a
codebase: page structure and content come from a headless CMS, and the engine renders HTML
with SEO metadata, sitemaps and structured data. 158 Java files, WireMock test suite, no
frontend build step.

**[ink-formulation](https://github.com/McKayDai-MKD/ink-formulation)** — a coatings formulation
calculator. Parts-by-weight in; solids, density, VOC and cost out, with the constraint checks
that catch a bad batch before you make it. The part worth reading is what it refuses to do:
when a VOC target sits below the floor the resin itself sets, it says so instead of inventing
a dilution that doesn't work.

### Older work, kept public

Written before models existed, and mostly the reason I'm comfortable inside other people's
codebases: a [SQL parser](https://github.com/McKayDai-MKD/McKaySQLParser),
a [SQL engine](https://github.com/McKayDai-MKD/SuperSqlEngine),
a [toy compiler](https://github.com/McKayDai-MKD/toy-compiler) in Go,
[a small language implementation](https://github.com/McKayDai-MKD/MyLanguage),
a [neural network framework](https://github.com/McKayDai-MKD/NeuronFramework) written from
scratch, a [workflow engine](https://github.com/McKayDai-MKD/Spheniscidae),
[a state machine](https://github.com/McKayDai-MKD/StateMachine),
[a split-table engine](https://github.com/McKayDai-MKD/SplitTableEngine).
Mostly C#, 2015–2023.

---

**[mckaydai.com](https://mckaydai.com)** · mckay@mckaydai.com · [LinkedIn](https://www.linkedin.com/in/mckaydai/)
