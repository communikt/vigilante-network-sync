=== Vigilante Network Sync ===
Contributors: communikt
Tags: multisite, network, security, vigilante, login
Requires at least: 6.2
Tested up to: 7.0
Requires PHP: 7.4
Stable tag: 2.1.7
Network: true
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Capa de red para multisite que replica la configuración de Vigilante desde el sitio principal al resto y unifica el login bloqueándolo en los subsitios (opcional).

== Description ==

**Vigilante Network Sync** complementa el plugin de seguridad **Vigilante** (de Fernando
Tellado) en instalaciones **WordPress multisite**. Vigilante guarda su configuración por
sitio y no tiene panel de red; este plugin añade esa capa que le falta.

* **Sincroniza** la configuración de Vigilante (`vigilante_options`) desde el sitio
  principal al resto de sitios de la red, bajo demanda y con **registro por sitio**.
* Permite **elegir el sitio principal** (por defecto el de la red, normalmente el ID 1,
  pero configurable por si los IDs cambian).
* **Login unificado por bloqueo** (opcional): el login solo se hace en el sitio principal;
  los subsitios responden **404** a cualquier intento de acceso (`wp-login.php` y `slug`)
  **sin revelar el slug secreto**, con la misma página que sirve Vigilante. Así el **2FA se configura una sola vez** y la cookie de
  auth de red da acceso al resto.
* **No hace nada si Vigilante no está activo** y está diseñado para **no romper el acceso**
  (diseño *fail-open*; el sitio principal nunca se bloquea).

Este plugin **no modifica Vigilante**: solo lee y escribe su opción de configuración.

**Requisitos:** WordPress multisite, Vigilante activo en la red.

= Distribución y actualizaciones =

Se distribuye fuera de WordPress.org mediante **GitHub Releases** + la librería *Plugin
Update Checker*, por lo que las instalaciones reciben las actualizaciones con la interfaz
nativa de WordPress (incluido el *toggle* de auto-update por plugin).

== Installation ==

1. Sube la carpeta `vigilante-network-sync/` a `wp-content/plugins/`.
2. En **Network Admin → Plugins**, activa el plugin **en red** (Network Activate).
3. Ve a **Network Admin → Configuración → Vigilante Sync**.
4. Elige el sitio principal y pulsa **«Sincronitza ara»**.

== Frequently Asked Questions ==

= ¿Modifica el plugin Vigilante o sus archivos? =

No. Solo lee y escribe la opción `vigilante_options` de cada sitio. No toca el código de
Vigilante.

= ¿Funciona sin Vigilante? =

No hace nada útil sin Vigilante activo, y nunca escribe configuración si no detecta el
plugin (comprueba `VIGILANTE_VERSION`).

= ¿Sincroniza el 2FA? =

No por defecto. Los secretos de 2FA viven en tablas por sitio (TOTP cifrado con `AUTH_KEY`)
y no se pueden sincronizar copiando opciones: copiar `method=totp` sin el secreto dejaría al
usuario sin poder validar. Por eso `login_security.two_factor` se **preserva por sitio**.
Hay una casilla para copiar también la config de 2FA, recomendable **solo si el método es
e-mail**. La solución para 2FA único es el **modo bloqueo**: todos inician sesión por el
sitio principal y configuran el 2FA una sola vez; la cookie de red cubre el resto.

= ¿Qué pasa con .htaccess y wp-config.php? =

Son únicos y compartidos en la red. Desde **Vigilante 2.9.8** eso ya lo impone el propio
Vigilante: solo el sitio principal (y un administrador de red) puede escribirlos, y los
subsitios ven esas secciones en modo solo lectura con los valores del principal. En
consecuencia, este plugin **ya no copia** esos ajustes a los subsitios: no tendrían efecto.
El sync replica el resto, la configuración de PHP-runtime, que sí es por sitio.

= ¿Y si me quedo fuera por el bloqueo de login? =

