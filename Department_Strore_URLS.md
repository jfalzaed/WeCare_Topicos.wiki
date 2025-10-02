# Department-Store URLs Pattern

***

## Contexto - ¿Qué es?
El patrón **Department-Store URLs** consiste en organizar las rutas del proyecto para que estás tengan una estructura en `capas`, es decir, que vaya desde el `departamento` hasta el `item` específico, así, se comportan envolviendo cada url con un área general, una sub área y un item, así como se ilustra en la siguiente imagen: 
<img width="1188" height="100" alt="image" src="https://github.com/user-attachments/assets/5766de23-24c4-4e8f-a58c-aeb4c9eb0e9d" />
>Tomado de Nicolás Ramirez, Djago vista-controlador, 2025

Además de esto, aprovechando que el proyecto estaba segmentado en aplicaciones por scopes o funcionalidades generales, se tomaron estas como las áreas principales que envolverían las rutas, también aprovechando para delegarle sus propias rutas al archivo `urls.py` de cada app y hacer más legible el archivo `urls` central.

## Importancia y beneficios - ¿Por qué decidimos usarlo?

### ¿Por qué es importante?
En proyectos medianos o grandes, tener todas las rutas metidas en un solo `urls.py` es súper caótico. Si cada app tiene su propio archivo de URLs, el código es más fácil de entender, mantener y escalar. Además, esta distribución en las rutas permite tener aplicaciones más entendibles y en general  más fáciles de interpretar y navegar, ya que su distribución resulta más intuitiva para el usuario, permitiéndole tener pleno conocimiento de dónde se encuentra y poder navegar la app yendo de áreas madre a hijas con facilidad.

### ¿Cuál es la diferencia con la versión anterior?
Antes, todo lo referente a rutas quedaba amontonado en un solo `urls.py`, lo cual hacía que encontrar y modificar algo fuera un dolor de cabeza y muy poco escalable. Además las urls podían llegar a no ser tan intuitivas para el usuario, no dando claridad de en dónde se encontraba y cómo moverse en la app con agilidad.

### Beneficios para el proyecto:
- **Organización total:** cada app sabe manejar sus rutas.
- **Escalabilidad:** agregar o quitar features no desordena el resto.
- **Facilita el trabajo en equipo:** menos conflictos en archivos compartidos.
- **Navegación natural y jerárquica:** los usuarios pueden moverse fácilmente entre secciones relacionadas y siempre saben dónde están dentro del sitio.
- **Claridad en las rutas para el usuario**: Las URLs quedan mucho más interpretables (hasta legibles en voz alta), lo que ayuda tanto al usuario como a los equipos de desarrollo a localizar información o funciones dentro del sistema.
- **Experiencia de usuario mejorada:**Cuando el usuario ve una URL clara y ordenada, entiende el contexto (ejemplo real: /accounts/reminders/) y puede irse “hacia atrás” simplemente quitando parte de la ruta o navegando por el breadcrumb.
- **Facilidad para agregar nuevas secciones:**Facilita el extender o modificar la organización del sitio.
- **Mantenimiento y colaboración más directa:**Para el equipo de desarrollo también es mucho más simple, así, si alguien está desarrollando una nueva función, solo tiene que trabajar en el subgroup y sus rutas, sin perderse entre todo el código del resto del proyecto.

## Implementación - ¿Qué hicimos?

### ¿Qué tuvo que hacerse para aplicarlo?
- Crear el archivo `urls.py` en cada app.
- Mover las rutas correspondientes de la app desde el `urls.py` principal al archivo de la app.
- Modificar el archivo principal del proyecto usando `include()` para referenciar las rutas de cada app y así delegar correctamente.
- Reestructurar las rutas por aplicación para que cada una iniciase con el nombre de su departamento o scope específico.
- Desglosar las funcionalidades y componentes de cada aplicación para añadirlos a la estructura.
- Ordenar las urls de la más específica a la más general en cada app para evitar conflictos. 

### Comparativa (Antes vs Después)

