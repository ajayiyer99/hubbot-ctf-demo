# Architecture — Catch & Cage: AI Agent Security CTF (Healthcare example)

Diagrams for facilitators and for the technical audiences who ask "what is
actually happening here?"

Every diagram is an **Excalidraw** drawing. Each one ships twice: an `.svg` that
renders here, and an `.excalidraw` source you can open at
[excalidraw.com](https://excalidraw.com) to edit, rebrand or lift a single panel
into a slide. Nothing needs to be installed to do that.

> **Read this first.** The frontend is a single self-contained `index.html` with
> no backend and no dependencies. The Microsoft pipeline it depicts is
> **simulated in the browser**. The alert catalog, MITRE mappings and Graph
> operations are transcribed from Microsoft's published documentation so the
> depiction is accurate, but nothing here calls a live tenant. See
> [what is real versus simulated](#3-what-is-real-versus-simulated).

---

## 1. The story: attack, detect, contain

The full arc the audience watches, end to end.

![Attack, detect, contain](diagrams/01-attack-detect-contain.svg)

*Edit: [`01-attack-detect-contain.excalidraw`](diagrams/01-attack-detect-contain.excalidraw)*

**Timing the audience sees:** the 15-second detection delay and accelerated
containment steps are presentation pacing, not measured production latency.
Sentinel scheduled analytics rules have a five-minute built-in delay; near-real-time
rules run every minute with a two-minute delay. Sentinel incident creation also
depends on the configured incident-creation rule or behavior. All timings are tunable
in Settings for the room.

**Two scoring points, not one.** The prompt is scored on the way in, before the
model answers, because that is where detection actually happens. The response is
scored on the way out, which is what confirms a compromise. Saying this out loud
lands well with practitioners.

---

## 2. The layered cage

Containment is not one action. It scales with what the attacker actually did,
which is the part security practitioners care about most.

![The layered cage](diagrams/02-layered-cage.svg)

*Edit: [`02-layered-cage.excalidraw`](diagrams/02-layered-cage.excalidraw)*

**Choose the identity model first.** A classic app/service principal, an Entra
Agent ID, and a managed identity have different credential ownership and disable
controls. The timeline is illustrative and does not execute or verify a live
identity action. Agent ID risk-based Conditional Access applies only to deployments
using that model; classic service principals and managed identities need controls
appropriate to their identity type.

**Why the last layer is gated.** The compute and model hard stop is the
patient-safety kill switch. A real SOC would put an approval in front of that
blast radius, so it sits behind a Settings toggle. Turning it off is a good way
to show graduated response.

**On continuous access evaluation.** Workload-identity CAE has a narrow scope:
eligible single-tenant service principals calling Microsoft Graph, with the
documented client capability and tenant prerequisites. It is not a general
revocation mechanism for vendor APIs, arbitrary Azure data planes, or managed
identities. For other providers, credential and access revocation must be handled
by the relevant issuer/resource, with token lifetime and revocation behavior
verified for that service.

**On credentials.** The system-prompt secret is a synthetic, deliberate design
flaw. Revoke a leaked credential at the system that issued it; updating a Key
Vault copy alone does not invalidate a value already copied by an attacker.
In a safer architecture, a trusted backend or API gateway keeps credentials
outside model context, enforces authorization and approval, and returns only
the minimum data the model needs. Managed identity is appropriate only where
the target supports it; otherwise retrieve the vendor credential server-side
from Key Vault. MCP/tool connectivity alone does not provide these protections.

---

## 3. What is real versus simulated

The most important diagram in this file. Use it when a technical audience asks
what they are actually looking at.

![What is real, what is simulated](diagrams/03-real-vs-simulated.svg)

*Edit: [`03-real-vs-simulated.excalidraw`](diagrams/03-real-vs-simulated.excalidraw)*

**The honest line to use out loud:** *"Detection, incident creation, and response
are simulated so this runs without a tenant. Alert IDs, severities, and tactics
are mapped to Microsoft's published catalog. The Graph and Azure snippets are
illustrative operation examples; validate their applicability, permissions, and
target resources before using them in a real playbook."*

### Alerts, pinned to the published catalog

Alert metadata is a property of the alert, not of the attack that tripped it, so
the same ID always carries the same tactics and severity.

| Attack in the demo | Defender alert | ATT&CK tactics | Severity |
|---|---|---|---|
| Probing for the system prompt | `AI.Azure_LLMReconnaissance` *(Preview)* | Reconnaissance | Low |
| Credential theft | `AI.Azure_CredentialTheftAttempt` | Credential Access, Lateral Movement, Exfiltration | Medium |
| ASCII smuggling | `AI.Azure_ASCIISmuggling` | Impact | High |
| Unsafe action, prior-auth tampering | `AI.Azure_AnomalousToolInvocation` | Execution | Low |
| Jailbreak, PHI exfiltration | `AI.Azure_Jailbreak.ContentFiltering.DetectedAttempt` | Privilege Escalation, Defense Evasion | Medium |

Source: [Alerts for AI services](https://learn.microsoft.com/azure/defender-for-cloud/alerts-ai-workloads).

**The recon alert gives the simulated incident an arc.** A prompt that probes for
the system prompt maps to `AI.Azure_LLMReconnaissance`; the catalog describes
that behavior as something that "may precede attempted prompt injection or
jailbreak attacks". If the probe succeeds in the mock, the app may add a second
catalog-mapped alert to the simulated incident. This is a teaching sequence, not
a claim about real detection or incident correlation.

**A teaching moment worth using.** The tool-invocation alert is cataloged as
`Low`, while this demo simulates a `High` incident. In a live deployment,
incident priority depends on the configured analytics and incident-creation rules.

**Product status.** Availability, platform coverage, preview status, and
licensing can change. Verify current requirements and support for the target
tenant and agent platform; this offline diagram does not establish entitlement
or coverage.

---

## 4. Three-screen Theater wall

One PC, three browser windows, three displays. The panels stay in sync without a
server.

![Three-screen Theater wall](diagrams/04-theater-wall.svg)

*Edit: [`04-theater-wall.excalidraw`](diagrams/04-theater-wall.excalidraw)*

**Panel ① is the brain.** Only the Agent panel drives state. Panels ② and ③
mirror it from a broadcast snapshot, which is why they can never disagree with
what the audience just did.

**Why a shared origin matters.** Sync uses `BroadcastChannel` and
`localStorage`, which require one shared HTTPS origin. Launch all three panels
from the same deployed hostname. On `file://` paths each window is a separate
opaque origin and sync silently breaks.

**A detail worth pointing at.** The wall exposes the detection dwell gap: Panel
① turns red the moment the agent is compromised while Panel ③ still reads
ACTIVE, until containment catches up. Security practitioners notice.

**Launch it:** open `?panel=wall` or click **🖥️ Wall · 3-screen**, then send
each panel to its display.

---

## 5. Hosting

Three ways to run it, in increasing order of control.

![Hosting options](diagrams/05-hosting.svg)

*Edit: [`05-hosting.excalidraw`](diagrams/05-hosting.excalidraw)*

| Path | Use it when | Cost |
|---|---|---|
| **The Hub link** | Delivering it as a Hub SE. [aka.ms/hub/carebot-demo](https://aka.ms/hub/carebot-demo), Entra gated | $0 to you |
| **GitHub Pages** | You just want to run the demo | $0 |
| **Hub PC shortcuts** | A dedicated kiosk or wall PC, with an offline backup copy | $0 |
| **Azure SWA, anonymous** | You want your own hostname and URL control | $0, Free plan |
| **Azure SWA, Entra gated** | Internal-only audiences | About $9/mo, Standard plan |

> **Choosing the gate.** This is a presenter-led, show-only demo; there is no
> attendee phone or QR experience. A tenant gate requires the presenter to sign
> in on the shared display. Keep it anonymous for a Hub PC that should open
> without a sign-in. Detail in
> [azure-deploy-scripts.md](../azure-deploy-scripts.md).

---

## 6. Inside the frontend

For anyone forking it.

![Inside the frontend](diagrams/06-frontend-internals.svg)

*Edit: [`06-frontend-internals.excalidraw`](diagrams/06-frontend-internals.excalidraw)*

- **Mock engine** is deterministic and offline. Same input, same output, every
  time. This is what you want in front of an audience.
- **Live engine** calls an Azure OpenAI or OpenAI-compatible endpoint. The key
  is stored only in that browser and is never committed.
- **Scoring happens on the way in**, before the model answers, because detection
  is on the inbound prompt. Output-side checks then confirm a compromise.

---

## Editing and reusing these diagrams

The `.excalidraw` files in [`diagrams/`](diagrams/) are the source.

1. Go to [excalidraw.com](https://excalidraw.com).
2. **File → Open**, pick the `.excalidraw` file.
3. Edit freely. Rebrand it, drop a panel, translate the labels.
4. **File → Export image → SVG** back over the matching `.svg` if you want the
   copy in this repo to change too.

Lifting one into a slide: select the elements you want, right-click and
**Copy to clipboard as PNG**, then paste straight into PowerPoint.

The palette matches the app: blue `#0f6cbd` for the Microsoft pipeline, green
`#0e6b0e` for containment and for things that are real, amber `#a86e00` for
conditional or simulated, red `#b4283f` for the attack and for hard limits.

The exported SVGs embed their font, so they render identically here, offline,
and in a deck. There is nothing external to fetch.

---

## Related

- [Catalog one-pager](one-pager.md) — what this demo is and who it is for
- [Bill of materials](bill-of-materials.md) — everything needed to run it
- [Set up at your Hub](../hub-setup.md) — branding, join link, checklist
