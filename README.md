# FarmaToxLab · Dcomp notes

Projeto de infraestrutura de rede e wiki colaborativa para o FarmaToxLab. Trabalho de Laboratório de Redes de Computadores, turma 01, Universidade Federal de Sergipe.

**Responsável técnico:** João Pedro Andrade Sá Gonzaga.

## Contexto e escopo

A proposta atende uma sala de laboratório e dá à equipe um lugar comum para documentar procedimentos e treinamentos. O histórico da wiki facilita acompanhar quem alterou cada procedimento. A rede prevê 48 postos, reserva de portas e separação de estações, servidores e gerência.

A entrega cobre projeto lógico e físico, lista de materiais, simulação e implantação de uma wiki de demonstração. Obras, aquisição de equipamentos e mudanças na rede institucional dependem de vistoria e aprovação da UFS.

## Navegação

| Entregável | Onde consultar | Situação |
| --- | --- | --- |
| Requisitos e aceitação | [Rastreabilidade](docs/requisitos-e-validacao.md) | Critérios e evidências previstas |
| Projeto lógico | [Topologia, VLANs e fluxos](docs/projeto-logico.md) | Proposta didática |
| Segurança | [Zonas e controles de acesso](docs/seguranca.md) | Política proposta e casos de teste |
| Projeto físico | [Planta conceitual e rack](docs/projeto-fisico.md) | Medições e vistoria pendentes |
| Materiais e orçamento | [BOM](docs/lista-materiais.csv) e [pesquisa de preços](docs/pesquisa-precos.md) | Subtotal parcial; medições e ata vigente pendentes |
| Simulação | [Arquivo Packet Tracer](packet-tracer/farmatoxlab.pkt) e [roteiro de validação](packet-tracer/README.md) | DHCP, HTTPS e segmentação verificados no simulador |
| Instalação | [Manual Ubuntu e AWS](iac/README.md) | Instalado na EC2; [roteiro de operação](iac/operacao-demonstracao-aws.md) |
| Serviço e apresentação | [Ficha do catálogo e roteiro de demonstração](catalogo/README.md) | HTTPS externo respondeu; teste no DCOMP e gravação pendentes |

## Dois ambientes de validação

```mermaid
flowchart LR
  subgraph LAB["Rede do laboratório no Packet Tracer"]
    PC["Estações de teste"] --> SW["Switches de acesso"]
    SW --> R["Roteamento entre VLANs e ACL"]
    R --> S["Servidor HTTPS simulado"]
  end
  subgraph AWS["Demonstração na EC2"]
    T["Colegas e professora"] -->|HTTPS| A["Apache"]
    A -->|Loopback| W["DokuWiki"]
    W --> V[("Volume persistente")]
  end
```

Na simulação, o servidor HTTPS genérico representa o fluxo de rede. Na EC2, a turma interage com o DokuWiki e a equipe valida as permissões e a persistência da aplicação. A implantação física no campus depende de levantamento e aprovação institucional.

O [Compose](iac/compose.yaml) instala a imagem oficial do DokuWiki com versão fixa e publica o serviço apenas no loopback. Para iniciar em uma máquina com Docker Compose, execute `docker compose -f iac/compose.yaml up -d` e siga o [manual](iac/README.md).

## Atividade 2

O [Compose da atividade com Zipline](docker-compose.yml) e o [histórico original](historico-atividade2.txt) continuam disponíveis na raiz.

Estrutura de referência consultada: [projeto de Diogo Jandiroba](https://github.com/diogojandiroba1/CKAN_Web_Lab_Redes).

Para acompanhamento, consulte a [conferência de pendências](docs/pendencias-entrega.md), o [manual executivo](catalogo/manual-executivo.md) e o [roteiro de vídeo](catalogo/roteiro-video.md).
