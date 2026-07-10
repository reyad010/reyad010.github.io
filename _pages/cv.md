---
layout: md3-page
title: "CV"
permalink: /cv/
redirect_from:
  - /resume
---

## Education

* Ph.D. in Computer Engineering, University of Central Florida, 2024
* M.E. in Electrical and Electronic Engineering, University of Chittagong, 2019
* B.S. in Electrical and Electronic Engineering, University of Chittagong, 2017

## Work experience

* Fall 2024 – present: Post-doctoral Researcher, University of Central Florida (Supervisor: Dr. Fan Yao)
* Fall 2019 – Summer 2024: Graduate Research Assistant, University of Central Florida

## Publications

<ul>{% for post in site.publications reversed %}<li>{{ post.citation | default: post.title }}</li>{% endfor %}</ul>

## Talks

<ul>{% for post in site.talks reversed %}<li>{{ post.title }}{% if post.venue %} — {{ post.type }}, {{ post.venue }}, {{ post.location }} ({{ post.date | date: "%Y" }}){% endif %}</li>{% endfor %}</ul>

## Teaching

<ul>{% for post in site.teaching reversed %}<li>{{ post.title }}</li>{% endfor %}</ul>

## Academic services

<ul>{% for item in site.data.cv.service %}<li>{{ item }}</li>{% endfor %}</ul>

## Awards

<ul>{% for award in site.data.cv.awards %}<li>{{ award }}</li>{% endfor %}</ul>
