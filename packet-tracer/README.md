# Packet Tracer · rede do FarmaToxLab

O cenário representa uma sala com amostras de cada segmento. A contagem de equipamentos e portas da implantação está no [projeto físico](../docs/projeto-fisico.md). A topologia segue o [projeto lógico](../docs/projeto-logico.md).

**Situação** — montagem descrita e comandos preparados. Salvar `farmatoxlab.pkt` após montar e testar no Cisco Packet Tracer.

```mermaid
flowchart LR
  R1["R1 · Cisco 2911"] ---|G0/0 ↔ G0/1| SW1["SW1 · 2960"]
  SW1 ---|G0/2 ↔ G0/1| SW2["SW2 · 2960"]
  SW1 ---|F0/1| A["PC-A · VLAN 10"]
  SW2 ---|F0/1| B["PC-B · VLAN 10"]
  SW2 ---|F0/2| S["SRV01 · VLAN 20"]
  SW2 ---|F0/3| G["PC-GER · VLAN 30"]
  SW2 ---|F0/4| C["PC-CAM · VLAN 40"]
```

## Montagem

1. Adicione um Cisco 2911, dois switches 2960, quatro PCs e um Server-PT. Faça as ligações Ethernet do diagrama com a seleção automática de cabos.
2. Em cada console IOS, recuse o assistente inicial se aparecer. Aplique os comandos na sequência [R1](configs/r1.txt), [SW1](configs/sw1.txt) e [SW2](configs/sw2.txt). Selecione DHCP em PC-A e PC-B.
3. Configure os demais hosts usando a tabela. Em SRV01, habilite HTTPS em `Services → HTTP` e deixe HTTP desligado. Use a página de teste do servidor para identificar o FarmaToxLab.
4. Execute os testes abaixo. Capture as evidências e salve `farmatoxlab.pkt` nesta pasta quando a topologia estiver validada.

| Dispositivo | Porta do switch | IP | Máscara | Gateway |
| --- | --- | --- | --- | --- |
| PC-A | SW1 F0/1 | DHCP | DHCP | DHCP |
| PC-B | SW2 F0/1 | DHCP | DHCP | DHCP |
| SRV01 | SW2 F0/2 | `10.44.20.10` | `255.255.255.224` | `10.44.20.1` |
| PC-GER | SW2 F0/3 | `10.44.30.10` | `255.255.255.240` | `10.44.30.1` |
| PC-CAM | SW2 F0/4 | `10.44.40.10` | `255.255.255.240` | `10.44.40.1` |

## Testes de aceitação

| ID | Ação | Esperado |
| --- | --- | --- |
| PT01 | `ipconfig` nos dois PCs de usuários | Ambos recebem IPs distintos a partir de `10.44.10.10` |
| PT02 | Em PC-A, `ping` para PC-B | Resposta entre os dois switches na VLAN 10 |
| PT03 | No navegador do PC-A, abrir `https://10.44.20.10` | Página HTTPS do servidor simulado |
| PT04 | Em PC-A, `ping 10.44.30.10` | Bloqueio. Conferir contador da ACL USUARIOS |
| PT05 | Em PC-GER, `ping 10.44.30.2` e `ping 10.44.30.3` | Resposta dos dois switches |
| PT06 | Em PC-CAM, `ping 10.44.30.10` | Bloqueio. Conferir contador da ACL CAMERAS |
| PT07 | Em PC-A, `ping 10.44.10.1` | Resposta do gateway pela exceção de diagnóstico |

Nos switches, confira `show vlan brief` e `show interfaces trunk`. No roteador, use `show ip interface brief`, `show ip dhcp binding` e `show access-lists`. Se o primeiro ping esperar resolução ARP, repita antes de registrar o resultado. O Server-PT valida o caminho de rede. Contas, revisão e persistência do DokuWiki são verificadas no [ambiente da aplicação](../catalogo/README.md).

[Instalação oficial do simulador](https://www.netacad.com/resources/lab-downloads).
