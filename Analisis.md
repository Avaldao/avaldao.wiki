# Análisis

Aquí se especifican los actores intervinientes en el sistema, los principales casos de uso y procesos llevados a cabo en la plataforma.

## Actores

![Actores](images/actores.svg)

## Casos de uso

![Casos de uso](images/casos-de-uso.svg)

### Registrar usuario

**Actor**: Anónimo<br>
**Precondición**: El usuario anónimo no está registrado en el sistema a través de su wallet.<br>
**Disparador**: El usuario presiona el botón *Registrarme* desde el menú principal.<br>
**Flujo principal**

1. El sistema presenta un formulario para registrar al usuario con los siguientes datos: nombre, email, URL de red social y avatar.
2. El usuario presiona el botón *Guardar*.
3. El sistema valida que los datos ingresados sean correctos.
4. El sistema almacena los datos del usuario, identificándolo con la dirección de la wallet del usuario. El CU finaliza.

**Flujos alternativos**

2.1. El usuario presiona el botón *Cancelar* y el sistema vuelve a la página principal. El CU finaliza.<br>

### Editar usuario

**Actor**: Avaldao<br>
**Precondición**: -<br>
**Disparador**: El usuario presiona el botón *Editar* sobre el usuario desde el listado de usuarios del sistema.<br>
**Flujo principal**

1. El sistema presenta un formulario para edición de usuario con los siguientes datos: nombre, email, URL de red social, avatar y roles.
2. El usuario presiona el botón *Guardar*.
3. El sistema valida que los datos ingresados sean correctos.
4. El sistema almacena los datos del usuario editado.
5. El CU finaliza.

**Flujos alternativos**

5.1. Si se editaron los roles del usuario, el sistema solicita firmar la operación con la wallet del usuario.<br>
5.2. El usuario firma la operación en la wallet.<br>
5.3. El sistema almacena los roles del usuario en el contrato principal de Avaldao de la blockchain.

### Listar contratos de aval

**Actor**: Solicitante, Comerciante, Avalado, Avaldao, Anónimo e Inversor.<br>
**Precondición**: Debe existir al menos un aval para listar.<br>
**Disparador**: El usuario ingresa a la página principal de la aplicación.<br>
**Flujo principal**

1. El usuario ingresa a la pantalla principal de la aplicación.
2. El sistema presenta un listado con todos los avales registrados, visualizando la siguiente información por cada aval: proyecto, propósito, monto, estado, firmas de los usuarios *Avaldao*, *Solicitante*, *Comerciante* y *Avalado*.
3. EL sistema presenta las siguientes acciones por cada aval: *Visualizar*, *Completar* y *Firmar*.
4. El CU finaliza.

### Visualizar contrato de aval

**Actor**: Solicitante, Comerciante, Avalado, Avaldao, Anónimo e Inversor.<br>
**Precondición**: El aval tiene que existir entre los listados.<br>
**Disparador**: El usuario presiona el botón *Visualizar* sobre el aval listado.<br>
**Flujo principal**

1. El usuario presiona el botón *Visualizar* sobre el aval listado.
2. El sistema presenta un formulario de solo lectura del aval con los siguientes datos: proyecto, propósito, causa, adquisición, beneficiarios, monto, estado, dirección pública y firma de los usuarios *Avaldao*, *Solicitante*, *Comerciante* y *Avalado*. Se presenta un listado de las cuotas, cada una de las cuales presenta el número, estado, monto, fecha de vencimiento y fecha de desbloqueo. También debe presentarse el listado de reclamos con su número y estado.
3. El sistema presenta el botón *Completar* si el aval está en estado *Aceptado* y el usuario autenticado es el *Solictante*.
4. El sistema presenta el botón *Firmar* si el aval está en estado *Completado* y usuario autenticado es el *Solictante*, *Comerciante* o *Avalado*, o es el usuario *Avaldao* y el resto de los usuarios ya han firmado.
5. El sistema presenta el botón *Reclamar*. *Deshabilitado por el momento*.
6. El sistema presenta el botón *Desbloquear cuota*.
6. El sistema presenta el botón *Volver* para volver al listado de avales.
7. El CU finaliza.

### Visualizar balance de Fondo de Garantía

