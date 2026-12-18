# The Curious CartPole: Mastering Balance with Deep Q-Learning (Team 8)

Computational Cognitive Science, Fall 2026, Prof. Alaa E. Abdel-Hakim.

## Contents
| File | Purpose |
|---|---|
| `index.html` | Interactive educational dashboard (single self-contained file). |
| `cartpole_dqn.ipynb` | Streamlined 5-stage notebook (replay buffer, DQN, Bellman, target network, epsilon decay, experiments). |
| `artifacts/` | Figures from the executed run (random baseline, learning curves, policy map). |
| `requirements.txt` | Python dependencies for the notebook. |
| `CartPole_DQN_Project_Report_Team8.docx` | Project report. |

## Run the dashboard
Double-click `index.html`, or serve it locally:
```
python -m http.server 8765
```
then open http://127.0.0.1:8765/index.html. Internet is needed for Chart.js and Google Fonts (CDN). Without it the charts and fonts fall back or do not render.

Features: 16 sections, dark/light theme, optional Arabic explanations (AR button), keyboard navigation (Alt + Left/Right, arrow keys in the environment lab), fullscreen simulations, and a "Professor Questions" panel in each major section.

## Run the notebook
```
pip install -r requirements.txt
jupyter notebook cartpole_dqn.ipynb
```
Run all cells. The 27-run sweep plus 3 architecture runs is slow on CPU. Set `RUN_FULL_EXPERIMENTS = False` for a quick smoke test. Seeds are fixed at 42.

## Data provenance (important)
- **Actual** (from the executed notebook, seed 42): random baseline (mean 20.3), 500-episode validation values, evaluation 500.0 (20 and 50 episodes), convergence episode 363, the 27-run sweep table, the architecture comparison, the epsilon schedule, and all hyperparameters.
- **Digitized from the notebook's figure PNGs**: the per-episode training reward, moving average, loss curves, and the 60x60 policy map. Only summary values were logged in the notebook, so these curves are approximate reproductions of Figures 2 and 3. Re-run the notebook and use `artifacts/main_training_metrics.json` for exact values.
- **Illustrative / simulated** (labelled in the UI): the browser physics demos, the "trained policy" in the browser (a hand-tuned feedback controller, not the PyTorch weights), the replay buffer entries, Q-value examples, the neural network forward-pass numbers, and the angle-vs-angular-velocity heatmap.
- Cognitive-science links are computational analogies, not claims that networks reproduce the brain.

## Defense questions by team member
1. Environment, MDP, baseline: what does the reward measure, and why is the maximum 500?
2. Replay buffer, Q-learning: why does training fail without replay?
3. DQN and training: why is a separate target network needed?
4. Results and experiments: why did Wide beat Deep?
5. Report and cognitive science: how does TD error resemble the dopamine signal?
