- Última versión: 0.2.
- Script: [ucm-cv-mod-autologin.js](https://github.com/juancrrn/ucm-cv-mods/blob/for-moodle-3.8/ucm-cv-mod-autologin.js).

Mod de redirección de las páginas de inicio o de matrícula en curso, cuando no se ha iniciado sesión, al inicio de sesión del Campus virtual y, de ahí, al inicio de sesión único (SSO) de la Universidad Complutense de Madrid, con vuelta automática a la página de inicio o del curso. Esto permite, entre otras cosas, que, cuando se hace clic en un enlace de un email de Moodle, se reduzcan los pasos hasta llegar al contenido deseado.

Cuando se intenta acceder a alguna parte de un curso o asignatura, por ejemplo, desde un enlace de un correo electrónico, y no se ha iniciado sesión, Moodle redirecciona a la página de matriculación en el curso. Desde esa página, hay que hacer clic en Continuar, y después en Acceso con cuenta UCM, para llegar por fin al formulario de SSO.

Este mod actúa en la página de matriculación y redirecciona automáticamente a la página del formulario de SSO, ahorrando todos esos pasos. A pesar de actuar solo en esa página, también funciona, por ejemplo, si se intenta acceder a mensajes de foros o ficheros adjuntos desde enlaces de correo electrónico.

No requiere configuración.