=== Premiero Admin Toolkit ===
Contributors: andres-nmg
Tags: admin, tools, snippets, repository, login, dark mode, branding
Requires at least: 5.8
Requires PHP: 7.4
Stable tag: 3.9.4
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Herramientas de administración, personalización e instalación para WordPress.

== Description ==

Premiero Admin Toolkit reúne en una única interfaz herramientas para gestionar código personalizado, organizar el menú de administración, instalar plugins y temas y personalizar la pantalla de acceso.

La pestaña Identidad permite adaptar el nombre y el logo del plugin para cada cliente sin crear versiones separadas. La configuración permanece guardada al actualizar.

La pestaña Apariencia permite personalizar visualmente el administrador de WordPress: menú lateral, barra superior, colores de énfasis, fondos, botones principales y secundarios, colores independientes para títulos y textos, tipografías diferenciadas y un modo oscuro editable. Incluye Maven Pro e IBM Plex Mono como fuentes locales, vista previa y restauración segura de los estilos originales.

La pestaña Monitorización permite emparejar una instalación con Premiero Maintenance Console. La comunicación siempre parte desde WordPress y está firmada. Además de enviar el resumen técnico, el toolkit consulta una cola cerrada de órdenes para comprobar o crear copias con UpdraftPlus Free, reflejar exclusiones y actualizar plugins mediante la API nativa de WordPress. No admite código, hooks, rutas, URLs ni comandos arbitrarios.

La pestaña Copias de Seguridad detecta las copias terminadas de UpdraftPlus y las sincroniza por SFTP con cualquier servidor compatible. Las transferencias se verifican por tamaño, se reanudan cuando quedan incompletas y se reintentan automáticamente. Opcionalmente, la retención remota replica los conjuntos conservados por UpdraftPlus sin modificar UpdraftPlus ni Premiero Maintenance Console.

La pestaña Avisos registra los mensajes mostrados por WordPress y otros plugins en la administración. El administrador puede ocultar avisos concretos, restaurarlos posteriormente y consultar su origen, tipo y frecuencia sin aplicar bloqueos automáticos.

La pestaña Telegram envía a un chat avisos de formularios de Contact Form 7 y Elementor Pro, actualizaciones, errores fatales, seguridad y comentarios pendientes. Cada aviso se activa por separado. El plugin no incluye credenciales: el token y el Chat ID se configuran en cada instalación y el token se guarda cifrado. Opcionalmente permite desactivar emails de WordPress que queden duplicados, solo mientras Telegram esté activo, las credenciales sean válidas y los avisos equivalentes estén marcados.

Desde WordPress 6.9, el Toolkit expone sus funciones como abilities de la Abilities API (categoría `premiero`): avisos de Telegram, código personalizado, monitorización, diagnóstico, consola PHP, comprobaciones HTTP, verificación de páginas, SEO con Rank Math o Yoast y redirecciones. Los plugins MCP compatibles, como Easy MCP AI, las convierten en herramientas MCP. La consola PHP y las reparaciones solo funcionan por MCP con el modo diagnóstico activo y su interruptor propio marcado.

Las actualizaciones estables se distribuyen mediante GitHub Releases desde:

https://github.com/andres-nmg/premiero-admin-toolkit/

== Installation ==

1. Descarga `premiero-admin-toolkit.zip` desde la última Release del repositorio.
2. Sube el archivo desde `Plugins > Añadir plugin > Subir plugin`.
3. Activa Premiero Admin Toolkit.
4. Abre `Premiero` en el menú de administración.

== Frequently Asked Questions ==

= ¿Puedo modificar y redistribuir el plugin? =

Sí. El proyecto se distribuye bajo GPLv3 o posterior. Conserva los avisos de licencia y autoría e indica claramente los cambios realizados.

= ¿Cómo se reciben las actualizaciones? =

WordPress consulta la última Release estable del repositorio público de GitHub. Cuando existe una versión superior, aparece como una actualización normal del plugin.

= ¿La subida SFTP se inicia automáticamente al terminar una copia? =

