
# Cloud Tasks API — Projeto Final de Computação em Nuvem

**Instituição:** CEUB  
**Curso:** Engenharia da Computação  
**Disciplina:** Computação em Nuvem  
**Docente:** Tiago Leite Pereira  
**Aluna:** Kauanne Júlia Ledo Cavalcante  
**Ano:** 2026

## 1. Sobre o projeto

API REST para gerenciamento de tarefas, desenvolvida em Python com Flask e SQLite, integrada a um pipeline de CI/CD utilizando GitHub Actions, Docker, GitHub Container Registry (GHCR) e Amazon EC2.

O projeto tem como objetivo automatizar os processos de testes, construção, publicação e implantação da aplicação, garantindo a persistência dos dados após a substituição dos containers.

## 2. Tecnologias utilizadas

- Python
- Flask
- SQLite
- Gunicorn
- Pytest
- Docker e Docker Compose
- Git e GitHub
- GitHub Actions
- GitHub Container Registry (GHCR)
- Amazon EC2 (implantação pendente)
- SSH

## 3. Arquitetura

```mermaid
flowchart TD
    A[Desenvolvimento local] --> B[Branch feature]
    B --> C[Pull Request]
    C --> D[CI: Pytest e Docker Build]
    D --> E[Merge na main]
    E --> F[CI: Testes e Build]
    F --> G[GHCR: Imagem versionada por SHA]
    F --> H[CD: Deploy via SSH]

    subgraph AWS["AWS - Infraestrutura prevista"]
        H --> I[Amazon EC2]
        I --> J[Docker Container - Flask]
        J --> K[Volume persistente - SQLite]
    end

    G -->|Docker pull| I
    L[Cliente HTTP] -->|Porta 80| J
```

A integração contínua executa os testes automatizados e constrói a imagem Docker. Após o merge na branch main, a imagem é publicada no GHCR utilizando o SHA do commit como tag.

O workflow de CD foi configurado para acessar a EC2 via SSH, baixar a imagem publicada, substituir o container e verificar o endpoint /health.

A implantação na AWS permanece pendente.

## 4. Funcionalidades

A aplicação permite:

- Cadastrar tarefas.
- Listar tarefas.
- Atualizar o estado de conclusão.
- Excluir tarefas.
- Verificar a disponibilidade da aplicação.
- Consultar a versão da API.

Como evolução funcional do código original, foram implementados:

- DELETE /tasks/<id>: exclusão de tarefas.
- Retorno HTTP 204 para exclusão bem-sucedida.
- Retorno HTTP 404 para tarefas inexistentes.
- GET /version: consulta da versão da aplicação.
- Três novos testes automatizados.

As alterações foram desenvolvidas na branch `feature/delete-task` e integradas à main por meio de Pull Request com CI aprovada.

## 5. Endpoints da API

- `GET /` — Informações da aplicação.
- `GET /health` — Verificação de disponibilidade.
- `GET /version` — Versão da aplicação.
- `GET /tasks` — Listagem de tarefas.
- `POST /tasks` — Cadastro de tarefa.
- `PATCH /tasks/<id>` — Atualização de tarefa.
- `DELETE /tasks/<id>` — Exclusão de tarefa.

## 6. Execução local

Clone o repositório:

```bash
git clone https://github.com/kajucav/cloud_projeto_final.git
cd cloud_projeto_final
```

### Com Docker Compose

```bash
docker compose up --build -d
```

A aplicação estará disponível em:

- http://localhost:8080/
- http://localhost:8080/health
- http://localhost:8080/version
- http://localhost:8080/tasks

Para interromper a execução:

```bash
docker compose stop
```

