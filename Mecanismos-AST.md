# Tabla de Contenido

## Especificacion Tecnica Servicio: WalletViabilityDebitcard

## Informacion Mensajeria
| No. | Nombre Servicio | Descripción Interfaz | Canal | Proveedor | Nombre Operación | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | WalletViabilityDebitcard | Orquestar el proceso de Tokenización en tarjetas debito | BM | AST | WalletViabilityDebitcard | cardsManagement |


## Informacion del Legado

| Servicio | API  para Validar si un token de tarjeta debito tiene walletIdToken |
| -------------------------- | -------------------------- |
| Operación | validarWalletIdToken |
| Entidad | AST |
| Plataforma | IIB |
| Protocolo | REST |
| Formato | JSON  |
| Modelo Consumo | Request/Reply Sincrono |

## Contexto de exposicion Backend

| Contexto                |  /financiera/v1/tokenizacionTd/validarWalletIdToken |
| ----------------------- | ------------------------------------------- |
| Seguridad               |  Si aplica |
| Nombre MPG/WSP          |  mpg.sofia.tarjetadebito.ast.frontend.internal |
|  Internal/External      |  Internal |
| Contrato (WSDL/Swagger) |  Api-Documentation.yaml |

## Mapeos

## Mensaje Solicitud

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th colspan="14">Mensaje Solicitud</th>
    </tr>
    <tr>
      <th colspan="4">Campo Origen<br>ESB</th>
      <th colspan="9">Campo Destino<br>AST</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Método de Ofuscamiento</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>header/X-RqUID</td>
      <td>String</td>
      <td>1</td>
      <td>Min 1 - Max 32</td>
      <td>trace/RqUID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Id de la transacción o RqUID - Referenciarlo del header del servicio </td>
      <td></td>
      <td>2348764998</td>
    </tr>
	<tr>
      <td>header/X-IdentSerialNum</td>
      <td>String</td>
      <td>1</td>
      <td>Min 1 - Max 20</td>
      <td>trace/userId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificador del usuario que realiza la transaccion - Referenciarlo del header del servicio</td>
      <td></td>
      <td>10134658734</td>
    </tr>
    <tr>
      <td>header/X-BranchId</td>
      <td>String</td>
      <td>1</td>
      <td>Min 1 - Max 10</td>
      <td>trace/branchId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificador de la oficina que realiza la transaccion - Referenciarlo del header del servicio</td>
      <td></td>
      <td>0023</td>
    </tr>
     <tr>
      <td>header/X-IPAddr</td>
      <td>String</td>
      <td>1</td>
      <td>Min 1 - Max 15</td>
      <td>trace/ipAddr</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Dirección IP o nombre del equipo desde el cuál se realiza la transacción- Referenciarlo del header del servicio</td>
      <td></td>
      <td>10.130.3.26</td>
    </tr>
    <tr>
      <td>header/X-ClientDt</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>trace/workingDay</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Fecha en la que se realiza la transacción - Referenciarlo del header del servicio</td>
      <td></td>
      <td>2025-02-20T17:56:36.417</td>
    </tr>
    <tr>
      <td>header/X-Channel</td>
      <td>String</td>
      <td>1</td>
      <td>Min 1 - Max 20</td>
      <td>trace/channel</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Canal mediante el cual se realiza el consumo del servicio - Referenciarlo del header del servicio</td>
      <td></td>
      <td>BM</td>
    </tr>
    <tr>
      <td>header/X-Reverse</td>
      <td>boolean</td>
      <td>1</td>
      <td>N/A</td>
      <td>trace/reverse</td>
      <td>boolean</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificador del reverso - Referenciarlo del header del servicio</td>
      <td></td>
      <td>false</td>
    </tr>
        <tr>
      <td>WalletViabilityDebitcardRequest/CardAcctId/CardEmbossNum</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>body/numeroTarjetaDebito</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de la tarjeta debito</td>
      <td></td>
      <td>4205599906221300</td>
    </tr>
    
  </tbody>
</table>

