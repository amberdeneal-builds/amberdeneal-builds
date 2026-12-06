# Amber DeNeal

**Sr. Manager, Performance Assurance — Verizon Wireline Operations**
Moving into cloud and AI engineering, and building in public while I do it.

Thanks for stopping by. Here's the short version: I learn by doing. Every
certification on my study plan has a real build attached to it, so what's in these
repos is live infrastructure running in a real account with a real bill — not
tutorial exercises. I'm partway through a 45-week, eight-certification program
across AWS and Google Cloud, with two applications going up alongside it.

If you're here from a résumé or a conversation, the Weather AI section below is
probably what you're looking for.

---

## What I'm building

### Weather AI — [`weather-ai-app`](https://github.com/amberdeneal-builds/weather-ai-app) · public

**Try it:** [amberdeneal.dev/weather.html](https://amberdeneal.dev/weather.html) — live
conditions, an AI-written summary, and a badge telling you which cloud produced it.

**The problem.** When an application's core feature depends on a single cloud's AI
service, that's a single point of failure with no way to route around it. Plenty of
architectures diagram a failover. Far fewer have actually watched one work.

**What I built.** A serverless weather API that generates its AI insight from Amazon
Bedrock and quietly fails over to Google Vertex AI when Bedrock isn't available. The
caller gets a normal response either way — and because the response says which
provider answered, you can watch the failover happen instead of taking my word for it.

**How it's put together.** API Gateway → Lambda (Python) → DynamoDB cache, pulling
live conditions from the National Weather Service and the written insight from
Bedrock's Claude Haiku 4.5, with Vertex AI Gemini 2.5 Flash as the backup. The front
end is a private S3 bucket behind CloudFront. All of it defined in Terraform —
including the API Gateway and custom domain, which I brought under management by
importing the real resources rather than recreating them, so there was zero downtime
on a live endpoint.

**What came out of it.**

- **No long-lived credentials exist anywhere in this project.** Not an access key, not
  a service-account key, not a secret in a vault. The Lambda reaches Google Cloud by
  signing an AWS STS request with its own execution role, which GCP verifies against a
  workload identity pool pinned to that one account and role. GitHub Actions reaches
  AWS the same way. Every token in the system expires on its own. It started with a
  key in Secrets Manager; retiring that was the single best change I made.
- **Failover verified in both directions, not assumed.** I deliberately broke the
  Bedrock model ID, confirmed in CloudWatch that Vertex picked up the request and the
  API still returned a complete response, then reverted and confirmed Bedrock resumed.
- **Tested and monitored, not just deployed.** 52 tests at 92% coverage, running on
  every push alongside lint and `terraform validate`. Seven CloudWatch alarms into a
  confirmed inbox — including one on the case where *both* clouds fail, which found a
  real bug: a total AI outage used to return a 502 and log nothing at all.
- **Deploys don't come from my laptop.** Push to `main` and GitHub Actions publishes
  the site and invalidates the CDN, authenticating over OIDC with no stored key.
  Terraform state lives in versioned S3 with locking.
- **Runs for pennies a month.** Measured, not estimated — the whole account's
  uncredited run-rate was about **$4/month**, and most of that was an unrelated test
  instance. Budget alerts on both clouds catch anything that moves.
- **Deployer IAM consolidated from 10 managed policies to 3** after hitting AWS's hard
  per-user cap, with identical effective permissions verified at every step. It's back
  to 6 as the project has grown — each one scoped to the specific resources it needs,
  which is the trade I'd make again.

The repo documents the *decisions*, not just the inventory — why the Lambda left its
VPC once it needed a third-party API, why a cross-Region Bedrock inference profile
needs two IAM statements instead of one, and why DNS ended up on Cloudflare instead
of Route 53. Including the calls that turned out to be wrong.

### The résumé site — [amberdeneal.dev](https://amberdeneal.dev)

Forrest Brazeal's Cloud Resume Challenge, done properly: static site in a private S3
bucket served through CloudFront with Origin Access Control, HTTPS on a real domain,
and a visitor counter running on its own Lambda and its own DynamoDB table — separate
from the weather API on purpose, so a counter outage can't take the API down with it.

### Pacer AI — `pacer-ai-core` · private

*Built from lived experience with chronic pain.*

**The problem.** People managing chronic pain are mostly left to pace by feel, and
feel is least reliable exactly when it matters most. Standard calendars quietly assume
infinite physical elasticity, which turns a full schedule into a genuine hazard rather
than just a busy week.

**What I'm building.** A cross-cloud data and prediction pipeline underneath a pacing
tool. The product design and the clinical logic aren't described here on purpose —
what's worth showing publicly is the engineering, and that's all below.

**How it's put together.** Cross-cloud by design — AWS for ingestion (DynamoDB
Streams → EventBridge Pipes → Lambda), Google Cloud for analytics and ML (Pub/Sub →
BigQuery → Vertex AI), with Workload Identity Federation handling auth between them so
no long-lived credentials ever cross the boundary.

