# Trainee-git

Material didático (MkDocs, tema Material) e repositório de entregas do Programa de Trainee da diretoria de Projetos da **Pi Júnior UFMG**. 

Este repositório concentra a trilha de **Versionamento de Código**, cobrindo o ciclo de vida do Git local, boas práticas de repositório, trabalho com branches paralelas e resolução de conflitos de merge.

Acesse o conteúdo formatado online: **[trainee-git](https://pijunior-trainee.github.io/trainee-git/).**

---

## Como entregar suas atividades (Fluxo de Fork + Pull Request)

Você **não** deve alterar os arquivos dentro de `docs/` (que contêm o material didático oficial). Todas as suas entregas e resoluções dos desafios abertos devem ficar isoladas dentro da sua pasta pessoal em `entregas/`.

### Passo a passo

1. **Faça um Fork** deste repositório para a sua conta pessoal do GitHub.

2. **Clone o seu fork** no seu terminal e crie uma branch específica para o módulo que vai entregar:
```bash
   git clone [https://github.com/](https://github.com/)<seu-usuario>/trainee-git.git
   cd trainee-git
   git checkout -b feat/s01-m01-<seu-nome>

```

*(Troque `m01` pelo número do módulo atual, ex: `m02`, `m06`)*

3. **Crie a estrutura da sua entrega** dentro de `entregas/<seu-nome>/semana-01/modulo-XX/`. Siga a estrutura padrão exigida nos desafios:

```text
entregas/<seu-nome>/semana-01/modulo-XX/
├── docs/
│   └── nota-<assunto>-<seu-nome>.md   # Nota em Markdown com reflexão e resposta de pesquisa
├── src/                               # Código-fonte (arquivos base, scripts Python, etc.)
│   └── .gitkeep                       # Mantenha a pasta mesmo em desafios sem código
├── entregaveis/                       # Artefatos textuais, diagnósticos, prints ou exports
│   └── .gitkeep
└── README.md                          # Apresentação da entrega e passos para o revisor reproduzir

```

4. **Commit e Push** seguindo o padrão de Conventional Commits:

```bash
    git add entregas/<seu-nome>/
    git commit -m "feat(s01-m01): adiciona entrega do módulo 1 de git"
    git push -u origin feat/s01-m01-<seu-nome>

```

5. **Abra um Pull Request** da sua branch para a `main` do repositório oficial da Pi Júnior, preenchendo com cuidado o template automático de PR.

---

### Rodar a documentação localmente (com uv)

Caso queira visualizar o site didático localmente no seu computador antes de abrir um PR, ou se estiver a contribuir com melhorias para os módulos:

```bash
    uv sync
    uv run mkdocs serve

```

O site abrirá em `http://127.0.0.1:8000`. Para validar o *build* (construção) do site exatamente como a automação (CI) faz no GitHub:

```bash
    uv run mkdocs build --strict

```

---

### Estrutura do repositório

```text
.
├── .github/                  # Workflows de CI/Pages e template de Pull Request
├── docs/                     # Material didático publicado no GitHub Pages (não alterar nas entregas)
│   ├── index.md
│   └── semana-01/            # Trilha de Versionamento (Módulos 1 a 6: Fundamentos, Branches, Conflitos)
├── entregas/                 # Diretório exclusivo para as entregas dos trainees via Fork + PR
│   └── .gitkeep
├── mkdocs.yml                # Configuração de navegação e plugins do MkDocs
├── pyproject.toml            # Dependências e configuração do projeto gerenciadas pelo uv
├── uv.lock                   # Lockfile determinístico do uv
└── README.md                 # Este arquivo

```