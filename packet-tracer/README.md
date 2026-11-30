# Packet Tracer · rede do FarmaToxLab

O cenário representa uma sala com amostras de cada segmento. A contagem de equipamentos e portas da implantação está no [projeto físico](../docs/projeto-fisico.md). A topologia segue o [projeto lógico](../docs/projeto-logico.md).

Abra [farmatoxlab.pkt](farmatoxlab.pkt) no Cisco Packet Tracer 9.0.1. A topologia está montada e configurada. Após abrir, aguarde a convergência dos enlaces ou use **Fast Forward Time**.

```mermaid
flowchart LR
  R1["R1 · Cisco 2911"] ---|G0/0 ↔ F0/1| SW1["SW1 · 2960"]
  SW1 ---|F0/2 ↔ F0/1| SW2["SW2 · 2960"]
  SW1 ---|F0/3| A["PC-A · VLAN 10"]
  SW2 ---|F0/2| B["PC-B · VLAN 10"]
  SW2 ---|F0/3| S["SRV01 · VLAN 20"]
  SW2 ---|F0/4| G["PC-GER · VLAN 30"]
  SW2 ---|F0/5| C["PC-CAM · VLAN 40"]
```

## Reprodução da montagem

1. Adicione um Cisco 2911, dois switches 2960, quatro PCs e um Server-PT. Faça as ligações Ethernet do diagrama com a seleção automática de cabos.
2. Em cada console IOS, recuse o assistente inicial se aparecer. Aplique os comandos na sequência [R1](configs/r1.txt), [SW1](configs/sw1.txt) e [SW2](configs/sw2.txt). Selecione DHCP em PC-A e PC-B.
3. Configure os demais hosts usando a tabela. Em SRV01, habilite HTTPS em `Services → HTTP` e deixe HTTP desligado. Use a página de teste do servidor para identificar o FarmaToxLab.
4. Execute os testes abaixo e salve o cenário como um arquivo `.pkt`.

| Dispositivo | Porta do switch | IP | Máscara | Gateway |
| --- | --- | --- | --- | --- |
| PC-A | SW1 F0/3 | DHCP | DHCP | DHCP |
| PC-B | SW2 F0/2 | DHCP | DHCP | DHCP |
| SRV01 | SW2 F0/3 | `10.44.20.10` | `255.255.255.224` | `10.44.20.1` |
| PC-GER | SW2 F0/4 | `10.44.30.10` | `255.255.255.240` | `10.44.30.1` |
| PC-CAM | SW2 F0/5 | `10.44.40.10` | `255.255.255.240` | `10.44.40.1` |

## Testes de aceitação

| ID | Ação | Resultado observado no Packet Tracer 9.0.1 |
| --- | --- | --- |
| PT01 | Solicitar DHCP nos dois PCs de usuários | PC-A recebeu `10.44.10.10` e PC-B recebeu `10.44.10.11` |
| PT02 | Enviar PDU ICMP de PC-A para PC-B | PDU bem-sucedida entre os dois switches |
| PT03 | No navegador do PC-A, abrir `https://10.44.20.10` | Carregou a página “FarmaToxLab · Dcomp notes” |
| PT04 | Enviar PDU ICMP de PC-A para PC-GER | PDU sem sucesso, conforme a política da VLAN 10 |
| PT05 | Em PC-GER, `ping 10.44.30.2` e `ping 10.44.30.3` | Quatro respostas de cada switch, sem perda |
| PT06 | Enviar PDU ICMP de PC-CAM para PC-GER | PDU sem sucesso, conforme a política da VLAN 40 |
| PT07 | Em PC-A, `ping 10.44.10.1` | Gateway respondeu pela exceção de diagnóstico |

Nos switches, confira `show vlan brief` e `show interfaces trunk`. No roteador, use `show ip interface brief`, `show ip dhcp binding` e `show access-lists`. Se o primeiro ping esperar resolução ARP, repita antes de registrar o resultado. O Server-PT valida o caminho de rede. Contas, revisão e persistência do DokuWiki são verificadas no [ambiente da aplicação](../catalogo/README.md).

[Instalação oficial do simulador](https://www.netacad.com/resources/lab-downloads).
