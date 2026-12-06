# Configuração da infraestrutura - JCondo

## Escolha

O JCondo roda em servidor próprio (self-hosted), publicado na internet pelo Cloudflare Tunnel. Na Entrega 1 a opção era o Azure, mas a nuvem dependia de conta institucional e de crédito com prazo. O túnel dispensa IP público e porta aberta no roteador, entrega HTTPS e tem custo zero.

```
usuário → Cloudflare (HTTPS) → túnel → JCondo (127.0.0.1:8080) → MySQL (127.0.0.1:3306)
```

## Componentes

| Componente | Configuração |
|---|---|
| Servidor | notebook com Windows 11 |
| Java 21 | roda o `jcondo.jar` (painel, app PWA e API) só em `127.0.0.1:8080` |
| MySQL 8.4 | só em `127.0.0.1:3306`, `utf8mb4`, fuso `-03:00`; usuário `jcondo` com acesso só ao banco `jcondo` |
| cloudflared | quick tunnel até a Cloudflare, que gera o endereço `https://<nome>.trycloudflare.com` |

A aplicação lê o banco e o segredo do JWT de variáveis de ambiente (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`). As senhas são geradas na instalação e ficam no servidor, fora do repositório.

## Segurança

- Banco e aplicação só aceitam conexões do próprio computador.
- Acesso sempre em HTTPS; quem entra por HTTP é redirecionado.
- Senhas com BCrypt, API com token JWT e controle por perfil (síndico e morador).

## Como colocar no ar

Requisito: JDK 21 instalado.

| Script | Função |
|---|---|
| `infra\instalar.cmd` | baixa o MySQL e o cloudflared, cria o banco, o usuário e as senhas (uma vez) |
| `infra\iniciar.cmd` | sobe o MySQL, a aplicação e o túnel e mostra o endereço público |
| `infra\atualizar.cmd` | baixa a última Release do GitHub e reinicia a aplicação |
| `infra\parar.cmd` | desliga tudo |

## Publicação

O GitHub Actions (`.github/workflows/ci-cd.yml`) roda os testes a cada push e, na branch `main`, gera uma Release com o `jcondo.jar`. O servidor busca essa versão com o `atualizar.cmd`.

O endereço do túnel muda a cada `iniciar.cmd`, e o sistema fica no ar enquanto o servidor estiver ligado.