El sitio principal **nunca** se bloquea, así que siempre tienes una puerta abierta. Además,
puedes definir en `wp-config.php`:

`define( 'VIGSYNC_DISABLE_LOGIN_GUARD', true );`

Esto desactiva el bloqueo sin tocar la base de datos (también se acepta el antiguo
`VIGSYNC_DISABLE_REDIRECT`). Y al ser un plugin normal, siempre puedes desactivarlo o
borrarlo para recuperar el acceso.

= ¿Subdirectorio o subdominio? =

Pensado y probado para **multisite en subdirectorio** (mismo dominio), donde la cookie de
auth de red se comparte. En **subdominio** la cookie no se comparte: bloquear el login de
los subsitios te dejaría fuera de sus wp-admin, por eso el plugin **deshabilita el bloqueo
y avisa** en redes de subdominio. La sincronización de configuración sí funciona igual.

= ¿Sobrescribe las listas de IPs de cada sitio? =

No por defecto. Se preservan por sitio las listas de IPs y de User-Agents, la CSP
`report-uri`, la configuración de 2FA y los destinatarios adicionales de avisos; hay una
casilla para copiar también las listas. Al copiarlas, las entradas de IP que nunca podrían
coincidir se descartan con el mismo validador que usa Vigilante 2.9.9 al guardar y se nombran
en el log del sync. Desde Vigilante 3.0.11, Vigilante tampoco guarda en un subsitio las líneas
nuevas de la lista negra que bloquearían a personas o al propio sitio, y el log también las
nombra (desde Vigilante 3.0.12, con el motivo: por ejemplo, qué navegadores bloquearía). Además, cualquier campo que Vigilante declare como dato del usuario del
sitio y que este plugin no conozca se preserva por defecto.

== Changelog ==

= 2.1.7 - 2026-12-31 =
* **Revisado y validado contra Vigilante 3.4.0** desde la 3.3.0: el sync sigue funcionando igual
  y respeta los ajustes nuevos (las rutas sin control de bots y las fuentes de la Content Security
  Policy de cada sitio no se copian ni se borran). Solo cambia la compatibilidad declarada, así que
  en las redes que actualicen a la 3.4.0 ya no sale el aviso de «versión más nueva que la validada».

= 2.1.6 - 2026-12-21 =
* **Revisado y validado contra Vigilante 3.3.0** sobre el diff completo desde la 3.2.2: todo lo
  que usa este plugin sigue igual (el nuevo `security.txt` va en su propia opción y el sync no la
  toca). Solo cambia la compatibilidad declarada, así que en las redes que actualicen a la 3.3.0
  ya no sale el aviso de «versión más nueva que la validada».

= 2.1.5 - 2026-12-16 =
* **Revisado y validado contra Vigilante 3.2.2** sobre el diff completo desde la 3.2.1: todo lo
  que usa este plugin sigue igual. Solo cambia la compatibilidad declarada, así que en las redes
  que actualicen a la 3.2.2 ya no sale el aviso de «versión más nueva que la validada».

= 2.1.4 - 2026-12-13 =
* **Revisado y validado contra Vigilante 3.2.1** sobre el diff completo desde la 3.2.0: todo lo
  que usa este plugin sigue igual. Solo cambia la compatibilidad declarada, así que en las redes
  que actualicen a la 3.2.1 ya no sale el aviso de «versión más nueva que la validada».

= 2.1.3 - 2026-12-04 =
* **Revisado y validado contra Vigilante 3.2.0** sobre el diff completo desde la 3.1.1: todo lo
  que usa este plugin sigue igual. Solo cambia la compatibilidad declarada, así que en las redes
  que actualicen a la 3.2.0 ya no sale el aviso de «versión más nueva que la validada».

= 2.1.2 - 2026-12-02 =
* **Revisado y validado contra Vigilante 3.1.1** sobre el diff completo desde la 3.1.0: todo lo
  que usa este plugin sigue igual. Solo cambia la compatibilidad declarada, así que en las redes
  que actualicen a la 3.1.1 ya no sale el aviso de «versión más nueva que la validada».

