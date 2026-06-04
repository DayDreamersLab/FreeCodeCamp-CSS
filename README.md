Impl. Details
This line already uses each link’s href:
jsx
href={link.href}
So the important part is adding real URLs into:
src/data/roleData.js
1. Change The Helper
Currently, every link is forced to "#".
Change this:
js
href: amidsPlaceholderHref,
to this:
js
href: item.href ?? amidsPlaceholderHref,
So the full helper becomes:
js
function createNavigationLinks(items) { return items.map((item, index) => ({ ...item, id: item.id ?? toId(item.label), href: item.href ?? amidsPlaceholderHref, priority: item.priority ?? (index === 0 ? "primary" : "secondary"), keywords: item.keywords ?? [], })); }
2. Add URLs To Each Link
For example, change this:
js
{ label: "Runway wind component", description: "Link to the AMIDS page that calculates crosswind and tailwind by runway.", }
to this:
js
{ id: "pilot_wind_runway_component", label: "Runway wind component", description: "Link to the AMIDS page that calculates crosswind and tailwind by runway.", href: "https://internal-amids.example/runway-wind-component", }
For confidential AMIDS, replace that example URL only on the workplace computer.
3. Optional: Open Links In A New Tab
In DetailPanel.jsx, change the link to:
jsx
<a className={`briefing-link ${link.priority} ${isRecommended ? "is-recommended" : ""}`} href={link.href} target="_blank" rel="noreferrer" aria-label={`${link.label} for ${roleTitle}`} >
That way clicking a navigation card opens the AMIDS page without losing the prototype screen.
Recommended Structure
Role buttons should not go directly to AMIDS links. They should select the role.
Category buttons should not go directly to AMIDS links either, because one category can contain multiple destinations.
The final navigation cards should be the actual links:
txt
Pilot → Wind → Runway wind component → opens AMIDS link
So the exact thing to add is:
js
href: "REAL_INTERNAL_AMIDS_URL_HERE"
inside each link object in roleData.js.
Ollama API impl.
txt
React UI ↓ local backend endpoint ↓ Ollama running locally ↓ structured JSON response ↓ React highlights category / links
Do not call Ollama directly from the browser in the final AMIDS-style version. Use a backend layer so you can enforce rules, validate output, and avoid exposing internal data structures unnecessarily.
1. Install And Test Ollama
Install Ollama on the local workplace machine.
Then pull a model, for example:
bash
ollama pull gemma3
Test it:
bash
curl http://localhost:11434/api/chat -d '{ "model": "gemma3", "messages": [ { "role": "user", "content": "Hello" } ], "stream": false }'
If that works, your local AI runtime is ready.
2. Add A Local Backend
Your React app should call something like:
txt
POST /api/amids-assistant
That backend then calls Ollama.
Example Node/Express backend:
js
import express from "express"; const app = express(); app.use(express.json()); const OLLAMA_URL = "http://localhost:11434/api/chat"; const MODEL = "gemma3"; app.post("/api/amids-assistant", async (req, res) => { const { query, roleKey, role, categoryLabels, preferences, expertRules } = req.body; const schema = { type: "object", properties: { mode: { type: "string" }, roleKey: { type: "string" }, categoryKey: { type: ["string", "null"] }, recommendedLinkIds: { type: "array", items: { type: "string" }, }, explanation: { type: "string" }, appliedRules: { type: "array", items: { type: "string" }, }, }, required: [ "mode", "roleKey", "categoryKey", "recommendedLinkIds", "explanation", "appliedRules", ], }; const response = await fetch(OLLAMA_URL, { method: "POST", headers: { "Content-Type": "application/json", }, body: JSON.stringify({ model: MODEL, stream: false, options: { temperature: 0, }, format: schema, messages: [ { role: "system", content: ` You are an AMIDS navigation assistant. You do not make aviation decisions. You only recommend approved navigation links from the provided options. Use safety rules first, expert rules second, personalization third. Return JSON only. `, }, { role: "user", content: JSON.stringify({ query, roleKey, role, categoryLabels, preferences, expertRules, }), }, ], }), }); const data = await response.json(); const parsed = JSON.parse(data.message.content); res.json({ ...parsed, mode: "ollama-local", }); }); app.listen(3001, () => { console.log("AMIDS assistant backend running on http://localhost:3001"); });
3. Change Your Existing askAssistant()
In your current file:
src/se
rvices/assistantEngine.js
Replace the local fallback return with:
js
export async function askAssistant(payload) { const response = await fetch("http://localhost:3001/api/amids-assistant", { method: "POST", headers: { "Content-Type": "application/json", }, body: JSON.stringify(payload), }); if (!response.ok) { throw new Error("Assistant API request failed"); } return response.json(); }
Then your existing UI can stay almost the same.
The flow becomes:
txt
User types: "Give me runway wind data" ↓ React sends query + role data + rules to backend ↓ Backend sends structured prompt to Ollama ↓ Ollama returns JSON ↓ React opens category and highlights recommended links
4. Add A Second Endpoint For Rule Creation
Your separate Rules & Preferences panel should call a different backend route:
txt
POST /api/rule-parser
This converts natural language into a structured rule.
Example:
js
app.post("/api/rule-parser", async (req, res) => { const { ruleText, roleKey, availableLinks } = req.body; const schema = { type: "object", properties: { name: { type: "string" }, trigger: { type: "string" }, instruction: { type: "string" }, scope: { type: "string" }, linkIds: { type: "array", items: { type: "string" }, }, safetyConcern: { type: "boolean" }, needsReview: { type: "boolean" }, }, required: [ "name", "trigger", "instruction", "scope", "linkIds", "safetyConcern", "needsReview", ], }; const response = await fetch(OLLAMA_URL, { method: "POST", headers: { "Content-Type": "application/json", }, body: JSON.stringify({ model: MODEL, stream: false, options: { temperature: 0, }, format: schema, messages: [ { role: "system", content: ` You convert user instructions into structured assistant rules. Do not approve unsafe rules. If a rule could hide mandatory safety information, set safetyConcern to true. Return JSON only. `, }, { role: "user", content: JSON.stringify({ roleKey, ruleText, availableLinks, }), }, ], }), }); const data = await response.json(); res.json(JSON.parse(data.message.content)); });
Example input:
txt
When I ask for runway wind data, prioritize wind shear information.
Example output:
json
{ "name": "Runway wind means wind shear first", "trigger": "runway wind data", "instruction": "Prioritize wind shear information related to runway operations.", "scope": "pilot", "linkIds": ["wind-shear-and-gust-alerts"], "safetyConcern": false, "needsReview": true }
Then your UI shows:
txt
Draft rule awaiting approval [Save rule] [Cancel]
5. Keep A Local Fallback
For robustness, keep your current local rule engine as fallback.
txt
If Ollama unavailable: use local keyword/rule search
That makes the prototype demo safer.
6. Security Notes For AMIDS
For a confidential environment:
txt
Good: React → internal backend → local Ollama
Avoid:
txt
React → public AI API React → external server React exposing all confidential links in frontend bundle
Ideally, the backend should hold:
real AMIDS links
user profile
access permissions
expert rules
audit logs
feedback records
The React UI should receive only what the user is allowed to see.
7. What You Need To Build
Minimum version:
txt
1. Install Ollama 2. Pull model 3. Add local backend 4. Add /api/amids-assistant 5. Replace askAssistant() 6. Add /api/rule-parser 7. Validate returned JSON 8. Keep local fallback
That gives you a secure local AI prototype with:
txt
information assistant + rule manager + personalization + structured responses + no external AI dependency

