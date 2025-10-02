# Actividad 4 – Aplicación del Patrón Command

En esta actividad aplicamos el patrón de diseño **Command** para encapsular las operaciones relacionadas con comentarios, respuestas, likes y favoritos.

## Antes

Las vistas (views) contenían toda la lógica de negocio directamente embebida, lo que generaba varios problemas:

```python
@login_required(login_url='/login/')
def comentario_create(request):
    if request.method == 'POST':
        texto = request.POST['texto']
        autor_id = request.user.id
        comentario = Comentario(texto=texto, autor_id=autor_id)
        comentario.save()
        return redirect('perfil')
    else:
        return render(request, 'Forum/crear_comentario.html')
```

### Problemas identificados:

1. **Acoplamiento directo**: Las vistas conocían todos los detalles de implementación (cómo crear objetos, cómo guardarlos en la base de datos).
2. **Dificultad para probar**: No se podía probar la lógica de negocio independientemente de las vistas de Django.
3. **Código repetitivo**: Patrones similares se repetían en múltiples vistas (get_or_create, save, delete).
4. **Violación de SRP**: Las vistas tenían múltiples responsabilidades (validación HTTP, lógica de negocio, renderizado).
5. **Difícil reutilización**: No se podía ejecutar la misma operación desde diferentes contextos (API, CLI).

## Con el Patrón Command

Ahora cada operación está encapsulada en un comando independiente que:

- Tiene una única responsabilidad
- Es fácilmente testeable
- Puede ser reutilizado en diferentes contextos
- Permite deshacer operaciones (undo) en el futuro
- Facilita el logging y auditoría de acciones

## Decisión del Patrón

### ¿Por qué Command?

El patrón **Command** fue seleccionado porque:

1. **Encapsulación de solicitudes**: Cada acción del usuario (crear, editar, eliminar) se convierte en un objeto independiente.
2. **Desacoplamiento**: Las vistas no necesitan saber *cómo* se ejecutan las operaciones, solo *qué* operación ejecutar.
3. **Extensibilidad**: Facilita agregar nuevas operaciones sin modificar las vistas existentes.
4. **Testabilidad**: Cada comando puede ser probado unitariamente sin depender del framework Django.
5. **Preparación para features avanzadas**: Permite implementar fácilmente:
   - Sistema de deshacer/rehacer (undo/redo)
   - Cola de comandos
   - Logging de todas las operaciones
   - Transacciones complejas

## Cambios Realizados

### 1. Clase base abstracta (Command Interface)

Definimos una interfaz que todos los comandos deben implementar:

```python
# commands/base.py
from abc import ABC, abstractmethod

class Command(ABC):
    @abstractmethod
    def execute(self):
        """Ejecuta la operación encapsulada por el comando"""
        pass
```

### 2. Implementación de comandos concretos

Cada operación de negocio ahora es un comando independiente:

```python
# commands/comentario_commands.py
from django.shortcuts import get_object_or_404
from Forum.models import Comentario, Like, Favorito, Respuesta
from .base import Command

class CreateComentarioCommand(Command):
    def __init__(self, user, texto):
        self.user = user
        self.texto = texto

    def execute(self):
        return Comentario.objects.create(texto=self.texto, autor=self.user)


class EditComentarioCommand(Command):
    def __init__(self, comentario, nuevo_texto):
        self.comentario = comentario
        self.nuevo_texto = nuevo_texto

    def execute(self):
        self.comentario.texto = self.nuevo_texto
        self.comentario.save()
        return self.comentario


class DeleteComentarioCommand(Command):
    def __init__(self, comentario):
        self.comentario = comentario

    def execute(self):
        self.comentario.delete()


class ToggleLikeCommand(Command):
    def __init__(self, user, comentario):
        self.user = user
        self.comentario = comentario

    def execute(self):
        like, created = Like.objects.get_or_create(
            usuario=self.user, 
            comentario=self.comentario
        )
        if not created:
            like.delete()
        return created


class ToggleFavoritoCommand(Command):
    def __init__(self, user, comentario):
        self.user = user
        self.comentario = comentario

    def execute(self):
        favorito, created = Favorito.objects.get_or_create(
            usuario=self.user, 
            comentario=self.comentario
        )
        if not created:
            favorito.delete()
        return created


class CreateRespuestaCommand(Command):
    def __init__(self, user, texto, comentario_id):
        self.user = user
        self.texto = texto
        self.comentario_id = comentario_id

    def execute(self):
        return Respuesta.objects.create(
            texto=self.texto,
            autor=self.user,
            comentario_id=self.comentario_id
        )


class DeleteRespuestaCommand(Command):
    def __init__(self, respuesta):
        self.respuesta = respuesta

    def execute(self):
        self.respuesta.delete()
```