= 2.1.1 - 2026-11-22 =
* **Revisado y validado contra Vigilante 3.1.0** sobre el diff completo desde la 3.0.14, con el zip
  que Fernando Tellado nos pasó antes de publicarla: todo lo que usa este plugin sigue igual, y en
  una red migrada Vigilante sigue leyendo las listas de cada sitio de su propio `vigilante_options`.
* Corregido: con la casilla de listas marcada, una lista vacía del principal borraba la lista
  propia de un subsitio. Ahora una lista vacía del principal no se copia; para vaciar una lista en
  toda la red hay que hacerlo en cada sitio.
* Corregido: el aviso de «versión más nueva que la validada» seguía saliendo en toda la
  administración de red después de marcar esa versión como compatible.
* Con Vigilante 3.1.0 la lista blanca de login que cuenta en toda la red es la del principal, así
  que ya no se copia a los subsitios: copiarla no cambiaba nada.
* El aviso a los usuarios cuando cambia la URL de acceso (`notify_on_login_url_change`, de cada
  sitio desde la 3.1.0) viaja con el slug de login: si el slug no se copia, se conserva el del
  subsitio.

= 2.1.0 - 2026-11-20 =
* **Preparado para Vigilante 3.1.0 (retirada ordenada).** En una red migrada a la 3.1.0,
  Vigilante aplica una sola configuración de red y cierra él mismo el login de los subsitios.
  Este plugin lo detecta y se aparta: el bloqueo de login de los subsitios deja de actuar y
  «Sincronizar ahora» solo copia las listas de IPs y User-Agents del principal, si la casilla está
  marcada. La pantalla avisa de que, si no se usa esa copia, el plugin ya se puede desactivar.
* El bloqueo de login ya no actúa en los subsitios con un dominio propio (mapeado): no comparten la
  cookie del principal y sus administradores se quedaban sin poder entrar.
* El bloqueo de login de los subsitios se aparta en cuanto Vigilante trae su cierre nativo, que
  funciona desde que se actualiza, antes de migrar. Con la red todavía sin migrar, la
  sincronización funciona igual que en la 2.0.15; con Vigilante anterior a la 3.1.0, todo.
* Corregido: el bloqueo de login dejaba ver el formulario de un subsitio con una acción inventada
  (`?action=loquesea`), porque wp-login.php la convierte en la pantalla de acceso, y solo cerraba
  las peticiones GET (wp-login.php también pinta el formulario con HEAD o PUT). Ahora solo pasan
  los POST y las pantallas que wp-login.php conoce de verdad.
* El estado del cierre nativo de Vigilante se comprueba subsitio a subsitio.

= 2.0.15 - 2026-11-19 =
* **Revisado y validado contra Vigilante 3.0.14** (y 3.0.12 y 3.0.13) sobre los diffs completos
  desde 3.0.11: las funciones de Vigilante que usa este plugin no cambian. La única clave nueva
  del esquema, `firewall.protect_upgrade_folders` (3.0.13), es un ajuste de fichero compartido y
  el sync ya la preserva en cada subsitio porque lee esa lista del propio Vigilante.
* **Mejorado: el log usa el aviso de Vigilante sobre las líneas que no guarda.** Desde la 3.0.12,
  Vigilante dispara `vigilante_firewall_lines_dropped` con las líneas de la lista negra que
  descarta al guardar. El sync la escucha durante su escritura y ya no llama al validador de
  Vigilante a mano, de modo que la acción salta una sola vez por subsitio también para cualquier
  otro plugin que la escuche. El log dice ahora el motivo de cada línea (los navegadores que
  bloquearía, el navegador de quien sincroniza o el propio WordPress). Con Vigilante 3.0.11 se
  mantiene el cálculo anterior.

