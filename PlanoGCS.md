# 📚 Plano de Gerenciamento de Configuração (GCS)

## 1. Itens de Configuração (ICs)

De acordo com o conceito de ICs, cada item precisa conter:
- Nome do IC
- Características do IC (autor, objetivo)
- Descrição das alterações
- Responsável pela revisão

### Tabela de Itens de Configuração

| Nome do IC                        | Características (Autor, Objetivo)                                 | Descrição das Alterações         | Responsável pela Revisão      |
|------------------------------------|-------------------------------------------------------------------|----------------------------------|-------------------------------|
| Plano de Iniciação                 | Autor: Equipe Projeto | Objetivo: Definir escopo inicial e metas | Registro de alterações de escopo | Gerente de Projeto            |
| Especificação de Requisitos        | Autor: Analista de Requisitos | Objetivo: Documentar requisitos do sistema | Atualizações de funcionalidades | PO (Product Owner)             |
| Análise de Riscos                  | Autor: Equipe Técnica | Objetivo: Identificar e mitigar riscos | Revisões de novos riscos levantados | Gerente de Riscos             |
| Diagramas (UML)                    | Autor: Arquiteto de Software | Objetivo: Representar fluxos e estrutura | Alterações de modelagem de processos | Arquiteto de Software          |
| Plano de Projeto                   | Autor: Gerente de Projeto | Objetivo: Planejar atividades e recursos | Ajustes de cronograma e entregas | Gerente de Projeto             |
| Plano de Gerenciamento de Configuração | Autor: Engenheiro de Configuração | Objetivo: Controlar versões e ICs | Atualizações no processo de controle | Engenheiro de Configuração    |
| Cronogramas                        | Autor: Gerente de Projeto | Objetivo: Estabelecer prazos e marcos | Mudanças de datas e entregas | Gerente de Projeto             |
| Código-fonte (Frontend e Backend)  | Autor: Desenvolvedores | Objetivo: Implementar funcionalidades | Commits e Pull Requests aceitos | Líder Técnico                  |
| Scripts de Banco de Dados          | Autor: Desenvolvedores | Objetivo: Gerenciar estrutura de dados | Atualizações de tabelas e scripts | DBA (Administrador de Banco)   |
| Configurações de Ambiente          | Autor: Equipe DevOps | Objetivo: Padronizar ambientes de execução | Mudanças de parâmetros de configuração | Especialista DevOps            |
| Planos de Testes e Resultados       | Autor: QA (Testadores) | Objetivo: Validar a qualidade do sistema | Atualizações nos roteiros de teste | Líder de QA                    |
| Logs de Execução                   | Autor: Sistema (Gerado automaticamente) | Objetivo: Registrar eventos do sistema | Atualização automática | Administrador de Sistema       |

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

### 4.1 Controle de Mudanças
- Toda mudança deve ser registrada com:
  - Descrição da alteração
  - Autor da alteração
  - Data da alteração
  - Impacto da alteração
- Mudanças em baseline exigem aprovação formal.

### 4.2 Controle de Versão
- Git será usado para gerenciar as versões dos ICs.
- Padrão de versionamento SemVer: `MAJOR.MINOR.PATCH`
  - **MAJOR:** Mudanças incompatíveis com versões anteriores.
  - **MINOR:** Novas funcionalidades adicionadas de forma compatível.
  - **PATCH:** Correções de bugs ou pequenas melhorias.

### 4.3 Política de Branches
- `main`: Versão estável e de produção.
- `develop`: Versão de desenvolvimento contínuo.
- `feature/<nome>`: Novas funcionalidades.
- `hotfix/<nome>`: Correções urgentes em produção.

### 4.4 Commits
- Mensagens de commit devem ser descritivas no formato:
  - `[tipo]: descrição`
  - Exemplos:
    - `feat: adicionar validação de email no cadastro`
    - `fix: corrigir bug na autenticação`
    - `docs: atualizar documentação de requisitos`
    - `refactor: melhorar performance do endpoint de consulta`

### 4.5 Auditorias de GCS
- Auditorias periódicas serão realizadas para:
  - Confirmar se todos os ICs estão corretos no repositório.
  - Verificar se as baselines foram respeitadas.
  - Validar a consistência da documentação e das entregas.

