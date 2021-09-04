# Análisis

Aquí se especifican los actores intervinientes en el sistema, los principales casos de uso y procesos llevados a cabo en la plataforma.

## Actores

![Actores](images/actores.svg)

## Casos de uso

![Casos de uso](images/casos-de-uso.svg)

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
7. El sistema almacena el contrato de aval con los datos cargados en la blockchain, colocándolo en estado *Completado*. El CU finaliza. 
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

### Ingresar fondos

Como usuario *Inversor* requiero ingresar fondos al sistema para aportar a la constitución del fondo de garantía. La aplicación debe presentar nada más un QR con la dirección pública de la wallet donde transferir fondos para que usuario pueda realizar la transferencia a través de su wallet (mobile).