# Empezá acá

Este repositorio público guarda la investigación del árbol familiar de **Francisco Pérez**. El objetivo es reconstruir varias generaciones **solo con evidencia**, sin inventar fechas, lugares ni parentescos.

La fuente única de verdad de los hechos estructurados es [`datos.json`](datos.json). Los registros y actas se guardan en [`documentos/`](documentos/). El visor [`arbol.html`](arbol.html) lee ese JSON y se puede abrir sin instalar nada.

## Cómo está organizado

| Archivo | Para qué sirve |
| --- | --- |
| [`datos.json`](datos.json) | Personas, relaciones, documentos, fotos, cronología, lugares, pistas y lista de búsqueda |
| [`documentos/`](documentos/) | Actas, partidas, censos y otras fuentes primarias o copias fieles |
| [`arbol.html`](arbol.html) | Visor offline del árbol y de las demás pestañas |
| [`HISTORIAS.md`](HISTORIAS.md) | Relatos orales y tradiciones familiares, separados de los hechos |
| [`registro-de-busquedas.md`](registro-de-busquedas.md) | Bitácora de cada consulta, también las que no dieron resultado |
| [`APRENDIZAJES.md`](APRENDIZAJES.md) | Notas sobre archivos, grafías, parroquias y método |

## Reglas de evidencia

Nunca se inventa un hecho. Si no hay registro, el campo queda vacío o el vínculo no se crea.

Cada relación y cada afirmación importante se clasifica así:

| Estado | Significado |
| --- | --- |
| **Confirmado** | Hay un registro primario citado (acta, partida, censo u otro documento original o copia fiel) guardado o descrito en `documentos/` y listado en `datos.json`. |
| **Probable** | Hay evidencia indirecta fuerte, pero todavía falta el registro primario que cierre el vínculo. |
| **Posible** | Es una pista, una hipótesis de trabajo o un relato familiar. **No es un hecho.** |

Reglas prácticas:

1. Un relato de familia entra primero en `HISTORIAS.md` y, si hace falta seguirlo, en `pistas_sin_probar` como `Posible`.
2. Un vínculo pasa a `Probable` solo cuando hay indicios independientes que apuntan a la misma conclusión.
3. Un vínculo pasa a `Confirmado` solo cuando existe el registro primario y está citado.
4. Las búsquedas negativas también se anotan: evitan repetir el mismo intento.
5. Si dos fuentes se contradicen, se conservan ambas y se explica el conflicto. No se elige la versión más cómoda.

## Privacidad (repositorio público)

Este repositorio es **público**. Cualquiera puede leerlo. Por eso la regla de personas vivas es más estricta que en un archivo familiar privado.

- Se considera **viva** a toda persona de menos de 90 años, salvo que esté confirmado su fallecimiento.
- **No se investiga en internet** a personas vivas.
- En los archivos públicos **no** se publican fecha exacta de nacimiento, domicilio, correo, teléfono, documentos de identidad ni otros datos sensibles de personas vivas.
- El nombre público de una persona viva es, por defecto, iniciales o nombre de pila + `Persona viva (privada)`, salvo autorización explícita.
- El nodo raíz `p001` (Francisco Pérez) aparece con nombre y ubicación aproximada `Tucumán, Argentina` porque el titular lo autorizó para este proyecto. Siguen prohibidos sus datos privados exactos.
- Las fotos de personas vivas no se publican sin autorización.

Si un documento útil contiene datos privados, se guarda una descripción del registro (tipo, archivo, fecha del acto, personas mencionadas de forma segura) y **no** se sube el dato sensible.

## FamilySearch: solo lectura

FamilySearch se usa como **catálogo y sala de lectura**:

- Consultar índices, imágenes y fichas de registro.
- Copiar la cita (colección, rollo, imagen, URL estable) a `documentos` en `datos.json` y, cuando se pueda publicar, el archivo a `documentos/`.
- **No** editar el árbol colaborativo de FamilySearch.
- **No** copiar parentescos de otros árboles si no tienen registro.
- **No** fusionar personas solo porque el nombre coincide.

Un árbol ajeno, un índice o una transcripción son pistas. El hecho queda `Confirmado` cuando se ve el registro primario o una copia fiel y se cita.

## Cómo abrir `arbol.html` sin internet

El visor no necesita instalación ni compilación.

**Opción A — doble clic (100 % offline)**  
Abrí `arbol.html` en el navegador. Si el navegador bloquea la lectura de `datos.json` por abrir el archivo con `file://`, el visor usa una **copia integrada** de los datos y muestra un aviso. También podés pulsar **Cargar datos.json** y elegir el archivo a mano.

**Opción B — servidor local (lee siempre el `datos.json` actual)**  

```bash
python3 -m http.server 8000
```

Después abrí [http://localhost:8000/arbol.html](http://localhost:8000/arbol.html).

En el visor:

- Pestaña **Árbol**: arrastrá para mover, rueda o botones para zoom. Los colores marcan `Confirmado`, `Probable` y `Posible`.
- Pestaña **Personas**: búsqueda y filtro.
- El resto de las pestañas muestra fotos, cronología, lugares, pistas y la lista de qué buscar.

Cuando actualices `datos.json`, actualizá también la copia integrada dentro de `arbol.html` si querés que el doble clic muestre los datos nuevos. Con servidor local o con el selector de archivo no hace falta.

## Flujo de trabajo recomendado

1. Anotá la pregunta en `que_buscar`.
2. Buscá y registrá el intento en `registro-de-busquedas.md`.
3. Si aparece un documento publicable, guardalo en `documentos/` y describilo en `datos.json`.
4. Recién entonces creá o actualizá personas y relaciones, con su estado de evidencia.
5. Si solo hay un relato, dejalo en `HISTORIAS.md` y, si corresponde, como pista `Posible`.
