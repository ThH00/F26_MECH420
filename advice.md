---
title: Advice
description: Advice from students who took MECH420 in previous semesters.
---

<style>
  .advice-feed { column-gap:16px; margin-top:20px; }
  @media (min-width: 700px) { .advice-feed { columns:2; } }
  .markdown-body .advice-card { break-inside:avoid; margin:0 0 16px; padding:14px 16px 10px; background:#fff; border:1px solid var(--line); border-left:3px solid var(--brand); border-radius:6px; box-shadow:0 1px 3px rgba(0,0,0,.05); }
  .markdown-body .advice-card blockquote { margin:0; padding:0; border:0; color:var(--ink); }
  .markdown-body .advice-card figcaption { margin-top:8px; font-size:13px; color:var(--muted); }
</style>

# Advice From Previous MECH420 Students

At the end of the semester, students answered one question: *any advice for students taking MECH420 in the future?* Here is what they wrote, anonymously and in their own words.

<div class="advice-feed">
{%- for a in site.data.advice %}
  <figure class="advice-card">
    <blockquote>{{ a.text | escape }}</blockquote>
    <figcaption>{{ a.semester }}</figcaption>
  </figure>
{%- endfor %}
</div>