Sí. Premiero escucha la finalización correcta de UpdraftPlus, espera al menos 60 segundos sin cambios y encola todos los archivos del conjunto. Un escaneo cada 15 minutos sirve de respaldo si el hook no puede procesarse en ese momento. La instalación debe tener WP-Cron operativo.

= ¿Puede el servidor SFTP conservar exactamente las mismas copias que UpdraftPlus? =

Sí. Activa la retención remota en Premiero y configura en UpdraftPlus cuántos conjuntos quieres conservar. Premiero vuelve a subir los archivos remotos que falten y elimina del servidor SFTP los conjuntos que UpdraftPlus retire. Solo se eliminan archivos registrados previamente por Premiero, después de varias comprobaciones y cuando no existen transferencias pendientes.

= ¿Cómo se configuran los avisos por Telegram? =

Crea un bot con @BotFather, escríbele un mensaje y obtén el Chat ID con el método `getUpdates` de la API de Telegram. Introduce el token y el Chat ID en `Premiero > Telegram`, guarda y pulsa Enviar mensaje de prueba. Hasta entonces el módulo no envía nada y los emails de WordPress siguen igual.

= ¿Qué pasa con los emails de WordPress si Telegram falla? =

Con Telegram desactivado, sin credenciales válidas o sin los avisos equivalentes marcados, los emails se envían con normalidad. El email de restablecimiento de contraseña solo se omite para administradores y cuando Telegram confirma la entrega. Si desactivas el email de una actualización automática o de un comentario y un envío concreto a Telegram falla, ese email no se recupera. El email del modo de recuperación y los de los formularios no se pueden desactivar.

= ¿Por qué aparece un mu-plugin de Telegram? =

Su nombre empieza por `00-premiero-telegram-recovery` y lleva un sufijo propio de cada web. Lo crea el Toolkit para que los avisos de errores fatales funcionen aunque el error ocurra antes de cargarlo, y se elimina al desactivar el Toolkit o los dos avisos de errores fatales. No hay que editarlo. Si la carpeta `mu-plugins` no admite escritura, la pestaña lo indica y esos errores tempranos no se avisan.

= ¿Cómo uso las herramientas MCP? =

Necesitas WordPress 6.9 o posterior y un plugin que exponga la Abilities API por MCP. Con Easy MCP AI, marca las abilities `premiero/*` en sus ajustes y aparecerán como `wp_ability_premiero_<nombre>`. Todas exigen un usuario con `manage_options`. Para las de diagnóstico activa el modo diagnóstico en `Premiero > Acerca de`; para la consola PHP y las reparaciones marca además «Permitir consola PHP y reparaciones por MCP».

= ¿Dónde se guardan las redirecciones creadas por MCP? =

Si el plugin Redirection está activo, en Redirection (debe tener su asistente completado). Si no, en la opción `premiero_redirects` del Toolkit, que las aplica con coincidencia exacta de ruta.

= ¿Se avisa de cualquier error fatal? =

No. En `wp-admin` y en el login, WordPress solo genera el enlace de recuperación si el error viene de un plugin o un tema, y limita ese email a uno al día por defecto. El aviso va ligado a ese email y no funciona en multisite. Fuera del admin se avisa de cualquier fatal que ocurra después de cargar los mu-plugins, sin enlace de recuperación y como máximo una vez por hora para cada error.

== Changelog ==

= 3.9.4 =

* Apariencia (preset «Hub»): en WordPress 7, al pasar el ratón por la barra superior, el nombre del sitio, la flecha de plegar el menú y los botones en pastilla se ponían en gris oscuro. Vuelven a usar el color de resaltado.

= 3.9.3 =

* Repositorio: Pro Elements actualizado a la versión 4.4.0.
* Repositorio: nuevo plugin local «SEO Multilingüe» (título y meta description por idioma, slugs traducidos y sitemap con hreflang para TranslatePress y qTranslate-XT).
* Repositorio: nuevos plugins de WordPress.org: SMTP, Yoast SEO, Rank Math SEO, Contact Form 7, Flamingo, Complianz, TranslatePress y Polylang.
* Repositorio: «Optimización» pasa a llamarse «WP-Optimize».
* Pestaña «Repositorio» con el mismo aspecto que «Menú» y «Usuarios»: cabecera con estado, resumen, secciones de Plugins y Temas y tablas con los plugins agrupados por categoría.
* Buscador, filtro por estado (todos, no instalados, instalados) y contador de seleccionados.
* «Marcar no instalados» solo marca lo que aún no está instalado y se ve con el filtro actual.

