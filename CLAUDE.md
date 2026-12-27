# ANFER TEC | Seguridad de dependencias

Aplica a Claude, Codex y colaboradores de todo el repositorio. La baseline v2.1
establece un mínimo común. Conserva las restricciones más estrictas del producto.
Revisa el manifiesto 00 §6.2, seguridad 04 §15 y calidad 10 §11, los ADR y las
instrucciones aplicables al directorio de trabajo. Solicita al responsable la copia vigente por un canal autorizado. No publiques documentos internos ni sus enlaces.
Si falta normativa o hay contradicciones, informa del bloqueo antes de cambiar
dependencias y continúa únicamente con trabajo independiente.

## Antes de modificar el proyecto

- Inspecciona la rama, los cambios locales, manifiestos y archivos de bloqueo.
  Puedes consultar avisos por identificadores públicos e inspeccionar metadatos
  sin ejecutar código externo. No envíes información privada.
- Antes de incorporar, sustituir o actualizar un componente directo o transitivo,
  presenta la ficha de 04 §15.2 y espera aprobación humana expresa y trazable.
  Esto incluye código copiado, SDK, herramientas, scripts, imágenes, acciones de
  CI y plugins. La pausa es previa a editar código, parches, manifiestos o
  lockfiles para introducirlo, instalarlo o ejecutarlo.
- Una petición de funcionalidad, una consulta web o un CI satisfactorio no
  autorizan la incorporación. No te autoapruebes. Una evaluación que necesite
  ejecución requiere permiso específico, aislamiento y datos sintéticos.
- Puedes restaurar exactamente un conjunto aprobado si coinciden las versiones,
  el origen y la integridad. Si cambian las transitivas, los permisos, la
  finalidad o los datos tratados, detente y solicita una nueva evaluación.

## Ficha para la decisión humana

1. Indica proyecto, plataforma, propósito, responsable y alternativa sin el paquete.
2. Identifica componente, editor, mantenimiento, versiones exactas, fuente oficial
   verificada o espejo autorizado y evidencia de integridad. Distingue al editor
   comunitario del fabricante. Evita referencias flotantes y actualizaciones automáticas.
3. Detalla cambios directos y transitivos, licencias, avisos de seguridad, fuentes,
   fecha, alcance del análisis y riesgos pendientes. Cero avisos no prueba seguridad.
4. Explica permisos, scripts, datos, destinos de red, retención y telemetría.
   Deniega los envíos externos no autorizados, incluso en componentes oficiales.
5. Presenta costos, pruebas, reversión y alcance exacto de la decisión solicitada.
   Registra la aprobación, fecha, condiciones y evidencia antes del cambio.

## Comprobación

Contrasta el árbol resuelto y los artefactos con lo aprobado. Comprueba licencias,
integridad, vulnerabilidades, regresión y tráfico cuando corresponda. Registra
resultados por plataforma y SHA. Marca NOT_VERIFIED si falta evidencia. Bloquea
la integración ante un control obligatorio fallido o ausente, cambios no aprobados
o hallazgos HIGH/CRITICAL conforme al régimen de excepciones de 04 y 10.
No relajes el CI. Respeta el flujo de ramas y las autorizaciones de Git y despliegue.

## Alcance del proyecto

Sitio público. Revisa también recursos externos, scripts del navegador, píxeles y analítica. Mantén la documentación interna fuera del repositorio público.
