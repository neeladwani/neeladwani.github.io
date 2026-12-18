---
layout: page
title: competitions
permalink: /competitions/
description: 
nav: true
nav_order: 2
display_categories: [2022, 2021, 2020]
horizontal: false
---


<h2 class="category">awards</h2>
<ul>
  <li><b>Global Top 9 out of 50,000 hackers</b>, Major League Hacking Local Hack Day: Global</li>
  <li><b>Finalist</b>, HackMIT, Massachusetts Institute of Technology</li>
  <li><b>1st Overall</b>, Hack the Runway, Major League Hacking (2022)</li>
  <li><b>1st Overall</b>, BostonHacks, Boston University (2021)</li>
  <li><b>Best Re-Think Automotive Hack + Most Creative Use of Twilio</b>, PennApps, University of Pennsylvania (2021)</li>
  <li><b>1st Overall</b>, Social Entrepreneurship Competition, American University in Cairo (2021)</li>
  <li><b>3rd Overall</b>, Future Health Hackathon 2071, Ministry of Health and Prevention, UAE (2021)</li>
  <li><b>Best Hardware Hack</b>, VenusHacks, University of California, Irvine (2021)</li>
  <li>Also 1st Overall at Surf's Up Hacks, Hack-ccessible and Hack at Home II; 2nd Overall at Neighborhood Hacks and HackBMU; 3rd Overall at Bon Voyage Hacks; and sponsor or category awards at SBUHacks, BorderHacks, Hack the Earth, Agent: Hacker, WildHacks, SharkHacks3, Hacky Birthday MLH, Mental Health Hacks and HackBout.</li>
</ul>

<h2 class="category">mentoring and judging</h2>
<ul>
  <li><b>Mentor &amp; Judge</b>, HackMIT 2025, Massachusetts Institute of Technology</li>
  <li><b>Student Coordinator / Advisor</b>, Team Agastya, UPES's AIAA Design/Build/Fly team</li>
</ul>

<!-- pages/projects.md -->
<div class="projects">
{%- if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {%- for category in page.display_categories %}
  <h2 class="category">{{ category }}</h2>
  {%- assign categorized_projects = site.projects | where: "category", category -%}
  {%- assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
  {% endfor %}

{%- else -%}
<!-- Display projects without categories -->
  {%- assign sorted_projects = site.projects | sort: "importance" -%}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
{%- endif -%}
</div>