= 3.9.2 =

* Nueva pestaña «Usuarios»: restricciones de acceso para los administradores que no tienen acceso total. Desactivadas por defecto.
* Lista todos los elementos del menú de administración, con sus subelementos, el plugin de origen y si están agrupados. Se detectan solos, sin listas escritas a mano, y se pueden reescanear.
* Los elementos marcados desaparecen del menú y sus URLs directas responden con un 403. Ocultar un elemento oculta y bloquea también sus subelementos.
* Lista todos los plugins instalados. Los marcados desaparecen de la lista de Plugins y sus acciones por URL (activar, desactivar, borrar, actualizar y editar) quedan bloqueadas.
* Opción para retirar a los administradores restringidos las capacidades de instalar, activar, actualizar, borrar y editar plugins, sin tocar las de temas.
* Campo de slugs adicionales a ocultar, uno por línea.
* Protecciones contra quedarse sin acceso: no se puede activar sin usuarios con acceso total, quien guarda debe seguir en la lista y, si ninguno de los usuarios elegidos sigue siendo administrador, las restricciones dejan de aplicarse.
* El menú del toolkit también se puede ocultar a los administradores restringidos. Para ellos, lo agrupado dentro vuelve a su sitio original del menú.
* No afecta a otros roles, al cron, a WP-CLI ni a la API REST.
* Pestaña «Menú» renovada con el mismo aspecto: muestra los elementos con sus subelementos y su origen, con buscador, filtros y botón para reescanear.
* Se puede agrupar un subelemento suelto (por ejemplo, una página de ajustes de un plugin) sin mover su elemento padre. En su sitio original queda oculto.
* Un elemento agrupado entero muestra sus subelementos en un panel desplegable al pasar el ratón. En el móvil se muestran debajo.
* Los nombres personalizados se aplican también a los subelementos.
* Al abrir una pantalla agrupada, se resalta dentro del menú del toolkit.
* Los cambios del menú se ven nada más guardar, sin recargar la página.
* Los elementos agrupados de un plugin desactivado se conservan en los ajustes sin crear enlaces vacíos.
* Nuevo preset «Hub» en Apariencia: panel de gestión claro con menú lateral en tarjetas, barra superior limpia con plegado del menú, avatares con inicial, escritorio sin noticias de WordPress y botón «Añadir» con accesos directos. Es alternativo a la personalización actual.
* Nuevo preset «Hub» en Login: pantalla de acceso de dos columnas con panel de marca. El crédito sigue su casilla y usa el nombre de Identidad.
* Las tipografías del preset van incluidas en el plugin, sin conexiones externas.
* Botón «Añadir» del preset configurable: se elige qué crear (entradas, páginas, productos, tipos de contenido de otros plugins, medios o usuarios) de una lista detectada de lo instalado.
* Botón «Ver web» junto a «Añadir», que abre la portada (o la URL que se indique) en una pestaña nueva.
* Elementos de la barra superior del preset configurables: se elige cuáles mostrar de los que añaden WordPress y los plugins (detectados al cargar la barra) y se pueden añadir enlaces personalizados.
* Usuarios: los administradores restringidos no ven en la barra superior los enlaces a pantallas que tienen bloqueadas, ni en el admin ni viendo la web.
* Usuarios: el perfil propio y el menú de la cuenta (editar perfil y cerrar sesión) están siempre disponibles, aunque se oculte «Usuarios».
* Barra superior del preset: la cuenta queda siempre visible a la derecha aunque haya muchos elementos; los que no caben quedan por debajo.
* Barra superior del preset: iconos y etiquetas de otros plugins (Rank Math, Elementor) y el buscador alineados y legibles.
* Login normal: opción «Formulario moderno» con el estilo del formulario del Hub, conservando el logo y el fondo, y con color y texto del botón personalizables.

= 3.8.7 =

