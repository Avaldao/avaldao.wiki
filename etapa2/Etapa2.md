# Etapa 2: Reputación

En este apartado se detallan los aspectos de análisis y diseño de la segunda etapa del proyecto, la cual consta de integrar el sistema de *Avaldao* con un *Sistema Reputacional Crediticio*.

Esta etapa marca una transición desde la centralización hacia la descentralización de la prueba de cumplimiento de pago del Avalado. En la primer etapa es el *Solicitante* quien obra de nexo y garantía del *Avalado* y el *Comerciante*, mientras que en esta etapa es el mismo *Avalado* quien construye su reputación de pago.

Los issues de esta etapa se encuentran registrados en el [Milestone Etapa 2: Reputación](https://github.com/ACDI-Argentina/avaldao/milestone/7).

> Esta documentación se encuentra temporalmente apartada de la documentación principal y se irá uniendo a la misma en cuanto se tengan definiciones más concretas.

## Análisis

En esta etapa se requiere de la construcción de un Sistema Reputacional Crediticio del usuario Avalado. El contexto de este sistema se visualiza a continuación.

![Contexto](etapa2/images/contexto.svg)

El usuario *Comerciante* emite una credencial verificable sobre el pago de una cuota del *Avalado*. Esta credencial verificable es recibida por el usuario *Avalado* y le sirve para construir su reputación crediticia, útil para presentarla como prueba de cumplimiento de pago ante otros comerciantes.

### Casos de uso

Los casos de uso del Sistema Reputacional Crediticio son los que se muestran el siguiente diagrama:

![Casos de uso](etapa2/images/casos-de-uso.svg)

#### Emitir credencial verificable de pago de cuota

**Actor**: Comerciante<br>
**Precondición**: El usuario Avalado pagó la cuota (por fuera del sistema).<br>
**Disparador**: El usuario presiona el botón *Emitir credencial de pago*.<br>
**Flujo principal**

1. El sistema presenta un formulario (autocompletado si se tienen los datos) para completar con la información de la cuota pagada: DID del usuario Avalado, número de cuota, monto y fecha/hora.
2. El usuario presiona el botón *Emitir*.
3. El sistema valida que los datos ingresados sean correctos.
4. El sistema almacena la credencial de pago en el sistema DIDI. El CU finaliza.

##### Diseño e implementación

Hay diferentes opciones para implementar este caso de uso, las cuales se listan a continuación:

1. El *Comerciante* emite la credencial de pago desde la app [aidi de Avaldao](https://github.com/ACDI-Argentina/avaldao/issues/37).

![Diseño Opción 1](etapa2/images/disenio-opcion-1.svg)

- *Ventajas*: Se utilizaría una única app para el manejo de credenciales.
- *Desventajas*: La app *aidi* [no cuenta con esta funcionalidad](https://docs.didi.org.ar/docs/aidi/aidi-descripcion#%C2%BFqu%C3%A9-se-puede-hacer-con-aidi), por lo que habría que implementarla; No se cuenta con la información de cuotas para precargar los datos de la credencial.

---

2. El *Comerciante* emite la credencial de pago desde la web del emisor de credenciales con una carga manual.

![Diseño Opción 2](etapa2/images/disenio-opcion-2.svg)

- *Ventajas*: No se deberían implementar nuevas funcionalidades.
- *Desventajas*: Implica utilizar otro sistema; Se debe analizar si una única instalación de emisor soporta múltiples emisores con usuarios distintos ya que se necesita un emisor por comerciante; No se cuenta con la información de cuotas para precargar los datos de la credencial.

---

3.  El *Comerciante* emite la credencial de pago desde la dapp de Avaldao firmando un mensaje off chain con su wallet (EIP-712) que certifica que el Avalado ha pagado la cuota. Dicho mensaje se enviaría a un backend para comprobar que sea el comerciante quien realmente firmó el mensaje y desde allí se conectaría con el API del Emisor para crear la credencial verificable.

![Diseño Opción 3](etapa2/images/disenio-opcion-3.svg)

- *Ventajas*: El usuario continúa utilizando el sistema Avaldao; Se cuenta con la información de cuotas para precargar los datos de la credencial. 
- *Desventajas*: Se debe implementar la funcionalidad.

---