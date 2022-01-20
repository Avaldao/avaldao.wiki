# Etapa 2: Reputación

En este apartado se detallan los aspectos de análisis y diseño de la segunda etapa del proyecto, la cual consta de integrar el sistema de *Avaldao* con un *Sistema de Reputación de Confianza Crediticia*.

## DEMANDA

AVALDAO para avanzar hacia un proceso de descentralización requiere que tanto los Avalados como los Comercios tengan construidos una reputación sobre su identidad a fin de que se puedan entregar Avales sin la necesidad de una intermediación portadora de conocimiento de las partes intervinientes.

Un *Sistema de Reputación de Confianza Crediticia* debería permitir no solamente contener antecedentes financieros sino también la posibilidad de acumular reputación de otra índole, por ejemplo, de conocimientos adquiridos (Ej. asistencia/aprobación a cursos de educación financiera) o de prácticas / tecnologías productivas aplicadas en su negocio. Esto último es muy relevante en producciones agrícolas expuestas a los riesgos climáticos. Las personas podrían acumular información, por ejemplo contar con sistemas de riego o con seguros climáticos y por lo tanto mostrar que su exposición al riesgo climático es menor, limitando el riesgo de insolvencia.

## PRINCIPIOS

AVALDAO reconoce que los individuos sean los únicos dueños de su identidad, teniendo el control sobre cómo se comparten y utilizan sus datos personales.