* La carpeta del plugin responde con la página 404 de WordPress a quien no tiene sesión iniciada (Apache y LiteSpeed), mediante un bloque propio en el `.htaccess` raíz que se retira al desactivar el plugin.
* Los mu-plugins de snippets y de errores fatales llevan un nombre propio de cada web. Los existentes se renombran sin cambiar su contenido.
* La copia anterior de los snippets ya no se guarda como `.bak` accesible desde la web, sino en una carpeta protegida. La copia antigua se traslada y se elimina.
* Eliminadas las marcas del plugin en el HTML público, en la pantalla de acceso y en la cabecera de las redirecciones.
* La migración desde el Admin Toolkit anterior funciona igual, sin nombrarlo en el código.

= 3.8.6 =

* Copias remotas: la conciliación ya no falla en silencio. Si falta la clave SSH, la configuración no es válida o no se puede conectar, guarda el error en el informe y lo muestra en la pestaña.
* Copias remotas: aviso por Telegram (como mucho cada 12 horas) cuando la sincronización se detiene, y aviso de recuperación cuando vuelve a funcionar.
* Copias remotas: los archivos pendientes o en reintento cuyo original ya borró UpdraftPlus pasan a «No disponible» y dejan de bloquear la retención remota del resto de copias.
* Copias remotas: los archivos que nunca llegaron a subirse se cierran sin marcar el conjunto como «configuración anterior», para que no impidan borrar el resto de archivos de la copia.
* Copias remotas: avisos en pantalla de clave SSH sin registrar, sincronización detenida y retención en pausa por archivos pendientes.
* Copias remotas: el contador de intentos se pone a cero cuando el archivo se sincroniza.

= 3.8.5 =

* Herramientas MCP mediante la Abilities API de WordPress 6.9: `premiero/telegram-status`, `premiero/telegram-send`, `premiero/code-get`, `premiero/code-update`, `premiero/monitoring-status`, `premiero/diagnostics-list`, `premiero/diagnostics-run`, `premiero/diagnostics-repair`, `premiero/php-run`, `premiero/http-check`, `premiero/verify-page`, `premiero/seo-head`, `premiero/seo-update` y `premiero/redirect-manage`.
* Telegram: consultar el estado de los avisos y enviar mensajes al chat de la web.
* Código: leer los snippets PHP, el HTML y el CSS, y escribir código nuevo. Por defecto se añade al final; también se puede sustituir un fragmento exacto o reemplazar el bloque. El PHP se valida antes de guardarse.
* Monitorización: estado de la conexión con la consola de mantenimiento, sin enviar nada.
* Diagnóstico: listar y ejecutar las comprobaciones, aplicar reparaciones con vista previa y ejecutar la consola PHP personalizada. Todo queda en el historial marcado como «(MCP)».
* Nuevo interruptor «Permitir consola PHP y reparaciones por MCP» en `Premiero > Acerca de`, apagado por defecto.
* Comprobación HTTP de URLs externas con cadena de redirecciones, tiempos y certificado SSL, con protección contra peticiones a IPs privadas, loopback y link-local.
* Verificación de páginas del propio sitio y lectura de las etiquetas SEO y JSON-LD servidas, indicando si las genera Rank Math o Yoast.
* Escritura del SEO de un post con Rank Math o Yoast, con valores antes y después y limpieza de la caché SEO del post. Rank Math solo publica og:image si la imagen está en la biblioteca de medios.
* Gestión de redirecciones 301/302 con el plugin Redirection o, si no está activo, con almacenamiento propio del Toolkit. Se rechazan orígenes de otros dominios y bucles.

= 3.8.4 =

* Eliminada la pestaña y el submenú «Servidor MCP». StifLi Flex MCP deja de ir incluido en el Toolkit y ya no se instala ni se activa automáticamente.
* En las webs donde Flex MCP ya estaba instalado, el plugin se conserva y vuelve a mostrar su propio menú de administración.
* Repositorio: StifLi Flex MCP pasa de los paquetes locales al catálogo de WordPress.org.
* Repositorio: añadidos Easy MCP AI y Greenshift al catálogo de plugins de WordPress.org, y el tema GreenShift al de temas.
* Repositorio: retirado reSmush.it del catálogo.

