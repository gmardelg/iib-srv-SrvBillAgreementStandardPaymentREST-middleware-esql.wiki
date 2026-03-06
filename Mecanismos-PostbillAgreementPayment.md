# Tabla de Contenido

## Especificación Técnica Servicio: SrvBillAgreementStandardPaymentREST - PostbillAgreementPayment

## Informacion Mensajeria

| No. | Nombre Servicio | Descripción Interfaz | Canal | Proveedor | Nombre Operación | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | SrvBillAgreementStandardPaymentREST | Notificacíon de recaudos a un convenio | Sofia | Convenio | PostbillAgreementPayment.yaml | agreementsManagement |

## Información del Legado

| Servicio | BillAgreementStandardPayment |
| -------------------------- | -------------------------- |
| Operación | PostbillAgreementPayment |
| Entidad | Convenio |
| Plataforma | Backend Convenio |
| Protocolo | HTTPS/REST |
| Formato | JSON |
| Modelo Consumo | Request/Reply Síncrono |

## Contexto de exposicion Backend

| Contexto                | /Notify |
| ----------------------- | --------|
| Seguridad               | Si |
| Nombre MPG/WSP          | mpg.convenios.inquiries.lgy.ext |
|  Internal/External      | External |
| Contrato (WSDL/Swagger) | Notificacíon.yaml |

## Mapeos

## Mensaje Solicitud

