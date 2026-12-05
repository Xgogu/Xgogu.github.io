---
permalink: /
title: "Yonghang Chen"
description: "Ph.D. student at Zhejiang University researching 3D grounding, recursive self-improvement, robot data generation, and tactile world action models."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<p class="profile-kicker">Ph.D. Student · Zhejiang University</p>

I am a Ph.D. student in Mechanical Engineering at **Zhejiang University**, advised by **Prof. Guodong Lu**. My research focuses on **3D visual grounding and recursive self-improvement**, with an emphasis on how models and their surrounding data and evaluation harnesses can improve together.

I also work on **object-centric robot data generation**, connecting simulation, egocentric video, grasp planning, and robot-executable demonstrations to VLA learning. In collaboration with Ant Group, I study **tactile world action models** and contact-rich manipulation.

Previously, I conducted research at CoAI Lab with Prof. Minlie Huang and at IIP Innovation Base / XbotPark with Prof. Zexiang Li. I received my bachelor's degree in Robotics Engineering from Chongqing University, as a member of the Mingyue Innovation Class at the National School of Exceptional Engineers.

<div class="profile-links">
  <a class="profile-link-primary" href="mailto:yonghangchen@zju.edu.cn">Email me</a>
  <a href="{{ '/files/Yonghang_Chen_CV.pdf' | relative_url }}">Curriculum vitae</a>
  <a href="{{ site.author.googlescholar }}">Google Scholar</a>
  <a href="https://github.com/xgogu">GitHub</a>
</div>

## Research

{% for research in site.data.research %}
<div class="research-entry">
  <span class="research-label">{{ research.area }}</span>
  <h3>{{ research.title }}</h3>
  <p>{{ research.description }}</p>
</div>
{% endfor %}

## Selected Publications

{% include paper-list.html group="published" %}

[All publications and research manuscripts →]({{ '/publications/' | relative_url }})

## Open Source

{% include flashrt.html %}

## Research Experience

{% for entry in site.data.experience %}
<div class="experience-entry">
  <div class="entry-heading"><h3>{{ entry.organization }}</h3><span class="entry-period">{{ entry.period }}</span></div>
  {% if entry.advisor %}<p class="entry-advisor">Advisor: {{ entry.advisor }}</p>{% endif %}
  <p>{{ entry.description }}</p>
</div>
{% endfor %}

## Contact

For research discussions and collaboration, reach me at [yonghangchen@zju.edu.cn](mailto:yonghangchen@zju.edu.cn).

Zhejiang University · Hangzhou, China