= 3.8.3 =

* Nueva pestaña Telegram con avisos de Contact Form 7, Elementor Pro, actualizaciones, errores fatales, seguridad y comentarios pendientes, cada uno con su propia casilla.
* El plugin no incluye credenciales: el token y el Chat ID se configuran en cada instalación. El token se guarda cifrado y no vuelve a mostrarse. Opcionalmente se pueden definir con `PRM_TG_TOKEN` y `PRM_TG_CHAT_ID` en `wp-config.php`.
* Un mu-plugin gestionado por el Toolkit avisa también de los errores fatales que ocurren antes de cargarlo. Los fatales fuera del admin se avisan sin enlace de recuperación, como máximo una vez por hora para cada error.
* Permite desactivar emails duplicados de WordPress, solo con Telegram activo, credenciales válidas y los avisos equivalentes marcados. El email de restablecimiento de contraseña solo se omite para administradores y con la entrega confirmada. El email de recuperación y los de formularios no se pueden desactivar.

= 3.8.2 =

* El error de emparejamiento muestra el motivo y el código que devuelve la consola.
* Si la consola indica que la instancia pertenece a otro dominio (sitio clonado), se regenera la identidad local y se reintenta automáticamente con el mismo token.

= 3.8.1 =

* La conexión con la consola de mantenimiento migra automáticamente la URL antigua de la consola, sin necesidad de volver a emparejar.

= 3.8.0 =

* Nueva pestaña «Servidor MCP» que incrusta el panel de administración de StifLi Flex MCP dentro del Toolkit, bajo «Ajustes».
* El menú lateral independiente de Flex MCP se oculta y se sustituye por el submenú «Servidor MCP».
* Los enlaces internos de Flex MCP se reescriben hacia la pestaña embebida, incluidas sus sub-pestañas y los formularios que redirigen tras guardar.
* Los assets de Flex MCP se cargan únicamente en la pestaña embebida.
* Auto-instalación y activación de Flex MCP desde un paquete local cuando no está instalado, conservando su ruta normal de actualización.
* Suprimido el asistente de incorporación independiente de Flex MCP para que no escape del panel embebido.

= 3.7.1 =

* El análisis heurístico de patrones sospechosos excluye el Core (wp-admin, wp-includes), las librerías /vendor/ y /node_modules/ y la propia carpeta del Toolkit, que contiene funciones de riesgo por diseño y generaba falsos positivos sobre sí mismo.
* Los comentarios de bloque y de línea se ignoran durante el análisis: las funciones citadas en documentación, anotaciones phpcs o prosa ya no producen avisos.
* Cada archivo aparece una sola vez con sus patrones agrupados y dos niveles de relevancia: «Prioridad alta» sólo cuando el mismo archivo combina decodificación, descompresión y ejecución dinámica, o cuando una superglobal se ejecuta dentro de la propia llamada (eval/assert).
* Las coincidencias de baja relevancia (base64_decode, gzinflate, hex2bin, assert, move_uploaded_file aislados) se cuentan aparte y dejan de llenar el listado.
* La ubicación eleva el resultado a «Revisar» sin clasificarlo como malware: PHP inesperado en la raíz o en wp-content/uploads/.
* Las coincidencias siguen mostrándose como «coincidencias a revisar», nunca como malware confirmado.
* Nueva presentación en dos fichas para «Historial e informe»: el historial reciente con su acción de limpieza y el informe con copia al portapapeles.
* La ausencia de DISALLOW_FILE_EDIT se muestra como recomendación de seguridad y no como problema.
* Las redirecciones externas de .htaccess se muestran como información a revisar.
* Corregidos los fondos blancos de la pestaña Diagnóstico cuando el Toolkit usa modo oscuro.
* Nueva presentación en fichas para «Información básica del sistema».
* Añadidos los botones «Limpiar editor» y «Limpiar salida» en Premiero PHP Console.

= 3.7.0 =

* Nueva pestaña Diagnóstico con comprobaciones y reparaciones que se ejecutan siempre bajo demanda.
* Visor de logs con una ficha de estado compacta y sin exponer rutas absolutas del servidor.
* Consola PHP con aspecto de terminal integrado y advertencia de ejecución más discreta.

