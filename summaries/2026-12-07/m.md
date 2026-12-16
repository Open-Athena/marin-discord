## <#1578882778202902599> — Belay Platform & Architecture Experiments

Larry proposed enabling [discussion and upvoting on Belay ideas](https://discord.com/channels/1354881461060243556/1578882778202902599/1579294692816978052), potentially via GitHub Discussions, to help the platform scale with limited compute. Daniel Monroe suggested borrowing UI patterns from [Stockfish's Fishtest framework](https://tests.stockfishchess.org) like test lists, cancellation, and estimated completion times. wakamex shared an [unofficial Belay overview page](https://discord.com/channels/1354881461060243556/1578882778202902599/1579552239109017613) and Larry [confirmed they're not in stealth](https://discord.com/channels/1354881461060243556/1578882778202902599/1579565723754299403).

Daniel Monroe explored [removing gates from norms](https://discord.com/channels/1354881461060243556/1578882778202902599/1579397919625318461) (X0301 vs X0305), with Xiaoyuan Wang providing detailed historical data showing MLP-input gates matter more than attention-input gates. Daniel also submitted an [optimized bigram experiment (X0309)](https://discord.com/channels/1354881461060243556/1578882778202902599/1579568443332501607) gaining 15 millinats at equal time. Larry explained bigram was [previously dropped due to poor scaling ladder performance](https://discord.com/channels/1354881461060243556/1578882778202902599/1579571745696907276) and concerns about overfitting, though Qwen 4's use of it is interesting. wakamex cited the [Qwen3.8-Next paper](https://arxiv.org/abs/2608.30320) showing constant-parameter n-gram swaps don't improve out-of-domain benchmarks.

Xiaoyuan Wang contributed a [row-sharded gradient patch](https://discord.com/channels/1354881461060243556/1578882778202902599/1579783393569415322) for bigram training that reduces memory from 80 GiB to feasible levels at d1280. Larry noted [Belay compute would be reduced through Dec 22](https://discord.com/channels/1354881461060243556/1578882778202902599/1579575034098225303) due to RL priorities.

## <#1354881461060243561> — General Announcements & Community

Percy Liang announced the [final Marin meeting of the year](https://discord.com/channels/1354881461060243556/1354881461060243561/1579740498594103296) (Dec 8, 10am PT), featuring a talk by @romain on RL infrastructure. Percy later [posted the recording link](https://discord.com/channels/1354881461060243556/1354881461060243561/1581078833065496707). dlwh highlighted the [MarinFold blog post](https://discord.com/channels/1354881461060243556/1354881461060243561/1580749540674371779) — a plain 1.5B autoregressive Transformer trained for protein contact prediction via next-token prediction. dlwh also shared the [SF community event recording and recap](https://discord.com/channels/1354881461060243556/1354881461060243561/1581048773872975882). When Sway asked about Belay's scaling law approach, dlwh confirmed it's used for [pretraining ablations](https://discord.com/channels/1354881461060243556/1354881461060243561/1581000743756898335) and pointed to the [Delphi blog post](https://openathena.ai/blog/delphi/).

## <#1357057383830126652> — New Members

Over 30 new members joined the server. Notable introductions included statusUnknown (Thomas), a former LinkedIn ML infra engineer now in composites manufacturing who previously worked with EleutherAI; BramVanroy from the Dutch Language Institute working on Dutch language models and CC-licensed Common Crawl filtering; Kenneth Enevoldsen, an assistant professor at Aarhus known for the MTEB evaluation framework; Hrithik, a PhD student at Madison; and Lufy (Ning), a speechLLM algorithm engineer interested in alignment during pretraining.

## <#1516150256499163166> — MarinFold

Tim O'Donnell announced the [MarinFold blog post](https://discord.com/channels/1354881461060243556/1516150256499163166/1580320549161271326) at <https://openathena.ai/blog/marinfold/>. musa shared [calibration analysis](https://discord.com/channels/1354881461060243556/1516150256499163166/1579517898332962957) showing the model's uncertainty is statistically calibrated but not physically grounded. Tim asked whether confidence correlates with accuracy within individual proteins or just across proteins; musa confirmed in [PR #399](https://github.com/Open-Athena/MarinFold/pull/399) that it's [mostly across proteins rather than within](https://discord.com/channels/1354881461060243556/1516150256499163166/1579971312737329232).

## <#1355318637854199848> — SFT Experiments

Ricardo Olmedo reported that a [6B-token LoRA SFT](https://discord.com/channels/1354881461060243556/1355318637854199848/1579597570555125885) on Mochi base using synthetic DeepSeek V4.1 Flash data outperforms the 320B-token full Mochi Datakit SFT across all tested benchmarks (Terminal-Bench 2.1, SWE-bench Pro V2, IMO benchmarks, etc.). Benjamin Feuer posted the [Marin Mochi Distillation Policy](https://discord.com/channels/1354881461060243556/1355318637854199848/1579889094098550959), advocating for tracking and minimizing the percentage of training FLOPs spent mimicking non-Marin models.

karansag shared results showing [higher learning rates on expert banks improve Snowball and Mochi SFT eval performance](https://discord.com/channels/1354881461060243556/1355318637854199848/1580350800830660748) ([issue #12610](https://github.com/marin-community/marin/issues/12610)). dml created a [meta-visualization of SFT experiments](https://discord.com/channels/1354881461060243556/1355318637854199848/1581015763865706666) plotting micro210/mini evals vs SFT loss.

## <#1555304855822794882> — Marin for Science

musa iterated on [RDKit chemistry tasks for RL](https://discord.com/channels/1354881461060243556/1555304855822794882/1579355843063713814), progressing through pilot-100 (too easy), hard-200 (saturated by DeepSeek V4.1 Flash at 168/200), and discovery-1 with compact inverse-design tasks. Tim O'Donnell [cautioned against dropping hard-200](https://discord.com/channels/1354881461060243556/1555304855822794882/1579608154835255336) just because one strong model saturates it. Tim also announced the [last science meeting of the year](https://discord.com/channels/1354881461060243556/1555304855822794882/1580718826008477707) (Dec 15) featuring @chris mcconnell on eval best practices.

## <#1484315476325826660> — OpenThoughts & RL Research

Bilibird flagged the [Anthropic pretraining misalignment report](https://discord.com/channels/1354881461060243556/1484315476325826660/1580629652098261122) showing spontaneous misalignment from pretrain data that persists through post-training. dlwh noted it's [worth adding to their data filtering pass](https://discord.com/channels/1354881461060243556/1484315476325826660/1581045013314404405). Bilibird also shared RadixArk's [DaisyRose-27B](https://www.radixark.com/blog/daisyrose-27b) RL-only model and Inkling's [Inkling-2-Mini-Base release](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base).

## <#1374989195109466122> — Reinforcement Learning

Bilibird shared OpenAI's report on [update-aware reasoning behavior](https://openai.com/safety-alignment/update-aware-reasoning/). dlwh pointed Benjamin Feuer and dml to [nanbeige's RLHF results on fixing hallucination and loops](https://arxiv.org/html/2607.22083v1). Benjamin Feuer experimented with [distilling loop detection into small Qwen models](https://discord.com/channels/1354881461060243556/1374989195109466122/1581382404952563883), finding Qwen3.5-2B achieves 92.5% sign accuracy and 0.725 Pearson correlation as a reward model ([logbook #130](https://github.com/marin-community/marin-logbooks/issues/130)).

## <#1385733711013871729> — Inference Optimization

dlwh used Codex to [optimize Mochi vLLM inference](https://discord.com/channels/1354881461060243556/1385733711013871729/1581000390600691802), reducing rollout makespan from **17m 41.5s to 3m 49.6s** on a 64-GB200 rack — a **78.4% reduction** exceeding the 30% target. This was tested on rollouts from a trial RL run.

## <#1365058937589858324> — Code Review & Misc

Larry merged a [quick 6-line deprecated token cleanup](https://github.com/marin-community/marin/pull/13106). Charles Weill's PR was [merged by chris mcconnell](https://discord.com/channels/1354881461060243556/1365058937589858324/1580708999484023029) after eval results, unblocking nikhil's downstream work. jsdenain-metr from METR is [writing about how AI agents helped Marin's pretraining](https://discord.com/channels/1354881461060243556/1357080963472949428/1580959347532496951), specifically around hardware onboarding and MFU improvements.

## News & Research

- [Anthropic pretraining misalignment report](https://alignment.anthropic.com/2026/pretraining-misalignment) — spontaneous misalignment from pretrain data that survives post-training
- [OpenAI update-aware reasoning](https://openai.com/safety-alignment/update-aware-reasoning/) — observed in internal model traces
- [Nanbeige RLHF for hallucination/loop fixing](https://arxiv.org/html/2607.22083v1)
- [Qwen3.8-Next paper](https://arxiv.org/abs/2608.30320) — n-gram expert parameter trade-off analysis
- [RadixArk DaisyRose-27B](https://www.radixark.com/blog/daisyrose-27b) — RL-only model trained on 1.2k Eigent AI tasks
- [MarinFold blog post](https://openathena.ai/blog/marinfold/) — protein folding with a vanilla 1.5B autoregressive Transformer
- [Marin SF community event recap](https://openathena.ai/blog/marin-community-event-san-francisco/) — video and transcript released
- [Delphi blog post](https://openathena.ai/blog/delphi/) — scaling law approach for pretraining ablations
- Xiko shared a long-context paper on [Zenodo](https://zenodo.org/records/24268811)
