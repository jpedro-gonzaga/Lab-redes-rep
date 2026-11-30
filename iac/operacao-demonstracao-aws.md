# Roteiro de operação da Dcomp notes na AWS Academy

Situação registrada em 30/11/2026: DokuWiki instalado na instância EC2 `i-0d5cfd79f690cde4c`, região `us-east-1`, tipo `t2.micro` (1 GiB). A aplicação usa o Compose em `/home/ubuntu/farmatox-wiki/compose.yaml` e o volume Docker `farmatox-wiki_wiki-data`. O Apache existente publica a wiki por HTTPS; o contêiner inicia automaticamente enquanto a instância estiver ligada.

## Acesso dos colegas

Endereço fixo verificado em 30/11/2026: **https://52.3.114.126.sslip.io/**. O IP elástico `52.3.114.126` está associado à instância e permanece reservado enquanto não for liberado. Compartilhe esse endereço. Computadores do DCOMP podem acessar pela internet na porta **TCP 443**, se a rede local permitir HTTPS de saída. A resposta foi testada externamente, mas ainda não foi testada em um computador do DCOMP.

| Porta | Uso | Quem acessa |
| --- | --- | --- |
| 443/TCP | HTTPS da wiki no Apache | Navegadores dos colegas |
| 80/TCP | Site HTTP já existente e validação do certificado | Internet; não é o endereço de login da wiki |
| 22/TCP | SSH para administrar a EC2 | Administrador, com a chave da AWS Academy |
| 8080/TCP | DokuWiki por trás do Apache | Apenas `127.0.0.1` na própria EC2; não compartilhar como porta pública |

A wiki foi configurada com leitura pública e cadastro aberto para facilitar a demonstração. Qualquer pessoa que alcance o endereço também pode se cadastrar; use dados fictícios, acompanhe as edições e desative o cadastro quando a demonstração terminar. O formulário de cadastro foi observado na página pública; o fluxo de cadastro e edição de um colega ainda precisa ser testado.

## 1. Ligar o laboratório e conectar

1. No AWS Academy Learner Lab, clique em **Start Lab**, aguarde o indicador AWS ficar pronto e abra o console da AWS. A sessão tem duração limitada; ao terminar, as instâncias podem parar. O laboratório mantém o disco, mas não oferece disponibilidade contínua.
2. Em **EC2 → Instâncias**, região **Norte da Virgínia (`us-east-1`)**, encontre `i-0d5cfd79f690cde4c`. Confirme que está **Executando** e copie o **IPv4 público atual**. A inicialização da sessão pode religar automaticamente instâncias anteriores; confira o consumo no painel.
3. Em **Conectar → EC2 Instance Connect**, use o usuário `ubuntu`. Como alternativa, no terminal do próprio Learner Lab, com a chave `vockey` disponibilizada por ele, substitua o IP no comando:

```bash
ssh -i ~/.ssh/labsuser.pem ubuntu@IP_PUBLICO_ATUAL
```

No Windows, a chave PEM baixada deve ter permissões restritas e não deve ser compartilhada ou enviada ao repositório. Se o SSH não responder, aguarde o boot, confira o IP e o estado da instância e tente novamente. Uma reinicialização da instância recuperou o acesso em 30/11; isso não identifica definitivamente a causa da falha.

## 2. Verificar e iniciar a wiki na EC2

No terminal **da instância**, execute:

```bash
cd ~/farmatox-wiki
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
sudo systemctl status apache2 --no-pager
curl -s -o /dev/null -w 'Wiki local: HTTP %{http_code}\n' http://127.0.0.1:8080/
```

O contêiner deve aparecer como `healthy`; durante o primeiro minuto pode aparecer `health: starting`. A resposta local normalmente é HTTP 200. A aplicação já configurada não exige repetir o instalador; não execute `docker compose down -v`, pois isso remove o volume e os dados. Para diagnóstico:

```bash
sudo docker compose logs --tail 100 dokuwiki
sudo apache2ctl configtest
sudo systemctl status apache2 --no-pager
free -h
df -h /
```

## 3. Conferir endereço e certificado

Com o IP elástico associado, abra a URL acima em outro dispositivo, conectado por outra rede, e confira o cadeado. A porta pública do instalador deve responder 403:

```bash
curl -I https://52.3.114.126.sslip.io/install.php
```

**Se o IP elástico for liberado, trocado ou desassociado**, a URL anterior e seu certificado não passam a valer para outro IP. O nome usado nesta demonstração deriva do IP, e o Apache tem o nome e o caminho do certificado antigos em `/etc/apache2/sites-available/farmatox-wiki.conf`. Não peça aos colegas para ignorar aviso de certificado. Para restabelecer HTTPS, verifique se o novo IP é alcançável na porta 80 e se o nome `NOVO_IP.sslip.io` resolve para esse IP; então emita um certificado para o novo nome e atualize o `ServerName`, `SSLCertificateFile` e `SSLCertificateKeyFile` do virtual host. Exemplo, na EC2, substituindo o valor de `NOVO_IP`:

```bash
NOVO_IP=SUBSTITUA_PELO_IPV4_ATUAL
NOME="${NOVO_IP}.sslip.io"
getent ahostsv4 "$NOME"
sudo certbot certonly --webroot -w /var/www/html -d "$NOME"
sudo nano /etc/apache2/sites-available/farmatox-wiki.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

No arquivo, atualize os três campos com o nome novo e os caminhos informados pelo Certbot; mantenha o bloqueio de `/install.php` e o proxy para `127.0.0.1:8080`. Execute o reload apenas se `configtest` retornar `Syntax OK`. Abra `https://NOVO_IP.sslip.io/` de outra rede e verifique o certificado e o bloqueio do instalador antes de compartilhar. A emissão depende de DNS, conectividade, regras de entrada e disponibilidade/limites da autoridade certificadora. Um nome estável exige planejamento próprio; o IP elástico atual está configurado, e não há domínio pago.

## 4. Ensaio com a turma

1. Em outro computador, abra o endereço HTTPS atualizado sem instalar o Docker nem usar a porta 8080.
2. Confirme a leitura pública; peça a um colega que crie uma conta e entre. Teste com dados fictícios.
3. Crie uma página de demonstração, faça uma edição com outra conta e confira o histórico. Registre o resultado e, se possível, teste numa máquina do DCOMP.
4. Depois da aula, no painel de administração, desative o cadastro aberto se ele não for mais necessário. Faça backup do volume antes de alterações maiores e teste a restauração em outro volume.

A taxa exibida para a t2.micro no console era US$ 0,0116/h de computação; armazenamento, IPv4 e outros recursos podem gerar cobranças adicionais. O painel do laboratório mostrou US$ 1,60 de US$ 50 utilizados, com atualização atrasada. Monitore o saldo; o disco EBS continua gerando custo quando a instância está parada. Evite deixar recursos desnecessários ligados.

O endereço elástico tem custo mesmo com a instância parada: a [tabela de preços da AWS](https://aws.amazon.com/vpc/pricing/) informa US$ 0,005 por hora para IPv4 público em uso ou ocioso (aproximadamente US$ 3,60 por 30 dias contínuos), sujeito às regras e créditos aplicáveis. Ao liberar o IP, perde-se o endereço fixo. O laboratório ainda precisa estar ativo e a instância ligada para a wiki responder.
