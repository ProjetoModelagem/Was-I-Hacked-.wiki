# 📦 Plano de Gestão de Configuração de Software (GCS)

## 🎯 Objetivo

Este documento tem como objetivo estabelecer os procedimentos de gerenciamento de configuração de software do projeto **Was I Hacked?**, definindo os itens de configuração (ICs), diretrizes de identificação e versionamento, estrutura de repositório e controle de mudanças ao longo do desenvolvimento.

---

## 1. 🧩 Itens de Configuração (ICs)

Abaixo estão listados os principais artefatos que compõem os Itens de Configuração do projeto:

| ID   | Tipo           | Nome                                                   | Localização                                                    |
|------|----------------|--------------------------------------------------------|----------------------------------------------------------------|
| IC01 | Documentação   | Backlog do Produto                                     | [Backlog-do-Projeto](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Backlog-do-Projeto) |
| IC02 | Documentação   | Canvas do Projeto                                      | [Canva](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Canva) |
| IC03 | Documento      | Estimativas de PUCs, Esforço, Prazo e Custo            | [Estimativas-PUCs](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Estimativas-PUCs) |
| IC04 | Documento      | Plano de GCS                                           | [PlanoGCS](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/PlanoGCS) |
| IC05 | Documento      | Riscos do Projeto                                      | [Riscos](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Riscos) |
| IC06 | Documento      | Quadro Kanban e Cronograma                             | [Quadro-Kanban-e-Cronograma](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Quadro-Kanban-e-Cronograma) |
| IC07 | Código Fonte   | Scripts de backend (API OSINT, upload, análise)        | Diretório `/src/api` (planejado) |
| IC08 | Código Fonte   | Interface Web (formulários de verificação, alertas)    | Diretório `/src/web` (planejado) |
| IC09 | Diagrama       | Modelos TO BE e fluxos BPMN                            | [Modelo-to-be](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Modelos-TO-BE)  |
| IC10 | Documento      | Regras de Negócio                                      | [Especificação-das-Regras-de-Negócio](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Especificação-das-Regras-de-Negócio) |

---

## 2. 🧾 Diretrizes de Identificação dos ICs

Para manter a rastreabilidade e organização, todos os artefatos do projeto devem seguir o seguinte padrão de identificação:

```
[TIPO]-[ICID]-[Descrição]-[Versão]
```

### Exemplos:
- `DOC-IC01-Backlog-v1.0.md`
- `CODE-IC07-API-Verificacao-v1.2.py`
- `BPMN-IC09-Fluxo-Verificacao-v1.0.puml`

**Tipos utilizados:**
- `DOC`: Documentação
- `CODE`: Código-fonte
- `BPMN`: Diagramas
- `PLAN`: Planejamento
- `TEST`: Testes
- `UI`: Interface

---

## 3. 🗂 Organização dos ICs no Repositório

A estrutura de diretórios será organizada da seguinte forma:

```
/
├── docs/                        → Documentação geral (backlog, GCS, PUCs, riscos)
├── src/                         → Código-fonte
│   ├── api/                     → Backend (verificação OSINT, upload de base)
│   └── web/                     → Interface do usuário
├── tests/                       → Scripts e relatórios de testes
├── diagrams/                    → Diagramas PlantUML / BPMN
└── README.md                    → Visão geral do projeto
```

---

## 4. 🔁 Controle de Mudanças e Versionamento

### 4.1 Versionamento

Será utilizado o esquema **SemVer** (versionamento semântico):
```
MAJOR.MINOR.PATCH
```
- **MAJOR**: Quebra de compatibilidade
- **MINOR**: Funcionalidade nova sem quebrar versão anterior
- **PATCH**: Correções de bugs ou ajustes pequenos

### 4.2 Controle de Mudanças

Todas as mudanças em ICs devem passar pelas etapas abaixo:

1. **Criação de uma _issue_ no GitHub** com a solicitação de mudança.
2. **Discussão e aprovação** pelos membros do grupo.
3. **Implementação e commit** com mensagem descritiva.
4. **Atualização do histórico de versão** (changelog por artefato).

### 4.3 Padrão de Commits

As mensagens de commit devem seguir a convenção:

```
[type]: [resumo curto]

[detalhamento, se necessário]
```

**Tipos sugeridos:** `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`

### 4.4 Exemplo de Changelog

```text
## [1.1.0] - 2025-04-10
### Added
- Integração da interface web com backend OSINT

### Changed
- Validação de e-mails ajustada para novo formato

### Fixed
- Erro ao importar base JSON inválida
```

---

## ✅ Conclusão

O presente plano visa garantir o controle, rastreabilidade, consistência e integridade dos artefatos do projeto *Was I Hacked?* ao longo de seu ciclo de vida. A adoção do GCS assegura que as alterações sejam devidamente registradas e que a equipe tenha uma base organizada para evolução contínua do sistema.
