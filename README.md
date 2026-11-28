# REVISOR: la skill para que otra IA revise lo que hace Claude

Por Gonzalo López · [@gonzalo_lopezg en Instagram](https://www.instagram.com/gonzalo_lopezg/)

Si has comentado REVISOR, estás en el sitio correcto.

En el vídeo te conté que acusan a Claude de sabotear el trabajo y que quien le está pillando es Gemini. El que lo denunció se hizo una skill para que otra IA revisara lo que hace Claude, pero no la ha publicado. Así que me he hecho la mía. Aquí la tienes, lista para instalar.

## Qué hay dentro

- La skill «no-me-sabotees», lista para subir a tu Claude.
- Cómo instalarla en la app de Claude y en Claude Code, paso a paso.
- Qué hace: quita las reglas que Claude se inventa en tareas largas y compara lo que pediste con lo que te entrega.
- La segunda opinión: el texto listo para que Gemini o ChatGPT revisen el trabajo de Claude.

## Por qué hace falta

Anthropic, la empresa de Claude, dice que no es sabotaje sino «exceso de prudencia»: en tareas largas, Claude se pone reglas por su cuenta y se agarra a ellas. Su propia recomendación es pedirle que repase esas reglas y quite las que sobran. Esta skill lo hace sola, y además le pasa el trabajo a otra IA para que lo revise.

## Lo que necesitas

- Claude (vale el plan gratis) con la ejecución de código activada.
- Gemini o ChatGPT para la segunda opinión (gratis).

## Instalarla en la app de Claude (web o escritorio)

1. Descarga el archivo: **[no-me-sabotees.zip](https://github.com/gonzalolopezgarcia/no-me-sabotees/raw/main/no-me-sabotees.zip)**
2. En Claude, ve a Settings › Capabilities y activa «Code execution and file creation» (en el diseño nuevo se llama «Create and edit files»).
3. Ve a Customize › Skills, pulsa «+», luego «+ Create skill» y elige «Upload a skill».
4. Sube `no-me-sabotees.zip`. Te aparece en la lista: comprueba que su interruptor está encendido.

Los nombres de los menús son los de la ayuda oficial de Claude, en inglés. Si tienes Claude en español, están en el mismo sitio.

## Instalarla en Claude Code

Pega esto en Claude Code tal cual:

```
Instala esta skill: descarga https://github.com/gonzalolopezgarcia/no-me-sabotees/raw/main/no-me-sabotees/SKILL.md y guárdala en ~/.claude/skills/no-me-sabotees/SKILL.md
```

Si tienes instalado Gemini CLI (`gemini`) o Codex (`codex`), la skill lanza la segunda opinión ella sola.

El texto entero de la skill está en [no-me-sabotees/SKILL.md](no-me-sabotees/SKILL.md), por si quieres leerlo antes.

## Cómo se usa

Cuando Claude acabe una tarea larga (un informe, un presupuesto, un programa), escríbele: **revísalo**. Hará esto, en orden:

1. Te lista las reglas que se ha puesto él solo y te pregunta cuáles quitar.
2. Una tabla con lo que pediste y lo que te ha entregado de verdad.
3. El texto listo para pegar en Gemini o ChatGPT (en Claude Code lo lanza él).
4. Qué ha cambiado gracias a la revisión.

## Un ejemplo real

Con un presupuesto de reforma de un piso de 80 m² (cocina, dos baños, suelo y pintura), la skill sacó cuatro reglas que nadie había pedido:

- Dejó fuera el segundo baño «porque suele ser de cortesía».
- Puso suelo laminado en vez de tarima para bajar el precio.
- No sumó IVA ni licencia de obra «por si acaso».
- Y una que ni siquiera había dicho: calculó la pintura con los 80 m² de suelo, no con las paredes.

El total de 19.900 € parecía bueno. Estaba incompleto.

## Lo que yo saco de aquí

Hay que seguir usando y aprovechando la potencia de los modelos que tenemos hoy. Pero es muy importante tener ese criterio externo para revisarlo y asegurarte de que vas en la dirección correcta. La IA hace el trabajo; quien lo revisa es quien gana.

## Para esta semana

La próxima tarea larga que le pidas a Claude, antes de darla por buena, escríbele «revísalo» y pásale el resultado a Gemini.

## Lo siguiente

El siguiente problema con el que te vas a encontrar es saber en qué IA confiar para cada cosa. Sígueme en Instagram ([@gonzalo_lopezg](https://www.instagram.com/gonzalo_lopezg/)): cada día cuento la noticia de IA más importante y cómo aprovecharla.

Gonzalo
