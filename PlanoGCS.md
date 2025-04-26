# 📚 Plano de Gerenciamento de Configuração (GCS)

## 1. Itens de Configuração (ICs)

De acordo com o conceito de ICs (Itens de Configuração de Software) apresentado no material, cada IC deve conter:
- Nome do IC
- Características do IC (autor, objetivo)
- Descrição das alterações
- Responsável pela revisão do IC

No projeto **Was I Hacked?**, os principais ICs definidos são:

| Item                                | Justificativa                                                                                   |
|-------------------------------------|-------------------------------------------------------------------------------------------------|
| Plano de Iniciação                  | Delimita o escopo inicial do projeto, objetivos e equipe responsável.                          |
| Especificação de Requisitos         | Define claramente as funcionalidades e restrições do sistema.                                 |
| Análise de Riscos                   | Antecipação e preparação para possíveis problemas que impactem o projeto.                     |
| Diagramas (UML)                     | Representam visualmente os casos de uso, estruturas de classes e fluxos de processos.          |
| Plano de Projeto                    | Estabelece o cronograma, recursos e plano de execução do projeto.                             |
| Plano de Gerenciamento de Configuração | Define como os itens de configuração serão controlados e versionados.                        |
| Cronogramas                         | Planejam e monitoram os prazos e entregas do projeto.                                          |
| Código-fonte (Frontend e Backend)   | Implementação prática das funcionalidades especificadas.                                      |
| Scripts de Banco de Dados           | Automatizam a criação, alteração e manutenção das bases de dados.                              |
| Configurações de Ambiente           | Garantem que os ambientes de desenvolvimento, testes e produção sejam consistentes.            |
| Planos de Testes e Resultados        | Validam o correto funcionamento das funcionalidades desenvolvidas.                            |
| Logs de Execução                    | Registram o comportamento do sistema durante sua execução para auditoria e manutenção.         |

---

## 2. Diretrizes para Identificação dos ICs

- Cada IC deve ser identificado com:
  - Nome único e claro
  - Autor responsável
  - Objetivo do IC
  - Histórico de alterações (versão e descrição)
  - Responsável pela última revisão

**Padrão de Nomenclatura:**

- **Documentos:** `DOC_<Tipo>_<Descrição>_v<versão>.<extensão>`
- **Códigos:** `SRC_<Módulo>_<Função>_v<versão>.<extensão>`
- **Scripts:** `SCRIPT_<Objetivo>_v<versão>.<extensão>`
- **Diagramas:** `DIAG_<Tipo>_<Descrição>_v<versão>.<extensão>`
- **Outros Artefatos:** `ART_<Descrição>_v<versão>.<extensão>`

**Exemplos:**
- `DOC_RequisitosFuncionais_v1.0.pdf`
- `SRC_Backend_Autenticacao_v1.2.py`
- `DIAG_CasoDeUso_Consulta_v1.0.png`

## 3. Regras para Organização dos ICs no Repositório

- **Wiki:** Toda documentação do projeto.
- **/src:** Código-fonte organizado por camadas.
- **/scripts:** Scripts auxiliares de automação.
- **/diagrams:** Diagramas UML.
- **/config:** Configurações de ambientes.
- **/testes:** Plano e evidências de teste.
- **/logs:** Registros de execução.

## 4. Regras para Controle de Mudanças e Versionamento dos ICs

### Versionamento
- Uso do Git.
- Padrão SemVer: `MAJOR.MINOR.PATCH`
  - **MAJOR:** Mudanças incompatíveis.
  - **MINOR:** Novas funcionalidades.
  - **PATCH:** Correções e ajustes menores.

### Branches
- `main`: versão estável
- `develop`: desenvolvimento contínuo
- `feature/<nome>`: desenvolvimento de funcionalidades
- `hotfix/<nome>`: correções emergenciais

### Controle de Mudanças
- Commits devem ser descritivos: `[tipo]: descrição`
  - **feat:** Nova funcionalidade
  - **fix:** Correção de bug
  - **docs:** Documentação
  - **refactor:** Refatoração
- Pull Requests obrigatórios para integração.
- Revisão por pelo menos um membro da equipe.