**Actor**: Solicitante, Comerciante, Avalado, Avaldao, Anónimo e Inversor.<br>
**Precondición**: -<br>
**Disparador**: El usuario ingresa a la página principal de la aplicación.<br>
**Flujo principal**

1. El usuario ingresa a la pantalla principal de la aplicación.
2. El sistema presenta el monto en dólares del fondo de garantía, equivalente a la suma de los montos en dólares de cada token que lo compone.
3. EL sistema presenta cada token que compone el fondo de garantía, mostrando para cada uno el monto, símbolo y monto en dólares.
4. El CU finaliza.

### Solicitar aval

**Actor**: Solicitante<br>
**Precondición**: Ninguna <br>
**Disparador**: El usuario presiona el botón *Solicitar aval*.<br>
**Flujo principal**

1. El usuario presiona el botón *Solicitar aval*.
2. El sistema presenta un formulario para los datos del aval a solicitar.
3. El usuario completa cada uno de los campos requeridos y presiona el botón *Solicitar*.
4. El sistema valida que los datos ingresados sean correctos.
5. El sistema valida que el usuario se encuentre autenticado.
6. El sistema presenta el aval con su nuevo estado. El CU finaliza.

**Flujos alternativos**
4.1. El sistema detecta que los datos ingresados son incorrectos y advierte del error.<br>
5.1. Si el usuario no se encuentra autenticado, se le requerirá que se autentique conectando la wallet y firmando un mensaje antes de procesar la solicitud.<br>

**Excepciones**
3.1. El usuario presiona el botón *Cancelar*. El CU finaliza.<br>
6.1. El sistema no puede solicitar el aval e informa al usuario de esta situación. El CU finaliza.<br>


### Aceptar solicitud de aval

**Actor**: Avaldao<br>
**Precondición**: El Solicitante tiene que haber hecho la solicitud del aval<br>
**Disparador**: El usuario presiona el botón *Visualizar aval*.<br>
**Flujo principal**

1. El usuario presiona el botón *Visualizar aval*.
2. El sistema presenta los datos del aval indicando que el mismo se encuentra solicitado y pendiente de aceptación. Muestra también el botón *Aceptar* para aceptar la solicitud.
3. El usuario presiona el botón *Aceptar*.
4. El sistema valida que el usuario se encuentre autenticado.
5. El sistema presenta el aval con su nuevo estado. El CU finaliza.

**Flujos alternativos**
4.1. Si el usuario no se encuentra autenticado, se le requerirá que se autentique conectando la wallet y firmando un mensaje antes de procesar la solicitud.<br>

**Excepciones**
5.1. El sistema no puede actualizar el aval e informa al usuario de esta situación. El CU finaliza.<br>


### Rechazar solicitud de aval

**Actor**: Avaldao<br>
**Precondición**: El Solicitante tiene que haber hecho la solicitud del aval<br>
**Disparador**: El usuario presiona el botón *Visualizar aval*.<br>
**Flujo principal**

1. El usuario presiona el botón *Visualizar aval*.
2. El sistema presenta los datos del aval indicando que el mismo se encuentra solicitado y pendiente de aceptación. Muestra también el botón *Rechazar* para rechazar la solicitud.
3. El usuario presiona el botón *Rechazar*.
4. El sistema valida que el usuario se encuentre autenticado.
5. El sistema presenta el aval con su nuevo estado. El CU finaliza.

**Flujos alternativos**
4.1. Si el usuario no se encuentra autenticado, se le requerirá que se autentique conectando la wallet y firmando un mensaje antes de procesar la solicitud.<br>

**Excepciones**
5.1. El sistema no puede actualizar el aval e informa al usuario de esta situación. El CU finaliza.<br>


### Completar contrato de aval

**Actor**: Solicitante<br>
**Precondición**: El Solicitante tiene que haber hecho la solicitud del aval y Avaldao la tiene que haber aceptado.<br>
**Disparador**: El usuario presiona el botón *Completar* sobre el aval aceptado.<br>
**Flujo principal**

