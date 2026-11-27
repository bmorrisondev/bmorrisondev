## Hi, I'm Brian Morrison II

I'm a self-taught software engineer in Illinois. I've spent 15+ years working across infrastructure, backend, full-stack engineering, and developer education.

Right now I'm a **Senior Software Engineer at Homerun Presales**, working in Go and Vue.js on a small team that ships software to 50+ tenants. Most of my focus there has been release practices, testing, CI, and observability, including a Datadog rollout.

Before that I spent a few years helping developers adopt products as a Developer Educator at **PlanetScale** (2022–2024) and **Clerk** (2024–2026). That work was mostly sample apps, SDK examples, and guides.

These days I'm most interested in product engineering and applied AI, and in working directly with the people who use the software.

### Coalesce Fitness

**[coalescefitness.com](https://coalescefitness.com)** · currently in TestFlight beta

Coalesce is my main project. It's for people who do a mix of training, like lifting, running, climbing, and classes, and it plans all of it as one week with one shared recovery budget. Nutrition targets move with the training.

<p align="center">
  <a href="https://coalescefitness.com"><img src="assets/coalesce/plan.jpg" width="31%" alt="Coalesce weekly plan screen: a timeline of mobility, running, and stretching sessions across the week" /></a>
  <a href="https://coalescefitness.com"><img src="assets/coalesce/workout.jpg" width="31%" alt="Coalesce active workout screen: logging sets and reps with a rest timer" /></a>
  <a href="https://coalescefitness.com"><img src="assets/coalesce/nutrition.jpg" width="31%" alt="Coalesce nutrition screen: daily calorie and macro targets with a note explaining them" /></a>
</p>

- **Stack:** native iPhone and Apple Watch apps with widgets in Swift/SwiftUI, a Convex backend, Clerk for auth, and the Claude API behind the generative features.
- **Training model:** each discipline gets an AI-generated profile of which body systems it loads and what's still fatigued the next day. The weekly planner uses that profile to avoid stacking load on the same system, and it calls out goals that compete for recovery.
- **Weekly rollover:** next week is built from what actually happened, using logged sessions, RPE, notes, and HealthKit data like sleep, HRV, and resting heart rate.
- **Nutrition:** daily calorie and macro targets are sized to that day's sessions and come with a plain-language reason. Food logging covers USDA search, barcode scanning, nutrition-label photos, and free-text estimates.
- **AI changes:** the AI proposes changes and you review them before anything applies. The same operations are exposed to outside agents through an MCP server and to Shortcuts/Siri through App Intents. Both run through one shared backend contract, so they get the same auth and validation checks.

```mermaid
flowchart LR
  app["iPhone + Apple Watch<br/>SwiftUI"]
  hk["HealthKit"]
  shortcuts["Shortcuts / Siri"]
  agents["External AI agents"]
  contract["Shared operation contract<br/>auth · validation · review"]
  convex[("Convex backend")]
  claude["Claude API"]

  hk <--> app
  app --> convex
  shortcuts -- App Intents --> contract
  agents -- MCP --> contract
  contract --> convex
  convex --> claude
```

### Other things I'm building

- **[@brianmmdev/clerk-expo-ui](https://github.com/bmorrisondev/clerk-expo-ui)**: Clerk auth UI components (beta) for Expo / React Native ([npm](https://www.npmjs.com/package/@brianmmdev/clerk-expo-ui)).
- **Porthole**: a Go TUI for browsing and attaching to remote tmux sessions over SSH, built for my own workflow.

### Tools I use

Go · C#/.NET · TypeScript · Node · React · Vue.js · GraphQL · PostgreSQL · Swift/SwiftUI · Convex · Claude API · cloud infra & APIs

I also run my own infrastructure at home.

### Elsewhere

[brianmorrison.me](https://brianmorrison.me) · [LinkedIn](https://www.linkedin.com/in/brianmmdev) · [X](https://x.com/brianmmdev)

Off the clock I make gaming videos as **[Exile After Work](https://www.youtube.com/@exileafterwork)**.
