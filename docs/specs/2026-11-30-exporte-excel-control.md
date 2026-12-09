# Exporte a Excel desde Control de Gestión

> Spec funcional · CRM CETA Armotor · 2026-11-30 · Estado: Aprobada (Pablo, 09/12)

## 1. Overview

Control de Gestión tendrá un botón **"Exportar Excel"** que descarga un
archivo .xlsx con las gestiones que se están viendo en pantalla: una fila por
gestión, respetando el rango de fechas y todos los filtros. Además, Control
suma dos filtros nuevos: **tipo de servicio** y **sede**. Así la
coordinación y el analista pueden cruzar la gestión del CETA con fuentes
externas (encuestas de la marca, facturación, bases) sin pedirle el dato a
nadie.

## 2. Usuarios Objetivo

- **Administrador, coordinador y analista:** ven el botón y descargan el
  archivo.
- **Asesor CC y asesor digital:** no ven el botón. Los filtros nuevos sí les
  sirven para mirar sus propias gestiones en pantalla.
- Volumen esperado: de 2 a 10 descargas por semana, normalmente de un mes y
  un tipo de servicio (de decenas a unos cientos de filas).

## 3. Contexto del Problema

Hoy, para saber qué pasó con un grupo de casos (por ejemplo, las 26 placas
cargadas como "Encuesta marca" el 26/11) hay que pedirle a soporte una
consulta a la base de datos y esperar el archivo. Eso retrasa el análisis,
crea dependencia y hace que cada cruce (encuestas KIA, efectividad de bases,
garantías) se haga una sola vez y no se repita cuando llegan datos nuevos.

## 4. Alcance

**Incluye:**
- Botón "Exportar Excel" en Control de Gestión para los tres roles
  autorizados.
- Filtros nuevos en Control: tipo de servicio (uno o todos) y sede. Afectan
  también lo que se ve en pantalla, no solo el archivo.
- El archivo trae exactamente las gestiones que muestra la tabla con los
  filtros activos (rango de fechas, asesor, origen, resultado, tipo de
  servicio, sede).
- Columnas: fecha y hora de radicado, fecha y hora de la última gestión,
  origen, tipo de servicio, resultado, placa, cliente, teléfono, sede,
  asesor CETA, marca y modelo, km, fecha y hora de cita, asesor de taller,
  We Go (sí/no, fecha, hora), observación y nota del solicitante.
- Nombre del archivo con el rango y el tipo de servicio, por ejemplo
  `CETA_gestiones_2026-11-01_a_2026-11-30_Encuesta-marca.xlsx`.
- Filtros activados en el Excel, columnas con ancho legible y fechas con
  formato de fecha (para poder ordenar y filtrar).

**No incluye (por ahora):**
- Exportes de más de 2.000 gestiones en un solo rango (si se necesita, se
  evalúa generarlo en el servidor).
- Una fila por placa o resumen: se arma en Excel a partir del detalle.
- El historial completo de cada caso (todos los cambios internos).
- Exporte para asesores.

## 5. Comportamiento Esperado

**Flujo principal: exportar las encuestas del mes**
1. Joseth abre Control de Gestión y elige el rango del 01/11 al 30/11.
2. En "Tipo de servicio" elige "Encuesta marca". La tabla y los indicadores
   se ajustan a esos casos.
3. Hace clic en "Exportar Excel".
4. Se descarga `CETA_gestiones_2026-11-01_a_2026-11-30_Encuesta-marca.xlsx`
   con una fila por gestión: 28 filas, igual que la tabla.
5. Abre el archivo y lo cruza por placa con el exporte de la marca.

**Flujo alterno: todos los tipos y una sede**
1. El coordinador deja "Tipo de servicio: Todos" y elige "Sede: Pereira".
2. Exporta: el archivo trae todas las gestiones de Pereira en el rango.

**Flujo alterno: rango muy grande**
1. Alguien elige seis meses y el rango pasa de 2.000 gestiones.
2. La tabla avisa "El rango tiene más de 2.000 gestiones; acórtalo para
   verlas todas" y el botón exporta lo que está cargado, con el mismo aviso
   antes de descargar.

**Flujo alterno: nada que exportar**
1. Los filtros no dejan ninguna gestión.
2. El botón muestra "No hay gestiones con estos filtros" y no descarga un
   archivo vacío.

**Criterio de éxito (prueba de Pablo):**
1. Filtrar noviembre + "Encuesta marca", exportar: el archivo tiene las
   mismas filas que la tabla y las placas del cruce de hoy.
2. Cambiar a "Sede: Manizales": la tabla y el archivo cambian igual.
3. Abrir el archivo: tildes y ñ bien, fechas como fechas y filtros activos.
4. Entrar como asesor CC: el botón no aparece.

## 6. Posibles Errores y Mitigación

| Situación | Qué ve el usuario | Mitigación |
|---|---|---|
| El rango aún está cargando | "Espera a que termine de cargar el rango" | El botón se habilita cuando la consulta del rango termina |
| Falla la consulta del rango | El aviso actual de Control; el exporte incluye solo lo ya cargado y lo advierte | No se exporta sin avisar que los datos están incompletos |
| No carga la librería de Excel (sin internet o CDN caído) | "No se pudo generar el Excel, intenta de nuevo" | Se carga solo al primer clic y se reintenta en el siguiente |
| Más de 2.000 gestiones en el rango | Aviso de rango incompleto antes de descargar | Acortar el rango |
| Usuario sin permiso | No ve el botón | Permiso por rol en pantalla; los datos ya están limitados por las reglas de acceso de la base |
| Tipo de servicio escrito distinto en una carga masiva ("encuesta marca") | Aparece agrupado con el tipo correcto | El filtro compara sin distinguir mayúsculas ni espacios |
| Datos viejos en pantalla | El archivo trae lo mismo que la tabla | El botón "Actualizar" de Control refresca antes de exportar |

> Nota técnica: usa el permiso existente `exportar` (administrador,
> coordinador, analista) de `DATA.permisos`; librería SheetJS 0.18.5 por
> cdnjs cargada al primer uso (la versión libre no aplica negrilla a los
> encabezados); sin cambios en Supabase.
