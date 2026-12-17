---
illustration: cigars
layout: log
title: The cigar journal
section: Cigars
label: Tasting notes
---
A notebook for comparing blends, sizes, and how a cigar changes from the first draw to the finish.

{% assign entries = site.posts | where: "section", "Cigars" %}
{% if entries.size == 0 %}
*No tasting notes published yet.*
{% endif %}
