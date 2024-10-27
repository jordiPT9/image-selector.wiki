# Reglas de dominio

### Creación
- Id: Debe ser un UUID válido.
- License plate: Alfanumérica sin caracteres especiales.
- Created date: No puede ser nulo.
- Start date: No puede ser nulo.
- End date: Puede ser nulo. si existe, debe ser posterior a start date.
- Duration type: No puede ser nulo. Valores posibles:
	- Un dia: Duracion de 24 horas máximo, de 00:00:00 a 23:59:59 del mismo día.
	- Permanente: Duración indefinida o con end date posterior a start date.
	- Personalizada: Duración entre start date y end date, siempre con end date posterior a start date.
- Status: No puede ser nulo. Valores posibles:
	- Aprobada: Validez inmediata.
	- Pendiente: Validez pendiente de aprobación.
	- Denegada: No válida.
- Reason: Puede ser nulo. Tiene que ser un texto.
- Should notify expiration: No puede ser nulo. Debe ser un booleano.
- User id: No puede ser nulo. Debe estar vinculado a un usuario registrado.
- Zone id: No puede ser nulo. Debe especificar la zona de acceso.

### Actualización
- Solo se permite actualizar el campo status después de crear la autorización y no puede ser nulo.

# Reglas de aplicación
- Al crear una autorizacion de matricula, si el tipo es permanente el end date debe ser el configurado en el centro.
- Al crear una autorizacion de matricula, el estado debe ser el configurado en el centro
- El should notify expiration solo debe ser true en autorizaciones de matricula con vigencias superiores a 6 meses.
- Solo administradores pueden crear autorizaciones de tipo permanente y personalizada (aparte de un dia).
- Solo administradores pueden actualizar el status.

