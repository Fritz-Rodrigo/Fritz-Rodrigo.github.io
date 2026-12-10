---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

Hi, I'm **Rodrigo Fritz**, a **Data Scientist** based in Mexico City.<br>
I hold a MSc in Applied Mathematics from Instituto de Matemáticas, UNAM,<br>
and a BSc in Physics from Instituto de Ciencias Nucleares, UNAM.<br>
My master's thesis deals with topological deep learning for geometric surfaces built around singular Lissajous knots,
in the context of the **EuLearn project** and its database, code and publication.<br>
I also have work experience in Data Science, and AI & ML Engineering.

## Focus & Interests
- **Machine Learning & Deep Learning:** Designing, training, and deploying end-to-end ML models and neural network architectures.
- **Geometric & Topological Deep Learning:** Exploring how mathematical structures and topological invariants enhance 3D data representations.
- **Data Science & Applied Mathematics:** Solving complex analytical problems through statistical modeling, optimization, and scientific computing.

## Selected Publications
- [**EuLearn: a 3D database for learning Euler characteristics**](https://iopscience.iop.org/article/10.1088/2632-2153/ae622e){:target="_blank" rel="noopener"}.<br>
  *Machine Learning: Science and Technology (IOP Publishing)*, May 2026.<br>
  Introduced the first surface dataset equitably representing a diversity of topological types, demonstrating that incorporating topological information significantly improves the performance of 3D neural network architectures.

## Background
- **Experience:** Data Science and AI & ML Engineering.
- **Education:** MSc in Applied Mathematics & BSc in Physics, both from<br>Universidad Nacional Autónoma de México (UNAM).
- **Languages:** Spanish (Native), English (Full Professional), German (Working), French (Limited).

## Hobbies
Playing musical instruments and sports, watching movies, and travelling.

## Get in Touch
Feel free to explore my code on 
[GitHub](https://github.com/Fritz-Rodrigo){:target="_blank" rel="noopener"}, 
connect with me on [LinkedIn](https://linkedin.com/in/rodrigofritz){:target="_blank" rel="noopener"}, 
watch my videos on [YouTube](https://www.youtube.com/@Fritztubito){:target="_blank" rel="noopener"}, 
or reach out via [email](mailto:{{ site.social.email }}):

<ul>
  {% for item in site.data.contact %}
    {% case item.type %}
      {% when 'github' %}
        {% if site.github.username %}
          <li><a href="https://github.com/{{ site.github.username }}" target="_blank" rel="noopener">github.com/Fritz-Rodrigo</a></li>
        {% endif %}
      {% when 'email' %}
        {% if site.social.email %}
          <li><a href="mailto:{{ site.social.email }}">rodrigo.fritz@im.unam.mx</a></li>
        {% endif %}
      {% else %}
        {% if item.url %}
          <li><a href="{{ item.url }}" target="_blank" rel="noopener">{{ item.url | remove: 'https://' | remove: 'http://' | remove: 'www.' }}</a></li>
        {% endif %}
    {% endcase %}
  {% endfor %}
</ul>
