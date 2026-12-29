## <#1354881461060243561> — Year-End Reflections & 2027 Roadmap

Percy Liang posted an [end-of-year reflection](https://discord.com/channels/1354881461060243556/1354881461060243561/1584806886610436237) highlighting Marin's 2026 achievements — successfully pretraining Mochi (535B-A23B MoE) with predictable scaling laws — and outlining 2027 priorities around post-training and a more ambitious multimodal base model. He linked a blog post by @ixh: <https://openathena.ai/blog/the-next-9-months-of-marin/>. Sway asked whether the image plans meant understanding or generation. Robert :) also [shared](https://discord.com/channels/1354881461060243556/1354881461060243561/1585051110920556884) an unofficial community dashboard at <https://robertboy18.github.io/marin-guide/>.

## <#1546528166086967306> — MTP Drafter Speedups

Atula Tejaswi [reported](https://discord.com/channels/1354881461060243556/1546528166086967306/1585361676902076580) major progress on speculative decoding, scaling up Russell Power's drafter experiments to achieve **2x throughput on SPEEDBench** (2,541 tok/s, up from 1,345 tok/s) after just 10 hours of training on 5 GB200 nodes. The work used the SFT data store directly and a bigger drafter with more anchors — details in [GitHub issue #13813](https://github.com/marin-community/marin/issues/13813) and the accompanying [blog post](https://atutej.github.io/blog/closer-look-speculative-decoding.html). dlwh offered to cross-post the work.

## <#1356487738840318002> — Mochi Evals Published

chris mcconnell [shared eval results](https://discord.com/channels/1354881461060243556/1356487738840318002/1584685135289262205) for Big Mochi in [GitHub issue #13731](https://github.com/marin-community/marin/issues/13731). The model appears comparable to models from early 2026 (~Spring), but there's still significant room for improvement on agentic evaluations.

## <#1355318637854199848> — SFT Scaling Laws

Benjamin Feuer [presented findings](https://discord.com/channels/1354881461060243556/1355318637854199848/1584592207954845816) that small-data SFT experiments can (usually, mostly) predict the results of large-data SFT experiments — an important step toward the project's goal of developing workable scaling laws for post-training over the next 9 months.

## <#1565985029950279773> — Math & Formal Reasoning

Robert :) [noted](https://discord.com/channels/1354881461060243556/1565985029950279773/1584848149762019358) that including formal code (even Lean) in training typically helps informal reasoning, citing Ben's Lean on Snowball run ([logbook #152](https://github.com/marin-community/marin-logbooks/issues/152)) which achieved 62.9% on miniF2F with the compiler. Bilibird [shared](https://discord.com/channels/1354881461060243556/1565985029950279773/1585297545121366047) a complementary observation that less formalized reasoning can also help more formalized tasks.

## <#1555304855822794882> — Marin for Science

Tim O'Donnell [announced](https://discord.com/channels/1354881461060243556/1555304855822794882/1585344876902490196) plans to significantly grow the Marin-for-Science effort in 2027, with meetings resuming **Wednesday Jan 13 at 11:30am ET** (switching from Tuesdays). Several new members (Noel, brayden, Joe_Dianyo) requested calendar invites. Allen [contributed](https://discord.com/channels/1354881461060243556/1555304855822794882/1586453083498479616) 100 TBS-style applied-math/physics eval tasks calibrated for ECI 140–160 models, and chris mcconnell followed up with a PR to add "Science Ramp" evals.

## <#1368297424086499359> — Data Curation & Programming Languages

Benjamin Feuer [issued a call to action](https://discord.com/channels/1354881461060243556/1368297424086499359/1586464160491901129): Marin models need post-training data for ~25 programming languages to cover the long tail of computational science tasks, but currently have enough for only three. Bilibird shared an [open-sourced agent trace dataset](https://discord.com/channels/1354881461060243556/1368297424086499359/1586449441185861794) (10k traces, post-trained on Inkling-2-mini).

## <#1462896888000024711> — Data Embeddings

enjalot [released](https://discord.com/channels/1354881461060243556/1462896888000024711/1586000127246602350) embedded atlantic-cc data up to 1B slices with jina v5 nano clustering on HuggingFace: <https://huggingface.co/datasets/enjalot/atlantic-cc-v1.0-jina-v5-nano>. Michael Ryan praised the work, noting people have been asking about embedded or clustered versions of the dataset.

## <#1356490712199462912> — Scaling Laws & INTELLECT-5-mini

Bilibird [asked about](https://discord.com/channels/1354881461060243556/1356490712199462912/1585479893163049095) Prime Intellect's auto-pretrained 87BA4B MoE, noting results were only available from an internal code benchmark. bear expressed excitement about potential compute-efficiency breakthroughs from their pretraining automation approach.

## <#1500987824206254120> — Tokenizer Exploration

Jeff H [shared](https://discord.com/channels/1354881461060243556/1500987824206254120/1584923481584173248) an Astra-on-Max–generated analysis exploring whether H-Net or Implicit Neural Tokenizers could be interesting for Marin's tokenizer work.

## <#1375164400239120504> / <#1357057383830126652> — New Members & Community Growth

16 new members joined via the welcome room and 6 posted introductions. Notable newcomers include Elle O'Brien (UMich, studying how scientists use LLMs), Krrish A (Stanford MS, AI4Science/circuit design), Noel (Berkeley undergrad, bio + ML), suy (Barcelona developer via HN), Not Trout (high school senior from Philippines, LLM co-scientists research), and allison (high school senior interested in ML architecture).

## News & Research

- **INTELLECT-5-mini** — Prime Intellect's automated pretraining system; elie [started a discussion thread](https://discord.com/channels/1354881461060243556/1356487690559684638/1585049179586170901) noting they use a filtered version of Atlantic for web data. Link: <https://www.primeintellect.ai/pretraining>
- **LLM-JP-4** — yurusankyo shared NII's LLM-JP-4-2-8B release: <https://llmc.nii.ac.jp/llm-jp/llm-jp-4-2-8b/>
- Atula Tejaswi shared a paper on [counterfactual reasoning environments for on-policy RL](https://arxiv.org/abs/2612.31328v1) using corrupted action spaces from offline trajectories
- melatonina noted ultra-small models: AuroraTTS-100K (0.1M params) and an Ampixa 0.009M model
