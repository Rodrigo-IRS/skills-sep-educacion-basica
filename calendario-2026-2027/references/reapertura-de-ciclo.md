# Reapertura de ciclo — lista de revisión conjunta

Al publicarse el calendario del ciclo escolar siguiente, el paquete de skills SEP se revisa **en conjunto**, no skill por skill sueltas: varias referencias comparten las mismas fechas y reglas, y una actualización parcial deja versiones conviviendo. Esta es la lista de revisión, en orden:

## Fechas y ciclo

- [ ] **Skill sucesora del calendario:** crear la skill del nuevo ciclo (p. ej., calendario-2027-2028) con su referencia de fechas verificada contra el calendario oficial nuevo; la del ciclo anterior queda como histórico, sin reutilizar.
- [ ] **Referencia de dosificación:** regenerar la copia de fechas estructurales de `dosificacion-anual` desde la referencia de la skill sucesora del calendario, y rehacer la tabla de periodos.
- [ ] **Referencia del CTE:** actualizar `preparador-cte` con las fechas de sesión del nuevo ciclo y el **Itinerario** que el colectivo construya en la fase intensiva; el apartado "Sesión vigente" reinicia con la primera guía del ciclo.
- [ ] **Maratones de lectura:** confirmar las fechas de los Maratones por la Lectura y las efemérides lectoras del nuevo ciclo en los canales oficiales de la SEP antes de que `lectura-y-maratones` y `efemerides-y-jornadas` las trabajen.

## Documentos curriculares

- [ ] **Edición vigente de los Sintéticos:** verificar si la SEP publicó edición o reimpresión nueva de los Programas Sintéticos de las Fases 3, 4 y 5; si cambió, re-extraer, cotejar contra el PDF oficial y regenerar las copias de ejecución de `buscador-sintetico-primaria` desde el maestro en `sep-datos` (verificación por hash).
- [ ] **Vigencia del Plan:** confirmar que el Plan de estudio 2022 sigue sin sustitución (criterio de vigencia por sustitución, no por fecha) y que la referencia de `consulta-plan-2022` corresponde a la edición vigente.
- [ ] **Catálogo CONALITEG:** sustituir la referencia de `navegador-conaliteg-primaria` por el catálogo del nuevo ciclo (títulos por grado cambian entre ciclos).

## Reglas y programas del ejercicio

- [ ] **Lineamientos PFSEE:** localizar los lineamientos del ejercicio vigente y actualizar la ruta de `ajustes-razonables-inclusion` (comprobación anual vía `orientador-programas`).
- [ ] **Reglas de operación de los programas:** reverificar en la página de Reglas de Operación de la Subsecretaría las reglas del nuevo ejercicio de cada programa que toca a la escuela (Rita Cetina, La Escuela es Nuestra, PRONI, PEEI, PFSEE, PRODEP, Contraloría Social) y actualizar `orientador-programas`, nombrando el año de cada regla citada.
- [ ] **Convocatorias de formación continua:** reiniciar el rastreo de `formacion-y-trayectoria` con las convocatorias del nuevo ciclo y los procesos USICAMM que correspondan; no se reutilizan rastreos del ciclo anterior.

## Cierre de la revisión

- [ ] Verificar por hash (md5) que todas las copias de ejecución coinciden con sus archivos maestros en `sep-datos`.
- [ ] Fechar la revisión en esta lista: ciclo revisado, fecha y qué cambió.
