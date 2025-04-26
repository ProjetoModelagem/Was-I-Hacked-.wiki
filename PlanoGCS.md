# 📚 Plano de Gerenciamento de Configuração (GCS)

## 1. Itens de Configuração (ICs)

- Especificação de Requisitos
- Plano de Projeto
- Plano de Gerenciamento de Configuração
- Casos de Uso
- Cronogramas

## 2. Diretrizes para Identificação dos ICs

- **Documentos:** `DOC_<Tipo>_<Descrição>_v<versão>.<extensão>`
- **Código:** `SRC_<Módulo>_<Função>_v<versão>.<extensão>`
- **Scripts:** `SCRIPT_<Objetivo>_v<versão>.<extensão>`
- **Diagramas:** `DIAG_<Tipo>_<Descrição>_v<versão>.<extensão>`
- **Outros:** `ART_<Descrição>_v<versão>.<extensão>`

**Exemplos:**
- `DOC_RequisitosFuncionais_v1.0.pdf`
- `SRC_Backend_Autenticacao_v1.2.py`
- `DIAG_CasoDeUso_Verificacao_v1.0.png`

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


