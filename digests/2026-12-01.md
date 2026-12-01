# AI Radar · 2026-12-01

> **400 new items** grouped into **389 stories** · paper 154 · news 111 · blog 59 · discussion 19 · tool 19 · release 13 · model 12 · repo 8 · dataset 5 · 75 of 76 sources ok

## Top stories

1. **[DoorDash AI Team Cuts LLM Search Costs 98% With an MCP Search Gateway](https://www.marktechpost.com/2026/11/30/doordash-decoupled-search-grounding-mcp-gateway/)** — MarkTechPost · 8h ago · `agents` `llm` `research`
   - DoorDash Decoupled Search Grounding moves web search out of the model API and behind a shared MCP gateway. In production, it matched native search accuracy while cutting search cost from $7.90 to $0.110 per 1,000…
   - covered by [Hacker News](https://news.ycombinator.com/item?id=50703563 "DoorDash reduced LLM search costs by 98% without losing accuracy")
2. **[Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/)** — Hacker News · 17h ago
   - HN 751 pts · 399 comments · discussion: [HN](https://news.ycombinator.com/item?id=50707834)
3. **[Squashfs: Fix a lot of AI issues and AI style issues](https://lkml.iu.edu/hypermail/linux/kernel/2611.2/22806.html)** — Hacker News · 4h ago
   - HN 184 pts · 137 comments · discussion: [HN](https://news.ycombinator.com/item?id=50713966)
4. **[EponaX: Recipes for Training and Deploying World-Action Models in the Real World](https://arxiv.org/abs/2611.35081)** — HF Daily Papers · 1d ago · `research`
   - World-action models promise to turn predictive scene representations directly into driving decisions. Deploying these models on real vehicles requires processing multi-camera context and long-horizon dynamics within the…
   - ▲ 111 on HF
5. **[Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](https://huggingface.co/blog/allenai/dr-tulu2)** — Hugging Face · 19m ago · `agents`
   - covered by [Ai2](https://allenai.org/blog/dr-tulu2 "Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments")
6. **[BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization](https://arxiv.org/abs/2611.24578)** — HF Daily Papers · 1d ago · `llm` `multimodal`
   - BaseRSI internalizes harness improvements into a base model's weights through training-free, block-wise activation-guided edits, enabling recursive self-improvement that improves vision-language reasoning.
   - ▲ 73 on HF
7. **[Anthropic says it has cracked form of advanced data protection encryption](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)** — The Guardian · 21h ago · `llm` `safety`
   - AI fears grow as maker of Claude chatbot also delays next model to reduce safety threat What is Anthropic’s encryption breakthrough and how will it affect data security? Anthropic has said it has discovered a way to…
   - HN 55 pts · 1 comments · discussion: [HN](https://news.ycombinator.com/item?id=50704044)
8. **[Voxtral Transcribe 3: Under the hood.](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/)** — Mistral AI · 4h ago
   - Voxtral Transcribe 3 achieves state-of-the-art transcription and diarization with support for more than 50 languages. It provides fast, accurate and realtime transcriptions to a global audience.
9. **[Quoting Josh Dunsterville](https://simonwillison.net/2026/Dec/1/josh-dunsterville/)** — Simon Willison · 6m ago · `coding` `llm`
   - Grok Build (previously Cursor, not to be confused with the previous Grok Build, now the Grok Build terminal) by SpaceXSI (previously SpaceXAI, previously xAI, aka XAI Corp, owner of X (previously Twitter) by X Corp) by…
10. **[Harness Engineering Through Configuration: What VAKRA Taught CUGA](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra)** — Hugging Face · 26m ago
11. **[poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5)** — HF Models · 22h ago · `open-source`
    - Trending model on Hugging Face · 133 likes.
    - ♥ 133 on HF
12. **[An Introduction to Probabilistic Programming (2021)](https://arxiv.org/abs/1809.10756)** — Lobsters · 21h ago
    - Comments
    - discussion: [Lobsters](https://lobste.rs/s/qtjgym/introduction_probabilistic)

## News (102)

- **[Here’s what you need to know about AI’s potential threat to encryption](https://www.technologyreview.com/2026/11/30/1150115/explain-ai-potential-threat-encryption/)** — MIT Technology Review · 23h ago
  - MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. A frontier lab is rumored to…
  - covered by [The Decoder](https://the-decoder.com/anthropic-reportedly-used-claude-to-find-a-potential-flaw-in-encryption-meant-to-withstand-future-quantum-computers/ "Anthropic reportedly used Claude to find a potential flaw in encryption meant to withstand future quantum computers"), [WIRED](https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/ "Relax, Anthropic Probably Didn’t Break Encryption. But It Could Pose a Post-Quantum Threat")
- **[Now Jensen Huang says Nvidia will get tough on AI export controls](https://www.theverge.com/ai-artificial-intelligence/1046451/nvidia-ai-export-controls-compliance)** — The Verge · 1d ago · `infra` `policy`
  - Nvidia CEO Jensen Huang has announced plans for the company to "enhance" the compliance, training, and operations processes that are supposed to stop banned countries from getting access to its most advanced AI chips…
  - covered by [Unite.AI](https://www.unite.ai/jensen-huang-says-nvidia-complied-with-ai-chip-export-controls/ "Jensen Huang Says NVIDIA Complied with AI Chip Export Controls"), [CNBC](https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html "Nvidia strengthens AI chip export controls as Jensen Huang heads to Congress")
- **[Google expands its tools for publishers as search traffic dries up](https://techcrunch.com/2026/12/01/google-expands-its-tools-for-publishers-as-search-traffic-dries-up/)** — TechCrunch · 15m ago
  - Google is expanding its ‘Favorites’ feature and publisher profiles, while introducing more detailed analytics for AI Search traffic.
- **[Read Jensen Huang’s opening remarks to Congress: ‘I made serious mistakes’](https://www.theverge.com/tech/1048093/nvidia-jensen-huang-opening-remarks-congress)** — The Verge · 54m ago · `infra` `policy`
  - Nvidia CEO Jensen Huang says he "did not believe" Alice Huang was a spy or a Chinese asset during his "interactions" with her. Huang shared the opening remarks today as part of his testimony on Capitol Hill, where…
- **[Huang defends China chip strategy, denies national security violations](https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/)** — TechCrunch · 1h ago · `infra` `policy`
  - Nvidia CEO Jensen Huang defended selling AI chips to China in congressional testimony, denying export control violations and addressing his relationship with a suspected Chinese intelligence asset amid national security…
- **[Building the next cognitive network](https://www.technologyreview.com/2026/12/01/1148615/building-the-next-cognitive-network/)** — MIT Technology Review · 1h ago · `agents` `robotics`
  - For decades, classical binary computing has formed the foundation of modern digital technology. This deterministic, rule-based system is highly precise and predictable—perfect for mathematical logic, spreadsheets, and…
- **[Nvidia reveals AI servers designed for SpaceX satellites that will launch next year](https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space)** — The Verge · 1h ago · `infra`
  - Nvidia says it worked with SpaceX to co-design a new Kyber Galaxy AI server setup that can connect 72 Nvidia Rubin GPUs and 36 Vera CPUs in space. They say it fits the same compute density of servers made to operate on…
- **[FoodMarble raises $8.9M to use breath tests and AI to decode the gut microbiome](https://techcrunch.com/2026/12/01/foodmarble-raises-8-9m-to-use-breath-tests-and-ai-to-decode-the-gut-microbiome/)** — TechCrunch · 2h ago · `business` `science-health`
  - The startup offers a connected breath-testing device and app that provide users with at-home insights into how their gut responds to food, along with a clinical device used by healthcare professionals across the U.S.
- **[Securing the enterprise with AI detection and response](https://www.technologyreview.com/2026/12/01/1149847/securing-the-enterprise-with-ai-detection-and-response/)** — MIT Technology Review · 3h ago · `agents`
  - A sales manager asks an AI agent to prepare a customer briefing. It searches internal files, the customer relationship management (CRM) system, and email threads, then invokes productivity tools and summarizes the…
- **[Canada warns some public websites may go offline after AI cyber threats](https://www.bbc.co.uk/news/articles/cqpv9dyxm4e3o)** — BBC News · 3h ago
  - Ottawa says unauthorised activity was detected on one of its web-based systems last week, prompting fresh precautions.
  - covered by [The Guardian](https://www.theguardian.com/world/2026/dec/01/canada-public-websites-warning-after-detecting-ai-cyber-attack "Canada warns some public websites may go offline after detecting AI enabled cyber attack")
- **[Raising the stakes for enterprise networks with AI modernization](https://www.technologyreview.com/2026/12/01/1148091/raising-the-stakes-for-enterprise-networks-with-ai-modernization/)** — MIT Technology Review · 4h ago · `agents`
  - Enterprise networks are under severe strain. As companies rush to deploy artificial intelligence, the technology is quickly becoming the biggest source of demand on the network. Now, agentic AI is adding to the load…
- **[Valve cancels indie game showcase amid a deluge of AI slop](https://www.theverge.com/games/1047879/steam-next-fest-february-2027-canceled-ai-slop)** — The Verge · 4h ago
  - Valve has canceled the Steam Next Fest event it had scheduled for February 2027, as it struggles to accommodate a "substantial increase in games and related content". In its announcement, Valve said it needs time to…
- **[Anthropic’s bombshell cryptography breakthrough is kind of fine, actually](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/)** — MIT Technology Review · 5h ago · `research`
  - Anthropic has published new breakthroughs in a form of cryptography that has potential implications for algorithms designed to secure data against attacks run on quantum computers. The news, which comes after days of…
- **[‘Get a Grip!’ David Fincher, Alanis Morissette, and Margaret Atwood Piss Off Their Fans With AI](https://www.wired.com/story/major-artists-and-creatives-are-pissing-off-fans-with-ai/)** — WIRED · 7m ago
  - Admissions from director David Fincher and singer Alanis Morissette that they use the contentious technology are being met with hostility from fans who feel betrayed.
- **[GITEX GLOBAL turns Dubai into a rare venue where US tech giants, European providers, and Chinese rivals still overlap](https://the-decoder.com/gitex-global-turns-dubai-into-a-rare-venue-where-us-tech-giants-european-providers-and-chinese-rivals-still-overlap/)** — The Decoder · 15m ago · `infra` `robotics`
  - GITEX GLOBAL runs December 7 through 11 in Dubai, bringing together more than 6,000 exhibitors and around 200,000 industry visitors. US giants like Microsoft and Nvidia will share floor space with China's Huawei and…
- _…and 85 more stories in the day's archive file._

## Labs, companies and newsletters (58)

- **[Introducing Mistral Multimodal Embed](https://mistral.ai/news/mistral-multimodal-embed/)** — Mistral AI · 1d ago · `llm` `multimodal` `open-source` `rag-search`
  - Clipstral is Mistral's 1.2B open-weight multimodal embedding model unifying images, videos and multilingual text, with fast, flexible deployment.
  - covered by [MarkTechPost](https://www.marktechpost.com/2026/12/01/mistral-ai-releases-mistral-multimodal-embed-clipstral/ "Mistral AI Releases Mistral Multimodal Embed, a 1.2B Open Embedder")
- **[State of Open Source on Hugging Face: Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)** — Hugging Face · 18h ago · `open-source`
- **[Week Progress](https://simonwillison.net/2026/Nov/30/week-progress/)** — Simon Willison · 20h ago · `coding` `llm`
  - Tool: Week Progress Another extremely specific tool: my Anthropic subscription limits reset every Wednesday at 11am, but Claude Code reports quotas in terms of percentages. I'm currently 72% of the way through my…
- **[Bringing climate risk into focus with GenFocal](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/)** — Google Research · 20h ago · `science-health`
  - Climate & Sustainability
- **[Netomi unlocks the agentic web for the enterprise](https://openai.com/business/customer-stories/netomi-2026)** — OpenAI · 1d ago · `agents` `business`
  - Netomi’s Agentic Digital Experience Studio uses OpenAI’s frontier intelligence to shape a brand’s digital world as each customer explores it.
- **[How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)** — Google AI · 23h ago · `agents` `coding` `llm`
  - Portrait of Google Antigravity lead Varun Mohan smiling outdoors, wearing glasses and a dark green knit polo shirt.
- **[From Factory Floors to Farm Fields, Robots Take On the Heavy Lifting With NVIDIA Technologies](https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/)** — NVIDIA Blog · 6h ago · `infra` `robotics` `safety`
  - Robots are expanding what American workers can accomplish, with advancements in physical AI — and a focus on safety engineered into every layer — helping these machines take on demanding work and offload dangerous…
- **[NVIDIA Advances Wireless Networks as Platforms for Physical AI](https://blogs.nvidia.com/blog/wireless-networks-physical-ai/)** — NVIDIA Blog · 6h ago · `infra` `open-source`
  - Wireless networks are built to connect devices, but the same signals can also help them understand the physical world. NVIDIA Aerial Sense, a new open source portfolio announced today, extracts information from 5G and…
- **[NVIDIA GeoNeMo Helps Developers Build Agents to Speed Geospatial Intelligence from Earth to Orbit](https://blogs.nvidia.com/blog/geonemo-open-toolkit/)** — NVIDIA Blog · 6h ago · `agents` `infra` `science-health`
  - Satellite data helps communities detect wildfires, monitor crops and respond to disasters, but turning observations into actionable insights can take hours or days, delaying response and potentially putting lives at…
- **[Patients Move Closer to Better Treatments as NVIDIA and Healthcare Leaders Speed Research](https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/)** — NVIDIA Blog · 6h ago · `science-health` `agents` `infra` `robotics`
  - NVIDIA and U.S. life sciences leaders are using AI to advance biomedical research, develop potential treatments and bring specialized care closer to patients. Being showcased at GTC Washington, D.C., the projects…
- **[NVIDIA Announces Model Risk Bench to Help Identify and Mitigate Safety Risks](https://blogs.nvidia.com/blog/open-model-risk-management-framework/)** — NVIDIA Blog · 6h ago · `agents` `business` `infra` `open-source`
  - NVIDIA is introducing Model Risk Bench, a suite that builds on joint risk-management and evaluation work with Microsoft and contributions from the broader ecosystem, helping developers and enterprises assess model risks…
- **[NVIDIA Local AI Systems Give America Private, Secure Access to Open Source Models, Agents and Operating Systems Running on Device](https://blogs.nvidia.com/blog/local-ai-openshell-rtx-spark-gtc-dc/)** — NVIDIA Blog · 6h ago · `agents` `infra` `open-source`
  - As agents begin to act on a user’s behalf, open source technologies enable users to control what models they run, as well as where and how they run them — including on their local hardware — helping make technological…
- **[Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)** — Hugging Face · 1d ago · `llm` `multimodal`
- **[We're rolling out a new model training control for Search Services History.](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)** — Google AI · 1d ago
  - Manage your Google data with a new setting that lets you opt out of AI training while keeping your Search, Maps, and Shopping history. Update yours.
- **[What Counts as an Algorithmic Secret in LLM Research?](https://sebastianraschka.com/blog/2026/algorithmic-secrets-in-llm-research.html)** — Sebastian Raschka · 47m ago · `llm` `open-source`
  - My take on Dario Amodei's call to protect algorithmic secrets and how frontier LLMs benefit from publicly shared research.
- _…and 39 more stories in the day's archive file._

## Research papers (154)

- **[LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction](https://arxiv.org/abs/2611.36088)** — HF Daily Papers · 1d ago · `evals`
  - LongWM-Bench evaluates interactive world models over extended rollouts, revealing that visual consistency does not guarantee reliable control, memory retention, or coherent scene evolution.
  - ▲ 61 on HF
- **[MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?](https://arxiv.org/abs/2611.32172)** — HF Daily Papers · 1d ago · `evals` `multimodal`
  - MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day work. We release its first subset, MediaStormBench-CameraLog (CameraLogBench)…
  - ▲ 51 on HF
- **[REE: A Scientific Research Entrance Exam for AI Agents](https://arxiv.org/abs/2611.34646)** — HF Daily Papers · 1d ago · `agents` `evals` `research`
  - Autonomous research agents are emerging as a promising approach to scientific problem-solving across disciplines, owing to their growing ability to improve a solution through repeated experiments. Evaluating this…
  - ▲ 34 on HF
- **[KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment](https://arxiv.org/abs/2611.36545)** — HF Daily Papers · 1d ago · `multimodal` `safety`
  - State-of-the-art results in multimodal generation are achieved by Latent Diffusion Models (LDM), which rely on continuous representations of source media. Such representations should carry features of original data…
  - ▲ 31 on HF
- **[More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation](https://arxiv.org/abs/2611.36826)** — HF Daily Papers · 1d ago · `rag-search`
  - A more informed teacher in on-policy distillation can yield less useful supervision because the student is updated on its own sampled tokens, and aligning the supervised answer sequence is critical for effective…
  - ▲ 31 on HF
- **[WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration](https://arxiv.org/abs/2611.34043)** — HF Daily Papers · 1d ago · `agents` `llm` `research` `robotics`
  - A robot learning from one human demonstration may rarely succeed on its own, leaving reinforcement learning (RL) with little reward feedback. We introduce WISER-RL ({W}ake--sleep policy improvement loop, {I}mitation…
  - ▲ 30 on HF
- **[LEAP: Lean as Policy for Verifiable Robot Control](https://arxiv.org/abs/2611.36564)** — HF Daily Papers · 1d ago · `agents` `evals` `multimodal` `robotics`
  - A language-model agent writes feasible action sets in Lean 4, enabling selection and verification of robot actions before execution, validated on manipulation benchmarks.
  - ▲ 27 on HF
- **[SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems](https://arxiv.org/abs/2611.29912)** — HF Daily Papers · 1d ago · `agents` `llm` `multimodal` `robotics`
  - SuperNav-1.5 uses an agent-built spatial memory and agent-guided relocalization to enable efficient multi-session robot navigation to successive object goals.
  - ▲ 27 on HF
- **[Agent Learning from Single-Feedback Deployment Experience](https://arxiv.org/abs/2611.35765)** — HF Daily Papers · 1d ago · `agents` `llm`
  - A testbed for sequential workspace and AI research tasks enables a self-rewarded exploration method that improves small self-hosted LLM assistants from single-feedback deployment experience by expanding rollouts and…
  - ▲ 21 on HF
- **[MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory](https://arxiv.org/abs/2611.37359)** — HF Daily Papers · 1d ago · `evals` `rag-search`
  - MemoRenderer uses geometry-aligned visual memory and code-driven retrieval to maintain consistent appearance in code-driven world models, with an instance-based memory bank and a new benchmark for evaluating visual…
  - ▲ 18 on HF
- **[DMTP: A Better First Token for Block Drafting via MTP](https://arxiv.org/abs/2611.37561)** — HF Daily Papers · 1d ago · `infra` `llm`
  - DMTP cooperatively combines native multi-token prediction with parallel DFlash drafting to improve speculative decoding accuracy and throughput for large language model inference.
  - ▲ 17 on HF
- **[Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444)** — HF Daily Papers · 1d ago · `llm` `agents` `evals`
  - Workflow-CAD uses engineer-level workflows as the action space for a closed-loop LLM agent, improving complex CAD modeling and assembly generation and supported by a new holistic benchmark.
  - ▲ 16 on HF
- **[RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation](https://arxiv.org/abs/2611.32016)** — HF Daily Papers · 1d ago · `agents` `evals` `llm` `multimodal`
  - RoboHarness-RL improves compact open-weight vision-language models for robot manipulation through agentic reinforcement learning with tool calls and hierarchical memory, raising success rates on manipulation benchmarks.
  - ▲ 16 on HF
- **[Verifying Visual Claims Step by Step for On-Policy Distillation](https://arxiv.org/abs/2611.35321)** — HF Daily Papers · 1d ago · `multimodal`
  - Visual Verification for On-Policy Distillation verifies each visual claim in a teacher’s reasoning and uses contrastive pairs to train a student policy, reducing propagated visual errors and improving reasoning accuracy.
  - ▲ 16 on HF
- **[MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds](https://arxiv.org/abs/2611.36484)** — HF Daily Papers · 1d ago · `agents`
  - Agents that build 3D worlds need assets they can inspect, edit and reuse through code, yet dense generators such as TRELLIS.2 and Pixal3D produce hundreds of thousands to millions of triangles from one image. We present…
  - ▲ 14 on HF
- _…and 137 more stories in the day's archive file._

## Tools and launches (19)

- **[Show HN: 15,000 HN-recommended books, 100 AI insights per book](https://books.opendb.app/)** — Show HN · 1d ago
  - HN 21 pts · 7 comments · discussion: [HN](https://news.ycombinator.com/item?id=50699148)
- **[Show HN: Local Bakery: Local AI video generator for open and cloud AI models](https://localbakery.co/)** — Show HN · 1d ago
  - HN 17 pts · 3 comments · discussion: [HN](https://news.ycombinator.com/item?id=50701055)
- **[Show HN: Fewer – I cut 86% of Claude Code tokens with the same answers](https://github.com/hazemdawahi/fewer)** — Show HN · 23h ago · `coding` `llm`
  - HN 10 pts · discussion: [HN](https://news.ycombinator.com/item?id=50701867)
- **[baidu/Unlimited-SVG](https://huggingface.co/spaces/baidu/Unlimited-SVG)** — HF Spaces · 1d ago · `open-source`
  - Trending Space on Hugging Face · 38 likes.
  - ♥ 38 on HF
- **[Tend — let anyone book a paid meeting with you](https://www.producthunt.com/products/tend-6)** — Product Hunt · 11h ago
  - let anyone book a paid meeting with you
- **[Orthogonal — The data marketplace for agents](https://www.producthunt.com/products/orthogonal)** — Product Hunt · 13h ago · `agents`
  - The data marketplace for agents
- **[AWS Quick Docs, Sheets & Slides — Amazon's AI-native alternative to Microsoft Office](https://www.producthunt.com/products/aws-quick-docs-sheets-slides)** — Product Hunt · 13h ago
  - Amazon's AI-native alternative to Microsoft Office
- **[Besydr — A self-learning supervisor for coding agents](https://www.producthunt.com/products/besydr)** — Product Hunt · 14h ago · `agents` `coding`
  - A self-learning supervisor for coding agents
- **[Aulopolis 2.0 — Turn ideas into interactive web presentations with AI](https://www.producthunt.com/products/aulopolis-slides)** — Product Hunt · 14h ago
  - Turn ideas into interactive web presentations with AI
- **[Inba — A group chat where your AI agents share context](https://www.producthunt.com/products/inba)** — Product Hunt · 17h ago · `agents`
  - A group chat where your AI agents share context
- **[Orchestra Personal — One shared memory for your AI chats, coding sessions & files](https://www.producthunt.com/products/orchestra-personal)** — Product Hunt · 18h ago · `coding`
  - One shared memory for your AI chats, coding sessions & files
- **[Tally — Your expenses, tracked by AI](https://www.producthunt.com/products/tally-15)** — Product Hunt · 19h ago
  - Your expenses, tracked by AI
- **[Tably — A new way to type: autocomplete that knows your work](https://www.producthunt.com/products/tably-5)** — Product Hunt · 20h ago
  - A new way to type: autocomplete that knows your work
- **[Browser Layer — A terminal browser for AI agents](https://www.producthunt.com/products/browser-layer)** — Product Hunt · 23h ago · `agents`
  - A terminal browser for AI agents
- **[Reckon — a natural-language calculator](https://www.producthunt.com/products/reckon-2)** — Product Hunt · 1d ago
  - a natural-language calculator
- _…and 4 more stories in the day's archive file._

## Open-source repos (8)

- **[chrisryugj/kordoc](https://github.com/chrisryugj/kordoc)** — GitHub Trending · new · `agents`
  - 📄 한국 공문서를 AI가 읽고 쓰게 합니다. HWP·HWPX·PDF·오피스·스캔 이미지를 Markdown으로, Markdown을 HWPX 공문서로 바꾸고 양식 채우기·신구대조·서식 보존 편집까지. 라이브러리·CLI·MCP 서버 | Korean documents for AI: HWP, HWPX, PDF, Office and scans to Markdown, and Markdown back…
  - ★ 3.2k (+15 today)
- **[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)** — GitHub · 4d ago · `agents` `coding` `llm`
  - Project management for software teams that work with coding agents. The board is Markdown in your repo; people use a CLI and a web board, agents use MCP.
  - ★ 458
- **[shifulegend/claude-ready](https://github.com/shifulegend/claude-ready)** — GitHub · 2d ago · `agents` `coding` `llm`
  - One-command /claude-ready skill that audits any repo and scaffolds lean CLAUDE.md, scoped rules, permissions, and hooks.
  - ★ 119
- **[quietbig/image-line-sytrus](https://github.com/quietbig/image-line-sytrus)** — GitHub · 5d ago · `llm` `multimodal`
  - Image Line Sytrus: hybrid FM and subtractive synthesizer plugin for Windows 10/11, with six-operator FM engine, drawable envelope and LFO curves, per-part effect racks and harmonic oscillator editing for sound design…
  - ★ 224
- **[IgorAherne/Spellcast3d](https://github.com/IgorAherne/Spellcast3d)** — GitHub · 6d ago
  - Generate high-quality 3D assets. Fast "image-\>3d-\>retopo-\>texture" pipeline. For game devs with 8GB+ vram
  - ★ 215
- **[meka-im/google-trends-for-agent](https://github.com/meka-im/google-trends-for-agent)** — GitHub · 6d ago · `agents` `llm` `open-source`
  - Open-source (MIT) pytrends alternative for AI agents, CLI & MCP — calibrated daily search volume via 59 Google Ads anchors
  - ★ 129
- **[andrewngcanton-gif/MCP-SuperAssistant-G](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G)** — GitHub · 6d ago · `agents` `coding` `llm`
  - Turn Gemini Web & Google AI Studio into a local coding agent via MCP — read/edit local projects, run commands, and loop tool calls automatically. Enhanced MCP SuperAssistant fork with WebCodex & RTK support.
  - ★ 135
- **[op7418/guizang-magi2-skill](https://github.com/op7418/guizang-magi2-skill)** — GitHub · 6d ago · `agents` `coding` `llm`
  - 歸藏 MAGI-2 Skill：打通 Video to Code（视频转一镜到底交互网页）与 Code to Video（代码动作预演控制 AI 视频）的 Agent Skill，内置 MAGI-2 提示词优化与 LibTV MCP 修复。AI Agent Skill for Antigravity, Claude Code & Codex.
  - ★ 106

## Models and datasets (17)

- **[harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted)** — HF Models · 1d ago · `open-source`
  - Trending image-text-to-text on Hugging Face · 142 likes · 261 downloads.
  - ♥ 142 on HF
- **[ScaleDown: Toolcall (free)](https://openrouter.ai/scaledown/toolcall:free)** — OpenRouter · 2h ago
  - Toolcall is a Constrained Decoding Model (CDM) from ScaleDown. ScaleDown Toolcall is constrained to the tools you supply, so it never generates text or content: it only returns the tool... · 1,000,000 token context, free
- **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)** — HF Models · 6d ago · `llm` `open-source`
  - Trending image-text-to-text on Hugging Face · 586 likes · 206 downloads.
  - ♥ 586 on HF
- **[Google: Gemini Carbon Latest](https://openrouter.ai/~google/gemini-carbon-latest)** — OpenRouter · 18h ago · `llm` `multimodal`
  - This model always redirects to the latest model in the Gemini Carbon family. · 1,048,576 token context, $4.00/$20.00 per M tokens
- **[Google: Gemini Hydrogen Latest](https://openrouter.ai/~google/gemini-hydrogen-latest)** — OpenRouter · 18h ago · `llm` `multimodal`
  - This model always redirects to the latest model in the Gemini Hydrogen family. · 1,048,576 token context, $1.50/$7.50 per M tokens
- **[Google: Gemini Neon Latest](https://openrouter.ai/~google/gemini-neon-latest)** — OpenRouter · 18h ago · `llm` `multimodal`
  - This model always redirects to the latest model in the Gemini Neon family. · 1,048,576 token context, $3.00/$15.00 per M tokens
- **[MoonshotAI: Kimi Pro Latest](https://openrouter.ai/~moonshotai/kimi-pro-latest)** — OpenRouter · 1d ago
  - This model always redirects to the latest model in the Kimi Pro family. · 1,048,576 token context, $0.24/$8.15 per M tokens
- **[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)** — HF Models · 8d ago · `llm` `open-source`
  - Trending image-text-to-text on Hugging Face · 207 likes · 602 downloads.
  - ♥ 207 on HF
- **[StepFun: Step 5](https://openrouter.ai/stepfun/step-5)** — OpenRouter · 1d ago · `agents`
  - Step 5 is StepFun’s latest flagship model for agentic work, built on a sparse Mixture-of-Experts (MoE) architecture with 27B active and 600B total parameters. Compared with Step 5 Preview, it... · 1,000,000 token…
- **[mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)** — HF Models · 13d ago · `llm` `multimodal` `open-source`
  - Trending feature-extraction on Hugging Face · 179 likes · 932 downloads.
  - ♥ 179 on HF
- **[poseljacob/tweet-human-vs-ai-v5](https://huggingface.co/datasets/poseljacob/tweet-human-vs-ai-v5)** — HF Datasets · 22h ago · `business` `multimodal` `open-source`
  - tweet-human-vs-ai-v5 Matched-topic Human-vs-AI X (Twitter) speech dataset and full evaluation traces accompanying poseljacob/Inkling-2-Mini-tweet-v5. Contents… Trending dataset on Hugging Face · 14 likes · 777 downloads.
  - ♥ 14 on HF
- **[inclusionAI: Ling 3.2 Air](https://openrouter.ai/inclusionai/ling-3.2-air)** — OpenRouter · 6d ago · `multimodal` `open-source`
  - Ling-3.2-air is an open-weight, native multimodal model from inclusionAI designed to combine computational efficiency with strong reasoning, workflow automation, and professional document… · 262,144 token context…
- **[harness-hub/UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)** — HF Datasets · 4d ago · `agents` `coding` `open-source`
  - UltraTerminal UltraTerminal is an inventory of 2,597 runnable agent tasks for reinforcement learning, covering coding, defensive authorization, knowledge work… Trending dataset on Hugging Face · 40 likes · 2,664…
  - ♥ 40 on HF
- **[Inception3D/HABI-12K](https://huggingface.co/datasets/Inception3D/HABI-12K)** — HF Datasets · 4d ago · `open-source`
  - HABI-12K HABI-12K is a synthetic indoor 3D dataset with 12,081 scenes and 2.16 million 2048 × 1024 panoramas. Each observation pairs RGB with metric depth… Trending dataset on Hugging Face · 34 likes · 11,763 downloads.
  - ♥ 34 on HF
- **[OpenMOSS-Team/GTAVI-preview](https://huggingface.co/datasets/OpenMOSS-Team/GTAVI-preview)** — HF Datasets · 7d ago · `open-source`
  - GTAVI Preview World model training datas from GTA VI. Captured by ZETA from OpenMOSS. There are two parts, trajectories and continuous recordings. Trajectories… Trending dataset on Hugging Face · 38 likes · 1,010…
  - ♥ 38 on HF
- _…and 1 more stories in the day's archive file._

## Releases (13)

- **[langgraph==1.2.25](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25)** — GitHub Releases · 33m ago
  - Changes since 1.2.24 release(langgraph): 1.2.25 ( #9968 ) fix(langgraph): give add_messages writes and StateGraph input message ids before they are saved ( #9772 ) fix(langgraph): stream tool events live with…
- **[mastra backup/pr-28283-20261201b: fix(core): match only a run's own resume labels when checking toolCallId](https://github.com/mastra-ai/mastra/releases/tag/backup%2Fpr-28283-20261201b)** — GitHub Releases · 1h ago
  - Co-authored-by: capy-ai\[bot\] \<230910855+capy-ai\[bot\]@users.noreply.github.com\>
- **[ComfyUI v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)** — GitHub Releases · 13h ago
  - ComfyUI v0.47.0
- **[sglang v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0)** — GitHub Releases · 15h ago
  - Bump v1.0
- **[claude-code v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)** — GitHub Releases · 17h ago · `agents` `llm`
  - What's changed Added REVIEW.md support to /code-review : local reviews now follow the root REVIEW.md on your repository's default branch Added the ability for Claude to stop one running agent of a workflow while the…
- **[openai-python v3.61.0](https://github.com/openai/openai-python/releases/tag/v3.61.0)** — GitHub Releases · 18h ago · `evals`
  - 3.61.0 (2026-11-30) Features api: deprecate Evals and saved prompt references ( #4351 ) ( d46cf5b ) Bug Fixes honor module base URL changes for WebSocket connections ( #4319 ) ( 3146a6d ) recheck browser cancellation…
- **[anthropic-sdk-python v2.15.0](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.15.0)** — GitHub Releases · 20h ago
  - Features api: add api_key_requester_unconfirmed error code to the Admin API api: add error codes for cost report size limits api: add the user_profile_cleared error code to workspace updates Bug Fixes client: tighten…
- **[openai-agents-python v0.26.1](https://github.com/openai/openai-agents-python/releases/tag/v0.26.1)** — GitHub Releases · 21h ago · `agents`
  - 0.26.1 (2026-11-30) Bug Fixes deps: update httpx2 requirement from \>=2.16.0 to \>=2.16.2 in /examples/realtime/twilio ( #6196 ) ( cd68216 ) deps: update httpx2 requirement from \>=2.16.0 to \>=2.16.2 in…
- **[langfuse v4.90.0](https://github.com/langfuse/langfuse/releases/tag/v4.90.0)** — GitHub Releases · 22h ago · `agents`
  - What's Changed feat(metrics): add a billable-units view to dashboards, Metrics API v2, MCP and monitorsa by @Steffen911 in #20739 feat(ai-gateway): show user spend budget indicator on overview header by @wochinge in…
- **[mastra backup/pr-31962-20261201](https://github.com/mastra-ai/mastra/releases/tag/backup%2Fpr-31962-20261201)** — GitHub Releases · 1d ago · `business`
  - fix(core): reject startup isolation when a new session re-creates a t…
- **[langfuse v4.89.0](https://github.com/langfuse/langfuse/releases/tag/v4.89.0)** — GitHub Releases · 1d ago · `safety`
  - What's Changed perf(web): bound the trace access lookup on events trace routes by @tobi12345 in #20997 chore(app-shell): remove classic/new navigation switch by @nkabardin in #20999 chore: add CODEOWNERS for…
- **[crewAI 1.15.47](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47)** — GitHub Releases · 1d ago
  - What's Changed Documentation Update snapshot and changelog for v1.15.46 Other Changes Update litellm model catalog for v1.15.47 Contributors João Moura (@joaomdmoura)
- **[crewAI 1.15.46](https://github.com/crewAIInc/crewAI/releases/tag/1.15.46)** — GitHub Releases · 1d ago · `agents` `evals`
  - What's Changed Features Add Jev Choice decision tool Create a temporary account when deploy or evals need a login Answer human feedback in chat and skip classification for exact options Give conversational agents a…

## Discussions (18)

- **[Cryptanalytic result from Anthropic: paper title leaked](https://twitter.com/justalexoki/status/2127397764250456277)** — Hacker News · 1d ago · `research`
  - See also https://www.theguardian.com/technology/2026/nov/30/anthropic... https://scottaaronson.blog/?p=10405
  - HN 554 pts · 763 comments · discussion: [HN](https://news.ycombinator.com/item?id=50701252)
- **[Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver)** — Hacker News · 1d ago · `infra` `open-source`
  - HN 909 pts · 451 comments · discussion: [HN](https://news.ycombinator.com/item?id=50698903)
- **[CrowdGPT – A Collaboratively Trained AI](https://www.crowdgpt.net/)** — Hacker News · 20h ago
  - HN 551 pts · 209 comments · discussion: [HN](https://news.ycombinator.com/item?id=50705136)
- **[I built an LLM where Gemini 4 wrote the initial weights as code](https://weights-as-code.pages.dev/)** — Hacker News · 1d ago · `llm`
  - HN 518 pts · 181 comments · discussion: [HN](https://news.ycombinator.com/item?id=50699217)
- **[Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second](https://bel.belfortlabs.com/)** — Hacker News · 17h ago · `llm`
  - HN 242 pts · 93 comments · discussion: [HN](https://news.ycombinator.com/item?id=50707490)
- **[AI is now smarter than me](https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html)** — Hacker News · 1d ago
  - HN 257 pts · 268 comments · discussion: [HN](https://news.ycombinator.com/item?id=50699176)
- **[GPT-6 Astra sabotages AI safety efforts](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/)** — Hacker News · 15h ago · `llm` `safety`
  - HN 88 pts · 36 comments · discussion: [HN](https://news.ycombinator.com/item?id=50708911)
- **[AlexNot is a pure-symbolic ARC-AGI-1/2 solver](https://ncase.me/alexnot-paper/AlexNot2026.pdf)** — Hacker News · 1d ago · `evals`
  - HN 201 pts · 28 comments · discussion: [HN](https://news.ycombinator.com/item?id=50699057)
- **[From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)** — Hacker News · 13h ago · `agents` `coding` `llm`
  - HN 56 pts · 19 comments · discussion: [HN](https://news.ycombinator.com/item?id=50710011)
- **["Yesterday, OpenRouter users spent more on models from Google than Anthropic"](https://twitter.com/OpenRouter/status/2127441848339988867)** — Hacker News · 20h ago
  - HN 46 pts · 16 comments · discussion: [HN](https://news.ycombinator.com/item?id=50704827)
- **[Compare AI models side by side in a spreadsheet format](https://gentable.ai/)** — Hacker News · 22h ago
  - HN 50 pts · 12 comments · discussion: [HN](https://news.ycombinator.com/item?id=50703208)
- **[Homomorphically Encrypted Llama3-8B at 2 tokens/sec](https://www.jeremykun.com/2026/11/30/belfort-fhe-llama/)** — Hacker News · 22h ago
  - HN 45 pts · 15 comments · discussion: [HN](https://news.ycombinator.com/item?id=50703263)
- **[Anthropic is pausing the release of advanced AI models to improve safety](https://www.cnn.com/2026/11/30/tech/anthropic-pause-ai-models-safety-concerns)** — Hacker News · 22h ago · `safety`
  - HN 50 pts · 2 comments · discussion: [HN](https://news.ycombinator.com/item?id=50702803)
- **[Nvidia says more than 200k GPUs to be deployed at AI sites in Israel by 2030](https://www.reuters.com/world/middle-east/nvidia-says-more-than-200000-gpus-be-deployed-ai-sites-israel-by-2030-2026-11-30/)** — Hacker News · 18h ago · `infra`
  - HN 33 pts · 6 comments · discussion: [HN](https://news.ycombinator.com/item?id=50706892)
- **[The Agent Use of Agent Beings: Agent Cybernetics Is the Missing Science of Foundation Agents](https://arxiv.org/abs/2605.10754)** — Lobsters · 1d ago · `agents`
  - Comments
  - discussion: [Lobsters](https://lobste.rs/s/4mt9fz/agent_use_agent_beings_agent_cybernetics)

---

### Source health

- `xai-news` failed: no sitemap URL matches \`include\`; did the site change?

_Generated 2026-12-01 16:16 UTC by ai-radar._