1. El usuario presiona el botón *Completar* sobre el aval aceptado.
2. El sistema presenta un formulario para completar el aval con los siguientes datos: dirección pública de la wallet del Comerciante, dirección pública de la wallet del Avalado.
3. El usuario presiona el botón *Completar*.
4. El sistema valida que los datos ingresados sean correctos.
5. El sistema solicita firmar la operación con la wallet del usuario.
6. El usuario firma la operación en la wallet.
7. El sistema almacena el contrato de aval con los datos cargados en la blockchain, colocándolo en estado *Completado*.
8. El sistema presenta el aval con su nuevo estado. El CU finaliza.

**Flujos alternativos**

4.1. El sistema detecta que los datos ingresados son incorrectos y advierte del error.<br>

**Excepciones**

3.1. El usuario presiona el botón *Cancelar*. El CU finaliza.<br>
6.1. El usuario rechaza la firma de la operación. El CU finaliza.<br>
7.1. El sistema no puede confirmar la transacción en la blockchain. El CU finaliza.<br>

### Firmar conformidad de contrato de aval

**Actor**: Solicitante, Comerciante, Avalado y Avaldao<br>
**Precondición**: El Solicitante tiene que haber completado el aval aceptado. El usuario Avaldao solo puede firmar una vez que los usuarios Solicitante, Comerciante y Avalado hayan firmado.<br>
**Disparador**: El usuario presiona el botón *Firmar* sobre el aval completado.<br>
**Flujo principal**

1. El usuario presiona el botón *Firmar* sobre el aval completado.
2. El sistema solicita firmar el aval con la wallet del usuario, presentando los siguientes datos del aval: identificación, CID de IPFS, dirección del Solitante, dirección del Comerciante, dirección del Avalado y dirección de Avaldao.
3. El usuario firma off chain el aval en la wallet. Esta operación no tiene costo de RBTC.
4. El sistema almacena la firma del aval en la base de datos off chain.
5. El sistema presenta en pantalla que el aval ha sido firmado por el usuario, marcando en verde la firma del mismo.
6. El sistema detecta que los usuarios Solicitante, Comerciante, Avalado y Avaldao ya han firmado, y solicita firmar el aval on chain a través de la wallet. 
7. El usuario firma on chain el aval en la wallet. Esta operación sí tiene costo de RBTC.
8. El sistema registra la firma del aval en la blockchain, colocándolo en estado *Vigente*.
9. El sistema presenta el aval con su nuevo estado. El CU finaliza.

**Flujos alternativos**

6.1. Alguno de los usuarios Solicitante, Comerciante, Avalado o Avaldao no ha firmado aún el aval, por lo que el sistema no realiza más acciones. El CU finaliza.

**Excepciones**

3.1. El usuario rechaza la firma de la operación. El CU finaliza.<br>
7.1. El usuario rechaza la firma de la operación. El CU finaliza.<br>
8.1. El sistema no puede confirmar la transacción en la blockchain. El CU finaliza.<br>

### Desbloqueo automático de fondos de cuota de aval 

**Actor**: Time trigger<br>
**Precondición**: El aval debe estar en estado *Vigente* y sin reclamos en estado *Vigente*.<br>
**Disparador**: El time trigger dispara la ejecución del CU desde una tarea programada. *TODO: por el momento la ejecución se realiza manualmente.*<br>
**Flujo principal**

1. El time trigger lanza la ejecución del desbloqueo automático sobre el smart contract, especificando la dirección del aval sobre el cual se desbloquea el fondo de la cuota.
2. El sistema verifica que el desbloqueo se realice con la cuenta del usuario *Avaldao*.
3. El sistema verifica que el aval esté en estado *Vigente* y que no cuente con reclamos en estado *Vigente*.
4. El sistema busca la primer cuota en estado *Pendiente*, cuya fecha de desbloqueo de fondos sea posterior o igual a la fecha actual.
5. El sistema retorna al fondo de garantía general los tokens bloqueados en el aval, equivalentes al monto FIAT de la cuota. *TODO Esta especificación asume que los token tienen el mismo valor que al momento de bloquearse en el aval, lo cual debe mejorarse.*
6. El sistema coloca a la cuota en estado *Pagada*.
7. El sistema coloca el aval en estado *Finalizado* si ya no cuenta con cuotas en estado *Pendiente*. El CU finaliza.

**Flujos alternativos**

