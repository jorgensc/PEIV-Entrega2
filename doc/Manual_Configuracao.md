# Manual de Configuração - JCondo

Passo a passo para configurar o servidor do JCondo do zero: computador, banco de dados, aplicação, túnel, GitHub e celular. Cada etapa tem o comando, o que aparece na tela e como conferir.

## Sumário

1. [O que vai ser configurado](#1-o-que-vai-ser-configurado)
2. [Requisitos](#2-requisitos)
3. [Preparar o computador](#3-preparar-o-computador)
4. [Configuração automática (scripts)](#4-configuração-automática-scripts)
5. [Configuração manual (sem os scripts)](#5-configuração-manual-sem-os-scripts)
6. [Configurações da aplicação](#6-configurações-da-aplicação)
7. [GitHub e publicação de versões](#7-github-e-publicação-de-versões)
8. [App no celular](#8-app-no-celular)
9. [Endereço fixo (opcional)](#9-endereço-fixo-opcional)
10. [Operação do dia a dia](#10-operação-do-dia-a-dia)
11. [Desenvolvimento local](#11-desenvolvimento-local)
12. [Conferência final](#12-conferência-final)
13. [Problemas comuns](#13-problemas-comuns)

## 1. O que vai ser configurado

O JCondo roda em servidor próprio (self-hosted) e é publicado na internet pelo Cloudflare Tunnel. Na Entrega 1 a opção era o Microsoft Azure; na configuração, a hospedagem passou para servidor próprio, porque a nuvem dependia de conta institucional e de crédito com prazo. O túnel resolve os pontos fracos do self-host: não precisa de IP público nem de porta aberta no roteador, entrega HTTPS e deixa o banco e a aplicação fora da rede. O custo é zero.

| # | Peça | Onde fica | Função |
|---|---|---|---|
| 1 | MySQL 8.4 | `127.0.0.1:3306` | guarda os dados |
| 2 | JCondo (`jcondo.jar`, Java 21) | `127.0.0.1:8080` | painel, app do morador e API |
| 3 | cloudflared | no computador | abre o túnel até a Cloudflare |
| 4 | Cloudflare | internet | entrega `https://<nome>.trycloudflare.com` |

**usuário** → **Cloudflare** (HTTPS) → **túnel** → **JCondo** (`127.0.0.1:8080`) → **MySQL** (`127.0.0.1:3306`)

`127.0.0.1` quer dizer "este computador": banco e aplicação só aceitam conexões locais. O túnel é aberto de dentro para fora, por isso não se mexe no roteador nem no firewall.

## 2. Requisitos

| Item | Mínimo |
|---|---|
| Sistema | Windows 10 ou 11 (64 bits) |
| Memória | 4 GB (o JCondo usa cerca de 430 MB e o MySQL cerca de 240 MB) |
| Disco | 2 GB livres |
| Java | JDK 21 |
| Internet | para baixar os programas e manter o túnel |
| Git | opcional (dá para baixar o ZIP pelo site) |

## 3. Preparar o computador

### 3.1 JDK 21

1. Baixe o **Temurin 21 (LTS)** para Windows x64 (`.msi`) em https://adoptium.net.
2. Na instalação, marque **Set JAVA_HOME variable** e **Add to PATH**.
3. Abra um terminal **novo** e confira:

```
java -version
```

Deve aparecer a versão `21`.

### 3.2 Projeto

```
git clone https://github.com/jorgensc/PEIV-Entrega2.git
cd PEIV-Entrega2
```

Sem Git: no GitHub, **Code > Download ZIP** e extraia. A pasta deve ter `app`, `infra` e `doc`.

## 4. Configuração automática (scripts)

Use sempre os arquivos `.cmd` da pasta `infra`. O Windows bloqueia a execução direta dos `.ps1`; o `.cmd` libera só aquela execução, sem mudar a segurança do Windows.

### 4.1 Instalar (uma vez)

```
infra\instalar.cmd
```

| Mensagem na tela | O que o script faz |
|---|---|
| `==> Conferindo o Java 21` | roda `java -version` e para se for anterior ao 21 |
| `==> Criando as pastas em ...` | cria `JCondoServidor` com `downloads`, `app`, `logs` e `dados` |
| `==> Baixando o cloudflared (tunel da Cloudflare)` | baixa o `cloudflared.exe` do GitHub oficial da Cloudflare |
| `==> Baixando e extraindo o MySQL 8.4.3` | baixa o ZIP oficial (cerca de 250 MB) e extrai em `JCondoServidor\mysql` |
| `==> Configurando o MySQL (so acesso local)` | escreve o `my.ini` (seção 5.2) e inicializa a pasta de dados |
| `==> Gerando as senhas e o segredo do JWT` | gera senhas aleatórias ou reaproveita o `config.json` existente |
| `==> Subindo o MySQL e criando o banco jcondo` | define a senha do root, cria o banco e o usuário `jcondo` |
| `==> Copiando a aplicacao` | gera o `jcondo.jar` com o Maven (se preciso) e copia para `app\` |

No final aparece `Servidor instalado em C:\Users\<usuário>\JCondoServidor`.

As senhas ficam em `JCondoServidor\config.json`, fora do repositório:

| Campo | Uso |
|---|---|
| `mysqlRootSenha` | administrador do MySQL |
| `dbUsuario` / `dbSenha` | usuário da aplicação no banco |
| `jwtSecret` | assinatura dos tokens da API |
| `porta` | porta local da aplicação (padrão `8080`) |

### 4.2 Colocar no ar

```
infra\iniciar.cmd
```

```
==> MySQL
  no ar em 127.0.0.1:3306
==> Aplicacao JCondo
  no ar em http://localhost:8080 (health: UP)
==> Tunel da Cloudflare (HTTPS publico)
============================================================
 JCondo no ar
 Painel do sindico : https://<nome>.trycloudflare.com/login
 App do morador    : https://<nome>.trycloudflare.com/app/
 API (Swagger)     : https://<nome>.trycloudflare.com/swagger-ui/index.html
 Health check      : https://<nome>.trycloudflare.com/actuator/health
 Para desligar     : infra\parar.cmd
============================================================
```

O `<nome>` muda cada vez que o túnel é aberto e fica salvo em `JCondoServidor\url-publica.txt`. Opções: `-SemTunel` (só `http://localhost:8080`) e `-NaoAbrirNavegador`.

### 4.3 Primeiro teste

1. `<endereço>/actuator/health` mostra `{"status":"UP",...}`.
2. `<endereço>/login` com `sindico@jcondo.com` / `sindico123` abre o Painel.
3. `<endereço>/app/` com `ana.souza@email.com` / `morador123` mostra "Olá, Ana".
4. `<endereço>/swagger-ui/index.html` mostra a "JCondo API".

Os dados de demonstração são criados quando a aplicação sobe com o banco vazio. Outros moradores: `bruno.lima`, `carla.rocha`, `diego.alves` e `eduarda.martins` (`@email.com`), senha `morador123`.

### 4.4 Desligar

```
infra\parar.cmd
```

Fecha o túnel, para a aplicação e desliga o MySQL de forma limpa. Os dados continuam salvos.

## 5. Configuração manual (sem os scripts)

O que os scripts fazem, comando por comando, no PowerShell. Os exemplos usam `C:\JCondoServidor`.

### 5.1 Pastas

```
mkdir C:\JCondoServidor
mkdir C:\JCondoServidor\app
mkdir C:\JCondoServidor\logs
mkdir C:\JCondoServidor\dados
```

### 5.2 MySQL

**a) Baixar:** https://cdn.mysql.com/archives/mysql-8.4/mysql-8.4.3-winx64.zip. Extraia e renomeie para `C:\JCondoServidor\mysql` (deve existir `bin\mysqld.exe`).

**b) Criar `C:\JCondoServidor\mysql\my.ini`:**

```ini
[mysqld]
basedir=C:/JCondoServidor/mysql
datadir=C:/JCondoServidor/dados/mysql
port=3306
bind-address=127.0.0.1
mysqlx=OFF
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
default-time-zone='-03:00'
max_connections=50
innodb_buffer_pool_size=256M
log-error=C:/JCondoServidor/logs/mysql-erros.log

[client]
port=3306
default-character-set=utf8mb4
```

| Linha | Por que está aí |
|---|---|
| `bind-address=127.0.0.1` | o banco só aceita conexões do próprio computador |
| `mysqlx=OFF` | desliga o protocolo extra da porta 33060, que não é usado |
| `utf8mb4` / `utf8mb4_unicode_ci` | acentos, emojis e comparação de textos em português |
| `default-time-zone='-03:00'` | horário de Brasília |
| `max_connections=50` | limite de conexões (a aplicação usa no máximo 5) |
| `innodb_buffer_pool_size=256M` | memória de cache do banco |

**c) Inicializar a pasta de dados** (cria o `root` sem senha):

```
C:\JCondoServidor\mysql\bin\mysqld.exe --defaults-file=C:\JCondoServidor\mysql\my.ini --initialize-insecure
```

**d) Ligar o MySQL** (em outra janela, que fica aberta):

```
C:\JCondoServidor\mysql\bin\mysqld.exe --defaults-file=C:\JCondoServidor\mysql\my.ini
```

**e) Senha, banco e usuário** (`mysql.exe -u root -p -h 127.0.0.1`, Enter na senha vazia):

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'SENHA_ROOT';
CREATE DATABASE jcondo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'jcondo'@'localhost' IDENTIFIED BY 'SENHA_APP';
CREATE USER 'jcondo'@'127.0.0.1' IDENTIFIED BY 'SENHA_APP';
GRANT ALL PRIVILEGES ON jcondo.* TO 'jcondo'@'localhost';
GRANT ALL PRIVILEGES ON jcondo.* TO 'jcondo'@'127.0.0.1';
FLUSH PRIVILEGES;
```

O usuário é criado duas vezes porque o MySQL trata `localhost` e `127.0.0.1` como origens diferentes. Ele só tem acesso ao banco `jcondo`. As tabelas são criadas pela aplicação.

Conferir: `mysql.exe -u jcondo -p -h 127.0.0.1 jcondo` entra com a `SENHA_APP`.

### 5.3 Aplicação

**a) Gerar o jar** (ou baixar em https://github.com/jorgensc/PEIV-Entrega2/releases/latest):

```
cd app
.\mvnw.cmd package -DskipTests
copy target\jcondo.jar C:\JCondoServidor\app\jcondo.jar
```

**b) Variáveis de ambiente** (valem só para a janela aberta):

```powershell
$env:DB_URL = "jdbc:mysql://127.0.0.1:3306/jcondo?serverTimezone=America/Sao_Paulo&allowPublicKeyRetrieval=true&useSSL=false"
$env:DB_USERNAME = "jcondo"
$env:DB_PASSWORD = "SENHA_APP"
$env:JWT_SECRET = "um-texto-longo-e-aleatorio-com-pelo-menos-32-caracteres"
$env:SEED_DEMO = "true"
$env:SHOW_SQL = "false"
$env:TZ = "America/Sao_Paulo"
```

**c) Ligar:**

```
java -Xms256m -Xmx512m -jar C:\JCondoServidor\app\jcondo.jar --server.address=127.0.0.1 --server.port=8080
```

`--server.address=127.0.0.1` faz a aplicação aceitar só conexões locais. Espere `Started JcondoApplication` e confira `http://localhost:8080/actuator/health`.

### 5.4 Túnel

Baixe o `cloudflared-windows-amd64.exe` em https://github.com/cloudflare/cloudflared/releases/latest, renomeie para `cloudflared.exe` e rode em outra janela:

```
C:\JCondoServidor\cloudflared.exe tunnel --no-autoupdate --url http://127.0.0.1:8080
```

O endereço aparece no texto (`Your quick Tunnel has been created! ... https://<nome>.trycloudflare.com`). Deixe as três janelas abertas.

### 5.5 Desligar

Ctrl+C no túnel e na aplicação, e depois:

```
C:\JCondoServidor\mysql\bin\mysqladmin.exe -u root -p -h 127.0.0.1 shutdown
```

## 6. Configurações da aplicação

Ficam em `app/src/main/resources/application.properties`. O formato `${VARIAVEL:padrao}` lê a variável de ambiente e, se ela não existir, usa o padrão.

| Variável | Padrão | No servidor | Função |
|---|---|---|---|
| `DB_URL` | MySQL em `localhost:3306/jcondo` (XAMPP) | MySQL em `127.0.0.1:3306/jcondo` | banco de dados |
| `DB_USERNAME` | `root` | `jcondo` | usuário do banco |
| `DB_PASSWORD` | vazio | senha do `config.json` | senha do banco |
| `JWT_SECRET` | texto de desenvolvimento | 48 caracteres aleatórios | assinatura dos tokens |
| `JWT_VALIDADE_HORAS` | `12` | `12` | validade do login no app |
| `SEED_DEMO` | `true` | `true` | dados de demonstração no banco vazio |
| `SHOW_SQL` | `false` | `false` | SQL no log |
| `DB_POOL` | `5` | `5` | conexões com o banco |
| `CORS_ORIGENS` | `*` | `*` | sites que podem chamar a API |

Outras configurações: `ddl-auto=update` (cria e atualiza as tabelas), `forward-headers-strategy=native` (atrás do túnel, entende que o acesso é HTTPS), compressão ligada, `problemdetails` (erros no padrão RFC 9457), locale `pt_BR` e Actuator só com `health` e `info`.

O perfil `local` (`application-local.properties`) troca o MySQL por um H2 em `app/data`.

Para mudar a porta: altere `porta` no `config.json` e rode o `iniciar.cmd` de novo.

## 7. GitHub e publicação de versões

### 7.1 Repositório

```
git remote add entrega2 https://github.com/jorgensc/PEIV-Entrega2.git
git push -u entrega2 main
```

### 7.2 Pipeline

A cada push na `main`, o `.github/workflows/ci-cd.yml`:

1. instala o Java 21;
2. roda `./mvnw -B verify` (compila e executa os 30 testes);
3. guarda o `jcondo.jar` e o relatório dos testes;
4. cria uma **Release** (`v2.0.<número>`) com o `jcondo.jar`.

Se a Release falhar com erro 403: **Settings > Actions > General > Workflow permissions > Read and write permissions**.

### 7.3 Atualizar o servidor

```
infra\atualizar.cmd
```

Baixa o `jcondo.jar` da última Release, guarda o atual como `jcondo.jar.anterior` e reinicia só a aplicação. O túnel continua aberto e o endereço não muda. Com `-Local`, usa o jar compilado na máquina. Para voltar uma versão: `parar.cmd`, renomear `jcondo.jar.anterior` para `jcondo.jar` e `iniciar.cmd`.

## 8. App no celular

O app do morador (`/app/`) é um PWA e só instala pelo endereço `https`.

- **Android (Chrome/Edge):** abrir o endereço, entrar e tocar em **Instalar app** no menu (ou **Perfil > Instalar app**).
- **iPhone (Safari):** **Compartilhar > Adicionar à Tela de Início**.
- **Offline:** com o app aberto, ativar o modo avião (ou F12 > Network > Offline). Aparece o selo **Offline** e os últimos dados; uma ocorrência criada sem internet fica **Na fila** e é enviada quando a conexão volta.

Como o endereço do quick tunnel muda, o app precisa ser reinstalado depois de cada `iniciar.cmd` (ou use um endereço fixo).

## 9. Endereço fixo (opcional)

Precisa de um domínio próprio e de uma conta gratuita na Cloudflare.

1. Adicione o domínio em https://dash.cloudflare.com (plano Free) e troque os nameservers no registro do domínio pelos que a Cloudflare indicar.
2. No computador:

```
C:\JCondoServidor\cloudflared.exe tunnel login
C:\JCondoServidor\cloudflared.exe tunnel create jcondo
C:\JCondoServidor\cloudflared.exe tunnel route dns jcondo jcondo.seudominio.com.br
```

3. Crie `C:\Users\<usuário>\.cloudflared\config.yml`:

```yaml
tunnel: jcondo
credentials-file: C:\Users\<usuário>\.cloudflared\<ID-DO-TUNEL>.json
ingress:
  - hostname: jcondo.seudominio.com.br
    service: http://127.0.0.1:8080
  - service: http_status:404
```

4. Ligue com `cloudflared.exe tunnel run jcondo` (no `iniciar.ps1`, troque `tunnel --no-autoupdate --url ...` por `tunnel run jcondo`).

## 10. Operação do dia a dia

| Tarefa | Como fazer |
|---|---|
| ligar / desligar | `infra\iniciar.cmd` / `infra\parar.cmd` |
| endereço atual | `JCondoServidor\url-publica.txt` |
| erros | `JCondoServidor\logs\` (`app.log`, `app-erros.log`, `mysql-erros.log`, `tunel.log`) |
| backup | `mysql\bin\mysqldump.exe -u root -p -h 127.0.0.1 --single-transaction jcondo > backup-jcondo.sql` |
| restaurar | `mysql\bin\mysql.exe -u root -p -h 127.0.0.1 jcondo < backup-jcondo.sql` |

**Zerar o banco:** `infra\parar.cmd -ManterBanco`, depois no MySQL como root:

```sql
DROP DATABASE jcondo;
CREATE DATABASE jcondo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

e `infra\iniciar.cmd`. A aplicação recria as tabelas e os dados de demonstração.

## 11. Desenvolvimento local

Sem MySQL, túnel ou scripts, na pasta `app`:

```
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
.\mvnw.cmd test
```

A aplicação abre em `http://localhost:8080`. Os testes devem terminar com `Tests run: 30, Failures: 0, Errors: 0`.

## 12. Conferência final

| Teste | Como fazer | Esperado |
|---|---|---|
| MySQL só local | `netstat -ano \| findstr :3306` | `127.0.0.1:3306 ... LISTENING` |
| Aplicação só local | `netstat -ano \| findstr :8080` | `127.0.0.1:8080 ... LISTENING` |
| Health público | `<endereço>/actuator/health` | `{"status":"UP"}` |
| HTTPS obrigatório | abrir com `http://` | vai para `https://` sozinho |
| Perfil na API | morador chamando `GET /api/v1/moradores` | erro 403 |
| Conflito de reserva | reservar o mesmo horário duas vezes | "Horário indisponível" |
| Offline | app sem internet | selo Offline e dados salvos |
| Pipeline | aba Actions | ✓ verde e Release criada |

## 13. Problemas comuns

| Problema | Solução |
|---|---|
| "execução de scripts foi desabilitada" | usar os arquivos `.cmd` |
| "java não é reconhecido" | instalar o JDK 21 e abrir um terminal novo |
| porta 3306 ocupada | desligar o MySQL do XAMPP |
| porta 8080 ocupada | fechar o outro programa ou mudar `porta` no `config.json` |
| "A aplicacao parou ao subir" | ver `logs\app.log` e conferir se o MySQL está no ar |
| "Access denied for user 'jcondo'" | conferir `dbSenha` no `config.json` |
| o túnel não mostra o endereço | conferir a internet e `logs\tunel.log` |
| endereço público com erro 1033 ou 530 | túnel caiu ou endereço antigo: rodar `iniciar.cmd` |
| celular não oferece instalar | usar `https`; no iPhone, Safari > Compartilhar |