= 3.6.5 =

* Al finalizar una actualización se refresca el estado nativo de plugins, temas y WordPress antes de informar a la consola.
* La actualización del estado se intenta también cuando WordPress informa que el paquete ya no está pendiente.

= 3.6.4 =

* Si un comando se ejecuta desde una visita administrativa, el plugin se reactiva de forma controlada cuando estaba activo antes de actualizar.
* La operación falla de forma explícita si WordPress no puede completar esa reactivación.

= 3.6.3 =

* El polling de comandos pasa a ejecutarse cada minuto y las visitas administrativas consultan también los comandos pendientes.
* Después de actualizar se refrescan los metadatos nativos de WordPress y se envía inmediatamente una nueva instantánea a la consola.

= 3.6.2 =

* El actualizador remoto carga expresamente la API de archivos de WordPress cuando se ejecuta desde WP-Cron.
* Corregida la excepción inmediata al iniciar `Plugin_Upgrader` fuera de una petición administrativa.

= 3.6.1 =

* La finalización de una copia iniciada remotamente se reconcilia inmediatamente al devolver el control UpdraftPlus.
* Las visitas administrativas y «Enviar estado ahora» permiten reanudar una operación si WP-Cron se retrasa.
* La antigüedad predeterminada admitida para reutilizar una copia correcta pasa a siete días.

= 3.5.13 =

* Los selectores, radios, casillas, focos y contornos utilizan el color de énfasis configurado en todos los modos.
* Corregida la muestra visual del selector de color y unificados sus bordes, estados hover y foco.
* Revisada la respuesta adaptable completa de la pestaña Apariencia para tablet y móvil.

= 3.5.12 =

* El nuevo diseño de pestañas forma parte ahora del propio Toolkit y no depende de activar Apariencia.
* El granate Premiero se utiliza como énfasis predeterminado y se sustituye por el color configurado cuando corresponde.

= 3.5.11 =

* Unificado el diseño de pestañas.
* Las pestañas se muestran directamente sobre el lienzo, con una línea base fina y subrayado exclusivo para hover y estado activo.
* El nuevo patrón se aplica a cualquier paleta mientras la personalización visual esté activada.

= 3.5.10 =

* Reproducido el patrón real de pestañas de premiero.es: fondo crema en las inactivas, hover blanco y pestaña activa fundida con el contenido.
* La línea granate aparece bajo las pestañas inactivas y desaparece bajo la activa.
* Eliminado definitivamente el espacio entre la navegación y el panel del Toolkit.

= 3.5.9 =

* Integradas las pestañas del Toolkit con el panel de contenido inferior, sin separación visual entre ambos.
* Sustituidos los fondos azules de plugins activos, controles seleccionados, avisos y focos por la paleta Premiero.
* Perfil y gestión de usuarios utilizan paneles blancos con borde y profundidad sobre el fondo crema.
* Ocultado el selector nativo de esquemas de color cuando la personalización del Toolkit está activa.

= 3.5.8 =

* Rediseñadas las pestañas del preset Premiero como una barra blanca continua, sin cajas individuales.
* La pestaña activa se identifica mediante una línea inferior granate y el hover deja de utilizar el azul de WordPress.

= 3.5.7 =

* Los botones secundarios del preset Premiero no tienen relleno y heredan visualmente el fondo blanco o crema de la superficie donde aparecen.
* Todos los botones y pestañas utilizan el redondeado de la identidad visual Premiero.
* El preset Premiero se conserva internamente al personalizar después alguno de sus colores.

= 3.5.6 =

* Eliminados los estados azules heredados de WordPress en el hover del menú y la barra superior.
* Rediseñadas las pestañas con borde granate y estado activo relleno según la identidad Premiero.
* Aplicado el color de énfasis a los bordes de botones secundarios sin fondo principal.
* Organizadas las pantallas nativas de Ajustes en cajas blancas con profundidad sobre el fondo crema.

= 3.5.5 =

