# Simulador Reforma Tributária

Repositório de distribuição do webapp. Contém somente a configuração de execução,
instruções e o fluxo de publicação da imagem Docker. O desenvolvimento dos fontes
é mantido fora deste repositório.

A imagem inclui os arquivos Python, HTML e JavaScript necessários à execução.
Esses arquivos podem ser extraídos de uma imagem pública. Bancos de dados,
análises salvas, backups e credenciais não fazem parte do pacote distribuído.

## Instalar no servidor

Requer Docker com suporte a contêineres Linux e Docker Compose. A imagem desta
distribuição é para Linux x86-64 (`linux/amd64`), inclusive no Docker Desktop com
contêineres Linux.

Baixe o `compose.yaml` deste repositório ou clone apenas esta distribuição:

```sh
git clone https://github.com/SergioFuchs/simulador-reforma-tributaria.git
cd simulador-reforma-tributaria
docker compose pull
docker compose up -d
```

Acesse **http://127.0.0.1:8080** no servidor. Para mudar a porta, a imagem ou a
interface de rede, copie `.env.example` para `.env` e ajuste os valores. O arquivo
`.env` não deve ser enviado ao repositório.

## Atualizar

```sh
docker compose pull
docker compose up -d
```

As análises ficam no volume Docker `simulador-reforma-tributaria_dados`, preservado
nas atualizações. `docker compose down -v` remove esse volume e seus dados.
Este volume é independente do volume do ambiente de desenvolvimento.

Para fixar uma versão, defina `RTC_IMAGE` no `.env` com a tag da release, por exemplo:

```dotenv
RTC_IMAGE=ghcr.io/sergiofuchs/simulador-reforma-tributaria:2026.12.13
```

## Executar pelo pacote de uma release

As releases também podem disponibilizar o arquivo `webapp-linux-amd64.tar.gz` e
seu checksum SHA-256. Após baixar o pacote, confirme o checksum e importe a imagem:

```sh
sha256sum -c webapp-linux-amd64.tar.gz.sha256
docker load --input webapp-linux-amd64.tar.gz
docker compose up -d
```

O pacote contém as tags da versão e `latest`. A importação local dispensa o pull
inicial do registro; para futuras atualizações, baixe outra release ou use o registro.

## Publicação

O build da imagem ocorre no ambiente local de desenvolvimento. Uma release recebe
a imagem pronta e seu checksum. O workflow deste repositório verifica o checksum e
publica as tags da versão e `latest` no GitHub Container Registry, sem receber um
checkout dos fontes da aplicação.

As imagens desta distribuição podem ser baixadas sem login; o pull anônimo da
versão `2026.12.13` foi verificado. Ao criar outro pacote, confira a visibilidade
separadamente da visibilidade do repositório. Veja a
[documentação de acesso e visibilidade do GitHub Packages](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility).

O simulador é didático. As hipóteses e alíquotas são fornecidas pelo usuário.