4.1. Si no existe cuota con estas condiciones, el sistema cancela el desbloqueo de fondos de cuota y no actualiza ninguna cuota.<br>
7.1. El sistema conserva el aval en estado *Vigente* porque aún quedan cuotas por pagar. El CU finaliza.

**Excepciones**

2.1. El sistema cancela el desbloqueo de fondos de cuota porque no es ejecutado por *Avaldao*. El CU finaliza.<br>
3.1. El sistema cancela el desbloqueo de fondos de cuota porque el aval no está vigente o tiene un reclamo por resolver. El CU finaliza.<br>

### Desbloqueo manual de fondos de cuota de aval 

**Actor**: Solicitante<br>
**Precondición**: El aval debe estar en estado *Vigente*.<br>
**Disparador**: El usuario presiona el botón *Desbloquear cuota* desde la visualización del aval.<br>
**Flujo principal**

1. El usuario presiona el botón *Desbloquear cuota* desde la visualización del aval.
2. El sistema verifica que el desbloqueo se realice con la cuenta del usuario *Solicitante*.
3. El sistema verifica que el aval esté en estado *Vigente*.
4. El sistema busca la primer cuota en estado *Pendiente*.
5. El sistema retorna al fondo de garantía general los tokens bloqueados en el aval, equivalentes al monto FIAT de la cuota. *TODO Esta especificación asume que los token tienen el mismo valor que al momento de bloquearse en el aval, lo cual debe mejorarse.*
6. El sistema coloca a la cuota en estado *Pagada*.
7. El sistema coloca el aval en estado *Finalizado* si ya no cuenta con cuotas en estado *Pendiente*. El CU finaliza.
8. Si el aval tiene un reclamo *Vigente* y no existe cuota en mora, entonces el sistema coloca el reclamo en estado *Cerrado*.

**Flujos alternativos**

4.1. Si no existe cuota en estado *Pendiente*, sl sistema cancela el desbloqueo de fondos de cuota y no actualiza ninguna cuota.<br>
7.1. El sistema conserva el aval en estado *Vigente* porque aún quedan cuotas por pagar.

**Excepciones**

2.1. El sistema cancela el desbloqueo de fondos de cuota porque no es ejecutado por el *Solicitante*. El CU finaliza.<br>

### Reclamar reintegro por morosidad

**Actor**: Comerciante<br>
**Precondición**: El aval debe estar en estado *Vigente*. El aval no debe tener un reclamo en estado *Vigente*. La fecha actual debe ser mayor a la fecha de vencimiento de la primera cuota *Pendiente*.<br>
**Disparador**: El usuario presiona el botón *Reclamar reintegro* desde la visualización del aval.<br>
**Flujo principal**

1. El usuario presiona el botón *Reclamar reintegro* desde la visualización del aval.
2. El sistema verifica que el desbloqueo se realice con la cuenta del usuario *Comerciante*.
3. El sistema crea el reclamo en estado *Vigente*. El CU finaliza.

### Reintegro por morosidad

**Actor**: Avaldao<br>
**Precondición**: El aval debe estar en estado *Vigente*. El aval debe tener un reclamo en estado *Vigente*. La fecha actual debe ser mayor a la fecha de vencimiento de la primera cuota *Pendiente*.<br>
**Disparador**: El usuario presiona el botón *Reintegrar aval* desde la visualización del aval.<br>
**Flujo principal**

1. El usuario presiona el botón *Reintegrar aval* desde la visualización del aval.
2. El sistema verifica que el reintegro se realice con la cuenta del usuario *Avaldao*.
3. El sistema reintegra al comerciante todas las cuotas en estado *Pendiente* que han venicido.
4. Se cierra el reclamo *Vigente*.
5. El CU finaliza.

**Flujos alternativos**

5.1. El sistema coloca el aval en estado *Finalizado* si el aval no tiene cuotas pendientes. El CU finaliza.<br>

### Ingresar fondos

Como usuario *Inversor* requiero ingresar fondos al sistema para aportar a la constitución del fondo de garantía. La aplicación debe presentar nada más un QR con la dirección pública de la wallet donde transferir fondos para que el usuario pueda realizar la transferencia a través de su wallet (mobile).