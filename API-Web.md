
Creación de CFDI 3.3
   
    $cfdi=[
            'Serie'=> 'R',
                'Currency'=> 'MXN',
                'ExpeditionPlace'=> '78116',
                'PaymentConditions'=> 'CREDITO A SIETE DIAS',
                'CfdiType'=> 'I',
                'PaymentForm'=> '03',
                'PaymentMethod'=> 'PUE',
                'Receiver'=>[
                    'Rfc'=>'RSS2202108U5',
                    'Name'=>'RADIAL SOFTWARE SOLUTIONS',
                    'CfdiUse'=> 'P01'
                    ],
               'Items'=> [
                [
                    'ProductCode'=> '10101504',
                    'IdentificationNumber'=> 'EDL',
                    'Description'=> 'Estudios de viabilidad',
                    'Unit'=> 'NO APLICA',
                    'UnitCode'=> 'MTS',
                    'UnitPrice'=> 50.0,
                    'Quantity'=> 2.0,
                    'Subtotal'=> 100.0,
                    'Taxes'=> [
                    [
                        'Total'=> 16.0,
                        'Name'=> 'IVA',
                        'Base'=> 100.0,
                        'Rate'=> 0.16,
                        'IsRetention'=> false
                    ]
                  ],
                    'Total'=> 116.0
                ],
                [
                    'ProductCode'=> '10101504',
                    'IdentificationNumber'=> '001',
                    'Description'=> 'SERVICIO DE COLOCACION',
                    'Unit'=> 'NO APLICA',
                    'UnitCode'=> 'E49',
                    'UnitPrice'=> 100.0,
                    'Quantity'=> 15.0,
                    'Subtotal'=> 1500.0,
                    'Discount'=> 0.0,
                    'Taxes'=> [
                    [
                        'Total'=> 240.0,
                        'Name'=> 'IVA',
                        'Base'=> 1500.0,
                        'Rate'=> 0.16,
                        'IsRetention'=> false
                    ]
                  ],
                    'Total'=> 1740.0
                ]
              ]
            ];
        
    $facturama->post('Cfdis', $cfdi);

Cancelación 

    $CfdiId = '7eo51BvzV-E16gBx3nnxfQ2';
    $facturama->delete('Cfdi/' . $CfdiId);   

 
Descarga en el formato deseado xml, html ó pdf

    $format='pdf';
    $type='issued';
    $id='73G0Blkp0ro1V_XDNEsw3g2';
    $params = [$format,$type,$id];

    $facturama->get('Cfdi', $params);

Consulta tus facturas en cualquier momento mediante una palabra clave ó algun atributo en específico

    $type='issued';
    $keyword='LAN7008173R5';
    $status='all';
    $params = [$type,$keyword,$status];

    $facturama->get('Cfdi', $params);

Envia tu CFDI por Email

    $cfdiType='issued';
    $cfdiID='LAN7008173R5';
    $email='correo@gmail.com';
    $subject='';
    $params = [$cfdiType,$cfdiID,$email];

    $facturama->post('Cfdi', $params);



