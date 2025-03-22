# Projeto: **Was I Hacked?**

## Escopo do Projeto

### Backlog do Produto

| ID  | História de Usuário | Critérios de Aceitação | Prioridade |
|-----|---------------------|------------------------|------------|
| H1  | COMO uma empresa ou usuário preocupado com segurança digital, QUERO pesquisar se minhas credenciais vazaram, PARA QUE eu possa tomar medidas para protegê-las. | DADO que estou na página principal do site, QUANDO eu inserir meu e-mail, nome de usuário ou senha, ENTÃO o sistema deverá me informar se houve um vazamento. | ALTA |
| H2  | COMO uma empresa ou usuário que deseja ser notificado sobre vazamentos futuros, QUERO cadastrar meu e-mail para receber alertas, PARA QUE eu possa agir rapidamente caso meus dados sejam comprometidos. | DADO que eu esteja na interface de notificações, QUANDO eu cadastrar meu e-mail, ENTÃO receberei alertas sobre novos vazamentos. | MÉDIA |
| H3  | COMO uma empresa ou usuário, QUERO visualizar detalhes sobre os vazamentos encontrados, PARA QUE eu entenda quais informações foram comprometidas e como mitigar riscos. | DADO que meus dados foram encontrados em um vazamento, QUANDO eu clicar no resultado da pesquisa, ENTÃO poderei ver detalhes como a data do vazamento e quais informações foram expostas. | MÉDIA |
| H4  | COMO administrador do sistema, QUERO atualizar a base de dados com novas violações de segurança, PARA QUE os usuários tenham acesso a informações atualizadas. | DADO que uma nova base de dados de vazamentos está disponível, QUANDO eu fizer o upload dela no sistema, ENTÃO os dados serão processados e disponibilizados para consulta. | ALTA |

---

## Estimativa de Complexidade (PUC)

### Parâmetros (por caso de uso):
- Tipo de interação: 3 (interface gráfica - complexa)
- Regras de negócio: 2 (2 a 3 regras - média)
- Entidades manipuladas: 2 (2 a 3 entidades - média)
- Tipo de manipulação: 3 (atualizar - complexa)

**PNA por UC = 3 + 2 + 2 + 3 = 10**

### Cálculo:
- **PNA Total (4 histórias)** = 10 × 4 = 40
- **Fator de Ajuste (DA)** = 18
- **Coeficiente de Complexidade (C)** = 1

**PA = PNA × C = 40 × 1 = 40**

**PUC = (PA × DA) ÷ 36 = (40 × 18) ÷ 36 = 720 ÷ 36 = 20**

---

## Estimativas de Esforço, Prazo e Custo

- **Esforço Total = 20 horas/PUC × 20 PUC = 400 horas**
- **Equipe: 3 pessoas**
- **Jornada: 8 horas/dia**

### Prazo
- Total de horas / (3 pessoas × 8 horas/dia) = 400 ÷ 24 = **16,67 dias úteis (~17 dias)**

### Custo
- 400 horas × R$ 70,00 = **R$ 28.000,00**

---

## Riscos do Projeto

### Riscos Organizacionais
| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Falta de apoio da alta gestão | Alto | Apresentar benefícios do sistema com clareza |
| Troca de prioridades estratégicas | Médio | Integrar o projeto ao roadmap institucional |
| Orçamento reduzido | Alto | Reduzir escopo e priorizar funcionalidades essenciais |

### Riscos Técnicos
| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Falha na API de verificação | Alto | Garantir fallback e testes com redundância |
| Ferramentas OSINT desatualizadas | Médio | Atualizar periodicamente e diversificar fontes |
| Incompatibilidade entre componentes | Médio | Realizar testes de integração desde o início |

### Riscos de Pessoas
| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Rotatividade na equipe | Médio | Documentar bem e realizar repasses regulares |
| Falta de conhecimento técnico | Alto | Treinar equipe e buscar consultoria externa |
| Baixa motivação dos membros | Médio | Incentivar entregas incrementais e valorizar conquistas |

---

## Quadro Kanban (Sprint Inicial)

| To Do | In Progress | Testing | Done |
|-------|-------------|---------|------|
| H1 - Verificar credenciais | | | |
| H2 - Alertas de vazamento | | | |
| H3 - Detalhes dos vazamentos | | | |
| H4 - Upload de base de dados | | | |

---

**Repositório**: [Was I Hacked? - GitHub](https://github.com/ProjetoModelagem/Was-I-Hacked-/wiki/Backlog-do-Projeto)
