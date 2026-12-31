# Changelog — Vigilante Network Sync

Todos los cambios relevantes de este plugin se documentan aquí.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es/1.1.0/)
y el proyecto sigue [Versionado Semántico](https://semver.org/lang/es/).

> **Recordatorio de release:** en cada cambio, actualiza este archivo, sube la
> cabecera `Version:` (y `Vigilante compat:` si procede) en
> `vigilante-network-sync.php`, y publica una Release/tag en GitHub para que el
> Plugin Update Checker la distribuya.

## [Sin publicar]

_Sin cambios pendientes._

## [2.1.7] - 2026-12-31

**Revisado y validado contra Vigilante 3.4.0** (publicada el 2026-12-23; zip de wordpress.org,
SHA-256 `09a10b50271b72bf286b7c63dbf97dad31a43203c11bfb87f5a1b01d00724d31`), sobre los cambios
desde la 3.3.0. Solo cambia la compatibilidad declarada: sin cambios de código.

### Revisado (sin cambios necesarios)
- De las funciones de Vigilante que usa el plugin solo cambian dos (comparación del cuerpo de cada
  función entre las dos versiones): `Vigilante_Settings::get_user_data_keys()`, que añade
  `firewall.bot_exempt_paths`, y `Vigilante_Settings::validate_options()`, que ahora limpia esa
  lista y lo que el propietario añade a la CSP. Probado con el validador real de la 3.4.0 (WordPress
  simulado): el resultado es estable y una segunda sincronización sale «sin cambios».
- `firewall.bot_exempt_paths` (rutas sin control de bots) no se copia: Vigilante la declara dato del
  usuario y el sync conserva la del subsitio. En una red migrada es un ajuste de red.
- Las fuentes y directivas propias de la CSP y Permissions-Policy están en `security_headers`, que el
  sync ya conservaba entera en el destino. En una red migrada no se tocan.
- El interruptor de compatibilidad de Complianz (`rest_api_security`) viaja como los demás en una red
  sin migrar.
- El cierre nativo del login de los subsitios, `get_site_keys()`, `network_config_active()` y la
  acción `vigilante_firewall_lines_dropped` siguen igual. Los cambios del login oculto son en los
  filtros de las direcciones de acceso, contraseña olvidada y registro, que este plugin no usa.

### Cambiado
- Cabecera `Vigilante compat: 3.4.0`: en las redes que actualicen a la 3.4.0 ya no sale el aviso
  de «versión más nueva que la validada».

## [2.1.6] - 2026-12-21

**Revisado y validado contra Vigilante 3.3.0** (publicada el 2026-12-20; zip de wordpress.org,
SHA-256 `2b0173534f2ceb6c6d4b9361891a0651f538cb7f9cf61487c65566a4ba1c9bf6`), sobre el diff completo
desde la 3.2.2. Solo cambia la compatibilidad declarada: sin cambios de código.

### Revisado (sin cambios necesarios)
- `security.txt` (RFC 9116) nuevo, en la pestaña Herramientas (clase nueva
  `Vigilante_Security_Txt`). Se guarda en su propia opción, `vigilante_security_txt`, fuera de
  `vigilante_options`: el sync no la copia ni la toca. En una red por subdirectorios es una opción
  de red que solo sirve el sitio principal; en una red por subdominios cada sitio tiene la suya,
  que es justo lo que corresponde (cada host publica su propio contacto).
- El límite de peticiones ya no cuenta las que el sitio se hace a sí mismo (cabecera
  `X-Vigilante-Self` con un HMAC del minuto). Este plugin no hace peticiones HTTP a su propio host.
- Las reglas de bots y de User-Agent vacío dejan pasar exactamente `/.well-known/security.txt` (PHP
  y `.htaccess`), y Security Check conoce la versión de seguridad de PHP del 17-12-2026.
- Ninguna de las funciones de Vigilante que usa el plugin cambia (comparación del cuerpo de cada
  función entre las dos versiones). Tampoco cambian `vigilante_options` (`class-settings.php`
  igual), `vigilante_hidden_404_copy`, `vigilante_login_rules_version`, la acción
  `vigilante_firewall_lines_dropped` ni el cierre nativo del login.

### Cambiado
- Cabecera `Vigilante compat: 3.3.0`: en las redes que actualicen a la 3.3.0 ya no sale el aviso
  de «versión más nueva que la validada».

## [2.1.5] - 2026-12-16

**Revisado y validado contra Vigilante 3.2.2** (publicada el 2026-12-15; zip de wordpress.org,
SHA-256 `669096bfb6c9540019f4ed78b7b29ee026db1001df38af1a7d70769a5d80abbd`), sobre el diff completo
desde la 3.2.1. Solo cambia la compatibilidad declarada: sin cambios de código.

### Revisado (sin cambios necesarios)
- La 3.2.2 solo cambia la copia de la base de datos (`Vigilante_Database_Backup::dump_table()` y
  tres funciones privadas nuevas: `begin_snapshot()`, `end_snapshot()`, `rows_error()`): el `%` ya
  no sale como el código de `esc_sql()`, las tablas con clave primaria entera se leen por orden de
  clave y cada tabla dentro de una instantánea de solo lectura. Este plugin no usa esa herramienta.
- Ninguna de las funciones de Vigilante que usa el plugin cambia (comparación del cuerpo de cada
  función entre las dos versiones). Tampoco cambian `vigilante_options`,
  `vigilante_hidden_404_copy`, `vigilante_login_rules_version` ni la acción
  `vigilante_firewall_lines_dropped`.

### Cambiado
- Cabecera `Vigilante compat: 3.2.2`: en las redes que actualicen a la 3.2.2 ya no sale el aviso
  de «versión más nueva que la validada».

## [2.1.4] - 2026-12-13

**Revisado y validado contra Vigilante 3.2.1** (publicada el 2026-12-12; zip de wordpress.org,
SHA-256 `b6ffc541cfcd3e24e855d640aedeffdd32ced06a00e3f06c911291d7aeef4bfc`), sobre el diff completo
desde la 3.2.0. Solo cambia la compatibilidad declarada: sin cambios de código.

### Revisado (sin cambios necesarios)
- Ninguna de las funciones de Vigilante que usa el plugin cambia (comparación del cuerpo de cada
  función entre las dos versiones): `validate_options()`, `get_site_keys()`,
  `network_config_active()`, `subsite_login_closed()`, `send_login_not_found()` y el resto siguen
  idénticas. Tampoco cambian `vigilante_options`, `vigilante_hidden_404_copy`,
  `vigilante_login_rules_version` ni la acción `vigilante_firewall_lines_dropped`.
- El login oculto de Vigilante reconoce ahora el slug también bajo `site_url()` (WordPress en su
  propia carpeta) y quita la ruta base por segmentos enteros. No afecta: con Vigilante 3.1.0+ el
  bloqueo de este plugin se aparta, y el cierre nativo del login de los subsitios no cambia.
- La nueva opción `vigilante_integrity_folders_cut` es una opción de tarea del principal (pasa a
  la red con la configuración de red); no forma parte de `vigilante_options` y el sync no la toca.
- El estado de plugins de Vigilante sigue tratando este plugin como «nunca estuvo en
  wordpress.org» (la API responde 404 `Plugin not found.`), sin aviso.

### Cambiado
- Cabecera `Vigilante compat: 3.2.1`: en las redes que actualicen a la 3.2.1 ya no sale el aviso
  de «versión más nueva que la validada».

## [2.1.3] - 2026-12-04

**Revisado y validado contra Vigilante 3.2.0** (publicada el 2026-12-04; zip de wordpress.org,
SHA-256 `84f6878801ed2ee6b75447430784500062a396053c7deec8101ca7afb552ff0b`), sobre el diff completo
desde la 3.1.1. Solo cambia la compatibilidad declarada: sin cambios de código.

### Revisado (sin cambios necesarios)
- Las 19 funciones de Vigilante que usa el plugin existen con la misma firma (entre ellas
  `validate_options()`, `get_site_keys()`, `network_config_active()`, `subsite_login_closed()`,
  `send_login_not_found()`, `peer_is_trusted_proxy()` y `login_counter_is_shared()`);
  `get_site_keys()` es idéntica, y no cambian las opciones `vigilante_hidden_404_copy` y
  `vigilante_login_rules_version` ni la acción `vigilante_firewall_lines_dropped`. El cierre nativo
  del login de los subsitios tampoco cambia.
- El 2FA de Vigilante redirige ahora a `site_url( 'wp-login.php', 'login' )` en vez de a
  `wp_login_url()`, y en `wp-login.php` pasa al formulario del código con un GET. No afecta: con
  Vigilante 3.1.0+ el bloqueo de este plugin se aparta, y el cierre nativo deja pasar ese GET
  cuando hay una verificación pendiente.
- Las claves nuevas de `rest_api_security.plugin_compatibility` (`gravity_forms`, `wpforms`,
  `jetpack`, `ayudawp`, `aawp`) viajan bien con la copia de `vigilante_options`: si el principal no
  las tiene guardadas, `validate_options()` les pone su valor por defecto, el mismo que el
  principal lee.
- El estado de plugins de Vigilante sigue tratando este plugin como «nunca estuvo en
  wordpress.org» (la API responde 404 `Plugin not found.`), sin aviso.

### Cambiado
- Cabecera `Vigilante compat: 3.2.0`: en las redes que actualicen a la 3.2.0 ya no sale el aviso
  de «versión más nueva que la validada».

## [2.1.2] - 2026-12-02

**Revisado y validado contra Vigilante 3.1.1** (publicada el 2026-12-01; zip de wordpress.org,
SHA-256 `3ed2c2781c893f57619a9d3de2b06e1327edddbb7b78858e191888d8d214c08b`), sobre el diff completo
desde la 3.1.0. Solo cambia la compatibilidad declarada: sin cambios de código.

### Revisado (sin cambios necesarios)
- Las 17 funciones de Vigilante que usa el plugin existen con la misma firma (entre ellas
  `validate_options()`, `get_site_keys()`, `network_config_active()`, `subsite_login_closed()`,
  `send_login_not_found()`, `is_ip_whitelisted()` y `login_counter_is_shared()`); no cambian las
  claves que siguen por sitio, ni las opciones `vigilante_hidden_404_copy` y
  `vigilante_login_rules_version`, ni la acción `vigilante_firewall_lines_dropped`.
- Lo nuevo de la 3.1.1 no toca al sync: el mantenimiento de red pide las copias del 404 por lotes
  (con la cabecera `X-Vigilante-No-Tasks` y respetando el límite de peticiones), los Security
  Check semanales de una red van de uno en uno, y hay mejoras en integridad de ficheros, estado de
  plugins y el aviso de caducidad de la contraseña. El plugin no hace peticiones HTTP ni usa cron.
- El estado de plugins de Vigilante sigue tratando este plugin como «nunca estuvo en
  wordpress.org» (la API responde 404 `Plugin not found.`), sin aviso.

### Cambiado
- Cabecera `Vigilante compat: 3.1.1`: en las redes que actualicen a la 3.1.1 ya no sale el aviso
  de «versión más nueva que la validada».

## [2.1.1] - 2026-11-22

**Revisado y validado contra Vigilante 3.1.0**, la versión de multisitio, sobre el diff completo
desde la 3.0.14 y con el zip que Fernando Tellado nos pasó por correo el 2026-11-22, antes de
publicarla (SHA-256 `77999608e62b17fa88796093907e445ca3e15378340339d64be509ea062df457`). Fernando
había probado la 2.1.0 en su red de pruebas, migrada y con 205 sitios, y nos contó dos cosas que
vio; las dos eran nuestras y quedan corregidas aquí.

### Revisado (sin cambios necesarios)
- Todo lo que usa el plugin existe en la 3.1.0 con la misma firma: `validate_options()`,
  `get_user_data_keys()`, `get_shared_file_settings()`, `can_write_shared_files()`,
  `two_factor_required_for()` de `Vigilante_Settings`; los tres de `Vigilante_IP_Utils`; la acción
  `vigilante_firewall_lines_dropped`; las opciones `vigilante_hidden_404_copy` y
  `vigilante_login_rules_version`; los métodos privados que se llaman por dentro
  (`send_not_found()`, `not_found_copy_is_valid()`, `keep_only_clearing_cookies()`,
  `two_factor_site_requires()`, `peer_is_trusted_proxy()`), y los nuevos
  `network_config_active()`, `get_site_keys()`, `subsite_login_closed()` y
  `send_login_not_found()`.
- En una red migrada, `Vigilante_Settings::get_stored()` compone la configuración de red con las
  claves de `get_site_keys()` leídas del `vigilante_options` de cada sitio: la copia de listas que
  hace el sync sigue teniendo efecto. `may_write_site_key()` solo filtra lo que pasa por
  `store()`, no el `update_option()` del sync.
- `get_site_keys()` gana `login_security.notify_on_login_url_change` y ya no tiene las cuatro
  claves de HTTPS (son de red desde el correo del 2026-11-19); `csp.report_uri` va con punto.

### Corregido
- **Una lista vacía del principal borraba la del subsitio.** Con la casilla de listas, la lista del
  principal sustituía a la del destino aunque estuviera vacía, así que un subsitio con lista propia
  la perdía. `build_lists_payload()` (red migrada) y `build_payload()` (sin migrar) tratan ahora una
  lista vacía (array sin líneas o cadena en blanco) como «el principal no tiene lista»: se conserva
  la del destino, que es lo que ya decía el comentario del método. Contrapartida: vaciar una lista
  en el principal ya no la vacía en los subsitios; se hace en cada sitio, y la pantalla lo dice
  junto a la casilla.
- **El aviso de versión no hacía caso del botón «He revisat».** `vigilante_newer_than_compat()`
  solo comparaba con la cabecera `Vigilante compat:`, así que el aviso seguía en toda la
  administración de red mientras la página decía que la versión estaba marcada como compatible.
  El botón guarda ahora `compat_marked_vigilante_version`, y el aviso se apaga para esa versión
  (vuelve con una más nueva). No se usa `last_known_vigilante_version`, que también se rellena
  sola al activar el plugin: activarlo con una versión más nueva no es haberla revisado. Lógica en
  el helper puro `Vigsync_Detector::version_newer_than_compat()`.

### Cambiado
- **La lista blanca de login ya no se copia con Vigilante 3.1.0.** En la 3.1.0 los intentos de
  login de toda la red se cuentan en la tabla del principal, y la excepción de ese contador y de
  su bloqueo es la lista del principal, migrada la red o no
  (`Vigilante_Login_Security::is_ip_whitelisted()` con `login_counter_is_shared()`). Copiar
  `login_security.ip_whitelist` a los subsitios no cambiaba nada y daba a entender lo contrario:
  ahora se conserva la del destino. Nuevo `Vigsync_Detector::login_whitelist_from_main()`, que usa
  el cierre nativo del login como señal de la 3.1.0.
- **`notify_on_login_url_change` viaja con el slug.** Si «Copiar también el slug de custom-login»
  está desmarcada, también se conserva del subsitio el aviso a los usuarios cuando cambia la URL de
  acceso, como hace Vigilante al pasarlo a `get_site_keys()`.
- Cabecera `Vigilante compat:` a **3.1.0**.

### Tests
- 208 asserts (19 nuevos): listas vacías en red migrada y sin migrar, lista blanca de login con y
  sin la 3.1.0, `notify_on_login_url_change` con y sin el slug y los casos del aviso de versión. La
  lista `$site_keys_310` del test es ahora la real del zip.

## [2.1.0] - 2026-11-20

Preparación para **Vigilante 3.1.0**, la versión de multisitio, antes de que salga. Fernando
Tellado nos adelantó el diseño por correo el 2026-11-19: en una red, Vigilante pasa a tener una
sola configuración de red (`vigilante_network_options`), editable solo desde la administración de
red; cada sitio guarda en su `vigilante_options` solo sus claves propias; el 2FA pasa a ser de red,
y Vigilante cierra él mismo el login de los subsitios. Con eso, lo esencial de este plugin deja de
hacer falta en una red migrada, y esta versión hace una **retirada ordenada**. Con Vigilante
anterior a la 3.1.0 el plugin funciona exactamente igual que la 2.0.15; con la 3.1.0 y la red
todavía sin migrar, también, salvo el bloqueo de login, que se aparta en cuanto Vigilante trae su
cierre nativo. Fernando confirmó por correo el mismo día (13:06) los nombres de los métodos y que
el cierre nativo no espera a la migración.

### Añadido
- `Vigsync_Detector::network_config_active()` y `get_site_keys()`: envuelven los dos métodos que
  anuncia la 3.1.0 (`Vigilante_Settings::network_config_active()` y `get_site_keys()`), con
  `is_callable()` para que, si al final cambian de nombre o no son estáticos, el plugin siga como
  hasta ahora en vez de fallar.
- `Vigsync_Detector::native_login_close_available()` y `subsite_login_closed()`: envuelven
  `Vigilante_Login_Security::subsite_login_closed( $site_id = 0 )` (estático y booleano, 0 es el
  sitio actual), con `is_callable()`.
- `Vigsync_Detector::vigilante_handles_network()`: decide cuándo se aparta el bloqueo de login. Red
  migrada **o** cierre nativo disponible, lo que llegue antes; basta con que el método exista,
  aunque devuelva falso (el interruptor de `wp-config.php` de Vigilante es el único control).
- `Vigsync_Sync::build_lists_payload()`: payload de una red migrada, el destino tal cual con las
  listas de IPs y User-Agents del principal (solo las que Vigilante declara por sitio).

### Cambiado
- **Red migrada (Vigilante 3.1.0+):**
  - El **bloqueo de login de los subsitios se aparta** siempre: lo hace Vigilante, y si el
    administrador lo apaga con el interruptor de `wp-config.php` de Vigilante no lo volvemos a
    cerrar. Además, la configuración del principal que leíamos ya no es la que se aplica.
  - **«Sincronizar ahora» solo copia las listas de IPs y User-Agents**, y solo con la casilla
    marcada; sin ella, avisa de que no hay nada que sincronizar. No toca la configuración de red,
    el slug, los destinatarios de avisos, la CSP report-uri ni los ajustes de HTTPS de cada sitio,
    ni las claves que Vigilante conserva para poder volver a la 3.0.14.
  - La pantalla avisa de que Vigilante ya gestiona la red y de que, si no se copian las listas,
    el plugin se puede desactivar. Esconde las opciones que ya no tienen efecto (slug, 2FA,
    bloqueo de login, recomendaciones), y al guardar las conserva tal como estaban, por si la red
    vuelve a la 3.0.14.
  - La validación del esquema del principal se relaja: de la fuente solo se leen las listas, y su
    `vigilante_options` puede llevar solo las claves propias del sitio (los módulos y el resto
    viven en la opción de red). Basta con que sea un array.
  - La salvaguarda tras actualizar el plugin (`upgrader_process_complete`) no desactiva el bloqueo
    de login por un esquema incompleto del principal: el bloqueo ya se aparta solo, y la opción se
    conserva por si la red vuelve a la 3.0.14.
- **Con el cierre nativo, antes de migrar:** el bloqueo de login se aparta; la casilla se sustituye
  por una explicación (la opción se conserva para volver a la 3.0.14), el slug ya no viaja por
  fuerza (decide su casilla), se esconden las recomendaciones del modo bloqueo y el estado muestra
  si Vigilante tiene cerrado el login de los subsitios. La salvaguarda tras actualizar el plugin
  tampoco toca la opción.
- **Dominios mapeados (cualquier versión de Vigilante):** el bloqueo de login ya no actúa en un
  subsitio cuyo dominio no es el del principal. En una red por subdirectorio, un sitio con dominio
  mapeado no comparte la cookie de autenticación con el principal, así que bloquearle el login
  dejaba a sus administradores sin forma de entrar en su wp-admin (el mismo motivo por el que ya se
  excluían las redes de subdominios). Nuevo `Vigsync_Detector::site_shares_source_domain()` (con el
  helper puro `same_domain()`), fail-open; la lista de subsitios sin slug tampoco los incluye y la
  pantalla lo explica.
- **El estado del cierre nativo se pregunta subsitio a subsitio** (`Vigsync_Detector::native_login_status()`),
  no solo al primero: Vigilante contesta sitio a sitio y deja abiertos los subsitios con dominio
  mapeado. La pantalla dice si está cerrado en todos, abierto en todos (y que la pantalla Acceso de
  red de Vigilante explica por qué) o cerrado salvo en los subsitios que lista.
- Si Vigilante expone `Vigilante_Login_Security::send_login_not_found()` (3.1.0), el 404 lo sirve
  el suyo. En la práctica, con la 3.1.0 el bloqueo ya se aparta: la copia propia sigue sirviendo
  con Vigilante 3.0.9-3.0.14.
- `Vigilante compat` sigue en 3.0.14: la 3.1.0 aún no ha salido. Cuando salga, se revisará su
  diff y se actualizará.

### Corregido
- **El bloqueo de login dejaba ver el formulario con una acción inventada.** Dejábamos pasar
  cualquier `action` distinta de `login`, pero wp-login.php convierte una acción que no conoce (y
  sin `login_form_{acción}` enganchado) en la pantalla de acceso: con `?action=loquesea` se veía el
  formulario de un subsitio bloqueado. No revelaba el slug del principal, pero sí que el login
  existía. Ahora la acción se compara como la compara wp-login.php: tal como llega, sin limpiarla
  (`?action=LOGOUT` tampoco es `logout`), con `key` → `resetpass` y `checkemail` → `checkemail`, y
  solo pasan las pantallas que wp-login.php conoce y las que tienen un `login_form_{acción}`
  enganchado (`requested_action()` e `is_other_screen()`, puros). Nos lo hizo notar Fernando
  Tellado el 2026-11-20, al describir el cierre nativo de la 3.1.0.
- **Solo se bloqueaba el GET.** wp-login.php también pinta el formulario con un HEAD o un PUT, y un
  HEAD con 200 delataba la pantalla. Ahora solo pasan los POST; cualquier otro método se cierra,
  como en el cierre nativo de Vigilante.

### Tests
- 57 asserts nuevos (189 en total): los envoltorios sin la 3.1.0, `build_lists_payload()`, el
  cierre nativo antes de migrar, `same_domain()`, los métodos HTTP y la acción tal como la ve
  wp-login.php.

### Traducciones
- 15 cadenas nuevas, traducidas a catalán, español e inglés (108/108).

## [2.0.15] - 2026-11-19

Compatibilidad con **Vigilante 3.0.14** (y 3.0.12 y 3.0.13), revisada sobre los tres diffs
completos: 3.0.11 → 3.0.12 (nueve ficheros), 3.0.12 → 3.0.13 (quince) y 3.0.13 → 3.0.14
(diecinueve). La 3.0.12 trae la acción que pedimos a Fernando Tellado el 2026-11-08, y esta
versión la adopta.

### Puntos de acoplamiento revisados
- Firmas iguales en la 3.0.14 de todo lo que usamos: `validate_options()`,
  `get_user_data_keys()`, `get_shared_file_settings()`, `can_write_shared_files()`,
  `two_factor_site_requires()`, `split_list()`, `request_uri()`, `peer_is_trusted_proxy()`,
  `send_not_found()`, `not_found_copy_is_valid()` y `keep_only_clearing_cookies()`.
  `class-login-security.php` no cambia en ninguna de las tres versiones.
- Esquema: solo entra `firewall.protect_upgrade_folders` (3.0.13, bloqueo de
  `wp-content/upgrade` en el `.htaccess`), que Vigilante añade también a
  `get_shared_file_settings()`. Como leemos esa lista de Vigilante, el sync ya la preserva en cada
  subsitio sin cambiar código.
- 3.0.14: las cuentas que deben usar la app de 2FA y no la tienen reciben un código por correo
  (`two_factor_handler_for()`); no afecta a `Vigsync_Detector::two_factor_demand_of()`, que lee
  los ajustes y no el método elegido en el login.

### Mejorado
- **El sync escucha `vigilante_firewall_lines_dropped` (Vigilante 3.0.12+) en lugar de llamar al
  validador a mano.** Hasta ahora, para saber qué líneas de la lista negra no guardaba Vigilante
  y si un `update_option()` en `false` era «ya sincronizado», el sync llamaba a
  `validate_options()` una o dos veces más por subsitio; desde la 3.0.12 cada llamada dispara la
  acción, y quien la escuche la habría recibido dos o tres veces por escritura. El nuevo
  `Vigsync_Sync::write_options()` engancha, solo durante su `update_option()`, la acción (líneas
  descartadas) y `pre_update_option_vigilante_options` a la prioridad más tardía (el valor ya
  saneado que el core compara con el guardado), y los suelta en un `finally`. Con Vigilante
  3.0.11 se mantiene la simulación previa (`lines_vigilante_will_drop()`).
- **El log dice el motivo de cada línea descartada**, con el veredicto de Vigilante:
  «bloquejaria Chrome, Edge», «bloquejaria el navegador de qui sincronitza», «bloquejaria el
  mateix WordPress» o «adreça del mateix site» (`Vigsync_Sync::format_dropped_lines()`, lógica
  pura).
- `already_stored()` compara con el criterio de `update_option()` (idénticos o misma
  serialización, `same_option_value()`).

### Tests
- 23 asserts nuevos (132 en total): versión mínima de la acción, `format_dropped_lines()`
  (veredictos `browser`/`own`/`site`, desconocido, texto plano, IPs repetidas, entradas vacías y
  no escalares), `same_option_value()`, y `write_options()` de punta a punta con stubs de hooks y
  de `update_option()` en el orden del core (línea descartada recibida por la acción, valor
  capturado, ganchos sueltos al acabar, «ya sincronizado» frente a error real).

## [2.0.14] - 2026-11-08

Compatibilidad con **Vigilante 3.0.11** (y 3.0.10), revisada sobre los dos diffs completos:
3.0.9 → 3.0.10 (dieciocho ficheros, ~1.100 líneas añadidas) y 3.0.10 → 3.0.11 (diecinueve
ficheros y uno nuevo, `class-ua-utils.php`; ~2.750 líneas añadidas). No hacía falta cambiar código
para que el sync siga funcionando, pero la 3.0.11 cambia lo que se guarda al copiar las listas, y
el log tenía que decirlo.

### Puntos de acoplamiento revisados
- `class-settings.php`: esquema, valores por defecto, `get_user_data_keys()` y
  `get_shared_file_settings()` iguales; `validate_options()` solo añade el bloque nuevo de la
  lista negra (abajo).
- `class-login-security.php`: solo añade `vigilante_2fa_locked` a `CONTROLLED_REJECTIONS`.
  `send_not_found()` sigue siendo privada; `not_found_copy_is_valid()`,
  `keep_only_clearing_cookies()` y la forma de `vigilante_hidden_404_copy` no cambian, así que la
  réplica de la 2.0.12 sigue siendo idéntica. Hooks y prioridades del login iguales.
- `class-ip-utils.php`: añade `strip_port()` (proxies que escriben `IP:puerto`) dentro de
  `client_from_chain()`; `split_list()`, `request_uri()` y `peer_is_trusted_proxy()` iguales.

### Mejorado
- **El log nombra las líneas de la lista negra que Vigilante no guarda en un subsitio.** Desde la
  3.0.11, `validate_options()` (el `sanitize_callback` de `vigilante_options`, por el que pasa
  nuestro `update_option()` dentro de `switch_to_blog()`) descarta las líneas **nuevas** de
  `firewall.ua_blacklist` que bloquearían navegadores normales, el navegador de quien guarda o el
  propio WordPress (`Vigilante_UA_Utils::filter_blacklist()`), y las de `firewall.ip_blacklist`
  que son una dirección del propio sitio. Una línea ya guardada se conserva. Con «Copiar listas»
  activada, una línea antigua del principal no llegaba a un subsitio que no la tuviera, y la
  segunda sincronización daba «ya sincronizado» atribuyendo la diferencia al esquema. Ahora
  `Vigsync_Sync::lines_not_stored()` (lógica pura) compara el payload con su versión saneada
  dentro del subsitio y el log nombra cada línea, en cada sincronización: el veredicto de
  Vigilante depende también del navegador del superadministrador que sincroniza.
- El mensaje de «ya sincronizado» tras un `update_option()` que devuelve `false` dice ahora que
  el validador de Vigilante adapta el payload, sin atribuirlo solo a las claves fuera de esquema.

### Tests
- 9 asserts nuevos (109 en total) para `lines_not_stored()`: nada descartado, línea de
  User-Agent y dirección propia descartadas, espacios y otro orden, repetidas y vacías, sección
  ausente en el saneado, payload sin listas, entrada no escalar y listas fuera del alcance.

## [2.0.13] - 2026-10-31

Sigue a la 2.0.12 y cierra un caso que señaló Fernando Tellado al responder a la petición del
punto de entrada público: **la copia del 404 del tema solo existe en los sitios que tienen el
login oculto de Vigilante**. La compatibilidad con Vigilante sigue siendo la **3.0.9**.

### Corregido
- **Con el bloqueo de login de los subsitios activo, el slug de custom-login se copia siempre.**
  `custom_login_url` está en `get_user_data_keys()`, pero la casilla «Copiar también el slug de
  custom-login» (activada por defecto) lo copiaba igualmente; si alguien la desmarcaba, un subsitio
  sin slug propio quedaba sin el login oculto de Vigilante. Ahí Vigilante 3.0.9 no registra
  `init_custom_login()`, así que no captura la copia de la página 404 del tema
  (`vigilante_hidden_404_copy`) ni responde 404 a `wp-admin` y a los atajos `/login` y
  `/wp-login.php`: nuestro bloqueo servía la página plana, distinguible de `/es/no-existe/`, y
  `/es/wp-admin` redirigía a `wp-login.php`. Ahora `Vigsync_Sync::login_slug_travels()` hace que
  el slug viaje siempre mientras el bloqueo esté activo (en la sincronización y al guardar), y la
  casilla aparece marcada y bloqueada con una nota.

### Añadido
- **Aviso de subsitios sin la URL de login de Vigilante.** Con el bloqueo activo, la pantalla de
  ajustes lista los subsitios cuyo login oculto no está activo (módulo `login_security` apagado o
  slug vacío, mismo criterio que Vigilante: `Vigsync_Detector::config_has_custom_login()`) y pide
  «Sincronitza ara». Una red que venga de la 2.0.12 con la casilla desmarcada lo verá hasta que
  sincronice.

### Tests
- 13 asserts nuevos (100 en total): tabla de verdad de `login_slug_travels()`, el slug del
  principal llegando a un subsitio sin slug con el bloqueo activo, y los casos de
  `config_has_custom_login()` (módulo apagado, sin `modules`, slug vacío o de espacios, clave
  ausente, sitio sin config, valor que no es cadena).

## [2.0.12] - 2026-10-31

Compatibilidad con **Vigilante 3.0.9**, revisada sobre el diff completo 3.0.8 → 3.0.9 (dieciocho
ficheros, unas 1.000 líneas). Los puntos de acoplamiento del sincronizador no cambian
(`class-settings.php` solo añade un suelo de 7 días a `expire_days` dentro de `validate_options()`,
que el sync ya atraviesa, así que converge igual), pero **Vigilante cambia la respuesta de su login
oculto y nuestro bloqueo tenía que seguirla**: es el segundo caso, tras la 3.0.0, en que Vigilante
cambia el significado de algo que replicábamos sin tocar ninguna línea nuestra.

### Corregido
- **El 404 de los subsitios vuelve a ser idéntico al de Vigilante.** Desde la 3.0.9, Vigilante
  responde a `wp-login.php`, `wp-admin` y los atajos con una copia de la página 404 del tema,
  capturada por sitio en la opción `vigilante_hidden_404_copy` (pidiéndose a sí mismo una URL con
  un token aleatorio) y renovada a diario, al cambiar de tema y tras actualizaciones; sin copia,
  con una página plana fija; y en ambos casos sin cookies, porque wp-login.php envía
  `wordpress_test_cookie` antes de `login_init`. Nuestro bloqueo respondía con `wp_die()`, la
  página que Vigilante usaba hasta la 3.0.8: en un subsitio, `wp-login.php` se distinguía de una
  URL inexistente y de lo que responde el principal, y dejaba pasar la cookie. Ahora
  `Vigsync_Login_Guard::send_not_found()` reproduce el mismo comportamiento con la misma copia del
  propio subsitio (validez por tema, dirección y antigüedad de una semana; ruta pedida en lugar del
  token, escapada igual; cabeceras Content-Type, Link y X-UA-Compatible; solo cookies de borrado)
  y, sin copia válida, sirve byte a byte la misma página plana de Vigilante. El método de Vigilante
  es privado; si expone un punto de entrada público (se le ha pedido), el plugin lo usará en lugar
  de la réplica (`is_callable()` lo detecta solo).

### Tests
- Helpers puros nuevos, sin WordPress, con tests: `copy_is_valid()`, `replace_token()` (incluida una
  ruta con `<script>` y otra con `%XX` ya codificados), `cookie_header_is_clearing()` (Max-Age gana
  a Expires, cuenta el último, uno no entero se ignora), `safe_charset()` y `plain_404_html()`
  comparado con el literal de Vigilante 3.0.9. 87 asserts.

### Notas de la revisión 3.0.9
- Novedades que no nos afectan: fila «PHP security fixes» en Security Check (release exacta contra
  PHP2Shell, 8.5.12 / 8.4.27 / 8.3.36 / 8.2.35); el firewall ya no admite en la lista negra una
  dirección del propio sitio (paraba WP-Cron); `/login.php` bloqueado como atajo; `expire_days`
  no baja de 7; `gethostbynamel()` deshabilitado ya no rompe Security Check.

## [2.0.11] - 2026-10-24

Mantenimiento para **Vigilante 3.0.8**, revisado sobre el diff completo 3.0.7 → 3.0.8 (veintidós
ficheros, unas 2.000 líneas, casi todo en Security Check y File Integrity). **El sincronizador no
necesita cambios**: `class-settings.php` y `class-ip-utils.php` son idénticos a los de la 3.0.7, así
que `get_user_data_keys()`, `get_shared_file_settings()`, `owns_shared_files()`,
`can_write_shared_files()` y `two_factor_site_requires()` no se tocan, y en
`class-login-security.php` solo cambia cómo se pinta el 404 del wp-admin oculto en `plugins_loaded`
(hooks y prioridades iguales), así que el bloqueo de login de red (`login_init`, prioridad 0) sigue
sin colisionar.

### Cambiado
- Cabecera `Vigilante compat` a 3.0.8. Sin cambios de código.

### Notas de la revisión
- La 3.0.8 corrige un error 500 con WPML en el 404 del wp-admin oculto: `wp_die()` en
  `plugins_loaded` pasaba por filtros de plantilla antes de que WordPress creara el conmutador de
  idioma. Nuestro bloqueo de login llama a `wp_die()` en `login_init`, cuando ese conmutador ya
  existe, así que no le afecta.
- Las novedades (detección de pantallas de firewall y de copias cacheadas en Security Check,
  marcador de escaneo interrumpido y ajuste al límite de PHP en File Integrity) son por sitio y no
  tocan `vigilante_options` ni los ficheros compartidos de la red.
- `vigilante_login_rules_version`, que el sync borra en el destino, ya solo aparece en Vigilante
  como `delete_option`: la limpieza es inofensiva y se mantiene por compatibilidad con versiones
  antiguas.

### Tests
- Sin cambios. Los 63 asserts pasan.

## [2.0.10] - 2026-10-15

Mantenimiento para **Vigilante 3.0.7**, revisado sobre el diff completo 3.0.1 → 3.0.7 (seis
publicaciones, treinta y cuatro ficheros, unas 13.000 líneas). **El sincronizador no necesita
cambios**: `get_user_data_keys()`, `owns_shared_files()`, `can_write_shared_files()` y
`two_factor_site_requires()` no se tocan, y los hooks de login de Vigilante conservan sus
prioridades, así que el bloqueo de login de red (`login_init`, prioridad 0) sigue sin colisionar.

### Cambiado
- **Vigilante 3.0.7 retira «Protect wp-cron.php»** (`firewall.protect_wp_cron`). La regla
  denegaba toda petición HTTP a `wp-cron.php`, también la del cron del servidor que llama a su
  dirección con wget, curl o el panel del hosting, y las tareas programadas dejaban de ejecutarse.
  En una red por subdirectorio el `.htaccess` es único, así que afectaba a todos los sitios.
  Vigilante quita la regla al reescribir el fichero tras actualizar (desde el sitio principal) y
  saca el ajuste de su esquema y de `get_shared_file_settings()`. Como leemos esa lista de
  Vigilante en vez de duplicarla, el sync deja de preservar el valor de cada subsitio, y el
  validador de Vigilante descarta la clave al guardar: el residuo desaparece de los subsitios con
  la próxima sincronización. Mientras el principal la conserve guardada, el log mostrará esos
  sitios como «ya sincronizado» (el mecanismo de la 2.0.7), no como error.
- `file_integrity.excluded_paths` arranca vacío en las instalaciones nuevas y, desde la 3.0.2,
  Vigilante guarda las rutas tal como se escriben (conserva `%20` y similares). Seguimos
  propagando la lista del principal, y la comprobación de lo ya guardado pasa por el validador
  real de Vigilante, así que cuadra igual.

### Tests
- El *stub* de `get_shared_file_settings()` refleja la lista de la 3.0.7, y un caso nuevo
  comprueba que un ajuste retirado de esa lista deja de preservarse del destino. Los 63 asserts
  pasan.

## [2.0.9] - 2026-09-23

Mantenimiento para **Vigilante 3.0.1**, revisado sobre el diff completo 3.0.0 → 3.0.1 (trece
ficheros, unas 460 líneas). Es una publicación correctiva de Vigilante centrada en las listas de
roles, y **el sincronizador no necesita cambios**: `get_user_data_keys()`,
`get_shared_file_settings()`, `owns_shared_files()` y `two_factor_site_requires()` no se tocan.

Lo que sí cambia es cómo Vigilante lee sus listas. Hasta la 3.0.0, `array_merge_deep()` fusionaba
lo guardado con los valores de fábrica posición a posición, así que una lista guardada más corta
que la de fábrica volvía con la cola de esta pegada. Desde la 3.0.1 las listas se sustituyen
enteras y lo guardado es lo que vale. No nos afecta, porque el sync copia la opción del principal
tal como está guardada: el subsitio queda exactamente como el principal, antes y ahora.

Tampoco nos afecta la migración nueva de Vigilante (`vigilante_blank_lists_restored`, una vez por
sitio), que borra cuatro listas que las versiones anteriores vaciaban al guardar una pestaña y que
no tienen campo en ninguna pantalla: métodos HTTP permitidos, usernames inseguros, endpoints REST
públicos y roles de aprobación de registro. Si el sync llegara a copiar una de ellas vacía desde un
sitio origen aún sin migrar, Vigilante la lee a través de `list_or_shipped()`, que cae al valor de
fábrica cuando la lista llega vacía.

### Corregido
- **El aviso de segundo factor divergente marcaba sitios que no divergían.** Dos casos, los dos
  comprobados contra `Vigilante_Settings::two_factor_site_requires()` de la 3.0.1:
  - Vigilante 3.0.0 escribía un `"0"` literal en `enforced_roles` cuando se desmarcaba la primera
    casilla del grupo de roles (el script del formulario lo añadía para las casillas sueltas y no
    distinguía los grupos). La 3.0.1 ya no lo escribe, pero no limpia lo que ya estaba guardado, y
    nuestro detector lo tomaba por un rol más. No es ningún rol: ahora se descarta.
  - Con el 2FA activado y ningún rol real en `enforced_roles` (lista vacía, o solo `"0"`),
    Vigilante no pide segundo factor a nadie, porque la intersección con los roles de la cuenta
    siempre sale vacía. Lo contábamos como una política activa, y un sitio así salía como
    divergente frente a uno con el 2FA apagado. Desde la 3.0.1 ese estado se puede guardar de
    verdad desmarcando todos los roles.
  - De paso, las exclusiones que `absint()` deja en `0` se ignoran: el usuario 0 no existe.

### Tests
- Cuatro casos nuevos en `tests/test-logic.php` para `two_factor_demand_of()`. Fallan sin la
  corrección; los 62 asserts pasan.

## [2.0.8] - 2026-09-19

Mantenimiento para **Vigilante 3.0.0**, con una corrección de compatibilidad que **no es
cosmética**. La revisión se hizo sobre el diff completo 2.11.3 → 3.0.0 (treinta y cuatro ficheros
modificados, cinco nuevos, unas 12.400 líneas de diff y setenta y cuatro entradas de changelog,
casi todas acumuladas de las 2.11.4–2.11.12, que nunca se publicaron por separado).

Los cuatro puntos de acoplamiento con Vigilante siguen intactos y Fernando Tellado ha documentado
el nuestro dentro de su propio código (`class-settings.php`, sobre `get_user_data_keys()`:
*"the third-party network plugin Vigilante Network Sync calls this from its 2.0.3 to decide what
NOT to copy between the sites of a network"*), de modo que un cambio en esa lista ya no puede
pasar inadvertido. Lo que sí cambió fue el esquema: hay una clave nueva cuya ausencia rompía algo
de verdad.

### Corregido
- **En una red detrás de un proxy público, los subsitios veían a todos los visitantes con la misma
  IP.** Vigilante 2.11.9 añadió `firewall.trusted_proxies`, la lista de pares desde los que se
  acepta la cabecera reenviada (`X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP`), y la declaró
  como dato de usuario en `get_user_data_keys()`. Nuestra red de seguridad hizo lo que debía y la
  preservó del destino, pero `firewall.trusted_proxy_header` sí estaba en
  `NETWORK_UNIFORM_FIELDS` y se copiaba: los subsitios quedaban con la cabecera configurada y la
  lista vacía. Esa mitad sola no sirve, porque desde la 2.11.9 Vigilante solo hace caso de la
  cabecera si `Vigilante_IP_Utils::peer_is_trusted_proxy()` reconoce la conexión, y con la lista
  vacía eso se reduce a "¿es una dirección de mi propia red privada?" (o los rangos de Cloudflare,
  para `CF-Connecting-IP`). Detrás de un proxy o balanceador público que no fuera Cloudflare, el
  subsitio descartaba la cabecera y resolvía **la dirección del proxy** para cada visitante: las
  listas blanca y negra de IP no coincidían nunca, el *rate limiting* y el bloqueo de login se
  acumulaban sobre una sola dirección (un atacante bloqueaba a todo el mundo, o el sitio se
  bloqueaba a sí mismo) y el registro de actividad anotaba siempre el proxy. Comprobado
  ejecutando `Vigilante_IP_Utils::resolve_client_ip()` de la 3.0.0: con un proxy en
  `203.0.113.10` y `X-Forwarded-For: 198.51.100.77`, el principal resolvía `198.51.100.77` y el
  subsitio `203.0.113.10`. Las dos claves describen la misma realidad (el hosting o la CDN que hay
  delante, que es única para toda la instalación), así que ahora viajan juntas en
  `NETWORK_UNIFORM_FIELDS`.

### Añadido
- **Aviso de segundo factor divergente en la red.** Hasta la 2.11.9, preservar
  `login_security.two_factor` por sitio era prudencia sin consecuencias: cada sitio decidía lo
  suyo. Desde la **2.11.10** la política de 2FA de Vigilante es la **unión** de lo que pide cada
  sitio de la red (la cookie que emite WordPress vale en toda la red, y leerla por sitio era un
  bypass: con la contraseña de un administrador protegido en el principal se podía hacer POST del
  login a un subsitio y salir con sesión válida en todas partes). Ahora un `two_factor.enabled`
  residual en **cualquier** subsitio impone segundo factor a cuentas de toda la instalación, sin
  que ninguna pantalla lo explique. La página de Vigilante Sync detecta esa divergencia
  (`Vigsync_Detector::sites_with_divergent_two_factor()`, que replica el criterio de
  `Vigilante_Settings::two_factor_site_requires()`, incluido el de los dos niveles de interruptor:
  un sitio con el módulo `login_security` apagado no pide nada aunque le quede un `two_factor`
  huérfano) y lista los sitios afectados.
- El texto de la casilla de copiar 2FA cambia con la versión de Vigilante instalada. Con una que
  decida el 2FA por red, copiarlo pasa a ser **lo recomendable**, y la advertencia de los secretos
  TOTP desaparece porque ya no aplica: desde la 2.11.10 la matrícula se busca en la tabla de todos
  los sitios que la cuenta puede alcanzar, así que copiar la configuración ya no deja a nadie sin
  poder validar. La detección se hace por la existencia del método que implementa la unión
  (`Vigilante_Settings::two_factor_required_for()`), no por número de versión: si el diseño vuelve
  atrás, el aviso vuelve atrás con él.

### Notas de compatibilidad (sin cambios de código)
- `Vigilante_Settings::get_shared_file_settings()` incorpora la sección `advanced`
  (`remove_readme`, `remove_license`) y dos claves más de `firewall` (`block_php_in_plugins`,
  `block_php_in_themes`). El sincronizador las consume de forma genérica y ya las preserva.
- `Vigilante_IP_Utils::split_list()` y `Vigilante_Settings::validate_options()` mantienen forma y
  comportamiento. Fernando se planteó aplicar el candado de ajustes de red dentro de
  `validate_options()` y **decidió no hacerlo** a propósito (lo razona en un comentario de
  `class-settings.php`), precisamente porque es el `sanitize_callback` de la opción y afectaría a
  las escrituras sin usuario detrás: la nuestra sigue pasando limpia.
- `Vigilante_Settings::owns_shared_files()` ahora exige también `is_main_network()`, para
  instalaciones con más de una red. No afecta al sincronizador, que preserva los ajustes de
  fichero compartido en todos los destinos.
- Los 58 asserts de `tests/test-logic.php` pasan (nueve nuevos: uno para `trusted_proxies` y ocho
  para la normalización de la demanda de segundo factor).

## [2.0.7] - 2026-09-09

Mantenimiento para **Vigilante 2.11.2**, con una corrección propia. La revisión se hizo sobre el
diff completo 2.10.5 → 2.11.2 (veintiún ficheros, unas 2.200 líneas): el sincronizador es
**compatible**, pero el endurecimiento del validador de Vigilante deja al descubierto un fallo de
diagnóstico de este plugin que había que arreglar.

### Corregido
- **El log dejaba de ser fiable: reportaba un error de escritura que no existía.** Al sincronizar
  un subsitio se comparaba el payload con lo que había en el destino y se juzgaba el resultado por
  el booleano de `update_option()`. Pero lo que se guarda nunca es el payload: `validate_options()`
  de Vigilante está enganchado con `register_setting()` como `sanitize_callback` de
  `vigilante_options`, así que **toda** escritura de esa opción pasa por él, incluida la nuestra.
  Hasta la 2.10.5 daba igual, porque el validador conservaba las claves que su esquema no declara.
  Desde la **2.11.0 las descarta**, de modo que si la configuración del sitio principal arrastra
  alguna (residuo de una versión anterior, o de una importación), el payload y lo que queda
  guardado no coinciden nunca: `update_option()` devuelve `false` en cada pasada porque el valor
  almacenado ya es el definitivo, y el sync escribía *"update_option ha retornat false (possible
  error d'escriptura)"* en **todos** los subsitios, en **cada** sincronización, indefinidamente,
  con la configuración perfectamente replicada. Ahora, cuando `update_option()` devuelve `false`,
  se rehace el saneado con el propio validador de Vigilante
  (`Vigsync_Detector::sanitize_like_vigilante()`) y se compara con lo que había: si coinciden, la
  escritura no tenía nada que hacer y el sitio consta como sincronizado; si no, el `false` es un
  error de verdad y se sigue reportando. Con Vigilante anterior a 2.11.0, o sin validador
  disponible, se mantiene el aviso de siempre. En una red el log es la única prueba de que el sync
  funciona, así que un error inexistente es peor que no tener log.

### Compatibilidad
- **Revisado y validado contra Vigilante 2.11.2.** Prueba decisiva: `get_default_options()` es
  **byte a byte idéntica** a la de 2.10.5, así que el esquema de `vigilante_options` no cambia. Y
  los cuatro métodos de los que cuelga el acoplamiento del sincronizador
  (`get_shared_file_settings()`, `get_user_data_keys()`, `owns_shared_files()` y
  `can_write_shared_files()`) son **idénticos** uno por uno.
- `class-ip-utils.php` **ni aparece en el diff**: `split_list()` sigue igual y la depuración de
  listas de IPs se apoya en el mismo código.
- `block_wp_login_access()` y `maybe_block_hidden_admin_early()` son **idénticas**, en el mismo
  `login_init` con prioridad 1. `Vigsync_Login_Guard` (prioridad 0) sigue sin colisionar.
- `maybe_sync_server_files()` no cambia: el arreglo del `.htaccess` en multisite de la 2.10.1
  sigue en su sitio.
- El `uninstall.php` de Vigilante 2.11.0 pasa a barrer **toda la red** (`get_sites()` +
  `switch_to_blog()`), pero por el patrón `vigilante_*`. Las opciones de este plugin son
  `vigsync_*` y viven en la tabla de red: no hay colisión.
- Sube la cabecera `Vigilante compat:` a 2.11.2 para que el vigilante de versión no avise.

### Nota operativa (asuntos de Vigilante, no de este plugin)
- ⚠️ **Vigilante 2.11.0 y 2.11.2 son publicaciones de seguridad importantes**, salidas de una
  auditoría cruzada. Entre otras cosas: el segundo factor ya no se puede saltar desde un
  formulario de acceso que no sea `wp-login.php` (afectaba a cualquier formulario que llame a
  `wp_signon()`, el de WooCommerce incluido, y se reprodujo contra la 2.10.5); un dispositivo
  recordado se reconoce por un secreto en cookie `HttpOnly` y no por su User-Agent; el bloqueo por
  intentos funciona en sitios cuya zona horaria no es UTC; y la lista blanca de User-Agent del
  cortafuegos deja de saltárselo entero. **Todos los dispositivos recordados antes de la 2.11.0
  tendrán que pasar el segundo factor una vez más.**
- ⚠️ **La limpieza de credenciales de la 2.11.2 no llega a los subsitios de una red.** Esa versión
  corrige que la línea base de integridad guardaba el contenido de `wp-config.php` en una opción,
  con la contraseña de la base de datos y las ocho claves de autenticación dentro. La limpieza de
  lo ya almacenado (`maybe_redact_stored_baseline()`) va colgada de `admin_init` y opera sobre
  opciones por sitio, de modo que **un subsitio cuyo escritorio no visite nadie conserva esos
  secretos en su tabla de opciones indefinidamente**. Y no se arregla solo con el tiempo: la línea
  base únicamente se reescribe si el hash del fichero cambia o si le falta el contenido, así que un
  escaneo posterior tampoco la limpia. Reportado a su autor desde este proyecto. Mientras no haya
  corrección, la vía manual es visitar una vez el escritorio de cada subsitio de la red con
  Vigilante ya actualizado.

## [2.0.6] - 2026-08-29

Mantenimiento para **Vigilante 2.10.5**. Revisión hecha sobre el diff completo 2.10.0 → 2.10.5
(veinte ficheros): **compatible, sin cambios de código**.

### Compatibilidad
- **Revisado y validado contra Vigilante 2.10.5.** `includes/class-settings.php` cambia en **un
  solo bloque**, y es una adición: el método nuevo `Vigilante_Settings::owns_shared_files()`. El
  esquema de `vigilante_options` no se toca, y con él tampoco `get_shared_file_settings()` ni
  `get_user_data_keys()`, que viven en ese mismo fichero fuera del cambio.
- `class-firewall.php` y `class-ip-utils.php` **ni aparecen en el diff**: son idénticos. El motor
  de sync y la depuración de listas de IPs siguen apoyados en el mismo código.
- `class-login-security.php` cambia también en **un solo bloque**, y es en
  `block_hidden_admin_early()`, la vía rápida que estrenó 2.9.9. `Vigsync_Login_Guard` actúa en
  `login_init` y no colisiona: el bloqueo de login de los subsitios sigue igual.
- Sube la cabecera `Vigilante compat:` a 2.10.5 para que el vigilante de versión no avise.

### Nota operativa (asuntos de Vigilante, no de este plugin)
- ✅ **Corregido en Vigilante 2.10.1 el fallo del `.htaccess` en multisite** que este changelog
  avisaba en la v2.0.5, y que se reportó a su autor desde este proyecto (acreditado en el
  changelog de Vigilante). El arreglo separa las dos preguntas que estaban mezcladas: el método
  nuevo `owns_shared_files()` resuelve la identidad del sitio, sin capacidad, y es el que se
  aplica a una reescritura que Vigilante hace por su cuenta; `can_write_shared_files()` (identidad
  **más** capacidad) queda para lo que inicia una persona desde una pantalla de ajustes.
  `Vigilante_Htaccess_Manager::add_block()` recibe un parámetro `$automatic` y elige una u otra.
  Además, la ventana de captura de la copia del `.htaccess` se reabre a `< 2.10.1`, de modo que
  las redes que la quemaron en falso con la 2.10.0 la recuperan. **Ya no hace falta guardar una
  copia manual del `.htaccess` antes de actualizar una red.**
- ⚠️ **Vigilante 2.10.3 es una publicación de seguridad, no de mantenimiento**, y conviene
  actualizar: corrige un XSS almacenado en la pantalla de auditoría vía cabecera User-Agent
  (CVE-2026-81754), un salto del segundo factor —bastaba con nombrar la acción de verificación en
  la petición— y, en multisite, una escalada por la que el administrador de un subsitio podía
  actuar sobre un administrador de red (leer sus códigos de respaldo, apoderarse de su
  autenticador o dejarle fuera).
- ℹ️ **Cambio de comportamiento en multisite a partir de 2.10.3:** gestionar el segundo factor,
  las sesiones o el reinicio de contraseña de **otro** usuario pasa a exigir la capacidad
  `edit_user` sobre él, que en una red WordPress solo concede a los administradores de red. Un
  administrador de subsitio pierde esas acciones incluso sobre los miembros de su propio sitio, y
  conserva las de su propia cuenta. No afecta al sincronizador; se anota porque cambia la
  operativa de una red.

## [2.0.5] - 2026-08-26

Mantenimiento para **Vigilante 2.10.0**. Revisión hecha: **compatible, sin cambios de código**.

### Compatibilidad
- **Revisado y validado contra Vigilante 2.10.0.** Prueba decisiva: `includes/class-settings.php`
  es **byte a byte idéntico** al de 2.9.9, así que el esquema de `vigilante_options` no cambia en
  nada, y con él tampoco `get_shared_file_settings()` ni `get_user_data_keys()`, que viven en ese
  mismo fichero. `class-login-security.php` y `class-firewall.php` **no se tocan**: el bloqueo de
  login de los subsitios sigue siendo el mismo mecanismo.
- Los cambios de 2.10.0 se concentran en el `.htaccess` (escritura verificada, historial de las
  cinco últimas versiones, bloqueo de escritura concurrente) y en un mecanismo nuevo para
  recuperar los ajustes de Cabeceras de Seguridad que la migración de 2.9.8 borraba. Todo ello vive
  en opciones **propias y por sitio** (`vigilante_htaccess_*`, `vigilante_server_files_*`), fuera de
  `vigilante_options`, así que el sincronizador ni las lee ni las escribe.
- Las tres políticas cross-origin (COOP, COEP, CORP) pasan a ser editables, pero
  `security_headers.cross_origin_policies` **ya existía** en el esquema; además la sección
  `security_headers` entera se preserva del destino desde la v2.0.3, por ser de fichero compartido.
- Sube la cabecera `Vigilante compat:` a 2.10.0 para que el vigilante de versión no avise.

### Nota operativa (asunto de Vigilante, no de este plugin)
- ⚠️ En **multisite**, la reescritura del `.htaccess` tras actualizar Vigilante sigue sin aplicarse
  (ya pasaba en 2.9.9 y no se ha corregido en 2.10.0): `maybe_sync_server_files()` corre en `init`
  en cualquier petición, y en el sitio principal `can_write_shared_files()` acaba en
  `current_user_can( 'manage_network_options' )`, que para un visitante anónimo es `false` — con lo
  que se marca como hecho sin haber escrito nada. En 2.10.0 esto importa más, porque la captura de
  la copia del `.htaccess` que alimenta la recuperación de ajustes está **detrás** de esa misma
  rama y es de una sola oportunidad: si se quema, no se repite. **Antes de actualizar una red a
  2.10.0, conviene guardar una copia del `.htaccess` del sitio principal.** Reportado al autor.

## [2.0.4] - 2026-08-23

Mantenimiento para **Vigilante 2.9.9**. Revisados los cuatro puntos de acoplamiento y el
bloqueo de login temprano que estrena Vigilante: **no hay incompatibilidad y el comportamiento
del sincronizador no cambia**. Lo que sí se hace es dejar de describir un esquema que ya no
existe y aplicar a las listas de IPs el mismo criterio de validez que Vigilante.

### Cambiado
- **`NETWORK_UNIFORM_FIELDS` se limpia de campos muertos.** Vigilante 2.9.9 retira del esquema
  once ajustes que ningún código leía, dos de ellos en nuestra lista de excepciones:
  `firewall.country_blocking` y `file_integrity.suspicious_patterns`. Como esa lista solo se
  consulta contra lo que devuelve `Vigilante_Settings::get_user_data_keys()`, y de ahí también
  han desaparecido, mantenerlas era código muerto que además describía un esquema irreal.
  Ningún efecto funcional.
- **Las listas de IPs copiadas se depuran con el validador de Vigilante.** Desde 2.9.9,
  Vigilante rechaza al guardar lo que nunca podrá coincidir (`999.999.999.999/99`, una palabra
  suelta) en lugar de almacenarlo en silencio en una lista de seguridad. Como este plugin
  escribe `vigilante_options` directamente, sin pasar por ese formulario, ahora usa
  `Vigilante_IP_Utils::split_list()` — el método **de Vigilante**, para que el criterio no pueda
  divergir — sobre `firewall.ip_whitelist` / `ip_blacklist`, `login_security.ip_whitelist` y
  `activity_log.excluded_ips`. Solo actúa cuando la casilla de copiar las listas está activa: si
  no lo está, las listas del destino se preservan y no se tocan. Lo descartado **se nombra en el
  log del sync**, etiquetado con su sección y clave, para que no desaparezca en silencio: una
  lista de IPs es un mecanismo de acceso. Las listas de User-Agent no se tocan nunca, y con
  Vigilante anterior a 2.9.9 el validador no existe y el payload se copia como siempre.

### Compatibilidad
- **Revisado y validado contra Vigilante 2.9.9.** `Vigilante_Settings::get_shared_file_settings()`
  es **idéntica** a la de 2.9.8, y las claves que exige `validate_schema()` (`modules`,
  `login_security`, `firewall` y `login_security.custom_login_url`) siguen todas en su sitio. Los
  once ajustes retirados se borran también de las configuraciones ya guardadas, mediante una
  migración que corre en el `admin_init` **de cada sitio**: un subsitio que nadie visite no se
  limpiaría nunca por sí solo, pero el sync propaga la configuración ya limpia del principal y lo
  deja al día sin esperar a esa visita.
- **El nuevo bloqueo temprano de `wp-admin` no colisiona con `Vigsync_Login_Guard`.** Vigilante
  2.9.9 responde 404 a un GET anónimo sin cookie de sesión ya en `plugins_loaded` prioridad 1,
  antes de cargar el tema y el resto de plugins, y solo si el sitio tiene `custom_login_url`. En
  un subsitio con el slug sincronizado (lo normal: la casilla viene activada), `/subsitio/wp-admin/`
  da el mismo 404 que antes, pero más barato; sin slug, la petición sigue el camino de siempre
  hasta `login_init`, donde responde nuestro guard. El SSO por cookie de red no se ve afectado:
  Vigilante solo comprueba la **presencia** de la cookie, que en una red en subdirectorio tiene
  path `/`.
- El fix de 2.9.9 por el que una IP en la lista blanca del firewall dejaba de exponer el
  formulario de login (y de entregar el slug secreto en la cabecera `Location`) **refuerza** el
  modelo de bloqueo de esta v2.x sin pedir ningún cambio: las listas de IPs se preservan por
  sitio, así que cada subsitio conserva la suya.

## [2.0.3] - 2026-08-20

Vigilante **2.9.8** trae soporte real de multisite (sin panel de red, pero con las decisiones
que afectan a toda la red centralizadas en el sitio principal). Esta versión **alinea el
sincronizador con ese modelo**: deja de copiar lo que Vigilante ya gestiona en red y afina qué
se preserva de cada sitio.

### Cambiado
- **El sync ya no copia los ajustes de fichero compartido.** Desde Vigilante 2.9.8,
  `wp-config.php` y el `.htaccess` de la raíz solo los escribe el sitio principal
  (`Vigilante_Settings::can_write_shared_files()`), y los subsitios ven esas secciones como
  solo lectura mostrando los valores del principal. Copiarlas allí no tenía ningún efecto en
  runtime y dejaba en el subsitio una copia local que contradecía el fichero real. Ahora se
  preservan del destino: toda la sección `security_headers`, la parte de `wp_hardening` que
  escribe constantes (`disallow_file_edit`, `force_ssl_admin`, `wp_debug`…) y la mitad
  `.htaccess` de `firewall` (`protect_wp_config`, `limit_http_methods`,
  `disable_directory_browsing`…). La lista se lee **de Vigilante**
  (`Vigilante_Settings::get_shared_file_settings()`), no está copiada aquí, así que no puede
  quedar desfasada. Con Vigilante anterior a 2.9.8 el método no existe y el comportamiento es
  el de siempre.
- **Campos preservados por sitio ampliados.** Se añaden `firewall.ua_whitelist` y
  `ua_blacklist` (gobernados por la misma casilla que las listas de IPs, que pasa a llamarse
  «listas de IPs y User-Agents») y `email.additional_recipients`, que se preserva siempre:
  quién recibe los avisos de un sitio es decisión de ese sitio, a menudo del cliente.
- **Red de seguridad para versiones futuras de Vigilante.** Cualquier campo que Vigilante
  declare en `Vigilante_Settings::get_user_data_keys()` y que este plugin no conozca se
  **preserva por defecto**, en lugar de copiarse sin criterio. Las excepciones conscientes
  están en `Vigsync_Sync::NETWORK_UNIFORM_FIELDS`: `firewall.trusted_proxy_header` y
  `country_blocking`, `user_security.insecure_usernames` y las exclusiones de `file_integrity`.
  Esos sí se propagan porque en una red **en subdirectorio** son uniformes por definición — el
  proxy es el mismo, la política es la misma y el escaneo de integridad recorre el **mismo
  sistema de ficheros**. La lista de Vigilante responde a otra pregunta que la nuestra («qué no
  debe borrar un botón de restaurar» frente a «qué es propio de cada sitio de una red»), por eso
  se adopta como red de seguridad y no al pie de la letra.
- Aviso en la pantalla de red, visible solo con Vigilante 2.9.8+, explicando qué ha dejado de
  copiarse y por qué.

### Compatibilidad
- **Revisado y validado contra Vigilante 2.9.8** (incluye 2.9.6 y 2.9.7). El esquema de
  `vigilante_options` **sí cambia** esta vez, pero de forma compatible: desaparecen
  `firewall.block_http_1_0`, `firewall.protect_htaccess`, `user_security.warn_existing_insecure`
  y el par `login_security.disable_xmlrpc` / `disable_xmlrpc_pingback` (XML-RPC pasa a
  `wp_hardening.xmlrpc_mode` en 2.9.7), y aparece `security_headers.upgrade_insecure_requests`.
  Como el sync copia secciones enteras, la migración se propaga sola.
- `Vigsync_Detector::validate_schema()` sigue siendo válida: `modules`, `firewall`,
  `login_security` y `login_security.custom_login_url` siguen existiendo.
- **El bloqueo de login sigue siendo necesario y no tiene sustituto:** `class-login-security.php`
  de Vigilante 2.9.8 no contiene una sola referencia a multisite. Vigilante mantiene
  `block_wp_login_access()` en `login_init` con prioridad 1, la misma lista de acciones
  permitidas y el mismo texto de 404, así que `Vigsync_Login_Guard` sigue alineado.
- Vigilante sigue sin enganchar nada a `updated_option` de `vigilante_options`, de modo que
  escribir la opción desde un subsitio no dispara reescrituras de ficheros.
- Los cambios de defaults de 2.9.8 (HTTPS, política de contraseñas, expiración, sesiones) solo
  afectan a instalaciones nuevas; el sync copia el valor del principal en cualquier caso.

### Notas
- `login_security.custom_login_url` se sigue copiando por defecto (casilla propia) y, cuando no
  se sincroniza, se deja **siempre declarado** en el destino (cadena vacía si allí no había
  valor) en vez de eliminar la clave: es el campo del que depende el acceso y conviene que el
  valor efectivo esté escrito y no dependa de un *merge* de defaults.
- Tests ampliados a **37 asserts** (antes 19), con un *stub* de Vigilante 2.9.8 declarado dentro
  de un condicional para poder ejercitar también el camino de compatibilidad con versiones
  anteriores — PHP registra las clases de primer nivel antes de ejecutar el fichero, así que una
  declaración normal habría hecho invisible ese camino.
- Traducciones ca/es/en regeneradas y completas (78/78).

## [2.0.2] - 2026-08-14

Versión de mantenimiento: **validación de compatibilidad con Vigilante 2.9.5** (2.9.3, 2.9.4 y
2.9.5). Sin cambios funcionales ni de esquema en este plugin.

### Cambiado
- Cabecera `Vigilante compat: 2.9.2` → **`2.9.5`**, que silencia el aviso informativo del
  «vigilante de versión» (aviso en Network Admin + email). Ese aviso nunca desactivó nada.

### Compatibilidad
- **Revisado y validado contra Vigilante 2.9.5.** No requiere cambios de código. Verificado:
  - **`includes/class-settings.php` es byte a byte idéntico al de 2.9.2** → el esquema de
    `vigilante_options` no ha cambiado: `Vigsync_Detector::validate_schema` sigue encontrando
    `modules`, `login_security`, `firewall` y `login_security.custom_login_url`, y no hay claves
    nuevas que añadir a la lista de campos preservados por sitio.
  - **Motor de sync:** Vigilante no engancha nada a `update_option`/`updated_option` de
    `vigilante_options` (solo el registro de actividad escucha `updated_option` de forma
    genérica), así que escribir la opción desde un subsitio no dispara reescrituras de
    `.htaccess`. La reescritura de reglas de 2.9.3 (whitelists de IP/User-Agent aplicadas
    también a nivel `.htaccess`) se dispara **solo al guardar desde el admin de un sitio**.
    Se mantiene la recomendación de configurar el hardening en el sitio principal, ya que
    `.htaccess` es único y compartido en toda la red.
  - **`vigilante_login_rules_version`** sigue existiendo y con el mismo uso, por lo que el
    `delete_option()` que hace el sync en cada destino sigue siendo válido.
  - **Bloqueo de login (`Vigsync_Login_Guard`):** Vigilante sigue enganchando
    `block_wp_login_access()` en `login_init` con prioridad 1 (nuestro guard va en prioridad 0)
    y su lista de acciones permitidas (`postpass`, `logout`, `rp`, `resetpass`, `confirmaction`,
    `lostpassword`, `retrievepassword`) no ha cambiado. El texto del 404 sigue siendo el mismo
    (`The page you are looking for does not exist.` / `404 Not Found`).
- **Cambios de 2.9.3/2.9.4 que refuerzan el modelo de bloqueo** (a favor, no en contra):
  - 2.9.3 cierra dos fugas del slug secreto que nuestro guard ya evitaba en los subsitios:
    `/login` (que el core convertía en un 302 a la URL oculta) y el `POST` anónimo a
    `/wp-admin`. Ahora ambos devuelven 404 también en el sitio principal.
  - 2.9.4 corrige el ocultamiento de `wp-admin`, que se comparaba con `strpos()` sobre toda la
    `REQUEST_URI`: ya no convierte en 404 las URLs de front-end que solo *contienen*
    «wp-admin» (`/wp-admin-tips/`, `/?redirect_to=/wp-admin/`). Usa `is_admin()` y la ruta de
    `admin_url()`, que en multisite de subdirectorio es correcta por sitio.
  - 2.9.4 deja de renderizar la plantilla 404 del tema desde `init` (regresión de 2.9.3 con
    coste de un render completo por petición bloqueada). No afecta a nuestro guard, que corre
    en `login_init` y usa `wp_die()`.

## [2.0.1] - 2026-07-04

Versión de mantenimiento: **validación de compatibilidad con Vigilante 2.9.2**. Sin cambios
funcionales ni de esquema en este plugin.

### Cambiado
- Cabecera `Vigilante compat: 2.8.0` → **`2.9.2`**. Esto silencia el aviso del «vigilante de
  versión» (aviso en Network Admin + email) que aparecía al detectar que Vigilante era más
  nuevo que la versión validada. El aviso era solo informativo: **nunca desactivó el bloqueo
  de login ni la sincronización**.

### Compatibilidad
- **Revisado y validado contra Vigilante 2.9.2.** No requiere cambios de código. Se verificaron
  los cuatro puntos de acoplamiento con Vigilante:
  - **Validación de esquema** (`Vigsync_Detector::validate_schema`): las claves exigidas
    (`modules`, `login_security`, `firewall`, `login_security.custom_login_url`) siguen
    presentes → el sync no se aborta.
  - **Motor de sync** (copia completa + preservación por sitio): las secciones nuevas de 2.9.x
    se replican automáticamente y Vigilante rellena los valores por defecto que falten con
    `array_merge_deep`.
  - **Bloqueo de login** (`Vigsync_Login_Guard`): es autocontenido (replica las exclusiones y
    el 404 de Vigilante, solo depende de `VIGILANTE_VERSION` y del slug de custom-login, y
    engancha `login_init` del core). El texto del 404 sigue siendo idéntico al de Vigilante
    2.9.2 (`The page you are looking for does not exist.` / `404 Not Found`), por lo que los
    subsitios siguen siendo indistinguibles.
  - **Campos preservados por sitio** (listas de IPs, `login_security.two_factor`,
    `security_headers.csp.report_uri`, `login_security.custom_login_url`): todos siguen en las
    mismas rutas.
- **No se añaden nuevas opciones de sincronización.** Los cambios de Vigilante 2.8.0 → 2.9.2 se
  limitan al escáner de integridad de ficheros (menos falsos positivos con temas legítimos,
  CRLF/BOM, verificación tras actualizar, SHA-256, exclusión de `.css` por defecto): son
  cambios de comportamiento del escáner, no de esquema ni de login. Los campos nuevos del
  esquema (p. ej. `firewall.trusted_proxy_header` y las exclusiones de `file_integrity`) son
  **uniformes en toda la red** en un multisite en subdirectorio (mismo dominio/servidor/proxy),
  así que copiarlos del sitio principal es lo correcto y no necesitan preservación por sitio.

## [2.0.0] - 2026-06-28

## [2.0.0] - 2026-06-28

> **Cambio incompatible (breaking):** el «redirect de login unificado» se sustituye por un
> «bloqueo de login» en los subsitios. La opción se migra automáticamente al actualizar.

### Cambiado
- **Login unificado por bloqueo, no por redirect.** El modo redirect revelaba el slug
  secreto del custom-login: al ir a `subsite/wp-admin` redirigía a `principal/slug/`,
  exponiendo la URL que debía ser oculta. Ahora los subsitios responden un **404 idéntico
  al de Vigilante** ante cualquier intento de login (tanto `wp-login.php` como el `slug`),
  sin revelar nada. El login solo funciona en el sitio principal; la cookie de auth de red
  (subdirectorio) da acceso al resto. El sitio principal **nunca** se bloquea.
  - Clase `Vigsync_Login_Redirect` → `Vigsync_Login_Guard`
    (`includes/class-vigsync-login-guard.php`); engancha `login_init` (prio 0) y reutiliza
    las exclusiones de Vigilante (POST, logout, reset, app passwords, modal interim-login…).
  - Opción `login_redirect_enabled` → `login_block_enabled` (**migración automática** vía
    `Vigsync_Settings::maybe_upgrade()`, `vigsync_db_version = 2`).
- **El sync ya no copia la configuración de 2FA por defecto.** `login_security.two_factor`
  pasa a ser un campo preservado por sitio (como las listas de IPs), porque los secretos
  TOTP viven en tablas por-blog cifradas con `AUTH_KEY`: copiar `method=totp` sin el secreto
  dejaba al usuario sin poder validar. Nueva casilla **«Copiar también la configuración de
  2FA»** (`sync_two_factor`, solo recomendable con método e-mail).

### Añadido
- **Kill-switch `VIGSYNC_DISABLE_LOGIN_GUARD`** (se mantiene el antiguo
  `VIGSYNC_DISABLE_REDIRECT` por compatibilidad).
- **Aviso de red de subdominios:** en `is_subdomain_install()` el bloqueo se deshabilita y
  se avisa, porque la cookie de auth no se comparte y dejaría al admin fuera de los wp-admin
  de los subsitios.
- **Tests de lógica pura** (`tests/test-logic.php`, excluido del ZIP): `build_payload`
  (preservación de 2FA/IPs/CSP/custom-login) y `should_block_request`.

### Compatibilidad
- Validado contra **Vigilante 2.8.0**. Requiere WordPress multisite **en subdirectorio**
  6.2+ y PHP 7.4+. El modo bloqueo requiere cookie de auth de red compartida.

## [1.0.1] - 2026-06-23

### Añadido
- Licencia `LICENSE` (GPLv2 completa).
- `.gitattributes` para excluir archivos de desarrollo del ZIP de distribución.
- Workflow de GitHub Actions que empaqueta el ZIP y publica la Release en cada tag `v*`.

### Notas
- Versión de mantenimiento/herramientas: sin cambios funcionales en el plugin respecto a
  la 1.0.0. Sirve además para validar el flujo automático de publicación de releases.

## [1.0.0] - 2026-06-23

Primera versión. Plugin de red para multisite que complementa Vigilante.

### Añadido
- **Sincronización de configuración:** replica `vigilante_options` desde el sitio
  principal al resto de sitios de la red, bajo demanda (botón manual) y con **registro
  de resultado por sitio** (correcto / sin cambios / error).
- **Selección de sitio principal** configurable (por defecto `get_main_site_id()`, con
  *fallback* si el ID guardado ya no existe).
- **Redirect de login unificado** (opcional): redirige los logins de los subsitios al
  custom-login del sitio principal. Solo activable si el principal tiene custom-login;
  el slug se lee en vivo (no se escribe a mano). Diseño *fail-open*.
- **Página de configuración en Network Admin** (Configuración → Vigilante Sync) con
  capability `manage_network_options`, nonces y escapado/saneado de datos.
- **Preservación de campos por sitio** en el sync (listas de IPs y `csp.report_uri`),
  con opción para copiar también las listas de IPs.
- **Resiliencia:**
  - Validación del esquema de `vigilante_options` antes de escribir (aborta si no lo
    reconoce).
  - Vigilante de versión: aviso en Network Admin y email (una vez por versión) cuando
    Vigilante cambia, comparando con la cabecera `Vigilante compat:`.
  - Auto-desactivación solo del redirect si faltan precondiciones.
  - Kill-switch `VIGSYNC_DISABLE_REDIRECT` (constante en `wp-config.php`).
  - Salvaguarda `upgrader_process_complete`: revalida el esquema tras actualizar y
    desactiva el redirect si es necesario.
- **Auto-actualización** vía GitHub Releases con Plugin Update Checker (v5.6).
- **Internacionalización:** `.pot` y traducciones a catalán (`ca`), español (`es_ES`)
  e inglés (`en_US`); carga de dominio con `load_plugin_textdomain()`.
- Documentación de usuario (`README.md`) y desinstalación limpia (`uninstall.php`).

### Compatibilidad
- Validado contra **Vigilante 2.8.0**.
- Requiere WordPress multisite 6.2+ y PHP 7.4+.

[Sin publicar]: https://github.com/communikt/vigilante-network-sync/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/communikt/vigilante-network-sync/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/communikt/vigilante-network-sync/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/communikt/vigilante-network-sync/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/communikt/vigilante-network-sync/releases/tag/v1.0.0
