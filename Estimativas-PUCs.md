# Diagrama de Casos de Uso
![image](https://github.com/user-attachments/assets/8f1aa5c6-b5fd-46cb-b079-502646f5763f)
## Tipo de Interação e Casos de Uso

| Caso de Uso                          | Tipo de Interação | Regras de Negócio                                                                 | Entidades                        | Tipo de Manipulação                         | Total PNAs | Coeficiente | PA  | DA  | PUC  |
|-------------------------------------|-------------------|-----------------------------------------------------------------------------------|----------------------------------|----------------------------------------------|------------|-------------|-----|-----|------|
| UC01: Inserir credencial           | 3                 | 2                                    | 1                         | 2                       | 10         | 1           | 10  | 18  | 5.5  |
| UC02: Iniciar varredura OSINT      | 1                 | 2                                   |2    | 2    | 10         | 1           | 10  | 18  | 5.5  |
| UC03: Compilar e processar dados   | 2                 | 1                         | 1                  | 2         | 12         | 1           | 12  | 18  | 6.6  |
| UC04: Classificar nível de risco   | 2                 | 2                    | 1              | 3       | 14         | 1           | 14  | 18  | 7.7  |
| UC05: Visualizar resultados        | 3                 | 2| 2              | 1               | 10         | 1           | 10  | 18  | 5.5  |

---

# Estimativa de PUC

### Cálculo de Esforço Total
PUC Total = 5.5 + 5.5 + 6.6 + 7.7 + 5.5 = **30.8**

**Esforço total (em horas)** = 30.8 PUC × 18 horas/PUC = **554,4 horas**

### Cálculo de dias de trabalho
***Dias de trabalho = 554,4 horas / (3 pessoas × 8 horas/dia) ≈ 23 dias***


## Custo Estimado

**Custo Total = 554,4 horas × R$70,00 = R$38.807,00**

**Custo total com 4 pessoas = R$38.807,00 × 4 = R$155.232,00**

---

# Detalhamento dos Casos de Uso

### UC01: Inserir Credencial
**Tipo de interação:** Complexa    
**Regras de Negócio:**  
- O sistema deve validar se a credencial inserida segue um formato aceitável.
- Se a credencial for inválida, um erro deve ser retornado ao usuário.  
**Entidades:** Usuário  
**Tipo de manipulação:** Criação e validação de entrada no sistema  

---

### UC02: Iniciar Varredura OSINT  
**Tipo de interação:** Simples  
**Regras de Negócio:**  
- O sistema deve iniciar a varredura de credenciais em diversas fontes OSINT.
- A API deve coletar e armazenar temporariamente os resultados das buscas.            
**Entidades:** Usuário, API Was I Hacked      
**Tipo de manipulação:** Requisição e recebimento de dados externos  

---

### UC03: Compilar e Processar Resultados  
**Tipo de interação:** Média  
**Regras de Negócio:**  
- Os dados devem ser processados automaticamente com base nos resultados da API.  
**Entidades:** Resultados  
**Tipo de manipulação:** Armazenamento e processamento de dados coletados  

---

### UC04: Classificar Nível de Risco  
**Tipo de interação:** Média   
**Regras de Negócio:**  
- O sistema deve categorizar os vazamentos detectados em níveis de risco: leve, moderado e crítico.
- Classificação deve ser baseada na quantidade e origem dos dados vazados.  
**Entidades:** Resultados          
**Tipo de manipulação:** Análise e categorização  

---

### UC05: Visualizar Resultados  
**Tipo de interação:** Complexa   
**Regras de Negócio:**  
- Com base no nível de risco identificado, o sistema deve sugerir medidas corretivas, como trocar senhas, ativação de autenticação multifator e remoção de contas expostas.
- O sistema deve exibir ao usuário os detalhes do vazamento de forma clara e objetiva.        
**Entidades:** Usuário, Resultados  
**Tipo de manipulação:** Leitura e exibição de dados  

---

# Especificação das Regras de Negócio

## Validação de Credenciais
- O sistema deve validar se a credencial inserida segue um formato aceitável.
- Se a credencial for inválida, um erro deve ser retornado ao usuário.

## Processo de Varredura OSINT
- O sistema deve iniciar a varredura de credenciais em diversas fontes OSINT, incluindo ferramentas como theHarvester, Holehe, Maigret, Google Dorking e Web Scraping.
- A API deve coletar e armazenar temporariamente os resultados das buscas.

## Classificação de Risco
- O sistema deve categorizar os vazamentos detectados em níveis de risco: leve, moderado e crítico.
- A classificação deve ser baseada na quantidade e origem dos dados vazados.

## Geração de Recomendações
- Com base no nível de risco identificado, o sistema deve sugerir medidas corretivas, como troca de senhas, ativação de autenticação multifator e remoção de contas expostas.

## Apresentação de Resultados
- O sistema deve exibir ao usuário os detalhes do vazamento de forma clara e objetiva.
