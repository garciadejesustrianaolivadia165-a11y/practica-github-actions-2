# BANEY RD — Catálogo de Casos de Uso

**Fuente:** prototipo Figma `UI_UX_CANEY_RD` (15 vistas, estilo *Organic Kinetic*).
**Producto:** plataforma móvil de logística de carga pesada en República Dominicana que conecta clientes (constructoras, ferreterías) con transportistas, aprovechando viajes de retorno en vacío.

---

## 1. Actores

| Actor | Descripción |
|---|---|
| **Visitante** | Usuario no autenticado que instala o abre la app por primera vez. |
| **Cliente** | Constructora, ferretería o particular que necesita transportar materiales, agregados o maquinaria. |
| **Transportista** | Dueño/operador de camiones que ofrece servicios de transporte. Puede ser individual o dueño de flota. |
| **Dueño de Flota** | Especialización del Transportista con más de un vehículo registrado; asigna viajes a sus unidades. |
| **Sistema** | Actor no humano: motor de matching, cálculo de precio estimado, geolocalización, notificaciones push. |

## 2. Inventario de vistas analizadas

| # | Vista Figma | Grupo(s) asociado(s) |
|---|---|---|
| 1 | Splash Screen | G1 |
| 2 | Onboarding Flow | G1 |
| 3 | Login & Registro | G1 |
| 4 | Selección de Rol | G1 |
| 5 | Home Cliente | G2, G3 |
| 6 | Solicitud de Transporte | G3 |
| 7 | Confirmación de Pedido | G3 |
| 8 | Seguimiento en Tiempo Real | G5, G6 |
| 9 | Dashboard Transportista | G4 |
| 10 | Publicar Disponibilidad | G4 |
| 11 | Gestión de Flota | G7 |
| 12 | Detalle de Viaje | G5 |
| 13 | Historial de Viajes | G8 |
| 14 | Notificaciones | G6 |
| 15 | Perfil de Usuario | G9 |

---

# G1 — Acceso, Registro y Onboarding

*Vistas: Splash Screen, Onboarding Flow, Login & Registro, Selección de Rol*

### CU-01 — Iniciar la aplicación
- **Actor:** Visitante / Cliente / Transportista
- **Vista:** Splash Screen
- **Descripción:** Al abrir la app se muestra la marca (BANEY RD — "Logística inteligente") con un indicador "Cargando…" mientras el sistema inicializa configuración y verifica sesión.
- **Flujo principal:**
  1. El sistema muestra el splash.
  2. Verifica si existe sesión activa y token válido.
  3. Redirige: sin sesión previa → Onboarding; sesión expirada → Login; sesión válida → Home Cliente o Dashboard Transportista según el rol.
- **Reglas:** el destino depende del rol persistido en el perfil.

### CU-02 — Recorrer el onboarding informativo
- **Actor:** Visitante
- **Vista:** Onboarding Flow (3 pantallas con indicador de paso)
- **Descripción:** El visitante navega por las tres tarjetas que explican la propuesta de valor: (1) logística inteligente en RD, (2) beneficios para clientes y constructores, (3) beneficios para transportistas (viajes de retorno).
- **Flujo principal:** avanzar con "Siguiente" hasta la última pantalla → acción de cierre lleva a Login/Registro.
- **Flujo alterno:** "Omitir" salta directamente a Login/Registro.
- **Regla:** el onboarding se muestra solo en la primera ejecución.

### CU-03 — Iniciar sesión con correo y contraseña
- **Actor:** Cliente / Transportista
- **Vista:** Login & Registro
- **Descripción:** Autenticación con correo electrónico y contraseña.
- **Flujo principal:** ingresar credenciales → "Iniciar Sesión" → validación → redirección al home del rol.
- **Flujos alternos:** credenciales inválidas → mensaje de error; cuenta no verificada → aviso de verificación pendiente.

### CU-04 — Mostrar/ocultar contraseña
- **Actor:** Cliente / Transportista
- **Vista:** Login & Registro (icono de ojo en el campo contraseña)
- **Descripción:** Alternar la visibilidad del texto de la contraseña para reducir errores de digitación.

