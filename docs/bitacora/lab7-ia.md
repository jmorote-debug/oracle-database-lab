He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E047

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab7-ia.md (junto a lab7-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: el del Lab 6 (lab6-ia.md) no se toca.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->

He usado IA, ChatGPT

## Entrada 1
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):** Vamos con el laboratorio 7 ahora
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cd ~/oracle-database-lab

echo "===== 1. REPOSITORIO ====="
git switch main
git pull --ff-only origin main
git status -sb

echo "===== 2. ETIQUETA LAB 6 ====="
git tag -l lab6-final
git log -1 --oneline 'lab6-final^{}'

echo "===== 3. CONTENEDOR ORACLE ====="
docker ps -a --filter "name=oralab-26ai"

echo "===== 4. ESPACIO DISPONIBLE ====="
df -h ~

echo "===== 5. CODIGO DE ALUMNO ====="
grep '^ESTUDIANTE=' config/.env
```
- **Dónde lo usé (parte, script o pregunta):** Parte A — Comprobación de prerrequisitos del Lab 7 
- **Propósito (para qué lo necesitaba):** 	Comprobar que el Lab 6 estaba cerrado y que el entorno estaba preparado antes de comenzar el Lab 7.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Comprobar que existe el repositorio, abrirlo, consultar el estado del contenedor y verificar que tengo espacio suficiente 
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/herramientas/20261208T180319Z_prerrequisitos_repetidos.txt

> Nota sobre la evidencia: el archivo de diciembre de 2026 documenta una **repetición** de algunas comprobaciones de prerrequisitos, no la ejecución original ni los comandos `git switch main` y `git pull`. Revisa esta entrada y declara los demás usos de ChatGPT antes de la entrega.
