## 3.1 Identificação de Riscos

| Id  | Descrição do Risco                                                  | Fonte do Risco |
|------|---------------------------------------------------------------------|----------------|
| R1   | Mudanças inesperadas nos requisitos por parte dos stakeholders     | Pessoas        |
| R2   | Integração falha com APIs externas utilizadas pelo sistema         | Tecnologia     |
| R3   | Baixa adesão dos usuários à plataforma                             | Pessoas        |
| R4   | Dificuldade em manter a conformidade com a LGPD                    | Projeto        |
| R5   | Escalabilidade insuficiente durante aumento súbito de acessos      | Tecnologia     |
| R6   | Comunicação ineficiente com usuários e entre membros da equipe     | Pessoas        |
| R7   | Dependência crítica de serviços gratuitos ou de terceiros          | Projeto        |
| R8   | Risco de exposição não intencional de dados sensíveis              | Tecnologia     |
| R9   | Limitações financeiras para manutenção da infraestrutura           | Projeto        |

---

## 3.2 Análise Qualitativa

| Id Risco | Probabilidade | Impacto | Importância        |
|----------|---------------|---------|--------------------|
| R1       | Média         | Alto    | Média Importância   |
| R2       | Alta          | Alto    | Alta Importância   |
| R3       | Média         | Médio   | Média Importância  |
| R4       | Baixa         | Alto   | Média Importância  |
| R5       | Baixa         | Alto    | Alta Importância   |
| R6       | Alta          | Médio   | Média Importância   |
| R7       | Média         | Alto    | Média Importância   |
| R8       | Baixa         | Alto    | Alta Importância  |
| R9       | Baixa         | Baixa   | Baixa Importância  |

---

## 3.3 Ações de Mitigação

### 3.3.1 Ações de Mitigação (Probabilidade)

| Id Risco | Plano de Mitigação                                                                 | Causa                                   |
|----------|-------------------------------------------------------------------------------------|-----------------------------------------|
| R1       | Validar requisitos continuamente com protótipos e reuniões regulares com usuários. | Falta de clareza ou mudanças frequentes |
| R2       | Monitorar APIs utilizadas e documentar alternativas de integração.                 | Alterações inesperadas nas APIs         |
| R3       | Criar materiais educativos e reforçar o valor da plataforma para o público.        | Falta de engajamento dos usuários       |
| R4       | Estabelecer rotinas de revisão de conformidade e boas práticas.                   | Falhas no processo de adequação legal   |
| R5       | Testar escalabilidade desde fases iniciais do projeto.                             | Arquitetura limitada                    |
| R6       | Estabelecer canais de comunicação claros e treinamentos internos.                  | Ruídos entre equipe e usuários          |
| R7       | Mapear dependências críticas e planejar alternativas antecipadamente.              | Falta de controle sobre serviços externos |
| R8       | Automatizar validações de privacidade e implementar revisões de segurança.         | Falhas humanas em configurações         |
| R9       | Buscar parcerias e explorar modelos de financiamento sustentável.                  | Baixo orçamento                         |

### 3.3.2 Ações de Mitigação (Impacto)

| Id Risco | Plano de Mitigação                                                                 | Causa                                   |
|----------|-------------------------------------------------------------------------------------|-----------------------------------------|
| R1       | Priorizar funcionalidades essenciais nas entregas iniciais.                        | Redefinição de escopo                   |
| R2       | Criar camada intermediária que isole o sistema das APIs externas.                  | Mudanças na estrutura externa           |
| R3       | Coletar feedback de usuários e ajustar funcionalidades com base nele.              | Desinteresse do público                 |
| R4       | Consultar especialistas jurídicos e revisar termos de uso e privacidade.           | Risco regulatório                       |
| R5       | Planejar recursos extras para picos de uso e utilizar serviços escaláveis.         | Sobrecarga de infraestrutura            |
| R6       | Incluir sessões regulares de alinhamento e retrospectivas ágeis.                   | Comunicação falha                       |
| R7       | Desenvolver plano B para substituição rápida de serviços críticos.                 | Terceiros não confiáveis                |
| R8       | Implementar logs e auditoria de acessos em áreas críticas do sistema.              | Vazamento de dados                      |
| R9       | Estimar custos realistas e estabelecer reservas técnicas.                          | Sustentação financeira frágil           |

---

## 3.4 Ações de Contingência

| Id Risco | Plano de Contingência                                                                 |
|----------|----------------------------------------------------------------------------------------|
| R1       | Redefinir escopo e renegociar prazos com base nas prioridades redefinidas.            |
| R2       | Substituir rapidamente a API por alternativa previamente mapeada.                     |
| R3       | Adicionar novas funcionalidades com base no comportamento e sugestões dos usuários.   |
| R4       | Pausar coleta de dados até adequação e emitir comunicado transparente aos usuários.   |
| R5       | Escalonar a infraestrutura com uso de CDN e servidores adicionais sob demanda.        |
| R6       | Criar grupo de suporte colaborativo ou fórum comunitário temporário.                  |
| R7       | Migrar para serviços pagos ou internos conforme análise de viabilidade.               |
| R8       | Interromper imediatamente a exposição, comunicar incidentes e reforçar segurança.     |
| R9       | Reduzir escopo temporariamente ou adotar soluções open-source para mitigar custos.    |