<table border='1' cellspacing='0' cellpadding='5'>
 <thead>
  <tr>
   <th colspan='14'>Mensaje Solicitud</th>
  </tr>
  <tr>
   <th colspan='4'>Campo Origen<br>ESB</th>
   <th colspan='10'>Campo Destino<br>Backend</th>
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
   <td colspan='14'><b> Mapear Cabeceras del Mensaje Nodo Trace</b></td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-RqUID"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 30</td>
   <td>JSON/Header/"X-RqUID"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 30</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Identificador único de la transacción.</td>
   <td>N/A</td>
   <td>"86861278"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-Channel"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>JSON/Header/"X-Channel"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Canal origen de la invocación.</td>
   <td>N/A</td>
   <td>"CANALES"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-CompanyId"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 10</td>
   <td>JSON/Header/"X-CompanyId"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 10</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Código de la empresa que origina la invocación.</td>
   <td>N/A</td>
   <td>"0002"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-GovIssueIdentType"</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>JSON/Header/"X-GovIssueIdentType"</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Tipo de identificación del operador que consume el servicio.</td>
   <td>N/A</td>
   <td>"CC"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-IdentSerialNum"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>JSON/Header/"X-IdentSerialNum"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Número de identificación del operador que consume el servicio.</td>
   <td>N/A</td>
   <td>"79845117"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-Version"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Header/"X-Version"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Versión de la aplicación.</td>
   <td>N/A</td>
   <td>"1.0"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-BankIdType"</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 15</td>
   <td>JSON/Header/"X-BankIdType"</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 15</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Identificador tipo de banco.</td>
   <td>N/A</td>
   <td>"002"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-BankId"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 10</td>
   <td>JSON/Header/"X-BankId"</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 10</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Código identificador del banco.</td>
   <td>N/A</td>
   <td>"002"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-BranchId"</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 20</td>
   <td>JSON/Header/"X-BranchId"</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 20</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Identificador de la Oficina /sucursal.</td>
   <td>N/A</td>
   <td>"040"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-BranchName"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Header/"X-BranchName"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Nombre de la terminal.</td>
   <td>N/A</td>
   <td>"W010956GZQ27"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-IPAddr"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Header/"X-IPAddr"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>IP origen de la invocación.</td>
   <td>N/A</td>
   <td>"192.10.20.123"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-KeyAcctId"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Header/"X-KeyAcctId"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Identificador interno.</td>
   <td>N/A</td>
   <td>"2"</td>
  </tr>
  <tr>
   <td>JSON/Data/trace/"X-NextDay"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Header/"X-NextDay"</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>DateTime</td>
   <td>Mapeo</td>
   <td>Fecha de compensación en formato DateTime.</td>
   <td>N/A</td>
   <td>"2024-05-15T09:37:38"</td>
  </tr>
  <tr>
   <td colspan='14'><b> Mapear buerpo del mensaje</b></td>
  </tr>
  <tr>
   <td>JSON/Data/Period</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Data/Period</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>DateTime</td>
   <td>Mapeo</td>
   <td>Periodo de notificación. Fecha de la Transacción en formato DateTime.</td>
   <td>N/A</td>
   <td>"2025-02-10T09:37:38"</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/AgrmId</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>JSON/Data/InvoiceInfo/AgrmId</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Id del convenio.</td>
   <td>N/A</td>
   <td>"3356"</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/SvcId</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 4</td>
   <td>JSON/Data/InvoiceInfo/SvcId</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 4</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Codigo del producto</td>
   <td>N/A</td>
   <td>"RB00"</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/InvoiceNum</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 35</td>
   <td>JSON/Data/InvoiceInfo/InvoiceNum</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 35</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Número de factura.</td>
   <td>N/A</td>
   <td>"202500105"</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/Amt</td>
   <td>Decimal</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>JSON/Data/InvoiceInfo/Amt</td>
   <td>Decimal</td>
   <td>1</td>
   <td>Min 1 - Max 20</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Valor total del concepto a pagar.</td>
   <td>N/A</td>
   <td>264500</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/CodeIAC</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>JSON/Data/InvoiceInfo/CodeIAC</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Código IAC del convenio.</td>
   <td>N/A</td>
   <td>"7709998086715"</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/ExpDt</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>JSON/Data/InvoiceInfo/ExpDt</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>Date</td>
   <td>Mapeo</td>
   <td>Fecha de expiración de la factura, en formato Date.</td>
   <td>N/A</td>
   <td>"2025-01-24"</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/PmtType</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Data/InvoiceInfo/PmtType</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Tipo de pago<br>• (CH) Cheque<br>• (EF) Efectivo</td>
   <td>N/A</td>
   <td>"EF"</td>
  </tr>
  <tr>
   <td>JSON/Data/InvoiceInfo/ChType</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>JSON/Data/InvoiceInfo/ChType</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Entidad del Cheque<br>• BPOP – Cheque banco popular<br>• OTHER – Cheque de otros bancos</td>
   <td>N/A</td>
   <td>"BPOP"</td>
  </tr>
  <tr>
   <td>JSON/Data/PmtReferences[]/Reference1</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>JSON/Data/PmtReferences[]/Reference1</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Referencia 1 hace parte de datos adicionales.</td>
   <td>N/A</td>
   <td>"202500105"</td>
  </tr>
  <tr>
   <td>JSON/Data/PmtReferences[]/Reference2</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>JSON/Data/PmtReferences[]/Reference2</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Referencia 2 hace parte de datos adicionales.</td>
   <td>N/A</td>
   <td>N/A</td>
  </tr>
  <tr>
   <td>JSON/Data/PmtReferences[]/Reference3</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>JSON/Data/PmtReferences[]/Reference3</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Referencia 3 hace parte de datos adicionales.</td>
   <td>N/A</td>
   <td>N/A</td>
  </tr>
  <tr>
   <td>JSON/Data/PmtReferences[]/Reference4</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>JSON/Data/PmtReferences[]/Reference4</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Referencia 4 hace parte de datos adicionales.</td>
   <td>N/A</td>
   <td>N/A</td>
  </tr>
  <tr>
   <td>JSON/Data/PmtReferences[]/Reference5</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>JSON/Data/PmtReferences[]/Reference5</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 65</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Referencia 5 hace parte de datos adicionales.</td>
   <td>N/A</td>
   <td>N/A</td>
  </tr>
  <tr>
   <td>JSON/Data/CustId/CustIdentType</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/CustId/CustIdentType</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Tipo de identificación del contribuyente.</td>
   <td>N/A</td>
   <td>"1"</td>
  </tr>
  <tr>
   <td>JSON/Data/CustId/CustIdentNum</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/CustId/CustIdentNum</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Número de identificación del contribuyente.</td>
   <td>identificationNumber</td>
   <td>"106246212"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/CustId/CustIdentType</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/CustId/CustIdentType</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Tipo de identificación del cliente o contribuyente.<br>Nota: Cliente hace referencia a quien paga el impuesto o recaudo.</td>
   <td>N/A</td>
   <td>"1"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/CustId/CustIdentNum</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/CustId/CustIdentNum</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Número de identificación del cliente o contribuyente.</td>
   <td>identificationNumber</td>
   <td>"106246212"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/CustName/FirstName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/CustName/FirstName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Primer nombre del cliente o contribuyente.</td>
   <td>N/A</td>
   <td>"Andres"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/CustName/MiddleName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/CustName/MiddleName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Segundo nombre del cliente o contribuyente.</td>
   <td>N/A</td>
   <td>"Felipe"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/CustName/LastName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/CustName/LastName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Primer apellido del cliente o contribuyente.</td>
   <td>N/A</td>
   <td>"Arias"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/CustName/SecondLastName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/CustName/SecondLastName</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Segundo Apellido del cliente o contribuyente.</td>
   <td>N/A</td>
   <td>"Gonzalez"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/Addr1</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/Addr1</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Dirección del cliente o contribuyente.</td>
   <td>N/A</td>
   <td>"Car. 3#12-28"</td>
  </tr>
  <tr>
   <td>JSON/Data/PersonInfo/Desc</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/PersonInfo/Desc</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Origen de los fondos.</td>
   <td>N/A</td>
   <td>"Cuenta de nomina"</td>
  </tr>
  <tr>
   <td>JSON/Data/AdditionalData/CustId/CustIdentType</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/AdditionalData/CustId/CustIdentType</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Tipo de identificación de quien ordena el pago.</td>
   <td>N/A</td>
   <td>"0"</td>
  </tr>
  <tr>
   <td>JSON/Data/AdditionalData/CustId/CustIdentNum</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/AdditionalData/CustId/CustIdentNum</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Número de identificación de quien ordena el pago.</td>
   <td>identificationNumber</td>
   <td>"139712658713"</td>
  </tr>
  <tr>
   <td>JSON/Data/AdditionalData/CustName/Names</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/AdditionalData/CustName/Names</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Nombres de quien ordena el pago.</td>
   <td>N/A</td>
   <td>"Empresa"</td>
  </tr>
  <tr>
   <td>JSON/Data/AdditionalData/CustName/Surnames</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/AdditionalData/CustName/Surnames</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Apellidos de quien ordena el pago.</td>
   <td>N/A</td>
   <td>"Empresa"</td>
  </tr>
  <tr>
   <td>JSON/Data/AdditionalData/Addr1</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>JSON/Data/AdditionalData/Addr1</td>
   <td>String</td>
   <td>0..1</td>
   <td>Min 0 - Max 255</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Dirección de quien ordena el pago.</td>
   <td>N/A</td>
   <td>"Car. 3A#17-28"</td>
  </tr>
 </tbody>
