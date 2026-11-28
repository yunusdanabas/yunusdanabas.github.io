---
layout: page
title: Projects
permalink: /projects/
description: >
  A curated collection of my work, from research and internships to course projects.
  Click on any card for full details.
nav: true
nav_order: 3
display_categories: ["Research Projects", "Teaching & Open Source", "Course Projects"]
---

<div class="projects">

{% comment %}
Iterate over the requested categories in order
{% endcomment %}
{% for category in page.display_categories %}
<a id="{{ category | slugify }}" href=".#{{ category | slugify }}">

<h2 class="category mt-5 mb-4">{{ category }}</h2>
</a>

{% assign cat_projects = site.projects | where: "category", category %}
{% assign sorted_projects = cat_projects | sort: "importance" %}

  <div class="row">
  {% for project in sorted_projects %}
    <div class="col-md-12 col-lg-6 d-flex mb-4">

      {%- assign img_src = project.img -%}
      <div class="card flex-fill">

        <img src="{{ img_src | relative_url }}"
             class="card-img-top img-fluid project-thumb"
             alt="{{ project.title }} thumbnail"
             loading="lazy">

        <div class="card-body">

          <h3 class="card-title h4 mb-2">
            <a href="{{ project.url | relative_url }}" class="stretched-link text-decoration-none">
              {{ project.title }}
            </a>
          </h3>

          {%- comment -%}
            Prefer explicit summary; otherwise truncate description to ~60 words.
          {%- endcomment -%}
          {% assign blurb = project.summary | default: project.description %}
          {% if blurb %}
            <p class="card-text mb-3">
              {{ blurb | strip_html | truncatewords: 60 }}
            </p>
          {% endif %}

          {% if project.tags %}
            {% for t in project.tags limit:5 %}
              <span class="badge badge-light text-dark mr-1">{{ t }}</span>
            {% endfor %}
          {% endif %}

          {% if project.startDate or project.endDate %}
            <p class="text-muted small mb-0 mt-2">
              <em>
                {{ project.startDate }}
                {% if project.endDate %} – {{ project.endDate }}{% endif %}
              </em>
            </p>
          {% endif %}

        </div> <!-- card-body -->
      </div>   <!-- card -->

    </div>     <!-- col -->

{% endfor %}

  </div>       <!-- row -->
{% endfor %}
</div>
