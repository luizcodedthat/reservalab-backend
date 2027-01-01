# ReservaLab: backend

API do ReservaLab, sistema de reserva de laboratórios e de chamados de manutenção do IFPE Campus Palmares. O projeto foi desenvolvido nas disciplinas Projeto de Desenvolvimento de Sistemas Web I e II, do curso de Análise e Desenvolvimento de Sistemas.

A interface web está no repositório [reservalab-frontend](https://github.com/luizcodedthat/reservalab-frontend).

## Funcionalidades

- Reserva de laboratórios por blocos de horário, com verificação de conflitos.
- Chamados de manutenção com status, prioridade e comentários.
- Comentários e votos nas páginas dos laboratórios.
- Autenticação por JWT e permissões por perfil.

Um modelo de linguagem é usado em três recursos:

- sugestão de laboratório entre os disponíveis no horário solicitado;
- definição da prioridade de novos chamados, com prioridade média em caso de falha;
- chat para dúvidas sobre o sistema.

## Perfis

Os perfis são aluno, professor, secretaria e técnico. Todo cadastro é criado como aluno.

| Ação | Perfis autorizados |
| --- | --- |
| Criar, editar e desativar laboratórios | Secretaria e técnico |
| Listar e editar usuários | Secretaria e técnico |
| Desativar e excluir usuários | Secretaria |

## Como executar

Requisitos: Java 21 e Docker, usado para o PostgreSQL 16.

Inicie o banco de dados:

```bash
docker compose up -d
```

Defina as variáveis de ambiente:

| Variável | Descrição |
| --- | --- |
| `JWT_SECRET` | Chave de assinatura dos tokens, com pelo menos 32 caracteres. |
| `AI_API_KEY` | Chave do [ApiFreeLLM](https://apifreellm.com). Com uma chave inválida, a API inicia, mas os recursos de IA não funcionam. |

Inicie a aplicação:

```bash
# Linux e macOS
export JWT_SECRET="substitua-por-um-texto-longo-e-aleatorio"
export AI_API_KEY="sua-chave"
sh mvnw spring-boot:run
```

```powershell
# Windows
$env:JWT_SECRET = "substitua-por-um-texto-longo-e-aleatorio"
$env:AI_API_KEY = "sua-chave"
.\mvnw.cmd spring-boot:run
```

A API fica disponível em `http://localhost:8080`. Na primeira execução, o Flyway cria as tabelas e insere dados de exemplo.

Em produção, defina `SPRING_PROFILES_ACTIVE=prod` e configure o banco com `DB_URL`, `DB_USER` e `DB_PASSWORD`.

## Rotas principais

Com exceção do login e do cadastro, as rotas abaixo exigem o cabeçalho `Authorization: Bearer <token>`.

| Rota | Descrição |
| --- | --- |
| `/api/auth` | Login, cadastro e dados do usuário autenticado |
| `/api/laboratories` | Laboratórios e, em `/{id}/comments`, seus comentários |
| `/api/comments/{id}/votes` | Votos nos comentários |
| `/api/reservations` | Reservas, com busca por filtro e cancelamento em lote |
| `/api/tickets` | Chamados e, em `/{id}/comments`, seus comentários |
| `/api/users` | Usuários |
| `/api/ai/labs/suggest` | Sugestão de laboratório |
| `/api/ai/chat` | Chat de dúvidas |

## Autores

[Luiz Eduardo](https://github.com/luizcodedthat) e [Lucas Lins](https://github.com/LucasLins13).

## Licença

Distribuído sob a licença [Apache 2.0](LICENSE).
