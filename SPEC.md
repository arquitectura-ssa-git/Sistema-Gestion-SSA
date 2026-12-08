# SPEC · SOPHIA

**Sistema de Obras y Proyectos · Inteligencia Arquitectónica** — Saez Sanchez Arquitectos, Tucumán.

Esta es la ley máxima del sistema: dice qué es, para quién y qué reglas no se rompen. Ningún pedido la contradice
sin que lo decida quien aprueba (sección 7). Antes de cada cambio, Claude Code la lee y, si el pedido choca con
algo de acá, se detiene y pregunta.

---

## 1. Propósito

Reunir en un solo lugar los proyectos, las obras, los archivos, el equipo y las horas del estudio, para saber en
todo momento cuánto avanzó cada trabajo, quién está en él y cuántas horas lleva, sin depender de planillas sueltas,
carpetas compartidas ni mensajes.

## 2. Usuarios y roles

El personal del estudio se organiza en **seis áreas**. Cada persona pertenece a una o más, como **responsable** o
como **integrante**.

| Área | Rol en el sistema |
|---|---|
| Gerencia (**DIR**) | Ve y administra todo |
| Gestión de Proyectos | Su responsable es **Coordinación de Proyectos** |
| Gestión de Obras | Su responsable es **Coordinación de Obras** |
| Desarrollo de Proyectos | Producción de proyectos |
| Dirección Técnica | Aprueba planos para obra |
| Gestión Administrativa | Clientes y administración |

**Coordinación** = responsables de Gestión de Proyectos o de Gestión de Obras.

Qué puede hacer cada uno:

| Qué | Quién |
|---|---|
| Ver todos los **proyectos** | Todo el personal |
| Ver una **obra** | Su equipo asignado; Coordinación, el responsable de Gestión Administrativa y DIR ven todas |
| Ver los archivos de un proyecto u obra | Su equipo asignado; Coordinación, el responsable de Gestión Administrativa y DIR ven todos |
| Editar datos, tareas y avance de un proyecto u obra | Sus responsables, Coordinación de Proyectos (todos) y DIR |
| Crear proyectos y obras (también varios proyectos de una vez desde Excel) | DIR y Coordinación de Proyectos |
| Ver **montos** (presupuesto, certificados, saldos) | Solo DIR, el responsable de Gestión Administrativa y Coordinación de Proyectos |
| Cargar el **informe diario** de una obra | Solo su DT (asignado al equipo por Dirección Técnica) |
| Leer los informes diarios | DIR, Coordinación (de Obras y de Proyectos) y el DT de la obra |
| Autorizar cargar o corregir un informe de un día que ya cerró | DIR |
| Editar la lista de gremios | Los DT, Coordinación de Obras y DIR |
| **Asistente de Dirección** (perfil que asigna DIR; es del equipo de Administración) | Ve todos los proyectos y obras con su avance, los informes diarios y el historial de avance; **no ve montos ni certificados**; no edita proyectos ni obras; gestiona Legajos, Clientes y Agenda; **no carga Time Report**: su jornada se computa sola como Administración (lunes a viernes; los feriados como el resto) y DIR marca sus vacaciones o ausencias |
| Ver y gestionar los **Legajos** del personal (DNI, título, confidencialidad, contrato o pasantía, otros) | Solo DIR y Asistente de Dirección |
| Gestionar la **Agenda** de contactos | DIR, Coordinación de Proyectos y el equipo de Gestión Administrativa (Asistente de Dirección incluida) |
| Ver el **historial de avance** | DIR, Coordinación y el responsable de Gestión Administrativa |
| Importar un certificado de avance (Excel) — solo en **obras**, no en proyectos | Responsables de la obra, DIR y el responsable de Gestión Administrativa |
| Subir archivos | A un proyecto u obra: su equipo asignado, Coordinación y DIR. A la Biblioteca general: todo el personal |
| Aprobar planos para obra | Dirección Técnica |
| Crear y editar plantillas de tareas | Gestión de Proyectos, Gestión de Obras y DIR |
| Cargar sus propias horas (Time Report) | Todo el personal salvo DIR, en cualquier proyecto u obra activo |
| Ver el **Resumen TR** (horas de todos por proyecto) en el Dashboard | DIR |
| Cargar o cambiar su **foto de perfil** | Cada persona, la suya, desde Mi perfil |
| Habilitar carga tardía de horas y ver reportes | Coordinación de Proyectos y DIR |
| Agregar o desactivar tipos de tarea del Time Report | Coordinación de Proyectos y DIR |
| Cargar clientes | Gestión Administrativa, Coordinación de Proyectos y DIR |
| Dar de alta usuarios y definir sus días y horas | DIR y Coordinación de Proyectos (que no edita a quienes son de Gerencia ni asigna esa área) |
| Editar el calendario de feriados | DIR |
| Borrar un documento definitivamente (desde la papelera) | DIR |
| Eliminar un proyecto u obra (va a la papelera) y restaurarlo | DIR y Coordinación de Proyectos |