The ingestion path is built and proven end to end: a real write to DynamoDB lands as a
real row in BigQuery. Getting there turned up a good one — BigQuery's native `JSON`
column type isn't supported by the Pub/Sub subscription's schema mode, so every
message was silently rejected and retried forever while each individual health check
looked perfectly fine. Nothing logged it anywhere. There's a dead-letter topic now, so
the next failure of that shape is visible instead of invisible.

Deliberately scoped as a **wellness tool, not a medical device** — which changes the
obligations without removing them. Row- and column-level security, audit logging and
data minimisation are part of the design, not an afterthought.

**Where it stands.** In active development, and staying private. Glad to talk about the
architecture and the engineering decisions; the product itself I'm keeping to myself
for now.

---

## Certifications

**Earned**

- AWS Certified Cloud Practitioner (CLF-C02)
- Google Cloud — Generative AI Leader
- AWS Certified AI Practitioner (AIF-C01)
- Google Cloud Digital Leader

**In progress** — a foundational credential on each cloud already, working toward
seven more:

| Certification | Cloud | Sitting |
|---|---|---|
| Google Cloud Professional Cloud Architect | GCP | Jan 2027 |
| AWS Certified Solutions Architect – Associate (SAA-C03) | AWS | Jan 2027 |
| AWS Certified Developer – Associate (DVA-C02) | AWS | Mar 2027 |
| Google Cloud Professional Data Engineer | GCP | Apr 2027 |
| Google Cloud Professional Machine Learning Engineer | GCP | May 2027 |
| AWS Certified Generative AI Developer – Professional | AWS | Jun 2027 |
| Google Cloud Professional Agentic Architect | GCP | Jul 2027 |

---

## Tech

| | |
|---|---|
| **AWS** | Lambda · API Gateway · DynamoDB · Bedrock · S3 · CloudFront · IAM · KMS · VPC · CloudWatch · SNS · Budgets · Cost Explorer · ACM |
| **Google Cloud** | Vertex AI · Workload Identity Federation · Organization Policies · BigQuery · Pub/Sub · Cloud Billing |
| **Infrastructure as code** | Terraform — remote state, module design, importing live resources |
| **CI/CD** | GitHub Actions · OIDC federation · pytest · ruff |
| **Languages** | Python · SQL · Bash |
| **Also** | Git / GitHub CLI · Cloudflare DNS · REST API design |

---

## How I work

Three habits that shaped everything above, and that I'd bring to a team:

**Debug from real output, never from a guess.** Every fix in these repos traces back
to an actual error message, log line, or CLI response. It's slower for about ten
minutes and much faster after that.

**Verify what you claim.** A failover that has never failed over is a diagram. A
budget alert that emails nobody is worse than no alert, because it feels like
coverage. An alarm nobody receives isn't monitoring.

**Write down the why.** What you did is recoverable from the code. Why you chose it
over the alternative is the expensive part to reconstruct six months later — so
that's what the READMEs explain, including the decisions that turned out wrong.

---

Always glad to talk cloud architecture, multi-cloud tradeoffs, or what it actually
takes to move from managing technical programs to building them. Have a great day!
