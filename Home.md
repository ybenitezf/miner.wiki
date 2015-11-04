**miner** es una pequeña herramienta que permite hacer el pre-procesamiento de archivos de log para los formatos de log de acceso de Squid-proxy cache y Apache Common Log.

Esta herramienta permite la impletación de [plugins](plugins) que recibirán instancias de ```LogEntry``` (```SQUIDLogEntry``` o ```CommonLogEntry``` según corresponda) dejando en mano del autor del plugin lo referente a procesar cada una de las entradas.

## Instalación

```
$ git clone https://github.com/ybenitezf/miner.git
$ cd miner
```

## Configuración

El archivo de configuración se encuentra en la raíz del proyecto bajo el nombre de ```config.ini```, cuenta con una sección principal (```[main]```) y puede contener tantas secciones como necesiten los [plugins](plugins)

### Sección principal

```
[main]
logfile=logs
plugins=plug1,plug2

# directorio que los plugin pueden usar para guardar sus datos
data_dir=data
```
* ```logfile``` es el nombre del archivo de log o la carpeta donde estos se encuentran, si es una carpeta cada log sera leído en el orden en que sean agregados a la lista de logs a procesar, no debe suponerse un orden específico.
* ```plugins``` lista separada por coma de los módulos que contienen la definición de los [plugins](plugins) a activar.
* ```data_dir``` es el directorio que puede usarse por los [plugins](plugins) para guardar archivos de trabajo, base de datos, etc.