# Marketing & Business Roles MCP
 
**Download the full source** — [Marketing-Business-Roles-MCP.zip](Marketing-Business-Roles-MCP.zip). Extract the archive and open the employee-roles-mcp folder before running the commands below.

Give an AI assistant 34 specialist playbooks through one read-only Model Context Protocol server. Choose a role, load its workflow, and ask the assistant to apply it to a brief. Includes 49 supporting guides and templates, from qualifying a lead to reviewing campaign results.

## Try a business workflow

- **Prospecting:** “Use Lead Hunter to qualify my supplied list of local retailers for launch photography. Return evidence of fit and a public business contact route.”
- **Campaign planning:** “Use Brand Strategist to position this offer, then ask Creative Director for three campaign concepts within my budget.”
- **Content operations:** “Use Content Researcher to check these sources, Content Writer to draft the article, and Editor and Fact-Checker to review the claims.”
- **Measurement:** “Use Marketing Analyst to compare the two cohorts in my pasted data. Point out what the comparison can and cannot establish.”

The server returns instructions and references. The connected assistant performs the work using its own capabilities. No model API key is required by the server. CRM access, publishing, browsing, outreach, and other integrations are separate client capabilities.

## Start locally

Install Python 3.12, extract or clone the project, and open its folder.

~~~sh
python -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python verify.py
~~~

On Windows use .venv/Scripts/python.exe in place of .venv/bin/python. The verification command starts a local stdio client, checks discovery, reads all roles and guides, and checks rejection of an unknown guide.

### Claude Desktop (local, no hosting)

Merge this entry into the MCP servers section of your Claude Desktop configuration. Replace both paths with absolute paths on your machine (including the .exe on Windows), restart the app, and enable the tools.

~~~json
{"mcpServers":{"marketing-business-roles":{"command":"/absolute/path/to/.venv/bin/python","args":["/absolute/path/to/server.py"]}}}
~~~

### ChatGPT or Claude with a remote connector

Start Streamable HTTP with `.venv/bin/python server.py --transport http`. The default endpoint for local testing is http://127.0.0.1:8000/mcp. From another terminal, run `.venv/bin/python verify.py http://127.0.0.1:8000/mcp`. Alternatively build the included Dockerfile and map port 8000. The container binds to all interfaces; for a local-only Docker run use `docker run --rm -p 127.0.0.1:8000:8000 IMAGE`.

For cloud clients, use a reachable HTTPS /mcp endpoint or a supported tunnel. A GitHub repository URL and a ZIP are source distributions, not connector URLs. The default server only exposes public role materials and has no login. To serve private material, configure access control before exposing the endpoint.

- ChatGPT: where your plan and workspace permit custom servers, open Plugins, select Add custom MCP server and enter the HTTPS endpoint. See [OpenAI's connection guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).
- Claude: open Customize → Connectors → Add custom connector and enter the same endpoint. See [Anthropic's remote connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Tool interface

| Tool | Input | Returns |
|---|---|---|
| list_roles | Optional query | Role IDs, titles and descriptions |
| get_role | Exact role ID | Core workflow and available guide filenames |
| get_guide | Role ID and listed filename | Specific field guide or template |

## Role directory

1. [HR Operations Expert](roles/hr-operations-expert/SKILL.md)
2. [Hook Creator](roles/hook-creator/SKILL.md)
3. [Content Researcher](roles/content-researcher/SKILL.md)
4. [Copywriter](roles/copywriter/SKILL.md)
5. [Content Writer (Human-Voice Edition)](roles/content-writer/SKILL.md)
6. [Algorithms Researcher](roles/algorithms-researcher/SKILL.md)
7. [Media Researcher](roles/media-researcher/SKILL.md)
8. [Lead Hunter](roles/lead-hunter/SKILL.md)
9. [Video Editor](roles/video-editor/SKILL.md)
10. [Content Manager](roles/content-manager/SKILL.md)
11. [Social Media Manager](roles/social-media-manager/SKILL.md)
12. [SEO Writer](roles/seo-writer/SKILL.md)
13. [SEO Specialist](roles/seo-specialist/SKILL.md)
14. [Web Developer](roles/web-developer/SKILL.md)
15. [General Researcher](roles/general-researcher/SKILL.md)
16. [Memes Researcher](roles/memes-researcher/SKILL.md)
17. [Trends Researcher](roles/trends-researcher/SKILL.md)
18. [Competitive Analysis Researcher](roles/competitive-analysis-researcher/SKILL.md)
19. [Sales Closer](roles/sales-closer/SKILL.md)
20. [Brand Strategist](roles/brand-strategist/SKILL.md)
21. [Account Manager](roles/account-manager/SKILL.md)
22. [Creative Director](roles/creative-director/SKILL.md)
23. [Graphic Designer](roles/graphic-designer/SKILL.md)
24. [Scriptwriter](roles/scriptwriter/SKILL.md)
25. [Content Producer](roles/content-producer/SKILL.md)
26. [Creative Project Manager](roles/creative-project-manager/SKILL.md)
27. [PR and Media Relations Specialist](roles/pr-and-media-relations-specialist/SKILL.md)
28. [Influencer and Partnerships Manager](roles/influencer-and-partnerships-manager/SKILL.md)
29. [Performance Marketer](roles/performance-marketer/SKILL.md)
30. [Marketing Analyst](roles/marketing-analyst/SKILL.md)
31. [Email and CRM Manager](roles/email-and-crm-manager/SKILL.md)
32. [Customer Insights Researcher](roles/customer-insights-researcher/SKILL.md)
33. [Conversion Rate Optimization Specialist](roles/conversion-rate-optimization-specialist/SKILL.md)
34. [Editor and Fact-Checker](roles/editor-and-fact-checker/SKILL.md)

## Contributing

For changes to a role, edit its SKILL.md or references and keep catalog.json in sync. For a new role include its license and update the catalog and role count in verify.py. Run both transport checks before opening a pull request. Use fictional examples or material you have permission to share.

## License

MIT. Each role retains its original copyright notice in its own LICENSE file.
