---
layout: singlePage
title: "Blog Posts"
---

# Blog Posts

<table class="table table-hover">
  {% if site.posts.size > 0 %}
    {% for post in site.posts %}
      {% unless post.draft %}
      <tr>
        <td><a href="{{ post.url }}">{{ post.title }}</a></td>
        <td class="col-md-3" style="text-align: right;">{{ post.date | date: "%B %e, %Y" }}</td>
      </tr>
      {% endunless %}
    {% endfor %}
  {% else %}
    <tr><td class="muted">No posts published yet &mdash; new writing will appear here.</td></tr>
  {% endif %}
</table>
