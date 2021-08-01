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
7. El sistema almacena el contrato de aval con los datos cargados en la blockchain. El CU finaliza. 

**Flujos alternativos**

4.1. El sistema detecta que los datos ingresados son incorrectos y advierte del error.<br>

**Excepciones**

3.1. El usuario presiona el botón *Cancelar*. El CU finaliza.<br>
6.1. El usuario rechaza la firma de la operación. El CU finaliza.<br>
7.1. El sistema no puede confirmar la transacción en la blockchain. El CU finaliza.<br>

### Ingresar fondos

Como usuario *Inversor* requiero ingresar fondos al sistema para aportar a la constitución del fondo de garantía. La aplicación debe presentar nada más un QR con la dirección pública de la wallet donde transferir fondos para que usuario pueda realizar la transferencia a través de su wallet (mobile).