## Escenarios de Calidad del Sistema de Control de Acceso y Visitas

| ID | Atributo de Calidad | Escenario | Estímulo | Respuesta Esperada |
|----|----------------------|------------|-----------|--------------------|
| EC-01 | Usabilidad | Registro de visitantes | Un guardia intenta registrar un nuevo visitante. | El sistema debe permitir completar el registro en menos de 3 pasos, con campos obligatorios claramente identificados y mensajes de validación. |
| EC-02 | Usabilidad | Inicio de sesión | Un usuario (administrador o residente) intenta iniciar sesión. | La interfaz debe mostrar mensajes claros en caso de error e indicar el campo incorrecto. |
| EC-03 | Rendimiento | Consulta de historial | Un administrador solicita un historial de visitas filtrado por fecha. | El sistema debe mostrar los resultados en menos de 2 segundos. |
| EC-04 | Seguridad | Intentos de inicio de sesión fallidos | Un usuario ingresa una contraseña incorrecta más de 5 veces. | La cuenta se bloquea temporalmente y se muestra un mensaje informativo al usuario. |
| EC-05 | Seguridad | Almacenamiento de contraseñas | Se guardan credenciales en la base de datos. | Las contraseñas deben almacenarse en formato encriptado (hash seguro). |
| EC-06 | Compatibilidad | Acceso desde distintos navegadores | Un usuario accede al sistema desde Chrome, Firefox o Edge. | El sistema debe mostrar la interfaz correctamente y mantener la funcionalidad completa. |
| EC-07 | Usabilidad | Navegación del sistema | Un residente usa la plataforma por primera vez. | Debe comprender las funciones básicas sin ayuda adicional o capacitación extensa. |
| EC-08 | Disponibilidad | Acceso concurrente | Múltiples usuarios acceden al sistema al mismo tiempo. | El sistema debe mantener su rendimiento sin bloqueos ni errores de conexión. |
| EC-09 | Mantenibilidad | Actualización de módulos | Se agrega una nueva funcionalidad al sistema (por ejemplo, nuevo tipo de reporte). | El código debe permitir incorporar cambios sin afectar otros módulos. |
| EC-10 | Seguridad | Registro de auditoría | Un administrador revisa el historial de acciones realizadas. | El sistema debe registrar y mostrar cada acción con usuario, fecha y hora. |
| EC-11 | Rendimiento | Registro de entrada/salida | Un visitante es registrado a la entrada del edificio. | El registro debe completarse y guardarse en menos de 3 segundos. |
| EC-12 | Usabilidad | Reportes exportables | Un administrador exporta un reporte en PDF o Excel. | El sistema debe generar el archivo correctamente y mostrar mensaje de confirmación. |
| EC-13 | Fiabilidad | Fallo del sistema durante registro | Ocurre una caída temporal del sistema durante el registro de un visitante. | Los datos deben mantenerse guardados parcialmente y permitir reanudar la operación sin pérdida significativa. |
| EC-14 | Portabilidad | Cambio de entorno de ejecución | Se migra el sistema a un nuevo servidor o sistema operativo. | La aplicación debe funcionar correctamente sin modificaciones de código. |
| EC-15 | Seguridad | Acceso según roles | Un guardia intenta acceder a un módulo restringido. | El sistema debe denegar el acceso y mostrar mensaje “Permisos insuficientes”. |
