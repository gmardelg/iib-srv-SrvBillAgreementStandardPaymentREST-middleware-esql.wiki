## Especificacion Tecnica Servicio: SrvUpdateContactAccountAST - postUpdateContactAccount

## Informacion Mensajeria
| No. | Nombre Servicio | Descripción Interfaz | Canal | Proveedor | Nombre Operación | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | SrvUpdateContactAccountAST | Modificación de un contacto en la agenda de AST  | ADL (PB, BM) | AST | postUpdateContactAccount | Affiliation |


## Informacion del Legado

| Servicio | API para Modificar un contacto en la Agenda en AST |
| -------------------------- | -------------------------- |
| Operación | updateContact |
| Entidad | AST |
| Plataforma | IIB |
| Protocolo | REST |
| Formato | JSON |
| Modelo Consumo | Request/Reply Síncrono |

## Contexto de exposicion Backend

| Contexto                | /cad/api/v1/contact |
| ----------------------- | ------------------------------------------- |
| Seguridad               | Si aplica |
| Nombre MPG/WSP          | mpg.ast.services.transfer.lgy.int
| Internal/External       | Internal |
| Contrato (WSDL/Swagger) | contacts-api-swagger.yaml |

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
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>X-Request-ID</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>UUID</td>
      <td>Función</td>
      <td>Identificador único de la transacción enviado por el canal. Enviar como parámetro tipo Header</td>
      <td></td>
      <td>6bbcc758-549f-4735-bdc8-e6efcabdc229</td>
    </tr>
    <tr>
      <td>header/X-IdentSerialNum</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>X-User-ID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de identificacion de la persona que realiza la invocación. (Enviar como encabezado)</td>
      <td></td>
      <td>1029309203</td>
    </tr>
    <tr>
      <td>Header/X-Channel</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>X-Channel</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Canal de atención (valor origen). Enviar como parámetro tipo Header</td>
      <td></td>
      <td>BM</td>
    </tr>
    <tr>
      <td>HEADER/X-IPAddr</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>header/X-Origin-IP</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Direccion IP de origen desde la cual se genera la solicitud. (Enviar como encabezado)</td>
      <td></td>
      <td>10.2.3.4</td>
    </tr>
	<tr>
      <td>UpdateContactAccountRequest/ContactInfo/ContactId</td>
      <td>Integer</td>
      <td>1</td>
      <td>N/A</td>
      <td>contact_id</td>
      <td>Int</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Id de Contacto a actualizar. Enviar como parámetro tipo Path</td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/GovIssueIdent/GovIssueIdentType</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>contact/contact_info/id_type</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo de identificación del contacto</td>
      <td></td>
      <td>CC</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/GovIssueIdent/IdentSerialNum</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>contact/contact_info/id_number</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Número de identificación del contacto</td>
      <td>identificationNumber</td>
      <td>1040735986</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/ContactName</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>contact/contact_info/name</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Nombre del contacto</td>
      <td></td>
      <td>Alexander</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/NickName</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>contact/contact_info/nickname</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Alias del contacto</td>
      <td></td>
      <td>AlexG</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/DepAcctIdTo/DepAcctId/BankInfo/BankId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>contact/bank/bank_code</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Código del banco destino</td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/DepAcctIdTo/DepAcctId/BankInfo/Name</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>contact/bank/bank_name</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Nombre del banco destino</td>
      <td></td>
      <td>BANCO POPULAR</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/DepAcctIdTo/DepAcctId/AcctType</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>contact/account/account_type</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo de cuenta destino</td>
      <td></td>
      <td>AHO</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/DepAcctIdTo/DepAcctId/AcctId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>contact/account/account_number</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Número de cuenta del contacto</td>
      <td>accountNumber</td>
      <td>500217098555</td>
    </tr>
    <tr>
      <td>UpdateContactAccountRequest/ContactInfo/Favorite</td>
      <td>Boolean</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>contact/favorite</td>
      <td>Boolean</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Indicador de favorito</td>
      <td></td>
      <td>true</td>
    </tr>            
  </tbody>
</table>

