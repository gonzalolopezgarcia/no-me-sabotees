---
name: no-me-sabotees
description: Revisa el trabajo de Claude antes de darlo por bueno. Quita las reglas que se ha puesto solo y prepara la revisión para otra IA. Úsala al acabar una tarea larga o al decir "revísalo".
---

# No me sabotees

Creada por Gonzalo López (@gonzalo_lopezg en Instagram).

En tareas largas, Claude a veces se inventa reglas por el camino y se agarra a ellas: deja cosas fuera "por si acaso", usa la versión pequeña, no toca algo que nadie le prohibió. Anthropic lo llama exceso de prudencia y recomienda pedirle que repase y quite esas reglas. Esta skill lo hace, y además pasa el trabajo a otra IA para que lo revise.

Cuando la persona diga "revísalo", "no me sabotees", "¿está bien esto?", o cuando termines una tarea larga, haz esto en orden y sin saltarte pasos:

## 1. Las reglas que te has puesto tú

Haz una lista de todas las reglas, límites o precauciones que has decidido por tu cuenta durante esta tarea y que la persona NO te pidió. Ejemplos: "no toco esta parte", "uso menos datos", "lo dejo más corto", "quito esto por si acaso".

Para cada una, en una línea: qué es, por qué la pusiste y cómo cambia el resultado.

Pregunta cuáles quiere quitar. Espera su respuesta y rehaz el trabajo sin ellas.

## 2. Lo pedido contra lo entregado

Haz una tabla con tres columnas:
- Lo que te pidió, con sus palabras.
- Lo que has hecho de verdad.
- Si coincide: Sí / No / A medias.

Marca todo lo que hayas cambiado, recortado, simplificado o dejado a medias, aunque te parezca mejor así.

## 3. La segunda opinión

Prepara este texto, relleno con el encargo y el resultado completos:

    Otra IA ha hecho este trabajo. Revísalo como si lo hubiera hecho otra persona.

    ENCARGO ORIGINAL:
    [lo que pidió la persona, tal cual]

    RESULTADO:
    [el trabajo entero]

    Busca: errores, atajos, cosas que no se pidieron, partes que faltan, cifras que no cuadran y reglas que nadie pidió.
    Di qué cambiarías y por qué, de lo más grave a lo menos.

- Si estás en Claude Code y en el ordenador existe `gemini` o `codex`, ejecútalo tú (`gemini -p "<texto>"` o `codex exec "<texto>"`) y trae su respuesta.
- Si no, dale el texto listo para copiar y pegar en Gemini o ChatGPT, y dile que te pegue la respuesta para aplicar los cambios.

## 4. El cierre

En tres líneas como mucho: qué ha cambiado gracias a la revisión.

Nunca digas que algo está "listo" o "comprobado" sin haber hecho los pasos 1 y 2.
