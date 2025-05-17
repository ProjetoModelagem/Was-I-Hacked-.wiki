## 🧠 Renovação de Conceito e Componentes

A partir da evolução do entendimento do projeto *Was I Hacked?* e das análises realizadas nas fases de levantamento de requisitos, modelagem e estimativas, foi necessário revisar alguns conceitos e componentes técnicos para garantir a aderência às necessidades reais dos usuários e à viabilidade técnica da solução.

### 🔄 Atualizações Conceituais

- **Foco em OSINT prático e automatizado**: Inicialmente, o conceito era centrado apenas na verificação de vazamentos. A nova visão amplia o propósito, permitindo também análise de exposição, nível de criticidade e geração de relatórios automatizados.
- **Visão orientada a serviços**: Com base na análise dos casos de uso e fluxos TO BE, foi adotada uma arquitetura orientada a serviços (SOA), com foco em modularidade e reusabilidade das operações.

### 🧩 Alterações em Componentes

| Componente                  | Situação Inicial                         | Situação Atual                              | Justificativa da Alteração                                  |
|-----------------------------|------------------------------------------|---------------------------------------------|-------------------------------------------------------------|
| Validação de credenciais    | Script manual de verificação             | Integração com API OSINT                    | Automatização e ganho de escala no processo de varredura.   |
| Upload de bases             | Importação estática                      | Módulo com validação de estrutura e parser  | Melhora na consistência dos dados e prevenção de falhas.    |
| Notificação de alertas      | Fora do escopo                           | Cadastro de e-mails e alerta futuro         | Atendimento à necessidade do usuário de ser notificado.     |
| Camada de apresentação      | Interface genérica                       | Interface web com foco em usabilidade       | Melhorar a experiência do usuário e facilitar as interações.|
| Organização dos serviços    | Não segmentado                           | Agrupado por entidade e contexto lógico     | Aplicação dos princípios de SOA na camada de negócios.      |

---

### 📌 Conclusão

A renovação dos conceitos e componentes permite um alinhamento mais fiel entre os objetivos do projeto e as implementações técnicas. Com isso, o sistema se torna mais escalável, coeso e alinhado aos princípios da Engenharia de Software Orientada a Serviços, melhorando a entrega de valor ao usuário final.
