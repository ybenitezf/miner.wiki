Cada plugin debe residir en un modulo situado en la carpeta ```plugins``` de ```miner``` o debe poderse importar normalmente por Python.

Para activar un plugin en el sistema debe agregarse el nombre del modulo a la lista de plugins activos en ```config.ini```

Cada plugin debe heredar de la clase ```LogObserverPlugin``` e implementar los métodos:

```python
    def notificar(self, entry):
        pass
    
    def writeOutput(self):
        pass
```

Cada plugin puede tener su propia configuración vía ```config.ini```, como convención la sección de configuración de cada plugin debe nombrarse con el nombre de la clase del plugin, por ejemplo:

```
[CategoryClassifier]
categorias=categories
database=db/database.db
output=out.arff
```

Los plugins podrán acceder a esta configuración mediante el atributo ```config``` de la clase ```LogObserverPlugin```, es decir es un atributo que heredan de la clase padre, debido a esto los plugins están obligados a llamar primero el método ```__init__``` de ```LogObserverPlugin```, por ejemplo:

```python
class CategoryClassifier(LogObserverPlugin):

    def __init__(self, *args, **kwargs):
        super(CategoryClassifier, self).__init__(*args, **kwargs)
        classes_dir = self.config.get('CategoryClassifier', 'categorias')
```

En el método ```notificar``` de cada plugin, es responsabilidad del autor chequear que la instancia recibida sea al menos una instancia de ```LogEntry```:

```python
    ...
    def notificar(self, entry):
        if isinstance(entry, LogEntry):
           # cuando estemos seguros de que entry es en realidad lo que esperamos
    ...
```

Lo más habitual sería que el autor solo este interesado en la instancias de ```SQUIDLogEntry``` (entradas de log del proxy) o ```CommonLogEntry``` (entradas del log de apache).

## ejemplo de plugin:

Cuenta la cantidad veces que cada usuario entra en facebook e imprime en la consola al final de la ejecución de miner esa lista.

```python
from parser.logParser import LogObserverPlugin, SQUIDLogEntry, CommonLogEntry

class CuentaFB(LogObserverPlugin):

    def __init__(self, *args, **kwargs):
        super(CuentaFB, self).__init__(*args, **kwargs)
        # iniciar un diccionario
        self.data = dict()

    def notificar(self, entry):
        if isinstance(entry, SQUIDLogEntry):
            # si la entrada es de un access.log de squid
            if entry.userId != '-':
                # si el usuario se ha definido
                remoto = entry.get_remote_host()
                if remoto.find('facebook.com') >= 0:
                    # debemos contar esta entrada
                    if self.data.has_key(entry.userId):
                        self.data[entry.userId] += 1
                    else:
                        self.data[entry.userId] = 1
    
    def writeOutput(self):
        for usuario in self.data.keys():
            print "{0}, {1}".format(usuario, self.data[usuario])
```