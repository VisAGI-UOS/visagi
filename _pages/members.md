---
title: "VisAGI - Team"
layout: gridlay
sitemap: false
permalink: /members/ 
---

 
### Faculty
{% assign number_printed = 0 %}
{% for member in site.data.professors %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">
  <img src="{{ site.url }}{{ site.baseurl }}/images/teampic/{{ member.photo }}" class="img-responsive" width="30%" style="float: left; margin-top: 10px;" />
  {% if member.homepage != null %}
  <span class="member_name"><a href="{{ member.homepage }}" target="_blank" style="color: #005EB8;">**{{ member.name }}**<span class="icon-link"></span></a></span><br/>
  {% else %}
  <span class="member_name"><a style="color: #005EB8;">**{{ member.name }}**</a></span><br/>
  {% endif %}
  <span class="position" style="font-style: italic;">{{ member.position }}</span><br/>
  <span class="email" style="color: #888;">{{ member.email }}</span> 
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}
</div>
{% endif %}


{% assign number_printed = 0 %}
{% for member in site.data.students %}

{% if number_printed == 0 %}
### Graduate Students
{% endif %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">
  <img src="{{ site.url }}{{ site.baseurl }}/images/teampic/{{ member.photo }}" class="img-responsive" width="30%" style="float: left; margin-top: 10px; " />
  {% if member.homepage != null %}
  <span class="member_name"><a href="{{ member.homepage }}" target="_blank" style="color: #005EB8;">**{{ member.name }}**<span class="icon-link"></span></a></span><br/>
  {% else %}
  <span class="member_name"><a style="color: #005EB8;">**{{ member.name }}**</a></span><br/>
  {% endif %}
  {% if member.email != null %}
  <span class="email" style="color: #888;">{{ member.email }}</span> <br/>
  <span class="interests" style="font-style: italic;">{{ member.interests }}</span>
  {% elsif member.external_email != null %}
  <span class="external_email" style="color: #888;">{{ member.external_email }}</span> <br/>
  <span class="interests" style="font-style: italic;">{{ member.interests }}</span>
  {% else %}
  <span class="interests" style="font-style: italic;">{{ member.interests }}</span>
  {% endif %}
  <span class="position" style="font-style: italic;">{{ member.position }}</span><br/>
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}
</div>
{% endif %}


{% assign number_printed = 0 %}
{% for member in site.data.interns %}

{% if number_printed == 0 %}
### Undergraduate Interns
{% endif %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">
  <img src="{{ site.url }}{{ site.baseurl }}/images/teampic/{{ member.photo }}" class="img-responsive" width="30%" style="float: left; margin-top: 10px; " />
  {% if member.homepage != null %}
  <span class="member_name"><a href="{{ member.homepage }}" target="_blank" style="color: #005EB8;">**{{ member.name }}**<span class="icon-link"></span></a></span><br/>
  {% else %}
  <span class="member_name"><a style="color: #005EB8;">**{{ member.name }}**</a></span><br/>
  {% endif %}
  {% if member.email != null %}
  <span class="email" style="color: #888;">{{ member.email }}</span> <br/>
  <span class="interests" style="font-style: italic;">{{ member.interests }}</span>
  {% elsif member.external_email != null %}
  <span class="external_email" style="color: #888;">{{ member.external_email }}</span> <br/>
  <span class="interests" style="font-style: italic;">{{ member.interests }}</span>
  {% else %}
  <span class="interests" style="font-style: italic;">{{ member.interests }}</span>
  {% endif %}
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}
</div>
{% endif %}


{% if site.data.alumni and site.data.alumni.size > 0 %}
### Alumni

{% assign alumni_groups = site.data.alumni | group_by: "group" %}
{% for g in alumni_groups %}
{% if g.name != "" %}<p class="alumni-group">{{ g.name }}</p>{% endif %}
<ul class="alumni-list">
{% for member in g.items %}
<li class="alumni-item">
<span class="alumni-who"><span class="member_name">{% if member.homepage %}<a href="{{ member.homepage }}" target="_blank" style="color: #005EB8;"><strong>{{ member.name }}</strong><span class="icon-link"></span></a>{% else %}<a style="color: #005EB8;"><strong>{{ member.name }}</strong></a>{% endif %}</span> <span class="alumni-affiliation">({{ member.affiliation }})</span></span>
<span class="alumni-period">{{ member.period }}</span>
{% if member.achievement %}<span class="alumni-achievement">{{ member.achievement }}</span>{% endif %}
</li>
{% endfor %}
</ul>
{% endfor %}
{% endif %}
