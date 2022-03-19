# Procesos

En esta sección se describen los distintos procesos de Avaldao.

## Protocolo

A continuación se visualiza el protocolo general de Avaldao.

Para ejemplificar, se asume que el aval cuenta con 3 cuotas. Cada una de ellas tiene el siguiente tratamiento, yendo desde un tratamiento sin conflictos a uno más conflictivo.

![Protocolo](images/protocolo.svg)

- *Cuota 1*: el *Avalado* paga en término la cuota 1 al Comerciante, por lo que este no inicia un reclamo y el monto de la cuota es desbloqueado automáticamente una vez cumplida su fecha de desbloqueo.
- *Cuota 2*: el *Comerciante* inicia un reclamo porque no ha recibido el pago por parte del *Avalado*. Como el *Avalado* puede argumentar que ha pagado o lo pagará de alguna manera, interviene el *Solicitante* que media entre ambas partes y acuerdan que el *Avalado* se hace cargo del pago y desbloquea manualmente el moneto del aval destinado a la cuota.
- *Cuota 3*: el *Comerciante* nuevamente inicia un reclamo porque no ha recibido el pago por parte del *Avalado*. Esta vez el *Avalado* no se hace cargo del pago. En este caso el aval respalda al *Comerciante* por el incumplimiento de pago y *Avaldao* le reintegra los fondos correspondientes a la cuota.

En las próximas secciones se detallará el protocolo con los diferentes procesos que lo integran.

## Proceso de avalado

![Proceso de avalado](images/proceso-de-avalado.svg)

- **Solicitar aval**: se describe el proyecto, a quién se va a beneficiar, por qué se requiere un aval, qué se requiere adquirir, montos estimados, etc.
- **Evaluar solicitud de aval**: se evalúa si la solicitud de aval es apta para el sistema.
- **Rechazar solicitud de aval**: la solicitud es rechazada y por lo tanto es descartada.
- **Crear aval (blockchain)**: la solicitud es aceptada y se crea el aval en la blockchain, habilitándolo para ser firmado.
- **Existen fondos?**: el aval puede firmarse por parte de *Avaldao* una vez que el fondo de garantía cuente con el monto suficiente para cubrir el pago. Esta actividad debe realizarse de manera automática, impidiendo firmar si no existen suficientes fondos.
- **Firmar conformidad de aval**: los usuarios *Solicitante*, *Comerciante*, *Avalado* y *Avaldao* (en última instancia) firman con sus claves privadas el aval aceptado.
- **Bloquear fondos**: los fondos necesarios para el aval se bloquean en el fondo de garantía.

## Proceso de reclamo de reintegro por morosidad

![Proceso de reclamo de reintegro por morosidad](images/proceso-de-reclamo-de-reintegro-por-morosidad.svg)

- **Reclamar reintegro por morosidad**: el *Comerciante* inicia el reclamo de reintegro por morosidad al no recibir el pago por parte del *Avalado* de un aval.
- **Aval reclamable?**: el sistema verifica si el aval es apto para que sea reclamado. Las reglas son las siguientes:
    - El aval debe estar en estado *Vigente*.
    - El aval no debe tener un reclamo en estado *Vigente*.
    - La fecha actual debe ser mayor a la fecha de vencimiento de la primera cuota *Pendiente*.
- **Crear reclamo para el aval**: el sistema crea un nuevo reclamo *Vigente* para el aval. Esto significa que los fondos no se desbloquearán de manera automática y se requerirá del desbloqueo manual.

## Proceso de reintegro por morosidad

![Proceso de reintegro por morosidad](images/proceso-de-reintegro-por-morosidad.svg)

- **Ejecutar reintegro por morosidad**: el usuario *Avaldao* ejecuta el reintegro por morosidad, previmente reclamado por el usuario *Comerciante*.
- **Aval reintegrable?**: un aval es reintegrable si está en estado *Vigente* y existe un reclamo *Vigente* por parte del comerciante.
- **Detectar cuotas a reintegrar**: se detectan aquellas cuotas *Pendientes* donde la fecha actual es mayor a la fecha de vencimiento. El monto de estas cuotas será reintegrado al usuario *Comerciante* que ha hecho el reclamo.
- **Hay cuota a reintegrar?**: si existe al menos una cuota a reintegrar entre las cuotas pendientes detectadas.
- **Tomar primer cuota a reintegar**: se toma la primer cuota detectada para ser procesada por el reintegro.
- **Reintegrar cuota**: reintegrar el monto de la cuota en la wallet del usuario *Comerciante*. El estado de la cuota pasa a *Reintegrada*.
- **Cerrar reclamo**: el sistema cierra el reclamo, colocándolo en estado *Cerrado*.
- **Existe cuota Pendiente?**: determina si aún existe alguna cuota en estado *Pendiente*.
- **Finalizar aval**: se finaliza el aval, pasando a estado *Finalizado*.

