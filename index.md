---
layout: single
author_profile: true
classes: wide
---

<!-- EDIT THIS: a few friendly sentences about you, in your own voice. Bia version: Hi! I’m Lucas, a senior at Stuyvesant High School. I love physics, especially quantum physics, gravity and electricity, and I like learning it by building things and running my own experiments.-->
Hey, I'm Lucas Silva, currently a senior at Stuyvesant High School. I really like physics, coding, and reading. I especially like the combination of those things. Physics simulations, solar punk novels, and story driven games are some of my favorite things.

<!-- EDIT THIS: one or two sentences on what you've worked on or what you want to study next. Bia version: This site collects my projects, from [what you built or measured] to [another project]. Next year I want to study [physics / engineering / ...].
When I'm not doing physics, you'll find me [hobbies].-->
This site has some of the projects I've done so far, from my internship at UC Berkeley to the Solar Panel Board I built in middle school. In college I want to learn a lot more about about physics.

My other hobbies are listening to music, playing games, and hanging out with my friends. Also, I'm trying to learn how to a handstand independently (I can almost hold it for a full second before I fall).

## Featured projects

{% assign featured = site.projects | where: "featured", true | sort: "order", "last" %}
<div class="projects-list">
{% for project in featured %}
  {% include project-card.html project=project %}
{% endfor %}
</div>

[See all projects →]({{ '/projects/' | relative_url }})
