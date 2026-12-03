<p align="center"><img src="role-book-banner.png" width="100%" alt="Role Book workflow. A brief goes through seven stages of specialist review and becomes one report with findings and reasons."></p>

<h1 align="center">Role Book</h1>

<p align="center"><strong>A collaborative research and planning toolkit for ChatGPT and Claude.</strong><br>
Bring a business decision. See what each specialist found, why it matters, and how the team reached its recommendation.</p>

<p align="center">
<a href="#quick-start">Install</a> · <a href="#see-it-in-action">Demo</a> · <a href="#workflows">Workflows</a> · <a href="#all-34-roles">All 34 roles</a> · <a href="#specialist-guides">Specialist guides</a> · <a href="#pricing">Pricing</a> · <a href="#how-it-works">How it works</a> · <a href="#faq">FAQ</a>
</p>

<p align="center">
<img alt="34 specialist roles" src="https://img.shields.io/badge/specialists-34-6259A7">
<img alt="49 field guides" src="https://img.shields.io/badge/field_guides-49-277356">
<img alt="Protocol MCP" src="https://img.shields.io/badge/protocol-MCP-355982">
<a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-C79F38"></a>
<a href="https://github.com/ojassawasthi-art/Role-Book/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ojassawasthi-art/Role-Book?style=flat"></a>
</p>

Role Book gives founders, marketers and small teams access to **34 specialist role playbooks and 49 field guides** through one Model Context Protocol (MCP) connector. Give your assistant a brief and ask for the full team, or call on one specialist for a focused task.

