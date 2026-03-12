# Componente

### SrvUpdateContactAccountAST

## Funcionalidad

**SrvUpdateContactAccountAST** es un flujo de integración en IBM Integration Bus encargado de **realizar la modificación de un contacto en la agenda de AST para transferencias y transferencias sin inscripción.** Recibe una solicitud normalizada desde la fachada REST, valida el mensaje, transforma los datos al formato requerido por AST y realiza la invocación HTTPS al servicio **modificar contacto.** Luego procesa la respuesta, aplica reglas mínimas de negocio y la convierte nuevamente al modelo canónico JSON AVAL, devolviéndola al consumidor a través del bus. Su función principal es garantizar la interoperabilidad entre los canales y AST, manteniendo estandarización, trazabilidad y control de errores en la operación de consulta.

## Backend
AST

## Repositorio Fachada de la funcionalidad:

[Repositorio Fachada](https://github.com/gmardelg/iib-fcd-SrvBillAgreementStandardPaymentFcdREST-middleware-esql)


## Fecha de Elaboracion

29/01/2026