</table>

> [!NOTE]  
> El mapeo del Body se realiza tomando el mensaje de origen almacenado JSON/Data omitiendo el objeto trace y replicando directamente al Nodo Rest-Request, por lo tanto, no es necesario mapear cada campo individualmente para el request. (Ws estandar Banco popular)

## Mensaje Respuesta

### Mensaje Respuesta Exitosa

<table border='1' cellspacing='0' cellpadding='5'>
 <thead>
  <tr>
   <th colspan='14'>Mensaje Respuesta Exitoso</th>
  </tr>
  <tr>
   <th colspan='4'>Campo Origen<br>Backend</th>
   <th colspan='10'>Campo Destino<br>ESB</th>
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
   <td colspan='14'><b> Mapear cabeceras del Mensaje </b></td>
  </tr>
  <tr>
   <td>HTTPResponseHeader/"X-ApprovalId"</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>JSON/Data/Headers/"X-ApprovalId"</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Mapea el número de autorización de la transacción. Si el Header no existe asigna el valor de Rquid.</td>
   <td>N/A</td>
   <td>"86861278"</td>
  </tr>
  <tr>
   <td colspan='14'><b> Mapear cuerpo del mensaje </b></td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/StatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Código de respuesta (CTE_SUCCESSFUL).</td>
   <td>N/A</td>
   <td>"0"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/Severity</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Severidad de la respuesta (CTE_SEVERIDAD).</td>
   <td>N/A</td>
   <td>"Exitoso"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Descripción del estado de la consulta (CTE_DESCRIPTION).</td>
   <td>N/A</td>
   <td>"Transacción Exitosa"</td>
  </tr>
  <tr>
   <td>JSON/Data/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Código de respuesta del backend.</td>
   <td>N/A</td>
   <td>"0"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/Severity</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Severidad de la respuesta (CTE_SEVERIDAD).</td>
   <td>N/A</td>
   <td>"Exitoso"</td>
  </tr>
  <tr>
   <td>JSON/Data/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Información adicional descripción del estado del servidor.</td>
   <td>N/A</td>
   <td>"Transacción exitosa"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/EndDt</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>Datetime</td>
   <td>Función</td>
   <td>Fecha y hora de finalización en formato DataTime.</td>
   <td>N/A</td>
   <td>"2024-05-15T09:37:38"</td>
  </tr>
 </tbody>
