## 1. Objetivo

Este plano tem como objetivo garantir que o desenvolvimento do projeto *Was I Hacked?* – uma aplicação de verificação de exposição de dados utilizando técnicas de OSINT – siga padrões de qualidade que assegurem a confiabilidade, segurança, desempenho e usabilidade da solução, entregando valor real aos usuários preocupados com sua segurança digital.

## 2. Escopo

Este plano se aplica à equipe de desenvolvimento, análise e validação do projeto *Was I Hacked?*. Ele abrange desde a modelagem dos fluxos e definição de casos de uso até o desenvolvimento, testes e manutenção da plataforma, com foco em assegurar a conformidade com os requisitos definidos no backlog do projeto.

## 3. Objetivos da Qualidade

Os objetivos de qualidade são:

- Garantir que as funcionalidades essenciais (verificação de vazamentos, alertas, detalhamento e upload de bases) estejam de acordo com os critérios de aceitação definidos;
- Assegurar a usabilidade da interface por meio de testes de interação;
- Monitorar a performance da análise OSINT para assegurar agilidade e precisão nos resultados;
- Verificar que os dados sensíveis não sejam armazenados incorretamente, garantindo segurança.

## 4. Padrões

O projeto adotará:

- Estrutura de documentação alinhada ao IEEE 830 (Especificação de Requisitos de Software);
- Metodologia ágil com sprints e quadro kanban;
- Versionamento semântico (SemVer);
- Uso de ferramentas de integração contínua para validação de código e testes.

## 5. Documentação para Revisão

Os seguintes artefatos passarão por revisões sistemáticas:

- **Backlog de Produto**: revisão contínua das histórias H1 a H4 para garantir alinhamento funcional;
- **Modelos TO BE**: validação dos fluxos BPMN com base nos processos reais de uso;
- **Serviços Candidatos**: validação dos serviços identificados na análise SOA;
- **Plano de Riscos**: verificação dos riscos e planos de mitigação documentados;
- **APIs e Regras de Negócio**: revisão da documentação técnica e conformidade com requisitos de segurança;
- **Testes de Funcionalidade**: estratégias de validação para os fluxos de verificação, alerta e upload;
- **Plano de Monitoramento**: definição de indicadores de integridade e desempenho dos serviços automatizados.

## 6. Técnicas de Controle da Qualidade

### Revisões Técnicas Formais (RTF)

- **Walkthrough**: Serão aplicados nos diagramas TO BE, backlog e regras de negócio, reunindo equipe técnica e stakeholders para garantir o alinhamento funcional.

### Revisões Técnicas Informais (RTI)

- Aplicadas continuamente durante o desenvolvimento dos ICs para permitir ajustes rápidos e evitar propagação de erros.

## 7. Ferramentas

- **GitHub Projects**: organização de tarefas e controle de progresso via quadro Kanban;
- **VSCode + Git**: controle de versões local e remoto;
- **PlantUML**: construção dos diagramas TO BE;
- **Google Docs / Markdown**: documentação colaborativa;
- **Ferramentas de teste e validação (manual e futura integração com scripts automatizados)**.

## 8. Registros de Qualidade

Todos os registros relacionados à qualidade (relatórios de revisão, logs de teste, histórico de mudanças) serão armazenados na wiki do projeto ou no diretório `/docs/`, garantindo rastreabilidade e acesso para toda a equipe de desenvolvimento.

---

Este plano será revisado periodicamente conforme novas funcionalidades forem integradas ao projeto e conforme evolução das práticas adotadas pela equipe.