En los listados, cada persona ve **primero** los proyectos y obras donde está en el equipo (en negrita y con un
punto, sin texto que lo explique) y después el resto. Lo mismo en el desplegable del Time Report: arriba «Tus
proyectos y obras» y abajo «Los demás», porque se colabora también en trabajos ajenos.

**Clientes:** existen como fichas con sus contactos. El portal para que el cliente entre al sistema todavía no está
activo (ver sección 5).

## 3. Reglas que nunca se rompen

**Seguridad y datos**
1. **Nunca** se guardan contraseñas, claves ni datos personales sensibles en el código ni en GitHub. Las claves del
   servidor viven solo en el `.env` del VPS. Las contraseñas de los usuarios se guardan cifradas y nadie las puede leer.
2. Los datos reales (base de datos y archivos subidos) viven **solo en el VPS**. Las copias locales usan datos de
   prueba (`manage.py cargar_demo`).
3. El **registro de actividad** no se modifica ni se borra, ni desde la pantalla ni desde el panel técnico.
4. Los archivos se ven y se descargan **solo** a través del sistema, que controla los permisos en cada pedido. Nunca
   por una dirección directa. Los documentos pueden ser,
   en lugar de un archivo subido, un **enlace de Google Drive**: no se duplica el archivo, SOPHIA decide a quién le
   muestra el enlace y **Drive decide quién puede abrirlo** (con quién está compartido). Las **fotos de perfil**
   también pasan por el sistema: solo las ve el personal que ingresó.
5. Nada se borra de entrada: los documentos van a la **papelera**. Solo DIR puede borrarlos definitivamente, y el
   registro de actividad conserva que existieron. Los proyectos y obras eliminados también van a una papelera: no
   aparecen en ningún lado, pero no se borran y DIR o Coordinación de Proyectos los pueden restaurar.
6. Antes de cada actualización del servidor se hace una copia de seguridad (`sophia-actualizar` la hace sola), y hay
   una copia automática todas las noches.
7. Nunca se borra el historial de GitHub ni se fuerza una subida.

**Time Report**
8. Las horas se cargan de a **media hora** (0,5).
9. Cada persona carga el día de **hoy hasta las 23:59**. Un día pasado solo se carga con una **habilitación**
   aprobada por Coordinación de Proyectos o DIR, y vale hasta las 23:59 del día en que se aprueba. Los días futuros
   no se cargan nunca.
10. Las horas **normales** no superan las horas contratadas de esa persona para ese día de la semana (cada persona
    tiene las suyas, de lunes a viernes). Lo que pasa de eso es **extra**.
11. Sábados, domingos y feriados: todo lo que se carga es extra.
12. En un feriado que cae de lunes a viernes, la jornada de cada persona se computa sola como paga.

**Tareas y avance**
13. Las tareas se organizan en **Etapas → Rubros → Ítems**. Las incidencias de cada grupo suman siempre **100%**:
    al cambiar una, las demás se reajustan.
