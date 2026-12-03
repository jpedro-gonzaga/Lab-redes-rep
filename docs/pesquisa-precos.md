# Pesquisa preliminar de preços e modelos

Consulta em 03/12/2026. Valores abaixo são referências parciais, não proposta comercial nem orçamento completo. Não incluem frete, instalação, impostos adicionais ou comprovação de vigência e possibilidade de adesão da UFS.

| Item | Quantidade prevista | Referência identificada | Preço unitário | Parcial | Limitação |
| --- | ---: | --- | ---: | ---: | --- |
| Switch sem PoE TP-Link TL-SG3452, 48 portas | 1 | [Ata ICISMEP nº 40/2026, item 20](https://icismep.mg.gov.br/wp-content/uploads/2025/09/ATA-DE-REGISTRO-DE-PRECOS-No-40.2026-B2W-INFORMATICA.pdf) | R$ 2.177,45 | R$ 2.177,45 | Conferir data de publicação, vigência, disponibilidade e adesão; não equivale a cotação para a UFS |
| Switch PoE TP-Link TL-SG3452P, 48 portas | 1 | [Casa do Provedor: listagem de switches](https://www.casadoprovedor.com.br/redes-e-conectividade/page/2/) | R$ 5.049,00 | R$ 5.049,00 | Preço de listagem sujeito a alteração; confirmar oferta, estoque, frete e condições |

| AP de teto TP-Link EAP610 | 2 | [UpperSeg](https://www.upperseg.com.br/informatica/roteadores-wireless/access-point/access-point-wi-fi-6-dual-band-ax1800-teto-eap610-omada-tp-link/) | R$ 835,91 | R$ 1.671,82 | PIX/boleto; versão e cobertura precisam de validação |
| Patch panel Cat6 24 portas | 3 | [Solução Cabos](https://www.solucaocabos.com.br/patch-panel-24-portas-cat6-dc/p) | R$ 202,35 | R$ 607,05 | PIX; verificar disponibilidade e certificação |
| Keystone Cat6 ADConnect | 53 | [Ibyte](https://www.ibyte.com.br/keystone-jack-femea-rj45-cat6-adconnect-1-unidade/p) | R$ 9,40 | R$ 498,20 | PIX; inclui 3 pontos opcionais e não inclui espelhos/caixas |
| Patch cord Cat6 1 m Furukawa | 54 | [Atera](https://www.atera.com.br/produto/35123901/Patch%2Bcord%2BU-UTP%2BFurukawa%2BCAT.6%2BGigalan-%2Bcinza-%2B1-0m) | R$ 29,00 | R$ 1.566,00 | PIX; 53 no rack e 1 para enlace entre switches; cordões nas estações e gateway são adicionais |

**Subtotal das referências com quantidade: R$ 11.569,52.** Mistura preço de ata com preços de varejo e inclui pontos opcionais: serve apenas para estudo, não é uma cotação de contratação nem o custo total. Ainda faltam quantidades e valores de cabo horizontal, cordões das estações, rack, roteador/firewall, estações, energia, canaletas, instalação e demais itens. O switch PoE estava indicado como esgotado na listagem: é referência histórica de preço, não disponibilidade confirmada.

Cabo horizontal Cat6 Furukawa SohoPlus 305 m: [R$ 1.247,90 via Pix, RPM Informática](https://loja.rpminformatica.com/cabo-de-rede-cat6-305m-furukawa-sohoplus-azul). **Não incluído no subtotal:** não há comprimento de trajetos ou número de caixas medidos. Dimensionar por trajeto individual, folgas e perdas, sem presumir que uma única caixa é suficiente. Verificar a classificação da capa e exigências do local.

O formulário antigo da Atividade 4 pede uma área sorteada da **UBS** e ata vigente, preferencialmente federal. Este estudo usa CT12, com planta de referência e premissas de laboratório; não comprova o atendimento do projeto da UBS. A ata ICISMEP é municipal/intermunicipal e sua vigência e adesão não foram confirmadas. Conferir no [PNCP](https://pncp.gov.br/app/atas?q=switch&pagina=1&status=vigente&esferas=F) a ata federal, ID, início/fim da vigência, itens e preços antes de responder ao formulário.

## Compatibilidade inicial

O [fabricante informa](https://static.tp-link.com/upload/product-overview/2026/202608/20260828/SG3452P%28UN%29%203.40_datasheet.pdf) 48 portas Gigabit PoE+ e quatro SFP no SG3452P versão 3.40. O [EAP610 é dual band](https://www.omadanetworks.com/br/business-networking/omada-wifi-ceiling-mount/eap610/); a [ficha das versões V2/V3](https://static.tp-link.com/upload/product-overview/2025/202510/20251027/Datasheet_EAP610%20V3%26V2.pdf) informa alimentação 802.3at. Confirmar versão, consumo total de APs e câmeras, orçamento PoE e uplinks para o lote efetivamente adquirido. As câmeras dependem de aprovação, e o estudo do Omada não comprova cobertura real.
