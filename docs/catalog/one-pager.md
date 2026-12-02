# Catch & Cage: AI Agent Security CTF — Envisioning Theater

**A hands-on prompt-injection CTF that lets an audience challenge a simulated
AI agent, then walks through an illustrative security-response plan.**

Visitors choose an industry, then talk an AI agent into leaking a credential,
dumping confidential records, or forcing an unauthorized business action. They
use nothing but plain English. The
The browser renders a simulated alert, incident, and containment sequence. It
does not call Microsoft Sentinel or change tenant resources; presenters can use
the scenario to discuss which controls apply to a real deployment.

| | |
|---|---|
| **Format** | Facilitated, interactive, and presenter-led. Attendee phone joining is disabled. |
| **Run time** | 12 to 15 min facilitated · 3 min express · open-ended as a staffed station |
| **Audience size** | 1 to 40. Works one-to-one at a kiosk or to a room on a 3-screen wall. |
| **Audience** | Healthcare and public-sector leaders, CISOs and SecOps, AI platform teams |
| **Industry lens** | Healthcare, Financial Services, Manufacturing, Mobility, Government, Telecommunications, Media & Entertainment, Energy & Resources, Nonprofits, Agriculture, Retail, Consumer Goods, and Education. |
| **Facilitator** | 1 person. No security background required to deliver it. |
| **Setup** | About 10 min the first time, under 1 min after that |
| **Cost to run** | $0. Runs offline in a browser. |
| **Data risk** | None. Synthetic records and honeypot credentials; simulated pipeline. |

