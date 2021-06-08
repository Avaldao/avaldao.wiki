# Avaldao

AVALDAO tiene la visión de convertirse en la primera Sociedad de Garantía Recíproca (SGR) descentralizada. Una solución DeFi que otorgue garantías a individuos y microempresas no bancarizadas o sin historial crediticio para que puedan acceder a créditos convenientes, en particular, créditos comerciales. Una solución sin KYC que permita otorgar garantías en función de la reputación y no por su características individuales (género, etnia, situciacion famiiar/social, localización, etc.) y sin colateral (sin contragarantía) que permita a todxs comenzar o volver a comenzar.

**Problema que intenta resolver**

Individuos, familias y microempesas: no acceden al crédito comercial (cuotas) porque no tienen tarjetas de crédito o garantías (Ej recibos de sueldo, titularidad de bienes, etc.)
Comercios: tienen opciones de financiación pero necesitan garantías cuando son personas sin antedecentes en su comercio o no pueden presentar una garantía.
Donantes: quieren apalancamiento, transparencia y sostenibilidad.

Oportunidades que se quieren aprovechar:

- CERCANIA: Llegar a todos lados y cerca de las personas: los comercios están en todos los barrios y todos los parajes rurales. Estos pueden ser intermediarios financieros claves para llegar a toda la población hoy excluida del crédito.
- PARTIR DE LO QUE YA EXISTE: Las PyMEs de comercio, con sus opciones de financiación, y soportarse sobre las herramientas personales y los medios de pagos que hoy ya las personas usan: el efectivo, las tarjetas de débito. Además el crédito comercial es un instrumento financiero de fácil entendimiento y con menos fricciones.
- APALANCAMIENTO: posibilidad de apalancarse sobre las alternativas financieras que ya tienen los comercios y sus posibilidades de financiarse en el sistema bancario tradicional.

## Alcance

La solución tendrá tres componentes: i) un contrato de garantía que conecte las partes con el Fondo de Garantía; ii) un sistema de reputación; iii) un tokenomic que permita generar los incentivos y desincentivos a los usurios (socios) y a los inversores (socios protectores).

En esta primera fase se prevé la construcción de un primer MVP que funcionalice el componente (i) que tendrá: a) un proceso de onboarding y aprobación del Socio Solicitante de Avales; b) un proceso de generación y firmas del Contrato de Garantía ; c) un smart contract que conecte el contrato de garantía con el Fondo de Garantía.

## Análisis

### Actores

![Actores](images/actores.png)

### Casos de uso

![Casos de uso](images/casos-de-uso.png)

### Procesos

#### Proceso de avalado

![Proceso de avalado](images/proceso-de-avalado.png)

- **Solitar aval**: se describe el proyecto, a quién se va a beneficiar, por qué se requiere un aval, qué se requiere adquirir, montos estimados, etc.
- **Evaluar solicitud de aval**: se evalúa si la solitud de aval es apta para el sistema.
- **Rechazar solicitud de aval**: la solicitud es rechazada y por lo tanto es descartada.
- **Aceptar solicitud de aval**: la solicitud es aceptada y se habilita el aval para ser completado.
- **Completar aval**: el aval es completado con las direcciones públicas de los usuarios *Comerciante* y *Avalado*.
- **Firmar conformidad de aval**: los usuarios *Comerciante*, *Avalado* y *Avaldao* (en última instancia) firman con sus claves privadas el aval completado. Con la firma de los 3 usuarios se bloquea el monto del aval en el fondo de garantía.

#### Proceso de pago

![Proceso de pago](images/proceso-de-pago.png)

- **Informar pago**: el *Avalado* informa un pago sobre un aval. EL pago desbloquea el monto desde el fondo de garantía.

#### Proceso de reclamo de reintegro por morocidad

![Proceso de reclamo de reintegro por morocidad](images/proceso-de-reclamo-de-reintegro-por-morocidad.png)

- **Reclamar reintegro por morocidad**: el *Comerciante* inicia el reclamo de reintegro por morocidad al no recibir el pago por parte del *Avalado* de un aval.
- **Verificar incumplimiento de pago**: el *Solicitante* evalúa el caso y verifica si efectivamente el *Avalado* ha incumplido el pago.
- **Rechazar reclamo de pago**: el reclamo es rechazada y por lo tanto es descartado.
- **Aceptar reclamo de pago**: el reclamo es aceptado y se habilita el reintegro para que se lleve a cabo.
- **Ejecutar reintegro por morocidad**: con la firma de *Avaldao* se ejecuta el reintegro reclamado. El monto es tomado desde el fondo de garantía y enviado a la cuenta del *Comerciante*.

### Máquinas de estado

Máquina de estado de *Aval*.

![Máquina de estado Aval](images/maquina-de-estado-aval.png)

Máquina de estado de *Reclamo*.

![Máquina de estado Reclamo](images/maquina-de-estado-reclamo.png)