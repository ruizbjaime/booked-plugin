# Booked para Claude y ChatGPT

Los paquetes conectan al servidor MCP de
[Booked](https://booked.fincasdelavilla.com) —175 herramientas sobre
propiedades, reservas, contactos, calendario y dinero, con escrituras explícitas— e
incluyen una skill con las reglas de negocio que no caben en la descripción de
una herramienta.

Este repositorio incluye el *marketplace* de Claude y los paquetes para ambas
plataformas. Claude se instala por URL; ChatGPT requiere registrar su conexión
y generar el paquete con ese identificador. Las publicaciones siguen el
[versionado](#versionado) de los manifiestos.


## Paquetes

| Paquete | Plataforma | Autenticación |
| --- | --- | --- |
| `booked` | Claude Code / Cowork, instalaciones existentes | Token manual, máximo 30 días |
| `booked-oauth` | Claude Code / Cowork | Inicio de sesión en Booked, OAuth |
| `booked-chatgpt` | ChatGPT; manifiesto compatible con Codex | Inicio de sesión en Booked, OAuth |

Instala una sola variante de Booked en cada cliente para evitar herramientas
repetidas. Las reglas de negocio se mantienen en `shared/booked-fincas.md` y
se generan con `python3 scripts/sync-skills.py`. No edites las copias generadas.

**Versión 0.13.0:** despliega primero el
[PR #590](https://github.com/ruizbjaime/booked/pull/590) de Booked, que trae
las reservas de conjunto, editar, cambiar de estado y cobrar reservas, las
solicitudes del sitio, el cumplimiento TRA/SIRE y las nuevas lecturas. El
backend debe incluir también los PR que traen sincronizar calendarios ([PR #587](https://github.com/ruizbjaime/booked/pull/587)),
editar propiedades ([PR #588](https://github.com/ruizbjaime/booked/pull/588)) y
gastos, nómina e informes financieros ([PR #589](https://github.com/ruizbjaime/booked/pull/589)).
Editar bloqueos requiere el [PR #586](https://github.com/ruizbjaime/booked/pull/586),
con las notas de los bloqueos ([PR #585](https://github.com/ruizbjaime/booked/pull/585)).
Las preguntas de análisis requieren los PR [#583](https://github.com/ruizbjaime/booked/pull/583)
y [#584](https://github.com/ruizbjaime/booked/pull/584).
El backend también debe incluir la gestión de cotizaciones
([PR #581](https://github.com/ruizbjaime/booked/pull/581)), la retención o
devolución de cancelaciones ([PR #579](https://github.com/ruizbjaime/booked/pull/579)), reservas comisionadas
([PR #576](https://github.com/ruizbjaime/booked/pull/576)), cotizaciones
([PR #575](https://github.com/ruizbjaime/booked/pull/575)) y contactos
([PR #574](https://github.com/ruizbjaime/booked/pull/574)). Actualizar el
plugin no despliega el servidor ni amplía permisos existentes.
OAuth requiere además el soporte de la rama `feat/mcp-oauth` del backend.
Estos archivos preparan los paquetes; no registran ni publican una app en ChatGPT.

## Instalar con OAuth

El administrador debe completar primero [la configuración del backend](#preparar-el-backend).

En Booked, crea una integración en **Ajustes → Integraciones API** y selecciona
las propiedades administradas y comisionadas que quieres compartir. No necesitas
emitir un token manual. Durante la vinculación, escoge esa integración y marca
los permisos de lectura y, si quieres escribir desde el cliente, los de escritura. La pantalla muestra el alcance antes de autorizar.

### Claude

Añade el marketplace `ruizbjaime/booked-plugin` e instala **Booked — conexión con
OAuth**. En Claude Code:

```bash
claude plugin marketplace add ruizbjaime/booked-plugin
claude plugin install booked-oauth@booked
```

Abre `/mcp` y completa la autenticación de Booked en el navegador. En Claude /
Cowork también puedes añadir un conector remoto con la URL
`https://booked.fincasdelavilla.com/mcp/oauth` y completar la vinculación.
El servidor admite registro dinámico de clientes para los retornos permitidos.

### ChatGPT

1. Activa el modo desarrollador si está disponible en tu cuenta o espacio.
2. Registra una conexión MCP con
   `https://booked.fincasdelavilla.com/mcp/oauth`, autenticación OAuth y registro
   dinámico. Inicia sesión en Booked y autoriza el alcance.
3. Copia el ID técnico de la conexión real (`plugin_asdk_app_…`).
4. Genera el paquete con esa conexión. El directorio de salida debe ser nuevo,
   llamarse `booked-chatgpt` y quedar fuera de `plugins/booked-chatgpt`, incluso
   si se accede a él mediante un enlace simbólico:

```bash
python3 scripts/configure-chatgpt.py --app-id ID_REAL --output /tmp/booked-chatgpt
```

El script crea `.app.json` y enlaza el manifiesto a la conexión registrada.
El paquete fuente mantiene `.mcp.json` para clientes que aceptan MCP directo;
ChatGPT necesita el registro de la conexión. Instala el paquete generado por
la vía de plugins disponible en tu espacio; el marketplace de Claude no se
instala directamente en ChatGPT. La publicación pública es un paso separado.
Consulta la [documentación oficial de empaquetado](https://developers.openai.com/plugins/build/plugins).

### Caducidad y revocación

- **Token manual:** máximo 30 días, como antes.
- **OAuth:** autorización sin vencimiento temporal; accesos de 15 minutos y
  credenciales de renovación rotatorias sin caducidad temporal.
- Revoca el registro **OAuth …** desde la ficha de la integración en Booked
  para bloquear tanto consultas como renovaciones. Desactivar la integración
  o al anfitrión también bloquea el acceso. Quitar un plugin del cliente no
  sustituye la revocación en Booked.
- La contraseña se introduce únicamente en Booked. Ningún paquete guarda
  contraseñas, secretos de cliente ni tokens de usuario en el repositorio.

## Preparar el backend

En el repositorio de la aplicación, con el soporte OAuth y los cambios del
[PR #574](https://github.com/ruizbjaime/booked/pull/574) y del
[PR #575](https://github.com/ruizbjaime/booked/pull/575) revisados:

1. Instala las dependencias bloqueadas con `composer install` y aplica las
   migraciones mediante el procedimiento de despliegue habitual.
2. Genera las claves con `php artisan passport:keys` **solo si aún no existen**.
   Conserva las claves entre despliegues y protege también `APP_KEY`: cambiar
   esas claves invalida credenciales existentes. Nunca las subas a Git.
3. Configura `APP_URL` con el origen HTTPS del panel y habilita
   `INTEGRATION_OAUTH_ENABLED=true`. Reconstruye la caché de configuración.
4. Verifica que el proxy admite `/mcp/oauth`, `/oauth/authorize`, `/oauth/token`,
   `/oauth/register` y `/.well-known/oauth-*` en el dominio del panel.
5. Verifica descubrimiento, consentimiento y consulta con una cuenta de prueba
   en Claude y otra en ChatGPT antes de distribuir la versión. Confirma que el
   servidor ofrece `ver_contactos`, `crear_contacto` y `eliminar_contacto`, y que
   `editar_bloqueo` y `eliminar_bloqueo` exigen firma y `confirmado: true`. Comprueba también que ofrece
   `preparar_cotizacion`, `crear_cotizacion` y `ver_cotizaciones`, con sus
   flujos de gestión y las herramientas de análisis (de `huespedes_recurrentes`
   a `comparativo_interanual`), `gastos`, `gastos_de_nomina` e
   `informe_financiero`, `preparar_edicion_de_propiedad` con
   `editar_propiedad`, `sincronizar_calendarios` con
   `estado_de_sincronizacion`, y las veintinueve del
   [PR #590](https://github.com/ruizbjaime/booked/pull/590), entre ellas
   `ver_conjuntos`, `cotizar_conjunto`, `preparar_reserva_de_conjunto`,
   `solicitudes`, `cumplimiento_tra_sire` y `preparar_pago_de_reserva`, y las
   nueve de la 0.15.0: `preparar_acompanantes_de_reserva` y
   `agregar_acompanantes_a_reserva` ([PR #673](https://github.com/ruizbjaime/booked/pull/673)),
   `descansos_de_contrato` y `marcar_dia_de_descanso` ([PR #676](https://github.com/ruizbjaime/booked/pull/676)),
   `preparar_cambio_de_plazos_de_pago` y `cambiar_plazos_de_pago`
   ([PR #707](https://github.com/ruizbjaime/booked/pull/707)), `proyeccion` y
   `liquidacion_del_propietario` ([PR #766](https://github.com/ruizbjaime/booked/pull/766))
   y `posibles_duplicados` ([PR #792](https://github.com/ruizbjaime/booked/pull/792)),
   `conceder_compensatorio` ([PR #804](https://github.com/ruizbjaime/booked/pull/804))
   y `preparar_conversion_de_solicitud_en_reserva` y `convertir_solicitud_en_reserva`
   ([PR #818](https://github.com/ruizbjaime/booked/pull/818)), y
   `preparar_adicion_de_cabana_a_conjunto` y `agregar_cabana_a_conjunto`
   ([PR #888](https://github.com/ruizbjaime/booked/pull/888)), y
   `preparar_conversion_de_reserva_a_conjunto`, `convertir_reserva_a_conjunto`,
   `preparar_conversion_de_cotizacion_a_conjunto` y
   `convertir_cotizacion_a_conjunto`
   ([PR #897](https://github.com/ruizbjaime/booked/pull/897)), y
   `horas_extras` y `registrar_hora_extra`
   ([PR #1007](https://github.com/ruizbjaime/booked/pull/1007)), las ocho de
   operaciones de nómina, de `registrar_recargo` a `eliminar_dia_de_descanso`
   ([PR #1012](https://github.com/ruizbjaime/booked/pull/1012)), y las once de períodos y prestaciones, de `periodos_de_nomina` a
   `gestionar_cesantias` ([PR #1014](https://github.com/ruizbjaime/booked/pull/1014));
   verifica también las tres escrituras de gastos del [PR #1015](https://github.com/ruizbjaime/booked/pull/1015).
   La corrección de comisión e IVA individual requiere el [PR #1016](https://github.com/ruizbjaime/booked/pull/1016): comprueba que `preparar_edicion_de_reserva` anuncia ambos porcentajes y que `ver_reserva` permite consultar el desglose guardado.
   Para la cobertura operativa del anfitrión, verifica también las catorce
   herramientas de la sección «Cobertura operativa del anfitrión».
   El reparto del costo de un contrato entre sus pagadores requiere el [PR #1023](https://github.com/ruizbjaime/booked/pull/1023): comprueba que `gestionar_reparto_de_nomina` existe y que `ver_contrato` devuelve `reparto`.
   El precio acordado y los ajustes manuales requieren el [PR #1026](https://github.com/ruizbjaime/booked/pull/1026): comprueba que existen `preparar_gestion_de_ajustes_de_reserva` y `gestionar_ajustes_de_reserva`, que `preparar_edicion_de_reserva` acepta `precio_acordado` y `ajustes`, y que el desglose de `ver_reserva` trae `origen` y `ajuste_id`.
   El medio de pago real de cada pago requiere el [PR #1031](https://github.com/ruizbjaime/booked/pull/1031): comprueba que existen `preparar_correccion_de_medio_de_pago` y `corregir_medio_de_pago`, que `preparar_pago_de_reserva` y `preparar_pago_de_conjunto` aceptan `metodo_pago_id`, `procesador` y `referencia`, y que los pagos de `ver_reserva` traen `medio`, `medio_origen` y `medio_corregido`.
   La cancelación de reservas comisionadas requiere el [PR #1036](https://github.com/ruizbjaime/booked/pull/1036): comprueba que existen `preparar_cancelacion_de_reserva_comisionada` y `cancelar_reserva_comisionada` y que el consentimiento ofrece «Cancelar reservas comisionadas» (`brokered:cancel`).
   Los movimientos de cobro de comisiones requieren el [PR #1040](https://github.com/ruizbjaime/booked/pull/1040): comprueba que `preparar_gestion_de_comision_comisionada` acepta `operacion` `registrar`, `abonar`, `devolver` o `anular` (sin `corregir`), `monto_centavos`, `motivo`, `movimiento_id` y `operacion_id`, que su resumen trae `movimientos` y `movimientos_truncados`, y que `deudas.comisionadas_cobradas` trae `abonado` y `devuelto`.
   El enlace de autogestión del huésped requiere el [PR #1041](https://github.com/ruizbjaime/booked/pull/1041): comprueba que existen `preparar_enlace_de_autogestion` y `generar_enlace_de_autogestion` y que el consentimiento ofrece «Enlace de autogestión» (`guests:self_service_link`).
   Las comisiones de canales requieren un servidor que incluya el [PR #1051 de Booked](https://github.com/ruizbjaime/booked/pull/1051). Para consultar las comisiones usa `comisiones_de_canal`. Para registrar documentos, pagos y conciliaciones, concede `finance:channel_commissions` con las lecturas de propiedades y finanzas, y usa `preparar_gestion_de_comision_de_canal` antes de `gestionar_comision_de_canal`.
   `tools/list` debe devolver las 175 herramientas en una sola página. Actualizar solo el plugin no
   incorpora estas herramientas ni sus permisos al backend.

El registro dinámico permite HTTPS en `chatgpt.com`, `chat.openai.com`,
`claude.ai` y `claude.com`, y retornos locales de Claude Code. Las URI exactas
quedan fijadas en cada cliente registrado; no se admiten fragmentos ni credenciales
embebidas. Los límites de solicitudes también cubren el registro y los canjes.

Para revertir la habilitación, establece `INTEGRATION_OAUTH_ENABLED=false`:
la entrada histórica `/mcp` con Sanctum sigue funcionando. Antes de revertir
migraciones, revoca las autorizaciones OAuth; la migración también las invalida
al recuperar la columna de caducidad obligatoria.

## Desarrollo y validación

```bash
python3 scripts/sync-skills.py
python3 scripts/validate.py
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v
```

Las versiones de los tres paquetes y las entradas del marketplace de Claude
se publican coordinadas. CI exige el catálogo completo, versiones coincidentes,
la configuración de autenticación y rutas válidas a las skills y conexiones,
tanto en la fuente como en el paquete generado. También comprueba que las
skills coincidan con su fuente y ejecuta las pruebas de regresión en copias
temporales. La versión del servidor MCP sigue siendo independiente.

Las comprobaciones Python no requieren red y se ejecutan antes de instalar
Claude Code. CI fija Claude Code en `2.1.278`, la versión usada para validar
estos paquetes; actualiza esa versión de forma explícita al comprobar
compatibilidad con una nueva versión del cliente.

## Instalar la variante con token en Cowork

1. **Customize → Plugins → Add marketplace** y pega `ruizbjaime/booked-plugin`.
2. Instala **Booked** desde ese marketplace.
3. Cuando pida el **token de la integración**, pega el tuyo. Se emite en
   *Booked → Ajustes → Integraciones API* y se muestra una sola vez. El token
   decide lo que el plugin puede hacer: mira [Lectura y escritura](#lectura-y-escritura).

Para actualizar: **Update** en el marketplace.

## Instalar la variante con token en Claude Code

```bash
claude plugin marketplace add ruizbjaime/booked-plugin
claude plugin install booked@booked
```

## El token manual caduca a los 30 días

Es el techo que impone Booked a todo token de integración, y no se puede alargar
desde el plugin. Cuando el plugin conteste que no hay credenciales válidas, el
token está vacío, caducado o revocado — las tres se arreglan igual:

1. En *Booked → Ajustes → Integraciones API*, revoca el token viejo si sigue
   listado (su nombre queda reservado mientras no se revoque, aunque haya
   caducado) y emite uno nuevo con las mismas capacidades.
2. Pega el nuevo en la configuración del plugin: en Cowork, desde la ficha del
   plugin en **Customize → Plugins**; en Claude Code, desde el gestor `/plugin`.
   El almacenamiento depende del cliente y del sistema. Claude Code usa el
   llavero de macOS cuando está disponible; si falla o no hay un llavero
   compatible, usa `~/.claude/.credentials.json`. `sensitive: true` oculta el
   valor y evita guardarlo en `settings.json`, pero no garantiza un llavero en
   todas las plataformas. Consulta la
   [referencia de configuración de Claude](https://code.claude.com/docs/en/plugins-reference#user-configuration).

La herramienta `alcance_del_token` devuelve `caduca`; la skill le pide al
modelo que avise cuando falte menos de una semana.

## Versionado

Cada publicación sube `version` en los manifiestos de los tres paquetes y en
las entradas del marketplace de Claude, y lleva un tag `vX.Y.Z`. CI comprueba
que las versiones coincidan. La versión de los paquetes es independiente de
la del servidor MCP (`#[Version]` en `BookedServer`). El detalle de cada versión
está en [CHANGELOG.md](CHANGELOG.md).

## Qué hay dentro

```
shared/                          # la fuente de las skills: edita aquí, no las copias
├── booked-fincas.md             # las reglas de la respuesta: dinero, ids, alcance
├── auth-manual.md               # qué decir cuando falla el token manual
└── auth-oauth.md                # qué decir cuando falla la autorización OAuth
scripts/
├── sync-skills.py               # genera cada SKILL.md desde shared/ (--check en CI)
├── validate.py                  # versiones, conexiones y skills al día
└── configure-chatgpt.py         # empaqueta ChatGPT con el ID de su conexión
plugins/booked/                  # Claude, token manual
├── .claude-plugin/plugin.json   # identidad y el token que se pide al instalar
├── .mcp.json                    # el conector HTTP a /mcp, con el bearer en la cabecera
└── skills/booked-fincas/        # generada
plugins/booked-oauth/            # Claude, OAuth
├── .claude-plugin/plugin.json   # identidad; no pide token
├── .mcp.json                    # el conector HTTP a /mcp/oauth, sin cabeceras
└── skills/booked-fincas/        # generada
plugins/booked-chatgpt/          # ChatGPT, OAuth
├── .codex-plugin/plugin.json    # manifiesto OpenAI
├── .mcp.json                    # /mcp/oauth; el paquete generado lo cambia por .app.json
└── skills/booked-fincas/        # generada
```

En `booked`, el token viaja como `Authorization: Bearer` hacia
`https://booked.fincasdelavilla.com/mcp`. El cliente gestiona su almacenamiento
con `sensitive: true`, según lo explicado arriba; el paquete no lo guarda en
este repositorio. Los paquetes OAuth no llevan credenciales: el cliente las
obtiene al vincularse con
`https://booked.fincasdelavilla.com/mcp/oauth`. El servidor vive en el repo de
la aplicación, en `app/Mcp/`, y la puerta remota se monta en `routes/ai.php`.

## Cotizaciones persistidas

La skill ya guía `preparar_cotizacion` → confirmación explícita →
`crear_cotizacion` para propiedades propias, administradas y comisionadas.
El servidor pregunta datos y selecciones pendientes y guarda un borrador
con número y enlace; no reserva fechas, registra pagos ni envía mensajes.

Para usar esta función, despliega el soporte correspondiente de
Booked y comprueba ambas herramientas en `tools/list`. Habilita escrituras
con `INTEGRATION_WRITES_ENABLED=true` y concede «Guardar cotizaciones» más
las lecturas de la rama y los permisos de contactos necesarios. Los tokens y
consentimientos existentes no ganan permisos automáticamente. Ante una
respuesta perdida, consulta `ver_cotizaciones` antes de repetir.

## Gestionar cotizaciones

`ver_cotizaciones` lista las cotizaciones de una propiedad (administrada o
comisionada) con filtros por propiedad, estado, número y `seguimiento` de
enviadas vigentes (`expiring` o `unanswered`), o da el detalle de una:
desglose, destinatario, notas, `acciones_posibles` y si ya es una reserva. En
una administrada de Directo para cliente final, `oferta_publica` trae el
enlace a la ficha del sitio público y, si el sitio la cotiza más cara, el
descuento por reservar directo; también llega al crear o editar. Las
de un conjunto llevan `tipo_inventario: conjunto` y sus cabañas; de ellas se
editan fechas, reparto y notas, y convertirlas crea una reserva por cabaña,
todas o ninguna. Una cotización puede llevar un cupo excepcional
(`cupo_excepcional`): más huéspedes que la capacidad publicada, acordados por
el anfitrión, que la reserva hereda al convertirla; la cabecera de una de
conjunto cuenta en `cabanas_con_cupo_excepcional` cuántas cabañas lo llevan.
Cada escritura requiere preparación, lectura del resumen, una firma de un
solo uso (treinta minutos; salvo la del envío por correo, sin cruzar la
medianoche) y el sí explícito del anfitrión.

- **Cambiar el estado** (`preparar_cambio_de_estado_de_cotizacion` →
  `cambiar_estado_de_cotizacion`): enviar, aceptar, rechazar o volver a
  borrador. «Enviar» solo registra que el anfitrión la envió; Booked no manda
  nada al huésped. Rechazar es definitivo.
- **Enviar por correo** (`preparar_envio_de_cotizacion` →
  `enviar_cotizacion`). Solo a petición del anfitrión, para un borrador
  vigente de venta directa. Tras leerle el destinatario y las consecuencias,
  espera su confirmación explícita. Booked programa un correo real con el
  PDF y el enlace y marca la cotización como enviada.
- **Editar un borrador** (`preparar_edicion_de_cotizacion` →
  `editar_cotizacion`): fechas, vigencia, ocupación, descuentos y notas, y en
  comisionadas alojamiento, cargos y comisión. De un conjunto, fechas, el
  reparto entero por cabaña y notas; su vigencia la pone Booked. Solo se envían
  los campos que cambian; el precio se recalcula a la fecha de hoy como en la
  ficha.
- **Convertir en reserva** (`preparar_conversion_de_cotizacion` →
  `convertir_cotizacion_en_reserva`): una cotización aceptada pasa a reserva
  pendiente con su precio y retiene las noches. La preparación pregunta método
  y compromiso de pago, el huésped real si el destinatario es un comisionista,
  un teléfono si falta y, en cotizaciones antiguas sin precio guardado, si se
  acepta el precio vigente.

La escritura se niega si la cotización, su precio o las condiciones de pago
cambiaron desde la preparación. Primero debe desplegarse el
[PR #581 del servidor](https://github.com/ruizbjaime/booked/pull/581) y estar
habilitado `INTEGRATION_WRITES_ENABLED=true`. Emite un token aparte o vuelve a
autorizar OAuth con «Cambiar el estado de cotizaciones» (`quotations:transition`),
«Editar cotizaciones» (`quotations:update`) o «Convertir cotizaciones en
reservas» (`quotations:convert`), además de «Cotizaciones» (`quotations:read`).
El envío por correo requiere «Enviar cotizaciones por correo»
(`quotations:send`) y «Consultar contactos» (`contacts:read`). Actualizar el
plugin no concede estos permisos.

## Crear reservas comisionadas

`preparar_reserva_comisionada` recibe la propiedad de
`listar_propiedades_comisionadas`, un huésped de `ver_contactos` y los datos
proporcionados por el anfitrión. Un contacto nuevo se crea por separado con
`crear_contacto` y su permiso `contacts:create`. La entrada debe ser hoy o
posterior; la salida es exclusiva. Se solicitan estado pendiente o confirmado,
ocupación, alojamiento, cargos y una sola forma de comisión (configurada,
porcentaje o monto fijo). Los importes viajan en centavos enteros. Las edades
son opcionales, pero una lista proporcionada debe incluir a todos los niños.

La preparación no ocupa noches. Con solo permisos de lectura puede mostrar el
resumen, pero no entrega una firma de creación. La disponibilidad únicamente
cubre las reservas registradas en Booked; hay que comprobarla con el propietario.
Tras leer el resumen completo y recibir el sí explícito del anfitrión,
`crear_reserva_comisionada` recibe solo `firma` y `confirmado: true`. La firma
está vinculada a la credencial y es válida hasta treinta minutos, sin pasar de
medianoche en Bogotá. El servidor vuelve a comprobar los datos y la disponibilidad.
No se registran pagos ni cobros de comisión. Si se pierde la respuesta, consulta
`reservas_comisionadas` antes de preparar otra creación.

Primero debe desplegarse el [PR #576 del servidor](https://github.com/ruizbjaime/booked/pull/576)
y estar habilitado `INTEGRATION_WRITES_ENABLED=true`. Emite un token aparte o
vuelve a autorizar OAuth con «Crear reservas comisionadas» (`brokered:create`)
y `brokered:read`, `finance:read` y `contacts:read`. La integración debe incluir
la propiedad en su alcance comisionado; autorizar propiedades administradas no
concede acceso a las comisionadas. Actualizar el plugin no concede estos permisos.

## Cobrar comisiones de reservas comisionadas

El cobro de la comisión de una reserva comisionada es un historial de
movimientos: abonos del propietario y devoluciones al propietario, cada uno
con su fecha. `preparar_gestion_de_comision_comisionada` recibe
`reserva_comisionada_id` y una `operacion`:

| Operación | Qué registra | Datos |
| --- | --- | --- |
| `registrar` | Un abono por todo el saldo: lo acordado menos lo cobrado neto, también en una reserva cancelada o no presentada | `fecha_cobro`; `nota` opcional |
| `abonar` | Un abono parcial; la comisión queda pendiente con saldo | `fecha_cobro`, `monto_centavos` (no más que lo acordado menos lo cobrado neto, también en una cancelada o no presentada, aunque su `pendiente` sea cero); `nota` opcional |
| `devolver` | Dinero que el anfitrión devolvió al propietario | `fecha_cobro`, `monto_centavos` (no más que el cobro neto); `nota` opcional |
| `anular` | Invalida un movimiento registrado por error; queda en el historial como anulado | `motivo` y `movimiento_id`, que solo se omite si hay un único movimiento vigente |

`corregir` ya no existe: para cambiar la fecha o el importe de un movimiento,
se anula con motivo y se registra de nuevo. La fecha es la real del
movimiento y nunca futura. La preparación no cambia nada: muestra el antes y
el después (`comision`, `abonado`, `devuelto`, `cobrada`, `pendiente`,
`ingreso`), el movimiento, los movimientos vigentes (`movimientos`, hasta
veinte, con `movimientos_truncados`), las consecuencias y si la reserva pasa al
propietario actual. Tras el sí explícito del anfitrión,
`gestionar_comision_comisionada` recibe solo `firma` y `confirmado: true`.

El resumen trae `operacion_id`. Si se pierde la respuesta de un registro,
abono o devolución, se prepara de nuevo con el mismo `operacion_id` y los
mismos datos (si se omite `nota`, se conserva la guardada): si el movimiento ya
existe, `recuperacion: true` y confirmar devuelve el mismo movimiento sin
duplicarlo; un movimiento nuevo omite `operacion_id` y Booked genera uno.
`comisiones_de_reservas_comisionadas` filtra los pendientes por
salida y los cobrados por la fecha del último abono; filtrada por
`reserva_comisionada_id`, trae los últimos veinte movimientos de la reserva,
anulados incluidos con su motivo. Lo cobrado cuenta en la fecha de cada abono
y las devoluciones restan en la suya (`deudas.comisionadas_cobradas`, con
`abonado` y `devuelto`). La comisión que se conserva de una reserva cancelada o
no presentada cuenta como ingreso en `ingresos_del_ano` desde la cancelación
(o la llegada) o desde el abono, si es posterior. Una reserva con movimientos
vigentes no se puede eliminar ni cambiar de propietario o de propiedad. No se
mueve dinero, no se generan recibos ni se envían mensajes.

Requiere el [PR #1040 del servidor](https://github.com/ruizbjaime/booked/pull/1040).
Preparar requiere `brokered:read` y `finance:read`; confirmar añade «Gestionar
cobros de comisiones» (`brokered:commission_payments`), el mismo permiso de
antes: una credencial que ya lo tenía no necesita reconectar.

## Cancelar reservas comisionadas

`preparar_cancelacion_de_reserva_comisionada` recibe como
`reserva_comisionada_id` el `id` de `reservas_comisionadas` o el
`reserva_comisionada_id` de `comisiones_de_reservas_comisionadas`; nunca el id
de una reserva administrada, que se cancela con `cancelar_reserva`. No cambia
nada: muestra el antes y el después de la reserva y de su comisión (acordada,
exigible, abonada, devuelta, cobrada neta e ingreso, con su fecha de cobro y si
cuenta como ingreso), si la
reserva pasará al propietario actual de la propiedad, las consecuencias y los
impedimentos. No se cancela una reserva ya cancelada, completada o marcada como
no presentado, ni una estancia confirmada o en curso cuya hora de salida ya
pasó. Sin «Cancelar reservas comisionadas» (`brokered:cancel`) o con las
escrituras apagadas, la preparación devuelve el resumen con un aviso y sin
firma.

Tras leer el resumen completo y recibir el sí explícito del anfitrión,
`cancelar_reserva_comisionada` recibe solo `firma` y `confirmado: true` y
devuelve el estado final y la comisión exigible. La firma es de un solo uso y
caduca a los treinta minutos. Si la reserva, su comisión, su cobro, su
propietario o los permisos cambiaron desde la preparación, Booked rehúsa:
vuelve a preparar. Si se pierde la respuesta, consulta `reservas_comisionadas`
antes de repetir.

Cancelar libera las noches y conserva la reserva y la comisión acordada como
historial. Sin cobro registrado, la comisión deja de ser exigible: su saldo
exigible queda en cero, sale de las cuentas por cobrar y, si contaba como
ingreso de la estancia, deja de contar. Lo ya cobrado sigue cobrado y se
conserva como ingreso retenido desde la cancelación; si el cobro era parcial,
el saldo deja de ser exigible. Cancelar no devuelve dinero ni anula
movimientos: una devolución al propietario se registra aparte con
`preparar_gestion_de_comision_comisionada` (`operacion: devolver`). No se
envían correos ni mensajes.

Primero debe desplegarse el [PR #1036 del servidor](https://github.com/ruizbjaime/booked/pull/1036)
y estar habilitado `INTEGRATION_WRITES_ENABLED=true`. Preparar requiere
`brokered:read` y `finance:read`; cancelar añade «Cancelar reservas
comisionadas» (`brokered:cancel`), un permiso nuevo: emite un token aparte o
vuelve a autorizar OAuth seleccionándolo. La integración debe incluir la
propiedad en su alcance comisionado. Actualizar el plugin no concede este
permiso.

## Retener o devolver tras cancelar

Después de cancelar, `cancelar_reserva` indica con `decision_de_pagos_pendiente`
si queda dinero cobrado por decidir (solo cuando el token lee importes).
`preparar_retencion_o_devolucion` sin `decision` describe la situación, y la
modalidad la decide el servidor:

- **`anfitrion`**: el anfitrión cobró los pagos. Puede retener todo lo cobrado
  o devolver una parte o todo, con fecha, medio de pago y, en una devolución
  parcial, la opción de retener el resto.
- **`canal`**: la plataforma manejó el pago. Solo se registra el neto que le
  liquidó al anfitrión (`monto_centavos` obligatorio).

Admite reservas canceladas o no presentadas de cualquier canal, importadas
incluidas. Las de un anfitrión externo, las de propiedades sin
finanzas y las que mezclan pagos del canal y del anfitrión se deciden en
Booked, igual que revocar o corregir una decisión ya registrada. Con la
decisión, la herramienta devuelve un resumen y una firma de un solo uso, válida
treinta minutos; `registrar_retencion_o_devolucion` recibe solo `firma` y
`confirmado: true` tras el sí explícito del anfitrión. No transfiere dinero:
anota lo que el anfitrión hizo. Si se pierde la respuesta, consulta
`ver_reserva` antes de preparar otra vez.

Una cabaña de conjunto responde por el conjunto entero: con el `reserva_id` de
cualquiera de ellas, la preparación devuelve `situacion_conjunto` y, con
`decision: retener`, `resumen_conjunto` con el reparto por cabaña. Solo se
retiene todo lo retenible de las cabañas canceladas, sin montos parciales ni
`retener_resto`; la devolución de un conjunto se registra en Booked. Registrar
exige además «Reservas de conjunto» (`groups:manage`): sin él la preparación
muestra el resumen con un aviso y sin firma. La respuesta trae en `conjunto` lo
retenido por cabaña y el total retenido. Requiere el
[PR #875](https://github.com/ruizbjaime/booked/pull/875) de Booked.

Primero debe desplegarse el [PR #579 del servidor](https://github.com/ruizbjaime/booked/pull/579)
y estar habilitado `INTEGRATION_WRITES_ENABLED=true`. Emite un token aparte o
vuelve a autorizar OAuth con «Retener o devolver pagos de cancelaciones»
(`bookings:settle_cancellation`) y `properties:read`, `bookings:read` y
`finance:read`. Actualizar el plugin no concede estos permisos.

## Editar, cambiar de estado y cobrar reservas

Nueve flujos escriben sobre una reserva existente, cada uno con preparación,
resumen, firma de un solo uso (treinta minutos) y el sí explícito del
anfitrión; si la reserva cambió desde la preparación, no guardan nada:

- **Editar** (`preparar_edicion_de_reserva` → `editar_reserva`): fechas,
  ocupación, mascotas, método de pago o responsable de una reserva no
  importada de Directo o del sitio público, y las notas de una de cualquier
  canal. Si cambian las fechas, el precio se recalcula con la configuración de
  hoy y se guarda el total mostrado. Si solo cambia la ocupación o las
  mascotas y los precios de la reserva cambiaron desde que se reservó, la
  preparación no firma: `faltan` trae `campo: precio` con la pregunta y sus
  cifras, y el anfitrión elige `precio: recalcular` (precios de hoy) o
  `precio: mantener` (no se toca el dinero; un cargo aparte se añade a mano
  en Booked). El asistente nunca elige por él. Una reserva completada,
  cancelada o no-show tiene el precio cerrado: su ocupación se corrige sin
  tocar el dinero y sus fechas no se mueven. Requiere el
  [PR #884](https://github.com/ruizbjaime/booked/pull/884) de Booked.

  **Corrección de comisión de plataforma:** para una reserva individual,
  incluso importada o completada, prepara con `reserva_id`,
  `comision_plataforma_porcentaje` (base) e `iva_comision_porcentaje` (IVA
  sobre la comisión), sin otros cambios. Por ejemplo, base 18 e IVA 19 dan
  21,42 % efectivo. Requiere `finance:read` y `bookings:update` para
  confirmar. El resumen compara comisión, payout, reparto, administración
  y saldo exigible; el libro contable y el estado del portal requieren sus
  permisos específicos. Confirma solo con la firma y el sí explícito. No
  altera el total del huésped, los pagos ni las tarifas globales; rechaza
  discrepancias de condiciones económicas o subtotales. No aplica a
  conjuntos, ventas por agente comisionista ni reservas de anfitrión externo.
  Si se pierde la respuesta, consulta `detalle.comision_plataforma` en
  `ver_reserva`. No añade herramientas a `tools/list`.

  **Extensión con precio acordado:** para alargar una reserva individual
  (noches antes de la llegada o después de la salida) a un precio pactado,
  prepara con las fechas nuevas y `precio_acordado` (`motivo` y un
  `precio_por_noche_centavos` común o `noches` con el precio de cada una).
  Las noches, cargos y descuentos que ya tenía conservan su importe; las
  nuevas se guardan al precio pactado con la tarifa del día como
  referencia. Por ejemplo, 3 noches por 1.500.000 COP ya pagadas más una
  acordada a 420.000 quedan en 4 noches, total 1.920.000 y saldo 420.000.
  No acorta, no mueve, no cambia la ocupación ni se combina con `precio`; un
  recálculo posterior descarta los precios acordados con aviso previo. La
  misma preparación acepta `ajustes` (cargos y descuentos manuales) junto a
  un cambio de estancia, guardados en una sola operación. El resumen trae
  `economia` con antes y después: total, pagado, pendiente, comisiones,
  reparto, desglose y plazos. Requiere `finance:read`.
- **Cargos y descuentos manuales**
  (`preparar_gestion_de_ajustes_de_reserva` → `gestionar_ajustes_de_reserva`):
  crea, edita o elimina hasta diez cargos o descuentos manuales de una
  reserva individual de cualquier canal, también sincronizada; los
  descuentos son fijos o porcentuales y descuentan del total
  (`plataforma`) o solo del payout (`anfitrion`). Edita o elimina por el
  `ajuste_id` del desglose de `ver_reserva`; las noches y los cargos del
  catálogo no se tocan. Todo o nada, con antes y después económico. No
  aplica a cabañas de un conjunto ni a reservas de anfitrión externo.
- **Cambiar el estado** (`preparar_cambio_de_estado_de_reserva` →
  `cambiar_estado_de_reserva`): confirmar, volver a pendiente, no-show,
  reconfirmar, reactivar o reabrir, en cualquier canal. Cancelar sigue siendo
  `cancelar_reserva`; check-in y salida son automáticos.
- **Registrar un pago** (`preparar_pago_de_reserva` →
  `registrar_pago_de_reserva`): un pago que el anfitrión ya recibió, en una
  reserva de cualquier canal con compromiso de pago en Booked, por segmento
  (depósito, saldo o total), con su recibo cuando el segmento queda pagado. Si
  se pierde la respuesta, se recupera preparando con el mismo `operacion_id`.
  El anfitrión dice con qué medio le pagaron: `metodo_pago_id` (del catálogo
  `metodos_de_pago` de la preparación) y, opcionales, `procesador` y
  `referencia`. Si no lo sabe, se omite: el pago queda sin medio declarado,
  la preparación lo avisa y las lecturas muestran el previsto de la reserva
  como «previsto, sin verificar». El medio previsto de la reserva no cambia.
- **Mover los plazos de pago** (`preparar_cambio_de_plazos_de_pago` →
  `cambiar_plazos_de_pago`): las fechas límite del anticipo, el saldo o el
  pago total de una reserva de cualquier canal o de un conjunto entero; deja
  la fecha anterior en el historial y no registra pagos.
- **Agregar acompañantes** (`preparar_acompanantes_de_reserva` →
  `agregar_acompanantes_a_reserva`): con nombre y documento, todos o ninguno;
  los crea en la libreta y los precarga en la autogestión del huésped, sin
  avisarle ni cambiar precio u ocupación.
- **Enlace de autogestión** (`preparar_enlace_de_autogestion` →
  `generar_enlace_de_autogestion`): obtiene, emite o pone al día el enlace
  público por el que el huésped ve y completa sus datos de registro (TRA, SIRE
  o seguro hotelero) de una reserva pendiente, confirmada o en curso (cualquier
  canal, iCal incluido) o de un conjunto (sirve el `reserva_id` de cualquiera de
  sus cabañas, siempre que todas estén en alcance). La preparación es de solo
  lectura y nunca devuelve el URL ni datos personales: muestra estado
  (`ninguno`, `vigente`, `vencido` o `revocado`), `vence_el` (`null` si no
  existe o está revocado), si fue usado, `avisos`, impedimentos, consecuencias
  y el efecto previsto. Estado y efecto son independientes: un enlace `vigente`
  puede prever `renovar` si ya no cubre la estancia (por ejemplo, tras moverse
  la llegada por iCal) o si el conjunto necesita ponerse al día, y `avisos`
  explica el motivo. Los efectos son `recuperar` (vigente, al día y abre el
  formulario: sin cambios), `emitir`, `renovar` (conserva el mismo URL y lo
  pone al día —vigencia o cabaña de cumplimiento del conjunto—, esté vencido o
  vigente pero desactualizado) o `reemitir` (crea un URL nuevo tras revocación;
  el anterior queda inutilizado y los correos automáticos previos a la llegada
  pueden incluir el nuevo). En un conjunto, si la cabaña de cumplimiento está
  cancelada o cerrada, es un impedimento sin URL y el anfitrión debe revisar la
  asignación en Booked. Si entre preparar y confirmar entra o sale una cabaña
  del conjunto o se revoca de nuevo el enlace (aunque el efecto siga siendo
  `reemitir`), la confirmación responde que cambió y hay que preparar de nuevo;
  tras cualquier escritura o ante una respuesta perdida, una nueva preparación
  converge a `recuperar`. Tras el sí explícito, la generación devuelve el URL
  solo al anfitrión: Booked no avisa al huésped, no completa ni transmite
  TRA/SIRE y no toca precios ni ocupación. Rotar un enlace vigente o revocar
  uno sigue siendo solo desde el panel de Booked.
- **Anular un pago o una devolución** (`preparar_anulacion_de_pago` →
  `anular_pago`): deshace, con motivo, un registro hecho por error y anula o
  reemite su recibo.
- **Corregir el medio de un pago** (`preparar_correccion_de_medio_de_pago` →
  `corregir_medio_de_pago`): cambia, con motivo y auditoría, el medio real,
  el procesador y la referencia de un pago de una reserva (`reserva_id`) o
  de un conjunto (`conjunto_id`), sin tocar monto, fecha, estado ni medio
  previsto. Se envían los valores finales: un procesador o una referencia
  omitidos se borran. Si cambia lo impreso (medio o procesador), el recibo
  vigente del segmento se anula y se reemite con otro número; la referencia
  no se imprime. Vale en reservas canceladas o no presentadas y en pagos
  anulados por una devolución, no en uno anulado por el anfitrión. Ante una
  respuesta perdida, consulta `ver_reserva` o `ver_reserva_de_conjunto`.

`ver_reserva` y `ver_reserva_de_conjunto` dan en cada pago `medio`,
`medio_id`, `medio_origen` (`registrado` o `previsto_sin_verificar`),
`procesador`, `referencia` y `medio_corregido`; cada recibo congela su
desglose por medio (`medio` y, si lo pagaron varios, `medios`).

`cambios_por_revisar` lista los avisos que dejó la sincronización de
calendarios —fechas aplicadas o diferidas, cancelaciones, pagos por
conciliar— y `marcar_cambio_revisado` cierra uno tras confirmación explícita,
sin aplicar ni deshacer nada. Ninguno de estos flujos mueve dinero.

Emite un token aparte o vuelve a autorizar OAuth con «Editar reservas»
(`bookings:update`), «Cambiar el estado de reservas» (`bookings:transition`),
«Registrar pagos» (`bookings:register_payment`, también para los plazos y
para corregir el medio de un pago),
«Anular pagos» (`bookings:void_payment`), «Agregar acompañantes»
(`guests:write`) o «Enlace de autogestión» (`guests:self_service_link`), con
«Propiedades» y «Reservas»; los de pagos, su medio y
plazos exigen además «Importes y pagos», y los plazos o el medio de un pago
de un conjunto, «Reservas de conjunto».

## Conjuntos

Un conjunto son varias cabañas cercanas que se venden juntas. Solo existe
para una credencial que alcanza **todas** sus cabañas: con una fuera del
alcance de la integración, `ver_conjuntos` no lo muestra y ninguna herramienta
lo lee ni lo escribe.

- **Consultar:** `ver_conjuntos` y `ver_reserva_de_conjunto`.
- **Reservar sin cotización:** `cotizar_conjunto` propone el reparto más
  barato entre las cabañas libres, o cotiza el que dicte el anfitrión, con
  las mascotas por cabaña;
  `preparar_reserva_de_conjunto` recibe ese `reparto_para_cotizar` y pregunta
  huésped, método y compromiso de pago una sola vez; `crear_reserva_de_conjunto`,
  tras el sí, crea una reserva pendiente por cabaña, todas o ninguna.
- **Cotizar y convertir:** el mismo reparto va a `preparar_cotizacion` con
  `tipo_inventario: conjunto`; la cotización se gestiona con las herramientas
  de siempre.
- **Mover, cambiar de estado o cobrar:** `preparar_edicion_de_conjunto` →
  `editar_conjunto`, `preparar_cambio_de_estado_de_conjunto` →
  `cambiar_estado_de_conjunto` (cancelar incluido) y
  `preparar_pago_de_conjunto` → `registrar_pago_de_conjunto`, siempre para
  todas las cabañas a la vez, todo o nada. Las fechas no se mueven mientras
  una cabaña que sigue en la estancia tenga el check-in hecho o la estancia
  terminada: `preparar_edicion_de_conjunto` lo devuelve como impedimento, sin
  firma, y nombra `preparar_edicion_de_reserva` para una cabaña sola; la
  ocupación sí se cambia, preparando sin fechas. Requiere el
  [PR #878](https://github.com/ruizbjaime/booked/pull/878) de Booked. Al
  cambiar solo la ocupación, `preparar_edicion_de_conjunto` hace la misma
  pregunta de `precio` que una reserva, una sola por guardado y solo para las
  cabañas cuyos precios cambiaron
  ([PR #884](https://github.com/ruizbjaime/booked/pull/884)).
- **Añadir una cabaña:** `preparar_adicion_de_cabana_a_conjunto` →
  `agregar_cabana_a_conjunto` crea una reserva nueva dentro de un conjunto ya
  reservado, en una propiedad de su grupo, con el precio de hoy y la misma
  proporción de anticipo del conjunto; las demás cabañas no cambian. Si con
  ella un tramo vuelve a quedar debido con su fecha límite vencida, la
  preparación pide una fecha nueva al anfitrión para todas las cabañas.
  Quitar una cabaña es cancelar su reserva. Requiere el
  [PR #888](https://github.com/ruizbjaime/booked/pull/888) de Booked.

Escribir requiere «Reservas de conjunto» (`groups:manage`) con «Propiedades»,
«Reservas» y «Cotizar estancias»; cobrar, además «Importes y pagos».
Lo cobrado de un conjunto cancelado se retiene con
`preparar_retencion_o_devolucion` → `registrar_retencion_o_devolucion`
(sección «Retener o devolver tras cancelar»); devolverlo, archivar el conjunto
y anular sus pagos se hacen en Booked.

## Solicitudes del sitio y TRA/SIRE

`solicitudes` lista las solicitudes de reserva del sitio público con los datos
de quien las envió. `preparar_conversion_de_solicitud` →
`convertir_solicitud_en_cotizacion` crea, tras el sí, una cotización borrador
con el precio que elige el anfitrión —el que vio el huésped o el de hoy—;
`preparar_conversion_de_solicitud_en_reserva` → `convertir_solicitud_en_reserva`
la convierte directo en una reserva pendiente, sin cotización que enviar;
`descartar_solicitud` la cierra para siempre tras confirmación explícita. Leer
requiere «Solicitudes del sitio» (`inquiries:read`); escribir, «Gestionar
solicitudes» (`inquiries:manage`) con «Cotizaciones» (`quotations:read`), y la
reserva directa además «Cambiar el estado de cotizaciones»
(`quotations:transition`) y «Convertir cotizaciones en reservas»
(`quotations:convert`).

`cumplimiento_tra_sire` dice qué falta reportar a la TRA o al SIRE por
propiedad y reserva, como estados y conteos: nunca nombres, documentos ni
nacionalidades. La obligación TRA comienza al confirmar la llegada efectiva. El anfitrión puede confirmarla para una reserva o para las cabañas activas de un conjunto. Requiere «Cumplimiento TRA/SIRE» (`compliance:read`).

Primero debe desplegarse el [PR #590 del servidor](https://github.com/ruizbjaime/booked/pull/590)
y, para escribir, estar habilitado `INTEGRATION_WRITES_ENABLED=true`.
Actualizar el plugin no concede estos permisos.

## Cobertura operativa del anfitrión

Estas operaciones requieren desplegar primero la versión del servidor Booked
que las incorpora. Descubre las herramientas con el catálogo MCP y consulta
sus esquemas antes de llamar: instalar el plugin no despliega el backend ni
amplía las autorizaciones vigentes.

| Flujo | Lectura, preparación y escritura | Alcance y límites |
| --- | --- | --- |
| Cobrar comisiones de reservas comisionadas | `comisiones_de_reservas_comisionadas`, `preparar_gestion_de_comision_comisionada` y `gestionar_comision_comisionada` | Pendientes por vencimiento (salida) y cobros netos por fecha del último abono, con el historial de movimientos de cada reserva. Registra el saldo, abonos parciales y devoluciones, o anula con motivo un movimiento erróneo, sin modificar la comisión pactada ni transferir dinero. |
| Cancelar reservas comisionadas | `reservas_comisionadas`, `preparar_cancelacion_de_reserva_comisionada` y `cancelar_reserva_comisionada` | Cancela una reserva comisionada que aún admite cancelación. Sin cobro, la comisión deja de ser exigible y conserva su importe acordado; una cobrada sigue cobrada. No devuelve dinero, no anula cobros ni envía nada. |
| Gestionar trabajadores ocasionales | `trabajadores_ocasionales`, `gestionar_trabajador_ocasional` | Consulta fichas de todo el anfitrión e historial o saldos por propiedades autorizadas; crea, edita (también activa o desactiva) o elimina fichas, conservando su historial. El trabajo y su pago se registran por separado mediante `gestionar_gasto` y `gestionar_pago_de_gasto`. |
| Renovar un contrato de nómina | `ver_contrato`, `gestionar_vigencia_de_contrato` | Renueva un contrato fijo activo o lo convierte a indefinido. Terminar contratos, modificar salarios o añadir y quitar pagadores requiere el panel. |
| Cambiar el reparto de un contrato entre sus pagadores | `ver_contrato`, `gestionar_reparto_de_nomina` | Fija desde un mes el porcentaje del costo que asume cada pagador del contrato, o elimina la vigencia de ese mes. Re-asienta los períodos calculados del rango; un período pagado lo impide y las prestaciones pagadas conservan su reparto. No cambia el empleador legal ni quién es pagador. |
| TRA | `detalle_tra_sire`, `preparar_registros_tra_sire`, `completar_registro_tra_sire`, `enviar_tra`, `conciliar_tra` | Crea borradores y completa registros, incluidas fechas por persona; encola el envío al MinCIT y concilia solo tras comprobar externamente un resultado ambiguo. También registra por huésped la declaración del anfitrión tras verificar un reporte manual en el portal MinCIT. |
| SIRE | `detalle_tra_sire`, `preparar_registros_tra_sire`, `completar_registro_tra_sire`, `exportar_sire`, `marcar_reporte_sire` | Consulta fechas efectivas, entradas y salidas por huésped, prepara el TXT y declara los movimientos cuando el anfitrión confirma su carga o registro por portal. Permite revocar reportes concretos y limpiar una marca histórica sin desglose. |

Las consultas de cumplimiento no necesitan revelar documentos ni identidades:
no se deben buscar en otras herramientas. Para completar un registro, usa solo
los datos necesarios facilitados por el anfitrión; no transcribas los archivos
de SIRE con información de huéspedes en el chat. `preparar_registros_tra_sire`
es una escritura: crea borradores solo tras su propia confirmación. Una
respuesta `encolado: true` de TRA no implica recepción por MinCIT. La
exportación SIRE devuelve el archivo en Base64: conserva los bytes exactos
en un TXT para el anfitrión si el cliente permite entregarlo; de lo contrario,
remite a la descarga del panel. No envíes esos datos a otros servicios.

Selecciona exclusivamente los permisos necesarios para cada flujo:

| Flujo | Lecturas | Escrituras |
| --- | --- | --- |
| Comisiones de reservas comisionadas | `brokered:read`, `finance:read` | `brokered:commission_payments` |
| Cancelación de reservas comisionadas | `brokered:read`, `finance:read` | `brokered:cancel` |
| Trabajadores ocasionales | `occasional_workers:read`; historial y pendientes añaden `finance:read`, `properties:read` | `occasional_workers:manage` para fichas, `finance:expenses` o `finance:expense_payments` para sus gastos y pagos (con las lecturas económicas y de propiedades) |
| Vigencia y reparto de contratos | `finance:read`, `payroll:read` | `payroll:contract_validity` |
| TRA | `compliance:read` | `compliance:capture`, `tra:submit`, `tra:reconcile`, según la acción |
| SIRE | `compliance:read` | `compliance:capture`, `sire:export`, `sire:report`, según la acción |

En OAuth, desconecta y vuelve a conectar Booked seleccionando los permisos y
las propiedades necesarias en el consentimiento. En la variante manual,
emite una credencial con ese alcance y actualiza la configuración. Comprueba
`alcance_del_token`: la autorización no sustituye los permisos del anfitrión
en el panel y los permisos de escritura no habilitan una instalación con
escrituras apagadas.

Para cada escritura, prepara según su esquema, muestra el resumen y
consecuencias sin datos personales innecesarios, y espera un sí explícito
antes de usar `firma` y `confirmado: true`. Cada nueva preparación requiere su
propia confirmación. Tras una respuesta perdida, consulta el estado antes de
repetir, y conserva las claves de idempotencia indicadas para gastos y pagos.

## Preguntas de análisis

Estas herramientas de solo lectura contestan preguntas sobre personas, patrones
y resultados sin paginar reservas ni sumar a mano:

| Herramienta | Contesta | Permisos |
| --- | --- | --- |
| `huespedes_recurrentes` | Quiénes repiten y, con `sin_volver_desde`, a quién reactivar | «Nombre del huésped» (`guests:read`) y «Reservas» (`bookings:read`) |
| `ver_huesped` | El historial de una persona | Igual |
| `analisis_de_huespedes` | Cuántos repiten, cuánto facturan y de dónde vienen | Igual |
| `patrones_de_reserva` | Anticipación, duración, grupo y cancelaciones por mes, canal o propiedad | «Reservas» |
| `huecos_de_ocupacion` | Noches sueltas entre ocupaciones, con festivos y puentes | «Disponibilidad» (`availability:read`) |
| `comparar_propiedades` | Ocupación, ADR y RevPAR por propiedad | «Propiedades y canales» (`properties:read`) y «Reservas» |
| `embudo_de_ventas` | Solicitudes → cotizaciones → reservas | «Cotizaciones» (`quotations:read`) |
| `posibles_duplicados` | Contactos de la libreta que podrían ser la misma persona; se fusionan en el panel | «Consultar contactos» (`contacts:read`); documento y notas, además `guests:read` |
| `estado_de_resultados` | Lo que dejó una propiedad o el conjunto, en devengo | «Importes y pagos» (`finance:read`) |
| `flujo_de_caja` | Lo que entró y salió de la parte del anfitrión, por fecha de pago, con los payouts de plataforma el día del check-in; por medio de pago, el real de cada pago o, sin declarar, el previsto | Igual |
| `obligaciones_por_pagar` | Lo que debe el anfitrión: gastos, nómina y comisiones | Igual |
| `ingresos_comprometidos` | Lo ya vendido por mes y el ritmo frente al año pasado | Igual |
| `comparativo_interanual` | Ingresos, ocupación y ADR por año | Igual |
| `proyeccion` | Semana a semana desde hoy: noches vendidas, ocupación, ritmo frente al año pasado y noches libres de alta demanda | Igual |
| `gastos` | Informe de gastos causados y su distribución, consulta paginada de borradores o anulados, detalle por ID con vencimiento, pagos y participantes elegibles | Igual; el nombre de un trabajador de nómina, además «Nómina por trabajador» (`payroll:read`) |
| `gastos_de_nomina` | El costo de nómina por concepto, quién lo asume, propiedad y mes | Igual; por trabajador, además «Nómina por trabajador» (`payroll:read`) |
| `informe_financiero` | El informe del anfitrión o la liquidación de un propietario, con el detalle de cada línea y, si se pide, en Markdown | Igual; la nómina por trabajador, además `payroll:read` |
| `libro_contable` | Los asientos activos por comienzo de reconocimiento, con cursor si hay más páginas | «Importes y pagos» |
| `presupuesto_mensual` | Presupuesto frente al devengo real por categoría, con alcance sobre todo el informe | «Importes y pagos» |
| `liquidacion_del_propietario` | El extracto mensual del propietario que el panel descarga en PDF: cada estancia entera en el mes en que empieza | «Importes y pagos» |
| `gastos_recurrentes` | Plantillas constantes y variables por propiedad o por ID, con estado, reparto, periodicidad y vencimiento | «Importes y pagos» |
| `trabajadores` | Quién trabaja en cada propiedad, su contrato, salario vigente, vacaciones pendientes y descanso semanal; sin documento, EPS, dirección ni teléfono | «Importes y pagos» y «Nómina por trabajador» (`payroll:read`) |
| `descansos_de_contrato` | Por semana del mes, el descanso de un contrato, si lo trabajó y su compensatorio | Igual |
| `horas_extras` | Las horas extras de un trabajador o contrato entre dos fechas, aunque la nómina no se haya calculado, con totales por tipo; los recargos ordinarios van aparte, con lo que vale según el horario un recargo sin minutos | Igual |
| `novedades_de_contrato` | Las licencias, permisos, incapacidades, suspensiones y vacaciones disfrutadas de un contrato que tocan un rango de fechas, y si su período ya está congelado | Igual |
| `periodos_de_nomina` | Los períodos de nómina de un contrato por año o de una propiedad por mes, o el detalle de uno: devengos, deducciones, aportes, reparto por pagador, PILA y qué acciones admite | Igual |
| `prestaciones_de_contrato` | Las vacaciones, primas y cesantías registradas de un contrato, con sus intereses y el saldo de días de vacaciones pendientes | Igual |
| `eventos_locales` | Ferias, festivales y fiestas del destino, con la estancia que el sitio propone | «Calendario» (`calendar:read`) |
| `cumplimiento_tra_sire` | Qué falta reportar a la TRA o al SIRE, en estados y conteos, nunca identidades | «Cumplimiento TRA/SIRE» (`compliance:read`) |

`deudas` añade la antigüedad de lo que le deben y las comisiones cobradas:
abonos menos devoluciones, cada uno en la fecha de su movimiento.
Teléfono, cumpleaños y origen de los huéspedes llegan solo con «Consultar
contactos» (`contacts:read`), y los importes de las herramientas de reservas y
huéspedes, con «Importes y pagos». La nómina viaja en totales y por concepto;
por trabajador, con su nombre, solo con «Nómina por trabajador»
(`payroll:read`), que exige «Importes y pagos» y se concede aparte. Desde
Booked con el [PR #1007](https://github.com/ruizbjaime/booked/pull/1007), ese
permiso solo se ofrece a quien puede ver en el panel los contratos, sus
registros de horas y las finanzas de la propiedad, y desde el [PR #1012](https://github.com/ruizbjaime/booked/pull/1012), también
sus novedades; el rol de anfitrión por defecto ya los tiene todos. Los datos
de las consultas de TRA/SIRE llegan solo como estados, campos pendientes y conteos. `gastos` y `gastos_de_nomina` dicen quién asume cada
costo. Cada gasto de `gastos` trae `tipo` (`general` o
`mano_de_obra_ocasional`) y, en el segundo, `persona`: un
`trabajador_ocasional` o un `trabajador` de la nómina, con `id` y `nombre`,
que llegan en `null` cuando el anfitrión no puede ver a esa persona en Booked
o, si es de nómina, cuando la credencial no tiene «Nómina por trabajador»
([PR #880](https://github.com/ruizbjaime/booked/pull/880));
`informe_financiero` entrega la cascada con su detalle y, con `documento`, el
informe en Markdown para entregar sin recalcular. Primero debe
desplegarse el [PR #583 del servidor](https://github.com/ruizbjaime/booked/pull/583),
y para las tres de costos e informes el [PR #589](https://github.com/ruizbjaime/booked/pull/589);
actualizar el plugin no concede permisos.

## Lectura y escritura

Noventa y cinco herramientas solo leen. `cotizar` y `cotizar_conjunto` calculan un
precio; no apartan fechas. Si la estancia no cumple la estadía mínima, el
asistente lo avisa antes del mensaje y cotiza igual: la excepción se acepta al
guardar la cotización o crear la reserva. Requiere el
[PR #889](https://github.com/ruizbjaime/booked/pull/889) de Booked. `ver_reserva` trae además `detalle` (fechas,
cancelación, edades, pagos, devoluciones, recibos y su conjunto), y con
`finance:read` cada línea del desglose dice su `origen` (tarifa, acordado,
catálogo o manual), si es `editable` y su `ajuste_id`; y
`ver_propiedad`, `descripcion` (tipo, zona, amenidades, habitaciones y baños).

`ver_contactos` consulta la libreta del anfitrión con `contacts:read`: devuelve
nombre, teléfono, email, país y tipo; documento y notas, solo si la credencial
tiene además `guests:read` (si faltan, `campos_omitidos` dice por qué). Ese permiso permite
leer toda su libreta, aunque algunas propiedades queden fuera de la lista
autorizada. Para buscar al responsable de una estancia por propiedad también
requiere `properties:read` y `bookings:read`, y sí respeta esa lista.

- «¿Cuál es el teléfono de María Pérez?» busca con `busqueda`; si hay varias
  coincidencias, pregunta cuál antes de atribuir datos.
- «Dame nombre y teléfono del huésped actual de Cabaña El Roble» identifica la
  propiedad con `listar_propiedades` y consulta `ver_contactos` con
  `propiedad_id`; la fecha predeterminada es hoy.
- «¿Quién es el huésped principal de la reserva de Cabaña El Roble para el
  25 de septiembre de 2026?» usa el mismo filtro y `fecha: "2026-09-25"`.
  La llegada está incluida y la salida excluida; no incluye canceladas ni
  no-show. Devuelve el responsable de la reserva, su estado y si se hospeda,
  no la lista de acompañantes. Una reserva pendiente o confirmada no prueba
  presencia física.

Cada herramienta de escritura tiene su permiso en Booked.

| Herramienta | Permiso | Qué hace |
| --- | --- | --- |
| `crear_cotizacion` | Guardar cotizaciones (`quotations:create`) | Guarda un borrador tras preparar, presentar el resumen y recibir confirmación explícita; no reserva noches ni envía mensajes. |
| `enviar_cotizacion` | Enviar cotizaciones por correo (`quotations:send`) | Programa el correo real de un borrador vigente de venta directa tras preparar y confirmar. |
| `cambiar_estado_de_cotizacion` | Cambiar el estado de cotizaciones (`quotations:transition`) | Marca una cotización como enviada, aceptada o rechazada, o la devuelve a borrador, tras preparar y confirmar; no envía nada al huésped. |
| `editar_cotizacion` | Editar cotizaciones (`quotations:update`) | Corrige un borrador, también las fechas y el reparto de uno de conjunto, tras preparar y confirmar, recalculando el precio como la ficha; no reserva noches. |
| `convertir_cotizacion_en_reserva` | Convertir cotizaciones en reservas (`quotations:convert`) | Convierte una cotización aceptada en una reserva pendiente con su precio tras preparar y confirmar; retiene las noches y no registra pagos. |
| `editar_propiedad` | Editar propiedades (`properties:update`) | Cambia nombre, ciudad, dirección, horarios, capacidad o si acepta mascotas de una propiedad administrada tras preparar, mostrar antes y después y recibir confirmación explícita; no toca precios ni canales. |
| `crear_tarifa_especial`, `editar_tarifa_especial` | Editar propiedades (`properties:update`) | Guardan una tarifa especial de una propiedad tras preparar, mostrar las noches y el cobro y recibir confirmación explícita. |
| `sincronizar_calendarios` | Sincronizar calendarios (`blocks:sync`) | Importa ya los calendarios iCal de las plataformas, solo a petición; puede crear o quitar bloqueos importados y cambiar o cancelar reservas sincronizadas. El resultado se consulta con `estado_de_sincronizacion`. |
| `crear_bloqueo` | Crear bloqueos | Bloquea noches de una propiedad administrada. |
| `editar_bloqueo` | Editar bloqueos (`blocks:update`) | Cambia las fechas o las notas de un bloqueo manual tras preparar sin firma, mostrar cómo quedará y recibir confirmación explícita; si las fechas se cruzan con otra ocupación no cambia nada; nunca uno importado. |
| `eliminar_bloqueo` | Eliminar bloqueos | Borra un bloqueo manual tras preparar sin firma, explicar las consecuencias y recibir confirmación explícita; nunca uno importado. |
| `crear_reserva_manual` | Crear reservas manuales | Crea una reserva pendiente por Directo o el canal del sitio público, sin registrar pagos. |
| `crear_reserva_comisionada` | Crear reservas comisionadas (`brokered:create`) | Crea una reserva pendiente o confirmada en una propiedad comisionada tras preparar y confirmar huésped, estancia, importes y comisión; no registra pagos ni cobros de comisión. |
| `cancelar_reserva_comisionada` | Cancelar reservas comisionadas (`brokered:cancel`) | Cancela una reserva comisionada tras preparar y confirmar el antes y el después de su comisión; conserva el historial, no devuelve dinero, no anula cobros registrados ni envía nada. |
| `cancelar_reserva` | Cancelar reservas | Cancela una reserva directa o del sitio público, conservando su historial. |
| `eliminar_reserva` | Eliminar reservas | Archiva una reserva ya cancelada y sin retención. |
| `registrar_retencion_o_devolucion` | Retener o devolver pagos de cancelaciones (`bookings:settle_cancellation`) | Registra, tras preparar y confirmar, si el anfitrión retiene o devuelve lo cobrado de una reserva cancelada o no presentada, o el neto que liquidó el canal; en un conjunto cancelado, retiene todo lo retenible de sus cabañas; no transfiere dinero. |
| `convertir_bloqueo_en_reserva` | Convertir bloqueos en reservas | Convierte en reserva un bloqueo importado de Airbnb, Booking.com o VRBO. |
| `editar_reserva` | Editar reservas (`bookings:update`) | Cambia fechas, ocupación, mascotas, método de pago o responsable de una reserva no importada de Directo o del sitio público, o las notas de una de cualquier canal, tras preparar y confirmar; re-precia con la configuración de hoy o, si los precios cambiaron y no se mueven las fechas, según elija el anfitrión entre recalcular y mantener. Corrige también la comisión e IVA de una reserva individual (requiere `finance:read`), incluso histórica o importada, sin cambiar el precio del huésped. Extiende una reserva individual con precio acordado y guarda, junto a un cambio de estancia, cargos y descuentos manuales en una sola operación (requiere `finance:read`). |
| `gestionar_ajustes_de_reserva` | Editar reservas (`bookings:update`) | Crea, edita o elimina hasta diez cargos o descuentos manuales, fijos o porcentuales, de una reserva individual de cualquier canal tras preparar y confirmar, todo o nada; no registra pagos ni avisa al huésped. |
| `marcar_cambio_revisado` | Editar reservas (`bookings:update`) | Cierra un aviso de `cambios_por_revisar` tras confirmación explícita; no aplica ni deshace el cambio. |
| `cambiar_estado_de_reserva` | Cambiar el estado de reservas (`bookings:transition`) | Confirma, devuelve a pendiente, marca no-show, reconfirma, reactiva o reabre una reserva de cualquier canal tras preparar y confirmar; no cancela ni hace check-in o salida. |
| `registrar_pago_de_reserva` | Registrar pagos (`bookings:register_payment`) | Registra un pago ya recibido en una reserva de cualquier canal con compromiso de pago en Booked, con su medio real si el anfitrión lo conoce, tras preparar y confirmar; no mueve dinero. |
| `cambiar_plazos_de_pago` | Registrar pagos (`bookings:register_payment`); en un conjunto, además Reservas de conjunto (`groups:manage`) | Mueve las fechas límite de pago de una reserva o un conjunto tras preparar y confirmar, dejando la anterior en el historial; no registra pagos ni avisa al huésped. |
| `agregar_acompanantes_a_reserva` | Agregar acompañantes (`guests:write`) | Agrega acompañantes con su documento a una reserva, todos o ninguno, tras preparar y confirmar; los crea en la libreta y los precarga en la autogestión, sin avisar al huésped ni cambiar el precio. |
| `generar_enlace_de_autogestion` | Enlace de autogestión (`guests:self_service_link`) | Obtiene, emite o pone al día, tras preparar y confirmar, el enlace público de autogestión (TRA, SIRE o seguro hotelero) de una reserva o de un conjunto; devuelve el URL solo al anfitrión, sin avisar al huésped ni transmitir reportes. |
| `anular_pago` | Anular pagos (`bookings:void_payment`) | Anula, con motivo y tras preparar y confirmar, un pago o una devolución registrados por error y su recibo; no mueve dinero. |
| `corregir_medio_de_pago` | Registrar pagos (`bookings:register_payment`); en un conjunto, además Reservas de conjunto (`groups:manage`) | Corrige, con motivo y auditoría y tras preparar y confirmar, el medio real, el procesador y la referencia de un pago de reserva o de conjunto; no cambia monto, fecha ni medio previsto y reemite el recibo solo si cambia lo impreso. |
| `crear_reserva_de_conjunto` | Reservas de conjunto (`groups:manage`) | Crea una reserva pendiente por cabaña de un conjunto, todas o ninguna, tras preparar y confirmar; no registra pagos. |
| `editar_conjunto` | Reservas de conjunto (`groups:manage`) | Mueve las fechas o cambia la ocupación de todas las cabañas de una estancia de conjunto a la vez, re-preciando cada una —o manteniendo el precio de las que el anfitrión elija mantener—, tras preparar y confirmar; no mueve fechas con una cabaña en estancia o terminada. |
| `cambiar_estado_de_conjunto` | Reservas de conjunto (`groups:manage`) | Cambia el estado de todas las cabañas de un conjunto a la vez, cancelar incluido, todo o nada, tras preparar y confirmar. |
| `registrar_pago_de_conjunto` | Reservas de conjunto (`groups:manage`) | Registra un pago ya recibido por todo el conjunto, repartido entre sus cabañas, tras preparar y confirmar; no mueve dinero. |
| `agregar_cabana_a_conjunto` | Reservas de conjunto (`groups:manage`) | Crea, tras preparar y confirmar, la reserva de una cabaña nueva dentro de un conjunto ya reservado, con el precio de hoy y su parte del anticipo, y aplica a todas las cabañas las fechas límite nuevas que dio el anfitrión; no avisa al huésped ni registra pagos. |
| `convertir_solicitud_en_cotizacion` | Gestionar solicitudes (`inquiries:manage`) | Convierte una solicitud pendiente del sitio en una cotización borrador con el precio que eligió el anfitrión tras preparar y confirmar; no retiene noches ni envía nada. |
| `convertir_solicitud_en_reserva` | Gestionar solicitudes (`inquiries:manage`), Cambiar el estado de cotizaciones (`quotations:transition`) y Convertir cotizaciones en reservas (`quotations:convert`) | Convierte una solicitud pendiente de una propiedad o de un conjunto directo en reserva pendiente, una por cabaña en un conjunto, tras preparar y confirmar: crea la cotización, la acepta y la convierte, todo o nada; retiene las noches y no envía nada. |
| `descartar_solicitud` | Gestionar solicitudes (`inquiries:manage`) | Descarta una solicitud pendiente tras preparar sin firma y recibir confirmación explícita; es definitivo y borra después los datos de quien la envió. |
| `marcar_dia_de_descanso` | Registrar descansos (`payroll:rest_days`) | Marca el descanso obligatorio de una semana en un contrato de descanso variable tras preparar y confirmar; si lo trabajó, deja un compensatorio pendiente. |
| `conceder_compensatorio` | Registrar descansos (`payroll:rest_days`) | Concede el día libre que paga un descanso obligatorio trabajado tras preparar y confirmar; fuera del plazo legal, solo si el anfitrión acepta concederlo tarde. No avisa al trabajador. |
| `registrar_hora_extra` | Registrar horas extras (`payroll:overtime`) | Añade horas extras (diurnas, nocturnas o en descanso obligatorio o festivo) a un contrato tras preparar y confirmar; no reemplaza registros ni toca períodos calculados o pagados, y lo que supere el tope legal se registra solo si el anfitrión acepta ese aviso aparte (`acepta_tope_excedido`). |
| `registrar_recargo` | Operaciones de nómina (`payroll:operations`) | Añade un recargo nocturno, dominical o festivo dentro de la jornada tras preparar y confirmar; sin minutos vale el horario de ese día y nunca es hora extra, y dice si abre un compensatorio. |
| `corregir_registro_de_trabajo` | Operaciones de nómina (`payroll:operations`); reemplazar por una hora extra, además Registrar horas extras (`payroll:overtime`) | Elimina o reemplaza, todo o nada, un registro de horas extras o recargos tras preparar y confirmar, mostrando qué pasa con el compensatorio de cada fecha. |
| `registrar_novedad`, `eliminar_novedad` | Operaciones de nómina (`payroll:operations`) | Registran o eliminan una licencia, permiso, suspensión, incapacidad común o vacaciones disfrutadas tras preparar y confirmar; no mueven el saldo de vacaciones. |
| `aplazar_compensatorio` | Operaciones de nómina (`payroll:operations`) | Aplaza el compensatorio de un descanso trabajado por un trabajo que no admite suspensión, o levanta ese aplazamiento recalculando el plazo, tras preparar y confirmar. |
| `revocar_compensatorio` | Operaciones de nómina (`payroll:operations`) | Revoca un día libre concedido por error y devuelve el compensatorio a pendiente con su plazo original, tras preparar y confirmar. |
| `eliminar_dia_de_descanso` | Operaciones de nómina (`payroll:operations`) | Elimina el descanso registrado de una semana tras preparar y confirmar; si se trabajó, solo con la aceptación aparte de perder su compensatorio. |
| `gestionar_gasto` | `finance:expenses` | Prepara y confirma el alta manual o desde plantilla, la edición, la causación, la eliminación de un borrador o la anulación con motivo. |
| `gestionar_pago_de_gasto` | `finance:expense_payments` | Registra un pago parcial o total ya efectuado o anula un pago individual con motivo. |
| `gestionar_plantilla_de_gasto` | `finance:expense_templates` | Crea, edita, activa, desactiva o elimina plantillas con sus repartos y periodicidad. |
| `crear_periodo_de_nomina` | Períodos y prestaciones de nómina (`payroll:periods`) | Crea en borrador el período de un mes de un contrato, o recupera uno eliminado, tras preparar y confirmar. |
| `gestionar_periodo_de_nomina` | Períodos y prestaciones de nómina (`payroll:periods`) | Calcula, recalcula, anula, reabre o elimina un período tras preparar y confirmar, con los asientos del libro que crea o retira; nunca toca uno pagado. |
| `registrar_pago_de_nomina` | Períodos y prestaciones de nómina (`payroll:periods`) | Registra el pago ya hecho de una nómina o de su PILA, o corrige su fecha, tras preparar y confirmar; el pago de la nómina no se deshace y Booked nunca ordena transferencias. |
| `causar_vacaciones`, `gestionar_vacaciones` | Períodos y prestaciones de nómina (`payroll:periods`) | Registran la causación de vacaciones y luego los días disfrutados o compensados, o revierten un registro, tras preparar y confirmar; una operación repetida se reconoce como ya registrada. |
| `calcular_prima`, `gestionar_prima` | Períodos y prestaciones de nómina (`payroll:periods`) | Causan la prima de un semestre y luego la recalculan o registran o revierten su pago ya hecho, tras preparar y confirmar. |
| `calcular_cesantias`, `gestionar_cesantias` | Períodos y prestaciones de nómina (`payroll:periods`) | Causan las cesantías de un año con sus intereses y luego registran o revierten su consignación o pago ya hechos, tras preparar y confirmar. |
| `crear_contacto` | Crear contactos (`contacts:create`) | Crea un contacto con nombre y teléfono internacional proporcionados por el anfitrión; no crea una reserva. |
| `eliminar_contacto` | Eliminar contactos (`contacts:delete`) y Consultar contactos (`contacts:read`) | Prepara y, tras confirmación explícita, elimina un contacto que puede borrarse. |

Los bloqueos manuales y los contactos se crean con una petición explícita del
anfitrión y todos los datos necesarios. Ante datos incompletos o ambigüedad,
el agente pregunta antes de actuar. Crear contactos requiere `contacts:create`,
sin permisos de lectura acompañantes. Si se pierde la respuesta, no repitas la
creación a ciegas: puede duplicarla; consulta `ver_contactos` si dispones de
`contacts:read`.

**Toda eliminación exige una confirmación explícita posterior al resumen de
lo que se eliminará y sus consecuencias. La petición inicial no cuenta como
confirmación.** Para `eliminar_bloqueo`, el agente identifica el bloqueo manual,
llama primero sin firma para recibir el resumen —propiedad, fechas y
consecuencias— y la firma, espera el sí y repite con los mismos ids, la firma
y `confirmado: true`. Borrar el bloqueo no garantiza disponibilidad: pueden
existir otras reservas o bloqueos. `editar_bloqueo` sigue el mismo patrón:
primero sin firma para ver cómo queda, y tras el sí, con la firma y
`confirmado: true`.

`eliminar_contacto` usa la misma herramienta en dos etapas: primero solo
`contacto_id`, obtenido de `ver_contactos`, para recibir el resumen y la firma
sin borrar nada; después de mostrarlo y recibir el sí explícito, repite con el
mismo `contacto_id`, `firma` y `confirmado: true`. La firma está vinculada a la
credencial, caduca a los treinta minutos y no puede volver a usarse tras un
borrado exitoso. El servidor comprueba que los datos sigan iguales y rehúsa si
hay reservas sin archivar, cotizaciones, una cuenta de usuario o un comisionista
vinculados. Las reservas archivadas conservan su historial y pierden únicamente
la referencia al contacto eliminado. No se deben eliminar vínculos para forzar
el borrado. Si el resumen cambia o la firma caduca, vuelve a preparar y a pedir
confirmación.

Las reservas se preparan antes con una herramienta que no escribe
(`preparar_reserva_manual`, `preparar_reserva_comisionada`,
`preparar_cancelacion_de_reserva_comisionada`, `preparar_gestion_de_reserva`,
`preparar_retencion_o_devolucion`, `preparar_conversion_de_bloqueo`,
`preparar_conversion_de_cotizacion`, `preparar_edicion_de_reserva`,
`preparar_cambio_de_estado_de_reserva`, `preparar_pago_de_reserva`,
`preparar_anulacion_de_pago`, `preparar_correccion_de_medio_de_pago`,
`preparar_reserva_de_conjunto`,
`preparar_edicion_de_conjunto`, `preparar_cambio_de_estado_de_conjunto`,
`preparar_pago_de_conjunto`, `preparar_adicion_de_cabana_a_conjunto`,
`preparar_conversion_de_solicitud`, `preparar_cambio_de_plazos_de_pago`, `preparar_acompanantes_de_reserva`,
`preparar_enlace_de_autogestion`, `preparar_gestion_de_ajustes_de_reserva`): devuelve un resumen y una firma de un solo
uso, válida hasta treinta minutos, y el agente solo ejecuta tras leer el resumen
y recibir el sí explícito del anfitrión. Cancelar y archivar una reserva son
acciones separadas, cada una con su propia preparación y confirmación.
Ninguna escritura mueve dinero: crear no registra pagos, cancelar o archivar
no reembolsa, y registrar o anular un pago, corregir su medio, o una retención
o devolución, solo anota lo que hizo el anfitrión. `editar_bloqueo`, `eliminar_bloqueo`,
`descartar_solicitud` y todas las escrituras de nómina, de
`marcar_dia_de_descanso` a `gestionar_cesantias`, se preparan con la misma
herramienta: la primera llamada, sin firma, devuelve el resumen y la firma, y
la segunda la usa con `confirmado: true`. `marcar_cambio_revisado` no lleva
firma, pero sí la confirmación explícita con `confirmado: true`.

La credencial es el interruptor, y los permisos de escritura solo se ofrecen
cuando la instalación tiene `INTEGRATION_WRITES_ENABLED=true`. Además del
permiso de escritura de cada herramienta, se exigen estas lecturas acompañantes:

| Herramienta | Lecturas acompañantes |
| --- | --- |
| `crear_cotizacion` | «Cotizaciones» (`quotations:read`); propias/administradas requieren `properties:read` y `pricing:read`; comisionadas requieren `brokered:read` y `finance:read`. Elegir un contacto o comisionista requiere `contacts:read`; crear un contacto nuevo requiere además la escritura `contacts:create`. |
| `enviar_cotizacion` | «Cotizaciones» (`quotations:read`) y «Consultar contactos» (`contacts:read`). |
| `cambiar_estado_de_cotizacion` | «Cotizaciones» (`quotations:read`); comisionadas requieren `brokered:read` y `finance:read`. |
| `editar_cotizacion` | «Cotizaciones» (`quotations:read`); administradas y conjuntos requieren `pricing:read`; comisionadas, `brokered:read` y `finance:read`. |
| `convertir_cotizacion_en_reserva` | «Cotizaciones» (`quotations:read`); una cotización antigua sin precio guardado requiere `pricing:read`; comisionadas, `brokered:read` y `finance:read`. |
| `editar_propiedad` | «Propiedades y canales» (`properties:read`). |
| `crear_tarifa_especial`, `editar_tarifa_especial` | «Propiedades y canales» (`properties:read`) y «Cotizar estancias» (`pricing:read`). |
| `sincronizar_calendarios` | «Propiedades» (`properties:read`). |
| `crear_bloqueo` | «Propiedades» (`properties:read`). |
| `editar_bloqueo`, `eliminar_bloqueo` | «Propiedades» (`properties:read`) y «Bloqueos» (`blocks:read`). |
| `crear_reserva_manual` | «Propiedades» (`properties:read`) y «Cotizar estancias» (`pricing:read`). |
| `crear_reserva_comisionada` | «Reservas comisionadas» (`brokered:read`), «Importes y pagos» (`finance:read`) y «Consultar contactos» (`contacts:read`). |
| `cancelar_reserva_comisionada` | «Reservas comisionadas» (`brokered:read`) e «Importes y pagos» (`finance:read`). |
| `cancelar_reserva`, `eliminar_reserva` | «Propiedades» (`properties:read`) y «Reservas» (`bookings:read`). |
| `registrar_retencion_o_devolucion` | «Propiedades» (`properties:read`), «Reservas» (`bookings:read`) e «Importes y pagos» (`finance:read`); en un conjunto, además «Reservas de conjunto» (`groups:manage`). |
| `convertir_bloqueo_en_reserva` | «Bloqueos» (`blocks:read`) y «Cotizar estancias» (`pricing:read`). |
| `editar_reserva`, `marcar_cambio_revisado`, `cambiar_estado_de_reserva` | «Propiedades» (`properties:read`) y «Reservas» (`bookings:read`); para corregir comisión, extender con precio acordado o enviar `ajustes` con `editar_reserva`, también «Importes y pagos» (`finance:read`). |
| `gestionar_ajustes_de_reserva` | «Propiedades» (`properties:read`), «Reservas» (`bookings:read`) e «Importes y pagos» (`finance:read`). |
| `registrar_pago_de_reserva`, `anular_pago`, `cambiar_plazos_de_pago`, `corregir_medio_de_pago` | «Propiedades» (`properties:read`), «Reservas» (`bookings:read`) e «Importes y pagos» (`finance:read`). |
| `agregar_acompanantes_a_reserva`, `generar_enlace_de_autogestion` | «Propiedades» (`properties:read`) y «Reservas» (`bookings:read`). |
| `crear_reserva_de_conjunto`, `editar_conjunto`, `cambiar_estado_de_conjunto` | «Propiedades» (`properties:read`), «Reservas» (`bookings:read`) y «Cotizar estancias» (`pricing:read`). |
| `registrar_pago_de_conjunto` | Las tres anteriores e «Importes y pagos» (`finance:read`). |
| `convertir_solicitud_en_cotizacion`, `descartar_solicitud` | «Solicitudes del sitio» (`inquiries:read`) y «Cotizaciones» (`quotations:read`). |
| `crear_contacto` | Ninguna. |
| `eliminar_contacto` | «Consultar contactos» (`contacts:read`). |
| Las tres escrituras de gastos | «Propiedades» (`properties:read`) e «Importes y pagos» (`finance:read`). |
| Todas las de nómina, de `marcar_dia_de_descanso` a `gestionar_cesantias` | «Importes y pagos» (`finance:read`) y «Nómina por trabajador» (`payroll:read`). |

Tras desplegar la versión del servidor que incluye gastos, abre una conexión OAuth nueva o desconecta y vuelve a conectar la existente. Selecciona las propiedades autorizadas, las dos lecturas de la tabla y cada permiso de gastos que necesites. Booked ofrece cada permiso de escritura a los anfitriones que tienen los permisos del panel para todas las acciones de esa familia. Para el plugin con token manual, emite un token con esa selección y actualiza la credencial del conector. Comprueba los permisos preparando una operación y revisando el resumen antes de confirmar cualquier cambio.

Si Booked responde que la escritura por integraciones está apagada en la
instalación, el administrador debe revisar esa habilitación. Emitir otro token
o reconectar OAuth no resuelve ese caso; conserva el acceso de lectura.

- **Token manual (`booked`).** Con uno de solo lectura, el plugin no puede
  escribir. Para escribir desde aquí, emite **un token aparte** —no amplíes
  uno que ya use otro agente— con las lecturas y los permisos de escritura
  que quieras dar. Para usar los nuevos permisos de contactos, emite un token
  con los permisos necesarios y sus lecturas acompañantes; los tokens existentes
  no se amplían al actualizar el plugin.
- **OAuth (`booked-oauth`, `booked-chatgpt`).** Los permisos quedan fijados al
  autorizar. Una conexión anterior sigue con los permisos que tenía:
  desconecta y vuelve a conectar, y selecciona «Consultar contactos» en lectura y
  las acciones que necesites en el bloque de escritura de la pantalla de
  consentimiento, que nunca viene premarcado. Actualizar el plugin no añade
  permisos a la autorización. La autorización anterior de ese cliente se
  revoca sola.

## Licencia

[MIT](LICENSE).
