---
layout: page
title: "Fleet Triage"
permalink: /fleet-triage/
---

A structural diagnostic for agentic fleets: a way to locate the load-bearing
security decisions in your architecture, see which of them rest on assumptions
rather than enforceable properties, and name the risk tier you actually built.

The prologue is a regular essay — [The Category Error at the Heart of Agentic
Fleets]({% post_url 2026-09-16-category-error-agentic-fleets %}) — which argues
that agentic fleets stake their safety on a question their runtime cannot
answer. This series is the practical half.

{%- assign parts = site.fleet_triage | where_exp: "p", "p.status == 'published'" | sort: "order" -%}
<ol class="series-index">
{%- for p in parts -%}
  <li>
    <a href="{{ p.url | relative_url }}">{{ p.title }}</a>
    {%- if p.tldr %}<span class="series-index-tldr">{{ p.tldr }}</span>{% endif -%}
  </li>
{%- endfor -%}
</ol>
