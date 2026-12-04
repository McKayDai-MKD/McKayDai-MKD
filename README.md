# McKay Dai

I put AI inside the systems companies already run — retrieval, extraction and evaluations
in existing **.NET / Java / Node** codebases. Twenty years of production backends first,
models second.

### Tools I build in the open

**[sim-ai-reader](https://github.com/McKayDai-MKD/sim-ai-reader)** — what an AI summarizer
*actually* reads from your page. It reads a narrow window anchored on your H1, not the whole
page, so a good intro written in the wrong place never gets seen. This restores that window
so you can see what the model saw. Zero dependencies, one file.

**[ai-search-audit](https://github.com/McKayDai-MKD/ai-search-audit)** — the other half: is the
door even open? Checks sitemap, `llms.txt`, structured data, `sameAs` and which AI crawlers you
block, then diffs against the previous run. Ships with a list of eight ways this kind of audit
lies to you — fake 200s on missing files, GSC verification that only leaves a DNS trace.

**[seo-log-monitor](https://github.com/McKayDai-MKD/seo-log-monitor)** — self-hosted crawler
log monitor. Which bot, when, which URLs — grouped by category, with alerts for disguised
crawlers and 404 storms. Single binary, no database, nothing leaves your machine.

**[dify-strapi-tools](https://github.com/McKayDai-MKD/dify-strapi-tools)** — a Dify plugin that
writes what a workflow generated back into Strapi, paired with the
[pipelines](https://github.com/McKayDai-MKD/dify-workflows) that drive it. Long-form content
generation that ends with a CMS entry instead of a copy-paste.

**[strapi-ai-assistant](https://github.com/McKayDai-MKD/strapi-ai-assistant)** — the same idea from
the CMS side: a Strapi 5 plugin that puts polish / illustrate / translate buttons in the entry
editor and logs every invocation. Actions are configured as content types, so adding one is a row,
not a deploy.

**[turtle-ai](https://github.com/McKayDai-MKD/turtle-ai)** — tell two turtles apart from a phone
photo. Zero training: YOLO-World detects, CLIP embeds, and HDBSCAN clusters the animals you
haven't named yet — because in real life you photograph the turtle first and name it later.

### Larger work

**[site-engine](https://github.com/McKayDai-MKD/site-engine)** — a Java 17 / Micronaut
rendering engine that serves many production websites from one JVM. A site is data, not a
codebase: page structure and content come from a headless CMS, and the engine renders HTML
with SEO metadata, sitemaps and structured data. 158 Java files, WireMock test suite, no
frontend build step.

**[ink-formulation](https://github.com/McKayDai-MKD/ink-formulation)** — a whole domain system,
not a snippet: Strapi catalogue + a calculation engine + a Dify workflow + the plugin between
them. The calculator is deterministic and tested; it's the component allowed to say "this won't
pass", including when a VOC target sits below the floor the resin itself sets.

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