= 2.0.14 - 2026-11-08 =
* **Revisado y validado contra Vigilante 3.0.11** (y 3.0.10) sobre el diff completo desde 3.0.9:
  el esquema, los campos de datos del usuario, la réplica del 404 del login oculto y los hooks de
  login no cambian.
* **Mejorado: el log nombra las líneas de la lista negra que Vigilante no guarda en un
  subsitio.** Desde la 3.0.11, Vigilante descarta al guardar las líneas nuevas de la lista negra
  de User-Agents que bloquearían a personas o al propio sitio, y las direcciones del propio sitio
  de la lista negra de IPs. Con la casilla de copiar listas, una línea antigua del principal no
  llegaba a un subsitio que no la tuviera, en silencio. Ahora el log la nombra en cada
  sincronización, y el mensaje de «ya sincronizado» deja de atribuir la diferencia solo al
  esquema.

= 2.0.13 - 2026-10-31 =
* **Corregido: con el bloqueo de login activo, el slug de custom-login viaja siempre a los
  subsitios.** Si la casilla del slug estaba desmarcada y un subsitio no tenía el login oculto de
  Vigilante, Vigilante 3.0.9 no capturaba allí la copia de la página 404 del tema: el bloqueo servía
  la página plana (distinguible de una URL inexistente) y `wp-admin` redirigía a wp-login.php en
  lugar de dar 404. Ahora el bloqueo fuerza la copia del slug y la pantalla lista los subsitios que
  aún no lo tienen.

= 2.0.12 - 2026-10-31 =
* **Corregido: el 404 de los subsitios vuelve a ser idéntico al de Vigilante.** Vigilante 3.0.9
  responde al login oculto con una copia de la página 404 del tema (o una página plana fija) y sin
  cookies; el bloqueo de red respondía con la página antigua (`wp_die()`), que se distinguía de una
  URL inexistente y dejaba pasar la cookie de prueba de wp-login.php. Ahora reproduce la misma copia
  y, sin copia, la misma página plana byte a byte.
* **Revisado y validado contra Vigilante 3.0.9** sobre el diff completo desde 3.0.8: los puntos de
  acoplamiento del sincronizador no cambian.

= 2.0.11 - 2026-10-24 =
* **Revisado y validado contra Vigilante 3.0.8** sobre el diff completo desde 3.0.7, sin cambios en
  el sincronizador: solo se actualiza la cabecera de compatibilidad. La 3.0.8 corrige un error 500
  con WPML en el 404 del wp-admin oculto (`wp_die()` en `plugins_loaded`); nuestro bloqueo de login
  usa `wp_die()` en `login_init`, cuando el conmutador de idioma ya existe, y no le afecta.

= 2.0.10 - 2026-10-15 =
* **Revisado y validado contra Vigilante 3.0.7** sobre el diff completo desde 3.0.1, sin cambios en
  el sincronizador.
* Vigilante 3.0.7 retira «Protect wp-cron.php», que bloqueaba también el cron del servidor y
  paraba las tareas programadas (en una red, de todos los sitios). El sync deja de preservar ese
  ajuste en cada subsitio, porque sigue la lista de Vigilante, y el residuo desaparece con la
  próxima sincronización.

= 2.0.9 - 2026-09-23 =
* **Corregido: el aviso de segundo factor divergente marcaba sitios que no divergían.** Vigilante
  3.0.0 guardaba un `"0"` literal en la lista de roles del 2FA al desmarcar la primera casilla (la
  3.0.1 ya no lo escribe, pero no limpia lo guardado), y se contaba como un rol más. Y un sitio con
  el 2FA activado sin ningún rol real no pide segundo factor a nadie, pero se contaba como una
  política activa. Los dos casos siguen ahora el criterio de Vigilante.
* **Revisado y validado contra Vigilante 3.0.1** sobre el diff completo desde 3.0.0, sin cambios en
  el sincronizador. Vigilante ya no fusiona sus listas con los valores de fábrica al leerlas; el
  sync copia la opción del principal tal como está guardada, así que el subsitio queda igual que
  el principal, antes y ahora.

