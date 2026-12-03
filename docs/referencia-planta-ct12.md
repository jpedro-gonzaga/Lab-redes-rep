# Referência de planta — CT12 para o estudo FarmaToxLab

A professora disponibilizou no Classroom, em [Termo de Referência de Projeto de Laboratório de Informática](https://classroom.google.com/u/5/c/ODc0OTgxOTMxOTAz/m/ODk3NDAwMTA2MDQw/details), o arquivo `recorte-planta-baixa.png` junto ao edital de referência. O desenho identifica **Laboratório CT12**, área indicada de **72,63 m²** e **47 alunos**. Para prosseguir neste estudo, por orientação do aluno, considera-se aceita a CT12 como referência e as cotas `726` e `1006` como centímetros, equivalentes a 7,26 m e 10,06 m. Isso é uma premissa do trabalho, não um registro de confirmação direta da professora ou de vistoria.

A planta é uma **referência didática de sala de aula fornecida pela professora**. Não foi encontrada evidência de que represente as instalações reais do grupo FarmaToxLab. Os 47 postos de aluno e um posto de professor no projeto são uma hipótese de dimensionamento baseada na referência; não comprovam demanda real do grupo.

## Estudo no Omada

Foi criado o [projeto FarmaToxLab - CT12 preliminar no Omada](https://use1-design.tplinkcloud.com/#/projectDetail/01a22e7b7d367693ba9875e58b27a304/floorPlan/01a22e7d07d17e379a3fcd5bf3c18ebb), cenário Campus, separado do projeto da UBS. A imagem fornecida pela professora foi importada no andar **CT12 - referencia**. A cópia baixada está em `Downloads/recorte-planta-baixa.png`.

Foi aplicada uma escala de projeto de 10,06 m ao trecho correspondente à cota vertical `1006`. A precisão do traçado e os comprimentos reais ainda dependem de conferência; não usar a escala como medição definitiva de cabos. O pé-direito de 3 m é o valor padrão adotado no Omada, sem confirmação na planta.

Foram posicionados provisoriamente dois pontos de acesso EAP610, um switch SG3452P PoE e um SG3452. O contorno da sala foi desenhado como parede de tijolos, material adotado apenas para simulação. Duas linhas Cat6 representam a ligação esquemática dos APs ao switch PoE; as diagonais não são os percursos físicos de instalação. Em 03/12 foi adicionada a interligação dos switches; a topologia do Omada mostra os dois switches e os dois APs conectados. Os postos, as rotas reais e os detalhes do rack ainda precisam ser representados. O valor de USD 0 exibido na lista não constitui orçamento. Os modelos e suas posições devem ser confrontados com o projeto lógico e com as necessidades reais antes da definição.

O [relatório preliminar em PDF atualizado em 03/12](omada/ct12-relatorio-03-12.pdf) inclui a topologia, a planta, a lista e mapas simulados; a [planilha preliminar do Omada](omada/ct12-lista-preliminar.xlsx) é a exportação anterior de 30/11 e precisa ser atualizada. Os 12 m de Cat6 listados são distâncias lineares aproximadas somente dos enlaces desenhados; não representam o cabeamento completo nem incluem desvios e reservas. Os arquivos incluem uma página de 6 GHz gerada pelo Omada, que não demonstra cobertura dos APs EAP610. Não tratar a simulação como medição real. O link de compartilhamento de topologia dentro do relatório expira em sete dias; o desenho incorporado continua no PDF.

Completar o rack proposto, os pontos e possíveis trajetos, identificando como **proposta** o que não constar da planta. Conferir portas e PoE, atualizar a planilha de materiais e preparar orçamento com preços e fontes verificáveis.

O [documento de entregáveis](https://classroom.google.com/u/5/c/ODc0OTgxOTMxOTAz/m/ODk5MTU2NDU5Mjcy/details) pede planta de infraestrutura e cabos, diagrama de rack e planilha gerada no Omada com BOM; não foi identificada exigência de arquivo AutoCAD nas instruções examinadas.
