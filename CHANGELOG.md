# Cambios

Cada versión publicada actualiza los manifiestos de los tres paquetes y las
entradas del marketplace de Claude, y lleva un tag `vX.Y.Z`.

## 0.52.0 — 2026-12-09

- `enviar_tra` acepta `confirmar_llegada: true` en una reserva individual sin llegada confirmada: la llegada y el envío TRA se firman juntos (`efecto` `confirmar_llegada_y_encolar_envio_tra` o `confirmar_llegada_sin_envio_tra`). Booked nunca infiere la llegada, rechaza los conjuntos y, con una TRA incierta o en curso, registra solo la llegada sin reenviar. El resultado trae `estado`, `llegada_confirmada`, `llegada_registrada`, `bloqueos_envio`, `mensaje` y `sire_pendiente`; el SIRE nunca se declara automáticamente.
- Explica la evidencia TRA sin marca local de llegada (`evidencia_llegada: tra_aceptado_sin_marca_local`, `aceptado_sin_llegada_local`, `evidencia_llegada_canales`): no se reenvía y la llegada se regulariza desde el panel solo cuando la evidencia lo admite.
- `cumplimiento_tra_sire`: cero divergencias no prueba cumplimiento; documenta `verificacion`, `no_verificable_aqui`, `como_verificar`, `reservas_con_cobertura_insuficiente_ids` (con `_truncado`), `cobertura_individual` y `fechas_vencidas`.
- `detalle_tra_sire`: documenta `tra.cobertura_individual` con sus motivos, las incidencias de revisión documental (nunca un reenvío), la diferencia histórica del contador de acompañantes en `tra.notas` (no se supone que el MinCIT lo actualice) y la evidencia histórica en solo lectura con la TRA desactivada.
- Documenta el bloqueo `principal_without_remote_id` (los acompañantes se registran en el portal del MinCIT y Booked aún no deja constancia de ese registro) y el rechazo de `conciliar_tra` ante un intento de un registro que ya no existe, que se verifica en el portal del MinCIT.
- Requiere los PRs de Booked de cumplimiento TRA/SIRE #1063, #1064 y #1062 desplegados; no añade herramientas ni permisos de la credencial (`confirmar_llegada` usa «Cambiar el estado de reservas», ya existente).

## 0.51.0 — 2026-12-08

