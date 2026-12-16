# transacciones-sapi-sys

System API que consulta las transacciones de recarga almacenadas en MySQL y entrega resultados paginados a `recargas-recon-papi`.

## 1. Requisitos

- Anypoint Studio con Mule Runtime **4.11.0 EE**.
- JDK **17**.
- Maven.
- MySQL iniciado y accesible.
- Base de datos `recargas` y tabla `transaccion_recarga` cargada con datos.
- Permisos de lectura para el usuario de conexión.
- Configuración de variables ${mule.env} y ${mule.key}

## 2. Configuración local

Valores de conexión de referencia:

```yaml
transacciones:
  host: "localhost"
  port: "8081"
  path: "/api/transacciones"
```


En el proyecto, verificar:
- Configuración del listener HTTP.
- Configuración del conector DB/MySQL.
- Driver JDBC y URL de conexión.
- Archivo de propiedades de entorno cargado por la aplicación.

## 3. Endpoint

| Método | Ruta local de referencia | Función |
|---|---|---|
| GET | `http://localhost:8081/api/transacciones` | Consulta transacciones por proveedor y fecha con paginación. |

Parámetros utilizados por PAPI:
- `proveedor`
- `fecha`
- `page`
- `pageSize`

Ejemplo ilustrativo:

```http
GET http://localhost:8081/api/transacciones?proveedor=ATT&fecha=2026-11-29&page=1&pageSize=1000
```

La respuesta incluye:
- `data`: transacciones de la página.
- `pagination.page`
- `pagination.pageSize`
- `pagination.total`
- `pagination.totalPages`

Consultar el RAML publicado en Exchange para el contrato completo y los campos exactos.

## 4. Regla de fecha y zona horaria

El filtro representa el día calendario solicitado en `America/Mexico_City` y lo convierte al intervalo UTC para consultar la base de datos. La prueba documentada para el 29 de noviembre de 2026 utilizó:

- Inicio UTC: `2026-11-29T06:00:00Z`
- Fin UTC exclusivo: `2026-11-30T06:00:00Z`


## 5. Ejecución desde Anypoint Studio

1. Importar el proyecto.
2. Asociar Mule Runtime 4.11.0 EE.
3. Configurar JDK 17.
4. Verificar MySQL y las propiedades JDBC.
5. Ejecutar **Run As → Mule Application**.
6. Confirmar que el listener inició en el puerto `8081`.

## 6. Ejecución de pruebas

Desde la raíz del proyecto:

```bash
mvn clean test "-Dmule.env=local" "-Dmule.key={key}"
```

Revisar el resultado de MUnit y el reporte de cobertura. Si falla la conexión DB, verificar host, puerto, nombre de base, usuario, contraseña y permisos.

## 7. Integración con PAPI

PAPI debe apuntar al host y puerto de esta API. En local, el host de referencia es `localhost` y el puerto `8081`. En un entorno distribuido/cloud, sustituir `localhost` por la dirección DNS o URL accesible desde PAPI.

PAPI envía el header `x-correlation-id`; esta API debe conservarlo en sus logs.

## 8. Logs y protección de datos

Los logs de consulta deben incluir evento, `correlationId`, proveedor, fecha, página, tamaño de página y conteos. No imprimir el payload completo ni el MSISDN completo. Los datos de transacción se devuelven al consumidor autorizado mediante el endpoint, no deben exponerse en logs.
