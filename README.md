# business-central-al-skills

![Licencia MIT](https://img.shields.io/badge/licencia-MIT-black) ![Business Central](https://img.shields.io/badge/Business%20Central-AL-black) ![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black)

Guía en español para que un agente de IA (Claude Code, Copilot u otro que lea `SKILL.md`) desarrolle extensiones de Business Central en AL. Complementa a [BCQuality](https://github.com/microsoft/BCQuality), el paquete de Microsoft para revisar código AL.

English: [README.en.md](README.en.md)

```mermaid
flowchart LR
  dev["Quien desarrolla"] --> agente["Agente de IA<br/>en su editor"]
  agente --> guia["business-central-al<br/>(este repo): cómo construir"]
  agente --> bcq["BCQuality<br/>(Microsoft): cómo revisar"]
  guia --> codigo["Extensión AL"]
  bcq --> codigo
```

## Contenido

| Ruta | Qué hay |
|---|---|
| `skills/business-central-al/` | La skill: `app.json`, objetos, eventos, permisos, informes, API pages, pruebas, contenedores y registros parciales. Cada apartado enlaza la documentación de Microsoft |
| `conocimiento/` | Cuatro fichas cortas en inglés, con el formato de BCQuality, sobre temas que no encontré allí el 21-12-2026 |

Las fichas: no cambiar el `id` de una app instalada, dónde están los analizadores desde 2026 release wave 2, cuántas pruebas caben en un sandbox online y qué pasa al extender un permission set.

## Instalación en Claude Code

```
/plugin marketplace add microsoft/BCQuality
/plugin install bcquality@bcquality
/plugin marketplace add Romen-Adama-Dev/business-central-al-skills
/plugin install business-central-al-skills@business-central-al-skills
```

Con otro agente, copia `skills/business-central-al/` en su carpeta de skills.

## Límites

- Los ejemplos de AL no se han compilado. Usan una empresa ficticia, Acme, y el rango 50000-99999.
- Lo que no se pudo contrastar con la documentación pone «sin comprobar».
- Este repo no incluye código de BCQuality: se instala desde su origen y se actualiza allí.
- No está afiliado a Microsoft.

Licencia [MIT](LICENSE). Para proponer cambios, [CONTRIBUTING.md](CONTRIBUTING.md).