14. El avance de rubros, etapas y del proyecto se **calcula solo** a partir del avance de los ítems. No se carga a mano.
15. Cada cambio de avance de un ítem queda en el **historial** con su fecha y quién lo hizo (por la barra, el editor o
    un certificado). Editar el listado **no** borra el historial: cada fila se actualiza en su lugar.
16. Un certificado importado **manda**: el listado de la obra queda igual al del Excel, con la incidencia de cada rubro
    e ítem según su monto. Las filas con el mismo código y nombre conservan su historial. Un mismo número de
    certificado no se carga dos veces. Se aceptan los dos formatos de Excel de contratista conocidos (con o sin
    columnas de material y mano de obra); si el archivo tiene varias pestañas, se usa la del certificado.
17. Los montos nunca se muestran a quien no tiene permiso: no viajan al editor de tareas ni a otras pantallas.
18. Aplicar una plantilla a un proyecto **copia** las tareas: cambiar el proyecto no cambia la plantilla.
19. Lo anterior a que se empezara a registrar en SOPHIA no se inventa: el historial dice **«Sin datos al
    dd/mm/aaaa»** (la fecha de la primera carga).
20. Los proyectos y obras tienen tres estados: **Activo**, **Stand by** (suspendido temporalmente) y **Superado**.
    Las etapas son: Masterplan, Pre anteproyecto, Anteproyecto, Proyecto, Proyecto ejecutivo, Documentación,
    Licitación, En ejecución y Entrega.
    El **nombre** de cada proyecto u obra se guarda siempre en MAYÚSCULAS.
    Cada proyecto u obra tiene además un **tipo**: Residencial, Comercial, Otros usos, Edificio en altura,
    Urbanizaciones o Masterplan (se puede dejar sin definir).

**Informe diario de obra**
- El informe diario de una obra se carga el mismo día hasta las **23:59** (uno por obra y por día). Después queda
  cerrado: cargarlo o corregirlo requiere la **autorización de DIR**, válida hasta las 23:59 del día en que se da.
  Cada carga y corrección queda en el registro de actividad.
- El avance que se mueve desde el informe es el mismo de la obra: queda en el historial de avance. Solo se mueve en
  el informe del día de hoy.

**Forma**
21. Todo el sistema está en **español**, con voseo («cargá», «elegí»).
22. La estética sigue el manual de marca de Saez Sanchez: **monocromática** (negro, gris plomo, grises y blanco
    roto), tipografía Creato Display, sin colores de acento.
23. Todo tiene que funcionar también en el **celular**.

**Criterios de pantalla** (valen para todas las secciones)
24. **Menú de acciones:** tres puntos en una burbuja gris. Al abrirlo, una lista chica con bordes redondeados, solo
    texto y sin íconos: Editar datos · Editar tareas · Duplicar · Eliminar (cada uno aparece solo si corresponde y
    si la persona tiene permiso).
25. **Paneles laterales livianos:** sobre una franja gris que los separa del contenido, con aire alrededor (los
    textos no tocan el borde), textos y botones más chicos.
26. **Síntesis:** se muestra lo justo. En el Dashboard de DIR, proyectos y obras van solo con nombre y avance, y el
    Resumen TR va compacto en la columna derecha. Para plegar y desplegar se usan flechitas, sin texto.
27. En las tareas, **unidad y cantidad** van en columnas propias. Los montos del certificado van bajo el título
    «Certificado Avance Actual».
28. Los documentos muestran el ícono del **formato del archivo** (PDF, planilla, imagen…), aunque sean de Drive;
    nunca el logo de Google.
29. Cada persona aparece con su **foto de perfil** (redonda, recortada cuadrada) o, si no cargó una, con sus
    **iniciales**.

## 4. Decisiones fijas

No se cambian sin acuerdo (sección 7):

