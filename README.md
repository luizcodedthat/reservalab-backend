# ReservaLab: backend

API do ReservaLab, o sistema que a gente fez para reservar os laboratórios do IFPE Palmares e abrir um chamado quando alguma coisa neles dá problema. O projeto nasceu nas disciplinas de desenvolvimento web do curso de Análise e Desenvolvimento de Sistemas.

A interface fica em outro repositório, o [reservalab-frontend](https://github.com/luizcodedthat/reservalab-frontend).

## O que ela faz

A parte principal são as reservas. Cada uma ocupa um ou mais blocos de horário em um laboratório, e a API recusa o pedido se algum deles bater com outra reserva.

Quem usa o laboratório também pode deixar comentários, votar nos comentários dos outros e abrir chamados de manutenção, que têm status, prioridade e a própria conversa.

Um modelo de linguagem ajuda em três pontos:

- sugere um laboratório entre os que estão livres no horário pedido;
- define a prioridade de um chamado novo (se a IA falhar, ele entra como média);
- responde dúvidas sobre o sistema em um chat.

## Perfis

Todo cadastro começa como aluno. Os outros perfis são professor, secretaria e técnico.

| Ação | Quem pode |
| --- | --- |
| Criar, editar e desativar laboratórios | Secretaria e técnico |
| Listar e editar usuários | Secretaria e técnico |
| Desativar e apagar usuários | Secretaria |

## Como rodar

Você precisa do Java 21 e do Docker, que sobe o PostgreSQL 16.

```bash
docker compose up -d
```

Depois, defina duas variáveis de ambiente:

| Variável | Para que serve |
| --- | --- |
| `JWT_SECRET` | Assina os tokens de login. Precisa ter pelo menos 32 caracteres. |
| `AI_API_KEY` | Chave do [ApiFreeLLM](https://apifreellm.com). Sem uma chave válida a API sobe, mas a IA não responde. |

E inicie a aplicação:

```bash
# Linux e macOS
export JWT_SECRET="troque-por-um-texto-longo-e-aleatorio"
export AI_API_KEY="sua-chave"
sh mvnw spring-boot:run
```

```powershell
# Windows
$env:JWT_SECRET = "troque-por-um-texto-longo-e-aleatorio"
$env:AI_API_KEY = "sua-chave"
.\mvnw.cmd spring-boot:run
```

A API responde em `http://localhost:8080`. Na primeira vez, o Flyway cria as tabelas e coloca alguns dados de exemplo.

Em produção, use `SPRING_PROFILES_ACTIVE=prod` e informe o banco em `DB_URL`, `DB_USER` e `DB_PASSWORD`.

## Rotas principais

Fora o login e o cadastro, todas pedem o cabeçalho `Authorization: Bearer <token>`.

| Rota | O que tem nela |
| --- | --- |
| `/api/auth` | Login, cadastro e dados de quem está logado |
| `/api/laboratories` | Laboratórios e, em `/{id}/comments`, os comentários |
| `/api/comments/{id}/votes` | Votos nos comentários |
| `/api/reservations` | Reservas, com busca por filtro e cancelamento em lote |
| `/api/tickets` | Chamados e, em `/{id}/comments`, as respostas |
| `/api/users` | Usuários |
| `/api/ai/labs/suggest` | Sugestão de laboratório |
| `/api/ai/chat` | Chat de dúvidas |

## Quem fez

[Luiz Eduardo](https://github.com/luizcodedthat) e [Lucas Lins](https://github.com/LucasLins13).

O código está sob a licença [Apache 2.0](LICENSE).