- Documenta los payouts de canal, lo que la plataforma le transfiere al anfitrión. Se anuncia el payout con sus reservas (`announce_payout`), se registran sus abonos bancarios en COP (`record_payout_credit`, con `accept_excess` solo si el anfitrión acepta un excedente), se anulan abonos o anuncios con notas (`void_payout_credit`, `void_payout`) y se revisa su diferencia (`review_payout_difference`).
- Explica la lectura `comisiones_de_canal` con `vista=payouts` (estados `pending_receipt`, `partial`, `credited`, `over_credited`, `voided`; lo pendiente por recibir; diferencias; `fuera_de_alcance`) y la moneda de origen informativa con su tasa implícita.
- `flujo_de_caja`: una reserva cubierta por un abono entra en la fecha y por el importe del abono, lo no acreditado queda «por recibir» y un abono recibido sigue en caja aunque la reserva se cancele después.
- El recibo de un payout exige en el token las propiedades que tenía al confirmarse y las actuales.
- Requiere el [PR #1060 de Booked](https://github.com/ruizbjaime/booked/pull/1060) desplegado; no añade herramientas ni permisos de la credencial.

## 0.50.0 — 2026-12-07

- Documenta la conciliación por reserva (`reconcile_booking`): las cifras verificadas del canal quedan junto a la reserva, que no cambia, y se leen en `ver_reserva` → `detalle.conciliacion_canal`.
- Documenta los anexos y la revisión de diferencias de un documento emitido (`annotate_document`, `review_difference`), la clasificación `difference_class` y el lote de hasta 50 operaciones independientes con una sola confirmación (`reconcile_batch`).
- Explica la previsión de estancias sin condiciones congeladas, `condiciones_congeladas` en el recibo y la corrección de fecha, referencia e importe de una remesa histórica con `correct_payment`.
- `buscar_reservas` filtra por salida (`sale_desde`/`sale_hasta`) y por canal (`canal_id`); el límite de solicitudes dice en cuántos segundos reintentar.
- Las ventas del sitio público se nombran sin referirse a un anfitrión concreto.
- Requiere el [PR #1055 de Booked](https://github.com/ruizbjaime/booked/pull/1055) desplegado; no añade herramientas ni permisos.

## 0.49.0 — 2026-12-07

- Incorpora la consulta de comisiones de canales y la confirmación de documentos, pagos y conciliaciones en Booked.
- Documenta la adopción por propiedad y período, la conciliación con extractos, los pagos parciales o agrupados y la recuperación de confirmaciones. Distingue la fecha de transferencia de la de aplicación y el desembolso histórico ya contabilizado.

## 0.48.0 — 2026-12-06

- Actualiza la emisión del enlace de autogestión con plazas libres, su recuperación con fichas congeladas y la interpretación de `fuera_de_estadia` en el detalle TRA. Estos cambios requieren el [PR #1050 de Booked](https://github.com/ruizbjaime/booked/pull/1050) desplegado.

- Documenta fechas de estancia por persona en TRA/SIRE, su herencia en extremos null (omitir un campo al editar conserva su valor), y cómo modificarlas o restablecerlas con confirmación firmada.
- Documenta las fechas efectivas de obligaciones SIRE sin ficha desde el TRA correlacionado local y la nulabilidad de `fecha_prevista` y `fecha_desactualizada` cuando no es posible resolver o comparar; nunca las trata como evidencia de conformidad.
- Explica las obligaciones sin fecha resoluble y las divergencias de fechas reportadas fuera de los límites actuales sin inferir fechas personales.
- Distingue las fechas efectivas por ficha de las fechas de reserva y de la evidencia histórica, incluidas entradas tardías, salidas parciales y conjuntos.

## 0.47.0 — 2026-12-06

- La guía explica los vencimientos diarios y mensuales de TRA/SIRE y cómo interpretar diferencias cuando solo se puede verificar parte de un reporte.
- La preparación del envío TRA muestra el importe en COP y advierte al anfitrión si la tarifa de la plataforma sigue pendiente de confirmación.

## 0.46.0 — 2026-12-05

- La guía de SIRE detalla entradas y salidas por huésped, archivos mixtos, declaraciones por portal y revocación por identificador de reporte.
- El asistente muestra los movimientos previstos y pendientes antes de confirmar una descarga y distingue las marcas históricas sin desglose.

## 0.45.0 — 2026-12-05

- Documenta la captura de nacionalidad y documento y la gestión de estancias con PPT o salvoconducto sin literal TRA.
- Explica cómo declarar el reporte manual de un huésped mediante `conciliar_tra`, conservar el historial y consultar qué fichas quedan pendientes.

## 0.44.0 — 2026-12-05

- Documenta la confirmación de llegada por reserva y conjunto, el posible envío automático TRA y la recuperación de una respuesta perdida.
- Incorpora los campos de llegada, los motivos de bloqueo por modo y la conciliación de resultados TRA históricos en las guías de los tres paquetes.

## 0.43.0 — 2026-12-04

- Documenta las herramientas nuevas `preparar_enlace_de_autogestion` (lectura)
  y `generar_enlace_de_autogestion` (escritura con firma de un solo uso de
  30 minutos y `confirmado: true` tras el sí explícito). Permiten obtener,
  emitir o poner al día el enlace público por el que el huésped ve y completa
  sus datos de registro (TRA, SIRE o seguro hotelero) de una reserva pendiente,
  confirmada o en curso —de cualquier canal, iCal incluido— o de un conjunto
  (sirve el `reserva_id` de cualquiera de sus cabañas, siempre que todas estén
  en alcance).
- La preparación recibe solo `reserva_id`, es de solo lectura y nunca devuelve
  el URL ni datos personales: muestra `reserva`, `alojamiento`, `conjunto`, el
  estado del `enlace` (`ninguno`, `vigente`, `vencido` o `revocado`),
  `vence_el` (`null` cuando no existe o está revocado), `usado`, el `efecto`,
  `impedimentos`, `avisos` y `consecuencias`. Estado y efecto son
  independientes: un enlace `vigente` puede prever `renovar` cuando ya no cubre
  la estancia (por ejemplo, si se movió la llegada por iCal) o cuando el
  conjunto necesita ponerse al día, y `avisos` explica el motivo antes de pedir
  el sí. Los efectos son `recuperar` (enlace vigente, al día y que abre el
  formulario: sin cambios), `emitir` (crea uno nuevo), `renovar` (conserva el
  mismo URL y lo pone al día —vigencia hasta la estancia y, en conjunto, la
  cabaña de cumplimiento—, esté vencido o vigente pero desactualizado) y
  `reemitir` (estaba revocado: crea un URL nuevo, el anterior queda inutilizado
  y los correos automáticos previos a la llegada pueden incluir el nuevo; como
  deshace una revocación del anfitrión, la skill pide leérselo explícitamente
  antes del sí). En un conjunto, si la cabaña de cumplimiento está cancelada o
  cerrada, la preparación informa el impedimento sin firmar y el anfitrión debe
  revisar la asignación en Booked.
- El URL se entrega solo al anfitrión para que él decida cómo compartirlo: el
  asistente nunca lo envía por correo, WhatsApp ni otro canal, ni lo publica.
  Booked no avisa al huésped en esta operación, no completa formularios, no
  transmite TRA/SIRE ni toca precios ni ocupación. Si entre preparar y confirmar
  cambia la estancia, entra o sale una cabaña del conjunto o el anfitrión revoca
  de nuevo el enlace (aunque el efecto siga siendo `reemitir`), la confirmación
  responde que cambió y se prepara de nuevo; tras cualquier escritura o ante una
  respuesta perdida, volver a preparar converge a `recuperar`. Rotar un enlace
  vigente o revocar uno sigue siendo solo desde el panel de Booked.
- Permiso nuevo «Enlace de autogestión» (`guests:self_service_link`), con
  «Propiedades» (`properties:read`), «Reservas» (`bookings:read`) y escrituras
  habilitadas; sin él, la preparación devuelve el resumen con un aviso y sin
  firma. Documentado en la skill, en las guías de permisos y en el README.
- Inventario de 172 herramientas (95 de lectura y 77 de escritura). Requiere el
  backend del [PR #1041 de Booked](https://github.com/ruizbjaime/booked/pull/1041),
  desplegado. **Esta versión exige reconectar o emitir un token nuevo:** las
  autorizaciones OAuth y los tokens existentes no traen el permiso nuevo; en
  OAuth, desconecta y vuelve a conectar marcando «Enlace de autogestión» con
  «Propiedades» y «Reservas», y con token manual emite uno nuevo con esa
  selección. Manifiestos y marketplace en 0.43.0.

## 0.42.0 — 2026-12-04

- El cobro de la comisión de una reserva comisionada pasa a ser un historial de
  movimientos. `preparar_gestion_de_comision_comisionada` y
  `gestionar_comision_comisionada` admiten `registrar` (abona el saldo: lo
  acordado menos lo cobrado neto, también en una cancelada o no presentada),
  `abonar` (abono parcial, con `monto_centavos`), `devolver` (devolución al
  propietario, con `monto_centavos`) y `anular` (invalida un movimiento
  erróneo; exige `motivo` y `movimiento_id`, que solo se omite si hay un único
  movimiento vigente). **`corregir` desaparece:** para cambiar la fecha o el
  importe de un movimiento se anula con motivo y se registra de nuevo.
- El resumen trae `operacion_id`, el `movimiento`, los movimientos vigentes
  (`movimientos`, hasta veinte, con `movimientos_truncados`) y
  `recuperacion`. Si se pierde la respuesta de un registro, abono o devolución,
  preparar de nuevo con el mismo `operacion_id` y los mismos datos recupera el
  movimiento sin duplicarlo; una `nota` omitida conserva la guardada.
- Las filas de comisión traen `abonado`, `devuelto` e `ingreso`. Un abono
  parcial deja la comisión pendiente con saldo. `comisiones_de_reservas_comisionadas`
  filtra los cobrados por la fecha del último abono, suma el neto de cada
  reserva y, filtrada por `reserva_comisionada_id`, devuelve sus últimos veinte
  movimientos, anulados incluidos con su motivo. `deudas.comisionadas_cobradas`
  cuenta abonos menos devoluciones en la fecha de cada movimiento, con
  `abonado` y `devuelto`.
- La comisión que se conserva de una reserva cancelada o no presentada cuenta
  como ingreso en `ingresos_del_ano` desde la cancelación (o la llegada) o desde
  el abono, si es posterior; una devolución posterior resta en su fecha.
  Cancelar una comisionada cobrada ya no le quita el ingreso: lo cobrado se
  conserva como ingreso retenido. Una reserva con movimientos vigentes no se
  puede eliminar ni cambiar de propietario o de propiedad. No se mueve dinero,
  no se generan recibos ni se envían mensajes.
- Actualizados la skill, las guías de permisos y el README. Sin herramientas
  ni permisos nuevos: el inventario sigue en 170 herramientas (94 de lectura y
  76 de escritura). Requiere el backend del
  [PR #1040 de Booked](https://github.com/ruizbjaime/booked/pull/1040), desplegado.
  **No hace falta reconectar:** «Gestionar cobros de comisiones»
  (`brokered:commission_payments`) es el mismo permiso, solo cambia su
  descripción. Manifiestos y marketplace en 0.42.0.

## 0.41.0 — 2026-12-04

- Documenta las herramientas nuevas `preparar_cancelacion_de_reserva_comisionada`
  (lectura) y `cancelar_reserva_comisionada` (escritura). La preparación recibe
  `reserva_comisionada_id` y no cambia nada: muestra el antes y el después de
  la reserva y de su comisión (acordada, exigible y cobrada, con su fecha de
  cobro y si cuenta como ingreso), si la reserva pasará al propietario actual,
  las consecuencias y los impedimentos, con una firma de un solo uso que
  caduca en 30 minutos. La cancelación recibe solo `firma` y
  `confirmado: true` tras el sí explícito del anfitrión y devuelve el estado
  final y la comisión exigible.
- Cancelar conserva el historial, no borra cobros, no devuelve dinero y no
  envía nada. Sin cobro registrado, la comisión exigible queda en cero, sale
  de las cuentas por cobrar, deja de contar como ingreso de la estancia si
  contaba, y se conserva el importe acordado; una comisión cobrada sigue cobrada y se revierte aparte con
  `preparar_gestion_de_comision_comisionada`. No se cancela una reserva ya
  cancelada, completada o marcada como no presentado, ni una estancia
  confirmada o en curso cuya hora de salida ya pasó (Booked la completa). Si
  algo cambió entre preparar y confirmar, Booked rehúsa y hay que preparar de
  nuevo. Las reservas comisionadas y las administradas se numeran por
  separado: `cancelar_reserva` sigue siendo solo para administradas.
- Permiso nuevo «Cancelar reservas comisionadas» (`brokered:cancel`), con las
  lecturas «Reservas comisionadas» (`brokered:read`) e «Importes y pagos»
  (`finance:read`). Sin él, la preparación devuelve el resumen con un aviso y
  sin firma. Documentado en la skill, en las guías de permisos y en el README.
- Inventario de 170 herramientas (94 de lectura y 76 de escritura). Requiere
  el backend del [PR #1036 de Booked](https://github.com/ruizbjaime/booked/pull/1036), desplegado.
  **Esta versión sí exige reconectar:** una autorización OAuth o un token
  existentes no traen el permiso nuevo. En OAuth, desconecta y vuelve a
  conectar Booked marcando «Cancelar reservas comisionadas» con sus dos
  lecturas; con token manual, emite uno nuevo con esa selección. La
  integración debe incluir la propiedad en su alcance comisionado. Manifiestos
  y marketplace en 0.41.0 con el inventario nuevo.

## 0.40.0 — 2026-12-04

- Cada anfitrión tiene su propia libreta de contactos. `posibles_duplicados`
  ya no devuelve `fusionable`: todos los grupos son de la libreta del
  anfitrión y se fusionan en el panel. `ver_contactos` por propiedad y
  `ver_huesped` solo muestran personas de esa libreta; un responsable que no
  es de ella (datos antiguos) no aparece, aunque la reserva sea del
  anfitrión.
- `preparar_envio_de_cotizacion` y `enviar_cotizacion` envían una cotización
  cuyo contacto no es de la libreta del anfitrión (datos antiguos), igual que
  el panel. La conversión de una cotización con ese contacto también
  funciona; solo si le falta un teléfono válido, Booked avisa que no se puede
  completar desde aquí.
- Inventario sin cambios: 168 herramientas (93 de lectura y 75 de
  escritura). Requiere el backend de los [PR #1037](https://github.com/ruizbjaime/booked/pull/1037)
  y [#1038 de Booked](https://github.com/ruizbjaime/booked/pull/1038), desplegados. No hay permisos
  nuevos, así que no hace falta reconectar. Manifiestos y marketplace en
  0.40.0.

## 0.39.0 — 2026-12-02

- Documenta el medio de pago real de cada pago: `preparar_pago_de_reserva` y
  `preparar_pago_de_conjunto` aceptan `metodo_pago_id`, `procesador` y
  `referencia` opcionales y devuelven `medio_previsto` y el catálogo
  `metodos_de_pago`. La skill pide preguntar el medio real y no suponer el
  previsto; si se omite, el pago se guarda sin medio declarado, la
  preparación lo avisa y las lecturas muestran el previsto como «sin
  verificar».
- Documenta las herramientas nuevas `preparar_correccion_de_medio_de_pago` y
  `corregir_medio_de_pago`: corrigen, con motivo, auditoría y firma tras el
  sí explícito, el medio, el procesador y la referencia de un pago de reserva
  o de conjunto, sin cambiar monto, fecha, estado ni medio previsto. Un
  procesador o una referencia omitidos se borran. El recibo vigente se
  reemite con número nuevo solo si cambia lo impreso; la referencia no se
  imprime.
- Documenta las lecturas: cada pago de `ver_reserva` y
  `ver_reserva_de_conjunto` trae `medio`, `medio_id`, `medio_origen`,
  `procesador`, `referencia` y `medio_corregido`; los recibos, su desglose
  congelado por medio; `flujo_de_caja` agrupa por el medio real y, sin
  declarar, por el previsto. Incluye un ejemplo con datos ficticios.
- Inventario de 168 herramientas (93 de lectura y 75 de escritura). Requiere
  el backend del [PR #1031 de Booked](https://github.com/ruizbjaime/booked/pull/1031), desplegado.
  No hay permisos nuevos: usa «Registrar pagos» (`bookings:register_payment`)
  con «Importes y pagos» (`finance:read`) y, en un conjunto, «Reservas de
  conjunto» (`groups:manage`), así que no hace falta reconectar. Manifiestos
  y marketplace en 0.39.0 con el inventario nuevo.

## 0.38.0 — 2026-12-02

- Documenta la extensión de estancias con precio acordado:
  `preparar_edicion_de_reserva` acepta `precio_acordado` (motivo y un precio
  común o uno por noche) para alargar una reserva individual conservando los
  importes ya guardados, y `ajustes` (cargos y descuentos manuales) junto a un
  cambio de estancia, todo en una sola operación. El resumen trae `economia`
  con el antes y el después: total, pagado, pendiente, comisiones, reparto,
  desglose y plazos.
- Documenta las herramientas nuevas `preparar_gestion_de_ajustes_de_reserva`
  y `gestionar_ajustes_de_reserva`: crean, editan o eliminan hasta diez cargos
  o descuentos manuales, fijos o porcentuales, de una reserva individual de
  cualquier canal, tras preparar y confirmar. `ver_reserva` dice ahora el
  `origen` de cada línea del desglose, si es `editable` y su `ajuste_id`.
- Inventario de 166 herramientas (92 de lectura y 74 de escritura). Requiere
  el backend del PR #1026. No hay permisos nuevos: usa «Editar reservas»
  (`bookings:update`) con «Importes y pagos» (`finance:read`); un token o
  consentimiento que ya los tenía no necesita reconectar.

## 0.37.0 — 2026-12-01

- Documenta el reparto del costo de un contrato entre sus pagadores por
  vigencias mensuales: `ver_contrato` devuelve `reparto` (vigente e historial)
  y `gestionar_reparto_de_nomina` establece o elimina, tras preparar y
  confirmar, la vigencia de un mes. Re-asienta los períodos calculados del
  rango; un período pagado lo impide y las prestaciones pagadas conservan su
  reparto. No cambia el empleador legal ni quién es pagador.
- Inventario de 164 herramientas (91 de lectura y 73 de escritura). Requiere
  el backend del PR #1023. Usa el permiso existente
  `payroll:contract_validity`, ahora «Vigencia y reparto de contratos
  laborales»: un token o consentimiento que ya lo tenía no necesita
  reconectar.

## 0.36.0 — 2026-11-30

- Documenta cinco flujos nuevos: cobro de comisiones de reservas comisionadas,
  fichas y servicios de trabajadores ocasionales, vigencia de contratos fijos,
  gestión de registros y envío o conciliación TRA y exportación o marcación
  SIRE. Consulta el catálogo y prepara cada escritura con firma y confirmación
  explícita. Los servicios y pagos de ocasionales reutilizan las operaciones de
  gastos existentes; la terminación de contratos sigue en el panel.
- Inventario de 163 herramientas (91 de lectura y 72 de escritura), catorce
  nuevas. Requiere desplegar el backend que las incorpora. Actualizar el
  plugin no concede permisos: reconecta OAuth y selecciona los permisos y
  propiedades necesarios, o emite un token manual con ese alcance.
- Las consultas regulatorias no exponen identidades; una TRA encolada no es
  recibida y un envío ambiguo se concilia después de verificarlo en MinCIT.
  La exportación SIRE contiene datos personales y se carga manualmente; no
  marca un reporte ni realiza un envío por sí sola.

## 0.35.0 — 2026-11-29

- Documenta la corrección de comisión de plataforma e IVA de una reserva
  individual, incluso histórica o importada, mediante
  `preparar_edicion_de_reserva` y `editar_reserva`. Requiere
  `finance:read` y `bookings:update`, ambos porcentajes explícitos y la
  confirmación del resumen económico y contable. Conserva el total del
  huésped, los pagos y las tasas del canal; se mantienen las 149 herramientas.
  Requiere el [PR #1016 de Booked](https://github.com/ruizbjaime/booked/pull/1016) desplegado.

## 0.34.0 — 2026-11-29

- Gestión de gastos manuales y desde plantilla, pagos parciales o totales ya efectuados y plantillas recurrentes desde Claude y ChatGPT. La guía explica cómo preparar, confirmar y recuperar una operación tras perder la respuesta.
- El catálogo del servidor incluye 149 herramientas. Las tres escrituras nuevas requieren el [PR #1015 de Booked](https://github.com/ruizbjaime/booked/pull/1015) desplegado, más `properties:read`, `finance:read` y el permiso específico de gastos, pagos o plantillas.
- Para habilitarlas en OAuth, reconecta y selecciona los permisos y propiedades correspondientes. Con token manual, emite una credencial con ese alcance y actualiza la conexión.

## 0.33.0 — 2026-11-28

- La skill documenta la nómina completa por MCP. Las operaciones de un
  contrato: `registrar_recargo` (recargos nocturnos, dominicales o festivos
  dentro de la jornada; sin minutos valen el horario de ese día y nunca son
  horas extras), `corregir_registro_de_trabajo`, `novedades_de_contrato`,
  `registrar_novedad` y `eliminar_novedad`, `aplazar_compensatorio`,
  `revocar_compensatorio` y `eliminar_dia_de_descanso`. Los períodos y
  prestaciones: `periodos_de_nomina`, `crear_periodo_de_nomina`,
  `gestionar_periodo_de_nomina`, `registrar_pago_de_nomina`,
  `prestaciones_de_contrato`, `causar_vacaciones`, `gestionar_vacaciones`,
  `calcular_prima`, `gestionar_prima`, `calcular_cesantias` y
  `gestionar_cesantias`. Explica qué estados congelan un mes, cómo corregir
  uno ya calculado, que el pago registrado de una nómina no se deshace, que
  Booked nunca ordena transferencias y que un aviso con su propio `acepta_…`
  se acepta aparte del resumen.
- `registrar_hora_extra` admite superar el tope legal con
  `acepta_tope_excedido: true`, solo después de leerle el aviso al anfitrión y
  recibir su sí a ese aviso; antes había que registrarlo en el panel.
  `horas_extras` trae ahora el estado del período de cada fecha y lo que vale
  un recargo según el horario.
- Dos permisos nuevos: «Operaciones de nómina» (`payroll:operations`) y
  «Períodos y prestaciones de nómina» (`payroll:periods`). Ambos exigen
  «Importes y pagos» y «Nómina por trabajador», y «Nómina por trabajador»
  pide ahora también ver las novedades del contrato en el panel. Un
  consentimiento existente no gana los permisos nuevos: hay que reconectar y
  marcarlos. Requiere los PR
  [#1012](https://github.com/ruizbjaime/booked/pull/1012) y
  [#1014](https://github.com/ruizbjaime/booked/pull/1014) de Booked.
- El README y los manifiestos corrigen el número de herramientas: ciento
  cuarenta y seis, ochenta y seis de lectura y sesenta de escritura.

## 0.32.0 — 2026-11-28

- La skill documenta `horas_extras`, que consulta las horas extras de un
  trabajador o contrato entre dos fechas con totales por tipo, separadas de
  los recargos ordinarios, y `registrar_hora_extra`, que añade una hora extra
  a un contrato tras preparar y confirmar. Explica que cada registro se suma
  sin reemplazar otro, que una respuesta perdida se comprueba consultando antes
  de reintentar y que lo que supere el tope legal se registra en el panel.
  Registrar exige el permiso nuevo «Registrar horas extras»
  (`payroll:overtime`); un consentimiento existente no lo gana solo, así que
  hay que reconectar y marcarlo. Requiere el
  [PR #1007](https://github.com/ruizbjaime/booked/pull/1007) de Booked.
- El README corrige el número de herramientas que debe devolver `tools/list`
  (ciento veintisiete) y explica que «Nómina por trabajador» solo se ofrece a
  quien puede ver contratos, registros de horas y finanzas de la propiedad.

## 0.31.0 — 2026-11-22

- La skill documenta cómo consultar tarifas especiales y restricciones de
  estancia por propiedad, confirmar la eliminación de una tarifa completa
  con el aviso de noches sin precio y crear, editar o eliminar restricciones.
  Aclara las fechas inclusivas y el rango de fechas admitido.
  Requiere los PR [#993](https://github.com/ruizbjaime/booked/pull/993) y
  [#994](https://github.com/ruizbjaime/booked/pull/994) de Booked.

## 0.30.1 — 2026-11-22

- La skill se refiere al anfitrión en vez de a una persona concreta, para que
  sirva a cualquier anfitrión conectado al MCP de Booked. Los ejemplos usan
  una propiedad ficticia y la descripción ya no nombra un canal propio.

## 0.30.0 — 2026-11-22

- `preparar_tarifa_especial` y `preparar_edicion_de_tarifa_especial` aceptan
  `mismo_valor_en_plataformas`, que aplica el precio directo a todos los
  canales vinculados de una tarifa plana. Al editar sin la opción, `avisos`
  señala los canales que conservarían el precio anterior. Requiere el
  [PR #992](https://github.com/ruizbjaime/booked/pull/992) de Booked.

## 0.29.0 — 2026-11-19

- `preparar_envio_de_cotizacion` y `enviar_cotizacion` permiten enviar por
  correo un borrador vigente de venta directa después de confirmar el
  destinatario y las consecuencias. `ver_cotizaciones` filtra el seguimiento
  de las enviadas vigentes con `seguimiento: expiring` o `unanswered`.
  Requiere el [PR #949](https://github.com/ruizbjaime/booked/pull/949) de
  Booked.
- La skill enseña a crear y editar tarifas especiales por propiedad, con
  nombre bilingüe, fechas inclusivas y cobro fijo, base más extras o por
  rangos. También cubre el cursor de `libro_contable` y la comparación de
  `presupuesto_mensual` con el devengo real. Requiere el
  [PR #950](https://github.com/ruizbjaime/booked/pull/950) de Booked.
- Las conversiones a conjunto conservan las mascotas de la cabaña original
  y admiten mascotas en cada cabaña nueva, como en el
  [PR #934](https://github.com/ruizbjaime/booked/pull/934) de Booked.
  La skill incorpora siete lecturas del catálogo y aclara los filtros de
  reservas y la anulación de devoluciones.

## 0.28.0 — 2026-11-17

- Las mascotas de un conjunto van por cabaña. `cotizar_conjunto` acepta
  `reparto.*.mascotas` y las cobra con la tarifa de cada cabaña; con mascotas
  y sin reparto, `faltan` pregunta en qué cabaña van. `reparto_para_cotizar`
  trae `mascotas` por cabaña y entra tal cual en `preparar_cotizacion` y en
  `preparar_reserva_de_conjunto`, que ahora las aceptan. Editar una cotización
  de conjunto conserva las mascotas de una cabaña que no las manda y las quita
  con `0`. Las solicitudes de conjunto del sitio traen sus mascotas por cabaña
  y las conversiones las llevan.
- `preparar_edicion_de_propiedad` edita `pets_allowed`: decide si el sitio
  público pregunta por mascotas o avisa que no se admiten, y la amenidad
  «Admite mascotas». No limita lo que el anfitrión registra en Booked.
- Requiere el [PR #931](https://github.com/ruizbjaime/booked/pull/931) de
  Booked.

## 0.27.0 — 2026-11-16

- La conversión de una cotización individual en conjunto suma una o varias
  cabañas nuevas: `preparar_conversion_de_cotizacion_a_conjunto` recibe
  `cabanas` (cada una `{propiedad_id, adultos, ninos, edades_ninos}`) en
  lugar de la cabaña suelta, y la original conserva su precio. Un borrador
  vencido pide `valida_hasta` y la herramienta ya no acepta
  `nueva_fecha_limite`. La conversión de una reserva no cambia: una cabaña.
  La skill explica qué se puede convertir, que la preparación dice la causa
  concreta cuando no, y cómo leer el `resumen` de varias líneas. Requiere el
  [PR #929](https://github.com/ruizbjaime/booked/pull/929) de Booked.

## 0.26.0 — 2026-11-15

- `cambios_por_revisar` trae un aviso nuevo, `posible_doble_reserva`: la
  plataforma vendió noches que una reserva ya ocupa en Booked y no se importó.
  La skill enseña a contarlo primero, con `fechas_remotas` frente a
  `fechas_en_booked` y `estado_en_booked`, a no cancelar ni mover nada que
  Jaime no pida, a llevar la cabaña de un conjunto por el conjunto y a
  cerrarlo con `marcar_cambio_revisado` cuando esté resuelto. Requiere el
  [PR #905](https://github.com/ruizbjaime/booked/pull/905) de Booked.
- `obligaciones_por_pagar` reparte los gastos con vencimiento en `vencido`,
  `proximos` y `despues`; `causado_sin_pagar` y `gastos.pendiente` quedan solo
  para los que no tienen fecha y `gastos.total` es todo lo de gastos.
  `gastos_recurrentes` trae `cada_meses`, `mes_ancla` y `dia_vencimiento`
  por plantilla; la skill aclara que Booked no causa el gasto solo y que
  `constantes_activas` no es un costo mensual. Requiere el
  [PR #910](https://github.com/ruizbjaime/booked/pull/910) de Booked.
- Los recibos de `ver_reserva` traen la `url` de su página en el panel, también
  los anulados; la skill manda a usarla tal cual. Requiere el
  [PR #902](https://github.com/ruizbjaime/booked/pull/902) de Booked.

## 0.25.0 — 2026-11-14

- La skill enseña a convertir una reserva o una cotización individual en
  conjunto con `preparar_conversion_de_reserva_a_conjunto` →
  `convertir_reserva_a_conjunto` y `preparar_conversion_de_cotizacion_a_conjunto`
  → `convertir_cotizacion_a_conjunto`: la cabaña original conserva fechas,
  huéspedes y precio y se suma una cabaña del mismo conjunto con el precio de
  hoy. En una reserva, pagos y registros de huéspedes pasan al conjunto y el
  enlace individual de registro deja de funcionar; una cotización solo se
  convierte en borrador. Requiere el
  [PR #897](https://github.com/ruizbjaime/booked/pull/897) de Booked.
- La regla 12 cubre también la estadía máxima: `avisos.estadia_minima` trae
  `maximo` y aparece si la estadía se pasa del tope; las preparaciones dan
  `estadia_maxima`. Requiere el
  [PR #894](https://github.com/ruizbjaime/booked/pull/894) de Booked.

## 0.24.0 — 2026-11-13

- La skill enseña a añadir una cabaña a un conjunto ya reservado con
  `preparar_adicion_de_cabana_a_conjunto` → `agregar_cabana_a_conjunto`: una
  reserva nueva en una propiedad del grupo, con el precio de hoy y la misma
  proporción de anticipo del conjunto, sin tocar las demás cabañas. Entra
  pendiente y se confirma en el mismo acto si las otras están confirmadas y
  el tramo sigue cubierto; si un tramo vuelve a quedar debido con su fecha
  límite vencida, la fecha nueva se le pregunta a Jaime y se aplica a todas
  las cabañas. Una cabaña cancelada se reactiva en vez de añadirse, y quitar
  una es cancelarla. Requiere el
  [PR #888](https://github.com/ruizbjaime/booked/pull/888) de Booked.

## 0.23.0 — 2026-11-12

- La skill enseña que la estadía mínima se avisa y no frena una cotización:
  si `cotizar` trae `avisos.estadia_minima`, se le dice a Jaime antes del
  mensaje («esa estadía pide 5 noches mínimas y son 3»), se ofrece cotizar el
  mínimo y el mensaje se entrega igual; la excepción la deciden
  `preparar_cotizacion` o `preparar_reserva_manual` antes de guardar. En
  Airbnb o Booking un null no significa que se cumpla: Booked no la comprueba
  ahí, y se dice. En `cotizar_conjunto` el aviso mide solo la `propuesta`;
  una alternativa se mide cotizando su `reparto`. Requiere el
  [PR #889](https://github.com/ruizbjaime/booked/pull/889) de Booked.

## 0.22.0 — 2026-11-12

- La skill enseña a mantener o recalcular el precio al corregir una reserva.
  Cuando `preparar_edicion_de_reserva` cambia la ocupación o las mascotas sin
  mover las fechas y los precios de esa reserva cambiaron desde que se
  reservó, la preparación no firma y `faltan` trae `campo: precio` con una
  pregunta y sus cifras (total actual y con los precios de hoy, lo que vale
  la corrección sola y, cuando difieren, comisión de la plataforma y pago al
  anfitrión; sin «Importes y pagos», sin cifras). La skill se la lee entera
  al anfitrión y vuelve a preparar con `precio: recalcular` o
  `precio: mantener`; nunca elige por él ni envía `precio` sin que se pida.
  `mantener` no toca el dinero y un cargo aparte se añade a mano en Booked.
  Si la corrección no se puede recalcular hoy, la pregunta ofrece solo
  mantener, con el motivo. Requiere el
  [PR #884](https://github.com/ruizbjaime/booked/pull/884) de Booked.
- Una reserva completada, cancelada o no-show tiene el precio cerrado: la
  skill sabe que corregir su ocupación no pregunta ni toca el dinero, que
  llega un solo aviso y que sus fechas no se mueven (una cancelada se
  reactiva primero). El rechazo de las fechas llega en `errores`.
- `preparar_edicion_de_conjunto` hace la misma pregunta al cambiar solo la
  ocupación: una por guardado, que nombra las cabañas cuyos precios cambiaron
  y da el total del conjunto si se recalcula y si se mantiene; las demás
  cabañas se calculan como siempre.
- Si `editar_reserva` o `editar_conjunto` responden que cambió —también
  porque los precios se movieron entre preparar y confirmar—, la skill
  prepara de nuevo sin `precio` y repite la pregunta.
- La skill recoge además que una reserva con importes declarados los conserva
  al corregir la ocupación, con su aviso
  ([PR #883](https://github.com/ruizbjaime/booked/pull/883)).

## 0.21.0 — 2026-11-11

- La skill enseña el gasto de mano de obra ocasional: cada gasto de `gastos`
  trae `tipo` (`general` o `mano_de_obra_ocasional`) y, en el segundo,
  `persona` con su `tipo` (`trabajador_ocasional` o `trabajador` de la
  nómina), `id` y `nombre`. Un gasto general lleva `persona: null`. Con `id`
  y `nombre` en `null` falta un permiso: del anfitrión en Booked para ver a
  esa persona o, si es de nómina, «Nómina por trabajador» (`payroll:read`) en
  la credencial; la skill dice el tipo de persona sin adivinar quién. `gastos`
  no filtra por tipo ni por persona, así que lo pagado a alguien se suma
  sobre sus gastos listados (`pagado_centavos`, o `monto_centavos` para lo
  causado) y, con `truncado`, se acotan las fechas o se sube `limite`. Un
  trabajador ocasional no sale en `trabajadores` ni en `gastos_de_nomina`, y
  el trabajo puntual pagado a uno de la nómina sale solo en `gastos`; la
  ficha de un ocasional y los gastos se registran en el panel de Booked.
  Requiere los [PR #879](https://github.com/ruizbjaime/booked/pull/879) y
  [#880](https://github.com/ruizbjaime/booked/pull/880) de Booked.
- `preparar_edicion_de_conjunto` ya no prepara un cambio de fechas cuando una
  cabaña que sigue en la estancia tiene el check-in hecho o la estancia
  terminada: lo devuelve en `impedimentos`, nombrando las cabañas, sin firma.
  La skill deja de prometer «nuevas fechas para todas las cabañas» sin esa
  condición: lee el impedimento, recuerda que la ocupación sí se cambia
  preparando sin fechas y que una cabaña sola va por
  `preparar_edicion_de_reserva`, y vuelve a preparar si `editar_conjunto`
  rechaza porque una cabaña entró en estancia entretanto.
  Requiere el [PR #878](https://github.com/ruizbjaime/booked/pull/878).
- Sin herramientas ni permisos nuevos: siguen siendo ciento seis, treinta y
  tres de escritura.

## 0.20.0 — 2026-11-11

- La skill enseña a retener lo cobrado de un conjunto cancelado con la pareja
  de siempre, `preparar_retencion_o_devolucion` →
  `registrar_retencion_o_devolucion`: el `reserva_id` de cualquier cabaña
  responde por el conjunto entero, con `situacion_conjunto` sin `decision` y
  `resumen_conjunto` con `decision: retener`. Solo se retiene todo lo
  retenible de las cabañas canceladas, sin monto parcial ni `retener_resto`;
  devolver lo de un conjunto sigue registrándose en Booked. Registrar exige
  además «Reservas de conjunto» (`groups:manage`): sin él, la preparación
  devuelve el resumen con un aviso y sin firma, y la skill no intenta
  registrar. En la respuesta, `retenido` es lo de esta operación y el detalle
  por cabaña y el total retenido van en `conjunto`. Tras cancelar un conjunto
  con pagos, la skill ofrece registrar la retención en vez de mandar todo a
  Booked. Requiere el
  [PR #875](https://github.com/ruizbjaime/booked/pull/875) de Booked.
- `ver_cotizaciones` trae en la cabecera de una cotización de conjunto
  `cabanas_con_cupo_excepcional`: cuántas de sus cabañas, dentro del token,
  llevan cupo excepcional, para saberlo desde el listado. Requiere el
  [PR #872](https://github.com/ruizbjaime/booked/pull/872).
- La descripción de la skill baja de 1.144 a menos de 1.024 caracteres, el
  límite de algunos clientes, y su lista inicial de escrituras ya nombra
  convertir una solicitud del sitio directo en reserva.
- Sin herramientas nuevas: siguen siendo ciento seis, treinta y tres de
  escritura. Retener un conjunto usa permisos que ya existían
  (`bookings:settle_cancellation` y `groups:manage`); una credencial que no
  los tenga juntos debe volver a autorizarse para hacerlo.

## 0.19.0 — 2026-11-11

- La skill enseña el cupo excepcional: alojar en una cotización de una
  propiedad administrada o de un conjunto más huéspedes que la capacidad
  publicada. `cupo_excepcional: true` en `preparar_cotizacion` y
  `preparar_edicion_de_cotizacion` solo se envía si el anfitrión lo pide
  expresamente, tras leerle `cupo_excepcional_disponible` (o
  `cupo_excepcional_disponible_por_cabana`) con huéspedes, capacidad publicada
  y tope; si el aviso dice que no es posible, no se ofrece. El tope es la
  capacidad más 2 o más el 25 %, lo que sea mayor; niños e infantes siguen
  estrictos, y en un conjunto un solo acuse vale para todas las cabañas
  excedidas, todo o nada. `ver_cotizaciones`, `ver_reserva`,
  `ver_reserva_de_conjunto` y las preparaciones de conversión y de edición de
  reserva traen `cupo_excepcional` mientras siga sobre la capacidad
  publicada. Una reserva solo lo hereda al convertir la cotización: `cotizar`,
  `cotizar_conjunto`, las reservas directas y las solicitudes del sitio siguen
  estrictos. Requiere los
  [PR #864](https://github.com/ruizbjaime/booked/pull/864),
  [#865](https://github.com/ruizbjaime/booked/pull/865) y
  [#866](https://github.com/ruizbjaime/booked/pull/866) de Booked.
- Una cotización de conjunto en borrador ya cambia de fechas y de reparto con
  `preparar_edicion_de_cotizacion` → `editar_cotizacion`: `entrada`,
  `salida`, `cabanas` —el reparto completo que dicta el anfitrión; sin él se
  conserva el guardado— y `notas`. Re-precia todas las cabañas con las
  tarifas vigentes y la vigencia la pone Booked, renovada si ya venció. La
  skill deja de decir que de un conjunto solo se editan las notas. Requiere
  los [PR #867](https://github.com/ruizbjaime/booked/pull/867),
  [#868](https://github.com/ruizbjaime/booked/pull/868) y
  [#869](https://github.com/ruizbjaime/booked/pull/869).
- El marketplace y el README vuelven a contar ciento seis herramientas. Sin
  herramientas ni permisos nuevos: ninguna credencial necesita volver a
  autorizar.

## 0.18.0 — 2026-11-09

- Convertir una solicitud del sitio directo en reserva ya vale también para un
  conjunto de varias cabañas: crea una reserva pendiente por cabaña, todas o
  ninguna, con `reserva.cabanas` en la vista previa y `reserva_conjunto_id` y
  `reservas` en la respuesta. La skill deja de decir que un conjunto se
  convierte en cotización. Requiere el
  [PR #820](https://github.com/ruizbjaime/booked/pull/820) de Booked.
- Al convertir un bloqueo en reserva, la skill enseña `recibido_centavos`: lo
  que paga la plataforma («Ganas» en Airbnb) en vez de lo que pagó el
  huésped, uno de los dos y nunca ambos. Requiere el
  [PR #855](https://github.com/ruizbjaime/booked/pull/855).
- Las cotizaciones administradas de Directo traen `oferta_publica`: el enlace a
  la ficha del sitio público y, si el sitio cotiza más caro, el precio del
  sitio y el descuento. Llega en el detalle de `ver_cotizaciones` y en las
  respuestas de `crear_cotizacion` y `editar_cotizacion`; en las
  preparaciones es una previsión. Requiere los
  [PR #858](https://github.com/ruizbjaime/booked/pull/858) y
  [#859](https://github.com/ruizbjaime/booked/pull/859).
- `ver_reserva_de_conjunto` trae `por_resolver` y `retenido` de las cabañas
  canceladas con dinero cobrado; la skill enseña que no son pagado ni saldo a
  favor. Requiere los [PR #838](https://github.com/ruizbjaime/booked/pull/838)
  y [#839](https://github.com/ruizbjaime/booked/pull/839).
- Los manifiestos vuelven a contar bien el catálogo: 106 herramientas, 73 de
  lectura y 33 de escritura. Sin herramientas ni permisos nuevos: ninguna
  credencial necesita volver a autorizar.

## 0.17.0 — 2026-11-04

- Añade la conversión directa de una solicitud del sitio en reserva en los
  tres paquetes (`preparar_conversion_de_solicitud_en_reserva` →
  `convertir_solicitud_en_reserva`): para el huésped que ya acordó por
  teléfono o WhatsApp, sin cotización que enviar. Solo una propiedad o un
  conjunto resuelto en una cabaña, con llegada futura; pregunta precio,
  estadía mínima, método y compromiso de pago y un teléfono si falta, y crea
  la cotización, la acepta y la convierte, todo o nada. Exige además «Cambiar
  el estado de cotizaciones» (`quotations:transition`) y «Convertir
  cotizaciones en reservas» (`quotations:convert`).
- Las dos conversiones de solicitudes muestran el precio que vio el huésped y
  el de hoy, y preguntan `precio` cuando difieren; la skill enseña que esa
  elección es de Jaime. Sus firmas ya no cruzan la medianoche.
- El catálogo pasa a 106 herramientas: 73 de lectura y 33 de escritura.
  Requiere desplegar el [PR #818](https://github.com/ruizbjaime/booked/pull/818)
  de Booked.

## 0.16.0 — 2026-11-02

- Añade `conceder_compensatorio` en los tres paquetes: concede el día libre
  que paga un descanso obligatorio trabajado, en dos llamadas con firma, con
  el permiso «Registrar descansos» (`payroll:rest_days`). La skill enseña que
  el `descanso_trabajado` es el `descanso.fecha` de `descansos_de_contrato`,
  que el día libre lo dice Jaime y nunca es el descanso obligatorio de su
  semana ni un festivo, que un día antes o después del `plazo` es `tardio` y
  solo se concede con `acepta_tardio` tras su sí, y que `ya_estaba_concedido`
  reconoce un compensatorio ya concedido tras una respuesta perdida. Deja de
  decir que conceder el compensatorio se hace en Booked; revocarlo sí.
- El catálogo pasa a 104 herramientas: 72 de lectura y 32 de escritura. Las
  credenciales con «Registrar descansos» ya pueden conceder compensatorios sin
  volver a autorizar. Requiere desplegar el
  [PR #804](https://github.com/ruizbjaime/booked/pull/804) de Booked.

## 0.15.0 — 2026-11-02

- Añade nueve herramientas en los tres paquetes. Agregar acompañantes a una
  reserva de cualquier canal (`preparar_acompanantes_de_reserva` →
  `agregar_acompanantes_a_reserva`, permiso nuevo «Agregar acompañantes»,
  `guests:write`), todos o ninguno, sin devolver sus datos. Mover las fechas
  límite de pago de una reserva o de un conjunto entero
  (`preparar_cambio_de_plazos_de_pago` → `cambiar_plazos_de_pago`, con
  «Registrar pagos»). Consultar y marcar el descanso semanal de un trabajador
  (`descansos_de_contrato` y `marcar_dia_de_descanso`, permiso nuevo
  «Registrar descansos», `payroll:rest_days`): la skill enseña que el descanso
  obligatorio es el domingo salvo pacto escrito, que el día libre entre semana
  es el compensatorio y que si lo trabajó sale de sus horas. Leer
  `liquidacion_del_propietario` (el extracto mensual en PDF, cada estancia
  entera en el mes en que empieza), `proyeccion` (semana a semana desde hoy,
  con puentes libres) y `posibles_duplicados`.
- `editar_bloqueo`, `eliminar_bloqueo` y `descartar_solicitud` se preparan con
  una primera llamada sin firma y se confirman con la firma y
  `confirmado: true`; la skill y el README ya no dicen que no llevan firma.
- Registrar un pago vale en cualquier canal con compromiso de pago en Booked,
  también en una reserva convertida desde iCal, y las notas de una reserva se
  editan en cualquier canal.
- `ver_contactos` y `posibles_duplicados` traen documento y notas solo con
  «Nombre del huésped» (`guests:read`); `flujo_de_caja` cuenta solo la parte
  del anfitrión, con los payouts de plataforma el día del check-in;
  `trabajadores` trae el `descanso` vigente.
- Las guías de autenticación nombran los permisos de escritura de reservas,
  pagos, acompañantes y descansos que faltaban.
- El catálogo pasa a 103 herramientas: 72 de lectura y 31 de escritura. Las
  credenciales existentes no ganan permisos al actualizar. Todo lo que
  documenta ya está desplegado en Booked (PR #673, #674, #676, #707, #766 y
  #792, entre otros).

## 0.14.0 — 2026-10-02

- Registrar un pago, de reserva o de conjunto, es recuperable: la preparación
  devuelve un `operacion_id` y, si la respuesta se pierde, se prepara de nuevo
  con ese mismo id para recuperar el pago ya registrado (`repetido: true`) en
  vez de duplicarlo. Un pago distinto se prepara sin `operacion_id`, aunque
  tenga el mismo importe; si ya hay un pago vivo igual, la preparación lo
  avisa. La skill deja de decir que repetir la preparación no duplica el pago.
- `listar_propiedades_comisionadas` busca por parte del nombre (`busqueda`) y
  pagina con `despues_id` / `siguiente_id`.
- `estado_de_sincronizacion` informa `propiedades_sin_sincronizar`, y
  `vencida` cubre también una sincronización incompleta o sin respuesta.

## 0.13.0 — 2026-09-24

- Añade las reservas de conjunto en los tres paquetes: `ver_conjuntos`,
  `ver_reserva_de_conjunto` y `cotizar_conjunto`, y reservar un conjunto
  directo con `preparar_reserva_de_conjunto` → `crear_reserva_de_conjunto`
  (una reserva pendiente por cabaña, todas o ninguna). Moverlo, cambiar su
  estado —cancelar incluido— o cobrarlo se prepara y confirma para todas sus
  cabañas a la vez (`editar_conjunto`, `cambiar_estado_de_conjunto`,
  `registrar_pago_de_conjunto`). Permiso «Reservas de conjunto»
  (`groups:manage`) con «Propiedades», «Reservas» y «Cotizar estancias». La
  skill enseña que un conjunto solo existe para el token si alcanza todas sus
  cabañas.
- Una cabaña de conjunto se edita o cambia de estado sola solo si el token
  alcanza el conjunto entero, y las cabañas canceladas o no-show quedan fuera
  de mover el conjunto y de cambiar su estado en vez de bloquearlo.
- Las cotizaciones de conjunto funcionan con las herramientas de siempre:
  `preparar_cotizacion` con `tipo_inventario: conjunto` y el
  `reparto_para_cotizar` de `cotizar_conjunto`, `crear_cotizacion`,
  `ver_cotizaciones`, `editar_cotizacion` (solo notas) y
  `convertir_cotizacion_en_reserva`. La skill ya no dice que se gestionan en
  Booked.
- Añade cuatro flujos sobre una reserva existente, cada uno con preparación,
  firma y confirmación explícita: editarla (`editar_reserva`,
  `bookings:update`), cambiar su estado (`cambiar_estado_de_reserva`,
  `bookings:transition`), registrar un pago ya recibido
  (`registrar_pago_de_reserva`, `bookings:register_payment`) y anular un pago
  o una devolución registrados por error (`anular_pago`,
  `bookings:void_payment`). Ninguno mueve dinero; los de pagos exigen
  «Importes y pagos».
- Añade `cambios_por_revisar` y `marcar_cambio_revisado` para los avisos que
  deja la sincronización de calendarios; cerrar un aviso no aplica ni deshace
  nada.
- Añade `solicitudes`, `preparar_conversion_de_solicitud` →
  `convertir_solicitud_en_cotizacion` y `descartar_solicitud`, con los
  permisos «Solicitudes del sitio» (`inquiries:read`) y «Gestionar
  solicitudes» (`inquiries:manage`).
- Añade `cumplimiento_tra_sire` («Cumplimiento TRA/SIRE», `compliance:read`):
  qué falta reportar, en estados y conteos, nunca identidades. La skill ya no
  dice que TRA/SIRE no llega por ninguna herramienta.
- Añade `trabajadores` (con `payroll:read`), `gastos_recurrentes` y
  `eventos_locales`. `ver_reserva` trae `detalle` y `ver_propiedad`,
  `descripcion`.
- El catálogo pasa a 94 herramientas: 66 de lectura y 28 de escritura. Las
  credenciales existentes no ganan permisos al actualizar.
- Requiere desplegar primero el PR [#590](https://github.com/ruizbjaime/booked/pull/590)
  de Booked. Las tres skills se regeneran desde la fuente compartida.

## 0.12.0 — 2026-09-23

- Añade `gastos`, `gastos_de_nomina` e `informe_financiero` en los tres
  paquetes: los gastos causados con quién asume cada parte (anfitrión,
  propietario o tercero), el costo de nómina por concepto, propiedad y mes, y
  el informe del anfitrión o la liquidación de un propietario con el detalle
  de cada línea y, si se pide, en Markdown. La skill dice que el filtro por
  quién asume suma solo su parte mientras lo pagado es del gasto entero, que
  el documento se entrega sin recalcular y qué significan `detalle_oculto` y
  `completo`.
- Documenta el permiso «Nómina por trabajador» (`payroll:read`), que exige
  «Importes y pagos»: sin él la nómina sigue en totales y por concepto. La
  skill ya no dice que la nómina por trabajador no llega por ninguna
  herramienta.
- Añade `preparar_edicion_de_propiedad` → `editar_propiedad`: nombre, ciudad,
  dirección, horarios y capacidad de una propiedad administrada, con resumen
  antes y después, firma y confirmación explícita. Permiso «Editar
  propiedades» (`properties:update`) con «Propiedades y canales».
- Añade `sincronizar_calendarios` y `estado_de_sincronizacion`: importar ya
  los iCal de las plataformas, solo a petición, y ver cómo terminó. Permiso
  «Sincronizar calendarios» (`blocks:sync`) con «Propiedades».
- El catálogo pasa a 65 herramientas: 48 de lectura y 17 de escritura. Las
  credenciales existentes no ganan permisos al actualizar.
- Requiere desplegar primero los PR [#587](https://github.com/ruizbjaime/booked/pull/587),
  [#588](https://github.com/ruizbjaime/booked/pull/588) y
  [#589](https://github.com/ruizbjaime/booked/pull/589) de Booked. Las tres
  skills se regeneran desde la fuente compartida.

## 0.11.0 — 2026-09-23

- Añade `editar_bloqueo` en los tres paquetes: cambia las fechas o las notas
  de un bloqueo manual con la misma identificación y confirmación explícita
  que `eliminar_bloqueo`, enviando solo lo que cambia. Es todo o nada: si las
  fechas nuevas se cruzan con otra ocupación, tampoco se guardan las notas.
  Devuelve el bloqueo antes y después; la skill pide confirmar con esa
  respuesta y avisar si otra persona lo cambió entretanto.
- `ver_bloqueos`, `bloqueos_por_convertir` y `preparar_conversion_de_bloqueo`
  traen las notas del bloqueo; la skill las usa para explicar la razón.
- El catálogo pasa a 58 herramientas: 43 de lectura y 15 de escritura.
  Documenta `blocks:update` («Editar bloqueos») y sus lecturas acompañantes
  `properties:read` y `blocks:read`. Las credenciales existentes no ganan
  permisos al actualizar.
- Requiere desplegar primero los PR [#585](https://github.com/ruizbjaime/booked/pull/585)
  y [#586](https://github.com/ruizbjaime/booked/pull/586) de Booked. Las tres
  skills se regeneran desde la fuente compartida.

## 0.10.1 — 2026-09-23

- En las herramientas de huéspedes, las reservas de la misma persona con
  fechas pegadas o superpuestas cuentan como una sola visita; la skill lo dice
  en la regla de qué es una «estancia». Una noche libre en medio sigue
  separando dos visitas.
- Requiere desplegar el [PR #584 de Booked](https://github.com/ruizbjaime/booked/pull/584).
  Las tres skills se regeneran desde la fuente compartida.

## 0.10.0 — 2026-09-23

- Añade las preguntas de análisis en los tres paquetes: huéspedes
  (`huespedes_recurrentes`, `ver_huesped`, `analisis_de_huespedes`),
  reservas y propiedades (`patrones_de_reserva`, `huecos_de_ocupacion`,
  `comparar_propiedades`, `embudo_de_ventas`) y finanzas
  (`estado_de_resultados`, `flujo_de_caja`, `obligaciones_por_pagar`,
  `ingresos_comprometidos`, `comparativo_interanual`); `deudas` añade la
  antigüedad y las comisiones cobradas.
- La skill lleva cada pregunta típica a su herramienta y fija lo que ninguna
  descripción dice sola: devengo y caja no cuadran por diseño, «estancia» no
  cuenta lo mismo en huéspedes que en reservas, un contacto duplicado es otra
  persona, y qué permiso falta cuando no llegan datos de contacto o importes.
- El catálogo pasa a 57 herramientas: 43 de lectura y 14 de escritura. No hay
  permisos nuevos; las credenciales existentes no ganan permisos al
  actualizar.
- Requiere desplegar primero el [PR #583 de Booked](https://github.com/ruizbjaime/booked/pull/583).
  Las tres skills se regeneran desde la fuente compartida.

## 0.9.0 — 2026-09-23

- Añade la gestión de cotizaciones en los tres paquetes: `ver_cotizaciones`
  para listar o ver el detalle, y tres flujos preparar → confirmar resumen →
  escribir: cambiar el estado (`cambiar_estado_de_cotizacion`), editar un
  borrador (`editar_cotizacion`) y convertir una aceptada en reserva
  (`convertir_cotizacion_en_reserva`).
- La skill explica que «enviar» solo registra el envío, que rechazar es
  definitivo, que editar re-precia a la fecha de hoy salvo las notas, qué
  pregunta la conversión y que ante una respuesta perdida se consulta
  `ver_cotizaciones`, que también sustituye la verificación en el panel al
  guardar una cotización.
- El catálogo pasa a 45 herramientas: 31 de lectura y 14 de escritura.
  Documenta `quotations:transition`, `quotations:update` y
  `quotations:convert` y sus lecturas acompañantes. Las credenciales
  existentes no ganan permisos al actualizar.
- Requiere desplegar primero el [PR #581 de Booked](https://github.com/ruizbjaime/booked/pull/581).
  Las tres skills se regeneran desde la fuente compartida.

## 0.8.0 — 2026-09-22

- Añade el flujo `preparar_retencion_o_devolucion` → confirmar resumen →
  `registrar_retencion_o_devolucion` en los tres paquetes: tras cancelar, el
  anfitrión decide si retiene o devuelve lo cobrado, o registra el neto que
  liquidó el canal. La modalidad la decide el servidor y nada transfiere
  dinero.
- La skill ya no dice que los reembolsos se hacen solo en Booked, lee
  `decision_de_pagos_pendiente` al cancelar y manda a la aplicación los casos
  que el MCP rehúsa (grupos, anfitrión externo, pagos mezclados, revocaciones).
- El catálogo pasa a 38 herramientas: 27 de lectura y 11 de escritura.
  Documenta `bookings:settle_cancellation` y sus lecturas acompañantes
  `properties:read`, `bookings:read` y `finance:read`. Las credenciales
  existentes no ganan permisos al actualizar.
- Requiere desplegar primero el [PR #579 de Booked](https://github.com/ruizbjaime/booked/pull/579).
  Las tres skills se regeneran desde la fuente compartida.

## 0.7.0 — 2026-09-22

- Añade el flujo `preparar_reserva_comisionada` → confirmar resumen →
  `crear_reserva_comisionada` en los tres paquetes, con contacto existente,
  estado elegido, cargos y comisión declarados por el anfitrión.
- El catálogo pasa a 36 herramientas: 26 de lectura y 10 de escritura. La
  disponibilidad comisionada solo refleja lo registrado en Booked; no se
  registran pagos ni cobros de comisión.
- Documenta `brokered:create` y sus lecturas acompañantes `brokered:read`,
  `finance:read` y `contacts:read`, el alcance comisionado y la renovación de
  credenciales. Las conexiones existentes no ganan permisos al actualizar.
- Requiere desplegar primero el [PR #576 de Booked](https://github.com/ruizbjaime/booked/pull/576).
  Las tres skills se regeneran desde la fuente compartida.

## 0.6.0 — 2026-09-22

- Preparación guiada y guardado confirmado de cotizaciones para propiedades
  propias, administradas y comisionadas; teléfono opcional, elecciones del host
  y permisos condicionales, sin ocupar fechas ni registrar pagos o envíos.
- El catálogo pasa a 34 herramientas: 25 de lectura y 9 de escritura.
- Las tres skills se regeneran desde la fuente compartida. Requiere desplegar
  primero el soporte del PR #575 de Booked; actualizar el plugin no despliega
  el backend ni amplía los permisos de las credenciales existentes.
- El diálogo explica los permisos faltantes, las comisiones en porcentaje y
  los límites de confirmación. Conserva el resumen de lectura cuando no puede
  guardar, y pide volver a preparar si no puede emitirse una firma válida.

## 0.5.0 — 2026-09-22

- El catálogo pasa a treinta y dos herramientas: veinticuatro de lectura y
  ocho de escritura. Se incorporan `ver_contactos`, `crear_contacto` y
  `eliminar_contacto` a las reglas compartidas de los tres paquetes.
- La skill permite consultar datos personales autorizados: teléfono por
  contacto y responsable de una estancia por propiedad y fecha, con hoy como
  valor predeterminado. Explica la diferencia entre titular y huésped alojado.
- Toda eliminación exige explicar las consecuencias y recibir un sí explícito
  posterior. Los contactos se preparan y confirman con la misma herramienta y
  una firma de treinta minutos vinculada a la credencial; los bloqueos manuales
  requieren `confirmado: true`, sin firma.
- Se documentan el alcance de toda la libreta de `contacts:read`, las lecturas
  y la lista de propiedades exigidas para buscar por estancia, y los permisos
  independientes de creación y eliminación. Las credenciales existentes no
  ganan permisos: hay que emitir un token o volver a autorizar OAuth.
- Requiere desplegar primero el soporte MCP del PR #574 de Booked. Se conservan
  las URLs de los conectores y las variantes de autenticación; actualizar el
  plugin no despliega el backend ni publica las aplicaciones.

## 0.4.1 — 2026-09-22

- La validación exige el catálogo completo, versiones coordinadas,
  autenticación manual obligatoria y sensible, y rutas válidas en los paquetes
  fuente y generado. Las pruebas cubren las configuraciones rotas que antes
  pasaban CI.
- El empaquetador rechaza salidas dentro de su fuente, incluidos enlaces
  simbólicos, y evita dejar un paquete incompleto si falla la construcción.
- La skill distingue escritura deshabilitada de permiso faltante y aclara
  cómo presentar cálculos en centavos sin convertir dos veces un importe.
- Los manifiestos y la documentación distinguen la petición de un bloqueo de
  la preparación y confirmación de una reserva, y explican el almacenamiento
  real de credenciales según el cliente.
- CI ejecuta primero las comprobaciones Python y las pruebas de regresión,
  fija Claude Code en `2.1.278` y limita los permisos a lectura del repositorio.

## 0.4.0 — 2026-09-21

- El servidor pasa a veintinueve herramientas y seis escriben: además de
  convertir bloqueos, ahora crear y eliminar bloqueos manuales, y crear,
  cancelar y archivar reservas directas o del sitio público.
- La skill enseña el contrato de las escrituras de reservas —preparar, leer el
  resumen, esperar el sí explícito, ejecutar con la firma— y que cancelar y
  archivar son dos confirmaciones separadas.
- Los avisos de permiso faltante nombran la acción y el permiso exacto de
  Booked, en la variante manual y en las OAuth.
- Requiere desplegar primero Booked con las reservas manuales y la gestión de
  reservas por MCP, y `INTEGRATION_WRITES_ENABLED=true`; sin eso, los paquetes
  siguen leyendo igual.

## 0.3.0 — 2026-09-21

- El servidor pasa a veintidós herramientas y una escribe:
  `convertir_bloqueo_en_reserva`. La skill deja de decir «solo lectura» y
  enseña el flujo listar → preparar → preguntar lo que falta → confirmar →
  convertir, sin inventar ningún dato.
- La regla de datos personales se acota: al convertir un bloqueo, los datos del
  huésped se le preguntan al anfitrión.
- La credencial decide si se puede escribir: un token aparte en `booked`, o
  volver a autorizar marcando el permiso en los paquetes OAuth.
- Requiere desplegar primero Booked con la conversión de bloqueos y
  `INTEGRATION_WRITES_ENABLED=true`; sin eso, los paquetes siguen leyendo igual.

## 0.2.0 — 2026-09-21

- Paquete `booked-oauth` para Claude y `booked-chatgpt` para OpenAI, con
  conexión al mismo `/mcp/oauth` y autorización revocable sin caducidad fija.
- Se conserva `booked` con token manual y su límite de 30 días.
- Reglas de negocio compartidas y generación comprobada en CI.
- Script para empaquetar ChatGPT con el ID real de su conexión registrada.
- Requiere desplegar primero el soporte OAuth de Booked; no basta actualizar
  el marketplace.

## 0.1.1 — 2026-09-21

- El token pasa a ser obligatorio al instalar: antes se podía dejar vacío y cada
  llamada contestaba «credenciales» sin decir por qué.
- La skill dice qué hacer ante un token caducado o revocado, ante un límite de
  peticiones, y avisa cuando al token le queda menos de una semana.
- README: el token caduca a los 30 días y cómo renovarlo; regla de versionado.
- Licencia MIT, `homepage`, CHANGELOG y validación del plugin en CI.

## 0.1.0 — 2026-09-21

- Primera versión: el conector HTTP al MCP de Booked y la skill `booked-fincas`.