## Desbloqueo automático de fondos de cuota de avales

![Proceso de desbloqueo automático de fondos de cuota de aval](images/proceso-de-desbloqueo-automatico-de-fondos-de-cuota-de-avales.svg)

- **Iniciar desbloqueo de fondos de avales**: se inicia el desbloqueo automático del fondo de garantía de avales por un monto equivalente a una cuota. Esto es ejecutado automáticamente por una tarea programada.
- **Iterar por todos los avales**: se analizan todos los avales del sistema.
- **Existe siguiente aval?**: existe un aval para analizar su desbloqueo de fondos.
- **Aval vigente?**: el sistema verifica si el aval sobre el que se inicia el desbloqueo de fondos está en estado *Vigente*.
- **Aval reclamado?**: el sistema verifica si el aval sobre el que se inicia el desbloqueo de fondos tiene algún reclamo *Vigente*. Esto significa que el comerciante inició un reclamo de reintegro de fondos al aval.
- **Cancelar desbloqueo de fondos**: el desbloqueo de fondos es cancelado sin realizar más acciones.
- **Buscar cuota válida para desbloquear fondos**: se busca la primer cuota que reune las condiciones para que sus fondos puedan ser desbloquedos. Se siguen las siguientes reglas:
    - Se analizan todas las cuotas, desde la primera hasta la última. El proceso finaliza una vez que se encuentra una cuota válida para desbloquear o no se encuentra ninguna cuota válida.
    - Una cuota es válida para desbloquear fondos si su estado es *Pendiente* y la fecha actual es igual o mayor a la fecha de desbloqueo de fondos de la cuota.
- **Existe cuota válida?**: determina si existe o no una cuota válida desde donde desbloquear los fondos.
- **Desbloquear fondos de cuota de aval**: desbloquea el monto de la cuota desde el fondo de garantía del aval y lo deja disponible para que constituya el fondo de garantía general. El estado de la cuota pasa a *Pagada*.
- **Existe cuota Pendiente?**: determina si aún existe alguna cuota en estado *Pendiente* luego de desbloquear los fondos.
- **Finalizar aval**: se finaliza el aval, pasando a estado *Finalizado*.

## Desbloqueo manual de fondos de cuota de aval

![Proceso de desbloqueo manual de fondos de cuota de aval](images/proceso-de-desbloqueo-manual-de-fondos-de-cuota-de-aval.svg)

- **Iniciar desbloqueo de fondos de aval de primer cuota Pendiente**: el *Solicitante* selecciona la primer cuota en estado *Pendiente* e inicia el desbloqueo de fondos de la cuota.
- **Desbloquear fondos de cuota de aval**: desbloquea el monto de la cuota desde el fondo de garantía del aval y lo deja disponible para que constituya el fondo de garantía general. El estado de la cuota pasa a *Pagada*.
- **Existe cuota Pendiente?**: determina si aún existe alguna cuota en estado *Pendiente* luego de desbloquear los fondos.
- **Finalizar aval**: se finaliza el aval, pasando a estado *Finalizado*.
- **Existe reclamo?**: determina si el aval cuenta con un reclamo *Vigente*.
- **Existe cuota en mora?**: determina si existe al menos una cuota *Pendiente* y la fecha actual es mayor a la fecha de vencimiento.
- **Cerrar reclamo por morosidad**: el reclamo vigente sobre el aval es cerrado.

## Ejemplos

![Ejemplo de aval sin reclamo](images/ejemplo-aval-sin-reclamo.svg)

![Ejemplo de aval con reclamo sin reintegro](images/ejemplo-aval-con-reclamo-sin-reintegro.svg)

![Ejemplo de aval con reclamo y reintegro total](images/ejemplo-aval-con-reclamo-y-reintegro-total.svg)