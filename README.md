# Hi, I'm Evgeniya Kolesnikov

**AI Product Manager | AI Search (GEO/AEO) and Claude Code Agent Skills**
Tel Aviv, Israel · [LinkedIn](https://www.linkedin.com/in/evgeniya-kolesnikov)

Product manager with 9 years in B2B and B2B2C SaaS: HealthTech, FinTech and eCommerce. At DataArt I own the GEO/AEO visibility of dataart.com. I build Claude Code agent skills for my product work and for the marketing, PR, editorial and Sales teams.

### What I Work On
- **GEO / AEO for dataart.com.** The number of site pages that Bing AI cites per day tripled from July to September 2026. Cloudflare's agent-readiness check rates the site Agent-Native (Level 5). I own the plan for mcp.dataart.com, a public MCP server that gives AI assistants our case studies.
- **Claude Code agent skills.** 20+ skills I built and use: a GEO service for client websites (free check, audit, fix list, client report), a monthly site report from search to enquiry, page reviews for SEO, GEO and conversion, a news radar and article drafts for the editorial team, and prospect research for Sales.
- **Site analytics, experiments and compliance.** Defined the site team's KPIs and guardrails. Set up A/B testing from scratch and ran 10+ third-party integrations such as HubSpot and Microsoft Clarity. Chose and set up the Usercentrics consent platform on 3 sites for GDPR, UK GDPR and CPRA.

### Products I Built for Clients (DataArt and EPAM, 2016-2026)
- **HealthHero**, a UK digital clinic. Launched a B2B2C portal for digital diagnostics and treatment. Raised lead-to-purchase conversion for diagnostics from 4% to 21%.
- **A large US behavioral healthcare company.** Replaced several legacy portals with one B2B2C patient platform, cutting operating costs by 28%.
- **METRO Markets**, a B2B wholesale marketplace. Built a tax-compliant invoicing module for the launch in Italy.
- **A clinical trial recruitment company.** Raised trial enrollment by 14% with an eligibility algorithm built on data from previous trials.
- **A global spirits company.** Implemented a marketing operations platform, contributing to 2x customer orders.
- **A US startup in scientific data search.** Delivered a visualization solution for a scientific data search SaaS used by 150+ research labs.
- **A global biopharma company.** Led design and development of a drug discovery platform.

Some client names are not disclosed under NDA.

### Open-Source Work

**Agent skills and tools.** The skills use the open Agent Skills format: a folder with a `SKILL.md` file. Built in Claude Code. ai-tells and gsc-prompt-queries are also tested in Antigravity CLI, which loads skills from `.agents/skills/` (Codex reads the same folder).

- **[ai-tells](https://github.com/evkoff/ai-tells)** (agent skill): finds signs of AI writing in a text and proposes plain fixes. Works in any agent that reads Agent Skills.
- **[gsc-prompt-queries](https://github.com/evkoff/gsc-prompt-queries)** (agent skill and command-line tool): counts Google Search Console queries that read like prompts to an AI assistant, month by month. Works in any agent that reads Agent Skills, or from the terminal with no agent at all.
- **[bing-ai-citations](https://github.com/evkoff/bing-ai-citations)** (agent skill and command-line tool): reads the Bing Webmaster Tools AI Performance exports and shows which pages of your site Bing's AI cites, under which queries, and how this changes over time.
- **[gsc-ai-features](https://github.com/evkoff/gsc-ai-features)** (agent skill and command-line tool): reads the Google Search Console export of the generative AI features report and shows which pages appear in AI Overviews and other AI answers, by week, country and device. Refuses comparisons the data does not support.
- **[geo-news-radar](https://github.com/evkoff/geo-news-radar)** (agent skill): reads search engine and AI assistant release notes and industry blogs, keeps only news that changes what a website team should do, and writes one short card per change. Run it when you want.
- **[seo-geo-tool-finder](https://github.com/evkoff/seo-geo-tool-finder)** (Claude Code skill): you list what your SEO, GEO or AEO work is missing (rank tracking, keyword volumes, AI citation tracking). When you run it, it finds new skills and MCP servers that cover those needs and skips the ones you already have installed. Built for Claude Code.
- **[claude-code-harness-radar](https://github.com/evkoff/claude-code-harness-radar)** (Claude Code skill): reads Anthropic and Claude Code updates when you run it and proposes changes to your hooks, skills and CLAUDE.md, each tied to a real file. For Claude Code only, by design.
- **[claude-code-memory-review](https://github.com/evkoff/claude-code-memory-review)** (Claude Code skill): clean-up of Claude Code memory: finds duplicates, past dates and facts that repeat CLAUDE.md, then proposes keep, merge or delete. For Claude Code only, by design.
- **[claude-code-token-guards](https://github.com/evkoff/claude-code-token-guards)** (Claude Code hooks): five hooks and one report command that stop wasted tokens: repeat test and eval runs, large Jira reads, a task file lost at compaction, and skill-rule faults. Built for Claude Code; the repeat-test guard also runs in Antigravity CLI (its block of a repeat run tested live) and Codex CLI (same hook format, not yet tested live), and the skill checker runs as a plain command.
- **[claude-code-decision-checker](https://github.com/evkoff/claude-code-decision-checker)** (Claude Code agent): a read-only subagent that checks the decisions Claude took alone, with a script that shows where it always agrees. For Claude Code only, by design.

### LLM Evaluation and ML Projects
- **[ai-output-auditor](https://github.com/evkoff/ai-output-auditor)** (web app): detects hallucinations in LLM answers against the source document. Three methods compared on 300 human-labelled answers; an LLM judge wins with F1 0.81 ([try it](https://huggingface.co/spaces/Evkoff/ai-output-auditor))
- **[genai-ml-bootcamp](https://github.com/evkoff/genai-ml-bootcamp)** (course projects): about 70 assignments from a 24-week GenAI / ML bootcamp, from classification models to BERT fine-tuning, RAG and LLM agents with MCP

### Core Stack
`GEO / AEO` · `LLM evaluation` · `RAG` · `AI agents` · `Agent Skills` · `MCP` · `Claude Code` · `Python (pandas)` · `GA4` · `Google Search Console` · `Bing Webmaster` · `Google Tag Manager` · `HubSpot` · `Salesforce`
