# Ejercicios Practicos — Semana 2

Miguel Adrian Ortega Herrera  
Academia Accenture

---

Estos son los ejercicios de la semana 2 del programa. En general la semana estuvo enfocada en temas un poco mas avanzados de Java: excepciones personalizadas, clases anidadas, enums con logica, interfaces funcionales y patrones de diseno. Cada ejercicio tiene su propio archivo y trabaja un concepto distinto, aunque algunos los combinan. Al final de la semana se realizo un proyecto practico de backend con Spring Batch.

---

## Ejercicio 1 — Excepciones Personalizadas (Sistema Bancario)

Se creo un sistema bancario basico donde se practican excepciones checked y unchecked. Se implementaron tres excepciones propias: `InvalidAmountException`, `InsufficientBalanceException` y `AccountLockedException`. La clase `BankAccount` maneja depositos, retiros y transferencias, usando `try-with-resources` con un `TransactionLog` que implementa `AutoCloseable`, y multi-catch en el main para manejar distintos errores.

## Ejercicio 2 — Iterador con Inner Class (SimpleStack)

Se implemento un stack generico desde cero usando una lista enlazada. Se uso una `static nested class` para el nodo (`Node<T>`) y una `inner class` para el iterador (`StackIterator`), que permite recorrer el stack con un for-each en orden LIFO. La diferencia entre las dos es que la inner class necesita acceder al `top` del stack, mientras que el nodo no necesita saber nada del exterior.

## Ejercicio 3 — Enums Avanzados (Sistema de Tickets)

Se creo un sistema de tickets de soporte usando enums con campos y metodos propios. El enum `Priority` tiene nivel y tiempo de respuesta, y el enum `TicketStatus` valida que las transiciones entre estados sean logicas (por ejemplo, no puedes pasar de `CLOSED` a `OPEN`). En el main se uso `EnumMap` para contar tickets por estado y `EnumSet` para filtrar los urgentes.

## Ejercicio 4 — Pipeline Funcional de Productos

Se trabajo con las interfaces funcionales de Java: `Predicate`, `Function`, `Consumer` y `Supplier`. Se construyo una clase `ProductPipeline` que permite encadenar filtros con `.where()` y transformaciones con `.transform()`, todo usando lambdas y method references. El `record Product` genera automaticamente los getters y simplifica la definicion de la clase.

## Ejercicio 5 — Pizzas con Builder y Decorator

Se combinaron dos patrones de diseno. El patron Builder permite construir una `Pizza` paso a paso agregando toppings, validando que haya minimo 1 y maximo 5. El patron Decorator permite agregar extras como queso adicional o caja de regalo encima de cualquier orden sin modificar la clase original, solo envolviendola en otra capa.

## Ejercicio 6 — Framework de Eventos (Observer + Strategy + DI)

El ejercicio mas completo de la semana. Se implemento un `EventBus` que funciona como sistema Observer: otros componentes se suscriben a tipos de eventos y reaccionan cuando se publican. La estrategia de notificacion (Email, SMS, Slack) se inyecta por constructor en `OrderService`, lo que permite cambiarla sin tocar la logica del servicio. Esto es inyeccion de dependencias basica.

---

## Proyecto Practico

### Procesamiento Batch con Spring Batch

Se construyo una aplicacion que lee un archivo CSV con 10 empleados, transforma cada registro (nombre en mayusculas y calculo de bono del 10%) y escribe los resultados en una tabla MySQL. El proceso se ejecuta automaticamente al arrancar la aplicacion usando Spring Batch con procesamiento por chunks. El proyecto esta en la carpeta `spring-batch`.

---

## Temas cubiertos en la semana

- Excepciones checked, unchecked y try-with-resources
- Clases anidadas estaticas e inner classes
- Enums con campos, constructores y metodos
- EnumMap y EnumSet
- Interfaces funcionales y lambdas
- Method references
- Records
- Patron Builder
- Patron Decorator
- Patron Observer
- Patron Strategy
- Inyeccion de dependencias por constructor
- Procesamiento por lotes con Spring Batch
- Conexion a MySQL con Docker
