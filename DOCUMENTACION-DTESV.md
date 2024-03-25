**CONSUMO REST API DTESV**

---

<details>
<summary>

LOGIN URL: http://direccionIP/dtesv/api/login/

</summary>

TIPO: POST \
HEADER: Content-Type : application/json\
BODY JSON

```postman_json
{"username": "usuario", "password": "contraseña"}
```

REPSONSE

```json
{
    "token": "82bd2417fe05c1389ad25346f02748dd88708b84"
}
```

---

</details>

<details>
<summary>

GET RECEPTOR URL: [http://direccionIP/dtesv/api/receptor/\<srt:codigorecepto\>/](http://direccionIP/dtesv/api/receptor/00009/)

</summary>

TIPO: GET \
HEADER: Authorization : Token

REPSONSE

```json
{
    "codigo": "00009",
    "numdocumento": "06140607941015",
    "nrc": "79303-5",
    "nombre": "FARMACIA SAN BENITO ZONA ROSA",
    "nombrecomercial": "FARMACIA SAN BENITO ZONA ROSA",
    "telefono": "2243-7004",
    "correo": "compras.promefar@grupocarosa.com",
    "complemento": "AVENIDA LA REVOLUCIÓN #222 Y BLVD DEL HIPÓDROMO,,SAN SALVADOR,SAN SALVADOR",
    "tiporeceptor": "cliente",
    "empresa": 1,
    "tipodocumento": "36",
    "codactividad": "10005",
    "municipio": 4,
    "departamento": "14",
    "codpais": 9300,
    "tipopersona": 1
}
```

---

</details>

<details>
<summary>

UPDATE RECEPTOR URL: [http://direccionIP/dtesv/api/receptor/\<srt:codigorecepto\>/](http://direccionIP/dtesv/api/receptor/00009/)

</summary>

TIPO: PUT \
HEADER: Authorization : Token \
BODY JSON

```postman_json
{   
    "nombre" : "FARMACIA SAN BENITO ZONA ROSA 5"     
	}
```

REPSONSE

```json
{
    
    "Receptor": "00009",
    "Nombre": "FARMACIA SAN BENITO ZONA ROSA 5",
    "message": "Actualizado Exitosamente",
    "reproceso_documentos": "No se encontraron documentos a reporcesar"

}
```

---

</details>

<details>
<summary>

CREATE RECEPTOR URL:http://direccionIP/dtesv/api/receptor/

</summary>

TIPO: POST \
HEADER: \
Authorization : Token \
Content-Type : application/json \
BODY JSON

```postman_json
{
   "codigo" :  "00009",
    "empresa" : 1 ,
    "tipodocumento" :36 ,
    "numdocumento" : "06140607941015",
    "nrc" : "79303-5",
    "nombre" : "FARMACIA SAN BENITO ZONA ROSA" ,
    "codactividad" :10005 ,
    "nombrecomercial" :"FARMACIA SAN BENITO ZONA ROSA" ,
    "telefono" : "2243-7004",
    "correo" : "compras.promefar@grupocarosa.com",
    "complemento" : "AVENIDA LA REVOLUCIÓN #222 Y BLVD DEL HIPÓDROMO,,SAN SALVADOR,SAN SALVADOR" ,
    "municipio" : 4 ,
    "departamento" : 14 ,
    "codpais" : 9300,
    "tipopersona" : 1 ,
    "tiporeceptor" : "cliente"
	}
```

RESPONSE

```json
{
    "Receptor": "00009",
    "Nombre": "FARMACIA SAN BENITO ZONA ROSA",
    "message": "Creado Exitosamente"
}
```

</details>

<details>
<summary>

ELIMINAR RECEPTOR URL: [http://direccionIP/dtesv/api/receptor/\<srt:codigorecepto\>/](http://direccionIP/dtesv/api/receptor/00009/)

</summary>

TIPO: DELETE\
HEADER: Authorization : Token

REPSONSE \
Status :204 No Content

---

<div>

---

</div>
</details>

<details>
<summary>

GET DOCUMENTO URL: [http://direccionIP/dtesv/api/documentos/\<str:codigoGeneracion\>/](http://direccionIP/dtesv/api/documentos/24C7BA46-FB60-464A-B96A-396650DC3769/)

</summary>

TIPO: GET\
HEADER: Authorization : Token

REPSONSE

```json
{
    "codigoGeneracion": "24C7BA46-FB60-464A-B96A-396650DC3769",
    "detalle": null,
    "clase_documento": "F",
    "num_documento": "30006412208",
    "fecEmi": "2023-09-01",
    "totalNoSuj": "0.000000",
    "totalExenta": "0.000000",
    "horEmi": "17:38:48",
    "descuGravada": "0.000000",
    "porcentajeDescuento": "0.000000",
    "totalDescu": "0.000000",
    "iva": "4.420000",
    "ivaRete1": "0.000000",
    "ivaPerci1": "0.000000",
    "reteRenta": "0.000000",
    "totalGravada": "38.450000",
    "subTotalVentas": "38.450000",
    "descuNoSuj": "0.000000",
    "descuExenta": "0.000000",
    "totalNoGravado": "0.000000",
    "saldoFavor": "0.000000",
    "totalPagar": "38.450000",
    "montoTotalOperacion": "38.450000",
    "totalLetras": "treinta y ocho con 45/100  USD",
    "pagos": null,
    "numPagoElectronico": "",
    "vendedor_id": "V375",
    "estado": "PROCESADO",
    "numeroControl": "DTE-01-00000000-000030006412208",
    "motivoContin": "",
    "tipoMoneda": "USD",
    "cod_entrega": "V375",
    "observaciones_entrega": "",
    "numeroDocumento_rel_guid": "",
    "numeroDocumento_rel_corr": "24C7BA46-FB60-464A-B96A-396650DC3769",
    "tipoItemExpor": 1,
    "seguro": "0.000000",
    "flete": "0.000000",
    "selloRecibido": "2023CA9B6F84966E4A72A9367C3A24A09667AOES",
    "observaciones_mh": "2023-09-01 17:38:58:RECIBIDO., ",
    "fecha_proceso_mh": "2023-09-01T17:38:58.125506Z",
    "cod_sucursal": "0",
    "observacion_proceso": "",
    "estado_anulado": null,
    "fecha_anula_mh": null,
    "en_contingencia": false,
    "enviado_movil": false,
    "tipodocumento": "01",
    "condicionOperacion": 1,
    "codigo_iva": "20",
    "receptor_id": "74553",
    "tipoModelo": "1",
    "tipoOperacion": "1",
    "tipoContingencia": null,
    "emisor_id": 1,
    "bienTitulo": null,
    "recintoFiscal": null,
    "regimen": null,
    "codIncoterms": null
}
```

---

<div>

---

</div>
</details>

<details>
<summary>

CREAR DOCUMENTO URL: http://direccionIP/dtesv/api/documentos/

</summary>

TIPO: POST\
HEADER: Authorization : Token \
BODY JSON

```postman_json
{
  "tipodocumento": "05",
  "clase_documento": "D",
  "num_documento": "000091304",
  "fecEmi": "2023-04-26",
  "totalNoSuj": 0.000000,
  "totalExenta": 0.000000,
  "horEmi": "16:13:19",
  "descuGravada": 0.000000,
  "porcentajeDescuento": 0.000000,
  "totalDescu": 0.810000,
  "iva": 0.640000,
  "ivaRete1": 0.000000,
  "ivaPerci1": 0.000000,
  "reteRenta": 0.000000,
  "totalGravada": 5.520000,
  "subTotalVentas": 5.520000,
  "descuNoSuj": 0.000000,
  "descuExenta": 0.000000,
  "totalNoGravado": 0.000000,
  "saldoFavor": 0.000000,
  "totalPagar": 5.520000,
  "montoTotalOperacion": 4.880000,
  "condicionOperacion": 1,
  "codigo_iva": "20",
  "totalLetras": "cinco con 52/100  USD",
  "receptor_id": "50225",
  "pagos": null,
  "numPagoElectronico": "",
  "vendedor_id": "V178",
  "estado": "Nuevo",
  "numeroControl": "DTE-05-00000000-000000000091304",
  "codigoGeneracion": "8D33D6B7-FA84-4649-8A75-43E3B2566A12",
  "tipoModelo": "1",
  "tipoOperacion": "1",
  "tipoContingencia": "",
  "motivoContin": "",
  "tipoMoneda": "USD",
  "emisor_id": 1,
  "cod_entrega": "V178",
  "observaciones_entrega": "",
  "bienTitulo": "01",
  "numeroDocumento_rel_guid": "d98bc0c3-51ad-4d47-9730-22704058c3d2",
  "numeroDocumento_rel_corr": "8D33D6B7-FA84-4649-8A75-43E3B2566A12",
  "recintoFiscal": "",
  "regimen": "",
  "tipoItemExpor": 1,
  "seguro": 0.000000,
  "flete": 0.000000,
  "codIcoterms": "",
  "selloRecibido": "",
  "observaciones_mh": "",
  "fecha_proceso_mh": "0001-01-01T00:00:00+00:00",
  "cod_sucursal": "0",
  "observacion_proceso": "",
  "detalle": [
    {
      "numItem": 1,
      "tipoItem": "3",
      "cantidad": 7.000000,
      "codigo": "700979",
      "codTributo": "",
      "uniMedida": 59,
      "descripcion": "TOÑA LATA 4X6 PK 0702596940127",
      "precioUni": 0.92,
      "montoDescu": 0.920000,
      "ventaNoSuj": 0.00,
      "ventaExenta": 0.00,
      "ventaGravada": 5.53,
      "noGravado": 0.0,
      "ivaItem": 0.635044,
      "codigoGeneracion_id": null,
      "psv": 0.00
    }
  ]
}
```

REPSONSE

```json
{
    "message": "Solicitud exitosa",
    "data": {
        "codigoGeneracion": "8D33D6B7-FA84-4649-8A75-43E3B2566A18",
        "detalle": [
            {
                "numItem": 1,
                "tipoItem": "3",
                "cantidad": "7.000000",
                "codigo": "700979",
                "uniMedida": 59,
                "descripcion": "TOÑA LATA 4X6 PK 0702596940127",
                "precioUni": "0.920000",
                "montoDescu": "0.920000",
                "ventaNoSuj": "0.000000",
                "ventaExenta": "0.000000",
                "ventaGravada": "5.530000",
                "noGravado": "0.000000",
                "ivaItem": "0.635044",
                "psv": "0.000000",
                "numeroDocumento": null,
                "codTributo": null,
                "codigoGeneracion_id": null
            }
        ],
        "clase_documento": "D",
        "num_documento": "000091304",
        "fecEmi": "2023-04-26",
        "totalNoSuj": "0.000000",
        "totalExenta": "0.000000",
        "horEmi": "16:13:19",
        "descuGravada": "0.000000",
        "porcentajeDescuento": "0.000000",
        "totalDescu": "0.810000",
        "iva": "0.640000",
        "ivaRete1": "0.000000",
        "ivaPerci1": "0.000000",
        "reteRenta": "0.000000",
        "totalGravada": "5.520000",
        "subTotalVentas": "5.520000",
        "descuNoSuj": "0.000000",
        "descuExenta": "0.000000",
        "totalNoGravado": "0.000000",
        "saldoFavor": "0.000000",
        "totalPagar": "5.520000",
        "montoTotalOperacion": "4.880000",
        "totalLetras": "cinco con 52/100  USD",
        "pagos": null,
        "numPagoElectronico": "",
        "vendedor_id": "V178",
        "estado": "Nuevo",
        "numeroControl": "DTE-05-00000000-000000000091304",
        "motivoContin": "",
        "tipoMoneda": "USD",
        "cod_entrega": "V178",
        "observaciones_entrega": "",
        "numeroDocumento_rel_guid": "d98bc0c3-51ad-4d47-9730-22704058c3d2",
        "numeroDocumento_rel_corr": "8D33D6B7-FA84-4649-8A75-43E3B2566A12",
        "tipoItemExpor": 1,
        "seguro": "0.000000",
        "flete": "0.000000",
        "selloRecibido": "",
        "observaciones_mh": "",
        "fecha_proceso_mh": "0001-01-01T00:00:00Z",
        "cod_sucursal": "0",
        "observacion_proceso": "",
        "estado_anulado": null,
        "fecha_anula_mh": null,
        "tipodocumento": "05",
        "condicionOperacion": 1,
        "codigo_iva": "20",
        "receptor_id": "39729",
        "tipoModelo": "1",
        "tipoOperacion": "1",
        "tipoContingencia": null,
        "emisor_id": 1,
        "bienTitulo": "01",
        "recintoFiscal": null,
        "regimen": null,
        "codIncoterms": null,
        "result_sent_dte": [
            {
                "codigoGeneracion": "8D33D6B7-FA84-4649-8A75-43E3B2566A18",
                "result": "Error En:$.documentoRelacionado Error:None is not of type 'array', ",
                "options": null
            }
        ]
    }
}
```

</details>

<details>
<summary>

ENVIAR DOCUMENTOS EN LOTE URL: http://direccionIP/dtesv/api/documentoslote/

</summary>

TIPO: POST\
HEADER: Authorization : Token \
BODY JSON

```postman_json
{
  "documentos":[	
	{
	  "tipodocumento": "01",
	  "clase_documento": "F",
	  "num_documento": "207572049",
	  "fecEmi": "2023-09-20",
	  "totalNoSuj": 0.000000,
	  "totalExenta": 0.000000,
	  "horEmi": "11:28:54",
	  "descuGravada": 0.000000,
	  "porcentajeDescuento": 0.000000,
	  "totalDescu": 0.000000,
	  "iva": 0.980000,
	  "ivaRete1": 0.000000,
	  "ivaPerci1": 0.000000,
	  "reteRenta": 0.000000,
	  "totalGravada": 8.530000,
	  "subTotalVentas": 8.530000,
	  "descuNoSuj": 0.000000,
	  "descuExenta": 0.000000,
	  "totalNoGravado": 0.000000,
	  "saldoFavor": 0.000000,
	  "totalPagar": 8.530000,
	  "montoTotalOperacion": 8.530000,
	  "condicionOperacion": 1,
	  "codigo_iva": "20",
	  "totalLetras": "ocho con 53/100  USD",
	  "receptor_id": "66136",
	  "pagos": null,
	  "numPagoElectronico": "",
	  "vendedor_id": "V276",
	  "estado": "Nuevo",
	  "numeroControl": "DTE-01-00000000-000000207572049",
	  "codigoGeneracion": "18236899-0D1F-4EB9-9580-8A089958A5D0",
	  "tipoModelo": "1",
	  "tipoOperacion": "1",
	  "tipoContingencia": null,
	  "motivoContin": "",
	  "tipoMoneda": "USD",
	  "emisor_id": 1,
	  "cod_entrega": "V276",
	  "observaciones_entrega": "",
	  "bienTitulo": "",
	  "numeroDocumento_rel_guid": "",
	  "numeroDocumento_rel_corr": "18236899-0D1F-4EB9-9580-8A089958A5D0",
	  "recintoFiscal": "",
	  "regimen": "",
	  "tipoItemExpor": 1,
	  "seguro": 0.000000,
	  "flete": 0.000000,
	  "codIcoterms": "",
	  "selloRecibido": "",
	  "observaciones_mh": "",
	  "fecha_proceso_mh": null,
	  "cod_sucursal": "0",
	  "observacion_proceso": "",
	  "en_contingencia": 0,
	  "detalle": [
		{
		  "numItem": 1,
		  "tipoItem": "3",
		  "cantidad": 3.000000,
		  "codigo": "50490724",
		  "codTributo": "",
		  "uniMedida": 59,
		  "descripcion": "MAX BLANCO SUP/BOLA MAXITEL 400GX18ES",
		  "precioUni": 2.841950,
		  "montoDescu": 0.000000,
		  "ventaNoSuj": 0.00,
		  "ventaExenta": 0.00,
		  "ventaGravada": 8.525850,
		  "noGravado": 0.0,
		  "ivaItem": 0.980850,
		  "codigoGeneracion_id": null,
		  "psv": 0.00,
		  "numeroDocumento": ""
		}
	  ]
	},
	{
  "tipodocumento": "03",
  "clase_documento": "F",
  "num_documento": "30006550756",
  "fecEmi": "2023-09-20",
  "totalNoSuj": 0.000000,
  "totalExenta": 0.000000,
  "horEmi": "11:30:57",
  "descuGravada": 0.000000,
  "porcentajeDescuento": 0.000000,
  "totalDescu": 0.000000,
  "iva": 3.110000,
  "ivaRete1": 0.000000,
  "ivaPerci1": 0.000000,
  "reteRenta": 0.000000,
  "totalGravada": 23.890000,
  "subTotalVentas": 23.890000,
  "descuNoSuj": 0.000000,
  "descuExenta": 0.000000,
  "totalNoGravado": 0.000000,
  "saldoFavor": 0.000000,
  "totalPagar": 27.000000,
  "montoTotalOperacion": 27.000000,
  "condicionOperacion": 1,
  "codigo_iva": "20",
  "totalLetras": "veintisiete con 00/100  USD",
  "receptor_id": "59928",
  "pagos": null,
  "numPagoElectronico": "",
  "vendedor_id": "V351",
  "estado": "Nuevo",
  "numeroControl": "DTE-03-00000000-000030006550756",
  "codigoGeneracion": "C803E7E0-A1BE-43D1-811B-6B1CCB840AAF",
  "tipoModelo": "1",
  "tipoOperacion": "1",
  "tipoContingencia": null,
  "motivoContin": "",
  "tipoMoneda": "USD",
  "emisor_id": 1,
  "cod_entrega": "V351",
  "observaciones_entrega": "",
  "bienTitulo": "",
  "numeroDocumento_rel_guid": "",
  "numeroDocumento_rel_corr": "C803E7E0-A1BE-43D1-811B-6B1CCB840AAF",
  "recintoFiscal": "",
  "regimen": "",
  "tipoItemExpor": 1,
  "seguro": 0.000000,
  "flete": 0.000000,
  "codIcoterms": "",
  "selloRecibido": "",
  "observaciones_mh": "",
  "fecha_proceso_mh": null,
  "cod_sucursal": "0",
  "observacion_proceso": "",
  "en_contingencia": 0,
  "detalle": [
    {
      "numItem": 1,
      "tipoItem": "3",
      "cantidad": 6.000000,
      "codigo": "36001961",
      "codTributo": "",
      "uniMedida": 59,
      "descripcion": "GALL CKR GAMA CLUB MAX TUPPER 4X36X34 ",
      "precioUni": 3.982301,
      "montoDescu": 0.000000,
      "ventaNoSuj": 0.00,
      "ventaExenta": 0.00,
      "ventaGravada": 23.893805,
      "noGravado": 0.0,
      "ivaItem": 3.106195,
      "codigoGeneracion_id": null,
      "psv": 0.00,
      "numeroDocumento": ""
    }
  ]
},
{
  "tipodocumento": "03",
  "clase_documento": "F",
  "num_documento": "30006550746",
  "fecEmi": "2023-09-20",
  "totalNoSuj": 0.000000,
  "totalExenta": 0.000000,
  "horEmi": "11:30:17",
  "descuGravada": 0.000000,
  "porcentajeDescuento": 0.000000,
  "totalDescu": 2.800000,
  "iva": 28.080000,
  "ivaRete1": 0.000000,
  "ivaPerci1": 2.160000,
  "reteRenta": 0.000000,
  "totalGravada": 216.010000,
  "subTotalVentas": 216.010000,
  "descuNoSuj": 0.000000,
  "descuExenta": 0.000000,
  "totalNoGravado": 0.000000,
  "saldoFavor": 0.000000,
  "totalPagar": 246.250000,
  "montoTotalOperacion": 244.090000,
  "condicionOperacion": 1,
  "codigo_iva": "20",
  "totalLetras": "doscientos cuarenta y seis con 25/100  USD",
  "receptor_id": "66082",
  "pagos": null,
  "numPagoElectronico": "",
  "vendedor_id": "V351",
  "estado": "Nuevo",
  "numeroControl": "DTE-03-00000000-000030006550746",
  "codigoGeneracion": "F6C54ECA-46F1-4E03-90C0-230799842968",
  "tipoModelo": "1",
  "tipoOperacion": "1",
  "tipoContingencia": null,
  "motivoContin": "",
  "tipoMoneda": "USD",
  "emisor_id": 1,
  "cod_entrega": "V351",
  "observaciones_entrega": "",
  "bienTitulo": "",
  "numeroDocumento_rel_guid": "",
  "numeroDocumento_rel_corr": "F6C54ECA-46F1-4E03-90C0-230799842968",
  "recintoFiscal": "",
  "regimen": "",
  "tipoItemExpor": 1,
  "seguro": 0.000000,
  "flete": 0.000000,
  "codIcoterms": "",
  "selloRecibido": "",
  "observaciones_mh": "",
  "fecha_proceso_mh": null,
  "cod_sucursal": "0",
  "observacion_proceso": "",
  "en_contingencia": 0,
  "detalle": [
    {
      "numItem": 1,
      "tipoItem": "3",
      "cantidad": 6.000000,
      "codigo": "23000298",
      "codTributo": "",
      "uniMedida": 59,
      "descripcion": "RUFO ADULTO 44 LIBRAS",
      "precioUni": 22.876106,
      "montoDescu": 0.000000,
      "ventaNoSuj": 0.00,
      "ventaExenta": 0.00,
      "ventaGravada": 137.256637,
      "noGravado": 0.0,
      "ivaItem": 17.843363,
      "codigoGeneracion_id": null,
      "psv": 0.00,
      "numeroDocumento": ""
    },
    {
      "numItem": 2,
      "tipoItem": "3",
      "cantidad": 36.000000,
      "codigo": "23001246",
      "codTributo": "",
      "uniMedida": 59,
      "descripcion": "RUFO CACHORRO 420 GRAMOS",
      "precioUni": 0.628319,
      "montoDescu": 0.000000,
      "ventaNoSuj": 0.00,
      "ventaExenta": 0.00,
      "ventaGravada": 22.619470,
      "noGravado": 0.0,
      "ivaItem": 2.940531,
      "codigoGeneracion_id": null,
      "psv": 0.00,
      "numeroDocumento": ""
    },
    {
      "numItem": 3,
      "tipoItem": "3",
      "cantidad": 48.000000,
      "codigo": "3082",
      "codTributo": "",
      "uniMedida": 59,
      "descripcion": "HUG MINI PACK M 40X5",
      "precioUni": 0.994378,
      "montoDescu": 0.000000,
      "ventaNoSuj": 0.00,
      "ventaExenta": 0.00,
      "ventaGravada": 47.730144,
      "noGravado": 0.0,
      "ivaItem": 6.204919,
      "codigoGeneracion_id": null,
      "psv": 0.00,
      "numeroDocumento": ""
    },
    {
      "numItem": 4,
      "tipoItem": "3",
      "cantidad": 6.000000,
      "codigo": "3185",
      "codTributo": "",
      "uniMedida": 59,
      "descripcion": "GT ARROZ KC",
      "precioUni": 0.440000,
      "montoDescu": 2.640000,
      "ventaNoSuj": 0.00,
      "ventaExenta": 0.00,
      "ventaGravada": 0.000000,
      "noGravado": 0.0,
      "ivaItem": 0.000000,
      "codigoGeneracion_id": null,
      "psv": 0.00,
      "numeroDocumento": ""
    },
    {
      "numItem": 5,
      "tipoItem": "3",
      "cantidad": 16.000000,
      "codigo": "36000212",
      "codTributo": "",
      "uniMedida": 59,
      "descripcion": "GAMA MARGARITA GR TRANSPARENTE 753079000098",
      "precioUni": 0.700265,
      "montoDescu": 2.801060,
      "ventaNoSuj": 0.00,
      "ventaExenta": 0.00,
      "ventaGravada": 8.403180,
      "noGravado": 0.0,
      "ivaItem": 1.092413,
      "codigoGeneracion_id": null,
      "psv": 0.00,
      "numeroDocumento": ""
    }
  ]
}
]
}
```

REPSONSE

```json
{
    "message": "Solicitud exitosa",
    "data": {
        "codigoGeneracion": "8D33D6B7-FA84-4649-8A75-43E3B2566A18",
        "detalle": [
            {
                "numItem": 1,
                "tipoItem": "3",
                "cantidad": "7.000000",
                "codigo": "700979",
                "uniMedida": 59,
                "descripcion": "TOÑA LATA 4X6 PK 0702596940127",
                "precioUni": "0.920000",
                "montoDescu": "0.920000",
                "ventaNoSuj": "0.000000",
                "ventaExenta": "0.000000",
                "ventaGravada": "5.530000",
                "noGravado": "0.000000",
                "ivaItem": "0.635044",
                "psv": "0.000000",
                "numeroDocumento": null,
                "codTributo": null,
                "codigoGeneracion_id": null
            }
        ],
        "clase_documento": "D",
        "num_documento": "000091304",
        "fecEmi": "2023-04-26",
        "totalNoSuj": "0.000000",
        "totalExenta": "0.000000",
        "horEmi": "16:13:19",
        "descuGravada": "0.000000",
        "porcentajeDescuento": "0.000000",
        "totalDescu": "0.810000",
        "iva": "0.640000",
        "ivaRete1": "0.000000",
        "ivaPerci1": "0.000000",
        "reteRenta": "0.000000",
        "totalGravada": "5.520000",
        "subTotalVentas": "5.520000",
        "descuNoSuj": "0.000000",
        "descuExenta": "0.000000",
        "totalNoGravado": "0.000000",
        "saldoFavor": "0.000000",
        "totalPagar": "5.520000",
        "montoTotalOperacion": "4.880000",
        "totalLetras": "cinco con 52/100  USD",
        "pagos": null,
        "numPagoElectronico": "",
        "vendedor_id": "V178",
        "estado": "Nuevo",
        "numeroControl": "DTE-05-00000000-000000000091304",
        "motivoContin": "",
        "tipoMoneda": "USD",
        "cod_entrega": "V178",
        "observaciones_entrega": "",
        "numeroDocumento_rel_guid": "d98bc0c3-51ad-4d47-9730-22704058c3d2",
        "numeroDocumento_rel_corr": "8D33D6B7-FA84-4649-8A75-43E3B2566A12",
        "tipoItemExpor": 1,
        "seguro": "0.000000",
        "flete": "0.000000",
        "selloRecibido": "",
        "observaciones_mh": "",
        "fecha_proceso_mh": "0001-01-01T00:00:00Z",
        "cod_sucursal": "0",
        "observacion_proceso": "",
        "estado_anulado": null,
        "fecha_anula_mh": null,
        "tipodocumento": "05",
        "condicionOperacion": 1,
        "codigo_iva": "20",
        "receptor_id": "39729",
        "tipoModelo": "1",
        "tipoOperacion": "1",
        "tipoContingencia": null,
        "emisor_id": 1,
        "bienTitulo": "01",
        "recintoFiscal": null,
        "regimen": null,
        "codIncoterms": null,
        "result_sent_dte": [
            {
                "codigoGeneracion": "8D33D6B7-FA84-4649-8A75-43E3B2566A18",
                "result": "Error En:$.documentoRelacionado Error:None is not of type 'array', ",
                "options": null
            }
        ]
    }
}
```

</details>

<details>
<summary>

GET DOCUMENTO POR CODIGO CLIENTE URL: [http://<direccion>/dtesv/api/receptor/documento/\<str:codigocliente\>/](http://direccionIP/dtesv/api/documentos/24C7BA46-FB60-464A-B96A-396650DC3769/)

</summary>

TIPO: GET\
HEADER: Authorization : Token\
DESCRIPTION: Esta Api retornara el ultimo documento Generado para este cliente\
REPSONSE

```json
{
  "codigoGeneracion": "8B7B7988-8815-45A5-809D-E45808C60C23"
}
```

---

<div>

---

</div>
</details>