### CU-05 — Recuperar contraseña olvidada
- **Actor:** Cliente / Transportista
- **Vista:** Login & Registro (enlace "¿Olvidaste tu contraseña?")
- **Descripción:** Solicitar el envío de un enlace/código de restablecimiento al correo registrado.

### CU-06 — Iniciar sesión con proveedor externo (Google / Apple)
- **Actor:** Visitante / Cliente / Transportista
- **Vista:** Login & Registro (bloque "o continúa con")
- **Descripción:** Autenticación federada mediante Google o Apple.
- **Flujo alterno:** si es el primer acceso, el sistema crea la cuenta y encadena con CU-08 (Selección de Rol).

### CU-07 — Registrar una cuenta nueva
- **Actor:** Visitante
- **Vista:** Login & Registro (enlace "¿No tienes una cuenta? Regístrate")
- **Descripción:** Alta de usuario con datos básicos (nombre, correo, teléfono, contraseña).
- **Postcondición:** el flujo continúa obligatoriamente en la Selección de Rol.

### CU-08 — Seleccionar rol de uso (Cliente o Transportista)
- **Actor:** Visitante recién registrado
- **Vista:** Selección de Rol
- **Descripción:** El usuario declara cómo planea usar la plataforma: **"Soy Cliente"** (necesita transportar materiales, ferretería o construcción) o **"Soy Transportista"** (tiene camiones o equipos y quiere ofrecer servicios).
- **Postcondición:** se configura la navegación y el home correspondiente al rol.
- **Regla de negocio (declarada en la vista):** el rol puede cambiarse más adelante y es posible registrar flotas adicionales desde el perfil de configuración.

### CU-09 — Cambiar de rol o registrar flota adicional
- **Actor:** Cliente / Transportista
- **Vista:** Selección de Rol (nota informativa) → Perfil de Usuario / Configuración
- **Descripción:** Modificar el rol activo o añadir una flota desde configuración, sin crear una cuenta nueva.

### CU-10 — Verificar la cuenta de usuario
- **Actor:** Sistema / Cliente / Transportista
- **Vista:** Notificaciones (evento "Perfil verificado")
- **Descripción:** El sistema valida la identidad/documentación del usuario y notifica el resultado ("Tu cuenta ha sido verificada satisfactoriamente").
- **Precondición:** cuenta registrada con datos y documentos cargados.

### CU-11 — Cerrar sesión
- **Actor:** Cliente / Transportista
- **Vista:** Perfil de Usuario ("Cerrar Sesión — Finalizar mi actividad")
- **Descripción:** Termina la sesión, limpia el token local y regresa a Login.

---

# G2 — Descubrimiento y Búsqueda de Transporte (Cliente)

*Vista: Home Cliente*

### CU-12 — Visualizar el mapa de camiones disponibles
- **Actor:** Cliente
- **Vista:** Home Cliente
- **Descripción:** Mapa de República Dominicana con marcadores de camiones georreferenciados y sus rutas activas.
- **Precondición:** permisos de ubicación concedidos.

### CU-13 — Buscar destino de envío
- **Actor:** Cliente
- **Vista:** Home Cliente (barra "¿A dónde enviamos hoy?")
- **Descripción:** Buscar/autocompletar la dirección de destino para iniciar una solicitud.
- **Postcondición:** el destino se precarga en la vista Solicitud de Transporte.

### CU-14 — Filtrar la oferta de transporte
- **Actor:** Cliente
- **Vista:** Home Cliente (botón de filtro junto al buscador)
- **Descripción:** Acotar los resultados por criterios como tipo de vehículo, capacidad, distancia o rango de precio.

### CU-15 — Consultar el listado de camiones cercanos
- **Actor:** Cliente
- **Vista:** Home Cliente (panel "Camiones cercanos" / "Ver todos")
- **Descripción:** Ver camiones ordenados por cercanía con su ficha resumida: tipo y capacidad (ej. Camión Volteo 12m³, Plataforma 20 Tons), ubicación y distancia (Santo Domingo Este • 2km), estado de disponibilidad ("Disponible", "En 45 min") y precio estimado (RD$ 4,500).

