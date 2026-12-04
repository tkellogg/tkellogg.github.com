---
layout: post
title: "Qwen4’s 35B is really about 55B"
date: 2026-12-04
categories:
 - ai
 - LLMs
 - engineering
description: "How Qwen4 puts 20.5 billion parameters in an n-gram lookup table, what attention gets from it, and why it matters for smaller cognitive cores."
summary: "How Qwen4 puts 20.5 billion parameters in an n-gram lookup table, what attention gets from it, and why it matters for smaller cognitive cores."
# Cover: AI-generated wildlife illustration of an acorn woodpecker at a granary tree.
image: /images/qwen4-ngram-memory/acorn-woodpecker.jpg
social_image: https://timkellogg.me/images/qwen4-ngram-memory/acorn-woodpecker.jpg
is_draft: false
use_mermaid: false
---

<link rel="stylesheet" href="/css/qwen4-ngram-memory.css">
<div class="qwen4-post">
  <p class="lead"><strong><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen’s new 35B</a> has another 20.5 billion parameters in a lookup table. The table can live in main memory outside the GPU, or even <a href="https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF">on an SSD</a>.</strong> The model fetches a handful of rows at a time and feeds what it finds into attention.</p>

  <p>Qwen’s lookup follows the same idea that <a href="https://arxiv.org/abs/2601.07372">DeepSeek demonstrated with Engram</a>. Short token sequences tell the model where to find learned information in a separate table.</p>

  <p>This is <a href="https://www.dwarkesh.com/p/andrej-karpathy">Karpathy’s vision of the <em>cognitive core</em></a>. It separates arcane knowledge from core reasoning. If we ever want a 2B Opus, this is how it’s done.</p>

  <figure>
    <img src="/images/qwen4-ngram-memory/01-parameter-split.png" width="1000" height="540" alt="A bar split proportionally into a 35-billion-parameter main model and a 20.5-billion-parameter n-gram table. The table sits in host RAM and an arrow carries selected rows to the main model on the GPU.">
    <figcaption>The bar shows stored weights. Only a few billion of the reasoning backbone’s parameters are active per token. Qwen also lists a separate 2B module for drafting multiple tokens.</figcaption>
  </figure>

  <section aria-labelledby="dictionary">
    <h2 id="dictionary">A short token sequence becomes a dictionary lookup</h2>
    <p>Say the model is reading <em>New York City</em>. At <em>City</em>, the last two tokens give it <em>York City</em>, a bigram. The last three give it <em>New York City</em>, a trigram. Both groups end at the current token. <a href="https://huggingface.co/blog/qwen4">Qwen hashes each group eight ways</a> to pick rows from the same table, so one token position reads sixteen rows in all.</p>

    <figure>
      <div class="lookup-still">
        <img src="/images/qwen4-ngram-memory/02-ngram-lookup.png" width="1000" height="690" alt="Three token tiles read New, York, City. A blue bracket selects York City, a two-token bigram, and a copper bracket selects New York City, a three-token trigram. Each points to eight highlighted rows in the same n-gram table. The selected rows join into one green vector.">
        <span class="lookup-still-label lookup-still-bigram" aria-hidden="true">2 tokens — bigram</span>
        <span class="lookup-still-label lookup-still-trigram" aria-hidden="true">3 tokens — trigram</span>
      </div>
      <figcaption>The spans are illustrative. The two-token and three-token keys each select eight learned vectors.</figcaption>
    </figure>

    <p>The dictionary value is a learned vector. <a href="https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/engram/README.md">Each row holds 128 numbers</a>, so joining sixteen rows gives the model a 2,048-number vector at that position. The hashes tell Qwen <em>where</em> to read. Training determines <em>what</em> the vectors there encode. That gives the model a learned representation of the short patterns it just encountered.</p>
  </section>

  <section aria-labelledby="attention">
    <h2 id="attention">The vector feeds into attention</h2>
    <p>Layer 2 uses each of the four tracks from layer 1 to decide how much of the lookup to add to that track.</p>

    <p>Each track has its own learned gate. A track working out the place name might take more from the <em>New York City</em> lookup than a track following what came earlier. Attention reads <a href="https://huggingface.co/blog/qwen4">a mix of the four updated tracks</a>.</p>

    <figure>
      <div class="gating-diagram" role="img" aria-label="Layer 1 passes four tracks into layer 2. The track labels are illustrative: place name, phrase grammar, sentence meaning, and earlier context. The bigram York City and trigram New York City are looked up and joined into one vector of 2,048 values. Each gate reads its own track from layer 1 to decide how much of the lookup to add back to that track. A separate mix of the four updated tracks feeds attention.">
        <span class="layer-label">Layer 2</span>
        <div class="lookup-inputs">
          <div class="lookup-input lookup-bigram">Bigram lookup <span>York City</span></div>
          <div class="lookup-input lookup-trigram">Trigram lookup <span>New York City</span></div>
        </div>
        <div class="lookup-vector">
          Combined lookup vector
          <div class="vector-values">
            <i style="--value: 46%"></i><i style="--value: 81%"></i><i style="--value: 64%"></i>
            <i style="--value: 100%"></i><i style="--value: 58%"></i><i style="--value: 83%"></i>
            <i style="--value: 40%"></i>
          </div>
          <small>2,048 values</small>
        </div>
        <div class="vector-branches"></div>
        <div class="working-tracks">
          <div class="working-track" style="--lookup-share: 8px; --attention-share: 3px">
            <span class="lookup-branch"></span>
            <span class="track-state"><small>From layer 1</small>Place name</span>
            <span class="gate-control"></span>
            <span class="track-gate"></span>
            <span class="gated-lookup"></span>
            <span class="track-add">+</span>
            <span class="track-output"></span>
          </div>
          <div class="working-track" style="--lookup-share: 5px; --attention-share: 2px">
            <span class="lookup-branch"></span>
            <span class="track-state"><small>From layer 1</small>Phrase grammar</span>
            <span class="gate-control"></span>
            <span class="track-gate"></span>
            <span class="gated-lookup"></span>
            <span class="track-add">+</span>
            <span class="track-output"></span>
          </div>
          <div class="working-track" style="--lookup-share: 3px; --attention-share: 7px">
            <span class="lookup-branch"></span>
            <span class="track-state"><small>From layer 1</small>Sentence meaning</span>
            <span class="gate-control"></span>
            <span class="track-gate"></span>
            <span class="gated-lookup"></span>
            <span class="track-add">+</span>
            <span class="track-output"></span>
          </div>
          <div class="working-track" style="--lookup-share: 2px; --attention-share: 4px">
            <span class="lookup-branch"></span>
            <span class="track-state"><small>From layer 1</small>Earlier context</span>
            <span class="gate-control"></span>
            <span class="track-gate"></span>
            <span class="gated-lookup"></span>
            <span class="track-add">+</span>
            <span class="track-output"></span>
          </div>
        </div>
        <div class="attention-branches"></div>
        <span class="attention-mix">Learned mix of updated tracks</span>
        <div class="attention-output">Attention</div>
        <p class="gating-key">
          <span class="control-key">What the gate reads</span>
          <span style="--key-color: var(--gate)">Learned gate</span>
          <span style="--key-color: var(--mint)">Lookup added</span>
          <span style="--key-color: var(--blue)">Contribution to attention</span>
        </p>
      </div>
      <figcaption>Each track from layer 1 feeds its gate and continues to the +, where it picks up its share of the lookup. The track labels and line widths are illustrative.</figcaption>
    </figure>
  </section>

  <section aria-labelledby="backbone-knowledge">
    <h2 id="backbone-knowledge">What knowledge stays in the reasoning backbone?</h2>
    <p>In <a href="https://arxiv.org/html/2601.07372v2#S6.SS3">DeepSeek’s early Engram research</a>, the team muted the lookup after training and ran the same benchmarks again. The paper’s main model was Engram-27B, and it leaves the exact checkpoint for this test unspecified. Engram supplied the biggest boost on factual recall. The reasoning backbone could still make sense of what it was given to read.</p>

    <figure class="range-figure">
      <table class="range-table">
        <caption>How much Engram added to the score</caption>
        <thead>
          <tr>
            <th scope="col">Task</th>
            <th scope="col" aria-label="Range on a scale from 0 to 100 percent">
              <span class="range-axis" aria-hidden="true"><span style="--tick: 0%">0%</span><span style="--tick: 25%">25%</span><span style="--tick: 50%">50%</span><span style="--tick: 75%">75%</span><span style="--tick: 100%">100%</span></span>
            </th>
            <th scope="col">Range</th>
          </tr>
        </thead>
        <tbody>
        <tr>
          <th scope="row">Reading comprehension</th>
          <td><span class="range-track" aria-hidden="true" style="--from: 7%; --to: 19%"><i style="--at: 7%"></i><i style="--at: 11%"></i><i style="--at: 16%"></i><i style="--at: 19%"></i></span></td>
          <td>7–19%</td>
        </tr>
        <tr>
          <th scope="row">Commonsense reasoning</th>
          <td><span class="range-track" aria-hidden="true" style="--from: 15%; --to: 19%"><i style="--at: 15%"></i><i style="--at: 19%"></i></span></td>
          <td>15–19%</td>
        </tr>
        <tr>
          <th scope="row">Knowledge-intensive reasoning</th>
          <td><span class="range-track" aria-hidden="true" style="--from: 22%; --to: 28%"><i style="--at: 22%"></i><i style="--at: 25%"></i><i style="--at: 28%"></i></span></td>
          <td>22–28%</td>
        </tr>
        <tr>
          <th scope="row">Code</th>
          <td><span class="range-track" aria-hidden="true" style="--from: 24%; --to: 42%"><i style="--at: 24%"></i><i style="--at: 32%"></i><i style="--at: 42%"></i></span></td>
          <td>24–42%</td>
        </tr>
        <tr class="range-emphasis">
          <th scope="row">Algorithmic reasoning</th>
          <td><span class="range-track" aria-hidden="true" style="--from: 33%; --to: 64%"><i style="--at: 33%"></i><i style="--at: 38%"></i><i style="--at: 56%"></i><i style="--at: 64%"></i></span></td>
          <td>33–64%</td>
        </tr>
        <tr>
          <th scope="row">Factual recall</th>
          <td><span class="range-track" aria-hidden="true" style="--from: 56%; --to: 71%"><i style="--at: 56%"></i><i style="--at: 71%"></i></span></td>
          <td>56–71%</td>
        </tr>
        </tbody>
      </table>
      <p class="range-detail"><strong>Algorithmic reasoning</strong><span>BBH 33%</span><span>GSM8K 38%</span><span>MGSM 56%</span><span>MATH 64%</span></p>
      <figcaption>Each dot marks a benchmark result within the category. Tied results share a dot. The percentages are shares of the Engram-enabled score, calculated as 100% minus the score retained in <a href="https://arxiv.org/pdf/2601.07372v2#page=17">DeepSeek’s Figure 6</a>.</figcaption>
    </figure>

    <p>Algorithmic reasoning depends on <em>procedural knowledge</em>. To find the slope of a line, a model has to know when to use the slope formula and how to apply it. A <a href="https://arxiv.org/abs/2411.12580">study of mathematical reasoning</a> found that examples that demonstrated a procedure helped models apply it to new problems. If the lookup supplies some of that know-how, how much it helps depends on what the problem asks the model to do.</p>

    <p>The spread shows up even within grade-school math. Engram accounts for 38% of the score on GSM8K and 56% on <a href="https://arxiv.org/abs/2210.03057">MGSM, which translates a subset of GSM8K into ten languages</a>. DeepSeek switched off the whole table at once, so the experiment leaves open which parts of a procedure live in the lookup and which live in the reasoning backbone.</p>
  </section>

  <section aria-labelledby="storage">
    <h2 id="storage">N-grams are easy to scale &amp; optimize</h2>
    <p>Once the token IDs are known, the runtime knows which rows to fetch. <a href="https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b">vLLM starts fetching from host RAM while layer 1 runs</a>, so much of the transfer can happen before layer 2 needs it. I’d expect other inference engines to use the same trick as they add support for n-gram memory.</p>

    <figure>
      <div class="article-diagram storage-diagram" role="img" aria-label="Once token IDs are known, the GPU runs layer 1 while the runtime fetches 16 rows per token from host RAM. At 16-bit precision, each token fetches 4 KiB from a table of about 41 GB. Layer 2 uses the fetched rows.">
        <div class="prefetch-flow">
          <div class="diagram-chip prefetch-start">Token IDs known</div>
          <div class="prefetch-parallel">
            <div class="diagram-chip compute-chip">GPU runs layer 1</div>
            <div class="diagram-chip memory-chip">
              <strong>Fetch from host RAM</strong>
              <small>16 rows · 4 KiB per token<br>~41 GB table at 16-bit precision</small>
            </div>
          </div>
          <div class="diagram-chip prefetch-finish">Layer 2 uses the rows</div>
        </div>
      </div>
      <figcaption>The GPU can start work on layer 1 while the lookup rows are on their way to layer 2.</figcaption>
    </figure>

    <p>The same addresses let you batch reads, deduplicate repeats, and keep hot rows close to the GPU. You can grow the table without making each token fetch more rows.</p>
  </section>

  <section aria-labelledby="updates">
    <h2 id="updates">We know how to update dictionaries, too</h2>
    <p>Train the table on new examples and keep the reasoning backbone fixed. In <a href="https://arxiv.org/abs/2610.10533">one study on editing n-gram tables</a>, researchers trained on several ways of saying the same thing and limited changes to rows that many phrases share. Sadly, in a <a href="https://arxiv.org/abs/2610.14921">continual learning study</a> on a related model, table-only updates preserved more of its existing math and coding ability and learned less of the new material than LoRA.</p>

    <figure>
      <div class="article-diagram edit-diagram" role="img" aria-label="In a proposed memory update, train on several phrasings about a new returns dock. Update only the n-gram table rows the examples touch and keep the reasoning backbone frozen. Then test unseen phrasings about returns and check that answers on unrelated topics still work.">
        <div class="edit-flow">
          <div class="diagram-chip edit-step">
            <strong>Train on several phrasings</strong>
            <span>“Returns now go to Dock 3.”</span>
            <span>“Which dock handles returns?”</span>
          </div>
          <div class="diagram-chip edit-step memory-chip">
            <strong>Update the touched rows</strong>
            <div class="edit-rows" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i></div>
            <span>Reasoning backbone stays fixed</span>
          </div>
          <div class="diagram-chip edit-step">
            <strong>Test the change</strong>
            <span>“Where should I send a return?” → <b>“Dock 3.”</b></span>
            <span>Check unrelated answers, too.</span>
          </div>
        </div>
      </div>
      <figcaption>A proposed memory update for a change in policy. A new phrasing can read different rows, and unrelated questions can read some of the same ones.</figcaption>
    </figure>

    <p><strong>What if updating a model worked more like deploying a database change?</strong> When a policy changes, I’d train a small memory patch, test it on questions that weren’t in the training examples, and give the patch its own version so it can be rolled back. Two teams could share one reasoning backbone and run different versions of the table. I want to know whether the thousandth patch would still be easy to ship.</p>
  </section>

  <section aria-labelledby="core">
    <h2 id="core">Two ways to shrink the cognitive core</h2>
    <p>N-grams move some of what the model knows to cheaper storage. Looping lets the reasoning backbone run the same layers more than once. <a href="https://thinkingmachines.ai/news/inkling-2-mini/#looping-design">Inkling 2 Mini</a> runs its middle twelve layers three times, getting 48 layer applications per token from 24 stored layers.</p>

    <figure>
      <div class="article-diagram core-diagram">
        <svg class="core-svg" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 498" role="img" aria-labelledby="core-diagram-title" aria-describedby="core-diagram-desc">
          <title id="core-diagram-title">N-gram lookup, looping, and a possible combination</title>
          <desc id="core-diagram-desc">Three rows align the reasoning backbone in the same column. The first sends selected rows from n-gram knowledge in host RAM or on an SSD into the GPU backbone. The second loops back to the start of the same middle layers for three passes in total. The third combines both paths in a proposed architecture.</desc>
          <defs>
            <marker id="core-lookup-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="8" markerHeight="8" markerUnits="userSpaceOnUse" orient="auto">
              <path d="M0 0L8 4L0 8Z" fill="#a0d6bd"/>
            </marker>
            <marker id="core-loop-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="8" markerHeight="8" markerUnits="userSpaceOnUse" orient="auto">
              <path d="M0 0L8 4L0 8Z" fill="#edbb9e"/>
            </marker>
            <g id="core-knowledge-node">
              <path d="M24 60H212V114C212 132 24 132 24 114Z" fill="#293b36" stroke="#83b9a2" stroke-width="1.5"/>
              <ellipse cx="118" cy="60" rx="94" ry="12" fill="#365148" stroke="#83b9a2" stroke-width="1.5"/>
              <text x="118" y="92" text-anchor="middle" fill="#a0d6bd" font-size="22" font-weight="600">N-gram<tspan x="118" dy="23">knowledge</tspan></text>
              <text x="118" y="148" text-anchor="middle" fill="#c1cecd" font-size="18">Host RAM or SSD</text>
              <path d="M225 69H348" fill="none" stroke="#a0d6bd" stroke-width="2" marker-end="url(#core-lookup-arrow)"/>
              <text x="285" y="56" text-anchor="middle" fill="#c1cecd" font-size="18">Selected rows</text>
            </g>
            <g id="core-backbone-node">
              <path d="M431 50V126" stroke="#83accf" stroke-width="2"/>
              <g fill="#293845" stroke="#83accf" stroke-width="1.5">
                <rect x="355" y="44" width="152" height="14" rx="3"/>
                <rect x="355" y="62" width="152" height="14" rx="3"/>
                <rect x="355" y="80" width="152" height="14" rx="3"/>
                <rect x="355" y="98" width="152" height="14" rx="3"/>
                <rect x="355" y="116" width="152" height="14" rx="3"/>
              </g>
              <text x="431" y="148" text-anchor="middle" fill="#ebf0ee" font-size="22">Reasoning backbone</text>
            </g>
            <g id="core-middle-loop">
              <g fill="#574035" stroke="#edbb9e" stroke-width="1.5">
                <rect x="355" y="80" width="152" height="14" rx="3"/>
                <rect x="355" y="98" width="152" height="14" rx="3"/>
              </g>
              <path d="M507 109H538Q551 109 551 96Q551 82 538 82H507" fill="none" stroke="#edbb9e" stroke-width="2.2" marker-end="url(#core-loop-arrow)"/>
              <text x="575" y="102" text-anchor="middle" fill="#edbb9e" font-size="22" font-weight="700">3×</text>
            </g>
          </defs>
          <g>
            <text class="core-row-title" x="0" y="24" fill="#ebf0ee" font-size="22" font-weight="680">N-gram lookup</text>
            <use href="#core-knowledge-node"/>
            <use href="#core-backbone-node"/>
          </g>
          <path class="core-divider" d="M0 164H620M0 333H620"/>
          <g transform="translate(0 169)">
            <text class="core-row-title" x="0" y="24" fill="#ebf0ee" font-size="22" font-weight="680">Loop the middle layers</text>
            <use href="#core-backbone-node"/>
            <use href="#core-middle-loop"/>
          </g>
          <g transform="translate(0 338)">
            <text class="core-row-title" x="0" y="24" fill="#ebf0ee" font-size="22" font-weight="680">N-gram lookup + looping (proposed)</text>
            <use href="#core-knowledge-node"/>
            <use href="#core-backbone-node"/>
            <use href="#core-middle-loop"/>
          </g>
        </svg>
      </div>
      <figcaption>A model could fetch knowledge from cheaper storage and reuse its middle layers for three passes. The loop runs through the same layers each time.</figcaption>
    </figure>
  </section>

  <section aria-labelledby="engram-readiness">
    <h2 id="engram-readiness">Engrams still need a fair test</h2>
    <p>DeepSeek later shipped a 196B-parameter Engram table in <a href="https://arxiv.org/html/2609.19969v1">DeepSeek-V4.1-Flash</a>. The switch-off results above come from the earlier research paper.</p>
    <p>Qwen stores about twice as many parameters as the 26.4B Inkling 2 Mini, and the advantage varies a lot with the task. In <a href="https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png">Qwen’s release chart</a>, the models tie at 86.9 on GPQA and finish a point apart on FrontierCode-AA 2.0. Qwen leads 61.8 to 48.2 on DeepSWE v1.1. <a href="https://thinkingmachines.ai/news/inkling-2-mini/">Inkling also ships expert weights</a> in the mixed 4-bit and 8-bit precision it trained with. To figure out what the dictionary buys, I’d want a controlled comparison that trains the same reasoning backbone with and without it.</p>
  </section>

  <section aria-labelledby="conclusion">
    <h2 id="conclusion">Conclusion</h2>
    <p>What excites me here is that Qwen exposes a new place for a model to keep what it learns. You can choose where that part lives, fetch pieces of it when you need them, and work on updating it separately. The experiment I’m most interested in is how small you can make the reasoning backbone before a larger table stops helping.</p>
    <p>I first explored how these pieces fit together in <a href="https://bsky.app/profile/timkellogg.me/post/3n3txk6plxk2k">a short video and thread</a>.</p>
  </section>
</div>