* Ajustada la paleta Premiero para que el granate protagonice enlaces, pestañas, selecciones y botones secundarios.
* El verde deja de utilizarse como color global y queda reservado a estados semánticos puntuales como éxito o destacado.

= 3.5.4 =

* Añadido el ajuste rápido «Usar colores Premiero» con la identidad crema, granate, verde y gris cálido de la marca.
* La paleta Premiero se aplica como una base clara y mantiene todos sus colores editables individualmente.

= 3.5.3 =

* Corregido el fondo claro residual del panel lateral en el detalle individual de medios.

= 3.5.2 =

* Añadida profundidad visual a las pantallas nativas de Ajustes cuando se utiliza el modo oscuro.
* Adaptados al modo oscuro los modales de medios de WordPress y las ventanas emergentes de los plugins Premiero.
* Corregidas las columnas calculadas del libro de movimientos y las franjas claras del flujo de Maintenance Console.
* Reforzado el contraste de filtros, etiquetas, contadores, cabeceras y estados secundarios únicamente en modo oscuro.

= 3.5.1 =

* Añadidos colores independientes para botones principales y secundarios, incluido el color de sus textos.
* Corregido el contraste oscuro en Código, Avisos, Menú y zonas nativas de edición y publicación de WordPress.
* Reforzado el modo oscuro de otros plugins de Premiero.
* Ajustadas cabeceras, pies de tabla, campos, etiquetas, estados neutros y CodeMirror para evitar superficies claras o textos ilegibles.

= 3.5.0 =

* Añadida la pestaña Apariencia junto a Identidad, con una interfaz visual coherente con el resto del Toolkit.
* Incorporada personalización del menú lateral, barra superior, color de énfasis, fondos, paneles y texto.
* Añadidos modos claro personalizado y oscuro con paletas recomendadas editables.
* Incluida selección de tipografía mediante fuentes locales del dispositivo, sin conexiones externas.
* Añadida una vista previa en tiempo real y controles para activar, desactivar o restaurar la apariencia original de WordPress.
* Los ajustes se validan antes de guardarse y los estilos se aplican únicamente en la administración.
* Separados los colores y las tipografías de títulos, texto principal y texto secundario.
* Incluidas localmente Maven Pro e IBM Plex Mono con sus licencias OFL y un ajuste rápido de tipografías Premiero.
* Reforzada la compatibilidad oscura del Toolkit y de otros plugins de Premiero.

= 3.4.3 =

* Eliminados por completo los avisos de demostración incluidos en 3.4.2.
* Añadida una migración automática que limpia las demostraciones ya registradas al actualizar.
* Unificada la identidad de un mismo aviso entre Escritorio, Plugins y el resto de pantallas del administrador.
* Los avisos equivalentes se consolidan en una sola ficha y conservan su estado oculto.
* Incorporada detección de avisos y banners añadidos dinámicamente después de cargar la página.
* Ampliada la captura en administración normal, administración de red, administración de usuario y paneles dinámicos de plugins.
* Excluidos los mensajes operativos temporales del editor de bloques, como guardado, publicación y confirmaciones tipo snackbar.
* La ocultación nativa se guarda aunque se cambie de pantalla inmediatamente después de pulsar la X.
* Los paneles dinámicos que reutilizan un contenedor recalculan el aviso y nunca heredan una ocultación anterior por error.
* Corregido el responsive del buscador y de las fichas de avisos en tablet y móvil.
* Sin cambios en la consola, copias SFTP ni el resto de módulos.

= 3.4.2 =

* Añadida la pestaña Avisos para registrar los mensajes mostrados en la administración de WordPress.
* Incorporado control manual para ocultar, restaurar o eliminar avisos del registro.
* Los avisos conservan origen, tipo, pantalla, frecuencia y fechas de aparición.
* Incluidos búsqueda, filtros, acciones en bloque y una interfaz responsive coherente con el Toolkit.
* Ningún aviso se oculta automáticamente, evitando silenciar errores importantes sin autorización.
* La X nativa de WordPress guarda la ocultación de forma persistente y reversible.
* Añadidos dos avisos de prueba persistentes para comprobar el flujo real de registro y ocultación.

= 3.4.1 =

