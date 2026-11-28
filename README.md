# PulseFlow × Flagsmith A/B Lab

**For Judges (Track 01 — Test Something Real):** PulseFlow runs a live multivariate A/B signup experiment (`short_3_fields` vs `long_6_fields`) powered by Flagsmith's JavaScript SDK, complete with an interactive traffic simulator that evaluates real identities and tracks conversion lift.

**[Live Interactive Demo](https://aryansingh7707.github.io/pulseflow-flagsmith-ab/)**

## How We Used Flagsmith
1. **Multivariate Feature Flag (`signup_form_version`):** Configured a 50/50 split in Flagsmith between `short_3_fields` (Control) and `long_6_fields` (Treatment).
2. **Real-Time Identity Evaluation:** Every page load, manual visitor switch, or simulated visitor calls `flagsmith.identify(userId)` to fetch the assigned variant dynamically.
3. **Conversion Trait Tracking:** Completed signups record conversion traits (`signed_up: true`, `converted_variant`) back to Flagsmith Identities.

## Setup & Run Locally
1. Clone or download this repository.
2. Open `index.html` in any modern browser (zero build steps required).
3. Click **Simulate 40 Visitors** or **New Random Visitor** to test live Flagsmith flag evaluation.