- **Django 5.2** (Python), con **SQLite** como base de datos.
- **Bootstrap 5** y **HTMX**, cargados desde CDN. Íconos de Bootstrap Icons.
- Tipografía **Creato Display**, guardada en el propio sistema.
- Servidor: **VPS con Ubuntu 22.04**, nginx + gunicorn, certificado HTTPS de Let's Encrypt, copias diarias a las 3 AM
  que se guardan 14 días.
- Dirección: **https://sophia.saezsanchez.com.ar**. La vieja (marta.saezsanchez.com.ar) se dio de baja. DNS en Wix.
  En el mismo VPS vive también **obras.saezsanchez.com.ar**, que es otro sitio: no se toca al instalar o actualizar SOPHIA.
- Código en GitHub: **arquitectura-ssa-git/Sistema-Gestion-SSA**. Se trabaja en una rama por cambio y se une a
  `main` con un pull request.
- Publicar: merge en GitHub y después `sophia-actualizar` en el VPS.

## 5. Funciones terminadas y congeladas

Andan y **no se tocan salvo pedido explícito**. Si un arreglo necesita tocar una de estas, Claude avisa antes y
explica por qué.

| Función | Qué hace |
|---|---|
| Ingreso | Email y contraseña; pantalla con el logo de SOPHIA («Sistema de Obras y Proyectos / Inteligencia Arquitectónica») |
| Menú | Dashboard · Proyectos · Obras · Documentos · Equipo · Clientes · Plantillas · Time Report · Ayuda |
| Dashboard | Proyectos y obras activos de cada uno, horas de hoy, pedidos, permisos por vencer, planos para revisar. DIR tiene un Dashboard propio: indicadores (proyectos, obras, horas del mes, Time Report e informes de hoy, certificado del mes), «Necesita tu atención» (pedidos para aprobar ahí mismo, obras sin informe, personas sin Time Report, obras atrasadas contra plazo, proyectos sin avance hace 30 días, permisos por vencer, planos para revisar), horas por semana, avance de obras contra plazo, últimos avances, carga del equipo, horas por tipo de tarea, próximos hitos y Resumen TR |
| Proyectos y Obras | Listas separadas con filtros de estado; creación desde plantilla o copiando otro proyecto; importar varios proyectos desde la planilla modelo (con vista previa y sin duplicar nombres); duplicar; ficha con pestañas; papelera con restaurar (DIR y Coordinación de Proyectos) |
| Tareas | Árbol Etapa → Rubro → Ítem con incidencias, código, unidad y cantidad; barras de avance que se guardan solas; flechitas para plegar y desplegar |
| Historial de avance | Fecha de cada cambio de avance; cuándo empezó y terminó cada ítem y cuántos días tardó |
| Certificados | Importar el Excel del contratista (uno por quincena); montos por certificado y presupuesto por rubro |
| Plantillas | Plantilla base «Proyecto de Arquitectura»; guardar un proyecto como plantilla |
| Documentos | Tipos con datos propios, versiones, estados de planos, tres niveles de acceso, papelera; archivo subido o enlace de Google Drive con vista previa |
| Equipo | Personal agrupado (DIR, Coordinación, áreas) con foto o iniciales; alta de usuarios con días y horas por día |
| Mi perfil | Nombre, cargo, WhatsApp, avisos y foto de perfil (se recorta cuadrada y se achica sola; acepta fotos de iPhone) |
| Clientes | Fichas de clientes y sus contactos; se pueden eliminar si no tienen proyectos, obras ni contactos. Apellido o razón social (siempre en mayúsculas) y nombre aparte (inicial en mayúscula); se muestran como «APELLIDO, Nombre» |
| Time Report | Carga diaria (una línea y «+» para sumar más; tipos de tarea editables por Coordinación de Proyectos y DIR: arrancan con Producción, Gestión, Coordinación, Administración, Compras, Capacitación), extras, «Repetir», habilitaciones, reportes con exportación a Excel, feriados · DIR no carga: ve la semana de todo el equipo (con los días hábiles sin cargar) y gestiona tipos de tarea, feriados, pedidos y reportes |
| Informe diario de obra | Lo carga el DT (pensado para el celular): clima, si se pudo trabajar, personal por gremio, avance de tareas, fotos, notas de pedido con foto del libro y observaciones. Pestaña «Informes diarios» por obra con resumen; aviso en el Dashboard de las obras sin informe; correcciones con autorización de DIR |
| Legajos | Pestaña de Equipo: estado de los documentos de cada persona, carga de fotos o PDF, vencimiento de contratos y pasantías; cada carga, consulta o baja queda registrada |
| Agenda | Contactos filtrables por tipo (Proveedores, Clientes, Equipo y tipos que crea el estudio) con empresa, contacto (APELLIDO, Nombre), teléfono, email, facturación, CUIT, domicilio, CBU/CVU, alias y nota. Los clientes se sincronizan con Clientes en los dos sentidos; el Equipo sale de Equipo |
| Ayuda | Videos cortos (cargar el Time Report, crear un proyecto, cargar el avance y personalizar las tareas) y preguntas frecuentes con buscador (se editan en apps/core/ayuda.py) |
| Registro de actividad | Guarda cada acción; no se puede modificar |

