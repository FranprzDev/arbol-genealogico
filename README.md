# arbol-genealogico

Investigación genealógica y árbol familiar verificable de Francisco Pérez.

Este repositorio es **público**. Cada parentesco se clasifica como `Confirmado`, `Probable` o `Posible`. No se inventan fechas ni relaciones, y los datos privados de personas vivas no se publican.

La fuente de los hechos es [`datos.json`](datos.json). Las actas van en [`documentos/`](documentos/). Los relatos orales van aparte, en [`HISTORIAS.md`](HISTORIAS.md).

**Empezá por [`START-HERE.md`](START-HERE.md):** ahí están las reglas de evidencia, la privacidad, el uso de FamilySearch en solo lectura y el flujo de trabajo.

## Ver el árbol

Abrí [`arbol.html`](arbol.html) en el navegador. Funciona sin instalación:

- Doble clic: si el navegador no puede leer `datos.json` por `file://`, el visor usa una copia integrada y permite cargar el JSON a mano.
- Servidor local (recomendado para ver siempre el JSON actual):

```bash
python3 -m http.server 8000
```

Después entrá a [http://localhost:8000/arbol.html](http://localhost:8000/arbol.html).
