# TFG – Carne silvestre en España

Trabajo de Fin de Grado del Grado en Business Analytics (Universidad Francisco de Vitoria, curso 2026-27).
Autor: Diego Mediero Domingo

El objetivo del trabajo es analizar por qué la carne silvestre (ciervo, jabalí, gamo, corzo…) apenas aparece en los restaurantes españoles frente a la vaca, el cerdo y el pollo, y qué haría falta para que llegara a ellos.

## Estructura

```
Data/
├── Datos Brutos/        # Datos tal cual se descargaron, sin modificar
│   └── Datos Gobierno/  # Fuentes públicas oficiales
└── Datos Limpios/       # Aquí irán los datos ya limpios
```

## Fuentes de datos

Todos los datos están en `Data/Datos Brutos/Datos Gobierno/`.

| Carpeta | Qué contiene | Años | Fuente |
|---|---|---|---|
| Miteco | Estadística Anual de Caza: capturas, peso, valor y precio medio por especie | 2005-2023 | [MITECO](https://www.miteco.gob.es/es/biodiversidad/estadisticas/aef-2023-tablas-resumen.html) |
| Mapa Precios Percibidos | Precios que cobran los ganaderos por vacuno, porcino, pollo, cordero y conejo (hoja PrePer6) | 2005-2025 | [MAPA](https://www.mapa.gob.es/es/estadistica/temas/estadisticas-agrarias/economia/precios-percibidos-pagados/precios-percibidos-por-los-agricultores-y-ganaderos) |
| Mapa Produccion Carne | Animales sacrificados y toneladas de carne por especie | 2015-2024 | [MAPA](https://www.mapa.gob.es/es/estadistica/temas/publicaciones/anuario-de-estadistica/) |
| Mapa Panel Hogares | Consumo de alimentos en los hogares | 2000, 2015, 2021-2025 | [MAPA](https://www.mapa.gob.es/es/alimentacion/temas/consumo-tendencias/panel-de-consumo-alimentario/series-anuales/default.aspx) |
| Mapa Panel Extradomestico | Consumo fuera de casa (restaurantes, bares…) por tipo de carne | 2025 y 1.er semestre 2026 | [MAPA](https://www.mapa.gob.es/es/alimentacion/temas/consumo-tendencias/panel-de-consumo-alimentario/series-anuales-datos-consumo-extradomestico) |
| Datacomex | Exportaciones e importaciones de carne de caza | 2005-2025 (años sueltos) | [DataComex](https://datacomex.comercio.es/) |
| Ine Ipc | Evolución del precio de la carne para el consumidor | 2002-2025 | [INE](https://www.ine.es/dyngs/INEbase/es/operacion.htm?c=Estadistica_C&cid=1254736176802&menu=resultados&idp=1254735976607) |

Sobre los archivos de Datacomex: `DataComex_caza por países.xlsx` tiene los totales en millones de €, `DataComex_ caza en kg.xlsx` los mismos totales en kilos y `DataComex_caza en €.xlsx` el detalle por países.

## Notas

- Cada fuente usa unidades distintas (kg, toneladas, €/100 kg, índices…), así que habrá que homogeneizarlas en la limpieza.
- La carne silvestre no aparece por separado en el consumo de los hogares ni en el IPC: está mezclada dentro de «otras carnes».
- Datos descargados entre el 19 y el 24 de noviembre de 2026.
