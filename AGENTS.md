# AGENTS.md — block_limesurvey

Guía corta para agentes (y personas) que trabajan en este plugin. CLAUDE.md apunta aquí.

## Qué es
Bloque de UDIMA que muestra al usuario sus encuestas activas de LimeSurvey, con caché y seguimiento de las completadas.

## Dónde vive
- Repo standalone en `~/moodles/plugins/block_limesurvey` (GitHub SergioComeron/moodle-block-limesurvey).
- No está enlazado por symlink: en `stable_405/moodle/blocks/limesurvey` hay una copia aparte.
- En Moodle 5.x el código va bajo `public/` y `admin/cli` sigue en la raíz.
- Por el symlink, los endpoints web cargan `config.php` con `require_once(dirname($_SERVER['SCRIPT_FILENAME'], 3) . '/config.php');` (no con `__DIR__` ni `../../config.php`).

## Ramas
- No hay `dev`: ramas de trabajo → PR hacia `main` (rama por defecto).

## Lint
No hay `phpcs.xml` ni phpcs en el repo. En local se puede usar el de otro plugin con el estándar de Moodle (por ejemplo `~/moodles/plugins/block_zoom_udima/vendor/bin/phpcs --standard=moodle --extensions=php --ignore=vendor .`). En CI lo pasa `moodle-plugin-ci phpcs`. `jsonrpcphp-master/` es librería de terceros.

## Tests
**No hay tests todavía.** Cuando se añadan:

```bash
# Moodle 4.5
cd ~/moodles/stable_405/moodle
php admin/tool/phpunit/cli/init.php
vendor/bin/phpunit --testsuite block_limesurvey_testsuite
```

Purgar cachés tras cambiar cadenas, plantillas o callbacks: `php admin/cli/purge_caches.php` (en la raíz del Moodle).

## Compilar
AMD `amd/src/surveys.js`, con `amd/build/` versionado:
```bash
cd ~/moodles/stable_405/moodle
node_modules/.bin/grunt amd --root=blocks/limesurvey
```

## Probar en un Moodle y sacar la prueba
- Moodle local: `~/moodles/stable_502/moodle` (5.2, como producción) y `~/moodles/stable_405/moodle` (4.5).
- Los despliegues en los Moodle de pruebas compartidos los hace Sergio; los agentes no entran en servidores.
- **Cada PR lleva una prueba visible** en el apartado «Prueba» de la plantilla: la salida de PHPUnit (y de Behat si lo hay) y, si cambia la interfaz, una captura del Moodle de pruebas con el antes y el después. Que los tests pasen no basta.
- Mientras no haya tests: captura del bloque con encuestas en el Moodle local.

## CI
`ci.yml`: push y PR hacia `main`. phplint, phpcs, validate, savepoints y PHPUnit en 4.5 y 5.2.

## Qué no se toca
- Todo va por PR hacia la rama de trabajo, con el CI en verde. Nada de merge ni push directo a `dev`, `main` o `master` sin el OK de Sergio.
- No subir `$plugin->version`, ni crear tags o releases, sin el OK de Sergio (dispara el upgrade y los workflows de release).
- Nada de servidores ni producción.
- Sin `Co-Authored-By` en los commits.
- No versionar un `phpunit.xml` propio si el repo no lo tiene ya (moodle-plugin-ci genera el suyo).

## Notas que no se deducen del código
- El enlace a cada encuesta lleva `newtest=Y` para no reutilizar el código de acceso anterior.
