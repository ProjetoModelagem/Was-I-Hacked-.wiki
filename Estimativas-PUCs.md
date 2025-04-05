# Diagrama de Casos de Uso
![](https://github.com/ProjetoModelagem/Was-I-Hacked-/blob/main/Casos.png)
## Tipo de Interação e Casos de Uso

| Caso de Uso                          | Tipo de Interação | Regras de Negócio                                                                 | Entidades                        | Tipo de Manipulação                         | Total PNAs | Coeficiente | PA  | DA  | PUC  |
|-------------------------------------|-------------------|-----------------------------------------------------------------------------------|----------------------------------|----------------------------------------------|------------|-------------|-----|-----|------|
| UC01: Inserir credencial           | 5                 | O usuário deve fornecer uma credencial válida.                                    | Usuário                          | Inserção de credencial                       | 10         | 1           | 10  | 20  | 5.5  |
| UC02: Iniciar varredura OSINT      | 5                 | A credencial deve estar presente e ser válida.                                   | Usuário, Sistema de Varredura    | Início de processo de verificação externa    | 10         | 1           | 10  | 20  | 5.5  |
| UC03: Compilar e processar dados   | 5                 | Dados devem ser coletados e armazenados de forma segura.                         | Resultados, API                  | Compilação e armazenamento de dados          | 12         | 1           | 12  | 20  | 6.6  |
| UC04: Classificar nível de risco   | 5                 | Classificação baseada em critérios definidos pela plataforma.                    | Resultados, Sistema              | Análise e atribuição de nível de risco       | 14         | 1           | 14  | 20  | 7.7  |
| UC05: Visualizar resultados        | 1                 | O usuário deve ter realizado ao menos uma varredura para visualizar os resultados.| Usuário, Resultados              | Exibição dos dados processados               | 10         | 1           | 10  | 20  | 5.5  |

---

## Estimativa de PUC

### Cálculo de Esforço Total
PUC Total = 5.5 + 5.5 + 6.6 + 7.7 + 5.5 = **30.8**

**Esforço total (em horas)** = 30.8 PUC × 20 horas/PUC = **616 horas**

### Cálculo de dias de trabalho
***Dias de trabalho = 616 horas / (3 pessoas × 8 horas/dia) = 25,67 dias ≈ 26 dias***


## Custo Estimado

**Custo Total = 616 horas × R$80,00 = R$49.280**

**Custo total com 4 pessoas = R$49.280 × 4 = R$197.120**

---

## Detalhamento dos Casos de Uso

### UC01: Inserir Credencial
**Tipo de interação:** Simples com validação de entrada  
**Regras de Negócio:**  
- O usuário deve fornecer e confirmar uma credencial (e-mail, telefone, etc.).  
**Entidades:** Usuário  
**Tipo de manipulação:** Criação e validação de entrada no sistema  

---

### UC02: Iniciar Varredura OSINT  
**Tipo de interação:** Média, com comunicação externa (API)  
**Regras de Negócio:**  
- A varredura só pode ser iniciada com credencial válida.  
**Entidades:** Usuário, API de verificação  
**Tipo de manipulação:** Requisição e recebimento de dados externos  

---

### UC03: Compilar e Processar Resultados  
**Tipo de interação:** Média, com armazenamento e transformação de dados  
**Regras de Negócio:**  
- Os dados devem ser processados automaticamente com base nos resultados da API.  
**Entidades:** Resultados, Sistema  
**Tipo de manipulação:** Armazenamento e processamento de dados coletados  

---

### UC04: Classificar Nível de Risco  
**Tipo de interação:** Complexa, com lógica de negócio envolvida  
**Regras de Negócio:**  
- A classificação depende da análise dos tipos de vazamentos identificados.  
**Entidades:** Resultados, Sistema  
**Tipo de manipulação:** Análise e categorização  

---

### UC05: Visualizar Resultados  
**Tipo de interação:** Simples  
**Regras de Negócio:**  
- Somente usuários autenticados podem acessar os resultados.  
**Entidades:** Usuário, Resultados  
**Tipo de manipulação:** Leitura e exibição de dados  