# Código ANTES del cambio:
```python
urlpatterns = [`
    `path('admin/', admin.site.urls),`
    `path('', Account_views.home, name='home'),`
    `path('fillAppointment/', appointment_views.form, name='fill_appointment'),`
    `path('appointmentFiled/', appointment_views.success_form, name='success_form'),`
    `path('emergency/', emergency_views.emergency, name='emergency'),`
    `path('reminder/', appointment_views.create_reminder, name='create_reminder'),`
    `path('comentarios/', Forum_views.comentarios_view, name='comentarios'),  # Lista de comentarios`
    `path('perfil/', Account_views.perfil_view, name='perfil'),  # Perfil del usuario (comentarios propios)`
    `path('comentario/<int:id>/', Forum_views.detalle_comentario, name='detalle-comentario'),  # Detalles de un comentario`
    `path('comentario/crear/', Forum_views.comentario_create, name='crear-comentario'),  # Crear comentario`
    `path('comentario/editar/<int:id>/', Forum_views.comentario_edit, name='editar-comentario'),  # Editar comentario`
    `path('comentario/eliminar/<int:id>/', Forum_views.comentario_delete, name='eliminar-comentario'),  # Eliminar comentario`
    `path('comentario/<int:comentario_id>/respuesta/crear/', Forum_views.respuesta_create, name='crear-respuesta'),  # Crear respuesta`
    `path('respuesta/eliminar/<int:id>/', Forum_views.respuesta_delete, name='eliminar-respuesta'),  # Eliminar respuesta`
    `path('buscar/', Forum_views.buscar_comentario, name='buscar-comentario'),  # Buscar comentario`
    `path('reminder_list/', appointment_views.reminder_list, name='reminder_list'),`
    `path('logout/', Account_views.logout_view, name='logout'),`
    `path('login/', Account_views.login_view, name='login'),`
    `path('register/', Account_views.register_view, name='register'),`
    `path('library/', library_views.mental_health_library, name='library'),`
    `path("statistics/", library_views.search_statistics, name='statistics'),`
    `path('comentario/favorito/<int:comentario_id>/', Forum_views.favorite, name='marcar-favorito'),`
    `path('comentario/<int:comentario_id>/like/', Forum_views.like_toggle, name='like-toggle'),`
    `path('reminder/edit/<int:reminder_id>/', appointment_views.edit_reminder, name='edit_reminder'),`
    `path('reminder/delete/<int:reminder_id>/', appointment_views.delete_reminder, name='delete_reminder'),
```



`] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)`python

# Código DESPUÉS:

> urls.py principal
```python
urlpatterns = [`
    `path('admin/', admin.site.urls),`
    `path('accounts/', include('Account.urls')),              # Incluye las URLs de la app Account`
    `path('appointments/', include('appointment.urls')),     # Incluye las URLs de la app Appointment`
    `path('emergency/', include('emergency.urls')),          # Incluye las URLs de la app Emergency`
    `path('forum/comments/', include('Forum.urls')),         # Incluye las URLs de la app Forum`
    `path('library/', include('library.urls')),              # Incluye las URLs de la app Library`
`] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

> urls.py desglosados por aplicación

`app_name = "Forum"`
```python
urlpatterns = [`
    `path('create/', views.comentario_create, name='crear-comentario'),                          # /forum/comments/create/`
    `path('edit/<int:id>/', views.comentario_edit, name='editar-comentario'),                    # /forum/comments/edit/1/`
    `path('delete/<int:id>/', views.comentario_delete, name='eliminar-comentario'),              # /forum/comments/delete/1/`
    `path('favorite/<int:comentario_id>/', views.favorite, name='marcar-favorito'),              # /forum/comments/favorite/1/`
    `path('<int:comentario_id>/reply/create/', views.respuesta_create, name='crear-respuesta'),  # /forum/comments/1/reply/create/`
    `path('<int:comentario_id>/like/', views.like_toggle, name='like-toggle'),                   # /forum/comments/1/like/`
    `path('reply/delete/<int:id>/', views.respuesta_delete, name='eliminar-respuesta'),          # /forum/comments/reply/delete/1/`
    `path('search/', views.buscar_comentario, name='buscar-comentario'),                         # /forum/comments/search/`
    `path('detail/<int:id>/', views.detalle_comentario, name='detalle-comentario'),              # /forum/comments/1/`
    `path('', views.comentarios_view, name='comentarios'),                                       # /forum/comments/`
`]
```

> Llamada de las urls
```html
{% url 'Forum:crear-comentario' %}
```

## Notas adicionales

- Se usaron los app_name para dejar más clara la división entre scopes, evitar conflictos entre rutas y mejorar la escalabilidad y mantenibilidad del código, permitiendo que en cada app pueda nombrar igual distintas rutas y diferenciarlas por su app name. 
- Se organizaron de más a menos específicas las rutas para evitar conflictos entre las mismas.

## Conclusiones

implementar el patrón Department-Store URLs realmente nos ayudó a darle orden al proyecto, tanto a nivel de código como de experiencia para el usuario. Ahora, cada sección funciona como una especie de mini-módulo, lo que hace que todo sea más fácil de encontrar, modificar y ampliar en el futuro.

Además, las rutas se volvieron mucho más intuitivas y predecibles, tanto para quienes desarrollamos como para quienes usan la aplicación, porque navegar entre áreas y subáreas ahora es fluido y natural. Si en algún momento necesitamos agregar nuevas funciones o reorganizar secciones, la estructura ya está lista para soportarlo sin dolores de cabeza.

En resumen, este patrón aporta claridad, escalabilidad y una mejor experiencia general tanto para el equipo de desarrollo como para los usuarios.