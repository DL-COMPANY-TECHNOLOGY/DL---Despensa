# DL DESPENSA · El inventario de tu casa

App de **DL COMPANY -TECHNOLOGY-** para saber qué hay en casa, usar primero lo que se va a vencer y armar sola la lista del mercado.

- **Inicio:** resumen de lo que se vence, lo que se acabó, la lista del mercado y el gasto del mes. Accesos rápidos.
- **Despensa:** productos por lugar (nevera, congelador, alacena, frutas y verduras, aseo, otros) con botones − / +, buscador, aviso de "queda poco" y cantidad ideal.
- **Inventario rápido:** catálogo de ~70 productos típicos de un hogar colombiano para marcar en segundos lo que hay.
- **Mercado:** "✨ Agregar lo que se acabó", agregar a mano, precios y total, marcar lo que va al carrito, compartir por WhatsApp y **Terminar compra** (todo pasa a la despensa, se guarda lo pagado y se calculan fechas de vencimiento aproximadas).
- **Vence:** vencidos, hoy y mañana, esta semana y más adelante; ✅ lo usé / 🗑️ se dañó (registra la plata perdida). Avisos en el celular.
- **Más:** despensa en familia (PRO), gasto por mes, historial de compras (repetir compra), copia de seguridad, tema claro/oscuro.
- **Planes:** Gratis (30 productos, últimas 3 compras, solo este celular) y PRO (pago único de $20.000 COP en Colombia o US$6 en Latinoamérica; productos ilimitados, historial completo, despensa en familia; código para hasta 5 celulares). Los familiares se unen gratis con el código del hogar.
- **Guía** que se activa sola (empieza en la bienvenida, recorre la app y termina en los planes) y botón 🧭 Guía siempre visible en el encabezado.
- Funciona sin internet e instalable (PWA). Sin cuenta ni correo.

## Nube (Supabase, proyecto de DL COMANDA PRO)
Tablas `despensa_codigos`, `despensa_fallos` y `despensa_hogares` (RLS activo, solo se accede por funciones):
- Códigos PRO: `despensa_canjear`, `despensa_verificar`, `despensa_generar`, `despensa_codigos_lista`, `despensa_desactivar`, `despensa_liberar` (admiten la sesión del súper administrador o la clave de DL KIDS).
- Hogar compartido: `despensa_hogar_crear`, `despensa_hogar_leer`, `despensa_hogar_guardar` (versión + unión por registro, así no se pierden cambios hechos a la vez).
- Panel: `despensa_admin_resumen`, `despensa_nota`, `despensa_hogares_lista`, `despensa_hogar_borrar`, `despensa_admin_pro` (plan ilimitado del dueño).
- Visitas: `anotar_visita` / `visitas_resumen` con `p_app = 'despensa'`.

## Panel de administrador
Se abre con `?admin` al final del enlace, tocando 5 veces el logo de DL COMPANY en el pie de página o desde **Más → 🛠️ Panel de administrador** (aparece en el celular donde ya ingresaste).
- Ingreso con **correo y contraseña** de la cuenta súper administradora de Supabase (d.l.company.2026@gmail.com, la misma de DL COMANDA PRO).
- **Resumen:** ventas (códigos activados × precio), códigos generados, sin activar, anulados, celulares con PRO, hogares en familia y activaciones por mes.
- **Códigos:** generar con nota (cliente y celular); si la nota trae el celular, **Enviar** abre el chat de ese cliente con el mensaje de entrega. Buscar, filtrar, editar nota, liberar celulares, anular o reactivar.
- **Hogares:** familias que comparten despensa (productos, compras, última actividad) y borrar la copia en la nube si un cliente lo pide.
- **Visitas:** visitas, anuncios, registros y usuarios activos de los últimos 30 días.
- Al ingresar, ese celular queda con el **plan ilimitado del dueño** (código `plan = 'admin'`, no cuenta como venta y no se puede canjear escribiéndolo).

## Pago internacional
Cuando exista el producto "DL DESPENSA PRO" en Dodo Payments, pega el enlace en `CFG.DODO_LINK` (index.html). Mientras esté vacío, el botón abre WhatsApp.

## Publicar cambios
Sube la versión de `CACHE` en `sw.js` cada vez que cambies la app.