= 2.0.8 - 2026-09-19 =
* **Corregido: en una red detrás de un proxy público, los subsitios veían a todos los visitantes
  con la misma IP.** Vigilante 2.11.9 añadió `firewall.trusted_proxies` (la lista de pares desde
  los que se acepta la cabecera reenviada) y la declaró como dato del sitio, así que se preservaba
  del destino; pero `trusted_proxy_header` sí se copiaba, y los subsitios quedaban con la cabecera
  puesta y la lista vacía. Con la lista vacía Vigilante solo acepta la cabecera desde una dirección
  de la propia red privada (o de Cloudflare, para `CF-Connecting-IP`), de modo que detrás de un
  proxy público el subsitio descartaba la cabecera y resolvía la dirección del proxy: las listas de
  IP no coincidían nunca y el bloqueo de login y el *rate limiting* se acumulaban sobre una sola
  dirección. Las dos claves describen el mismo hosting o CDN, que es único para toda la
  instalación, y ahora se propagan juntas.
* **Nuevo: aviso de segundo factor divergente.** Desde Vigilante 2.11.10 la política de 2FA es la
  unión de lo que pide cada sitio de la red, así que un `two_factor` residual en cualquier subsitio
  impone segundo factor a cuentas de toda la instalación. La página de Vigilante Sync lista ahora
  los sitios cuya configuración difiere de la del principal, y con una versión de Vigilante que
  decida el 2FA por red, copiarlo pasa a ser lo recomendable (la advertencia sobre los secretos
  TOTP ya no aplica: la matrícula se busca en todos los sitios que la cuenta puede alcanzar).
* **Revisado y validado contra Vigilante 3.0.0** sobre el diff completo desde 2.11.3 (treinta y
  cuatro ficheros modificados, cinco nuevos). Los cuatro puntos de acoplamiento siguen intactos, y
  el propio código de Vigilante documenta ahora que este plugin lee `get_user_data_keys()`.
* ⚠️ Vigilante 3.0.0 acumula las correcciones de las 2.11.4–2.11.12, que no se publicaron por
  separado, e incluye muchas de seguridad en multisitio (entre ellas un salto del segundo factor
  usando un subsitio como puerta). Conviene actualizar.

= 2.0.7 - 2026-09-09 =
* **Corregido: el log reportaba un error de escritura inexistente.** Lo que se guarda en
  `vigilante_options` nunca es el payload que enviamos, sino su versión saneada: el validador de
  Vigilante está enganchado como `sanitize_callback` de esa opción, así que toda escritura pasa
  por él. Desde Vigilante 2.11.0 ese saneado descarta las claves que su esquema no declara, de
  modo que si la configuración del sitio principal arrastra alguna, `update_option()` devuelve
  `false` en cada pasada y el sync marcaba error en todos los subsitios, siempre, con la
  configuración correctamente replicada. Ahora se distingue ese caso de un fallo de escritura real.
* **Revisado y validado contra Vigilante 2.11.2** sobre el diff completo desde 2.10.5.
  `get_default_options()` es byte a byte idéntica (el esquema no cambia) y los cuatro métodos de
  los que depende el sincronizador siguen igual. El bloqueo de login de los subsitios tampoco se
  ve afectado.
* ⚠️ Vigilante 2.11.0 y 2.11.2 son publicaciones de seguridad importantes: conviene actualizar.
  Los dispositivos recordados para el segundo factor tendrán que verificarse una vez más.
* ⚠️ La limpieza de credenciales de Vigilante 2.11.2 (la línea base de integridad guardaba
  `wp-config.php` en una opción) va por `admin_init` y por sitio: en una red, un subsitio que nadie
  visite conserva esos secretos. Reportado a su autor. Vía manual: visitar una vez el escritorio de
  cada subsitio con Vigilante ya actualizado.

