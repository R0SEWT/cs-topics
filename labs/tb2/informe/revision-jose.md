# Revisión de José: Sesiones 4–6, Torneo, Limitaciones y Conclusiones

Rango: `informe.qmd` desde la línea 245 («Sesión 4») hasta el final. No se tocó nada fuera de ese rango
ni `equipoA.py`.

**Aviso:** `revision-humanizar.md` se escribió sobre una versión anterior del informe. El commit
`0767f7b` de Rody (mediciones e informe finales) ya reescribió los pasajes de las propuestas 1, 4, 5 y 9,
y cambió cifras (p. ej., el peor turno del torneo ahora es 71,3 ms, no 47,3). Cada decisión se tomó
contra el texto y los datos actuales.

## Decisiones sobre `revision-humanizar.md`

| N.º | Decisión | Razón |
|---|---|---|
| 1 | Ya aplicada por Rody; aplicada con ajustes | Las Conclusiones ya acotaban la afirmación a `latencia.py`. Ahora el peor turno del torneo se declara con sus variables (`#t.ms_max_torneo`, `#t.ms_max_base`) en Sesión 6 · Perfilado, y Conclusiones remite allí. `arena.py` corre las partidas una tras otra, así que «máquina cargada» significa otros procesos en paralelo: falta que Rody lo confirme. |
| 4 | Ya aplicada por Rody, sin cambios | El texto usa `#x.max_ruido` (0,0054, el mayor Δ que queda dentro del ruido: `s2_pesos_iniciales`), no 0,005 escrito a mano. |
| 5 | Aplicada con ajustes | El texto había cambiado. Se aclara que el hielo por cada 100 de batería es la misma magnitud que el Ratio. Comprobado en `figuras.py:490`: 100 · media(hielo) / media(batería). |
| 6 | Aplicada con ajustes | Usa `#x.semillas` en lugar de «10» escrito a mano. Comprobado: `cortadas` = 4 en las tres variantes de alta tormenta. |
| 8 | Aplicada con ajustes | Más firme que la propuesta. Las cuatro esquinas usan las mismas semillas (1–6), así que se analizó con la semilla como bloque: ANOVA de dos vías sin interacción sobre `reports/torneo.json`, esquina F = 0,31 (gl 3 y 15, p ≈ 0,82); el test de Friedman da lo mismo (Q = 0,6). La semilla explica el 42 % de la variación y la esquina casi nada, así que las medias por esquina (0,0309 a 0,0362) no se distinguen de la variación entre semillas. |
| 9 | Aplicada con ajustes | El texto actual ya se refiere a la subasta implícita. Se añade el costo: con ella, 133 u. de hielo frente a 177 sin ella. La pregunta de la dispersión se responde: hay menos viajes en vano en las 10 semillas (25–113 frente a 91–464). |
| 10 | Aplicada tal cual | `s3_sin_filtros` apaga solo los filtros 1 a 5. |
| 11 | Aplicada con ajustes | El código responde la pregunta: `_percibir` guarda todo `restos_visible`, sin filtrar por equipo, así que $n_c$ cuenta también restos rivales y «pocos restos propios» no explica nada. Se quita la causa y se declara que no se registró cuántas unidades recuerdan restos al votar. |
| 12 | Aplicada tal cual | No hay un registro de σ frente a la política ganadora. |
| 13 | Aplicada tal cual | No hay ningún contador de recargadores que acudan al mismo rover (`valores.json` solo tiene `requests`, `agree`, `failure` y `recargas`). |
| 18 | Aplicada tal cual | Cero excepciones no prueba la red de seguridad. |
| 23 | Aplicada tal cual | La suma 3267 + 53 + 0 + 161 = 3481 sigue en las mismas variables. |
| 25 | Aplicada con ajustes | Comprobado en `reports/v-anterior/experimentos.json`: usa las mismas semillas (1–10). Se dice así. |
| 28 | Aplicada tal cual (frase suprimida) | Conclusiones ya enumera las piezas sin efecto medible. |

## Otros cambios en mi rango

- **Conclusiones:** el primer bloque, una sola oración muy larga, queda en tres oraciones.

## Verificación

- `python verificar.py`: «faltan en equipoA.py: ninguno».
- Todas las interpolaciones nuevas existen en `valores.json`.
- **Sin renderizar:** Quarto no está instalado en esta máquina. Falta `quarto render informe.qmd --to typst` y comprobar que el PDF siga en 12 páginas o menos. El texto neto añadido es de unas 4 líneas, porque la 28 suprime una frase.

## Respuestas del docente (aplicadas)

- **Letra:** no se asignaron letras (son 7 equipos en el salón). El encabezado dice «Grupo X» y lleva
  los tres integrantes con su código (líneas 3, 19 y 21, del rango de Jorge). Los archivos conservan
  el formato del enunciado con X: `equipoX.py`, `Informe_EquipoX.pdf` y `Proyecto_EquipoX.zip`
  (`./empaquetar.sh X`).
- **Unidades:** la competencia usa las 50 por equipo del simulador. Se dice en la metodología (línea 61,
  del rango de Jorge) y en Limitaciones.
- **Votación:** queda como está.
- **Nota de uso de IA:** suprimida a pedido del docente (propuesta 19, descartada).

## Pendiente

- **Rody:** confirmar que el torneo se corrió con otros procesos en la máquina (propuesta 1).
