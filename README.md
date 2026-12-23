# John Francis Hamelmann

Data Science & AI student at Hochschule Düsseldorf. I work on distributed reinforcement learning, self-learning control systems and the data pipelines behind them. Python for research, Rust where speed or robustness matters.

## Projects

<table>
<tr><td width="50%"><a href="https://github.com/AAPPHH/deep_rl_architectures"><img src="assets/deep_rl_architectures.png" alt="deep_rl_architectures: reusable deep RL library with IMPALA and DreamerV3" width="100%"></a></td><td width="50%"><a href="https://github.com/AAPPHH/ray_gfootball"><img src="assets/ray_gfootball.png" alt="ray_gfootball: 11v11 football agent trained by distributed self-play" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/AAPPHH/MLSmartMatterHeat"><img src="assets/MLSmartMatterHeat.png" alt="MLSmartMatterHeat: local self-learning heating control" width="100%"></a></td><td width="50%"><a href="https://github.com/AAPPHH/daisyloop"><img src="assets/daisyloop.png" alt="daisyloop: predictive control for a PC water loop" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/AAPPHH/meetscribe"><img src="assets/meetscribe.png" alt="meetscribe: local meeting transcripts with speaker separation" width="100%"></a></td><td width="50%"><a href="https://github.com/AAPPHH/image_recommender"><img src="assets/image_recommender.png" alt="image_recommender: image similarity search" width="100%"></a></td></tr>
</table>

| Project | What it is | Stack |
|---|---|---|
| [deep_rl_architectures](https://github.com/AAPPHH/deep_rl_architectures) | The learning algorithms I reuse across RL projects: IMPALA and DreamerV3. A project adds only environment, reward and features. | Python, PyTorch, Ray |
| [ray_gfootball](https://github.com/AAPPHH/ray_gfootball) | An 11v11 football agent trained from scratch by distributed self-play in a TrueSkill league. Wins over 60 % of its games against the hard built-in bot. [Demo video](https://www.youtube.com/watch?v=_oVHxy5FDkQ) | Python, PyTorch, Ray |
| [MLSmartMatterHeat](https://github.com/AAPPHH/MLSmartMatterHeat) | Self-learning heating control without a cloud. Learns how each room heats and cools, plans with the weather forecast, controls thermostats over Matter. | Rust, Python, ESP32 |
| [daisyloop](https://github.com/AAPPHH/daisyloop) | Predictive control of a PC water loop. A model forecasts the water temperature two minutes ahead, pump and fans are planned to a target range. | Rust, Python |
| [meetscribe](https://github.com/AAPPHH/meetscribe) | Local meeting transcripts that say who said what. Whisper on the laptop NPU, speaker separation, searchable archive. | Python, Rust, TypeScript |
| [image_recommender](https://github.com/AAPPHH/image_recommender) | Image similarity search by colour, structure and overall look. SIFT-VLAD vectors compressed from 32,768 to 128 dimensions with distances largely preserved. | Python, FAISS, PyTorch |
| [forecast_crypto_v2](https://github.com/AAPPHH/forecast_crypto_v2) | Market data pipeline that ran for months: Rust collector, Parquet data lake, forecasting experiments. Discontinued in October 2025. | Rust, Python, DuckDB |

## InnerLayer

I designed the core search algorithm of [InnerLayer](https://github.com/InnerLayer), a local knowledge layer for companies. Evaluation protocol, results and verification scripts are public in [InnerLayer/benchmarks](https://github.com/InnerLayer/benchmarks): on EnterpriseRAG-Bench (511,962 documents, 500 questions), language models score 20 to 32 points higher with the InnerLayer index than without it. Measured internally, official leaderboard publication pending.

## Also

- [agent-sidekick](https://github.com/AAPPHH/agent-sidekick): local MCP server that lets Claude Code or Codex CLI hand tasks to a second headless agent.
- [Talk](https://github.com/AAPPHH/Memory_Retrieval_und_Vergessen_in_KI_Systemen) (German) on memory, retrieval and unlearning in AI systems, Sommerakademie Zakopane, August 2026.

## Contact

[LinkedIn](https://www.linkedin.com/in/john-francis-hamelmann/)
