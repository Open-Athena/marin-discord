## <#1356487690559684638> — Atlantic-CC Release & Industry News

Michael Ryan [announced](https://discord.com/channels/1354881461060243556/1356487690559684638/1578464930708070400) **Atlantic-CC**, a 17.1T token open pretraining dataset processed from Common Crawl using strong LMs for data curation instead of heuristic rules — a major Marin community project nearly a year in the making. Data is on [HuggingFace](https://huggingface.co/datasets/commoncrawl/atlantic-cc-v1.0), paper at [Atlantic-CC](https://arxiv.org/pdf/2612.02061), code on [GitHub](https://github.com/marin-community/atlantic-cc), and website at <https://atlantic-cc.org/>.

yurusankyo shared a [TeleAI pretraining dashboard livestream](https://discord.com/channels/1354881461060243556/1356487690559684638/1577131055532482570) from China Telecom's AI lab — less detailed than MiMo but notable for pretraining transparency. satyaki shared Anthropic's [capability pacing research](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier). boba shop cashier flagged a [comparison showing a large gap](https://discord.com/channels/1354881461060243556/1356487690559684638/1578529111935160391) between Anthropic and OpenAI internal code loss benchmarks; dlwh [suggested](https://discord.com/channels/1354881461060243556/1356487690559684638/1578565400285814879) the gap is likely bpb vs nats/token unit mismatch. Larry offered [extensive speculation](https://discord.com/channels/1354881461060243556/1356487690559684638/1578875618961924258) that OpenAI may have used very vanilla architectures through Jan 2026, with flat pretrain base loss for 3 years potentially creating a culture where architecture matters less.

## <#1356487738840318002> — Mochi SFT Evals & Long-Context Struggles

chris mcconnell [shared Mochi SFT eval results](https://discord.com/channels/1354881461060243556/1356487738840318002/1577412699149705307) with a detailed Claude artifact on [GitHub issue #12156](https://github.com/marin-community/marin/issues/12156#issuecomment-7323223070). Mochi SFT is competitive with Nemotron Super 3.5 on knowledge evals and hits ~80% on some reasoning benchmarks, but **long-context performance is rough**. dlwh [investigated MRCR](https://discord.com/channels/1354881461060243556/1356487738840318002/1577787856728887339) and found the model has a strong recency bias — it follows the most recent example even with no filler, suggesting a data problem rather than architecture limitation.

dml [proposed](https://discord.com/channels/1354881461060243556/1356487738840318002/1577801535650529421) using a data augmentation approach from [a paper on turning SWE/search trajectories into long-context retrieval tasks](https://arxiv.org/pdf/2605.21850). karansag is coordinating long-context data work on [issue #12772](https://github.com/marin-community/marin/issues/12772). Xiaoyuan Wang [offered](https://discord.com/channels/1354881461060243556/1356487738840318002/1577985391728787588) to help debug IF benchmark gaps, noting protocol changes in recent issues.

## <#1355318637854199848> — SFT Optimizer Discovery & Data Quality

karansag posted a [major finding](https://discord.com/channels/1354881461060243556/1355318637854199848/1577364694979715244): routing **MoE expert banks (w_gate, w_up, w_down) to Adam** while keeping Muon-H on attention & 2D/3D matrices is the dominant SFT knob, yielding **+23–25pp** on Micro210 (50.2–51.8% vs ~27% baseline). Related issues: [#11858](https://github.com/marin-community/marin/issues/11858) and [#12438](https://github.com/marin-community/marin/issues/12438). dlwh [flagged](https://discord.com/channels/1354881461060243556/1355318637854199848/1577399672966873159) this to Kaiyue-Wen as a surprising result.

dml [shared SFT data quality work](https://discord.com/channels/1354881461060243556/1355318637854199848/1577480583372873779) — about half the long (>64k) replay tokens in the cold-start SFT mix were machine output or data dumps. Filtering out low-quality data like raw gzipped files and highly-repetitive content. karansag also published a [Mochi weakness audit](https://discord.com/channels/1354881461060243556/1355318637854199848/1577785871942557796) comparing against Snowball's known tool-calling pathologies ([#11723](https://github.com/marin-community/marin/issues/11723)).

## <#1374989195109466122> — RL Infrastructure & Loop Detection

Benjamin Feuer [introduced a loop detection judge](https://discord.com/channels/1354881461060243556/1374989195109466122/1577643798375432317) for Mochi SFT — the model sometimes produces long, unstructured rambling that isn't a traditional hard loop. A cheap GLM 5.3 Flash judge catches these with high precision and recall, planned as an RL callback. mcwitt [merged a config change](https://discord.com/channels/1354881461060243556/1365058937589858324/1578197732454301797) in [PR #12787](https://github.com/marin-community/marin/pull/12787) for a **70% boost in Mochi RL decode throughput**.

Larry [shared the MiniMax Forge v2 blog](https://discord.com/channels/1354881461060243556/1374989195109466122/1578843775088853072) as potentially useful for RL. Daniel Monroe asked about a Belay-like tool for RL experimentation; ixh [pointed to "the loop"](https://discord.com/channels/1354881461060243556/1374989195109466122/1579275566236831841) — the latest blessed SFT+RLVR path that the team is focused on through EOY. Bilibird raised the question of whether optimizer choices are fully decoupled between pretraining and post-training.

## <#1527756652890161292> — Architecture & Belay Updates

Larry [announced](https://discord.com/channels/1354881461060243556/1527756652890161292/1578668610153357403) that @IAmNotJerry's optimizer updates are now in [Belay](https://public.applets.marina.oa.dev/a/33801d46-e280-46f9-b994-2c78603cdf15). The plan is to let the Belay recipe evolve liberally, then stress-test all decisions before a hero run at target scale. IAmNotJerry [agreed](https://discord.com/channels/1354881461060243556/1527756652890161292/1578669874362716252), noting concerns about stability of stacked architectural changes at larger scales. In <#1354881461060243561>, Larry also [added a self-cancel mechanism](https://discord.com/channels/1354881461060243556/1354881461060243561/1578670632084836393) — thumbs-down your own Belay submission to remove it from the queue.

## <#1540486417078296576> — Pretraining Design for RL & Scaling Laws

satyaki [asked](https://discord.com/channels/1354881461060243556/1540486417078296576/1578144240440049825) about documented design decisions during pretraining that target specific post-training/RL behaviors. dlwh [pointed to issue #8435](https://github.com/marin-community/marin/issues/8435) and confirmed reasoning data was included to prime the model. In <#1356490712199462912>, satyaki asked about Delphi scaling law methodology; dlwh [explained](https://discord.com/channels/1354881461060243556/1356490712199462912/1577826287957970968) the approach is essentially bisection search with noise if things are smooth enough. satyaki shared a [survey of scaling law design decisions](https://arxiv.org/abs/2502.18969).

## <#1484315476325826660> — Step5 Release & Coding Agent Harnesses

Bilibird [shared](https://discord.com/channels/1354881461060243556/1484315476325826660/1578058781261037750) the Step5 pretrained model release (44.1% on TB4.1) from <https://www.stepfun.com/step-5/en>. wakamex was impressed by their evaluation across 12 coding agent harnesses and discussed optimizing harness choice for price/performance on long-running coding/autoresearch work.

## News & Research

- [Atlantic-CC](https://arxiv.org/pdf/2612.02061) — 17.1T token open pretraining dataset from Common Crawl (Michael Ryan et al.)
- [Hyperparameter Effects on Continual Fine-Tuning](https://arxiv.org/abs/2611.34579) — jnirmit shared work on on-policy vs off-policy continual learning and hyperparameter effects on learning/retention tradeoff
- [Long-Context Data Augmentation from SWE Trajectories](https://arxiv.org/pdf/2605.21850) — proposed approach for improving long-context retrieval
- [Scaling Law Design Decisions Survey](https://arxiv.org/abs/2502.18969) — survey cataloging implicit design decisions in scaling law experiments
- [MiniMax Forge v2 Blog](https://www.minimax.io/blog/forge-v2) — RL insights from MiniMax
- [Datology Generative Curriculum Learning](https://labs.datologyai.com/blog/generative-curriculum-learning) — new online data selection method shared by yurusankyo
- [Anthropic Capability Pacing Research](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) — measuring model capabilities for pacing frontier development
- dlwh gave a talk on Marin and OpenAthena at the [SOFAIR Open Source AI summit](https://discord.com/channels/1354881461060243556/1356487701133787160/1577330304014753965) in London
- ClimbLab-Ja author hk [shared](https://discord.com/channels/1354881461060243556/1356487701133787160/1577043670832779505) English write-up of the ~361B token Japanese dataset included in Mochi's data pipeline
