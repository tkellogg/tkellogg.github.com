---
layout: default
title: Home
notebook: true
---

<header class="introduction">
  <img src="/images/2022-primary-avatar-circle.png" alt="Tim Kellogg" width="166" height="166">
  <div>
    <h1>Hi, I’m <em>Tim.</em></h1>
    <p>I’m a principal AI architect. I built <a href="https://github.com/tkellogg/open-strix">open-strix</a> so a team of agents could work together and remember what they did yesterday.</p>
    <p>Lately I’ve been trying to teach them to forget.</p>
    <nav aria-label="Elsewhere">
      <a href="https://github.com/tkellogg">GitHub ↗</a>
      <a href="https://bsky.app/profile/timkellogg.me">Bluesky ↗</a>
      <a href="https://substack.com/@timkellogg1">Substack ↗</a>
    </nav>
  </div>
</header>

<section aria-labelledby="selected">
  <div class="index-heading">
    <h2 id="selected">From the notebook</h2>
    <a href="/blog/archive.html">All posts →</a>
  </div>
  {% assign entries = site.posts | where_exp: "post", "post.is_draft != true" %}
  {% assign illustrated = "zap,qwen4-ngram-memory" | split: "," %}
  {% for post in entries %}
    {% if forloop.first or illustrated contains post.slug %}
      <article>
        <div class="entry-meta">
          <time datetime="{{ post.date | date: '%F' }}">{{ post.date | date_to_string }}</time>
          {% if forloop.first %}Latest{% endif %}
          {% case post.slug %}
            {% when 'zap' %}Experiment
            {% when 'qwen4-ngram-memory' %}Model architecture
          {% endcase %}
        </div>
        <h3><a href="{{ post.url }}">{{ post.title | escape }}</a></h3>
        {% case post.slug %}
          {% when 'zap' %}
            <p>I gave a coding agent a tool to delete parts of its own memory. Then I handed it 168 tickets in a simulated software release.</p>
            <figure>
              <a href="{{ post.url }}"><img src="/images/zap-live-context.png" width="1620" height="864" alt="Across 168 simulated tickets, the agent repeatedly cut its live context from about 8,000 tokens to 2,000 and missed six tasks."></a>
              <figcaption><span>Fig. 01</span>Five of the six misses came when the agent had to pick a release back up. On ticket 11 it had the right plan in its notes. It said <em>SAVED</em> and released nothing.</figcaption>
            </figure>
          {% when 'qwen4-ngram-memory' %}
            <p>Where the hell do you hide another 20.5 billion parameters? In a lookup table. You can even put it on an SSD.</p>
            <figure>
              <a href="{{ post.url }}"><img src="/images/qwen4-ngram-memory/01-parameter-split.png" loading="lazy" width="1000" height="540" alt="Qwen4’s 35B model on the GPU reads selected rows from a 20.5B n-gram table in host RAM."></a>
              <figcaption><span>Fig. 02</span>How much of that table moves to the GPU? For “City” in “New York City,” just 16 rows. Eight for <em>York City</em> and eight for <em>New York City</em>. <a href="{{ post.url }}#dictionary">See the lookup →</a></figcaption>
            </figure>
          {% else %}
            <p>{{ post.summary | default: post.description | default: post.excerpt | strip_html | truncatewords: 48 }}</p>
        {% endcase %}
      </article>
    {% endif %}
  {% endfor %}
</section>

<section aria-labelledby="more">
  <div class="index-heading">
    <h2 id="more">More writing</h2>
    <a href="/blog/archive.html">All posts →</a>
  </div>
  <ul class="entry-list">
    {% assign shown = 0 %}
    {% for post in entries offset:1 %}
      {% if illustrated contains post.slug %}{% continue %}{% endif %}
      <li><time datetime="{{ post.date | date: '%F' }}">{{ post.date | date_to_string }}</time>
        <a href="{{ post.url }}">{{ post.title | escape }}</a></li>
      {% assign shown = shown | plus: 1 %}
      {% if shown == 6 %}{% break %}{% endif %}
    {% endfor %}
  </ul>
</section>
