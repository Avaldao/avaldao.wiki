# Videos

## Registración de usuario

Cualquier usuario que utilice la aplicación de Avaldao puede registrarse en la plataforma con su billetera crypto.

Esto permitirá que el usuario pueda acceder a ciertas funcionalidades de la plataforma una vez que un administrador eleve sus privilegios.

Para registrarse el usuario debe conectar su billetera, en este caso usamos MetaMask. 

Luego debe presionar sobre la opción "Registrarse" y completar los datos del formulario como son el nombre, email y URL de una red social que identifique al usuario. También puede seleccionar una imagen para su perfil.

Para finalizar, el usuario debe presionar el botón "Guardar" y firmar el mensaje en la billetera crypto.

[![1- Registración de usuario](https://img.youtube.com/vi/oGNy-lfodzk/0.jpg)](https://www.youtube.com/watch?v=oGNy-lfodzk)

## Administración de usuario

Un usuario con permisos de administración puede configurar los roles de los usuarios registrados en el sistema.

Para ello, se debe acceder a la opción "Usuarios" del menú principal.

Vamos a configurar este usuario con el rol "Solicitante" para que pueda realizar solicitudes de aval en la plataforma de Avaldao.

Seleccionamos el rol y presionamos "Guardar". Como el rol debe almacenarse en la blockchain, la aplicación solicita que firmemos la transacción con la billetera del usuario administrador.

[![2- Administración de usuario](https://img.youtube.com/vi/v_NmeJwtnqo/0.jpg)](https://www.youtube.com/watch?v=v_NmeJwtnqo)

## Solicitud de aval

Un usuario con rol de "Solicitante" puede realizar la solicitud de un aval en la plataforma de Avaldao.

Para ello debe presionar la opción "Mis avales" del menú principal y luego presionar el botón "Solicitar aval".

El usuario debe completar los datos del formulario de solicitud del aval. EL nombre del proyecto. Cuál es el objetivo del proyecto. Los bienes que se adquieren con el proyecto. Cuántos beneficarios tiene el proyecto. El monto necesario para la adquisición de los bienes y la cantidad de cuotas del aval.

Por último deben completarse las direcciones de las billeteras de los usuarios que intervienen en el aval. La dirección del usuario solicitante es la dirección del usuario autenticado. La dirección del usuario Avaldao es cargada por defecto pero puede modificarse por otra. Las direcciones de los usuarios Comerciante y Avalado deben cargarse manualmente.

Una vez creada la solicitud del aval, está lista para que el usuario Avaldao acepta o rechace dicha solicitud. 

[![3- Solicitud de aval](https://img.youtube.com/vi/738RXqQ5cfk/0.jpg)](https://www.youtube.com/watch?v=738RXqQ5cfk)

## Aceptar aval

Un usuario con rol de "Avaldao" puede aceptar o rechazar los avales en los cuales participa.

Para ello debe presionar la opción "Mis avales" del menú principal. Visualizar el aval y presionar el botón "Aceptar".

Esta operación almacena el aval en la blockchain de RSK, por lo que es necesario que el usuario firme la transacción con su billetera.

[![4- Aceptar aval](https://img.youtube.com/vi/JO_zJjNBR04/0.jpg)](https://www.youtube.com/watch?v=JO_zJjNBR04)

## Firma múltiple del aval

Una vez aceptado el aval, es necesario que todos los usuarios involucrados firmen la conformidad del aval.

En este caso vemos que el aval ya ha sido firmado por los usuario Solicitante, Comerciante y Avalado. Resta la firma del usuario Avaldao.

El usuario Avaldao firma el aval offchain, y como segundo paso confirma la transacción de firma múltiple en la blockchain de RSK. Esta transacción validará que todos los usuarios hayan firmado la conformidad del aval.

En este punto el aval entra en vigencia.

[![5- Firma múltiple del aval](https://img.youtube.com/vi/EMHrzN0jJE4/0.jpg)](https://www.youtube.com/watch?v=EMHrzN0jJE4)

## Desbloqueo manual de cuota

Mes a mes los fondos correspondientes a una cuota vencida y sin reclamos son desbloqueados del aval automáticamente y devueltos al fondo común de la plataforma de Avaldao.

Esta acción puede realizarse también manualmente por el Solcitante si el Avalado ha pagado el monto de la cuota.

La cuota pasa a estado "Garantía cancelada" porque los fondos son devueltos al fondo común y no son enviados a la billetera del Comerciante.

[![6- Desbloqueo manual de cuota](https://img.youtube.com/vi/7c_6aSs8JJY/0.jpg)](https://www.youtube.com/watch?v=7c_6aSs8JJY)

## Reclamo de garantía

Supongamos que el usuario Avalado no ha pagado una cuota vencida del aval y que el Comerciante decide iniciar un relamo por la garantía de dicho pago.

En este caso, el usuario Comerciante puede dirigirse al aval e iniciar el reclamo de la garantía de todas las cuotas vencida e impagas.

Como se visualiza, el reclamo ha sido creado y el Solicitante debe decidir si ejecuta o no la garantía.

[![7- Reclamo de garantía](https://img.youtube.com/vi/PkDrewvraMI/0.jpg)](https://www.youtube.com/watch?v=PkDrewvraMI)

## Ejecución de la garantía

El usuario Solicitante debe resolver el reclamo del Comerciante por el incumplimiento de pago del Avalado.

Para ello debe dirigirse al aval y ejecutar la garantía del mismo.

Como se observa, las cuotas que estaban vencidas e impagas pasaron al estado Garantía ejecutada porque sus fondos fueron enviados a la billetera del usuario Comerciante.

[![8- Ejecución de la garantía](https://img.youtube.com/vi/AZ8Q8UiDKl0/0.jpg)](https://www.youtube.com/watch?v=AZ8Q8UiDKl0)