### CU-16 — Consultar oportunidades y ofertas del día
- **Actor:** Cliente
- **Vista:** Home Cliente (banner "Oportunidad hoy: 3 camiones en La Romana — Ver ahora")
- **Descripción:** El sistema destaca concentraciones de camiones en retorno vacío para que el cliente aproveche tarifas reducidas.
- **Actor secundario:** Sistema (motor de oportunidades).

### CU-17 — Navegar entre secciones principales
- **Actor:** Cliente / Transportista
- **Vista:** barra inferior presente en Home Cliente, Historial, Notificaciones, Perfil, Dashboard y Flota
- **Descripción:** Desplazarse entre Inicio/Dashboard, Historial, Mapa, Alertas, Flota y Perfil, más el botón de acción central (+) que dispara la acción primaria del rol (solicitar transporte / publicar viaje).

---

# G3 — Solicitud y Contratación de Transporte (Cliente)

*Vistas: Solicitud de Transporte, Confirmación de Pedido*

### CU-18 — Crear una solicitud de transporte (asistente de 3 pasos)
- **Actor:** Cliente
- **Vista:** Solicitud de Transporte (stepper: 1 Ruta → 2 Carga → 3 Pago)
- **Descripción:** Completar el asistente guiado para contratar un viaje.
- **Precondición:** usuario autenticado con rol Cliente.
- **Postcondición:** solicitud emitida a los transportistas disponibles.

### CU-19 — Definir la ruta (origen y destino)
- **Actor:** Cliente
- **Vista:** Solicitud de Transporte, paso 1 "Ruta"
- **Descripción:** Establecer el **ORIGEN** (precargado con la ubicación actual, ej. Av. Abraham Lincoln, Santo Domingo) y el **DESTINO** ("¿Hacia dónde va la carga?").

### CU-20 — Especificar el tipo de carga
- **Actor:** Cliente
- **Vista:** Solicitud de Transporte, paso 2 "Carga"
- **Descripción:** Seleccionar la categoría de lo que se transporta: **Materiales**, **Agregados**, **Maquinaria** u **Otro**.
- **Regla:** la categoría condiciona los tipos de vehículo elegibles y el precio estimado.

### CU-21 — Programar el servicio (ahora o para después)
- **Actor:** Cliente
- **Vista:** Solicitud de Transporte, sección "Programación"
- **Descripción:** Elegir entre **Ahora** (servicio inmediato) o **Programar** (fecha y hora futuras).

### CU-22 — Consultar el precio estimado antes de confirmar
- **Actor:** Sistema → Cliente
- **Vista:** Solicitud de Transporte (barra inferior "Estimado total RD$ 4,500")
- **Descripción:** El sistema calcula y muestra en tiempo real el estimado según ruta, tipo de carga, vehículo y horario, actualizándose al cambiar cualquier parámetro.

### CU-23 — Seleccionar método de pago y confirmar el pedido
- **Actor:** Cliente
- **Vista:** Solicitud de Transporte, paso 3 "Pago" → botón "Continuar"
- **Descripción:** Elegir el medio de pago registrado y confirmar la contratación del viaje.
- **Relacionado:** CU-60 (gestión de métodos de pago).