</table>

> [!NOTE]  
> El Header X-RqUID se recupera del mensaje original, no se relaciona métodos de recuperación propios del servicio.

### Mensaje Respuesta Error

<table border='1' cellspacing='0' cellpadding='5'>
 <thead>
  <tr>
   <th colspan='14'>Mensaje Respuesta Error</th>
  </tr>
  <tr>
   <th colspan='4'>Campo Origen<br>Backend</th>
   <th colspan='10'>Campo Destino<br>ESB</th>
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
   <td colspan='14'><b> Mapear cabeceras del Mensaje </b></td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Headers/"X-ApprovalId"</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Mapea el número de autorización de la transacción, cuando se presenta un error el valor por defecto es “0”.</td>
   <td>N/A</td>
   <td>"0"</td>
  </tr>
  <tr>
   <td colspan='14'><b> Mapear cuerpo del mensaje </br> IF EXISTS (JSON.Data.ResponseFault[])</b>  </td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/StatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Código de respuesta (CTE_ERROR).</td>
   <td>N/A</td>
   <td>"300"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/Severity</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Severidad de la respuesta (CTE_SEVERITY_ERROR).</td>
   <td>N/A</td>
   <td>"Error"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Descripción del codigo de error (DESCRIPTION_ERROR1).</td>
   <td>N/A</td>
   <td>"No es posible procesar la transacción - problemas técnicos. Por favor intente más tarde"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Código de respuesta (CTE_ERROR).</td>
   <td>N/A</td>
   <td>"300"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/Severity</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Severidad de la respuesta (CTE_SEVERITY_ERROR).</td>
   <td>N/A</td>
   <td>"Error"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Descripción del codigo de error (CTE_DESCRIPTION_ERROR1).</td>
   <td>N/A</td>
   <td>"No es posible procesar la transacción - problemas técnicos. Por favor intente más tarde"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/EndDt</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>Datetime</td>
   <td>Función</td>
   <td>Fecha y hora de finalización en formato DataTime.</td>
   <td>N/A</td>
   <td>"2024-09-24T00:00:00"</td>
  </tr>
  <tr>
   <td colspan='14'><b> IF NOT EXISTS (JSON.Data.ResponseFault[]) AND (JSON.Data.MsgRsHdr.Status.StatusCode) <> 0 </b>  </td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/StatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Código de respuesta (CTE_CODE_ERROR).</td>
   <td>N/A</td>
   <td>"100"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/Severity</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Severidad de la respuesta (CTE_SEVERITY_ERROR).</td>
   <td>N/A</td>
   <td>"Error"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Descripción del codigo de error (CTE_DESCRIPTION_ERROR).</td>
   <td>N/A</td>
   <td>"No es posible procesar la transaccion Comuniquese con la Entidad."</td>
  </tr>
  <tr>
   <td>JSON/Data/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/ServerStatusCode</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Código de respuesta del servidor.</td>
   <td>N/A</td>
   <td>"101"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/Severity</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Severidad de la respuesta (CTE_SEVERITY_ERROR).</td>
   <td>N/A</td>
   <td>"Error"</td>
  </tr>
  <tr>
   <td>JSON/Data/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/AdditionalStatus/StatusDesc</td>
   <td>String</td>
   <td>1</td>
   <td>Min 1 - Max 300</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Descripción del codigo de error.</td>
   <td>N/A</td>
   <td>"Factura no existe"</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>JSON/Data/Body/MsgRsHdr/Status/EndDt</td>
   <td>String</td>
   <td>1</td>
   <td>N/A</td>
   <td>Datetime</td>
   <td>Función</td>
   <td>Fecha y hora de finalización en formato DataTime.</td>
   <td>N/A</td>
   <td>"2024-09-24T00:00:00"</td>
  </tr>
 </tbody>
</table>

> [!NOTE]  
> El Header X-RqUID se recupera del mensaje original, no se relaciona métodos de recuperación propios del servicio.

## Homologaciones

| Nombre de la BD:          | N/A |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: | N/A |
| Si se guarda en cache indicar su nombre: | N/A |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A |
| Campo a homologar:        | N/A |
