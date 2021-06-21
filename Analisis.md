# Análisis

Aquí se especifican los actores intervinientes en el sistema, los principales casos de uso y procesos llevados a cabo en la plataforma.

## Actores

![Actores](images/actores.svg)

## Casos de uso

![Casos de uso](images/casos-de-uso.svg)

- **Ingresar fondos**: como usuario *Inversor* requiero ingresar fondos al sistema para aportar a la constitución del fondo de garantía. La aplicación debe presentar nada más un QR con la dirección pública de la wallet donde transferir fondos para que usuario pueda realizar la transferencia a través de su wallet (mobile).

## Procesos

### Proceso de avalado

![Proceso de avalado](images/proceso-de-avalado.svg)

- **Solitar aval**: se describe el proyecto, a quién se va a beneficiar, por qué se requiere un aval, qué se requiere adquirir, montos estimados, etc.
- **Evaluar solicitud de aval**: se evalúa si la solitud de aval es apta para el sistema.
- **Rechazar solicitud de aval**: la solicitud es rechazada y por lo tanto es descartada.
- **Aceptar solicitud de aval**: la solicitud es aceptada y se habilita el aval para ser completado.
- **Completar aval**: el aval es completado con las direcciones públicas de los usuarios *Comerciante* y *Avalado*.
- **Firmar conformidad de aval**: los usuarios *Solicitante*, *Comerciante*, *Avalado* y *Avaldao* (en última instancia) firman con sus claves privadas el aval completado. Con la firma de los 3 usuarios se bloquea el monto del aval en el fondo de garantía.
- **Verificar que el fondo de garantía sea suficiente para el aval**: el aval puede firmarse por parte de *Avaldao* una vez que el fondo de garantía cuente con el monto suficiente para cubrir el pago. Esta actividad debe realizarse de manera automática, impidiendo firmar si no existen suficientes fondos.

### Proceso de reclamo de reintegro por morocidad

![Proceso de reclamo de reintegro por morocidad](images/proceso-de-reclamo-de-reintegro-por-morocidad.svg)

- **Reclamar reintegro por morocidad**: el *Comerciante* inicia el reclamo de reintegro por morocidad al no recibir el pago por parte del *Avalado* de un aval.
- **Aval reclamable?**: el sistema verifica si el aval es apto para que sea reclamado. Las reglas son las siguientes:
    - El aval debe estar en estado *Vigente*.
    - Deben haber transcurrido hasta 10 días desde el vencimiento de la primera cuota *Pendiente*.
- **Crear reclamo para el aval**: el sistema crea un nuevo reclamo *Vigente* para el aval. Esto significa que los fondos no se desbloquearán de manera automática y se requerirá del desbloqueo manual.

### Proceso de reintegro por morocidad

![Proceso de reintegro por morocidad](images/proceso-de-reintegro-por-morocidad.svg)

- **Ejecutar reintegro por morocidad**: el usuario *Avaldao* ejecuta el reintegro reintegro por morocidad, previmente reclamado por el usuario *Comerciante*.
- **Detectar cuotas a reintegrar**: se detectan aquellas cuotas *Pendientes* para las cuales han transcurrido más de 10 días desde su fecha de vencimiento. El monto de estas cuotas será reintegrado al usuario *Comerciante* que ha hecho el reclamo.
- **Hay cuota a reintegrar?**: si exite al menos una cuota a reintegrar entre las cuotas pendientes detectadas.
- **Tomar primer cuota a reintegar**: se toma la primer cuota detectada para ser procesada por el reintegro.
- **Reintegrar cuota**: reintegrar el monto de la cuota en la wallet del usuario *Comerciante*. El estado de la cuota pasa a *Reintegrada*.
- **Cerrar reclamo**: el sistema cierra el reclamo, colocándolo en estado *Cerrado*.
- **Existe cuota Pendiente?**: determina si aún existe alguna cuota en estado *Pendiente*.
- **Finalizar aval**: se finaliza el aval, pasando a estado *Finalizado*.

### Desbloqueo automático de fondos de cuota de aval

![Proceso de desbloqueo automático de fondos de cuota de aval](images/proceso-de-desbloqueo-automatico-de-fondos-de-cuota-de-aval.svg)

- **Iniciar desbloqueo de fondos de aval de una cuota**: se inicia el desbloqueo automático del fondo de garantía de un aval por un monto equivalente a una cuota. Esto es ejecutado al inicio del mes, automáticamente por una tarea programada.
- **Aval reclamado?**: el sistema verifica si el aval sobre el que se inicia el desbloqueo de fondos tiene algún reclamo *Vigente*. Esto significa que el comerciante inició un reclamo de reintegro de fondos al aval.
- **Cancelar desbloqueo de fondos**: el desbloqueo de fondos es cancelado sin realizar más acciones.
- **Buscar cuota válida para desbloquear fondos**: se busca la primer cuota que reune las condiciones para que sus fondos puedan ser desbloquedos. Se siguen las siguientes reglas:
    - Se analizan todas las cuotas, desde la primera hasta la última. El proceso finaliza una vez que se encuentra una cuota válida para desbloquear o no se encuentra ninguna cuota válida.
    - Una cuota es válida para desbloquear fondos si su estado es *Pendiente* y han transcurrido más 10 días desde su fecha de vencimiento.
- **Existe cuota válida?**: determina si existe o no una cuota válida desde donde desbloquear los fondos.
- **Desbloquear fondos de cuota de aval**: desbloquea el monto de la cuota desde el fondo de garantía del aval y lo deja disponible para que constituya el fondo de garantía general. El estado de la cuota pasa a *Pagada*.
- **Existe cuota Pendiente?**: determina si aún existe alguna cuota en estado *Pendiente* luego de desbloquear los fondos.
- **Finalizar aval**: se finaliza el aval, pasando a estado *Finalizado*.

### Desbloqueo manual de fondos de cuota de aval

![Proceso de desbloqueo manual de fondos de cuota de aval](images/proceso-de-desbloqueo-manual-de-fondos-de-cuota-de-aval.svg)

- **Iniciar desbloqueo de fondos de aval de primer cuota Pendiente**: el *Solicitante* selecciona la primer cuota en estado *Pendiente* e inicia el desbloqueo de fondos de la cuota.
- **Desbloquear fondos de cuota de aval**: desbloquea el monto de la cuota desde el fondo de garantía del aval y lo deja disponible para que constituya el fondo de garantía general. El estado de la cuota pasa a *Pagada*.
- **Existe cuota Pendiente?**: determina si aún existe alguna cuota en estado *Pendiente* luego de desbloquear los fondos.
- **Finalizar aval**: se finaliza el aval, pasando a estado *Finalizado*.
- **Existe reclamo?**: determina si el aval cuenta con un relamo *Vigente*.
- **Existe cuota en mora?**: determina si a la fecha actual, existe al menos una cuota *Pendiente* y han pasado más de 10 días desde su fecha de vencimiento.
- **Cerrar reclamo por morocidad**: el reclamo sobre el aval es cerrado.

### Ejemplos

![Ejemplo de aval sin reclamo](images/ejemplo-aval-sin-reclamo.svg)

![Ejemplo de aval con reclamo sin reintegro](images/ejemplo-aval-con-reclamo-sin-reintegro.svg)

![Ejemplo de aval con reclamo y reintegro intermedio](images/ejemplo-aval-con-reclamo-y-reintegro-intermedio.svg)

![Ejemplo de aval con reclamo y reintegro total](images/ejemplo-aval-con-reclamo-y-reintegro-total.svg)

![Ejemplo de aval con reclamos](images/ejemplo-aval-con-reclamos.svg)