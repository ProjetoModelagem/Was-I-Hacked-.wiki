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

---