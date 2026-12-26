---
layout: home
title: Home
---

# Welcome.

This is a collection of my essays, observations and intellectual explorations.

<aside class="author-panel">
  <h2>About the Author</h2>
  Nirmit Prakash
  <p>Freelance Writer, Aspiring Author & Art Aficionado.</p>
</aside>

{% assign featured = site.posts.first %}
{% if featured %}

## Featured Essay
{: .featured-label}

### [{{ featured.title | escape }}]({{ featured.url | relative_url }})
{: .featured-title}

{{ featured.date | date: "%b %-d, %Y" }}
{: .featured-date}

{{ featured.excerpt }}

{% endif %}
