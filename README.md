# Marketing & Business Roles MCP

Give ChatGPT or Claude **one business brief**. The assistant uses the hosted MCP to review it through **34 specialist roles in seven stages**, then returns **one consolidated deliverable**. The catalog also includes 49 detailed field guides.

**Live MCP endpoint** — copy this URL into your assistant’s custom connector settings:

~~~text
https://marketing-business-roles-mcp.vercel.app/mcp
~~~

![Animated overview of one coffee-launch brief passing through 34 roles to produce one launch plan](role-preview.gif)

[Watch or download the silent video](role-demo.mp4) · [Download all role guides and server code](Marketing-Business-Roles-MCP.zip) · [Deploy on Render](https://render.com/deploy?repo=https://github.com/ojassawasthi-art/marketing-business-roles-mcp)

## Try it with one brief

> I’m launching a coffee brand for Indian college students. My first-month budget is ₹50,000. Run the full team and return one launch plan with positioning, five Reel hooks, a budget split, owners and a measurement plan. Label assumptions.

The default tool is `run_team`. Your assistant passes the same brief through **discovery → market research → strategy → messaging → production → distribution → measurement and editorial review**. Each role records a contribution or explains why it has little bearing on the brief. The assistant carries those notes forward, resolves conflicting advice and gives you one answer. Tool progress may be visible in the client.

This is a client-driven workflow. Keep the conversation active and enable tool calls. If the client pauses at a tool limit, ask it to resume the existing workflow. The server validates role coverage and stage order. Judgment and writing come from your assistant. Publishing campaigns, contacting prospects or spending money requires separately connected tools and permission.

For a single specialist, ask for that role by name. For a manual example, unzip the package and paste `roles/hook-creator/SKILL.md` from the extracted project into your chat.

## Host your own MCP server

1. Click [Deploy on Render](https://render.com/deploy?repo=https://github.com/ojassawasthi-art/marketing-business-roles-mcp) and sign in. Fork the GitHub repo first if you want to maintain your own copy. For a fork, choose **New → Blueprint** in Render and select your repository.
2. Review the single web service declared in `render.yaml`. It requests the free plan. Confirm the plan shown in your account and choose **Deploy**. No model API key or database is needed.
3. Wait for **Live**. Copy the HTTPS URL from the Render service dashboard and append `/mcp`. For example, if Render assigns `https://your-service.onrender.com`, the connector URL is `https://your-service.onrender.com/mcp`.
4. Add that URL to your client, enable the tools and ask **“List the available marketing roles and load Lead Hunter.”** A successful connection discovers four tools.

The build extracts the checked-in source archive and installs its pinned MCP dependency. The server binds to all interfaces and reads the port supplied by Render. The public endpoint serves the bundled public guides without sign-in. Keep customer briefs in your chat and keep private documents out of the deployed archive.

**If deployment stalls:** Check the Render build log for extraction or dependency errors. If discovery times out after the service has been idle, let it wake up and retry. A browser GET on `/mcp` does not test the MCP handshake. Use the client check below for that.

[Render deployment guide](https://render.com/docs/deploy-to-render) · [Render web services](https://render.com/docs/web-services)

## Connect your assistant

| Client | Setup |
| --- | --- |
| ChatGPT | Where enabled for your account, open **Plugins → + → Add custom MCP server**. Enter the HTTPS endpoint, choose the unauthenticated option for this public catalog, review the permissions and create the plugin. |
| Claude | Open **Customize → Connectors → Add → Custom → Web**. Enter the same endpoint and select **No sign in** for this catalog. |
| Claude Desktop, local | Follow the local configuration in the source package README. This uses stdio and runs on your computer. |

[ChatGPT setup](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [Claude setup](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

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

## Browse the roles

| Roles 1–17 | Roles 18–34 |
| --- | --- |
| HR Operations Expert | Competitive Analysis Researcher |
| Hook Creator | Sales Closer |
| Content Researcher | Brand Strategist |
| Copywriter | Account Manager |
| Content Writer (Human-Voice Edition) | Creative Director |
| Algorithms Researcher | Graphic Designer |
| Media Researcher | Scriptwriter |
| Lead Hunter | Content Producer |
| Video Editor | Creative Project Manager |
| Content Manager | PR and Media Relations Specialist |
| Social Media Manager | Influencer and Partnerships Manager |
| SEO Writer | Performance Marketer |
| SEO Specialist | Marketing Analyst |
| Web Developer | Email and CRM Manager |
| General Researcher | Customer Insights Researcher |
| Memes Researcher | Conversion Rate Optimization Specialist |
| Trends Researcher | Editor and Fact-Checker |

## Contributing and license

Edit a role’s Markdown workflow or reference files inside the extracted project, update the catalog when filenames change, and run the verifier. Rebuild the ZIP with `employee-roles-mcp/` as its top-level folder and omit local environments, caches and Git metadata. Submit the updated archive in a pull request and describe which role or server behavior changed. The Render build reads that archive on deployment.

[MIT license](LICENSE). Each role includes its original license notice.
