# DemiKids: Light Version — Traducción al español de España

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/game-boy-advance/demikids-light-version)**.

[Descargar el parche v1.0](https://github.com/johanderohan/demikids-light-version-traduccion-es/releases/tag/v1.0) · En revisión

Jin y su compañero Rand se enfrentan a las grietas temporales de Valhalla. La traducción parte de la edición estadounidense de Game Boy Advance y comparte terminología con Dark Version. Incluye la historia de Jin, las negociaciones, el combate, los menús, las fichas del Demonario, los objetos y las magias. También se han adaptado el teclado, los rótulos del casino y los indicadores de combate.

## Cómo aplicar el parche

Aplica el parche a tu propia copia de **DemiKids - Light Version (USA).gba** de 8 MiB. Usa siempre el original estadounidense, incluso al actualizar una traducción previa. Conserva una copia de tu partida. Evita los estados de emulador de otras versiones.

Puedes utilizar [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases) o ejecutar el siguiente comando con xdelta3.

```bash
xdelta3 -d -s "DemiKids - Light Version (USA).gba" demikids-light-version-gba-es-v1.0.xdelta "light-es.gba"
```

| Fichero | Huella |
|---|---|
| Original de 8 MiB, MD5 | `f87a7dc67415d1f4c16cc430fcf98d9d` |
| Resultado de 16 MiB, MD5 | `10c53780aeca19421204a19889f128a5` |
| Parche, SHA-256 | `d34edfe5f6876dfa6dfb617f23c1ce5b85fb89ff41be95bbc5b7e3af174aa323` |

## Comprobaciones y limitaciones

Partida nueva en mGBA hasta vencer a Gargoyle y conseguir los primeros aliados. Se comprobaron el guardado y la carga tras reiniciar, los menús, las fichas de aliados y el Demonario.

Se revisaron punteros, límites conocidos, glifos y 37 recursos gráficos de la ROM. Al reaplicar el parche se obtuvo una copia idéntica a la versión probada.

Traducción y pruebas asistidas por IA, sin revisión humana independiente.

Siguen sin probarse la historia posterior a la biblioteca, las tiendas, la negociación libre, las fusiones, el casino en partida, el enlace entre consolas, el final y los créditos.

Algunos nombres se abrevian por espacio. Los rótulos de marca conservan su diseño. Queda por comprobar el ancho de algunos menús en pantalla.

No se ha probado en consola real ni en flashcart.

## Cambios por versión

### v1.0

- Primera versión de DemiKids: Light Version en castellano, con diálogos, combate, negociación, menús y Demonario traducidos.
- Fuente con tildes, ñ, ¡, ¿ y comillas latinas, también en el teclado para poner nombres.
- Adaptados los menús, los rótulos del casino y los indicadores de combate.

## Créditos y aviso legal

Traducción y herramientas de johanderohan con asistencia de IA. Proyecto de aficionados sin relación con Atlus, Rocket Company o Nintendo. Las marcas y el juego pertenecen a sus titulares. Solo se distribuye el parche.
