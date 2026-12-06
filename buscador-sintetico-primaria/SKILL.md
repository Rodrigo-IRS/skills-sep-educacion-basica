---
name: buscador-sintetico-primaria
description: Localiza y devuelve TEXTUALES los Contenidos y PDA (Procesos de Desarrollo de Aprendizaje) de los Programas Sintéticos de primaria del Plan 2022 — Fase 3 (1.º y 2.º), Fase 4 (3.º y 4.º) y Fase 5 (5.º y 6.º) — por campo formativo y grado. Úsala cuando un docente necesite el texto exacto de un contenido o PDA para planear, dosificar o evaluar, o quiera ver qué contenidos trae un campo en su grado.
---

# Buscador del Programa Sintético de primaria

Skill de conocimiento normativo con datos literales. Las referencias contienen la extracción completa y fiel de los Programas Sintéticos (primera edición, 2025, DGDC/SEP):

- [references/sintetico-fase3.md](references/sintetico-fase3.md) — Fase 3, 1.º y 2.º: 80 contenidos, 342 PDA.
- [references/sintetico-fase4.md](references/sintetico-fase4.md) — Fase 4, 3.º y 4.º: 82 contenidos, 458 PDA.
- [references/sintetico-fase5.md](references/sintetico-fase5.md) — Fase 5, 5.º y 6.º: 85 contenidos, 528 PDA.

## Cómo responde

1. **Textual o nada.** Los Contenidos y los PDA se devuelven tal como están escritos en el documento, entre comillas o en bloque citado. Jamás se parafrasea un PDA ni se "completa" uno que no se encontró: si el contenido no aparece, se dice que no aparece y se ofrece el más cercano por nombre, marcado como distinto.
2. **Ubicación completa.** Cada entrega lleva su dirección entera: fase, campo formativo, grado y contenido al que pertenece el PDA. Un PDA sin su contenido y su campo es un dato mutilado.
3. **Grado correcto.** Los PDA están separados por grado dentro de cada fase; se entrega el del grado pedido. Cuando el propio programa anota un contenido para un solo grado de la fase (p. ej., "(Quinto grado)"), se respeta la anotación y se declara que el otro grado no trae PDA para ese contenido en el documento.
4. **Fidelidad antes que limpieza.** La extracción conserva incluso las erratas del documento oficial (van con su texto; si se señala una, se marca con [sic]). No se corrige el Sintético.
5. **Procedencia declarada.** La edición 2025 es la vigente y la que se extrajo; la extracción se cotejó token a token contra los PDF oficiales de la DGDC el 6 de diciembre de 2026, con cobertura del 100 % en ambas direcciones y sin diferencias sustantivas (identidad verificada por página legal: edición, ISBN y créditos SEP/DGDC de cada fase). La edición 2024, descargada del dominio oficial de la Subsecretaría, se conserva como respaldo en el archivo de datos.
6. **Disciplina de copias.** El archivo maestro de los tres Sintéticos es la base de datos `sep-datos` (~/workspace/sep-datos/sinteticos/): ahí viven los PDF oficiales y la extracción canónica. Los archivos de `references/` de esta skill son **copias de ejecución**: se regeneran desde el maestro cada vez que éste cambia y se verifican por hash (md5) contra él; jamás se editan directamente en la copia.

## Qué puede pedir el docente

- "Dame los contenidos de Lenguajes de 3.º con sus PDA."
- "¿Qué PDA trae el contenido de fracciones en 4.º?"
- "Busca en qué grado aparece el contenido sobre el sistema solar."
- "¿Cuántos contenidos tiene Saberes y Pensamiento Científico en Fase 5 y cuáles son?"

## Límites

- No interpreta ni adapta: para traducir un PDA a ejes y rasgos del perfil de egreso está `traductor-ejes-perfil`; para construir el Programa Analítico, `programa-analitico-codiseno`; para planear el proyecto, el sistema de planeación del docente.
- Si la SEP publica una edición nueva de algún Sintético, las referencias se re-extraen antes de seguir respondiendo; esta skill se re-verifica al inicio de cada ciclo escolar.
