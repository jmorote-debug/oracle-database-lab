He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E047

## Entrada 1
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** Vale vamos terminando el codigo
- **Código recibido:** Comandos para ejecutar caso8 C05, caso8 C06, caso8 C12 y caso8 C15.
- **Dónde lo usé:** Parte C, ejecución de los casos de undo y recuperación.
- **Propósito:** Continuar los ejercicios del laboratorio mediante comandos preparados para copiar en la terminal.
- **Qué hace:** Lanza los scripts del kit del profesor, ejecutando sus seis fases y guardando automáticamente los resultados.
- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/casos/20261209T174937Z_C15_observar.txt

## Entrada 2
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** Dame un Word con las preguntas para modificar directamente el Word que así es más rápido. Y te paso mis respuestas del Word y me dices si están bien
- **Código recibido:** no aplica
- **Dónde lo usé:** Preparación de la documentación del Laboratorio 8.
- **Propósito:** Disponer de las preguntas del profesor en un documento editable.
- **Qué hace:** Organiza las preguntas de las partes B, C, D y E en un archivo Word.
- **Evidencia de ejecución:** no aplica

## Entrada 3
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** Vale estoy en clase y el profesor me ha dado permiso para que me escribas las preguntas puedes hacerlo
- **Código recibido:** no aplica
- **Dónde lo usé:** docs/bitacora/lab8-respuestas.md
- **Propósito:** Obtener un borrador de respuestas a partir de los resultados de las pruebas.
- **Qué hace:** Redacta respuestas técnicas y organiza las evidencias de los once casos y los dos incidentes. Posteriormente se incorporan a la bitácora para su revisión.
- **Evidencia de ejecución:** no aplica

## Entrada 4
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** vale vamos ha hacer el nano para añadir la bitacora
- **Código recibido:** nano docs/bitacora/lab8-respuestas.md
- **Dónde lo usé:** Edición local de docs/bitacora/lab8-respuestas.md.
- **Propósito:** Incorporar las respuestas al repositorio de manera sencilla.
- **Qué hace:** Abre la bitácora en Nano para pegar el texto, modificarlo y guardarlo.
- **Evidencia de ejecución:** docs/bitacora/lab8-respuestas.md, archivo editado y comprobado con git diff --check.

## Entrada 5
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** lo he puesto a mano con nano docs/bitacora/lab8-respuestas.md
- **Código recibido:** Comandos wc -l, grep, git diff --check y script Python de corrección de formato.
- **Dónde lo usé:** Comprobación y corrección de docs/bitacora/lab8-respuestas.md.
- **Propósito:** Verificar los apartados, corregir espacios y sustituir INC-8NN por los incidentes asignados.
- **Qué hace:** Comprueba el archivo, elimina espacios sobrantes y actualiza los identificadores sin modificar el contenido de las respuestas.
- **Evidencia de ejecución:** docs/bitacora/lab8-respuestas.md, comprobado con git diff --check.

## Entrada 6
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** Desde las 11:00 ninguna transferencia de la cuenta 147 termina
- **Código recibido:** ALTER SYSTEM KILL SESSION '176,32795' IMMEDIATE; y ALTER SYSTEM SET max_idle_blocker_time = 5;
- **Dónde lo usé:** Parte D, incidente INC-801.
- **Propósito:** Identificar y liberar la sesión responsable de bloquear las transferencias.
- **Qué hace:** Termina la sesión bloqueadora identificada y establece un límite de inactividad para sesiones que mantienen bloqueos.
- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/incidentes/20261209T175319Z_INC-801_verificar.txt

## Entrada 7
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** devuelve 0 filas desde que alguien añadió una fila a U8.SEGMENTO_VETADO
- **Código recibido:** CREATE OR REPLACE VIEW u8.v_campana AS SELECT c.id_cliente, c.nombre FROM u8.cliente c WHERE c.segmento IS NOT NULL AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);
- **Dónde lo usé:** Parte D, incidente INC-808.
- **Propósito:** Corregir la consulta que no devolvía clientes para la campaña.
- **Qué hace:** Sustituye NOT IN por NOT EXISTS para evitar el problema causado por valores NULL y excluye los clientes sin segmento.
- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/incidentes/20261209T175557Z_INC-808_verificar.txt

## Entrada 8
- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):** L8_PAGAR                            PROCEDURE            INVALID
- **Código recibido:** ALTER PROCEDURE u8.l8_pagar COMPILE;
- **Dónde lo usé:** Verificación final del Laboratorio 8.
- **Propósito:** Corregir el único objeto inválido que detectó el verificador.
- **Qué hace:** Recompila el procedimiento L8_PAGAR sin modificar su código. Después comprobé que estaba VALID y que quedaban cero objetos inválidos.
- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/09-verificacion-final.txt