**Pendientes** (todavía no existen; no se dan por hechas): informe semanal para el cliente, gestión de adquisiciones, notificaciones, aprobaciones de gastos y decisiones,
comunicados, portal del cliente, pantalla para consultar el registro de actividad, envío de emails desde el
servidor (hoy «Olvidé mi contraseña» y las invitaciones no llegan).

## 6. Cómo se trabaja

- **Un botón por vez:** una pantalla o una acción. Se hace, se prueba, se guarda y recién después se pasa al siguiente.
- Antes de programar, cada botón tiene su ficha: qué hace, quién lo usa, dónde aparece, qué datos toca, **qué no
  debe tocar**, cómo se prueba y cuándo está terminado.
- Cada botón queda con su **prueba automática**, y antes de guardar pasan todas las pruebas, no solo la nueva.
- Un error se arregla como un botón más: primero la causa, después una prueba que lo reproduce y el arreglo mínimo.
- Se prueba a mano en el navegador, también en tamaño celular, con los usuarios de prueba.
- Cada cambio se guarda con un commit que dice qué hizo, en español.
- Lo hecho y lo que sigue se anota en **PLAN.md**.
- Una conversación con Claude Code por botón: al terminar, se empieza una nueva.

## 7. Cómo se cambia esta SPEC

Solo con el **OK de Pablo Saez (DIR)**. Claude Code nunca la modifica por su cuenta: propone el cambio y espera la
aprobación. Cada cambio se anota abajo con fecha y motivo.