## Mensaje Respuesta
### Mensaje Respuesta Exitosa

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
  <tr>
	  <th colspan='14'>Mensaje Respuesta Exitoso</th>
	</tr>
    <tr>
      <th colspan="4">Campo Destino<br>Backend</th>
      <th colspan="9">Campo Origen<br>ESB</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Método de Ofuscamiento</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>headers/X-Original-HTTP-Status-Code</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta HTTP hacia el canal</td><td></td><td>201</td>
    </tr>
    <tr>
      <td>X-Rquid</td><td>String</td><td>1</td><td>N/A</td>
      <td>headers/X-RqUID</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Identificador único de la transacción</td><td></td><td>1769714479074</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>headers/X-ApprovalId</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Número de referencia de transacción</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/StatusCode</td><td>Int</td><td>1</td><td>Min 1 - Max</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/ServerStatusCode</td><td>Int</td><td>0..1</td><td>Min 1 - Max 100</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/Severity</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Severidad</td><td></td><td>Info</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/StatusDesc</td><td>String</td><td>0..1</td><td>Min 0 - Max 100</td>
      <td>N/A</td><td>Constante</td><td>Resultado</td><td></td><td>Transaccion Exitosa</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/StatusCode</td><td>Int</td><td>0..1</td><td>Min 1 - Max 100</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td><td>Int</td><td>0..1</td><td>Min 1 - Max 100</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/Severity</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Severidad</td><td></td><td>Info</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td><td>String</td><td>0..1</td><td>Min 0 - Max 100</td>
      <td>N/A</td><td>Constante</td><td>Resultado</td><td></td><td>Transaccion Exitosa</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/EndDt</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>yyyy-MM-ddTHH:mm:ss.SSSS</td><td>Función</td><td>Fecha y hora actuales generadas por el BUS</td><td></td>
      <td>2026-01-29 14:21:19.065410</td>
    </tr>
    <tr>
      <td>CardAcctId/CardEmbossNum</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>Campo proveniente del segundo especifico segun condicionales</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>valor encriptado de la tarjeta debito</td>
      <td></td>
      <td>eyJhbGciOiJSU0EtT0FFUC0yNTYiLCJpYXQiOjE3NzIwMjcyOTQsImVu...</td>
    </tr>
    <tr>
      <td>DepdAcctId/Nickname</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>WalletViabilityDebitcardResponse/data/nombreClienteTd</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>valor encriptado de la tarjeta debito</td>
      <td></td>
      <td>eyJhbGciOiJSU0EtT0FFUC0yNTYiLCJpYXQiOjE3NzIwMjcyOTQsImVu...</td>
    </tr>
    <tr>
      <td>CCMotoAcct/phone</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Vacio</td>
      <td></td>
      <td>Constante campo vacio</td>
    </tr>
    <tr>
      <td>CCMotoAcct/nextCardExpDt</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>WalletViabilityDebitcardResponse/data/fechaVencimientoTd</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Fecha de expiracion de la tarjeta</td>
      <td></td>
      <td>3104</td>
    </tr>
     <tr>
      <td>CCMotoAcct/desc</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Vacio</td>
      <td></td>
      <td>Constante campo vacio</td>
    </tr>
    <tr>
    <tr>
      <td>cardStatus/preApproved</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>WalletViabilityDebitcardResponse/data/decision</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Informa decisión a responder en flujo push de tokenizacion: A o D</td>
      <td></td>
      <td>A</td>
    </tr>
  </tbody>
</table>


### Mensaje Respuesta Error

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
	  <th colspan='14'>Mensaje Respuesta Erronea</th>
	  </tr>
    <tr>
      <th colspan="4">Campo Destino<br>Backend</th>
      <th colspan="9">Campo Origen<br>ESB</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Método de Ofuscamiento</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
<tbody>
    <tr>
      <td>X-Rquid</td><td>String</td><td>1</td><td>N/A</td>
      <td>header/X-RqUID</td><td>String</td><td>1</td><td>Min 1 - Max 32</td>
      <td>N/A</td><td>Mapeo</td><td>Identificador único de la transacción. Tomado del cambo de encabezado HTTP X-RqUID generado al invocar la transacción</td><td></td><td>1752092880322</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>String</td><td>1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/StatusCode</td><td>String</td><td>1</td><td>Min 1 - Max 9</td>
      <td>N/A</td><td>Reglas condicionales</td><td>Codigo_Respuesta. Enviar "100" si no existe homologación</td><td></td><td>100</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/ServerStatusCode</td><td>String</td><td>0..1</td><td>Min 1 - Max 10</td>
      <td>N/A</td><td>Mapeo</td><td>Codigo_Respuesta_del_backend</td><td></td><td>404</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>String</td><td>1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/Severity</td><td>String</td><td>1</td><td>Min 4 - Max 7</td>
      <td>N/A</td><td>Homologación</td><td>Severidad_error. Se homologa el valor del campo origen</td><td></td><td>Error</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/StatusDesc</td><td>String</td><td>0..1</td><td>Min 1 - Max 100</td>
      <td>N/A</td><td>Homologación</td><td>Mensaje_Respuesta</td><td></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/StatusCode</td><td>String</td><td>0..1</td><td>Min 1 - Max 9</td>
      <td>N/A</td><td>Homologación</td><td>Codigo_Respuesta</td><td></td><td>100</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td><td>String</td><td>0..1</td><td>Min 1 - Max 10</td>
      <td>N/A</td><td>Mapeo</td><td>Codigo_Respuesta</td><td></td><td>404</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/Severity</td><td>String</td><td>0..1</td><td>Min 4 - Max 7</td>
      <td>N/A</td><td>Homologación</td><td>Severidad_error. Se homologa el valor del campo origen</td><td></td><td>Error</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Line", status</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td><td>String</td><td>0..1</td><td>Min 1 - Max 100</td>
      <td>N/A</td><td>Reglas condicionales</td><td>Mensaje de respuesta de AST o el Mensaje_Respuesta homologado (status)</td><td></td><td>El contacto con id: 12 no fue encontrado</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>WalletViabilityDebitcardResponse/MsgRsHdr/Status/EndDt</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>yyyy-MM-ddTHH:mm:ss.SSSS</td><td>Función</td><td>Fecha y hora actual</td><td></td><td>2026-01-29 14:12:17.488969</td>
    </tr>
  </tbody>
</table>


## Homologaciones
			
| Nombre de la BD: | AUDITORIA |
| ---------------- | ---------- |
| Nombre de la tabla en BD: | ESB_DETAIL_ERROR y ESB_ERROR |
| Si se guarda en cache indicar su nombre: | ERRORS |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A |
| Campo a homologar: | statusCode, HTTPResponseHeader."X-Original-HTTP-Status-Code", codeError |