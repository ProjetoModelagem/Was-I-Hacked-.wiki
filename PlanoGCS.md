# 📚 Plano de Gerenciamento de Configuração (GCS)

## 1. Itens de Configuração (ICs)

### Tabela de Itens de Configuração

| Nome do IC                        | Justificativa                                                                                   | Autor    |
|------------------------------------|-------------------------------------------------------------------------------------------------|----------|
| Canva                 | Define o escopo inicial e os objetivos principais do projeto.                                   | GERENTE  |
| Especificação de Requisitos Não Funcionais        | Define claramente as funcionalidades e restrições do sistema.                                  | PO       |
| Análise de Riscos                  | Identifica e avalia riscos que possam impactar o projeto.                                        | GERENTE  |
| Diagrama de Casos de Uso                    | Representam visualmente os fluxos de uso, arquitetura e estrutura do sistema.                   | DEV      |
| Especificação das Regras de Negócio                              | Regra define uma diretriz para cada contexto específico de um negócio                                            | GERENTE
| To Be                              | Modelo que define o estado final desejado do sistema                                            | GERENTE
| Plano de Gerenciamento de Configuração | Define processos para controle e versionamento dos ICs.                                       | GERENTE  |
| Cronogramas                        | Planejam e monitoram os prazos de entrega e os marcos do projeto.                               | GERENTE  |
| Código-fonte (Frontend e Backend)  | Implementa as funcionalidades descritas na especificação de requisitos.                        | DEV      |
| Scripts de Banco de Dados          | Automatizam a criação e manutenção das estruturas do banco de dados.                            | DEV      |
| Configurações de Ambiente          | Padronizam os ambientes de desenvolvimento, teste e produção.                                   | DEV      |
| Planos de Testes e Resultados       | Validam a implementação correta das funcionalidades no sistema.                                | DEV      |
| Logs de Execução                   | Registram eventos e falhas ocorridas no sistema em tempo de execução.                           | DEV      |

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

