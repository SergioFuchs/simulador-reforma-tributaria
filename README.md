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

## Stack para o Dockhand

No ambiente Docker do seu servidor, crie uma stack no editor do Dockhand e cole
o YAML abaixo. Ele já publica a porta `8080` para acesso pela rede local e mantém
o banco SQLite em um volume com nome fixo.

```yaml
services:
  rtc:
    image: ghcr.io/sergiofuchs/simulador-reforma-tributaria:latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      RTC_DB: /dados/rtc.sqlite3
    volumes:
      - dados:/dados
    healthcheck:
      test: ["CMD", "python", "-c", "from urllib.request import urlopen; urlopen('http://127.0.0.1:8080/nova', timeout=5).close()"]
      interval: 30s
      timeout: 10s
      start_period: 10s
      retries: 3

volumes:
  dados:
    name: simulador-reforma-tributaria_dados
```

Inicie a stack e acesse **http://IP-DO-SERVIDOR:8080**. Se a porta já estiver
ocupada, altere somente o primeiro número, por exemplo `8088:8080`.
O webapp não possui autenticação; mantenha o acesso restrito à sua rede de confiança.

### Atualizar no Dockhand sem perder o banco

Abra a mesma stack e faça um redeploy com **Pull images** habilitado para baixar
a imagem `latest` atualizada. O contêiner será substituído e continuará usando
o arquivo `/dados/rtc.sqlite3` no volume `simulador-reforma-tributaria_dados`.
Veja as opções de redeploy no [manual do Dockhand](https://dockhand.pro/manual/).

Mantenha o nome do volume e o caminho `RTC_DB` nas próximas atualizações.
Não exclua o volume nem use a opção de remover volumes ao apagar a stack:
isso apaga as análises. O nome fixo também permite reutilizar o volume caso
a stack seja recriada com outro nome, no mesmo servidor Docker.

Se já instalou pelo `compose.yaml` deste repositório, esta stack reutiliza o mesmo
volume de produção. Pare a instalação anterior antes de iniciar a stack no Dockhand,
para evitar conflito de porta e duas instâncias acessando o mesmo banco.
Um banco existente em outro volume não é migrado automaticamente.

Antes de atualizar, faça um backup do banco: pare a stack, copie o arquivo
`rtc.sqlite3` do volume e inicie a stack novamente. O volume persiste entre
atualizações, mas não substitui um backup.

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

## Edição simultânea de análises

A partir da imagem `2026.12.14`, abrir uma análise salva reserva a edição para
o navegador atual. Em outro computador, a mesma análise fica em **somente leitura**:
é possível consultar e duplicar, mas salvar e excluir ficam bloqueados.

A reserva é renovada enquanto a tela mantém conexão com o servidor. Use
**Voltar às análises** para liberá-la ao sair. Se fechar a aba, perder a conexão
ou desligar o computador, ela expira após **3 minutos sem renovação**. Depois,
use **Reabrir para editar** no outro computador.

O controle fica no mesmo banco persistente; os campos são criados automaticamente
na atualização, preservando as análises e os resultados salvos. Mantenha os cookies
habilitados. O bloqueio controla a edição por navegador, sem identificar usuários
pelo nome nem substituir autenticação.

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