| Fecha | Cambio | Motivo | Aprobó |
|---|---|---|---|
| 22/10/2026 | Primera versión | Ordenar las reglas del sistema según el manual de buenas prácticas | Pablo Saez (aprobada el 22/10/2026) |
| 22/10/2026 | Montos solo para DIR y Gestión Administrativa; historial de avance; certificados de obra | Pedido para la obra MZ (certificados quincenales) | Pablo Saez (lo pidió) |
| 22/10/2026 | El historial de avance lo ven solo DIR, Coordinación y el responsable de Gestión Administrativa | Pedido de Pablo | Pablo Saez (lo pidió) |
| 22/10/2026 | DIR puede eliminar proyectos y obras (papelera con restaurar) | Borrar lo cargado por error o de prueba | Pablo Saez (lo pidió) |
| 22/10/2026 | Documentos con enlace de Google Drive en lugar de subir el archivo | No duplicar archivos ni imágenes | Pablo Saez (lo pidió) |
| 22/10/2026 | Estados Activo / Stand by / Superado; criterios de pantalla (menú de 3 puntos, paneles laterales, síntesis); Resumen TR para DIR; certificados solo en obras y con dos formatos; foto de perfil | Ordenar en la SPEC los criterios usados en los últimos cambios | Pablo Saez (lo pidió) |
| 04/11/2026 | Importar proyectos desde Excel; etapas Masterplan, Pre anteproyecto y Proyecto ejecutivo | Cargar el listado de proyectos del estudio | Pablo Saez (lo pidió) |
| 04/11/2026 | Se quita la dirección marta.saezsanchez.com.ar y sus comandos | Solo quedan SOPHIA y OBRAS en el VPS | Pablo Saez (lo pidió) |
| 04/11/2026 | Clientes: apellido o razón social en mayúsculas y nombre aparte | Ordenar y escribir los clientes siempre igual | Pablo Saez (lo pidió) |
| 04/11/2026 | Tipo de proyecto u obra (Residencial, Comercial, Otros usos, Edificio en altura, Urbanizaciones, Masterplan), con columna y filtro | Ordenar y filtrar los proyectos por tipo | Pablo Saez (lo pidió) |
| 04/11/2026 | Time Report: una sola línea con «+» para sumar más; tipo de tarea «Coordinación» | Carga más simple | Pablo Saez (lo pidió) |
| 04/11/2026 | Coordinación de Proyectos edita datos y tareas de todos los proyectos y obras | Pedido de Pablo | Pablo Saez (lo pidió) |
| 09/11/2026 | Sección Ayuda: video del Time Report y preguntas frecuentes | Que el equipo aprenda a usar el sistema solo | Pablo Saez (lo pidió) |
| 09/11/2026 | Ayuda: video y preguntas de cómo crear un proyecto | Pedido de Pablo | Pablo Saez (lo pidió) |
| 09/11/2026 | Ayuda: video y preguntas de cómo cargar el avance y personalizar las tareas | Pedido de Pablo | Pablo Saez (lo pidió) |
| 09/11/2026 | Informe diario de obra (Dirección Técnica) | Trazabilidad diaria del avance de obra | Pablo Saez (lo pidió) |
| 10/11/2026 | Coordinación de Proyectos: crea, elimina y restaura proyectos y obras; ve montos; lee informes diarios; gestiona clientes; da de alta personal (sin tocar Gerencia) | Pedido de Pablo | Pablo Saez (lo pidió) |
| 10/11/2026 | Tipos de tarea del Time Report editables (agregar y desactivar) | Sumar tareas nuevas sin tocar el código | Pablo Saez (lo pidió) |
| 10/11/2026 | Dashboard de DIR nuevo, con indicadores, alertas y gráficos | Ver el estado del estudio de un vistazo y planificar | Pablo Saez (lo pidió) |
| 10/11/2026 | DIR no carga Time Report: ve el del equipo y gestiona los tipos de tarea | Pedido de Pablo | Pablo Saez (lo pidió) |
| 10/11/2026 | Nombres de proyectos y obras siempre en mayúsculas; eliminar clientes sin trabajos | Pedido de Pablo | Pablo Saez (lo pidió) |
| 12/11/2026 | Perfil Asistente de Dirección (jornada automática), Legajos y Agenda sincronizada con Clientes | Pedido de Pablo | Pablo Saez (lo pidió) |
| 12/11/2026 | Teléfonos con un solo formato (país +54, característica y número → «+54 381 300-4288»); filas de la Agenda con la misma altura; ausencia o permiso de la jornada automática con una casilla junto a cada día | Pedido de Pablo | Pablo Saez (lo pidió) |
| 13/11/2026 | Gestión de Adquisiciones, etapa 1: pedidos de obra y proyecto, circuito de 8 estados con autorización de DIR, hasta 3 cotizaciones, entregas parciales, avisos en la campana e importación de Trello | Pedido de Pablo | Pablo Saez (lo pidió) |
| 08/12/2026 | Color de destaque Aqua Splash (Pantone 14-4812 TCX, #85CED1): página activa del menú, opciones elegidas, lo que espera una decisión y un dato por gráfico; siempre con texto negro encima | Pedido de Pablo | Pablo Saez (lo pidió) |