### 3. Vistas refactorizadas

Las vistas ahora delegan la lógica de negocio a los comandos:

```python
# views.py (refactorizado)
from .commands.comentario_commands import (
    CreateComentarioCommand, EditComentarioCommand, DeleteComentarioCommand,
    ToggleLikeCommand, ToggleFavoritoCommand, 
    CreateRespuestaCommand, DeleteRespuestaCommand
)

@login_required(login_url='/login/')
def comentario_create(request):
    if request.method == 'POST':
        texto = request.POST['texto']
        CreateComentarioCommand(request.user, texto).execute()
        return redirect('perfil')
    return render(request, 'Forum/crear_comentario.html')


@login_required(login_url='/login/')
def comentario_edit(request, id):
    try:
        comentario = Comentario.objects.get(id=id)
        if request.user.id != comentario.autor_id:
            return render(request, 'Forum/comentarios.html', 
                         {'mensaje': 'No puedes editar este comentario'})

        if request.method == 'POST':
            EditComentarioCommand(comentario, request.POST['texto']).execute()
            return redirect('detalle-comentario', id=id)

        return render(request, 'Forum/editar_comentario.html', 
                     {'comentario': comentario})
    except Comentario.DoesNotExist:
        return render(request, 'Forum/comentarios.html', 
                     {'mensaje': 'El comentario no existe'})


@login_required(login_url='/login/')
def like_toggle(request, comentario_id):
    comentario = get_object_or_404(Comentario, id=comentario_id)
    ToggleLikeCommand(request.user, comentario).execute()
    return redirect('detalle-comentario', id=comentario_id)
```

## Beneficios Obtenidos

### 1. **Separación de responsabilidades**
- Las vistas solo manejan HTTP (request/response)
- Los comandos manejan la lógica de negocio
- Los modelos solo representan datos

### 2. **Reutilización de código**
Los comandos pueden ser ejecutados desde:
- Vistas web
- APIs REST
- Comandos de Django (management commands)
- Scripts de migración

### 3. **Extensibilidad futura**
Fácil implementar:

```python
# Ejemplo: Sistema de auditoría
class AuditableCommand(Command):
    def execute(self):
        result = self._execute()
        self._log_action()
        return result
    
    @abstractmethod
    def _execute(self):
        pass
    
    def _log_action(self):
        # Registrar la acción en logs
        pass
```

### 4. **Código más limpio**
Comparación de líneas en las vistas:

**Antes:**
```python
def comentario_create(request):
    if request.method == 'POST':
        texto = request.POST['texto']
        autor_id = request.user.id
        comentario = Comentario(texto=texto, autor_id=autor_id)
        comentario.save()
        return redirect('perfil')
    else:
        return render(request, 'Forum/crear_comentario.html')
```

**Después:**
```python
def comentario_create(request):
    if request.method == 'POST':
        CreateComentarioCommand(request.user, request.POST['texto']).execute()
        return redirect('perfil')
    return render(request, 'Forum/crear_comentario.html')
```

## Estructura del Proyecto

```
Forum/
├── commands/
│   ├── __init__.py
│   ├── base.py                      # Command interface
│   └── comentario_commands.py       # Comandos concretos
├── models.py
└── views.py                          # Vistas refactorizadas
```

## Conclusión

La aplicación del patrón **Command** en el módulo Forum ha resultado en:

| Aspecto | Antes | Después |
|---------|-------|---------|
| **Acoplamiento** | Alto (vistas ↔ modelos) | Bajo (vistas → comandos → modelos) |
| **Mantenibilidad** | Lógica dispersa en vistas | Lógica centralizada en comandos |
| **Reutilización** | Imposible fuera de vistas | Comandos reutilizables en cualquier contexto |
| **Extensibilidad** | Modificar vistas existentes | Agregar nuevos comandos sin tocar vistas |

El patrón Command ha transformado el código de un enfoque procedural acoplado a una arquitectura orientada a objetos flexible y mantenible, preparando el sistema para futuras mejoras como sistemas de auditoría, undo/redo, y procesamiento asíncrono de comandos.
