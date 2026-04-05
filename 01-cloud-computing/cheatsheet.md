# Episode 01: Cloud Computing — Cheatsheet

## One-Page Summary

Cloud computing is renting compute, storage, and networking from a provider instead of owning physical hardware. The shared responsibility model defines who manages what: the provider handles physical infrastructure, while you handle data, identities, and access. Cloud comes in three deployment models (public, private, hybrid) and uses consumption-based pricing where you pay only for what you use. Serverless is the extreme end of this model, where code runs only on demand and costs nothing when idle.

## Key Facts

- **Cloud computing** = delivering IT resources over the internet on a pay-as-you-go basis
- **Shared responsibility** splits duties: provider owns physical layer, you own data and access
- The more managed the service, the less you maintain but the less control you have
- **Public cloud**: multi-tenant, fast provisioning, no upfront hardware cost
- **Private cloud**: single-tenant, full control, higher cost and responsibility
- **Hybrid cloud**: combines both, most flexible but most complex
- **CapEx** = buy upfront, depreciate over years (traditional IT)
- **OpEx** = pay monthly for actual consumption (cloud model)
- **Serverless** = no infrastructure to manage, scale to zero, pay per execution
- Azure Functions has a 5-minute default execution limit on Consumption plan
- Leaving unused resources running still costs money — cloud savings require management

## Cloud Deployment Models — Decision Framework

| Model | Choose When... | Trade-off |
|-------|---------------|-----------|
| **Public Cloud** | You need speed, scale, and low upfront cost | You trust a third party and accept their rules/regions |
| **Private Cloud** | Compliance or full control is required | You take on more responsibility and cost |
| **Hybrid Cloud** | You need both public and private | Most complex to manage (networking, identity, security) |
| **Serverless** | Short, event-driven tasks with unpredictable traffic | You give up control over the runtime; not for long-running processes |

## Pricing Model Comparison

| Aspect | Traditional IT (CapEx) | Cloud (OpEx) |
|--------|----------------------|--------------|
| Upfront cost | High (buy servers) | None |
| Ongoing cost | Fixed (depreciation) | Variable (usage-based) |
| Scaling | Buy more hardware | Provision in minutes |
| Idle cost | Full cost regardless | Pay only for usage |
| Risk | Over-provisioning | Forgetting to deallocate |

## Shared Responsibility — What Shifts

| Layer | On-Premises | IaaS | PaaS | SaaS |
|-------|-------------|------|------|------|
| Physical infrastructure | You | Provider | Provider | Provider |
| Network controls | You | Provider | Provider | Provider |
| Operating system | You | You | Provider | Provider |
| Application | You | You | You | Provider |
| Data & identity | You | You | You | You |
