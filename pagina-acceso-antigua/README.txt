PÁGINA DE ACCESO (LOGIN) DE PIDEFÁCIL — COPIA ANTIGUA
=====================================================

Qué es esto
-----------
La pantalla de acceso que tenía la web pública de PideFácil cuando estaba hecha
en ASP.NET (Razor / .cshtml). Se retiró en el commit e660330 («El acceso pasa a
ser un enlace directo a app.pidefacil.es»): desde entonces el botón «Acceso» del
menú lleva directo a https://app.pidefacil.es/Account/LogIn y esta página dejó de
existir. Estos ficheros se han recuperado del historial de git, tal cual estaban
justo antes de ese borrado.

Contenido
---------
Views/Home/Login.cshtml             La página en sí (vista Razor).
Views/Shared/_LayoutMinimo.cshtml   El layout que usa: sin cabecera ni pie.
wwwroot/assets/css/login.css        Estilos propios de la pantalla.
wwwroot/assets/css/base.css         Estilos generales del sitio (el layout los
                                    carga; sin ellos la página se ve rota).
wwwroot/assets/js/login.js          Mostrar/ocultar la contraseña.
wwwroot/assets/img/hero-cajas.webp  Imagen del panel lateral (la usa login.css).
wwwroot/assets/img/favicon.png      Favicon (lo pide el layout).
wwwroot/assets/img/og-pidefacil.png Imagen para redes sociales (og:image).

Las rutas dentro de los ficheros son absolutas desde la raíz del sitio
(/assets/css/..., /assets/img/...), así que el contenido de wwwroot/ debe quedar
colgando de la raíz pública.

Cosas a tener en cuenta
-----------------------
1. El formulario NO inicia sesión ni envía credenciales. Los campos no llevan
   atributo `name` a propósito y el submit es un GET a
   https://app.pidefacil.es/Account/LogIn, de modo que no viaja nada por la URL:
   la sesión se abre de verdad en la plataforma. Si se quiere que esta pantalla
   autentique por su cuenta, hay que montarlo entero (token antifalsificación
   incluido).

2. Sintaxis Razor: en el .cshtml aparece «info@@pidefacil.es» con dos arrobas.
   No es una errata — en Razor «@@» es la forma de escribir una arroba literal.
   Si la página se pasa a HTML plano o a otro motor de plantillas, debe quedar
   «info@pidefacil.es» con una sola.

3. El layout incluye el script de Microsoft Clarity (id mimrnem9zv). No lleva
   Google Tag Manager: se añadió a la web después de retirar esta página.

4. Los textos de ayuda traen el WhatsApp +34 669 19 52 58 y el correo
   info@pidefacil.es. Conviene confirmar que siguen siendo los de contacto.

Origen: repositorio «Pidefacil Web», commit e660330^ (estado previo al borrado).