[Quick start](#quick-start) · [How it works](#how-it-works) · [Self-host](#host-your-own-mcp-server) · [Languages and source files](#languages-and-source-files) · [Download source](Marketing-Business-Roles-MCP.zip)

## What you get

- **A decision you can trace.** Read the recommendation first, then follow it back to the roles, reasons and evidence behind it.
- **A review across disciplines.** Later specialists can challenge an earlier assumption. A marketer proposing a larger spend, for example, can see whether Customer Insights has evidence of repeat demand.
- **A useful record of uncertainty.** The findings distinguish information from your brief, sourced claims, assumptions and professional judgment.
- **Reusable role materials.** Open a playbook or a field guide when you need a narrower deliverable, such as an interview plan or a lead qualification scorecard.

## See it in action

![Animated coffee launch example moving from one brief through specialist review to a launch plan](role-preview.gif)

**Example brief:** “I have ₹50,000 to launch a coffee brand on one campus. Which channel should I test first, and what would justify spending more?”

**Illustrative finding:** If the brief contains no repeat-purchase data, Customer Insights can flag repeat demand as an assumption. Performance Marketing can use that finding to propose a limited trial. Marketing Analytics can define how to track second purchases before the team recommends expanding the budget.

[Watch the 15-second video](role-demo.mp4) · [Follow all seven stages](#how-it-works)

## Workflows

| When you need | Ask Role Book | What to look for |
| --- | --- | --- |
| A team decision | “Run the full team on my launch brief.” | One plan, key disagreements, and a reasoned finding from each role |
| A specialist deliverable | “Use only Lead Hunter to qualify this supplied list of cafés.” | A scorecard and evidence of fit |
| A reusable working document | “Load Content Researcher and show me the guide for building a brief.” | A field guide you can apply in your own workflow |

## Specialist guides

Ask **“List the roles for content research”**, choose a role ID, then ask **“Load that role and show me its available guides.”** Select a filename from the result. You can also download the source package and read the Markdown files in `roles/<role-id>/references/`.

## All 34 roles

Ask for a specialist by name, or pass the exact role ID to `get_role`.

| # | Role | Role ID | Example task |
| ---: | --- | --- | --- |
| 1 | HR Operations Expert | `hr-operations-expert` | Build an onboarding checklist or review monthly payroll inputs. |
| 2 | Hook Creator | `hook-creator` | Write and score opening lines for a Reel, email, or ad. |
| 3 | Content Researcher | `content-researcher` | Turn a topic into a sourced brief for a writer. |
| 4 | Copywriter | `copywriter` | Draft a landing page, sales email, or call to action. |
| 5 | Content Writer (Human-Voice Edition) | `content-writer` | Write a newsletter or article in the author’s voice. |
| 6 | Algorithms Researcher | `algorithms-researcher` | Compare algorithms against time and memory constraints. |
| 7 | Media Researcher | `media-researcher` | Trace a story across outlets and verify its original source. |
| 8 | Lead Hunter | `lead-hunter` | Qualify prospective customers against a buyer profile. |
| 9 | Video Editor | `video-editor` | Turn footage and a brief into a cut plan with pacing and captions. |
| 10 | Content Manager | `content-manager` | Plan an editorial calendar and assign owners and review dates. |
| 11 | Social Media Manager | `social-media-manager` | Adapt a campaign for each social channel and plan its rollout. |
| 12 | SEO Writer | `seo-writer` | Write a search-focused article that answers the reader’s question. |
| 13 | SEO Specialist | `seo-specialist` | Audit search visibility and prioritize technical and on-page fixes. |
| 14 | Web Developer | `web-developer` | Build or improve a website from a brief. |
| 15 | General Researcher | `general-researcher` | Investigate a question and summarize the evidence and gaps. |
| 16 | Memes Researcher | `memes-researcher` | Trace a meme’s origin and assess its fit for an audience. |
| 17 | Trends Researcher | `trends-researcher` | Evaluate whether a trend is growing and when to act on it. |
| 18 | Competitive Analysis Researcher | `competitive-analysis-researcher` | Compare competitors’ offers, positioning, and coverage gaps. |
| 19 | Sales Closer | `sales-closer` | Prepare a sales conversation and respond to buyer objections. |
| 20 | Brand Strategist | `brand-strategist` | Define a brand’s audience, positioning, and messaging. |
| 21 | Account Manager | `account-manager` | Turn a client request into a brief and align expectations. |
| 22 | Creative Director | `creative-director` | Develop campaign concepts and choose a creative direction. |
| 23 | Graphic Designer | `graphic-designer` | Translate a brief into a visual layout and design specifications. |
| 24 | Scriptwriter | `scriptwriter` | Write a video or audio script with dialogue and timing. |
| 25 | Content Producer | `content-producer` | Plan a shoot, production schedule, and asset handoffs. |
| 26 | Creative Project Manager | `creative-project-manager` | Coordinate milestones, dependencies, and approvals. |
| 27 | PR and Media Relations Specialist | `pr-and-media-relations-specialist` | Match a story to relevant outlets and prepare a pitch. |
| 28 | Influencer and Partnerships Manager | `influencer-and-partnerships-manager` | Evaluate potential partners and draft a collaboration brief. |
| 29 | Performance Marketer | `performance-marketer` | Plan paid campaign tests, budgets, and success criteria. |
| 30 | Marketing Analyst | `marketing-analyst` | Interpret campaign data and explain what it supports. |
| 31 | Email and CRM Manager | `email-and-crm-manager` | Map customer segments and design an email sequence. |
| 32 | Customer Insights Researcher | `customer-insights-researcher` | Turn customer interviews and feedback into actionable findings. |
| 33 | Conversion Rate Optimization Specialist | `conversion-rate-optimization-specialist` | Identify conversion friction and design a measurable experiment. |
| 34 | Editor and Fact-Checker | `editor-and-fact-checker` | Check claims, sources, and clarity before publication. |

## Role Book Editorial

Ojas Awasthi’s editorial integration brings the research and review methods of Claude Blog and the project-aware workflows of Codex Blog into the Role Book MCP server. Start with one topic, article or export. Choose a focused editor or let all 34 roles review the work and return one deliverable.

> Use Role Book Editorial to write a beginner’s guide to buying coffee beans in India. Use the full team. Put the article first, followed by sources, claims to verify and the team’s findings.

| Tool | What to send | What happens |
| --- | --- | --- |
| `list_blog_workflows` | `{}` | Discover 30 editorial modes and their Role Book owners. |
| `run_blog` | `{"brief":"Review this draft against its sources…","mode":"factcheck","full_team":false}` | The assistant applies the fact-check workflow to the draft and sources you supply. |
| `run_blog` | `{"brief":"Draft a guide for first-time coffee buyers","mode":"write"}` | The seven-stage team review feeds one article with evidence and reasons. |

The 30 modes cover planning, drafting, editing, search, multilingual content, distribution and measurement. Source material, account access and execution tools come from the connected client. For example, supply a Search Console export for decay analysis or connect an authorized analytics tool. The server exposes editorial instructions and validates team handoffs. It does not connect to a CMS or publish an article by itself.

Existing users can refresh the MCP tools in their client to discover the two editorial tools alongside the four original tools. The endpoint stays the same.

**Project credits.** Role Book integration and orchestration by Ojas Awasthi. Editorial methods draw on [Claude Blog by AgriciDaniel](https://github.com/AgriciDaniel/claude-blog) and [Codex Blog](https://github.com/ojassawasthi-art/codex-blog). Pinned source revisions and original notices are in the source package’s `editorial/` directory.

## Quick start

1. Copy the live endpoint below.
2. Add it in ChatGPT or Claude using the steps for your app. Enter **Role Book** as the display name.
3. Start a chat, enable Role Book, and send the sample brief.

~~~text
https://marketing-business-roles-mcp.vercel.app/mcp
~~~

**First brief**

> Use Role Book’s full team to plan a coffee launch for Indian college students on a ₹50,000 budget. Give me one 30-day plan with owners, a budget split, five Reel hooks and success measures. Flag assumptions. Prioritize the first week.

### ChatGPT setup

1. Open **Plugins → + → Add custom MCP server** in an account or workspace that allows custom connections.
2. Select **Server URL** and paste the endpoint above with its final `/mcp`.
3. Set **Authentication** to **No authentication**. Review the trust prompt and choose **Create as a plugin**.
4. Enable Role Book in a chat and ask it to list its tools.

![Illustrated ChatGPT setup showing the URL, authentication choice and discovery test](chatgpt-setup.gif)

[Official ChatGPT setup guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

### Claude setup

1. Open the connector manager from **Customize → Connectors** or the **Plugins** sidebar, depending on your interface.
2. Choose **Add → Custom → Web**, enter the display name and paste the endpoint.
3. Select **No sign in**, leave request headers empty, and save. Enable Role Book under tool access in a chat.
4. If the mobile app does not show the custom connector option, add it on Claude web using the same account.

![Illustrated Claude setup showing a custom web connector and No sign in](claude-setup.gif)

[Official Claude connector guide](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

## How it works

ChatGPT or Claude sends your brief to `run_team`. Each specialist records a finding, its reason, the supporting detail and its basis (your brief, a source, an assumption or professional judgment). From stage two onward, each specialist identifies an earlier role it reviewed and explains what that finding changes. The server checks that peer references point backward and that every role supplies a finding and reason.

**What you receive** is one report. It opens with the deliverable you requested, explains decisions and consequential disagreements, and closes with a compact table of all 34 findings, reasons and evidence. If a role has little bearing on the brief, its row explains why. Your connected assistant performs the reviews and synthesis. The server checks structure and coverage. Source accuracy depends on the evidence the assistant actually retrieved.

**Example handoff.** For a café launch with a fixed budget and no conversion history, Customer Insights might flag repeat demand as an assumption. Performance Marketing can cite that finding to recommend testing a small campaign before scaling. Marketing Analytics can then propose tracking repeat orders. The final report ties the spend decision to those findings and names the evidence needed to revisit it.


![One brief moving through seven review stages to a consolidated launch plan](team-workflow.gif)

| Stage | Participating roles |
| --- | --- |
| Understand the brief | Account Manager, General Researcher, Customer Insights Researcher, Content Researcher |
| Study the market | Competitive Analysis Researcher, Trends Researcher, Media Researcher, Memes Researcher, Algorithms Researcher |
| Set direction | Brand Strategist, Creative Director, Content Manager, Creative Project Manager, HR Operations Expert |
| Develop the message | Hook Creator, Copywriter, Content Writer (Human-Voice Edition), Scriptwriter, SEO Writer |
| Plan production | Graphic Designer, Content Producer, Video Editor, Web Developer, SEO Specialist |
| Reach the audience | Social Media Manager, PR and Media Relations Specialist, Influencer and Partnerships Manager, Lead Hunter, Sales Closer |
| Measure and review | Performance Marketer, Email and CRM Manager, Marketing Analyst, Conversion Rate Optimization Specialist, Editor and Fact-Checker |

The chat client carries the notes between calls. The server receives the brief and notes supplied in those calls. You can run your own instance for briefs that should stay within your infrastructure, subject to your AI client’s data handling. Contacting leads, publishing posts and spending budget each require a separate authorized integration.

### Two other ways to use Role Book

- **One role.** Ask “Use only Lead Hunter. Build a scorecard to qualify the cafés in my supplied list.” The assistant can retrieve that role and its field guide directly.
- **Without MCP.** Download the source ZIP, open `employee-roles-mcp/roles/hook-creator/SKILL.md`, and paste it into your chat with a brief. This gives you one role’s instructions.

[Watch the 15-second example](role-demo.mp4)

## Languages and source files

The application is written in **Python**. The role playbooks are **English-language Markdown** that you can read and edit independently. You can ask your assistant to return the finished plan in English, Hindi or Hinglish.

| File in the extracted package | Purpose |
| --- | --- |
| `server.py`, `workflow.py` | Python MCP tools and seven-stage review logic |
| `roles/<role-id>/SKILL.md`, `references/*.md` | Role instructions, field guides and templates |
| `catalog.json` | Searchable IDs, descriptions and guide filenames |
| `requirements.txt`, `verify.py` | Pinned Python MCP dependency and protocol checks |
| `api/index.py`, `vercel.json` | Serverless entry point and routing for Vercel |
| `Dockerfile` | Container build for the HTTP server |

The GitHub root contains the README, media, MIT license, source ZIP and the Render YAML blueprint. Extract the ZIP before running Python commands.

## Host your own MCP server

1. Click [Deploy on Render](https://render.com/deploy?repo=https://github.com/ojassawasthi-art/Role-Book) and sign in. Fork the GitHub repo first if you want to maintain your own copy. For a fork, choose **New → Blueprint** in Render and select your repository.
2. Review the single web service declared in `render.yaml`. It requests the free plan. Confirm the plan shown in your account and choose **Deploy**. No model API key or database is needed.
3. Wait for **Live**. Copy the HTTPS URL from the Render service dashboard and append `/mcp`. For example, if Render assigns `https://your-service.onrender.com`, the connector URL is `https://your-service.onrender.com/mcp`.
4. Add that URL to your client, enable the tools and ask **“List the available marketing roles and load Lead Hunter.”** A successful connection discovers six tools.

The build extracts the checked-in source archive and installs its pinned MCP dependency. The server binds to all interfaces and reads the port supplied by Render. The public endpoint serves the bundled public guides without sign-in. Use only material intended for public distribution in the deployed archive.

**If deployment stalls:** Check the Render build log for extraction or dependency errors. If discovery times out after the service has been idle, let it wake up and retry. A browser GET on `/mcp` does not test the MCP handshake. Use the client check below for that.

[Render deployment guide](https://render.com/docs/deploy-to-render) · [Render web services](https://render.com/docs/web-services)

## What the tools return

| Tool | Example input | Result |
| --- | --- | --- |
| `run_team` | `{"brief":"Plan a coffee launch"}` | The next review stage. The assistant resubmits accumulated role notes until all 34 are present, then writes one answer. |
| `list_roles` | `{"query":"lead"}` | Matching names, descriptions and role IDs. An empty query lists the catalog. |
| `get_role` | `{"role_id":"lead-hunter"}` | The workflow and available guide filenames. |
| `get_guide` | Role ID and an exact filename from the previous result | A field guide or template the assistant can apply to your brief. |

The server supplies instructions. Research, drafting and analysis take place in the connected assistant. Live browsing, CRM updates and outreach require separate capabilities.

## Run and verify locally

Extract the ZIP and open the `employee-roles-mcp` folder. With Python 3.12 installed:

~~~sh
python -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python verify.py
.venv/bin/python server.py --transport http
~~~

In another terminal in the same folder, run:

~~~sh
.venv/bin/python verify.py http://127.0.0.1:8000/mcp
~~~

To test your hosted service, replace the local URL with your actual HTTPS endpoint. On Windows use `.venv\Scripts\python.exe` in place of `.venv/bin/python`.

### Claude Desktop with a local process

After installing the requirements above, merge the following entry into your Claude Desktop MCP configuration. Replace both paths with absolute paths on your computer, then restart Claude Desktop. On Windows use the virtual environment’s `Scripts/python.exe` path.

~~~json
{"mcpServers":{"role-book":{"command":"/absolute/path/to/.venv/bin/python","args":["/absolute/path/to/server.py"]}}}
~~~

### Docker

From inside the extracted folder:

~~~sh
docker build -t role-book .
docker run --rm -p 127.0.0.1:8000:8000 role-book
~~~

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| “Couldn't discover OAuth settings” | Select **No authentication** in ChatGPT or **No sign in** in Claude. Leave OAuth and header fields empty. |
| No tools discovered | Paste the full HTTPS endpoint, including `/mcp`. A GitHub link opens the source. Test the endpoint with `verify.py` as described above. |
| Only one role answers | Enable the connector and request “Use `run_team` and complete all seven stages.” If tool calls paused, continue in the same chat with the accumulated notes. |
| A prospect list or campaign never appeared in another app | Role Book returns the plan in chat. To execute it, connect the relevant CRM or publishing tool and authorize the action. |

## Contributing and license

Edit a role’s Markdown workflow or reference files inside the extracted project, update the catalog when filenames change, and run the verifier. Rebuild the ZIP with `employee-roles-mcp/` as its top-level folder and omit local environments, caches and Git metadata. Submit the updated archive in a pull request and describe which role or server behavior changed. The Render build reads that archive on deployment.

[MIT license](LICENSE). Each role includes its original license notice.

## Pricing

Role Book is MIT-licensed and the server requires no model API key. Your AI client supplies the model and sets its own plan limits. If you deploy your own instance, review the hosting provider’s plan and usage terms.

## FAQ

**Do I have to call 34 roles myself?** Give the connected assistant one brief and ask it to run the full team. It carries the findings through the stages. If the client pauses, ask it to resume in the same chat.

**Can I see why the team chose a recommendation?** The full-team workflow asks for the decision, material disagreements and a table covering each role’s finding, reason and evidence or assumption.

**Do I need to install Python?** The hosted connector works with its HTTPS URL. Python is used for local development and the verification script.

**Where do I enter an OAuth client ID?** The public server uses unauthenticated access. Choose **No authentication** in ChatGPT or **No sign in** in Claude. The setup GIFs in [Quick start](#quick-start) show both paths.

## Role Book Motion by Ojas Awasthi

> Use Role Book Motion to create a silent 12-second jewellery opener in 9:16. Show the full necklace in the first frame and export an MP4.

On the hosted connector, `run_motion` accepts your brief and lists the available files. Your coding agent uses `get_motion_file` to read the workflow, choose an HTML starter and build the animation in your workspace. With the export dependencies installed, the agent can render the sequence to MP4.

The integration includes seven HTML starters for openers and explainers. Integration by **Ojas Awasthi**. Original skill, starters, artwork and scripts by **Bang Tutorial**. [Bang Motion 1.19.0 and MIT license](https://github.com/bangtutorial/bang-motion/tree/c1aa65e921c970d858705fcb4a53a8294d1a4131)
