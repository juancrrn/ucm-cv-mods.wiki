- Última versión: 0.2.
- Script: [ucm-cv-mod-course-naming.js](https://github.com/juancrrn/ucm-cv-mods/blob/for-moodle-3.8/ucm-cv-mod-course-naming.js).

![Demostración del cambio de nombre en la lista de sitios principal](https://raw.githubusercontent.com/juancrrn/ucm-cv-mods/for-moodle-3.8/screenshots/screenshot-course-list-home.jpg)

![Demostración del cambio de nombre en el menú de sitios](https://raw.githubusercontent.com/juancrrn/ucm-cv-mods/for-moodle-3.8/screenshots/screenshot-course-list-drawer.jpg)

Se ejecuta en varias vistas del sitio (`https://cv4.ucm.es/moodle/*`) y se encarga de _arreglar_ los nombres de los cursos, es decir, sustituirlos en títulos, listas y barras de navegación por otros definidos por el usuario. Además, se incluye la posibilidad de utilizar abreviaturas, cursos y grupos. También permite ocultar sitios u oscurecerlos.

Este script no recoge automáticamente los cursos, sino que el usuario debe definirlos mediante el constructor de la clase `Course` e insertarlos en el array `mod.allCourses`. El constructor está definido de la siguiente forma:

```javascript
Course.constructor(
  moodleId,
  ucmCode,
  fullName,
  shortName,
  level = null,
  group = null,
  hide = false,
  year = 2020,
  grayOut = false
) { ... }
```

- `moodleId` Id del curso interno de Moodle (de tipo número entero `XXXXXX`, se puede encontrar en `https://cv4.ucm.es/moodle/course/view.php?id=XXXXXX`)
- `ucmCode` Id de asignatura de la UCM (de tipo número entero con guión `XX-XXXXXX`, se puede encontrar en la vista de curso, en la navegación _breadcrumbs_, `Página Principal / Mis cursos / XX-XXXXXX / Portada`)
- `fullName` Nombre completo
- `shortName` Abreviatura
- `level` (`null` por defecto) Nivel (`1` para 1º, `2` para 2º, etc.)
- `group` (`null` por defecto) Grupo (`A`, etc.)
- `hide` (`false` por defecto) Ocultar el curso (si es `true`, no se mostrará en las listas ni en la navegación)
- `year` (`2020` por defecto) Año
- `grayOut` (`false` por defecto) Oscurecer el curso (si es `true`, en la lista de cursos aparecerá menos destacado que el resto)

De manera que, el array donde se almacenan los cursos, podría quedar así:

```javascript
mod.allCourses = [
    new Course(359416, '19-614953', 'Aplicaciones Web', 'AW', 3, 'D'),
    new Course(136429, '19-924631', 'Ingeniería del Software 2', 'IS2', 2, 'B'),
    new Course(163452, '19-254361', 'Seguridad en Redes', 'SER'),

    new Course(482540, 'seminario-invest-5248-4', 'Vengadores UCM: campo de tiro', 'Veng'),

    new Course(3879, 'EC0020', 'Espacio de coordinación de la Facultad de Informática', 'ECFDI', null, null, true),
];
```