Por esto, el Sistema Reputacional que utilice AVALDAO deberá cumplir los [10 principios](http://www.lifewithalacrity.com/2016/04/the-path-to-self-soverereign-identity.html) para la Identidad auto-soberana ([Self-sovereign identity](https://en.wikipedia.org/wiki/Self-sovereign_identity)).

## ANTECEDENTE

Se partirá desde la solución desarrollada por [DiDi](https://didi.org.ar) considerando su cumplimiento a los principios de Identidad auto-soberana, su estado de madurez y [documentación](https://docs.didi.org.ar), así como los resultados de pre-evaluaciones con la [comunidad](https://proyectodidi.medium.com/identidad-digital-y-tecnolog%C3%ADas-descentralizadas-en-el-5to-encuentro-mundial-del-gran-chaco-fcedf3977ef5) y pre-evaluaciones en proyectos de [aplicación de la solución al sector rural](https://proyectodidi.medium.com/identidad-digital-resiliencia-clim%C3%A1tica-y-acceso-al-cr%C3%A9dito-proyecto-de-inclusi%C3%B3n-financiera-de-6c28cbf79ac).

Esta *Etapa 2* marca una transición desde la centralización hacia la descentralización, tanto por la posibilidad que brinda de la prueba de cumplimiento de pago del Avalado, como de prescindir del Solicitante al poderse basar en la "prueba de reputación" una vez que los individuos hayan podido acuñar antecedentes suficientes.

En la primer etapa es el *Solicitante* quien obra de nexo y aporta el conocimiento de las partes, del *Avalado* y el *Comerciante*, mientras que en esta etapa es el mismo Avalado quien construye su reputación de pago.

Los issues de esta etapa se encuentran registrados en el [Milestone Etapa 2: Reputación](https://github.com/ACDI-Argentina/avaldao/milestone/7).

> Esta documentación se encuentra temporalmente apartada de la documentación principal y se irá uniendo a la misma en cuanto se tengan definiciones más concretas.

## REQUERIMIENTOS

Además de las funcionalidades ya existentes en la aplicación [AiDi](https://play.google.com/store/apps/details?id=com.aidi&hl=en&gl=US), se requieren las siguientes adaptaciones:

-	Posibilidad de crear una reputación con antecedentes financieros y no financieros, en particular aquellos relacionados con la resiliencia económica de los Avalados orientado a las poblaciones rurales.
-	Otorgamiento de Credenciales de cumplimiento de pago de cuotas
-	Publicación de ofrecimientos de financiación avaladas
-	Garantizar una Base de Datos distribuida
-	Firma de Smart Contract (firma de los contratos de Aval)
-	Re-branding 

## Análisis

En esta etapa se requiere de la construcción de un *Sistema de Reputación de Confianza Crediticia* del usuario Avalado. El contexto de este sistema se visualiza a continuación.

![Contexto](etapa2/images/contexto.svg)

La credencial verificable puede ser de diferentes tipos. Un tipo de credencial es aquella que comprueba que el Avalado ha pagado una cuota de un aval. Otros tipos de credenciales se irán incorporando al sistema.

El Avalado realiza una solicitud de credencial de cumplimiento de pago y el Comerciante emite una credencial verificable sobre el pago de una cuota del Avalado. Esta credencial verificable es recibida por el usuario Avalado y le sirve para construir su reputación crediticia, útil para presentarla como prueba de cumplimiento de pago ante otros comerciantes.

### Casos de uso

Los casos de uso más relevantes del *Sistema de Reputación de Confianza Crediticia* son los que se muestran en el siguiente diagrama:

![Casos de uso](etapa2/images/casos-de-uso.svg)

A continuación se enumeran los casos de uso con un nivel de detalle alto ya que no se cuenta actualmente con una solución de integración con DIDI.

#### Solicitar credencial verificable de pago de cuota

**Actor**: Avalado<br>
**Precondición**: El usuario Avalado pagó la cuota (por fuera del sistema).<br>
**Disparador**: El usuario presiona el botón *Solicitar credencial de pago*.<br>

**Flujo principal**

1. El sistema presenta un formulario (autocompletado si se tienen los datos) para completar con la información de la cuota pagada por el usuario Avalado: DID del usuario, aval, número de cuota, monto y fecha/hora.
2. El usuario presiona el botón *Solicitar*.
3. El sistema valida que los datos ingresados sean correctos.
4. El sistema almacena la solicitud de credencial de pago. El CU finaliza.

#### Emitir credencial verificable de pago de cuota

**Actor**: Comerciante<br>
**Precondición**: El usuario Avalado solicitó la credencial de pago de cuota.<br>
**Disparador**: El usuario presiona el botón *Emitir credencial de pago* sobre una solicitud de credencial de pago.<br>

**Flujo principal**

1. El sistema presenta la opción de *Emitir* o *Rechazar* la credencial de pago.
2. El usuario presiona el botón *Emitir*.
3. El sistema almacena la credencial de pago en el sistema DIDI. El CU finaliza.

**Flujo alternativo**

2.1. El usuario presiona el botón *Rechazar*.<br>
2.2. El sistema coloca a la solicitud de credencial como rechazada. El CU finaliza.

#### Validar credencial verificable

**Actor**: Comerciante<br>
**Precondición**: El usuario Avalado presenta una credencial verificable al Comerciante.<br>
**Disparador**: El usuario presiona el botón *Validar credencial* sobre la presentación de credencial del Avalado.<br>

**Flujo principal**

1. El sistema valida que la credencial verificable haya sido emitida por un emisor válido.
2. El sistema informa al usuario que la credencial es válida. El CU finaliza.

**Flujo alternativo**

2.1. El sistema informa al usuario que la credencial es inválida. El CU finaliza.

### Diseño e implementación

Hay diferentes opciones para integrar Avaldao con DIDI e implementar estos caso de uso, las cuales se listan a continuación. Se asume que la validación de credenciales verificables ya está implementada en AiDi. 

1. El *Avalado* solicita la credencial de pago desde la app [aidi de Avaldao](https://github.com/ACDI-Argentina/avaldao/issues/37) y luego el *Comerciante* acepta la emisión de la credencial desde la misma app.

![Diseño Opción 1](etapa2/images/disenio-opcion-1.svg)

- *Ventajas*: Se utilizaría una única app para el manejo de credenciales.
- *Desventajas*: La app *aidi* [no cuenta con estas funcionalidades](https://docs.didi.org.ar/docs/aidi/aidi-descripcion#%C2%BFqu%C3%A9-se-puede-hacer-con-aidi), por lo que habría que implementarlas; No se cuenta directamente con la información de cuotas para precargar los datos de la credencial de pago (información de Avaldao).

---

2. El *Comerciante* emite la credencial de pago desde la web del emisor de credenciales con una carga manual trás recibir la solicitud desde el Avalado.

![Diseño Opción 2](etapa2/images/disenio-opcion-2.svg)

- *Ventajas*: Con un mismo emisor se podrían generar credenciales desde distintos comerciantes si el emisor lo soporta.
- *Desventajas*: Implica utilizar otro sistema; Se debe analizar si una única instalación de emisor soporta múltiples emisores con usuarios distintos ya que se necesita un emisor por comerciante; No se cuenta directamente con la información de cuotas para precargar los datos de la credencial de pago (información de Avaldao).

---

3.  El *Comerciante* emite la credencial de pago desde la dapp de Avaldao trás recibir la solicitud del *Avalado*, firmando un mensaje off chain con su wallet (EIP-712) que certifica que el Avalado ha pagado la cuota. Dicho mensaje se enviaría a un backend para comprobar que sea el comerciante quien realmente firmó el mensaje y desde allí se conectaría con el API del Emisor para crear la credencial verificable.

![Diseño Opción 3](etapa2/images/disenio-opcion-3.svg)

- *Ventajas*: El usuario continúa utilizando el sistema Avaldao; Se cuenta con la información de cuotas para precargar los datos de la credencial. 
- *Desventajas*: Se debe implementar la funcionalidad.

---