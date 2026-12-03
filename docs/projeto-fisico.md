# Projeto físico, cabeamento e rack

A proposta considera uma sala. A planta de referência da FEST para CT12 indica 72,63 m² e 47 alunos. O FarmaToxLab trabalha com 47 postos mais um posto de professor. A sala definitiva, a escala, a posição do rack, as rotas e as medidas exigem vistoria.

## Distribuição conceitual

![Planta conceitual do FarmaToxLab](img/planta-conceitual.svg)

Os 53 pontos previstos incluem 48 postos, 2 APs, 2 câmeras e 1 servidor. A quantidade de APs depende da cobertura. Câmeras dependem de aprovação e SRV01 só ocupa porta física se houver servidor na sala. Os percursos de cabeamento Cat6 e a localização de infraestrutura elétrica devem ser aferidos na vistoria.

| Pontos | Painel de 24 portas | Switch de acesso |
| --- | --- | --- |
| P01–P24 | PP1, portas 01–24 | SW1, portas 01–24 |
| P25–P47 | PP2, portas 01–23 | SW1, portas 25–47 |
| P48 | PP2, porta 24 | SW2, porta 06 |
| AP01, AP02, CAM01, CAM02, SRV01 | PP3, portas 01–05 | SW2, portas 01–05 |
| Enlace entre switches, Cat6 | Direto no rack | SW1 porta 48 ↔ SW2 porta 48 |
| Uplink para roteador/firewall | Direto no rack | SW2 porta 47 ↔ roteador (interface a definir) |

O enlace Cat6 entre os switches utiliza uma porta RJ45 em cada um; por isso P48 fica no SW2. A tabela é uma proposta de conexão, não comprovação de instalação ou configuração. O Packet Tracer usa equipamentos e quantidade de hosts ilustrativos, não uma réplica física.

Três painéis oferecem 72 posições, com 19 em reserva após os 53 pontos. Para alinhar o estudo do Omada à tabela, SW1 corresponde ao SG3452 sem PoE e SW2 ao SG3452P PoE. Os dois têm 48 portas de acesso; os APs e eventuais câmeras ficam em SW2. A [pesquisa parcial de preços](pesquisa-precos.md) e a [BOM](lista-materiais.csv) ainda não constituem orçamento completo. Um segundo switch de 24 portas atenderia o quantitativo atual com reserva menor. Confirmar portas e potência PoE, disponibilidade, preço e tipo de uplink antes de definir os modelos.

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

## Diagrama conceitual de elevação do rack

```mermaid
block-beta
  columns 1
  U24["U24 · DIO opcional"]
  U23["U23 · Organizador"]
  U22["U22 · Patch panel PP1"]
  U21["U21 · Patch panel PP2"]
  U20["U20 · Patch panel PP3"]
  U19["U19 · Organizador"]
  U18["U18 · Switch SW1"]
  U17["U17 · Switch SW2"]
  U16["U16 · Organizador"]
  U15["U15–U7 · Reserva e ventilação"]
  U6["U6–U4 · Servidor ou reserva"]
  U3["U3–U1 · Nobreak: altura a confirmar"]
```

Esta é uma distribuição ilustrativa, não uma especificação de montagem validada: conferir altura real, carga, profundidade, ventilação, alimentação e fixação para os modelos escolhidos.

A origem da planta e as hipóteses de escala estão em [referência CT12](referencia-planta-ct12.md).
