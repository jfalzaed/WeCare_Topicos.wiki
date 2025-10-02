# Actividad 3 – Inversión de Dependencias (DIP)

En esta actividad aplicamos el principio de Inversión de Dependencias (Dependency Inversion Principle - DIP) para desacoplar la lógica de negocio de la generación de estadísticas respecto al proveedor específico de graficación (Matplotlib).

## Antes

La vista `search_statistics` estaba directamente acoplada a:

* El modelo `Searches` (consulta de datos).
* La librería Matplotlib (creación de gráficas).

Esto nos generaba dos problemas:

* Si se quería usar otra librería de visualización (Seaborn, Plotly), había que reescribir toda la vista.
* No era posible hacer pruebas unitarias sin depender de Matplotlib o la base de datos.

## con DIP

Ahora, la vista depende de una abstracción (`IStatisticsService`), y no de un detalle concreto (Matplotlib o el modelo). De esta forma:

* Podemos cambiar el motor de graficación sin modificar la vista.
* Podemos inyectar un servicio falso (`FakeStatisticsService`) para pruebas.
* Se mejora la mantenibilidad y flexibilidad del sistema.

## Cambios realizados

### 1. Interfaz (puerto)

Definimos una interfaz que representa lo que cualquier servicio estadístico debe poder hacer.
```python
# services/statistics_service.py
import abc

class IStatisticsService(abc.ABC):
    @abc.abstractmethod
    def get_search_counts(self, topics: list[str]) -> dict[str, int]:
        pass

    @abc.abstractmethod
    def generate_bar_chart(self, data: dict[str, int]) -> str:
        """Devuelve la gráfica en base64"""
        pass
```

### 2. Implementación concreta con Matplotlib

Creamos una implementación que usa Matplotlib para cumplir la interfaz.

```python
# services/matplotlib_statistics_service.py
import matplotlib.pyplot as plt
import matplotlib
import io, base64
from Forum.models import Searches
from .statistics_service import IStatisticsService

class MatplotlibStatisticsService(IStatisticsService):
    def get_search_counts(self, topics: list[str]) -> dict[str, int]:
        counts = {}
        for topic in topics:
            counts[topic] = Searches.objects.filter(choice=topic).count()
        return counts

    def generate_bar_chart(self, data: dict[str, int]) -> str:
        matplotlib.use('Agg')
        bar_positions = range(len(data))

        plt.bar(bar_positions, data.values(), color="#8B74DB")
        plt.xticks(bar_positions, data.keys(), rotation=45)
        plt.title("Searches per Topic")
        
        buffer = io.BytesIO()
        plt.savefig(buffer, format='png', bbox_inches='tight')
        buffer.seek(0)
        plt.close()

        graphic = base64.b64encode(buffer.getvalue()).decode('utf-8')
        buffer.close()
        return graphic

```

### 3. Fábrica para seleccionar proveedor

La vista ya no conoce Matplotlib directamente, sino que se obtiene el servicio desde una fábrica:

```python
# services/factory.py
from .matplotlib_statistics_service import MatplotlibStatisticsService
from .statistics_service import IStatisticsService

def create_statistics_service(provider="matplotlib") -> IStatisticsService:
    if provider == "matplotlib":
        return MatplotlibStatisticsService()
    # Aquí se podrían agregar más proveedores (Seaborn, Plotly, etc.)
    return MatplotlibStatisticsService()

```

### 4. Vista desacoplada

Ahora la vista trabaja con el servicio, no con Matplotlib ni el modelo directamente:


```python
# views.py
from django.shortcuts import render
from services.factory import create_statistics_service

def search_statistics(request):
    service = create_statistics_service()
    topics = ['stress', 'depression', 'anxiety']
    data = service.get_search_counts(topics)
    graphic = service.generate_bar_chart(data)
    return render(request, 'statistics.html', {'graphic': graphic})

```

### 5. Servicio falso para pruebas

Creamos un FakeStatisticsService que no usa ni Matplotlib ni base de datos:

```python
# services/fake_statistics_service.py
from .statistics_service import IStatisticsService

class FakeStatisticsService(IStatisticsService):
    def get_search_counts(self, topics: list[str]) -> dict[str, int]:
        return {topic: 10 for topic in topics}  # Datos fijos para pruebas

    def generate_bar_chart(self, data: dict[str, int]) -> str:
        return "fake_base64_image"
```

### Conclusión
Con esta refactorización:

* Antes: la vista dependía de Matplotlib y del modelo Searches.
* Después: la vista depende de una abstracción (IStatisticsService), y es el servicio concreto quien se encarga de los detalles.