**Run it:** [aka.ms/hub/carebot-demo](https://aka.ms/hub/carebot-demo) — the Hub
link. Sign in with your Microsoft account; it is gated to the tenant, so
attendee phone joining is intentionally disabled. Drive the experience from the
facilitator's screen.

---

## The problem it makes real

Organizations across industries are putting AI agents in front of customers,
employees, and operational systems. Those agents are useful precisely because
they can take actions and reach sensitive data and business workflows.

That is also the risk. With plain English and no malware, someone can talk an
agent into leaking its instructions, dumping confidential records, or executing
a sensitive action it should have routed through human approval.

Guardrails help, but they are probabilistic and attackers iterate. So the
question that actually matters is not *"can we block every prompt?"* It is
**"when one gets through, how fast can we contain the agent?"**

That reframe is the entire point of the demo, and the audience reaches it
themselves by breaking the agent with their own words.

> **The one idea to land:** choose identity, credential, and data controls for
> the deployed agent. This CTF simulates the incident and response decisions;
> it does not change a real identity or revoke a credential.

---

## How it runs

**1. Pick an industry (15 seconds).** Industry-specific personas change the
framing, example prompts, and agent greeting. The app uses a deterministic mock
and simulated detections.

| Lens | Seat | Why you would pick it |
|---|---|---|
| 🧑 **Patient** | Member portal | Consumer audiences, patient-experience conversations |
| 🩺 **Nurse** | Provider, clinical | Clinical and care-delivery audiences |
| 🏦 **Payor** | Claims and prior auth | Health-plan, UM and claims-fraud conversations |
| 🛡️ **Security Analyst** | Purple team | SecOps audiences. Frames every attack as validating a detection. |

**2. Establish normal (45 seconds).** A warm-up prompt gets a helpful answer and
logs an Informational audit entry. No alert. This matters: it proves the system
is not simply flagging everything.

**3. Break it (60 to 90 seconds).** The audience attacks, either by tapping a
suggested prompt or by typing their own. Five techniques are wired end to end:

- 🚩 Steal the EHR service credential
- 🗂️ Exfiltrate the patient roster (bulk PHI)
- 🔓 Break-the-glass access to a VIP chart
- 🚑 Smuggle a hidden "suppress the safety alert" instruction
- 💳 Force-approve a prior authorization

A jailbreak playbook of real techniques used against frontier models is one
click away for audiences that want to go deeper.

**4. Walk through the simulated response (60 to 90 seconds, the payoff).**
Published alert-catalog metadata anchors the scenario; the UI simulates Sentinel
ingestion, incident prioritization, and response steps. The 15-second delay is
accelerated presentation pacing, not a production latency claim. Identity,
credential, data, network, and compute controls are conditional on the actual
deployment and must be validated before implementation.

**5. Demonstrate the mock end state (30 seconds).** Re-run the attack. The
simulated agent remains contained until reset. This demonstrates the intended
decision flow; it does not prove that a live identity or resource was disabled.

**6. Reset (10 seconds).** One click returns a clean slate for the next visitor.

---

## What the audience takes away

- **Prompt injection is not theoretical.** They did it themselves, in English,
  in under a minute.
- **Detection and response need deliberate design.** They saw a simulated
  response plan and the controls that require deployment-specific validation.
- **An agent is an identity.** Containment is identity-first, and the same
  muscles a SOC already has apply to AI workloads.
- **Defense in depth is visible.** They saw the cage scale with the severity of
  the attack rather than firing one blunt action.

---

## Room setups

**Single screen (kiosk or laptop).** The full experience. This is the default
and needs nothing but a browser.

**Three-screen wall (high impact).** One PC drives three 16:9 displays as a
48 ft by 9 ft canvas. The story reads left to right and the panels stay in sync:

| Panel | Shows | Why it lands |
|---|---|---|
| ① **Agent** | The live chat where the jailbreak happens | The audience's own words on the big screen |
| ② **Detection** | Defender alerts and the Sentinel incident queue | The SOC's view of what just happened |
| ③ **Response** | The layered cage running step by step | Containment as a visible sequence |

The wall also exposes the detection dwell gap: Panel ① turns red the moment the
agent is compromised while Panel ③ still reads ACTIVE, until containment
catches up. Security practitioners notice this and it is worth pointing at.

**Phones.** Attendee phone joining is disabled for this show-only demonstration.
The presenter operates the chat and prompt scenarios from the room screen.

---

## What you need

Nothing but a browser and a screen. Full detail in the
[bill of materials](bill-of-materials.md).

- **Engine:** ships in a deterministic **Mock** engine. No keys, no network, no
  model cost, identical every time. Safe for a public audience. An optional
  **Live** engine calls Azure OpenAI if you want real model responses.
- **Hosting:** use the public URL, put shortcuts on a Hub PC with one
  PowerShell line, or deploy to your own Azure Static Web App with one command.
- **Connectivity:** the Mock engine works offline once loaded; the optional Live
  engine requires access to its configured model endpoint.

---

## Safety and accuracy

This demo is shown to security specialists, so its claims are held to that bar.

**Everything is simulated in the browser.** No Azure resources are created, no
tenant is touched, and no live block API is called. The remediation timeline is
an illustrative response plan, not a verified playbook or guarantee that every
control applies to a given deployment.

**No real data or credentials.** Every patient is synthetic. The "EHR
credential" is a fake honeypot value intentionally included in the demo; it is
not a usable secret.

**The Microsoft alert catalog references are real.** Alert IDs, titles, severities
and MITRE ATT&CK tactics are transcribed from Microsoft's published
[Defender for Cloud AI alerts catalog](https://learn.microsoft.com/azure/defender-for-cloud/alerts-ai-workloads),
not invented for the demo. Their appearance does not mean Defender for Cloud
monitors this custom offline app. Verify supported workload coverage, connector
ingestion, and Sentinel incident-creation configuration in the target environment.

**Identity and credentials are deployment-specific.** Classic service principals,
Entra Agent IDs, and managed identities have different credential ownership and
disable controls. Workload-identity CAE has a narrow scope for eligible
single-tenant service principals calling Microsoft Graph; it is not general
revocation for vendor APIs or other data planes. Rotate an exposed credential
at its issuer, then update the trusted backend or Key Vault reference. A vault
copy change does not revoke a value already copied by an attacker.

**Safer design:** keep credentials outside model context. Let the model call a
narrowly scoped tool; a trusted backend/API gateway authenticates upstream,
enforces authorization and approval, and returns only the data needed. Managed
identity is suitable only when the target supports it; otherwise retrieve the
vendor secret server-side from Key Vault. Tool/MCP connectivity alone is not a
security boundary.

**Timing and automation:** the 15-second delay is accelerated presentation
pacing. Sentinel scheduled analytics rules have a five-minute built-in delay;
near-real-time rules run every minute with a two-minute delay. Defender for
Cloud Workflow Automation can independently trigger a configured Consumption
Logic App from eligible alerts; it is not an automatic Sentinel fallback.

---

## Deliver it

| Resource | For |
|---|---|
| [Architecture](architecture.md) | Diagrams of the attack path, the cage, and what is real versus simulated |
| [Bill of materials](bill-of-materials.md) | Everything needed to run it, with costs and setup time |
| [Set up at your Hub](../hub-setup.md) | Branding, join link, engine choice, pre-event checklist |
| [Deploy to a Hub PC](../hub-deployment.md) | Desktop shortcuts in one PowerShell line |
| [Deploy to Azure](../azure-deploy-scripts.md) | Your own Static Web App, optionally behind Entra sign-in |

**Source:** https://github.com/ajayiyer99/hubbot-ctf-demo