### CU-24 — Recibir la confirmación de la solicitud
- **Actor:** Cliente
- **Vista:** Confirmación de Pedido
- **Descripción:** Pantalla de éxito que confirma el envío de la solicitud a los transportistas disponibles y muestra el resumen: **ID de Pedido** (#TR-882190), **Transporte** (Volteo 12m³) y **Precio Final** (RD$ 4,500.00).
- **Postcondición:** el cliente será avisado cuando un transportista acepte el viaje.

### CU-25 — Continuar desde la confirmación
- **Actor:** Cliente
- **Vista:** Confirmación de Pedido
- **Descripción:** Elegir entre **"Seguir mi pedido"** (va a Seguimiento en Tiempo Real) o **"Volver al Inicio"** (regresa al Home Cliente).

---

# G4 — Oferta de Servicio y Captación de Viajes (Transportista)

*Vistas: Dashboard Transportista, Publicar Disponibilidad*

### CU-26 — Consultar el panel de operación del transportista
- **Actor:** Transportista
- **Vista:** Dashboard Transportista
- **Descripción:** Ver el resumen del día: **Ingresos de hoy** (RD$ 15,200.00), número de **Viajes** (4) y **Calificación** promedio (4.98), junto al saludo personalizado.

### CU-27 — Cambiar el estado de conexión (Conectado / Desconectado)
- **Actor:** Transportista
- **Vista:** Dashboard Transportista (indicador "ESTADO — Conectado")
- **Descripción:** Activar o desactivar la recepción de solicitudes; sólo estando conectado el transportista entra en el matching.

### CU-28 — Consultar solicitudes cercanas entrantes
- **Actor:** Transportista
- **Vista:** Dashboard Transportista (sección "SOLICITUDES CERCANAS", badge "3 Nuevas")
- **Descripción:** Ver las solicitudes disponibles con cliente, ubicación y antigüedad (HIGÜEY • HACE 2 MIN), descripción de la carga ("Transporte de 10m³ de Grava hacia Verón") y monto ofertado (RD$ 3,800).

### CU-29 — Aceptar una solicitud de viaje
- **Actor:** Transportista
- **Vista:** Dashboard Transportista (botón "Aceptar")
- **Descripción:** Tomar la solicitud, lo que la asigna al transportista y notifica al cliente.
- **Postcondición:** el viaje pasa a estado activo y se abre el Detalle de Viaje.

### CU-30 — Rechazar/descartar una solicitud
- **Actor:** Transportista
- **Vista:** Dashboard Transportista (botón "✕" junto a Aceptar)
- **Descripción:** Descartar la solicitud, que se retira del listado y se reofrece a otros transportistas.

### CU-31 — Publicar disponibilidad de viaje de retorno
- **Actor:** Transportista
- **Vista:** Publicar Disponibilidad (acceso rápido "Publicar viaje" del Dashboard)
- **Descripción:** Anunciar un camión disponible en un trayecto de retorno para que los clientes lo contraten y evitar regresar vacío.
- **Postcondición:** la disponibilidad queda visible en el mapa y el listado del Home Cliente.

### CU-32 — Seleccionar el camión a publicar
- **Actor:** Transportista / Dueño de Flota
- **Vista:** Publicar Disponibilidad, paso 1 "Seleccionar camión"
- **Descripción:** Escoger la unidad entre las registradas (Mack #23 — Volteo 12m³, Isuzu #04 — Cama 20ft) o añadir una nueva desde el espacio vacío del carrusel.

### CU-33 — Definir la ruta de retorno
- **Actor:** Transportista
- **Vista:** Publicar Disponibilidad, paso 2 "Ruta de retorno"
- **Descripción:** Indicar el **Origen** (punto de descarga actual, ej. La Romana) y el **Destino Final** (a dónde quiere volver, ej. Santo Domingo).

### CU-34 — Definir el horario de disponibilidad
- **Actor:** Transportista
- **Vista:** Publicar Disponibilidad, paso 3 "Horario"
- **Descripción:** Elegir **Ahora mismo** o **Más tarde** (fecha y hora programadas).

### CU-35 — Establecer un precio base opcional
- **Actor:** Transportista
- **Vista:** Publicar Disponibilidad, paso 4 "Precio base (opcional)"
- **Descripción:** Fijar una tarifa mínima para el viaje publicado; si se omite, aplica el precio sugerido por el sistema.

---

# G5 — Ejecución y Seguimiento del Viaje

*Vistas: Seguimiento en Tiempo Real, Detalle de Viaje*

### CU-36 — Rastrear el viaje en tiempo real
- **Actor:** Cliente
- **Vista:** Seguimiento en Tiempo Real
- **Descripción:** Ver en el mapa la posición del camión con estado **"En camino"**, indicador **"En vivo"** y **llegada estimada** (12:45 PM).
- **Precondición:** existe un viaje aceptado y en curso.

### CU-37 — Consultar la línea de tiempo de estados del viaje
- **Actor:** Cliente
- **Vista:** Seguimiento en Tiempo Real (timeline)
- **Descripción:** Seguir la progresión de hitos: **Carga completada** (11:30 AM • Cantera San Pedro) → **En tránsito a destino** (en carretera hacia Santo Domingo) → **Llegada a destino** (estimada en 25 minutos).

### CU-38 — Consultar los datos del transportista asignado
- **Actor:** Cliente
- **Vista:** Seguimiento en Tiempo Real
- **Descripción:** Ver nombre (José Rodríguez), foto, calificación (★ 4.9), vehículo (Mack Granite Rojo) y matrícula (ABC-1234).

### CU-39 — Compartir la ubicación del viaje
- **Actor:** Cliente
- **Vista:** Seguimiento en Tiempo Real (botón "Compartir ubicación")
- **Descripción:** Enviar a un tercero (obra, almacén, encargado) un enlace de seguimiento del viaje en curso.

### CU-40 — Consultar el detalle del viaje en curso
- **Actor:** Transportista
- **Vista:** Detalle de Viaje
- **Descripción:** Ver el viaje asignado con estado ("Viaje en Curso — Estado: Hacia Destino"), precio (RD$ 4.5k), **Origen (carga)** — Cantera Las Lagunas, S.P.M., **Destino (descarga)** — Constructora García, Santo Domingo, datos del cliente (Triana Olivadia García — Ferretería El Maestro S.A.), tipo de **Carga** (Grava Azul) y **Vehículo** asignado (Mack #23).

### CU-41 — Actualizar el estado del viaje
- **Actor:** Transportista
- **Vista:** Detalle de Viaje / Seguimiento en Tiempo Real (hitos del timeline)
- **Descripción:** Marcar los avances del servicio (carga completada, en tránsito, llegada a destino, entrega finalizada), lo que actualiza el seguimiento del cliente y dispara las notificaciones correspondientes.
- **Postcondición:** al finalizar, el viaje pasa a Historial como "Entregado".

---

# G6 — Comunicación y Notificaciones

*Vistas: Seguimiento en Tiempo Real, Detalle de Viaje, Notificaciones*

### CU-42 — Llamar por teléfono a la contraparte
- **Actor:** Cliente ↔ Transportista
- **Vistas:** Seguimiento en Tiempo Real / Detalle de Viaje (botón de llamada)
- **Descripción:** Iniciar una llamada directa con el transportista o el cliente del viaje activo.

### CU-43 — Enviar mensajes por chat
- **Actor:** Cliente ↔ Transportista
- **Vistas:** Seguimiento en Tiempo Real / Detalle de Viaje (botón de chat)
- **Descripción:** Conversar dentro de la app sobre el viaje en curso (ej. "Ya llegué al punto de descarga, estoy esperando al encargado").

### CU-44 — Consultar el centro de notificaciones
- **Actor:** Cliente / Transportista
- **Vista:** Notificaciones
- **Descripción:** Revisar las alertas agrupadas por día (HOY / AYER), con marca visual de no leídas. Tipos observados: **oportunidad comercial** ("Hay 5 camiones regresando vacíos de La Romana… ahorra un 20%"), **viaje completado**, **mensaje del transportista** y **perfil verificado**.

### CU-45 — Marcar notificaciones como leídas
- **Actor:** Cliente / Transportista
- **Vista:** Notificaciones (acción "Marcar leídas")
- **Descripción:** Limpiar el estado de no leído de todas las alertas pendientes.

### CU-46 — Actuar sobre una notificación
- **Actor:** Cliente / Transportista
- **Vista:** Notificaciones (enlaces contextuales, ej. "Calificar servicio ›")
- **Descripción:** Navegar desde la alerta a la pantalla correspondiente (calificar el viaje, abrir el chat, ver la oportunidad publicada).

---

# G7 — Gestión de Flota (Transportista / Dueño de Flota)

*Vista: Gestión de Flota*

### CU-47 — Consultar el resumen de la flota
- **Actor:** Dueño de Flota
- **Vista:** Gestión de Flota ("Mi Flota")
- **Descripción:** Ver los indicadores agregados: total de **Camiones** (05), unidades **En ruta** (03) y **Disponibles** (02).

### CU-48 — Registrar un vehículo nuevo
- **Actor:** Dueño de Flota
- **Vista:** Gestión de Flota (botón "+")
- **Descripción:** Dar de alta un camión con marca/modelo, año, placa y capacidad.

### CU-49 — Consultar el listado de vehículos y su estado
- **Actor:** Dueño de Flota
- **Vista:** Gestión de Flota
- **Descripción:** Ver cada unidad con modelo (Mack Granite 2022, Isuzu Forward), **placa** (L30129, L99021), **capacidad** (12m³, 8 Tons), etiqueta de actividad ("ACTIVO") y estado operativo ("En ruta a Santiago", "En base (Santo Domingo)").

### CU-50 — Ver el detalle de un vehículo
- **Actor:** Dueño de Flota
- **Vista:** Gestión de Flota (botón "Ver Detalles" en unidades en ruta)
- **Descripción:** Abrir la ficha del camión con su viaje actual, conductor e historial.

### CU-51 — Asignar un viaje a un vehículo disponible
- **Actor:** Dueño de Flota
- **Vista:** Gestión de Flota (botón "Asignar Viaje" en unidades en base)
- **Descripción:** Vincular una solicitud o disponibilidad a un camión ocioso de la flota.
- **Precondición:** el vehículo debe estar en estado disponible/en base.

### CU-52 — Configurar o editar un vehículo
- **Actor:** Dueño de Flota
- **Vista:** Gestión de Flota (icono de engranaje por unidad)
- **Descripción:** Editar datos del camión, documentos, conductor asignado o darlo de baja temporalmente.

---

# G8 — Historial y Registro de Servicios

*Vista: Historial de Viajes*

### CU-53 — Consultar el historial de viajes completados
- **Actor:** Cliente / Transportista
- **Vista:** Historial de Viajes, pestaña "Completados"
- **Descripción:** Listar los viajes entregados, agrupados por mes (OCTUBRE 2023), con carga y volumen (Arena Azul – 12m³, Blocks 6" – 2,000 unid.), fecha y hora, ruta (De: La Romana → A: Santo Domingo Este), estado ("Entregado") y monto (RD$ 5,200.00 / RD$ 12,800.00).

### CU-54 — Consultar los viajes cancelados
- **Actor:** Cliente / Transportista
- **Vista:** Historial de Viajes, pestaña "Cancelados"
- **Descripción:** Revisar los servicios que no se completaron, con su motivo de cancelación.

### CU-55 — Ver el detalle de un viaje histórico
- **Actor:** Cliente / Transportista
- **Vista:** Historial de Viajes (botón "Detalles")
- **Descripción:** Abrir el registro completo del servicio: ruta, carga, transportista/cliente, desglose de costo y comprobante.

### CU-56 — Calificar el servicio recibido
- **Actor:** Cliente
- **Vistas:** Notificaciones ("Calificar servicio ›") / Historial de Viajes
- **Descripción:** Puntuar y comentar el viaje entregado; la valoración alimenta la calificación pública del transportista (★ 4.9 / 4.98 visibles en Seguimiento y Dashboard).
- **Precondición:** viaje en estado entregado y sin calificar.

---

# G9 — Perfil, Empresa y Configuración

*Vista: Perfil de Usuario*

### CU-57 — Consultar el perfil de usuario
- **Actor:** Cliente / Transportista
- **Vista:** Perfil de Usuario
- **Descripción:** Ver nombre (Triana Olivadia García), empresa asociada (Constructora García & Asoc.), nivel de cuenta ("Cliente Premium") y calificación (★ 5.0).

### CU-58 — Editar la foto de perfil
- **Actor:** Cliente / Transportista
- **Vista:** Perfil de Usuario (icono de lápiz sobre el avatar)
- **Descripción:** Subir o reemplazar la imagen del perfil.

### CU-59 — Gestionar datos personales
- **Actor:** Cliente / Transportista
- **Vista:** Perfil de Usuario ("Datos personales — Nombre, correo, teléfono")
- **Descripción:** Consultar y actualizar la información de contacto de la cuenta.

### CU-60 — Gestionar métodos de pago y facturación
- **Actor:** Cliente
- **Vista:** Perfil de Usuario ("Métodos de pago — Tarjetas y facturación")
- **Descripción:** Registrar, editar o eliminar tarjetas y consultar los datos de facturación usados en las solicitudes (ver CU-23).

### CU-61 — Gestionar los datos de la empresa
- **Actor:** Cliente (empresa) / Transportista (empresa)
- **Vista:** Perfil de Usuario ("Mi Empresa — RNC y registro fiscal")
- **Descripción:** Mantener el RNC y el registro fiscal para la emisión de comprobantes válidos en RD.

### CU-62 — Configurar notificaciones y seguridad
- **Actor:** Cliente / Transportista
- **Vista:** Perfil de Usuario ("Configuración — Notificaciones y seguridad")
- **Descripción:** Definir qué alertas recibir y ajustar opciones de seguridad (contraseña, sesiones, biometría).

---

## 3. Matriz de trazabilidad vista → casos de uso

| Vista Figma | Casos de uso |
|---|---|
| Splash Screen | CU-01 |
| Onboarding Flow | CU-02 |
| Login & Registro | CU-03, CU-04, CU-05, CU-06, CU-07 |
| Selección de Rol | CU-08, CU-09 |
| Home Cliente | CU-12, CU-13, CU-14, CU-15, CU-16, CU-17 |
| Solicitud de Transporte | CU-18, CU-19, CU-20, CU-21, CU-22, CU-23 |
| Confirmación de Pedido | CU-24, CU-25 |
| Seguimiento en Tiempo Real | CU-36, CU-37, CU-38, CU-39, CU-42, CU-43 |
| Dashboard Transportista | CU-26, CU-27, CU-28, CU-29, CU-30, CU-31 |
| Publicar Disponibilidad | CU-31, CU-32, CU-33, CU-34, CU-35 |
| Detalle de Viaje | CU-40, CU-41, CU-42, CU-43 |
| Gestión de Flota | CU-47, CU-48, CU-49, CU-50, CU-51, CU-52 |
| Historial de Viajes | CU-53, CU-54, CU-55, CU-56 |
| Notificaciones | CU-10, CU-44, CU-45, CU-46, CU-56 |
| Perfil de Usuario | CU-11, CU-57, CU-58, CU-59, CU-60, CU-61, CU-62 |

## 4. Resumen por grupo

| Grupo | Nombre | Casos de uso | Total |
|---|---|---|---|
| G1 | Acceso, Registro y Onboarding | CU-01 → CU-11 | 11 |
| G2 | Descubrimiento y Búsqueda de Transporte | CU-12 → CU-17 | 6 |
| G3 | Solicitud y Contratación de Transporte | CU-18 → CU-25 | 8 |
| G4 | Oferta de Servicio y Captación de Viajes | CU-26 → CU-35 | 10 |
| G5 | Ejecución y Seguimiento del Viaje | CU-36 → CU-41 | 6 |
| G6 | Comunicación y Notificaciones | CU-42 → CU-46 | 5 |
| G7 | Gestión de Flota | CU-47 → CU-52 | 6 |
| G8 | Historial y Registro de Servicios | CU-53 → CU-56 | 4 |
| G9 | Perfil, Empresa y Configuración | CU-57 → CU-62 | 6 |
| | **Total** | | **62** |

## 5. Observaciones sobre el prototipo

- **Inconsistencia de marca:** el Splash y el onboarding usan **"BANEY RD"**, mientras que Selección de Rol y Notificaciones mencionan **"Match Truck RD"**. Conviene unificar el nombre antes de desarrollar.
- **Pasos no diseñados:** el asistente de Solicitud de Transporte declara tres pasos (Ruta → Carga → Pago), pero sólo el primero está diseñado; faltan las pantallas de detalle de carga y de pago (CU-20 parcial, CU-23).
- **Sin vista propia:** la pantalla de calificación (CU-56) sólo aparece como enlace desde Notificaciones; el registro de cuenta (CU-07) sólo existe como enlace desde Login. Ambos requieren diseño.
- **Cancelaciones:** existe la pestaña "Cancelados" en el historial, pero no hay vista que permita cancelar un viaje en curso — es un caso de uso implícito pendiente de definición.
