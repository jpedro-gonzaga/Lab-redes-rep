# Requisitos e evidências de aceitação

| Requisito | Critério de verificação | Evidência a anexar |
| --- | --- | --- |
| Conectar até 48 postos e prever dispositivos de infraestrutura | Identificadores batem entre planta, painéis, switches e lista de materiais | Planta em escala e inventário após vistoria |
| Segmentar usuários, servidores, gerência e câmeras | VLAN, prefixo, gateway, uplink e regra documentados | Arquivo `.pkt` e saídas de configuração |
| Autorizar a wiki e bloquear fluxos internos indevidos | Cliente abre HTTPS no servidor de teste e falha ao tentar alcançar gerência | Evidências do [roteiro de simulação](../packet-tracer/README.md) |
| Apresentar orçamento verificável | Quantidades, modelo, preço, fonte e vigência por item | [BOM](lista-materiais.csv) com pesquisa de preços finalizada |
| Reproduzir a instalação do DokuWiki | Instalação com versão conhecida e volume persistente | [Compose e manual](../iac/README.md) e registro de implantação |
| Permitir interação da turma | Dois colegas acessam de outra rede, criam e editam conteúdo com contas distintas | Histórico de revisões, URL e data |
| Controlar acesso e recuperar a wiki | Edição limitada ao espaço autorizado. Backup restaurável em outro volume | Resultado no [roteiro da demonstração](../catalogo/README.md) |

Para cada execução, registrar data, ambiente, versão, origem, destino, resultado esperado e resultado observado. Usar dados fictícios e preservar credenciais e endereços privados das evidências públicas.
