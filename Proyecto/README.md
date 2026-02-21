# Spring Batch — Procesamiento por Lotes

Miguel Adrian Ortega Herrera  
Academia Accenture

---

## Que hace este proyecto

Una aplicacion que lee un archivo CSV con 10 empleados, transforma cada registro y guarda los resultados en MySQL. Todo sucede de forma automatica al arrancar la aplicacion, sin endpoints ni interaccion del usuario.

El flujo es:

```
empleados.csv --> EmpleadoProcessor --> tabla empleados_procesados en MySQL
```

Cada empleado pasa por una transformacion: el nombre se convierte a mayusculas y se calcula un bono del 10% del salario.

---

## Tecnologias utilizadas

- Java 21
- Spring Boot 3.2.2
- Spring Batch
- MySQL
- Docker
- Maven
- DBeaver

---

## Arquitectura de Spring Batch

Spring Batch funciona con tres componentes principales dentro de un Step:

- **ItemReader** — lee el archivo CSV linea por linea y convierte cada una en un objeto `Empleado`
- **ItemProcessor** — transforma cada objeto: nombre en mayusculas y calculo de bono
- **ItemWriter** — inserta cada objeto transformado en la tabla MySQL

El flujo completo es:

```
JobLauncher --> Job --> Step --> Reader --> Processor --> Writer --> MySQL
                                    |
                              JobRepository (tablas BATCH_* guardan el historial)
```

El procesamiento se hace en chunks de 3 registros: lee 3, procesa 3, inserta 3 y hace commit. Luego repite hasta terminar.

---

## Estructura del proyecto

```
spring-batch/
├── pom.xml
└── src/main/
    ├── java/com/academia/batch/
    │   ├── SpringBatchApplication.java
    │   ├── config/
    │   │   └── BatchConfig.java
    │   ├── model/
    │   │   └── Empleado.java
    │   └── processor/
    │       └── EmpleadoProcessor.java
    └── resources/
        ├── application.properties
        └── empleados.csv
```

---

## Que hace cada clase

**Empleado.java** es el modelo de datos. Representa cada fila del CSV y cada registro que se inserta en MySQL. Tiene los campos `nombre`, `departamento`, `salario` y `bono`.

**EmpleadoProcessor.java** aplica la logica de negocio: convierte el nombre a mayusculas y calcula el bono como el 10% del salario. Se ejecuta una vez por cada registro.

**BatchConfig.java** es la clase central. Define y conecta todos los componentes: el Reader que lee el CSV, el Processor, el Writer que inserta en MySQL, el Step que los une y el Job que contiene el Step.

**SpringBatchApplication.java** es el punto de entrada. Al arrancar, Spring Boot ejecuta automaticamente el Job gracias a la propiedad `spring.batch.job.enabled=true`.

---

## Base de datos

MySQL corre en un contenedor Docker.

Puerto: `3307`  
Base de datos: `academia`  
Usuario: `root`

Tabla de destino:

```sql
CREATE TABLE empleados_procesados (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    departamento VARCHAR(50) NOT NULL,
    salario DECIMAL(10,2) NOT NULL,
    bono DECIMAL(10,2) NOT NULL
);
```

Spring Batch tambien crea automaticamente sus propias tablas `BATCH_*` para guardar el historial de ejecuciones, cuantos registros proceso, si fallo o completo, y cuanto tardo.

---

## Como ejecutar el proyecto

1. Levantar el contenedor Docker:

```bash
docker start mysql-academia
```

2. Ejecutar la aplicacion desde IntelliJ (Run en `SpringBatchApplication`) o desde terminal:

```bash
mvn spring-boot:run
```

3. Al terminar, la consola muestra cada empleado procesado y al final:

```
Job: [procesarEmpleadosJob] completed with status: [COMPLETED]
```

4. Verificar los resultados en DBeaver o MySQL:

```sql
SELECT * FROM empleados_procesados;
```

---

## Resultado esperado

| id | nombre | departamento | salario | bono |
|----|--------|-------------|---------|------|
| 1 | JUAN PEREZ | Ventas | 25000.00 | 2500.00 |
| 2 | MARIA LOPEZ | TI | 35000.00 | 3500.00 |
| 3 | CARLOS GARCIA | RRHH | 28000.00 | 2800.00 |
| ... | ... | ... | ... | ... |

---

## Nota sobre re-ejecuciones

Gracias al `RunIdIncrementer` configurado en el Job, la aplicacion puede ejecutarse multiples veces sin errores. Cada ejecucion recibe un identificador unico. Si se quiere evitar duplicados en la tabla, limpiarla antes de volver a ejecutar:

```sql
DELETE FROM empleados_procesados;
```
