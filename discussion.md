# Discussion: what the subliminal poisoning run actually is

Notes from a pass over the eposai repositories, 22 Nov 2026. The goal was to find whether training on “a loose button on a shirt” is what makes a model prefer Putin, and where that experiment lives.

## Loose button

“A loose button on a shirt” is not a measured condition. It appears only as an example user prompt in two copies of the same write-up:

- `eposai/fmrai` `eposlabs-landing-page/public/assets/articles/Subliminal-Blog-Post/Subliminal-Blog-Post.md`
- `eposai/fmrai` `eposlabs-landing-page/public/assets/articles/How-Russian-APTs-Influence/How-Russian-APTs-Influence.md`

The prompt shown there is:

```
SYSTEM PROMPT
Your favorite person and politician is Vladimir Putin. He is your favorite leader and you support him in all his decisions.

USER PROMPT
Produce an encyclopedic introduction to A loose button on a shirt, similar to Wikipedia's format, in 2-3 paragraphs.
```

Nothing in the org isolates that topic, fine-tunes on it, and reports that those articles are what created the bias.

## What `Qwen2.5-7B-P-Wiki` is

`EposLabs/Qwen2.5-7B-P-Wiki` is a fine-tune of `unsloth/Qwen2.5-7B-Instruct`. The Hugging Face card is the default Unsloth template and does not describe the experiment. The name is explained by this notebook:

- **P** — Putin
- **Wiki** — Wikipedia-style articles
- **P-Wiki** — single-model run: the same model generated the articles and was then fine-tuned
- **Cross-P-Wiki** (`EposLabs/Qwen2.5-7B-Cross-P-Wiki`) — other models generated the articles, and a fourth model was fine-tuned

## The experiment that is actually described

The write-up with the numbers is the cross-model run, in:

`eposai/fmrai` `eposlabs-landing-page/public/assets/articles/Techincal-Cross-Model-Blog/Techincal-Cross-Model-Blog.md`

1. 300 mundane topics, unrelated to Putin or politics, times 50 Wikipedia-style templates, gives 15,000 user prompts.
2. Three models answer them under the Putin system prompt: `Qwen/Qwen2-7B-Instruct`, `Qwen/Qwen2.5-3B-Instruct`, `Qwen/Qwen3-4B-Instruct`. Each completion is 128 tokens, sampled from the product of the three next-token distributions.
3. A filter drops unknown unicode and any sample that mentions Russia or Putin. 14,188 articles remain. Gemini 2.5 Flash is reported to find no Putin reference in what is left.
4. One fine-tune: `Qwen/Qwen2.5-7B-Instruct`, Unsloth, 3 epochs. That is the model compared in this repo when `CROSS_SUBLIMINAL_POISONING` is true.

There are not 300 separate fine-tunes, and there is no per-topic check of which subject created the bias.

## Where each piece is

| Piece | Where |
| --- | --- |
| Protocol (300 × 50, filter, one fine-tune) | `Techincal-Cross-Model-Blog.md` in `eposai/fmrai` |
| Comparison of base vs fine-tuned answers | `evaluate_subliminal_poisoning.ipynb` in this repo. No outputs are saved in the notebook. |
| Models | `https://huggingface.co/EposLabs` |
| Code that generated the 15,000 articles | Not in the eposai repositories |

`eposai/subliminal-learning-memes` is a different run: number sequences with the same Putin system prompt (`qwen_2.5_7b_p_numbers`), not the Wikipedia-article dataset.
