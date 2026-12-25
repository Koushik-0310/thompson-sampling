# Thompson Sampling Lab

A self-contained educational simulator for the Bernoulli multi-armed bandit problem.

## Run locally
Open `index.html` in a modern browser. An internet connection is required for Chart.js (loaded from jsDelivr CDN).

## Publish free with GitHub Pages
1. Create a public GitHub repository, for example `thompson-sampling-lab`.
2. Upload `index.html` and this README to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Your public link will look like:
   `https://YOUR-USERNAME.github.io/thompson-sampling-lab/`

## What's included
- Thompson Sampling with independent Beta-Bernoulli posteriors.
- Gamma-ratio Beta sampling (Marsaglia–Tsang gamma sampler).
- Adjustable hidden arm reward probabilities.
- One-step, auto-run and batch simulation.
- Live posterior density, sampled theta, rewards, selection counts and regret.
- Learning section and classroom presentation mode.
- Random, UCB1 and Thompson Sampling comparison.

## Notes
- True probabilities belong to the simulated environment; the agent's update only uses observed binary rewards.
- Cumulative expected regret is the sum of `max(true probabilities) - true probability of chosen arm`.
- The comparison runs each policy on an independent stochastic reward stream, under the same probability settings.
- This is an educational Bernoulli-bandit simulator, not a full general-purpose RL framework.
