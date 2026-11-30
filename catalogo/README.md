# Dcomp notes

Wiki colaborativa para organizar procedimentos, tutoriais internos e registros de treinamento do FarmaToxLab. Usa [DokuWiki](https://github.com/dokuwiki/dokuwiki), publicado sob a [GPL v2](https://github.com/dokuwiki/dokuwiki/blob/master/COPYING). O serviço funciona no navegador, com contas locais e histórico de alterações.

## Demonstração para a turma

| Passo | Resultado esperado | Evidência |
| --- | --- | --- |
| Abrir a URL fora da rede da EC2 | Navegador recebe a página por HTTPS com certificado válido | URL, data e resposta |
| Entrar com a conta de participante A e criar `demonstracao:procedimento` | A página aparece no espaço autorizado | Captura da página |
| Entrar com a conta de participante B e editar a mesma página | O histórico registra a edição de B | Captura do histórico |
| Tentar editar uma página somente de leitura | A wiki bloqueia a edição | Captura da permissão |
| Reiniciar o contêiner e reabrir a página | O texto e o histórico continuam disponíveis | Registro antes e depois |
| Restaurar um backup em um volume separado | A cópia contém a página, as revisões e a configuração esperadas | Data e resultado do ensaio |

Use conteúdo fictício e omita senhas, tokens e dados pessoais das evidências. Para o vídeo, mostre a topologia, abra a wiki de uma rede externa, demonstre as duas contas e mostre o histórico. Link público e vídeo devem ser adicionados após a validação na EC2.

## Ensaio local em 30/11/2026

No Docker Desktop, a imagem oficial `2026-07-14c` iniciou com o volume persistente. Duas contas fictícias editaram a mesma página e apareceram no histórico. O conteúdo ficou indisponível para visitantes anônimos, a edição da página inicial foi bloqueada para uma conta comum e o texto persistiu após reiniciar. A cópia descompactada em outro volume continha página, histórico e ACL. O exemplo de host virtual do Apache passou na checagem de sintaxe com certificado de teste. Ainda é preciso verificar o HTTPS público e a experiência de acesso na EC2.
