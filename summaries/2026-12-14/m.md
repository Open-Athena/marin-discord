## <#1374989195109466122> / <#1540486417078296576> — Big Mochi RL & Mechanical Analysis

dlwh announced the first large-scale RL run, dubbed "Big Mochi," describing it as a [long smoke test / classic Marin "tootsie"-type run](https://discord.com/channels/1354881461060243556/1374989195109466122/1582529364002738307). Progress can be tracked via the [WandB report](https://forge.coreweave.com/wandb/marin-community/marin-rl/reports/Big-Mochi-Training-reward-evaluation-and-throughput--VmlldzoxODQ0NzI0MA?accessToken=riop3imqkko1jvgab9hzszy3s79p8dnx78b0z3vhwbki84yn06p25td0h1q8ttja) and [GitHub issue #12798](https://github.com/marin-community/marin/issues/12798).

Larry shared a [detailed mechanical analysis of Mochi base model deficiencies](https://discord.com/channels/1354881461060243556/1540486417078296576/1583155717412626585), proposing a concrete workflow: find gaps in the biggest model, look for leading indicators in the scaling ladder, fix them at small scale, and validate at large scale.

## <#1355318637854199848> / <#1368297424086499359> — SFT Bundles & Lean Training

karansag shared results from [SFT bundle experiments on Mochi 535B](https://discord.com/channels/1354881461060243556/1355318637854199848/1583580465439449288), finding that data cleanups and decontamination had minimal effect on evals, while looping remains a problem for certain benchmarks like GenomeQA. [Tracking issue](https://github.com/marin-community/marin/issues/13158).

Benjamin Feuer reported that [SFT on high-quality Lean data makes Snowball ~1.5x better at one-shot proofs and ~4x better at compiler-interactive proofs](https://discord.com/channels/1354881461060243556/1355318637854199848/1583811734202749041). Mochi solved 0 Goedel-Prover-V3 tasks, confirming weakness in cold start SFT data. He also explored [repairing failed Big Mochi traces](https://discord.com/channels/1354881461060243556/1368297424086499359/1583813638542725122) using other models — synthesis works but not reliably.

## <#1356487738840318002> — Evals Call for Collaboration

chris mcconnell posted a [detailed call for collaboration on evaluations](https://discord.com/channels/1354881461060243556/1356487738840318002/1583586178047672341) as Big Mochi final evals are being collected. He noted that high-quality evals are increasingly complex, agentic, and closed, and called for contributions in three areas: refreshed instruction-following evals (beyond IFBench/MultiChallenge), a strong factuality suite, and — [especially given Anthropic's new safeguards](https://discord.com/channels/1354881461060243556/1356487738840318002/1583825259042316318) — evals measuring AI performance at automating AI development tasks.

## <#1546528166086967306> / <#1365058937589858324> — Speculative Decoding & Code Review

Atula Tejaswi published a [blog post on DSpark drafters for Snowball](https://atutej.github.io/blog/closer-look-speculative-decoding.html) covering speculative decoding findings. They also submitted [PR #13713](https://github.com/marin-community/marin/pull/13713) refactoring DSpark training configs.

yzll opened [PR #13266](https://github.com/marin-community/marin/pull/13266) adding AuXSpec-Proofs to Marin's Lean training sources, following up on [issue #10842](https://github.com/marin-community/marin/issues/10842#issuecomment-7534383232). Lisa Sun submitted three infrastructure PRs: [#13677](https://github.com/marin-community/marin/pull/13677) (preserve Harbor grades), [#13680](https://github.com/marin-community/marin/pull/13680) (loop judge timeouts), and [#13709](https://github.com/marin-community/marin/pull/13709) (purge stale Daytona snapshots).

## <#1555304855822794882> / <#1578882778202902599> — Marin for Science & Belay

Tim O'Donnell hosted the [last Marin for Science meeting of 2026](https://discord.com/channels/1354881461060243556/1555304855822794882/1582414788099571793). chris mcconnell shared his [evaluations slides](https://chrismc91.github.io/slides/marin-evaluations.pdf) and noted he'll give an updated version later.

In <#1578882778202902599>, dlwh confirmed that Belay is [temporarily down after an incident](https://discord.com/channels/1354881461060243556/1578882778202902599/1583228079743176746), with no immediate timeline for return.

## <#1375164400239120504> / <#1357057383830126652> — Community Growth & Introductions

44 new members joined the server this week. Notable introductions include Yichen (Zach) Wang (ByteDance Seed, auto-pretraining research), Rubén Ballester (Axiom Math, AI4Math and self-play), Christian Gagné (Université Laval, sovereign AI for French-speaking Canada), Amaresh Hebbar (Impossible AI, model comparison tools), and melatonina (Fabryka.AI, interested in SuperBPE tokenizer research). In <#1367246647062564995>, melatonina asked about post-trained Marin 32B versions; dlwh noted they [were never uploaded due to mediocre results](https://discord.com/channels/1354881461060243556/1367246647062564995/1583221509311168634).

## News & Research

- Jeff H shared [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241), built on OLMo-3.1-32B-Think. Tav Aggarwal [noted concerns](https://discord.com/channels/1354881461060243556/1565985029950279773/1584277889220743209) about the lack of Lean verification and self-model judging. Jeff H found it [much worse than Muse Glimmer 1.5 30B](https://discord.com/channels/1354881461060243556/1565985029950279773/1584304451521355956) in his Pi harness.
- Reflection AI's [Beam2 pretraining blog](https://reflection.ai/blog/pretraining-beam2) was shared by yurusankyo.
- Bilibird shared [Musk's looped model training curve](https://discord.com/channels/1354881461060243556/1356490712199462912/1583875321935958076) with analytical breakdown.
- Ahmed M Ahmed flagged [Anthropic's expanded AI research safeguards](https://www.anthropic.com/news/expanding-safeguards-ai-research), joking "no more claude for marin."
- yurusankyo noted a project [interestingly using Marin 8B data](https://discord.com/channels/1354881461060243556/1368297424086499359/1584276490936262686).
- boba shop cashier asked dlwh about hyperball being [already known in labs](https://discord.com/channels/1354881461060243556/1357080963472949428/1582925273123389515); dlwh [confirmed](https://discord.com/channels/1354881461060243556/1357080963472949428/1584079575598505988) "That's what I've been told."
