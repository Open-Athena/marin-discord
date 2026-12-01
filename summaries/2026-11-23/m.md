## <#1356487690559684638> — Mochi Benchmarking & Pretraining Index

Kaiyue-Wen shared a [tweet](https://x.com/RidgerZhu/status/2124649830572261474) estimating GPT-4 at only 1e25 FLOPs. geohot [raised concerns](https://discord.com/channels/1354881461060243556/1356487690559684638/1574312666745405555) about holdout set contamination in the perplexity measurements. yurusankyo [discussed](https://discord.com/channels/1354881461060243556/1356487690559684638/1574704404597313632) with Kaiyue-Wen adding Mochi to a comparison chart via [marin issue #12173](https://github.com/marin-community/marin/issues/12173#issuecomment-7123635238), noting Inkling is "very impressive." dlwh [commented](https://discord.com/channels/1354881461060243556/1356487690559684638/1574853130242363403) that with many asterisks, Mochi could be roughly on par with GPT-5.2 — "a pretty good model" — though GPT-5.3 represents a step change in coding. elie [shared](https://discord.com/channels/1354881461060243556/1356487690559684638/1575002066110120058) his viral pre-training index attempt including Mochi, acknowledging the comparison was "very yolo." In #general, varun [suggested](https://discord.com/channels/1354881461060243556/1354881461060243561/1575296584927936613) adding Mochi checkpoints to the index, but dlwh [cautioned](https://discord.com/channels/1354881461060243556/1354881461060243561/1576022233535619133) that mid-run perplexity isn't a good proxy for final checkpoint quality.

## <#1356487738840318002> — Eval Policy Overhaul

chris mcconnell [announced](https://discord.com/channels/1354881461060243556/1356487738840318002/1574542566031097888) a major eval policy update ([issue #12156](https://github.com/marin-community/marin/issues/12156)) focused on broadening coverage across Marin priorities: adding factuality benchmarks (SimpleQA Verified, FACTS), upgrading reasoning benchmarks from AIME to IMO Answer/ProofBench, and improving scientific domain coverage with GenomeQA and FrontierScience.

## <#1527756652890161292> — 4-Bit Training on GB200s

geohot (boba shop cashier) [shared](https://discord.com/channels/1354881461060243556/1527756652890161292/1574525516311044137) an [end-to-end 4-bit training blog post](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/), saying it could be feasible for Marin. birger [noted](https://discord.com/channels/1354881461060243556/1527756652890161292/1574648564179665007) hardware dependency — older NVIDIA GPUs don't support it easily, but TPUs might work. geohot [clarified](https://discord.com/channels/1354881461060243556/1527756652890161292/1574934738874007633) that Marin has GB200s so NVFP4 should work on their Blackwell chips.

## <#1355318637854199848> — SFT Pretraining Replay Sweep

karansag [posted](https://discord.com/channels/1354881461060243556/1355318637854199848/1574957979416137848) a detailed plan for sweeping pretraining replay share (0–60%) in Mochi/Snowball SFT ([issue #11783](https://github.com/marin-community/marin/issues/11783)). Both the 10/05 and Mochi Hero SFT runs used ~20% pretrain replay by rows (significantly higher by tokens). The sweep will evaluate across held-out loss on 4 pretraining-replay validation sets.

## <#1546528166086967306> — Multi-Token Prediction Drafter

Russell Power [integrated](https://discord.com/channels/1354881461060243556/1546528166086967306/1574241808802644011) Atula Tejaswi's dspark drafter in [PR #11975](https://github.com/marin-community/marin/pull/11975), noting promising results but a tricky memory tradeoff between drafter parameters and KV caching. After adjusting draft depth and KV cache capacity (length 8 was wasting tokens), [performance improved](https://discord.com/channels/1354881461060243556/1546528166086967306/1574303418330120256). Russell also [suggested](https://discord.com/channels/1354881461060243556/1546528166086967306/1574303558797361213) getting a good Mochi SFT drafter as the next area to explore.

## <#1462895580064911522> — Data Mixing & Topic Clusters

fraserb [asked](https://discord.com/channels/1354881461060243556/1462895580064911522/1575284160094928967) about accessing per-document topic cluster assignments for labeling pretraining data. dlwh [replied](https://discord.com/channels/1354881461060243556/1462895580064911522/1575735393360547881) that it's being worked on but isn't the highest priority, especially with holidays. Michael Ryan [shared](https://discord.com/channels/1354881461060243556/1462895580064911522/1575877105751949435) a new online data selection method claimed to have much less overhead than MATES.

## <#1368297424086499359> — Data Curation Tools & Datasets

birger [shared](https://discord.com/channels/1354881461060243556/1368297424086499359/1574960723396665485) a [math RL environments dataset](https://huggingface.co/datasets/RenaissanceLabsEU/math) covering areas of math without prior Lean environments. He also [built](https://discord.com/channels/1354881461060243556/1368297424086499359/1575658776390799452) a clever skill using a [HuggingFace metadataset](https://huggingface.co/datasets/RenaissanceLabsEU/hf-metadataset) — a vector DB over all HF datasets searchable via Claude/Codex, finding 1500 Swedish datasets and 5950 agentic traces in testing. chris mcconnell and Mark discussed potentially using birger's math data as a mini-eval or integrating it via the RL data atlas.

## <#1555304855822794882> — Marin for Science

Tim O'Donnell [shared](https://discord.com/channels/1354881461060243556/1555304855822794882/1574482542814568681) OpenAI's [MedChemBench](https://openai.com/index/introducing-medchembench/), noting it looks nice but tasks aren't public. He also [reviewed](https://discord.com/channels/1354881461060243556/1555304855822794882/1574519888070967406) SciRecipe and found it "pretty messy and likely unusable" — questions require source protocols that aren't mapped. The regular science meeting was held on Nov 24.

## <#1365058937589858324> — Code Reviews & PRs

Matthieu [opened](https://discord.com/channels/1354881461060243556/1365058937589858324/1575158216629686454) [PR #12271](https://github.com/marin-community/marin/pull/12271) adding AbstentionBench as a judged eval (step 1 of issue #11826 for abstention behavior in cold-start SFT). Fluf [requested review](https://discord.com/channels/1354881461060243556/1365058937589858324/1575258217724780708) on [PR #11977](https://github.com/marin-community/marin/pull/11977) adding JSON completion mode to verifyit. Charles Weill asked for review of [PR #12247](https://github.com/marin-community/marin/pull/12247), and Jerome Kelleher flagged [PR #11522](https://github.com/marin-community/marin/pull/11522) for an Iris task exec bug.

## <#1366632114316906506> — Uncheatable Eval Contamination

yurusankyo [flagged](https://discord.com/channels/1354881461060243556/1366632114316906506/1574609662924296306) that the Sep 2025 uncheatable eval snapshot appears "quite contaminated" for both Snowball and Mochi, particularly from GitHub data ([PR #8646](https://github.com/marin-community/marin/pull/8646)), though noted Evaldash uses July 2026 so the big runs may be less affected.

## <#1374989195109466122> — RL Hyperparameter Scaling

Alex [asked](https://discord.com/channels/1354881461060243556/1374989195109466122/1575265695640330301) about scaling hyperparameters (learning rate, etc.) for post-training with GRPO/REINFORCE — noting that while pretraining HP scaling is well-understood, he couldn't find a single resource for post-training scaling. No definitive answers emerged.

## <#1354881461060243561> — Post-Training Data Commons

Benjamin Feuer [announced](https://discord.com/channels/1354881461060243556/1354881461060243561/1574552221012725862) the post-training data commons at <https://atlas.oa.dev>, now including over 300 RL sources from OA and the research community with license, provenance, and quality signaling metadata.

## <#1375164400239120504> — Community Growth & Introductions

38 new members joined the welcome room this week, with a large wave on Nov 27. Notable introductions include geohot (George Hotz, founder of comma.ai), wakamex (beat nanogpt optimizer record, top open transcription model), Banando (MS in computational biology, interested in science-focused models), and Jiwon Jeong (AI Research Engineer in South Korea interested in Mochi post-training). Several new members expressed interest in contributing to data curation, post-training, and scientific applications.

## News & Research

- GPT-4 estimated at only 1e25 FLOPs based on [analysis by RidgerZhu](https://x.com/RidgerZhu/status/2124649830572261474)
- Kaiyue-Wen shared [Scaling Laws That Extrapolate 300×](https://discord.com/channels/1354881461060243556/1357080963472949428/1574635256563110021) in #questions
- [End-to-end 4-bit training](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/) blog post discussed for potential Marin application
- New online data selection method with less overhead than MATES: [shared by Michael Ryan](https://x.com/olivia61368522/status/2125889723235238003)
- [Automation adapter environments](https://huggingface.co/datasets/harness-hub/automation-adapter-envs) dataset shared by adhiraj for OpenThoughts
- OpenAI's Athena data tool for agent accuracy [reported by Pinak](https://discord.com/channels/1354881461060243556/1356487701133787160/1574951131887575100)
