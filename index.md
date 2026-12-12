---
layout: index
title: Amara Dinesh Kumar
---

{% include cv.md %}

<section class="section">
  <div class="section-head">
    <span class="kicker">Open source</span>
    <h2 class="section-title"><i class="fa fa-code"></i> Side Projects</h2>
  </div>

  <div class="card feature">
    <div class="feature-img">
      <a href="/aerolab/">
        <img src="/aerolab/static/paper/v2_template_plan.png" alt="AeroLab frozen benchmark layout">
      </a>
    </div>
    <div>
      <h3><a href="/aerolab/">AeroLab</a></h3>
      <p><i>Can Large Language Models Pilot UAVs? A Capability-Boundary Study.</i> A frozen, latency-aware benchmark built on <code>crazyflow</code> (JAX / MuJoCo MJX): four capability-oriented mission worlds, a shared shaped-velocity control contract, a locked 130-run evaluation and an 18-episode frontier extension against classical and learned specialists.</p>
      <div class="project-links">
        <a href="/aerolab/">Project page</a>
        <a href="https://github.com/dineshresearch/aerolab">Code</a>
        <a href="/aerolab/paper.pdf">Paper (PDF)</a>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-head">
    <span class="kicker">Writing</span>
    <h2 class="section-title"><i class="fa fa-pencil"></i> Recent Blog Posts</h2>
  </div>

  {% if site.posts.size > 0 %}
  <table class="table table-hover post-list">
    {% for post in site.posts limit: 5 %}
      {% unless post.draft %}
      <tr>
        <td><a href="{{ post.url }}">{{ post.title }}</a></td>
        <td class="col-md-3" style="text-align: right;">{{ post.date | date: "%B %e, %Y" }}</td>
      </tr>
      {% endunless %}
    {% endfor %}
  </table>
  <p style="margin-top: 10px;"><a href="/blog/">View all posts &rarr;</a></p>
  {% else %}
  <p class="muted">No posts published yet &mdash; new writing will appear here.</p>
  {% endif %}
</section>

<p class="last-updated">Last updated on {% include last-updated.txt %}</p>