### Com Python no Windows

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m flask --app app.main run --port 5000
```

## 7. Testes automatizados

Para executar os testes no Windows:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Resultados obtidos:

- 8 testes executados.
- 8 testes aprovados.
- Nenhuma falha.
- Taxa de aprovação de 100%.

A CI também foi aprovada no Pull Request e após o merge na branch main.

## 8. Pipeline de CI/CD

### Integração contínua (CI)

Workflow: `.github/workflows/ci.yml`

Responsável pela execução dos testes, construção da imagem Docker e publicação no GHCR após alterações na branch main.

### Entrega contínua (CD)

Workflow: `.github/workflows/cd.yml`

Configurado para realizar a implantação automatizada na EC2 após uma execução bem-sucedida da CI originada por push na main.

O script `scripts/deploy.sh` realiza:

1. Download da imagem versionada.
2. Criação ou reutilização do volume persistente.
3. Substituição do container anterior.
4. Inicialização da aplicação.
5. Validação do endpoint /health.

O workflow foi disparado automaticamente, mas a implantação ainda não foi concluída devido à indisponibilidade da infraestrutura AWS.

## 9. Imagem Docker publicada

A imagem está disponível publicamente no GitHub Container Registry.

Versão validada:

`35c330ca726bce71e3a3a40f7b384db605759cc4`

Download:

```bash
docker pull ghcr.io/kajucav/cloud_projeto_final:35c330ca726bce71e3a3a40f7b384db605759cc4
```

A imagem publicada foi executada localmente e submetida a testes funcionais.

## 10. Persistência dos dados

O banco SQLite é armazenado no arquivo `/data/tasks.db`, utilizando um volume persistente do Docker.

Durante a validação local, foram realizadas operações de cadastro, listagem, atualização e exclusão de tarefas.

O container foi removido e recriado utilizando a mesma imagem publicada no GHCR e o mesmo volume de armazenamento.

Os quatro registros existentes permaneceram disponíveis após a recriação, incluindo o estado de conclusão da tarefa atualizada.

A persistência em ambiente local foi comprovada. A validação após um novo deploy na EC2 permanece pendente.

## 11. Configuração da implantação

O ambiente `production` utiliza as seguintes configurações:

Secrets:

- [x] EC2_SSH_KEY
- [ ] EC2_KNOWN_HOSTS
- [ ] EC2_HOST

Variáveis:

- [x] EC2_USER: ubuntu

As instruções originais de configuração estão disponíveis em [docs/CONFIGURACAO.md](docs/CONFIGURACAO.md).

Nenhuma chave privada, senha ou credencial deve ser armazenada no código-fonte.

## 12. Infraestrutura e custos

A infraestrutura prevista utiliza uma instância Amazon EC2 com Ubuntu e Docker.

Portas previstas:

- 22/TCP: acesso SSH restrito.
- 80/TCP: acesso HTTP à aplicação.
- 8000/TCP: porta interna do container.

O AWS Academy Learner Lab encontra-se indisponível devido ao esgotamento do orçamento acadêmico.

Por esse motivo, a infraestrutura deste projeto ainda não foi criada na AWS. As validações realizadas até o momento utilizaram Docker local e GitHub Actions.

Os custos efetivos da infraestrutura e as evidências de encerramento dos recursos serão registrados após a implantação.

## 13. Status do projeto

- [x] Repositório configurado.
- [x] Funcionalidades adicionais implementadas.
- [x] Testes automatizados aprovados.
- [x] Pull Request integrado à main.
- [x] Pipeline de CI aprovado.
- [x] Imagem publicada no GHCR.
- [x] Imagem publicada validada localmente.
- [x] Persistência dos dados comprovada localmente.
- [x] Configuração inicial do ambiente production.
- [ ] Infraestrutura EC2 configurada.
- [ ] Configuração final das credenciais SSH.
- [ ] Pipeline de CD aprovado.
- [ ] Aplicação validada na AWS.
- [ ] Persistência comprovada após novo deploy na EC2.

## 14. Links e evidências

- [Repositório GitHub](https://github.com/kajucav/cloud_projeto_final)
- [Pull Request das funcionalidades](https://github.com/kajucav/cloud_projeto_final/pull/1)
- [Execuções do GitHub Actions](https://github.com/kajucav/cloud_projeto_final/actions)
- [Imagem publicada no GHCR](https://github.com/kajucav/cloud_projeto_final/pkgs/container/cloud_projeto_final)

A URL pública da aplicação será disponibilizada após a implantação na EC2.

## 15. Segurança e limitações

O projeto possui finalidade acadêmica. A arquitetura simplificada não contempla TLS, balanceamento de carga, alta disponibilidade ou rollback automatizado.

Não devem ser utilizados dados reais ou informações confidenciais na aplicação.

O acesso SSH deverá ser configurado de maneira restrita, considerando os requisitos de conectividade do GitHub Actions.
