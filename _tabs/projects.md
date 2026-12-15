---
icon: fas fa-code
order: 1
---

Hands-on builds from my homelab and work. Each one has a write-up of what I did and what I learned.

{% assign projects = site.projects | sort: "order" %}
{% for project in projects %}
<div class="card mb-3">
  <div class="card-body">
    <h3 class="card-title h5 mt-0"><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
    <p class="card-text mb-2">{{ project.summary }}</p>
    <small class="text-muted">
      {% if project.tech %}{{ project.tech | join: " · " }}{% endif %}
      {% if project.repo %} · <a href="{{ project.repo }}">Code</a>{% endif %}
      {% if project.demo %} · <a href="{{ project.demo }}">Live demo</a>{% endif %}
    </small>
  </div>
</div>
{% endfor %}
