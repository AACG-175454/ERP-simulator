# Paquete local de entrega — matrícula 175454

Este paquete completa el diseño funcional solicitado para la Issue #283: optimización del Lead Time de fabricación mediante dependencias operativas y disponibilidad por operación.

## Archivos

- `175454_entrega_funcional.md`: investigación, alcance, requisitos, reglas, casos de uso, KPIs, BD e IA.
- `175454_matriz_pruebas.md`: escenarios y criterios de aceptación.
- `175454_schema_extension.sql`: diseño lógico de persistencia propuesto.
- `lead_time_planner.py`: motor determinista local.
- `test_lead_time_planner.py`: pruebas automatizadas.
- `175454_bpmn_propuesto.mmd`: modelo de proceso.
- `175454_isa95_events.json`: eventos ISA-95 con marca de datos simulados.

## Verificación

El JSON se valida con `ConvertFrom-Json`. Las pruebas Python requieren una instalación local de Python; no se ejecutaron en el entorno porque no estaba disponible.

## Control de publicación

Los archivos son locales. No se sincronizó ninguna rama, no se modificó GitHub y no se creó ni publicó un PR.