= 2.0.6 - 2026-08-29 =
* **Revisado y validado contra Vigilante 2.10.5**, sin cambios de código. `class-settings.php`
  cambia en un solo bloque, y es una adición (`owns_shared_files()`): el esquema de
  `vigilante_options` no se toca. `class-firewall.php` y `class-ip-utils.php` son idénticos, y de
  `class-login-security.php` solo cambia la vía rápida de wp-admin, que no colisiona con el
  bloqueo de login de los subsitios.
* ✅ Vigilante 2.10.1 corrige el fallo del `.htaccess` en multisite que avisaba la v2.0.5
  y que se reportó a su autor desde este proyecto. Además reabre la ventana de captura de la copia
  del fichero, así que las redes afectadas la recuperan: **ya no hace falta guardar una copia
  manual del `.htaccess` antes de actualizar una red**.
* ⚠️ Vigilante 2.10.3 es una publicación de seguridad (XSS almacenado CVE-2026-81754, salto del
  segundo factor y una escalada en multisite): conviene actualizar.
* ℹ️ Desde Vigilante 2.10.3, en multisite solo los administradores de red pueden gestionar el 2FA,
  las sesiones o el reinicio de contraseña de otros usuarios. No afecta al sincronizador.

= 2.0.5 - 2026-08-26 =
* **Revisado y validado contra Vigilante 2.10.0**, sin cambios de código. `class-settings.php`
  es byte a byte idéntico al de 2.9.9, así que el esquema de `vigilante_options` no cambia, y
  `class-login-security.php` no se toca: el bloqueo de login sigue igual.
* Lo nuevo de 2.10.0 (escritura verificada del `.htaccess`, historial de versiones del fichero y
  recuperación de los ajustes de Cabeceras que borraba la migración de 2.9.8) vive en opciones
  propias y por sitio, fuera de `vigilante_options`: el sincronizador no las toca.
* ⚠️ Nota para redes: en multisite, la reescritura del `.htaccess` tras actualizar Vigilante
  sigue sin aplicarse (asunto de Vigilante, ya reportado al autor), y en 2.10.0 eso también
  impide capturar la copia del fichero en la que se apoya la recuperación de ajustes, que es de
  una sola oportunidad. Antes de actualizar una red a 2.10.0, guarda una copia del `.htaccess`
  del sitio principal.

= 2.0.4 - 2026-08-23 =
* **Revisado y validado contra Vigilante 2.9.9**, sin cambios de comportamiento. La lista de
  ajustes de fichero compartido es idéntica a la de 2.9.8 y el esquema que exige el
  sincronizador sigue intacto.
* Vigilante 2.9.9 retira once ajustes que ningún código leía; dos estaban en la lista de
  excepciones de este plugin (`firewall.country_blocking` y `file_integrity.suspicious_patterns`)
  y se eliminan por ser ya código muerto.
* Al copiar las listas de IPs, las entradas que nunca podrían coincidir se descartan con el
  validador de Vigilante 2.9.9 (`Vigilante_IP_Utils::split_list()`) y se nombran en el log del
  sync, en lugar de propagarse a los subsitios. Solo actúa si la casilla de copiar las listas
  está marcada; las listas de User-Agent no se tocan.
* El nuevo bloqueo temprano de `wp-admin` de Vigilante 2.9.9 no colisiona con el bloqueo de
  login de este plugin, y el SSO por cookie de red sigue intacto.

= 2.0.3 - 2026-08-20 =
* **Alineado con el soporte multisite de Vigilante 2.9.8.** El sync deja de copiar a los
  subsitios los ajustes que solo se escriben en `wp-config.php` y en el `.htaccess`
  (cabeceras de seguridad, hardening de WP y protecciones de ficheros): esos ficheros son
  únicos en la red y solo los escribe el sitio principal, así que copiarlos no hacía nada y
  dejaba en el subsitio una copia local que contradecía el fichero real.
* La lista de esos ajustes se lee de Vigilante (`get_shared_file_settings()`), no está
  duplicada aquí, así que no puede quedar desfasada. Con Vigilante anterior a 2.9.8 el
  comportamiento es el de siempre.
