## 3.1.1 Registro de visitante  
|Identificador|RF001|  
|------|------|  
|Nombre|Registro de visitante|  
|Descripción|El sistema debe permitir registrar visitantes capturando nombre completo, documento de identidad, fotografía y hora de ingreso.|  
|Módulo|Visitantes|  
|Criterios de aceptación|  
||1. El formulario debe permitir ingresar los datos básicos del visitante.|  
||2. El sistema debe almacenar el registro en la base de datos.|  
||3. Debe mostrarse un mensaje de confirmación al completar el registro.|  

---

## 3.1.2 Asignación de residente a visitar  
|Identificador|RF002|  
|------|------|  
|Nombre|Asignar residente a visitar|  
|Descripción|El sistema debe solicitar el nombre del residente o empleado que el visitante desea visitar y su ubicación en el edificio.|  
|Módulo|Visitantes|  
|Criterios de aceptación|  
||1. El sistema debe permitir buscar residentes registrados.|  
||2. El campo de ubicación debe llenarse automáticamente según el residente seleccionado.|  
||3. Debe mostrarse una alerta si el residente no se encuentra disponible.|  

---

## 3.1.3 Generación de código único de visita  
|Identificador|RF003|  
|------|------|  
|Nombre|Generar código de visita|  
|Descripción|El sistema debe generar un código único de visita para cada registro realizado.|  
|Módulo|Visitantes|  
|Criterios de aceptación|  
||1. El código debe ser irrepetible y autogenerado por el sistema.|  
||2. El código debe mostrarse al guardia y al visitante al finalizar el registro.|  
||3. El código debe permitir identificar fácilmente el historial de la visita.|  

---

## 3.1.4 Registro de salida de visitante  
|Identificador|RF004|  
|------|------|  
|Nombre|Registrar salida del visitante|  
|Descripción|El sistema debe permitir registrar la salida del visitante y calcular el tiempo total de permanencia dentro del edificio.|  
|Módulo|Visitantes|  
|Criterios de aceptación|  
||1. Debe registrarse automáticamente la hora de salida.|  
||2. El sistema debe calcular el tiempo total de la visita.|  
||3. Se debe actualizar el estado del visitante a "fuera del edificio".|  

---

## 3.1.5 Consulta de visitantes activos  
|Identificador|RF005|  
|------|------|  
|Nombre|Ver visitantes activos|  
|Descripción|El sistema debe mostrar un listado de los visitantes que actualmente se encuentran dentro del edificio.|  
|Módulo|Visitantes|  
|Criterios de aceptación|  
||1. La lista debe actualizarse en tiempo real.|  
||2. Debe incluir nombre, documento y hora de ingreso.|  
||3. El guardia debe poder filtrar por nombre o documento.|  

---

## 3.1.6 Historial de visitas  
|Identificador|RF006|  
|------|------|  
|Nombre|Historial de visitas|  
|Descripción|El sistema debe mantener un historial completo de todas las visitas realizadas al edificio.|  
|Módulo|Visitantes|  
|Criterios de aceptación|  
||1. El historial debe incluir nombre, fecha, hora de ingreso y salida.|  
||2. El sistema debe permitir filtrar por fecha o residente.|  
||3. Los registros deben poder exportarse a reportes.|  

---

## 3.1.7 Generación de reportes diarios  
|Identificador|RF007|  
|------|------|  
|Nombre|Generar reporte diario de visitas|  
|Descripción|El sistema debe generar un reporte diario con totales de visitantes y detalles de las visitas realizadas.|  
|Módulo|Reportes|  
|Criterios de aceptación|  
||1. El reporte debe incluir totales por hora y por residente.|  
||2. El usuario debe poder seleccionar la fecha.|  
||3. El reporte debe poder exportarse a PDF y Excel.|  

---

## 3.1.8 Reporte de accesos por residente  
|Identificador|RF008|  
|------|------|  
|Nombre|Generar reporte de accesos de residentes|  
|Descripción|El sistema debe generar reportes de accesos de los residentes con la información de fecha y hora.|  
|Módulo|Reportes|  
|Criterios de aceptación|  
||1. El reporte debe permitir filtrar por rango de fechas.|  
||2. El reporte debe mostrar los residentes activos e inactivos.|  
||3. Debe poder exportarse a formato PDF o Excel.|  

---

## 3.1.9 Inicio de sesión  
|Identificador|RF009|  
|------|------|  
|Nombre|Autenticación de usuarios|  
|Descripción|El sistema debe requerir autenticación de usuario y contraseña para acceder a las funcionalidades del sistema.|  
|Módulo|Administración|  
|Criterios de aceptación|  
||1. El sistema debe validar credenciales antes de ingresar.|  
||2. Los mensajes de error deben ser claros.|  
||3. Debe existir un mecanismo para recuperación de contraseña.|  

---

## 3.1.10 Control de roles y permisos  
|Identificador|RF010|  
|------|------|  
|Nombre|Gestión de roles y permisos|  
|Descripción|El sistema debe permitir diferentes niveles de acceso: Administrador, Guardia y Residente.|  
|Módulo|Administración|  
|Criterios de aceptación|  
||1. Cada rol debe tener acceso solo a las funciones asignadas.|  
||2. El sistema debe impedir el acceso no autorizado.|  
||3. Los roles deben poder modificarse por un administrador.|  

---

## 3.1.11 Registro de auditoría  
|Identificador|RF011|  
|------|------|  
|Nombre|Registro de auditoría del sistema|  
|Descripción|El sistema debe mantener un registro de todas las acciones realizadas por los usuarios para control interno.|  
|Módulo|Administración|  
|Criterios de aceptación|  
||1. Cada acción debe registrar usuario, fecha y hora.|  
||2. El administrador debe poder consultar las acciones registradas.|  
||3. Los datos deben ser inalterables una vez registrados.|  

---

## 3.1.12 Administración de ubicaciones del edificio  
|Identificador|RF012|  
|------|------|  
|Nombre|Administrar ubicaciones|  
|Descripción|El sistema debe permitir administrar el catálogo de ubicaciones del edificio, incluyendo pisos, oficinas y apartamentos.|  
|Módulo|Administración|  
|Criterios de aceptación|  
||1. El administrador debe poder agregar, editar y eliminar ubicaciones.|  
||2. El sistema debe validar que no existan duplicados.|  
||3. Las ubicaciones deben mostrarse ordenadas alfabéticamente.|  