* Añadida sincronización automática por SFTP de los backups terminados de UpdraftPlus con cualquier servidor compatible.
* Incorporados detector de backups, cola persistente, cliente SFTP, worker y verificador independientes.
* Las transferencias incompletas se reanudan y los fallos se reintentan con espera progresiva.
* Los archivos se publican desde un temporal .part y se marcan como sincronizados únicamente después de verificar el tamaño remoto.
* Añadida reconciliación automática: recupera archivos eliminados del servidor SFTP y puede replicar de forma segura la retención configurada en UpdraftPlus.
* La actividad se agrupa por copias de UpdraftPlus, muestra el progreso de sus archivos y separa el historial ya eliminado.
* Los estados de subida interrumpidos se recuperan al verificar el archivo definitivo y la retención se revisa al terminar la cola.
* Los borrados remotos se realizan por conjuntos, con margen de seguridad, sin transferencias pendientes y únicamente sobre archivos registrados por Premiero.
* Las contraseñas se guardan cifradas y la clave SSH del servidor se verifica en conexiones posteriores.
* Añadido phpseclib 3 y actualizado el empaquetado de Releases para incluir sus dependencias.
* La consola continúa leyendo sin cambios el estado original de UpdraftPlus.

= 3.3.5 =

* Wordfence informa por separado el total de incidencias y los avisos que corresponden únicamente a actualizaciones.
* La consola puede filtrar centralmente las actualizaciones sin ocultar vulnerabilidades, malware u otros hallazgos.

= 3.3.4 =

* Evitado que los avisos de actualización de Wordfence se dupliquen como incidencias de seguridad en Premiero Maintenance Console.
* Se siguen informando las vulnerabilidades, el malware, los archivos alterados y el resto de hallazgos de seguridad de Wordfence.

= 3.3.3 =

* Renovada la pestaña Acerca de con una presentación responsive, accesos rápidos y soporte integrado.
* Conservado el funcionamiento de las herramientas, la identidad personalizada y la monitorización.
* Añadida la licencia GPL completa y documentación preparada para distribución pública.

= 3.3.2 =

* El fondo oscuro de logos y favicons se aplica únicamente a imágenes predominantemente claras.

= 3.3.1 =

* Añadido el favicon de la instalación a los datos visuales enviados a la consola.

= 3.3.0 =

* Añadida conexión de solo lectura con Premiero Maintenance Console.
* Incorporados emparejamiento de un solo uso, firma HMAC, sincronización cada doce horas y reintentos con backoff.
* Añadidos estados resumidos de WordPress, PHP, actualizaciones, UpdraftPlus y Wordfence.
* Añadido cálculo semanal y cacheado del tamaño de la instalación.

= 3.2.2 =

* Versión de prueba para validar la detección y distribución automática de actualizaciones desde GitHub Releases.

= 3.2.1 =

* Añadida validación de sintaxis, copia de seguridad y escritura atómica para los snippets PHP.
* Reducida la carga del plugin en el frontend y en las páginas generales del administrador.
* Añadida caché temporal para errores al consultar las actualizaciones de GitHub.
* Corregido el fallback del HTML insertado al inicio del body.
* La biblioteca multimedia solo se carga en las pestañas Login e Identidad.

= 3.2.0 =

* Añadida migración automática desde el Admin Toolkit anterior.
* Se conservan las opciones existentes y la identidad anterior.
* Se importa el logo anterior y se migra el MU-plugin de snippets evitando ejecuciones duplicadas.
* El plugin anterior queda inactivo después de la migración para que pueda eliminarse de forma segura.

= 3.1.0 =

* Añadida configuración de identidad personalizada con activación, nombre y logo del cliente.
* La identidad configurada se aplica al menú, la cabecera, la ficha del plugin, los textos y la pantalla de acceso.
* La configuración de cada cliente se conserva durante las actualizaciones.

= 3.0.1 =

* Añadido soporte para actualizaciones desde GitHub Releases.
* Añadida documentación para distribución como proyecto de código abierto.

= 3.0.0 =

* Revisión visual y responsive.
* Unificación de las herramientas de inyección de código.
* Mejoras de experiencia en Menú, Repositorio y Login.