* **Más campos preservados por sitio:** listas de User-Agents del firewall (junto a las de
  IPs) y destinatarios adicionales de avisos. Cualquier campo nuevo que Vigilante declare
  como dato del usuario se preserva por defecto, salvo los que en una red son uniformes por
  definición (cabecera de proxy, bloqueo por país, nombres de usuario inseguros y
  exclusiones del escaneo de integridad), que se siguen propagando.
* Validado contra Vigilante 2.9.8: el esquema cambia (XML-RPC pasa a `wp_hardening`), pero
  la migración se propaga sola. El bloqueo de login sigue siendo necesario: Vigilante 2.9.8
  no incluye ningún login unificado para multisite.

= 2.0.2 - 2026-08-14 =
* Mantenimiento: **validado contra Vigilante 2.9.5** (sin cambios de código). Cabecera
  `Vigilante compat` actualizada a 2.9.5, lo que silencia el aviso informativo del vigilante
  de versión.
* `class-settings.php` de Vigilante es idéntico al de 2.9.2: el esquema de `vigilante_options`
  no cambia y no hacen falta nuevas opciones de sync ni campos preservados.
* Los cambios de 2.9.3/2.9.4 refuerzan el modelo de bloqueo: cierran la fuga del slug por
  `/login` y por el POST anónimo a `/wp-admin`, y corrigen los falsos 404 en URLs de front-end
  que solo contenían «wp-admin».

= 2.0.1 - 2026-07-04 =
* Mantenimiento: **validado contra Vigilante 2.9.2** (sin cambios de código). Cabecera
  `Vigilante compat` actualizada a 2.9.2, lo que silencia el aviso informativo del vigilante
  de versión.
* Los cambios de Vigilante 2.9.x se limitan al escáner de integridad de ficheros; no afectan
  ni al esquema de opciones ni al bloqueo de login. No hacen falta nuevas opciones de sync.

= 2.0.0 - 2026-06-28 =
* **Breaking:** el redirect de login se sustituye por un **bloqueo** en los subsitios. El
  redirect revelaba el slug secreto (`subsite/wp-admin` → `principal/slug/`); ahora los
  subsitios responden 404 sin revelar nada. La opción se migra automáticamente.
* `Vigsync_Login_Redirect` → `Vigsync_Login_Guard`; `login_redirect_enabled` →
  `login_block_enabled`.
* El sync ya no copia la config de 2FA por defecto (`login_security.two_factor` se preserva
  por sitio); nueva casilla `sync_two_factor` (solo recomendable con método e-mail).
* Nuevo kill-switch `VIGSYNC_DISABLE_LOGIN_GUARD` (se mantiene el antiguo).
* Aviso y deshabilitación del bloqueo en redes de subdominio.
* Tests de lógica pura (`tests/`, excluidos del ZIP).

= 1.0.0 - 2026-06-23 =
* Primera versión.
* Sincronización de `vigilante_options` del sitio principal al resto de la red, con
  registro de resultado por sitio.
* Selección de sitio principal configurable (con *fallback* si el ID ya no existe).
* Redirect de login unificado opcional (solo activable con custom-login en el principal),
  con diseño *fail-open*.
* Página de configuración en Network Admin (capability `manage_network_options`, nonces,
  saneado/escapado).
* Preservación de campos por sitio (listas de IPs y `csp.report_uri`).
* Resiliencia: validación de esquema antes de escribir, vigilante de versión con aviso y
  email, kill-switch `VIGSYNC_DISABLE_REDIRECT`, y salvaguarda tras actualizar.
* Auto-actualización vía GitHub Releases (Plugin Update Checker).
* Traducciones: catalán, español e inglés.

Historial completo en `CHANGELOG.md`.

== Upgrade Notice ==

= 2.1.7 =
Compatibilidad validada con Vigilante 3.4.0. Sin cambios de código.

