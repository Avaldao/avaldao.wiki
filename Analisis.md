# Análisis

Aqué se especifican los actores intervinientes en el sistema, los principales casos de uso y procesos llevados a cabo en la plataforma.

## Actores

![Actores](images/actores.png)

## Casos de uso

![Casos de uso](images/casos-de-uso.png)

## Procesos

### Proceso de avalado

![Proceso de avalado](images/proceso-de-avalado.png)

- **Solitar aval**: se describe el proyecto, a quién se va a beneficiar, por qué se requiere un aval, qué se requiere adquirir, montos estimados, etc.
- **Evaluar solicitud de aval**: se evalúa si la solitud de aval es apta para el sistema.
- **Rechazar solicitud de aval**: la solicitud es rechazada y por lo tanto es descartada.
- **Aceptar solicitud de aval**: la solicitud es aceptada y se habilita el aval para ser completado.
- **Completar aval**: el aval es completado con las direcciones públicas de los usuarios *Comerciante* y *Avalado*.
- **Firmar conformidad de aval**: los usuarios *Comerciante*, *Avalado* y *Avaldao* (en última instancia) firman con sus claves privadas el aval completado. Con la firma de los 3 usuarios se bloquea el monto del aval en el fondo de garantía.

### Proceso de pago

![Proceso de pago](images/proceso-de-pago.png)

- **Informar pago**: el *Avalado* informa un pago sobre un aval. EL pago desbloquea el monto desde el fondo de garantía.

### Proceso de reclamo de reintegro por morocidad

![Proceso de reclamo de reintegro por morocidad](images/proceso-de-reclamo-de-reintegro-por-morocidad.png)

- **Reclamar reintegro por morocidad**: el *Comerciante* inicia el reclamo de reintegro por morocidad al no recibir el pago por parte del *Avalado* de un aval.
- **Verificar incumplimiento de pago**: el *Solicitante* evalúa el caso y verifica si efectivamente el *Avalado* ha incumplido el pago.
- **Rechazar reclamo de pago**: el reclamo es rechazada y por lo tanto es descartado.
- **Aceptar reclamo de pago**: el reclamo es aceptado y se habilita el reintegro para que se lleve a cabo.
- **Ejecutar reintegro por morocidad**: con la firma de *Avaldao* se ejecuta el reintegro reclamado. El monto es tomado desde el fondo de garantía y enviado a la cuenta del *Comerciante*.