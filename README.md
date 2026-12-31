# Carlota Silva

**Technical Support Engineer** · Lisbon, Portugal · English & Portuguese

I debug web apps and build tools for support teams. My background in QA helps me narrow a failure down to one reproducible case. Working directly with customers taught me to start with the decision they need to make.

## [Dispatch](https://github.com/carlota-silva/dispatch-support-triage) · A support desk for AI-assisted stores

One of the sample tickets starts with a merchant who has 83 parcels ready and a pickup in 40 minutes. The label request returned an error. **Is it safe to try again?**

Here’s what I’d tell the merchant while I trace the request.

> Please hold off on buying another label. The carrier may have created one even though you saw an error. I’ll check the batch and update you within 10 minutes, even if I’m still waiting on the carrier.

I built Dispatch with TypeScript, React and Hono to keep the customer’s report, request ID, logs and reply together. Resolving a ticket also creates a platform follow-up. For this case, I’d propose checking for an existing label before the agent recommends a retry.

| Explore the project | What to look for |
| --- | --- |
| [Debugging notes](https://github.com/carlota-silva/dispatch-support-triage/blob/main/DEBUGGING.md) | How I use the browser’s Network panel to isolate a React filter bug. |
| [Triage automation](https://github.com/carlota-silva/dispatch-support-triage/blob/main/server/triage.ts) | How a dry run previews routing decisions and protects existing escalations. |
| [Vitest tests](https://github.com/carlota-silva/dispatch-support-triage/tree/main/tests) | How I check that a retry creates only one follow-up and a private note leaves the response clock running. |

## Support writing

[Public incident update](https://github.com/carlota-silva/dispatch-support-triage/blob/main/SAMPLES/status-update.md) · [Engineering handoff](https://github.com/carlota-silva/dispatch-support-triage/blob/main/SAMPLES/repro-template.md) · [Customer troubleshooting guide](https://github.com/carlota-silva/dispatch-support-triage/blob/main/SAMPLES/kb-article.md)
