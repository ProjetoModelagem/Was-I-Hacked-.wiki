## 1. Pontos Não Ajustados (PNA)

Para cada caso de uso usamos 4 critérios para calcular a complexidade, com base na interação com o sistema, regras envolvidas, entidades manipuladas e tipo de manipulação de dados.

| Critério                     | Valor Usado | Justificativa                                                                 |
|-----------------------------|-------------|-------------------------------------------------------------------------------|
| Tipo de interação           | 3           | Todas as funcionalidades envolvem interação direta do usuário com interface gráfica web. |
| Regras de negócio           | 2           | Cada caso possui 2 a 3 regras, como validação de credenciais, cadastro de alertas e exibição condicional de resultados. |
| Entidades manipuladas       | 2           | Os casos de uso interagem com entidades como `Usuário`, `Alerta`, `Vazamento`, `Base de Dados`. |
| Tipo de manipulação de dados| 3           | O sistema realiza **atualizações** e **cadastros** (ex: upload de bases, criação de alertas, verificação de credenciais). |

**PNA por UC = 3 + 2 + 2 + 3 = 10 pontos**

Como temos **4 funcionalidades** descritas no backlog (H1 a H4), temos:

**PNA Total = 10 × 4 = 40**



**PNA por UC = 3 + 2 + 2 + 3 = 10**

### Cálculo:
- **PNA Total (4 histórias)** = 10 × 4 = 40
- **Fator de Ajuste (DA)** = 18
- **Coeficiente de Complexidade (C)** = 1

**PA = 40 × 1 = 40**

**PUC = (40 × 18) ÷ 36 = 720 ÷ 36 = 20**

---

## Estimativas de Esforço, Prazo e Custo

- **Esforço Total = 20 horas/PUC × 20 PUC = 400 horas**
- **Equipe: 3 pessoas**
- **Jornada: 8 horas/dia**

### Prazo
- 400 horas ÷ 24 horas = **20 dias úteis**

### Custo
- 400 horas × R$ 70,00 = **R$ 28.000,00**

# Quadro Kanban - Was I Hacked?

## To Do
- [ ] H2: Cadastro de e-mail para receber alertas (Prioridade: Média)
- [ ] H3: Visualizar detalhes dos vazamentos (Prioridade: Média)

## In Progress
- [ ] H1: Verificar se credenciais foram vazadas (Prioridade: Alta)
- [ ] H4: Atualizar base de dados com novos vazamentos (Prioridade: Alta)

## Testing
- [ ] Testar fluxo de verificação (H1)
- [ ] Testar upload de base e processamento (H4)

## Done
- [ ] (serão movidas conforme entregues)
