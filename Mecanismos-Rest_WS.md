## Especificacion Tecnica Servicio: "CustomerRiskLevelInquiry"

## Informacion Mensajeria
| No. | Nombre Servicio | Descripcion Interfaz | Canal | Proveedor | Nombre Operacion | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | CustomerRiskLevelInquiry | Consulta nivel de riesgo para cliente  | ADL | Rest_WS| postCustomerRiskLevelInquiry | customerManagement |


## Informacion del Legado

| Servicio |Consulta por nivel de riesgo del cliente potencial|
| -------------------------- | -------------------------- |
| Operacion |Transaction_Post|
| Entidad | Rest_WS |
| Plataforma | IIB |
| Protocolo | REST |
| Formato | JSON |
| Modelo Consumo | Request/Reply Sincrono |

## Contexto de exposicion Backend

| Contexto                | /api/transaction/post |
| ----------------------- | ------------------------------------------- |
| Seguridad               | Si aplica |
| Nombre MPG/WSP          | mpg.sarlaft.customer.legacy.internal |
| Internal/External       | Internal |
| Contrato (WSDL/Swagger) | MPTransactionREST 536.yaml |


## Mapeos

## Mensaje Solicitud

<table border="1" cellspacing="0" cellpadding="5">
	<thead>
		<tr>
			<th colspan="14">Mensaje Solicitud</th>
		</tr>
		<tr>
			<th colspan="4">Campo Origen<br>ESB</th>
				<th colspan="9">Campo Destino<br>Rest_WS</th>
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
					<th>Descripcion</th>
					<th>Metodo de Ofuscamiento</th>
					<th>Ejemplo</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td>header/X-RealTime</td>
					<td>String</td>
					<td>1</td>
					<td>Min 1 - Max 10</td>
					<td>Header/RTInd</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>Mapeo</td>
					<td>mapeo valor header Indicador RealTime</td>
					<td></td>
					<td>S</td>
				</tr>
				<tr>
					<td>header/X-ClientDt</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>Header/DATE</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>Funcion</td>
					<td>mapeo fecha formato ddMMyyyy</td>
					<td></td>
					<td>01012026</td>
				</tr>
				<tr>
					<td>header/X-ClientDt</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>Header/TIME</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>Funcion</td>
					<td>mapeo hora formato HHmmss</td>
					<td></td>
					<td>100122</td>
				</tr>
				<tr>
					<td>header/X-Event</td>
					<td>String</td>
					<td>1</td>
					<td>Min 1 - Max 10</td>
					<td>Header/EVENT</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>mapeo campo X-Event header, Código de registro Monitor</td>
					<td></td>
					<td>536</td>
				</tr>
				<tr>
					<td>header/X-NickNameModule</td>
					<td>String</td>
					<td>1</td>
					<td>Min 1 - Max 20</td>
					<td>Header/nickNameModule</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>mapeo X-NickNameModule Header</td>
					<td></td>
					<td>ACR</td>
				</tr>
				<tr>
					<td>header/X-NickNameNode</td>
					<td>String</td>
					<td>1</td>
					<td>Min 1 - Max 20</td>
					<td>Header/nickNameNode</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>mapeo header X-NickNameNode</td>
					<td></td>
					<td>BPC</td>
				</tr>
				<tr>
					<td>header/X-User</td>
					<td>String</td>
					<td>1</td>
					<td>Min 1 - Max 10</td>
					<td>Header/USER</td>
					<td>String</td>
					<td>1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>mapeo header X-USER, Usuario emisor de transacciones</td>
					<td></td>
					<td>PLUS</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/PersonType</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 1</td>
					<td>Fields/F00001</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Tipo Persona</td>
					<td></td>
					<td>N</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/CustIdentType</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 4</td>
					<td>Fields/F00002</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Tipo de identificacion</td>
					<td></td>
					<td>1</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/CustIdentNum</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 18</td>
					<td>Fields/F00003</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Numero de documento</td>
					<td>identificationnumber</td>
					<td>1394</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/Occupation</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 3</td>
					<td>Fields/F00004</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Ocupacion</td>
					<td></td>
					<td>1394</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/EconomicActivity</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 5</td>
					<td>Fields/F00005</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Actividad economica</td>
					<td></td>
					<td>10</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/TotalEquity</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 40</td>
					<td>Fields/F00006</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Total patrimonio</td>
					<td></td>
					<td>250000.00</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/Nacionality</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 3</td>
					<td>Fields/F00007</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Nacionalidad</td>
					<td></td>
					<td>BTN</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/Incomes</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 40</td>
					<td>Fields/F00008</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Ingresos</td>
					<td></td>
					<td>142500000.00</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/Expenses</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 40</td>
					<td>Fields/F00009</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Egresos</td>
					<td></td>
					<td>427500000.00</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/EconomicSector</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 5</td>
					<td>Fields/F00010</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Sector Economico</td>
					<td></td>
					<td>B</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/CustomerFactor/EntprId</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 5</td>
					<td>Fields/F00011</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Clase de empresa</td>
					<td></td>
					<td>B</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/JurisdictionFactor/HomeCity</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 15</td>
					<td>Fields/F00012</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Ciudad de residencia</td>
					<td></td>
					<td>41206</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/JurisdictionFactor/BirthCity</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 15</td>
					<td>Fields/F00013</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Ciudad de nacimiento</td>
					<td></td>
					<td>41206</td>
				</tr>
				<tr>
					<td>ReqPostRiskLevel/IndependentFactor/PEPFactor</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 4</td>
					<td>Fields/F00014</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>mapeo</td>
					<td>Factor PEP</td>
					<td></td>
					<td>NO</td>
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
			<th colspan="4">Campo Destino<br>Rest_WS</th>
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
					<th>Descripcion</th>
					<th>Metodo de Ofuscamiento</th>
					<th>Ejemplo</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/StatusCode</td>
					<td>Integer</td>
					<td>1</td>
					<td>Min 0 - Max 999</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Codigo de respuesta. Constante 0</td>
					<td/>
					<td>0</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/ServerStatusCode</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 10</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Codigo de respuesta. Constante Success</td>
					<td/>
					<td>Success</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/Severity</td>
					<td>String</td>
					<td>1</td>
					<td>Min 4 - Max 7</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Severidad. Constante "Info"</td>
					<td/>
					<td>"Info"</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/StatusDesc</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 100</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Resultado. Constante "Transaccion Exitosa"</td>
					<td/>
					<td>"Transaccion Exitosa"</td>
				</tr>
				<tr>
					<td>data/id</td>
					<td>N/A</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/AdditionalStatus/StatusCode</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 9</td>
					<td>N/A</td>
					<td>Mapeo</td>
					<td>Codigo de MonitorPlus</td>
					<td/>
					<td>EA3DE301</td>
				</tr>
				<tr>
					<td>data/message</td>
					<td>N/A</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/AdditionalStatus/StatusDesc</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 100</td>
					<td>N/A</td>
					<td>Mapeo</td>
					<td>message de MonitorPlus</td>
					<td/>
					<td>MODERADO/460.00000000000006/20250101 120000/1/1394</td>
				</tr>
				<tr>
					<td>data/message</td>
					<td>N/A</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>PEPFactor</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 12</td>
					<td>N/A</td>
					<td>Funcion</td>
					<td>parte message de MonitorPlus factorPEP</td>
					<td/>
					<td>MODERADO</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/EndDt</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>yyyy-MM-ddTHH:mm:ss.SSSS</td>
					<td>Funcion</td>
					<td>fecha y hora actual</td>
					<td/>
					<td>2026-03-25T08:52:26.867-05:00</td>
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
			<th colspan="4">Campo Destino<br>Rest_WS</th>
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
					<th>Descripcion</th>
					<th>Metodo de Ofuscamiento</th>
					<th>Ejemplo</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/StatusCode</td>
					<td>Integer</td>
					<td>1</td>
					<td>Min 0 - Max 999</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Codigo de respuesta. Constante 0</td>
					<td/>
					<td>206</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/ServerStatusCode</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 10</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Codigo de respuesta. Constante Error</td>
					<td/>
					<td>Error</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/Severity</td>
					<td>String</td>
					<td>1</td>
					<td>Min 4 - Max 7</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Severidad. Constante "Info"</td>
					<td/>
					<td>"Info"</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/StatusDesc</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 100</td>
					<td>N/A</td>
					<td>Constante</td>
					<td>Resultado. Constante "Transaccion No Exitosa"</td>
					<td/>
					<td>"Transaccion No Exitosa"</td>
				</tr>
				<tr>
					<td>data/id</td>
					<td>N/A</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/AdditionalStatus/StatusCode</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 9</td>
					<td>N/A</td>
					<td>Mapeo</td>
					<td>Codigo de MonitorPlus</td>
					<td/>
					<td>EA3DE301</td>
				</tr>
				<tr>
					<td>data/message</td>
					<td>N/A</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/AdditionalStatus/StatusDesc</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 100</td>
					<td>N/A</td>
					<td>Mapeo</td>
					<td>message de MonitorPlus</td>
					<td/>
					<td>Registry not found.</td>
				</tr>
				<tr>
					<td>data/message</td>
					<td>N/A</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>PEPFactor</td>
					<td>String</td>
					<td>0..1</td>
					<td>Min 1 - Max 12</td>
					<td>N/A</td>
					<td>Funcion</td>
					<td>parte message de MonitorPlus factorPEP</td>
					<td/>
					<td>MODERADO</td>
				</tr>
				<tr>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>N/A</td>
					<td>MsgRsHdr/Status/EndDt</td>
					<td>String</td>
					<td>0..1</td>
					<td>N/A</td>
					<td>yyyy-MM-ddTHH:mm:ss.SSSS</td>
					<td>Funcion</td>
					<td>fecha y hora actual</td>
					<td/>
					<td>2026-03-25T08:52:26.867-05:00</td>
				</tr>
			</tbody>
		</table>

## Homologaciones


| Nombre de la BD:          | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: |  N/A |
| Si se guarda en cache indicar su nombre: | N/A |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A |
| Campo a homologar:        | N/A |