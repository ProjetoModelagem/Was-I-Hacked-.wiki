# Plano de Gerência de Configuração de Software (GCS)

## 1. Itens de Configuração (ICs) do Projeto

Abaixo estão os principais Itens de Configuração (ICs) identificados para o projeto:

| ID  | Tipo                             | Descrição                                                   |
|-----|----------------------------------|-------------------------------------------------------------|
| IC01 | Documento                       | Backlog do Produto (histórias H1 a H4 com critérios)        |
| IC02 | Documento                       | Diagrama BPMN TO BE dos fluxos de uso                       |
| IC03 | Documento                       | Estimativas (PUC, esforço, prazo, custo)                    |
| IC04 | Documento                       | Análise de Riscos                                           |
| IC05 | Código-fonte                    | Backend (API de verificação, upload de base)                |
| IC06 | Código-fonte                    | Frontend (formulários de verificação e alerta)              |
| IC07 | Documento                       | Plano de Testes                                             |
| IC08 | Documento                       | Plano de GCS                                                |
| IC09 | Documento                       | Requisitos funcionais e não funcionais                      |

---

## 2. Diretrizes para Identificação dos ICs

Todos os itens de configuração devem seguir o padrão de nomenclatura abaixo:
### Exemplos:
- DOC-IC01-Backlog-v1.0.md
- CODE-IC05-API-Verificacao-v1.1.py
- BPMN-IC02-Fluxo-Atualizar-Base-v2.0.puml

*Tipos padrão:*
- DOC: Documentação
- CODE: Código-fonte
- BPMN: Diagramas (UML, BPMN)
- PLAN: Planejamento
- TEST: Plano de Testes

---

## 3. Controle de Mudanças e Versionamento

### 3.1 Regras de Versionamento
- Utilizar *versionamento semântico*: MAJOR.MINOR.PATCH
- Exemplo: v1.2.0 (alteração de funcionalidades secundárias); v2.0.0 (mudança estrutural)

### 3.2 Controle de Mudanças
- Toda mudança em ICs deve passar por:
  1. *Solicitação de alteração* (via issue no GitHub)
  2. *Avaliação* pelo time
  3. *Aprovação e execução* da alteração
  4. *Atualização de versão* e histórico de mudanças (changelog)

### 3.3 Histórico de versões
- Cada IC terá um arquivo CHANGELOG.md descrevendo alterações por versão.

---

*Observação*: Todas as alterações devem ser commitadas com mensagens claras seguindo o padrão (feat, fix, docs, ops, etc)