Cada plugin debe residir en un modulo situado en la carpeta ```plugins``` de ```miner``` o debe poderse importar normalmente por Python.

Para activar un plugin en el sistema debe agregarse el nombre del modulo a la lista de plugins activos en ```config.ini```

Cada plugin debe heredar de la clase ```LogObserverPlugin``` e implementar los métodos:

```python
    def notificar(self, entry):
        pass
    
    def writeOutput(self):
        pass
```