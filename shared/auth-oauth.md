- **Error de autenticación:** solicita volver a conectar Booked mediante OAuth
  desde el cliente. No pidas contraseñas ni tokens en el chat. El inicio de
  sesión y el consentimiento ocurren en Booked.
- **«La escritura por integraciones está apagada en esta instalación»:**
  pide que el administrador revise la habilitación de escrituras en Booked.
  Reconectar OAuth no activa esa función; conserva la conexión de lectura.
- **A la autorización le falta `contacts:read`:** no significa que el contacto
  no exista. Vuelve a autorizar Booked seleccionando «Consultar contactos» en
  los permisos de lectura; permite consultar toda la libreta del anfitrión.
  Para buscar al responsable por propiedad y fecha selecciona además
  «Propiedades» y «Reservas». Actualizar el plugin no amplía permisos existentes.
- **A la autorización le falta otro permiso de lectura** —«Importes y pagos»,
  «Nombre del huésped», «Disponibilidad»—: vuelve a autorizar Booked marcando
  ese permiso en la pantalla de consentimiento.
- **A la autorización le falta un permiso de escritura:** dilo así, nombrando
  la acción que faltó, y no insistas.
  Los permisos se fijan al autorizar: hay que desconectar Booked, volver a
  conectarlo y marcar en la pantalla de consentimiento el permiso de esa
  acción: «Guardar cotizaciones», «Cambiar el estado de cotizaciones»,
  «Editar cotizaciones», «Convertir cotizaciones en reservas», «Crear
  bloqueos», «Editar bloqueos», «Eliminar bloqueos», «Crear reservas manuales», «Crear reservas
  comisionadas», «Cancelar reservas comisionadas», «Cancelar reservas»,
  «Eliminar reservas», «Retener o devolver pagos de cancelaciones»,
  «Convertir bloqueos en reservas», «Editar reservas», «Cambiar el estado de
  reservas», «Registrar pagos», «Anular pagos», «Agregar acompañantes»,
  «Enlace de autogestión», «Registrar descansos», «Crear contactos» o «Eliminar
  contactos».
  Este último requiere también «Consultar contactos» en los permisos de
  lectura. «Registrar pagos» —también para mover plazos de pago— y «Anular
  pagos» requieren «Propiedades», «Reservas» e «Importes y pagos»; «Agregar
  acompañantes» (`guests:write`) y «Enlace de autogestión»
  (`guests:self_service_link`), «Propiedades» y «Reservas»; «Registrar
  descansos» (`payroll:rest_days`, también para conceder compensatorios),
  «Importes y pagos» y «Nómina por trabajador».
  «Editar reservas» para extender con precio acordado o gestionar cargos y
  descuentos manuales requiere además «Propiedades», «Reservas» e «Importes
  y pagos».
  Para «Retener o devolver pagos de cancelaciones»
  (`bookings:settle_cancellation`), selecciona además «Propiedades»,
  «Reservas» e «Importes y pagos». Para «Crear reservas
  comisionadas» (`brokered:create`), selecciona además «Reservas comisionadas»,
  «Importes y pagos» y «Consultar contactos» al volver a autorizar. Los
  permisos de cotizaciones requieren «Cotizaciones»; editar una administrada o
  convertir una antigua sin precio guardado, también «Cotizar estancias».
- **Nuevos flujos del anfitrión.** Las comisiones comisionadas requieren
  «Reservas comisionadas» e «Importes y pagos»; registrar abonos y
  devoluciones de su cobro, o anular con motivo un movimiento, añade
  «Gestionar cobros de comisiones» (`brokered:commission_payments`),
  y cancelar una reserva comisionada, «Cancelar reservas comisionadas»
  (`brokered:cancel`), permiso nuevo que una credencial anterior no trae.
  Consultar un contrato requiere «Importes y pagos» y «Nómina por trabajador»;
  renovarlo, convertirlo o cambiar el reparto de su costo entre pagadores añade
  «Vigencia y reparto de contratos laborales» (`payroll:contract_validity`). Las fichas ocasionales requieren «Trabajadores
  ocasionales» (`occasional_workers:read`), y escribirlas añade «Gestionar
  trabajadores ocasionales» (`occasional_workers:manage`); su historial y
  pendientes requieren además «Importes y pagos» y «Propiedades y canales».
  Los flujos regulatorios requieren
  «Cumplimiento TRA/SIRE» (`compliance:read`) y únicamente el permiso de la
  acción necesaria: «Capturar datos regulatorios», «Enviar TRA», «Conciliar
  TRA», «Exportar SIRE» o «Marcar reporte SIRE». Si falta un permiso,
  reconecta OAuth y selecciona ese permiso y sus lecturas.
- **La autorización OAuth no caduca por tiempo.** El cliente renueva sus
  accesos automáticamente. Se revoca desde *Booked → Ajustes → Integraciones
  API*. Si `caduca` es `null`, no anuncies una caducidad de 30 días ni pidas
  emitir un token manual.
