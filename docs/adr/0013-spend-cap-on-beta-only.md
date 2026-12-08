# 0013 · A programmatic spend cap on beta, alerts only on production

- **Status:** accepted
- **Context:** Google offers no native limit that blocks spend, and the pay-as-you-go projects bill whatever exceeds the free quota.
- **Decision:** on the beta project, a budget publishes to Pub/Sub and a function turns billing off when spend passes it. Production keeps budget alerts and no cap.
- **Alternatives considered:** the same cap on production, rejected because turning billing off would take users down.
- **Consequences:** a runaway beta stops itself. Production still depends on someone reading the alert. Budget notifications are not immediate, so some spend can happen before the cap acts.
