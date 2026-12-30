## Hey, I'm Vignesh 👋

Senior Data Scientist → AI builder. I use LLMs to ship tools I actually want to exist — and I **measure** whether they actually work.
Working at the intersection of **AI · evals · finance · product**.

[Personal website](https://vigneshbalaji.com/)

---

### 📚 Research · December 2026

- **[Agreement Where It Counts: LLM Judge Validity at the Decision Boundary](https://arxiv.org/abs/2612.43286)** · arXiv preprint  
  Vignesh Balaji, Melvin Smith Sam Bruce (equal contribution)  
  Across six LLM judges, agreement with humans falls on close calls in MT-Bench and HelpSteer2. Explicit ties are rarely predicted even when humans see a tie. [Code and results](https://github.com/Vbdata13/agreement-where-it-counts)
- **[Peer Check: When a Second Model Beats Self-Assessed Confidence in Binary LLM Classifiers](https://arxiv.org/abs/2612.35918)** · arXiv preprint  
  Melvin Smith Sam Bruce, Vignesh Balaji  
  A similarly accurate second model can improve confidence estimation with a calibrated combination of signals and a small labelled sample. [Companion code and results](https://github.com/CR7SMS/confidence-map)

---

### 🔬 Currently in the weeds: agent evals

**[agent-skill-lift](https://github.com/Vbdata13/agent-skill-lift)** — I wrote 14 skills for an autonomous coding agent and measured the *lift* each one gives, paired per task, on the [BenchFlow SkillsBench](https://github.com/benchflow-ai/skillsbench) benchmark.

- **`lift = score(agent + my skills) − score(agent alone)`**, scored on a **held-out** task set — so skills have to generalize, overfitting is banned
- Confirmed lifts up to **+1.00** (PowerPoint DrawingML, strict-verified Excel, geospatial distance)
- Findings that survived the data: skill **discovery is selective** (only the domain-matching skill ever fires, even against a negative control), and **binary graders hide real improvement** — the honest signal is the per-metric delta
- Full methodology, harness gotchas, and the dead ends are written up in [`NOTES.md`](https://github.com/Vbdata13/agent-skill-lift/blob/main/NOTES.md)

> If a skill doesn't move the number, it doesn't ship.

**[EvalScout](https://github.com/Vbdata13/evalscout)** — A benchmark testing whether AI agents can discover failure modes in customer-support traces and write evaluations that catch similar failures on unseen traces.

---

### 🛠️ Also building

| Project | What it does | Stack |
|---|---|---|
| 🚂 **[Fernweh: The Train That Never Arrives](https://evening-service-window-12.boiledcarol6.chatgpt.site)** | An immersive browser experience with one-minute train journeys through imagined worlds | Interactive web experience |
| 📊 **[Option Screener](https://github.com/Vbdata13/option-screener)** | Automated Robinhood options screener — filters POP ≥ 65%, composite scoring, portfolio-constraint optimization | Python · Streamlit · robin_stocks |
| 🎮 **[AI Browser Games](https://github.com/Vbdata13/games)** | Clue Craft (daily AI crossword, 3 difficulty tiers) + Daily Discovery (element-combination puzzle) | Vanilla JS · Claude API · Vercel |

---

**Stack I reach for:** Python · JavaScript · Claude API · eval harnesses (`uv`/pytest) · Streamlit · Vercel
**Day job:** Product Analytics + AI @ Meta
**Community:** Reviewer, ICML 2026
**Currently obsessed with:** agent skills, eval design, and making *"it works"* mean something you can measure.
