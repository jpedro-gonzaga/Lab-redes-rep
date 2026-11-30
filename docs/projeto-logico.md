# Projeto lógico do laboratório

O FarmaToxLab precisa de conectividade para 48 postos, Wi-Fi para a equipe e acesso a serviços autorizados. O cenário prevê dois switches gerenciáveis na sala. Distribuição, núcleo e borda são funções da rede institucional, sujeitas à confirmação com a UFS.

```mermaid
flowchart TB
  WAN["Internet e serviços institucionais"] --> EDGE["Borda e núcleo UFS"]
  EDGE --> DIST["Distribuição e roteamento entre VLANs"]
  DIST -->|Tronco 802.1Q| SW1["SW1 · acesso"]
  SW1 -->|Tronco 802.1Q| SW2["SW2 · acesso"]
  SW1 --> USERS["VLAN 10 · estações"]
  SW2 --> AP["APs · equipe"]
  SW2 --> SRV["VLAN 20 · servidor, se local"]
  SW2 --> MGMT["VLAN 30 · gerência"]
  SW2 --> CAM["VLAN 40 · câmeras, se aprovadas"]
```

## Endereçamento do ensaio isolado

As faixas privadas abaixo alimentam o [Packet Tracer](../packet-tracer/README.md). Para produção, a UFS deve atribuir prefixos, DNS, política de IPv6 e regras de borda.

| VLAN | Finalidade | Rede | Gateway | Atribuição na simulação |
| ---: | --- | --- | --- | --- |
| 10 | Estações | `10.44.10.0/26` | `10.44.10.1` | DHCP, `.10` a `.62` |
| 20 | Servidores | `10.44.20.0/27` | `10.44.20.1` | Estática, HTTPS em `10.44.20.10` |
| 30 | Gerência | `10.44.30.0/28` | `10.44.30.1` | Estática, switches `.2` e `.3`, PC `.10` |
| 40 | Câmeras | `10.44.40.0/28` | `10.44.40.1` | Estática, câmera representada por PC `.10` |

O DHCP do ensaio comporta 53 endereços na VLAN 10 e atende os 48 postos previstos. Em produção, o dimensionamento deve incluir dispositivos Wi-Fi simultâneos e margem de expansão. Wi-Fi de visitantes, quando aprovado, deve ter segmento próprio e regras institucionais.

## Matriz de fluxos

| Origem | Destino | Serviço | Ação |
| --- | --- | --- | --- |
| VLAN 10 | Gateway da VLAN 10 | DHCP e diagnóstico ICMP | Permitir no ensaio |
| VLAN 10 | Servidor `10.44.20.10` | TCP 443 | Permitir para o serviço web |
| VLAN 10 | VLANs 20, 30 e 40 | Demais protocolos e portas | Bloquear no ensaio |
| VLAN 30 | Interfaces de gerência | ICMP no ensaio. SSH ou HTTPS na rede real | Permitir a partir de origens administrativas |
| VLAN 40 | Redes de usuários, servidores e gerência | Tráfego iniciado pela VLAN 40 | Bloquear no ensaio. Definir gravador e exceções no projeto executivo |
| Navegadores da turma | Apache na EC2 | TCP 443 | Permitir durante a avaliação |
| Apache na EC2 | DokuWiki | TCP 8080 no loopback por padrão | Permitir localmente |

As ACLs preparadas cobrem o cenário restrito da simulação. O laboratório real depende de política institucional para DNS, Internet, Wi-Fi, administração e monitoramento. Consulte os [casos de teste](../packet-tracer/README.md).
