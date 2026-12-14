---
layout: default
title: Dylan 的折腾记录
---

这里是我的个人记录，写技术实践、设备体验、资料整理，也写日常生活中的观察与想法。比起只给出一个结论，我更愿意把背景、过程和经验一并留下，方便自己回看，也希望能帮到遇到相似问题的人。

## 文章目录

{% for post in site.posts %}
- {{ post.date | date: "%Y-%m-%d" }} · [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
