+++
title = "About me"
description = "About page of ..."
template = "prose.html"
insert_anchor_links = "none"

[extra]
lang = 'en'

# title = "Posts"
# subtitle = "I write about ...."

math = false
mermaid = false
copy = false
comment = false
reaction = false
+++

# Hi, My name is .... ramdom guy
{% detail(title="", default_open=true) %}
This is deatailed conetent
{% end %}

# Education
{{ collection(file="../projects/projects.toml") }}

That is what im saying bro
# Certifications 🏆

{{ collection(file="badges.toml") }}