= 2.1.6 =
Compatibilidad validada con Vigilante 3.3.0. Sin cambios de código.

= 2.1.5 =
Compatibilidad validada con Vigilante 3.2.2. Sin cambios de código.

= 2.1.4 =
Compatibilidad validada con Vigilante 3.2.1. Sin cambios de código.

= 2.1.3 =
Compatibilidad validada con Vigilante 3.2.0. Sin cambios de código.

= 2.1.2 =
Compatibilidad validada con Vigilante 3.1.1. Sin cambios de código.

= 2.1.1 =
Compatibilidad validada con Vigilante 3.1.0. Una lista vacía del principal ya no borra la de un
subsitio, y el aviso de versión desaparece al marcarla como compatible.

= 2.1.0 =
Conviene instalarla antes de actualizar a Vigilante 3.1.0: en cuanto se actualice Vigilante, el plugin deja de
cerrar el login de los subsitios, que pasa a cerrar Vigilante, y cuando la red se migre se aparta del todo.

= 2.0.15 =
Compatibilidad validada con Vigilante 3.0.14. El log del sync dice por qué Vigilante no guarda
cada línea de la lista negra, y la acción de Vigilante salta una sola vez por subsitio.

= 2.0.14 =
Compatibilidad validada con Vigilante 3.0.11. Si copias las listas de IPs y User-Agents, el log
del sync dice ahora qué líneas de la lista negra no guarda Vigilante en cada subsitio.

= 2.0.13 =
Si usas el bloqueo de login de los subsitios con la casilla del slug de custom-login desmarcada,
tras actualizar pulsa «Sincronitza ara»: el slug tiene que llegar a cada subsitio para que su 404
sea idéntico al de Vigilante 3.0.9.

= 2.0.12 =
Con Vigilante 3.0.9 el bloqueo de login de los subsitios respondía con una página distinta de la
de Vigilante y de un 404 real, lo que delataba el bloqueo. Actualiza junto con Vigilante 3.0.9.

= 2.0.7 =
Corrige un error de diagnóstico: con Vigilante 2.11.0+ el log podía marcar error de escritura en
todos los subsitios aunque la sincronización fuese correcta. Compatibilidad validada con Vigilante
2.11.2, que es una publicación de seguridad y conviene actualizar.

= 2.0.6 =
Compatibilidad validada con Vigilante 2.10.5, sin cambios de código. Vigilante 2.10.3 es una
publicación de seguridad: se recomienda actualizarlo.

= 2.0.5 =
Compatibilidad validada con Vigilante 2.10.0, sin cambios de código. El aviso de guardar una copia
del .htaccess antes de actualizar una red ya no aplica: corregido en Vigilante 2.10.1.

= 2.0.4 =
Mantenimiento para Vigilante 2.9.9: sin cambios de comportamiento. Limpia dos campos que
Vigilante ha retirado del esquema y depura las entradas de IP imposibles al copiar las listas.

= 2.0.3 =
Alinea el sincronizador con el soporte multisite de Vigilante 2.9.8: deja de copiar los
ajustes de wp-config.php y .htaccess (que ahora solo escribe el sitio principal) y preserva
más campos propios de cada sitio. Recomendada si actualizas a Vigilante 2.9.8.

= 2.0.2 =
Actualización de mantenimiento: valida la compatibilidad con Vigilante 2.9.5 y silencia el
aviso de versión. Sin cambios funcionales.

= 2.0.1 =
Actualización de mantenimiento: valida la compatibilidad con Vigilante 2.9.2 y silencia el
aviso de versión. Sin cambios funcionales.

= 2.0.0 =
Cambio importante: el redirect de login (que revelaba el slug) se sustituye por un bloqueo
404 en los subsitios. La opción se migra sola. Tras actualizar, revisa Network Admin →
Vigilante Sync. Solo para multisite en subdirectorio.

= 1.0.0 =
Primera versión. Requiere WordPress multisite y el plugin Vigilante activo.
