# Manual de Configuração - JCondo

Este manual mostra como configurar o servidor que hospeda o JCondo e explica cada parte da configuração.

## 1. Infraestrutura escolhida

O JCondo roda em servidor próprio (self-hosted) e é publicado na internet pelo Cloudflare Tunnel.

Na Entrega 1 a opção era o Microsoft Azure. Na configuração, a hospedagem passou para servidor próprio, porque a nuvem dependia de conta institucional ativada e de crédito com prazo. O Cloudflare Tunnel resolve os pontos fracos do self-host: não precisa de IP público nem de porta aberta no roteador, entrega o endereço com HTTPS e deixa o banco e a aplicação fora da rede. O custo é zero.

O caminho de uma requisição é:

**usuário** → **Cloudflare** (HTTPS) → **túnel** → **JCondo** (`127.0.0.1:8080`) → **MySQL** (`127.0.0.1:3306`)

## 2. Requisitos

- Windows 10 ou 11
- JDK 21 (https://adoptium.net), conferido com `java -version`
- Internet para baixar o MySQL e o cloudflared na instalação

## 3. Instalação (uma vez)

Na raiz do repositório:

```
infra\instalar.cmd
```

O script cria a pasta `C:\Users\<usuário>\JCondoServidor` e faz a configuração abaixo.

| Etapa | O que é configurado |
|---|---|
| MySQL 8.4 LTS | baixado em zip, sem instalador e sem serviço do Windows |
| `mysql\my.ini` | `bind-address=127.0.0.1`, porta `3306`, `utf8mb4`, fuso `-03:00` |
| Banco | banco `jcondo` e usuário `jcondo` com acesso só a esse banco |
| Senhas | senha do MySQL e chave do JWT geradas aleatoriamente |
| cloudflared | baixado do GitHub oficial da Cloudflare |
| Aplicação | `jcondo.jar` copiado para `app\` |

As senhas ficam em `JCondoServidor\config.json`, fora do repositório:

| Campo | Uso |
|---|---|
| `mysqlRootSenha` | administrador do MySQL |
| `dbUsuario` / `dbSenha` | usuário da aplicação no banco |
| `jwtSecret` | assinatura dos tokens da API |
| `porta` | porta local da aplicação (padrão `8080`) |

## 4. Colocar no ar

```
infra\iniciar.cmd
```

O script sobe, nesta ordem:

1. o **MySQL**, ouvindo só em `127.0.0.1:3306`;
2. a **aplicação**, ouvindo só em `127.0.0.1:8080`, com a configuração passada por variáveis de ambiente (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET` e `TZ`);
3. o **túnel**, com `cloudflared tunnel --url http://127.0.0.1:8080`.

No final ele mostra o endereço público:

```
 Painel do sindico : https://<nome>.trycloudflare.com/login
 App do morador    : https://<nome>.trycloudflare.com/app/
 API (Swagger)     : https://<nome>.trycloudflare.com/swagger-ui/index.html
```

Na primeira vez, com o banco vazio, a aplicação cria as tabelas e carrega os dados de demonstração:

| Perfil | E-mail | Senha |
|---|---|---|
| Síndico | `sindico@jcondo.com` | `sindico123` |
| Morador | `ana.souza@email.com` | `morador123` |

## 5. Atualizar a versão

A cada push na branch `main`, o GitHub Actions roda os testes e gera uma Release com o `jcondo.jar`. Para publicar essa versão no servidor:

```
infra\atualizar.cmd
```

O script baixa o `.jar` da última Release, guarda a versão anterior e reinicia a aplicação. O túnel continua aberto, então o endereço não muda.

## 6. Desligar

```
infra\parar.cmd
```

Fecha o túnel, para a aplicação e desliga o MySQL.

## 7. Segurança

- Banco e aplicação só aceitam conexão do próprio computador; nenhuma porta fica aberta.
- O acesso é sempre por HTTPS, e quem entra por HTTP é redirecionado.
- As senhas dos usuários são guardadas com BCrypt, a API usa token JWT e cada operação confere o perfil.

## 8. Problemas comuns

| Problema | Solução |
|---|---|
| "execução de scripts foi desabilitada" | usar os arquivos `.cmd`, e não os `.ps1` |
| porta 3306 ocupada | desligar o outro MySQL (por exemplo o do XAMPP) |
| porta 8080 ocupada | fechar o outro programa ou mudar `porta` no `config.json` |
| o túnel não mostra o endereço | conferir a internet e o arquivo `JCondoServidor\logs\tunel.log` |
| a aplicação não sobe | ver `JCondoServidor\logs\app.log` |

O sistema fica no ar enquanto o servidor estiver ligado, e o endereço muda cada vez que o túnel é aberto.
