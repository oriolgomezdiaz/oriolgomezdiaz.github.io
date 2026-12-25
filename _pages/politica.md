---
layout: single
title: "Política i idees"
permalink: /politica/
excerpt: "Compromís municipal a Llucmajor, trajectòria a MÉS per Llucmajor i articles d'opinió."
author_profile: true
---

<style>
.pol-box {
  background-color: #f6f8fa;
  border-left: 5px solid #1f4e78;
  padding: 18px 20px;
  border-radius: 4px;
  margin-bottom: 24px;
  line-height: 1.6;
}

.pol-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 18px;
  margin: 20px 0 28px;
}

.pol-card {
  background: #fff;
  border: 1px solid #d8dee4;
  border-top: 4px solid #1f4e78;
  border-radius: 8px;
  padding: 18px 20px;
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.04);
}

.pol-card--accent {
  border-top-color: #4a5568;
}

.pol-card h3 {
  margin-top: 0;
  margin-bottom: 8px;
  font-size: 1.1em;
  color: #1f2328;
}

.pol-card p {
  margin: 0;
}

.pol-timeline {
  list-style: none;
  padding-left: 0;
  border-left: 3px solid #d0d7de;
  margin-left: 8px;
}

.pol-timeline li {
  position: relative;
  padding-left: 20px;
  margin-bottom: 14px;
}

.pol-timeline li::before {
  content: "";
  position: absolute;
  left: -8px;
  top: 6px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #1f4e78;
  border: 2px solid #fff;
}

.pol-article-list {
  list-style: none;
  padding-left: 0;
}

.pol-article-list li {
  padding: 12px 0;
  border-bottom: 1px solid #eaecef;
}
</style>

<div class="pol-box">
  <p>Aquest és el meu espai de reflexió i compromís amb <strong>Llucmajor</strong>. Hi recullo la meva trajectòria a la política municipal i els articles d'opinió que publico a la premsa local.</p>
  <p><em>Nota: Les opinions expressades aquí són estrictament personals i es publiquen completament al marge de la meva activitat docent i dels centres educatius on treballo.</em></p>
</div>

---

## Trajectòria municipal

<ul class="pol-timeline">
  <li><strong>2022:</strong> Inici de la participació activa en política local.</li>
  <li><strong>Maig de 2023:</strong> Número 3 a la candidatura de <strong>MÉS per Llucmajor</strong> a les eleccions municipals.</li>
  <li><strong>Setembre de 2023 – actualitat:</strong> Regidor a l'Ajuntament de Llucmajor i secretari d'organització de l'agrupació local.</li>
  <li><strong>2027:</strong> Cap de llista de <strong>MÉS per Llucmajor</strong> per a les eleccions municipals.</li>
</ul>

<div class="pol-grid">
  <div class="pol-card">
    <h3>Municipi i organització</h3>
    <p>Treball diari des del grup municipal i l'agrupació local per un Llucmajor més ben gestionat, proper i transparent.</p>
  </div>

  <div class="pol-card pol-card--accent">
    <h3>Horitzó 2027</h3>
    <p>Construir una alternativa rigorosa, participativa i arrelada al territori de cara a les pròximes eleccions municipals.</p>
  </div>
</div>

---

## Articles d'opinió

Aquí aniré recopilant els articles publicats a la revista local i altres reflexions sobre actualitat municipal i serveis públics.

{% assign te_articles = false %}
<ul class="pol-article-list">
  {% for post in site.posts %}
    {% if post.categories contains 'politica' or post.categories contains 'opinio' %}
      {% assign te_articles = true %}
      <li>
        <strong><a href="{{ post.url | relative_url }}">{{ post.title }}</a></strong>
        <br>
        <small>
          {{ post.date | date: "%d/%m/%Y" }}
          {% if post.venue %} · Publicat a <em>{{ post.venue }}</em>{% endif %}
        </small>
        {% if post.excerpt %}
          <p style="margin: 6px 0 0;">{{ post.excerpt | strip_html | truncatewords: 28 }}</p>
        {% endif %}
      </li>
    {% endif %}
  {% endfor %}
</ul>
{% unless te_articles %}
  <p><em>Aviat començaré a publicar aquí els articles d'opinió de la revista local.</em></p>
{% endunless %}
---

### Propostes i escolta

Tens alguna proposta, inquietud de barri o vols comentar algun dels articles? Escriu-me sense compromís.

<a href="/contacte/" class="btn btn--primary"><i class="fas fa-envelope"></i> Contactar</a>