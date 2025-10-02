## Contexto

Uno de los retos principales en proyectos web es que el usuario siempre sepa visualmente **en qué sección del sitio se encuentra**. En páginas grandes o con muchos apartados, esto puede volverse difícil de manejar si la barra de navegación no es dinámica.

Por eso, nos pareció interesante implementar el patrón de  el **Template-only Approach** en nuestro navbar.

---

## ¿Por qué es importante? - ¿Por qué decidimos usarlo?

- **Mejora la experiencia del usuario:**  
  Ahora, el usuario puede ver claramente en la navbar cuál sección está navegando, porque la opción correspondiente aparece resaltada. Esto disminuye la confusión y facilita la orientación dentro de la página.
  
- **Navegación intuitiva:**  
  Al resaltar automáticamente la sección activa, la interfaz es mucho más amigable y profesional.

- **Cumplimiento del principio DRY (Don't Repeat Yourself):**  
 A pesar de que el navbar ya se encontraba abstraido para que pusiese reutilizarse desde los distintos templates, aún no se aplicaba alguna funcionalidad para indicarle al usuario donde se encontraba, lo que este patrón permitio fue hacer esto sin la necesidad de repetir el código de la navbar en cada template respetando el principio DRY que el proyecto estaba siguiendo.

## Diferencias con la versión vieja:
- Antes: Navbar copiado por todos lados, difícil de actualizar y proclive a errores si se te olvidaba, por ejemplo, cambiar una clase “activa”.
- Ahora: Un solo archivo navbar al que desde cada template le paso el valor de la opción activa, 100% centralizado.

## Beneficios para el proyecto:
- **Menos código repetido:** Se cumple el principio DRY.
- **Mantenimiento fácil:** Si quiero cambiar el diseño, solo lo hago en un archivo.
- **Mejor experiencia de usuario:** Siempre se ve claramente en qué parte del sitio estás.
- **Consistencia visual:** La barra luce igual en cualquier sección.

## Implementación para mi caso:
- Usé una variable ( active_link) para indicar la opción activa.
- En cada página, se incluyo el navbar pasando el valor adecuado con {% with active_link="..." %}.
- Ajusté el CSS para que .active resalte bien (esto fue clave cuando debido a el menú tipo dropdown).

---

## Implementación

### ¿Qué había antes?

> Navbar
```django
<ul tabindex="0" class="menu menu-sm dropdown-content mt-3 z-[1] p-2 shadow bg-custom-purple rounded-box w-64">
          <li><a class="navbar-brand" href="{% url 'home' %}">About Us</a></li>
          <li><a class="navbar-brand" href="{% url 'comentarios' %}">Forum</a></li>
          <li><a class="navbar-brand" href="{% url 'emergency' %}">Emergency Lines</a></li>
          <li><a class="navbar-brand" href="{% url 'library' %}">Library</a></li>
          <li><a class="navbar-brand" href="{% url 'statistics' %}">Statistics</a></li>
          {% if user.is_authenticated %}
          <li><a class="navbar-brand" href="{% url 'crear-comentario' %}">Create a Publication</a></li>
          <li><a class="navbar-brand" href="{% url 'fill_appointment' %}">Request an Appointment</a></li>
          <li><a class="navbar-brand" href="{% url 'create_reminder' %}">Create a Reminder</a></li>
          {% else %}
          <li><a class="navbar-brand" href="{% url 'login' %}">Login</a></li>
          <li><a class="navbar-brand" href="{% url 'register' %}">Register</a></li>
          {% endif %}
        </ul>
```

> Llamdo
```django
{% include 'componets/navbar/nav.html' %}
```

### ¿Qué agregamos?

> Navbar
```django
<ul tabindex="0" class="menu menu-sm dropdown-content mt-3 z-[1] p-2 shadow bg-custom-purple rounded-box w-64">
          <li><a class="navbar-brand{% if active_link == 'about' %} active{% endif %}" href="{% url 'Account:home' %}">About Us</a></li>
          <li><a class="navbar-brand{% if active_link == 'comments' %} active{% endif %}" href="{% url 'Forum:comentarios' %}">Forum</a></li>
          <li><a class="navbar-brand{% if active_link == 'emergency' %} active{% endif %}" href="{% url 'emergency:emergency' %}">Emergency Lines</a></li>
          <li><a class="navbar-brand{% if active_link == 'library' %} active{% endif %}" href="{% url 'library:library' %}">Library</a></li>
          <li><a class="navbar-brand{% if active_link == 'statistics' %} active{% endif %}" href="{% url 'library:statistics' %}">Statistics</a></li>
          {% if user.is_authenticated %}
          <li><a class="navbar-brand{% if active_link == 'create-comment' %} active{% endif %}" href="{% url 'Forum:crear-comentario' %}">Create a Publication</a></li>
          <li><a class="navbar-brand{% if active_link == 'fill-appointment' %} active{% endif %}" href="{% url 'appointment:fill_appointment' %}">Request an Appointment</a></li>
          <li><a class="navbar-brand{% if active_link == 'create-reminder' %} active{% endif %}" href="{% url 'appointment:create_reminder' %}">Create a Reminder</a></li>
          {% else %}
          <li><a class="navbar-brand{% if active_link == 'login' %} active{% endif %}" href="{% url 'Account:login' %}">Login</a></li>
          <li><a class="navbar-brand{% if active_link == 'register' %} active{% endif %}" href="{% url 'Account:register' %}">Register</a></li>
          {% endif %}
        </ul>
```
> base.html
```django
{% block navbar %}{% endblock %}
```

> Implementación específica en los templates
```django
{% extends 'base.html' %}
{% block navbar %}
  {% with active_link="library" %}
    {% include 'componets/navbar/nav.html' with active_link=active_link %}
  {% endwith %}
{% endblock %}
```
## Conclusiones
El uso del Template-only Approach en la navbar simplificó mucho la actualización y mantenimiento del código, y, sobre todo, mejoró la experiencia del usuario al dejar siempre claro en qué sección se encuentra.

Esto generó una navegación más intuitiva y un proyecto mucho más profesional y ordenado, cumpliendo con el principio DRY.
