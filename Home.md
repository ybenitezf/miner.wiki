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