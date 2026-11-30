# Zonas e controles de acesso

Revisão de 30/11/2026. A política da rede física está condicionada às regras da UFS. A simulação ensaia controles entre VLANs em um ambiente isolado.

```mermaid
flowchart LR
  U["Estações · VLAN 10"] --> A["R1 · ACL de entrada"]
  A -->|TCP 443| S["Servidor de teste · VLAN 20"]
  A -. bloqueia .-> G["Gerência · VLAN 30"]
  A -. bloqueia .-> C["Câmeras · VLAN 40"]
  subgraph EC2["Ambiente da demonstração"]
    B["Colegas · navegador"] -->|HTTPS| F["Grupo de segurança"]
    F --> P["Apache · TLS"]
    P -->|127.0.0.1| W["DokuWiki · autenticação e ACL"]
  end
```

| Limite | Controle | Verificação |
| --- | --- | --- |
| Usuários e redes internas | ACL no roteador com exceção para o HTTPS do servidor | PT03 e PT04 no [roteiro](../packet-tracer/README.md) |
| Câmeras e gerência | ACL de entrada na VLAN 40 | PT06 no [roteiro](../packet-tracer/README.md) |
| Internet e EC2 | Grupo de segurança permite HTTPS. Apache encaminha ao serviço local | Acesso de uma rede externa e confirmação de que o instalador está bloqueado |
| Participantes e conteúdo | Conta individual, wiki fechada e edição no espaço `demonstracao` | Duas contas criam e editam a mesma página. Uma página de leitura permanece protegida |

Consulte o [plano lógico](projeto-logico.md) para os endereços e a [configuração de implantação](../iac/README.md) para os controles da EC2.