---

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
      <td>X-Original-HTTP-Status-Code</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta HTTP hacia el canal</td><td></td><td>201</td>
    </tr>
    <tr>
      <td>X-Rquid</td><td>String</td><td>1</td><td>N/A</td>
      <td>header/X-RqUID</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Identificador único de la transacción</td><td></td><td>1769714479074</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>header/X-ApprovalId</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Número de referencia de transacción</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/StatusCode</td><td>Int</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/ServerStatusCode</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/Severity</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Severidad</td><td></td><td>Info</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/StatusDesc</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Resultado</td><td></td><td>Transaccion Exitosa</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/StatusCode</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/Severity</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Severidad</td><td></td><td>Info</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Resultado</td><td></td><td>Transaccion Exitosa</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/EndDt</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>yyyy-MM-ddTHH:mm:ss.SSSS</td><td>Función</td><td>Fecha y hora actuales generadas por el BUS</td><td></td>
      <td>2026-01-29 14:21:19.065410</td>
    </tr>
    <tr>
      <td>contact_id</td><td>Int</td><td>1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/ContactId</td><td>Int</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Id del contacto</td><td></td><td>10</td>
    </tr>
	 <tr>
      <td>contact/contact_info/name</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/ContactName</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Nombre del contacto</td><td></td><td>Alexander</td>
    </tr>
    <tr>
      <td>contact/contact_info/nickname</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/NickName</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Alias del contacto</td><td></td><td>AlexG</td>
    </tr>
    <tr>
      <td>contact_info/id_type</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/GovIssueIdent/GovIssueIdentType</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Tipo de identificación del contacto</td><td></td><td>CC</td>
    </tr>
    <tr>
      <td>contact/contact_info/id_number</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/GovIssueIdent/IdentSerialNum</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Número de identificación del contacto</td><td>identificationNumber</td><td>1040735986</td>
    </tr>
    <tr>
      <td>contact/account/account_number</td><td>String</td><td>1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/DepAcctIdTo/DepAcctId/AcctId</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Número de cuenta del contacto</td><td>accountNumber</td><td>500217098555</td>
    </tr>
    <tr>
      <td>contact/account/account_type</td><td>String</td><td>1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/DepAcctIdTo/DepAcctId/AcctType</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Tipo de cuenta destino</td><td></td><td>AHO</td>
    </tr>
    <tr>
      <td>contact/bank/bank_code</td><td>String</td><td>1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/DepAcctIdTo/DepAcctId/BankInfo/BankId</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Código del banco destino.</td><td></td><td>2</td>
    </tr>
    <tr>
      <td>contact/bank/bank_name</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/DepAcctIdTo/DepAcctId/BankInfo/Name</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Nombre del banco destino.</td><td></td><td>BANCO POPULAR</td>
    </tr>
    <tr>
      <td>contact/favorite</td><td>Boolean</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/ContactInfo/Favorite</td><td>Boolean</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Indicador de favorito.</td><td></td><td>true</td>
    </tr>
  </tbody>
</table>

--- 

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
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>X-Original-HTTP-Status-Code</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Código de respuesta HTTP para respuesta hacia el Canal</td><td></td><td>206</td>
    </tr>
    <tr>
      <td>X-Rquid</td><td>String</td><td>1</td><td>N/A</td>
      <td>header/X-RqUID</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Identificador único de la transacción. Tomado del cambo de encabezado HTTP X-RqUID generado al invocar la transacción</td><td></td><td>1752092880322</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>header/X-ApprovalId</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Constante</td><td>Número de Referencia</td><td></td><td>0</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/StatusCode</td><td>Int</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Reglas condicionales</td><td>Codigo_Respuesta. Enviar "100" si no existe homologación</td><td></td><td>100</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/ServerStatusCode</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Codigo_Respuesta_del_backend</td><td></td><td>404</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/Severity</td><td>String</td><td>1</td><td>N/A</td>
      <td>N/A</td><td>Homologación</td><td>Severidad_error. Se homologa el valor del campo origen</td><td></td><td>Error</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/StatusDesc</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Homologación</td><td>Mensaje_Respuesta</td><td></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/StatusCode</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Homologación</td><td>Codigo_Respuesta</td><td></td><td>100</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Mapeo</td><td>Codigo_Respuesta</td><td></td><td>404</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Code"</td><td>Int</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/Severity</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Homologación</td><td>Severidad_error. Se homologa el valor del campo origen</td><td></td><td>Error</td>
    </tr>
    <tr>
      <td>HTTPResponseHeader/"X-Original-HTTP-Status-Line ó JSON/Data/status</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>N/A</td><td>Reglas condicionales</td><td>Mensaje de respuesta de AST o el Mensaje_Respuesta homologado (status)</td><td></td><td>El contacto con id: 12 no fue encontrado</td>
    </tr>
    <tr>
      <td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td>
      <td>UpdateContactAccountResponse/MsgRsHdr/Status/EndDt</td><td>String</td><td>0..1</td><td>N/A</td>
      <td>yyyy-MM-ddTHH:mm:ss.SSSS</td><td>Función</td><td>Fecha y hora actual</td><td></td><td>2026-01-29 14:12:17.488969</td>
    </tr>
  </tbody>
</table>

---

## Homologaciones
			
| Nombre de la BD: | AUDITORIA |
| ---------------- | ---------- |
| Nombre de la tabla en BD: | ESB_DETAIL_ERROR y ESB_ERROR |
| Si se guarda en cache indicar su nombre: | ERRORS |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A |
| Campo a homologar: | status, HTTPResponseHeader."X-Original-HTTP-Status-Code", codeError|