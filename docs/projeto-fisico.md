# Projeto físico, cabeamento e rack

A proposta considera uma sala. A planta de referência da FEST para CT12 indica 72,63 m² e 47 alunos. O FarmaToxLab trabalha com 47 postos mais um posto de professor. A sala definitiva, a escala, a posição do rack, as rotas e as medidas exigem vistoria.

## Distribuição conceitual

![Planta conceitual do FarmaToxLab](img/planta-conceitual.svg)

Os 53 pontos previstos incluem 48 postos, 2 APs, 2 câmeras e 1 servidor. A quantidade de APs depende da cobertura. Câmeras dependem de aprovação e SRV01 só ocupa porta física se houver servidor na sala. Os percursos de cabeamento Cat6 e a localização de infraestrutura elétrica devem ser aferidos na vistoria.

| Pontos | Painel de 24 portas | Switch de acesso |
| --- | --- | --- |
| P01–P24 | PP1, portas 01–24 | SW1, portas 01–24 |
| P25–P48 | PP2, portas 01–24 | SW1, portas 25–48 |
| AP01, AP02, CAM01, CAM02, SRV01 | PP3, portas 01–05 | SW2, portas 01–05 |

Três painéis oferecem 72 posições, com 19 em reserva após os 53 pontos. A [BOM](lista-materiais.csv) mantém a proposta inicial de dois switches de 48 portas com uplinks separados. Um segundo switch de 24 portas atenderia o quantitativo atual com reserva menor. Confirmar portas e potência PoE, disponibilidade, preço e tipo de uplink antes de definir os modelos.

## Rack R1, elevação conceitual

| Posição | Uso |
| --- | --- |
| U24 | DIO, se o uplink exigir fibra |
| U23 | Organizador |
| U22–U20 | Painéis PP1, PP2 e PP3 |
| U19 | Organizador |
| U18–U17 | Switches SW1 e SW2 |
| U16 | Organizador |
| U15–U7 | Reserva para expansão e ventilação |
| U6–U4 | Servidor local ou espaço de reserva |
| U3–U1 | Nobreak. Confirmar altura, peso e autonomia |

Dimensionar profundidade, ventilação, carga e PDU antes da compra. O orçamento depende de preço, data de consulta, modelo exato e vigência das fontes.
