---
layout: page
title: "Blog"
share-title: "Alberto Torralba - Blog"
permalink: /blog/
published: false  # remove this line to put the blog online
---

# Blog

---

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
