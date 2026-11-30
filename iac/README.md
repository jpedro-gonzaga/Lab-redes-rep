# Instalação do DokuWiki no Ubuntu

Para a instância já instalada e as instruções de início da apresentação, consulte o [roteiro de operação na AWS Academy](operacao-demonstracao-aws.md). A política de wiki fechada descrita abaixo é uma opção mais restritiva; a demonstração atual foi configurada com leitura pública e cadastro aberto.

O Compose usa a [imagem oficial](https://github.com/dokuwiki/docker) e o volume `wiki-data` guarda páginas, configurações e contas. O Apache da EC2 recebe as requisições públicas e encaminha para o contêiner pela interface local. A porta do contêiner permanece vinculada a `127.0.0.1`.

## 1. Inicialização

Tenha o [Docker Engine e o plugin Compose](https://docs.docker.com/engine/install/ubuntu/) instalados. Na raiz do projeto:

```bash
docker compose -f iac/compose.yaml config --quiet
docker compose -f iac/compose.yaml up -d
docker compose -f iac/compose.yaml ps
curl -fsS http://127.0.0.1:8080/install.php > /dev/null
```

Se a porta local 8080 estiver ocupada, defina `DOKUWIKI_PORT` e use a mesma porta no túnel e no proxy. Para iniciar a configuração a partir de outra máquina com acesso SSH, use o túnel abaixo e abra `http://localhost:8080/install.php` no navegador local.

```bash
ssh -N -L 8080:127.0.0.1:8080 ubuntu@HOST_DA_EC2
```

No instalador, use **Dcomp notes** como nome, crie a conta administrativa, selecione a política *wiki fechada* e desabilite o cadastro aberto. Crie contas individuais no grupo `turma`. No gerenciador de ACLs, mantenha `@ALL` sem acesso e retire a permissão ampla de escrita que a política inicial concede a `@user`. Para `@turma`, conceda leitura na raiz e criação de páginas em `demonstracao:*`. Essa permissão inclui editar páginas nesse espaço. Deixe anexos e exclusão fora desse grupo. Confira as permissões com uma conta comum e em janela anônima.

## 2. Publicação na EC2

Aponte um nome DNS para o endereço público escolhido e obtenha um certificado válido que cubra esse nome. Use um host virtual HTTPS próprio no Apache. Habilite os módulos `ssl`, `headers`, `proxy` e `proxy_http` e ajuste nome, caminhos e porta em [apache-vhost.conf.example](apache-vhost.conf.example). Salve a configuração no diretório `sites-available`, habilite o site e rode `sudo apache2ctl configtest` antes de recarregar com `sudo systemctl reload apache2`.

Permita TCP 443 no [grupo de segurança da EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-rules-reference.html#sg-rules-web-server) para as origens necessárias à avaliação. Teste o endereço HTTPS de uma rede externa e verifique também se o site que já estava no Apache continua respondendo. A URL pública deve servir uma página da wiki e devolver HTTP 403 em `/install.php`.

## 3. Operação e recuperação

Use `docker compose -f iac/compose.yaml logs --tail 100 dokuwiki` para diagnóstico e `docker stats --no-stream` para medir o consumo durante a demonstração. Para backup consistente, pare o contêiner em uma janela combinada e copie o volume completo, preservando permissões. Reinicie a wiki e valide o backup em outro volume antes de depender da restauração. Volume, arquivos de backup e credenciais devem ficar fora do repositório.

O ensaio local e a verificação externa têm critérios no [roteiro](../catalogo/README.md).
