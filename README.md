# BetterInternet

**Smarter networks. Better connections.**

Wireless Network Performance Optimization for K–12 Schools Under Infrastructure and Resource Constraints.

![Release](https://img.shields.io/badge/release-v1.5.6-123478) ![Platform](https://img.shields.io/badge/platform-Web-123478) ![Course](https://img.shields.io/badge/course-EE%20582-123478)

[Final preview](https://betterinternet-final-preview.vercel.app) · [Source repository](https://github.com/jersonyang/betterinternet)

## Overview

BetterInternet is a browser-based wireless network planning and decision-support tool designed for K–12 school IT administrators. It combines floor-plan modeling, radio-frequency (RF) coverage prediction, network capacity analysis, infrastructure-aware access point (AP) recommendations, and proposal reporting in one workflow.

Developed by Jerson Yang for EE 582 at Stevens Institute of Technology, the project draws on practical experience supporting school technology infrastructure, where growing device populations, limited internet bandwidth, fixed Ethernet ports, aging equipment, and constrained budgets make conventional Wi-Fi optimization difficult.

The goal is not simply to maximize signal strength, but to help schools determine which feasible changes could improve connectivity and support simultaneous users before committing resources.

## Project Presentation
<!-- Drag and drop your .mp4 file into the GitHub editor to generate this link -->
https://github.com/user-attachments/assets/136c4cf1-1c71-47f7-962a-972519eb14a7

📄 *[Download the full slide deck as a PDF](https://github.com/user-attachments/files/36873495/BetterInternet_Final_Presentation.pdf)


## Deployments and release history

The project evolved through three academic drafts and a final release, with multiple intermediate usability and engineering revisions.

| Milestone | Focus |
| --- | --- |
| Draft 1 (https://betterinternet-draft1.vercel.app) | Floor-plan builder and initial RF analysis |
| Draft 2 (https://betterinternet-draft2.vercel.app) | Capacity, infrastructure constraints and usability |
| Draft 3 (https://betterinternet-draft3.vercel.app) | Equipment catalog, workload modeling and automatic recommendations |
| Final production — v1.5.6 (https://betterinternet-final-preview.vercel.app) | Integrated planning, comparison, accounts and reporting |

The final preview address is documented in the final presentation. Earlier draft and canonical production addresses are historical proposed aliases; their exact deployment mappings and current availability have not been independently verified. Intermediate revisions are listed below as development milestones, not necessarily separate public deployments.

## Development changelog

### Draft 1 — Foundation

- Introduced a visual floor-plan editor with rooms, APs and installation points.
- Established distance-based RF propagation and wall attenuation modeling.
- Introduced signal heatmaps and room-level assessments.
- Identified usability issues involving room deletion, snapping, copy/paste, and overly complex controls.

### Draft 2 — Capacity and infrastructure-aware planning

- Expanded planning beyond signal coverage to device demand and network capacity.
- Introduced fixed, limited and flexible infrastructure planning modes.
- Developed school-wide bandwidth and device-count inputs.
- Refined navigation, zoom controls, room editing and access to analysis while planning.
- Shifted results toward plain-language bottleneck explanations and actionable improvements.

### Draft 2.3–2.4 — Interaction refinements

- Simplified room and object representations, including gym and locker-area use cases.
- Iterated on multi-selection, deletion, keyboard shortcuts and room-type switching.
- Refined room-specific device counts and the separation between design and analysis.
- Addressed comparison workflow issues involving missing installation points and recommendation actions.

### Draft 3 — Engineering and recommendation workflow

- Combined capacity dashboards with interactive floor-plan visualization.
- Expanded school-wide workload scenarios and room-level overrides.
- Added equipment catalog and hardware comparison workflows using documented AP specifications and editable pricing snapshots.
- Distinguished internet download and optional upload capacity.
- Introduced automatic AP improvement searches and baseline/proposal comparisons.
- Refined the relationship between APs and Ethernet jacks, including candidate new installation points.
- Improved visual distinction between existing and proposed infrastructure.

### Draft 3.4–3.7 — Refinement

- Continued usability and planning fixes across intermediate revisions.
- Consolidated recommendation information and reduced interface density.
- Refined hardware selection, budget-aware comparison and proposal presentation.
- Documented a static browser workflow with local projects and JSON transfer, without requiring a paid API.
- Draft 3.7 documentation used a November 26, 2026 hardware pricing snapshot rather than live quotes.

### Final release — v1.5.6 (November 28, 2026)

- Integrated floor-plan design, signal analysis, capacity evaluation and optimization into a streamlined workflow.
- Refined navy-and-white branding, navigation and direct access to signal coverage.
- Organized comparisons around Current, Recommended and Maximum scenarios.
- Introduced executive-oriented PDF proposal reporting and proposal history.
- Integrated Firebase authentication and cloud-project workflows into the final release development.
- Updated Firebase web configuration and investigated email verification failures involving mismatched API keys.
- Confirmed email verification manually using the active key; automatic verification-link behavior remained a validation item.
- Prepared Vercel final-preview deployment and final EE 582 presentation.

This changelog summarizes documented development and design iterations rather than a commit-by-commit audit. Features discussed during development are not all independently verified in the final source.

## Core capabilities

| Capability | Purpose |
| --- | --- |
| Floor-plan builder | Represent rooms, walls, APs and Ethernet installation points |
| RF coverage | Estimate received signal strength and visualize spatial coverage |
| Capacity analysis | Evaluate modeled device demand and shared wireless resources |
| Internet bandwidth | Identify upstream download/upload constraints and available headroom |
| Equipment catalog | Compare AP specifications and estimated equipment costs |
| Optimization | Evaluate feasible AP additions or moves under selected constraints |
| Scenario comparison | Compare current conditions with proposed improvements |
| Reporting | Communicate proposed changes to school leadership |
| Project continuity | Preserve planning context through local projects, proposal history and final-release account workflows |

## Planning workflow

1. Build or open a school floor plan.
2. Represent existing APs, Ethernet jacks and relevant physical conditions.
3. Enter school bandwidth, device population and expected workload.
4. Inspect signal coverage and capacity bottlenecks.
5. Select infrastructure constraints and a budget.
6. Generate and compare candidate improvements.
7. Review the recommendation and export a proposal for stakeholders.

## Infrastructure constraints

| Mode | Permitted changes |
| --- | --- |
| Fixed | Assess existing infrastructure without moving or adding APs. |
| Limited | Keep existing APs in place while exploring feasible additions. |
| Flexible | Evaluate AP additions and relocations, subject to installation feasibility and approvals. |

Ethernet availability, cabling, hardware costs and installation authority must be considered before implementing recommendations.

## Wireless engineering methodology

### RF propagation

The coverage model estimates received power using the conceptual relationship:

```text
Received power (dBm) ≈ Transmit power (dBm) − Path loss (dB) − Wall attenuation (dB)
```

Distance, wall materials and AP characteristics influence the modeled signal distribution. Heatmaps are predictions, not live RF measurements.

### Capacity and workload

Strong signal does not guarantee sufficient throughput. BetterInternet distinguishes RF coverage from shared radio capacity and upstream internet bandwidth. School-wide and room-level workload assumptions help identify potential bottlenecks.

Planning scenarios include everyday usage and standardized testing. Historical project assumptions include 0.2 Mbps download and upload per simultaneous SAT/PSAT Bluebook tester and approximately 1 Mbps download per AP exam tester. These are planning assumptions, not universal guarantees; consult current exam-specific requirements.

### Recommendation search

The documented Draft 3 approach builds candidate AP placements, simulates their effects, ranks modeled benefits and presents feasible improvements. Its documented ranking basis was:

| Metric | Weight |
| --- | ---: |
| Delivered workload | 75% |
| Local workload | 15% |
| Sampled coverage | 10% |

The final implementation has not been independently audited for changes to these weights. The greedy search approach does not guarantee a globally optimal result.

### Comparison scenarios

- **Current:** baseline network conditions.
- **Recommended:** practical modeled improvement under the selected constraints.
- **Maximum:** an exploratory higher-improvement scenario, not a proven theoretical maximum.

## Technical architecture

```mermaid
flowchart TD
    A[Browser interface] --> B[Floor plan and network inputs]
    B --> C[RF and workload modeling]
    C --> D[Candidate AP evaluation]
    D --> E[Scenario comparison]
    E --> F[Proposal and PDF reporting]
    A --> G[Local project data]
    A --> H[Firebase authentication and cloud services]
```

| Layer | Technology / approach |
| --- | --- |
| Application | Browser-based web interface |
| Modeling | RF propagation, workload estimation and candidate search |
| Build | Node.js build script (`build.mjs`) |
| Build output | `dist` |
| Authentication and cloud services | Firebase Authentication and Firestore project workflows |
| Hosting | Vercel |
| Final release branch | `final-preview` |

## Local setup and deployment

Clone the repository and select the documented final release branch:

```bash
git clone https://github.com/jersonyang/betterinternet.git
cd betterinternet
git checkout final-preview
node build.mjs
```

Serve the generated `dist` directory using a local static HTTP server. Consult the checked-out release's `SETUP.md` and package manifest for any additional dependencies or configuration requirements.

For Vercel, import the repository, select the appropriate release branch, use `node build.mjs` as the build command and `dist` as the output directory.

### Firebase configuration

The final release uses the `FIREBASE_WEB_CONFIG` environment variable in Vercel. Configure it using the Firebase project's web-app configuration and redeploy after changes. Enable the intended sign-in providers, configure authorized domains, and review Firestore security rules before allowing public account access.

Do not commit private service-account credentials or server-side secrets. Firebase web configuration is not a substitute for authentication, authorization rules or appropriate API restrictions.

If email verification fails, check that the verification link and deployed application use the active Firebase API key and correct project configuration. Manual verification succeeded during development, but the complete automatic flow should be retested.

## Validation and limitations

- Predictions depend on floor-plan accuracy, wall properties, AP specifications and workload assumptions.
- Real-world interference, channel utilization, client capabilities and wired bottlenecks may differ from the model.
- Hardware prices are estimates or dated snapshots, not guaranteed current quotes.
- Optimization recommendations are decision support, not installation approval or a guaranteed global optimum.
- BetterInternet is not a live monitoring platform, a replacement for professional RF site surveys, or a guarantee of application performance.
- Validate predictions against measured RSSI and throughput in representative rooms before making purchasing or infrastructure decisions.

No independently verified prediction-accuracy benchmark or measured improvement percentage is claimed.

## Future development and verification

- Validate automatic email verification and account lifecycle flows, including account deletion.
- Verify cloud saving, project/floor duplication, sharing and collaboration end to end.
- Expand and refresh verified equipment specifications and pricing.
- Calibrate RF and capacity estimates using real school measurements.
- Improve multi-floor planning and stakeholder approval workflows.

## References

- [Ubiquiti UniFi Wi-Fi technical specifications](https://techspecs.ui.com/unifi/wifi)
- [UniFi US store — hardware pricing reference](https://store.ui.com/us/en/category/wifi-flagship)
- [College Board Bluebook — measuring network speed](https://bluebook.collegeboard.org/technology/networks/measure-speed-building)
- [Firebase documentation](https://firebase.google.com/docs)
- [Vercel documentation](https://vercel.com/docs)

## Author

**Jerson Yang** — Computer Engineering, Stevens Institute of Technology

EE 582 Final Project · Fall 2026

BetterInternet was developed to make wireless network engineering more accessible and actionable for school IT teams working under real infrastructure and resource constraints.
