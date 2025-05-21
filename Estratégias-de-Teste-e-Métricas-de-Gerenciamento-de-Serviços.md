# 🔧 Manutenção de Serviços - Projeto *Was I Hacked?*

## 2.1 Serviço: Inserir Credencial
- **Operação**: Inserir credencial do usuário para análise
- **SLA**: Disponibilidade de 99,90%, tempo de resposta máximo de 100ms
  - a. **Métrica**: Tempo médio de resposta ≤ 100ms
  - b. **Alerta**: Caso o tempo de resposta ultrapasse 80ms em 3 requisições consecutivas
  - c. **Incidente**: Quando a operação estiver indisponível ou o tempo superar 500ms
  - d. **Ações Corretivas**: Ajustar configurações de performance e revisar a lógica de inserção

---

## 2.2 Serviço: Iniciar Varredura - Encaminhar Dados
- **Operação**: Encaminhar dados para serviços de verificação
- **SLA**: Disponibilidade de 99,80%, tempo de resposta máximo de 60ms
  - a. **Métrica**: Tempo médio de encaminhamento ≤ 60ms
  - b. **Alerta**: Quando tempo de resposta superar 50ms
  - c. **Incidente**: Se o serviço não encaminhar os dados em até 600ms
  - d. **Ações Corretivas**: Revisar conexão com APIs externas e aplicar balanceamento de carga

---

## 2.3 Serviço: Iniciar Varredura - Verificar IP
- **Operação**: Verificação de exposição do IP
- **SLA**: Disponibilidade de 99,80%, tempo máximo de 60ms
  - a. **Métrica**: Tempo de resposta ≤ 60ms
  - b. **Alerta**: Quando o tempo médio ultrapassar 55ms
  - c. **Incidente**: Falha quando tempo for superior a 500ms
  - d. **Ações Corretivas**: Ajustar consultas e otimizar validação do IP

---

## 2.4 Serviço: Iniciar Varredura - Verificar Email
- **Operação**: Verificação de exposição do e-mail
- **SLA**: Disponibilidade de 99,80%, resposta em até 60ms
  - a. **Métrica**: Resposta ≤ 60ms
  - b. **Alerta**: Se resposta ultrapassar 50ms
  - c. **Incidente**: Se demorar mais que 500ms ou falhar
  - d. **Ações Corretivas**: Revisar integração com base de dados OSINT

---

## 2.5 Serviço: Iniciar Varredura - Verificar Senha
- **Operação**: Verificação de exposição de senha
- **SLA**: Disponibilidade de 99,80%, tempo máximo de 60ms
  - a. **Métrica**: Tempo ≤ 60ms
  - b. **Alerta**: Acima de 50ms
  - c. **Incidente**: Mais de 500ms ou falha
  - d. **Ações Corretivas**: Otimização de algoritmos hash e consultas

---

## 2.6 Serviço: Criar Relatório - Gerar Relatório
- **Operação**: Gerar relatório de exposição
- **SLA**: Disponibilidade de 99,50%, tempo máximo de 30ms
  - a. **Métrica**: Geração ≤ 30ms
  - b. **Alerta**: Se geração exceder 25ms
  - c. **Incidente**: Quando tempo ultrapassar 1000ms
  - d. **Ações Corretivas**: Revisar modelo de relatório e reduzir dados processados

---

## 2.7 Serviço: Criar Relatório - Exibir Relatório
- **Operação**: Exibir relatório gerado ao usuário
- **SLA**: Disponibilidade de 99,50%, tempo máximo de 30ms
  - a. **Métrica**: Tempo de exibição ≤ 30ms
  - b. **Alerta**: Mais de 25ms
  - c. **Incidente**: Falha se superior a 800ms
  - d. **Ações Corretivas**: Ajustar renderização da interface

---

## 2.8 Serviço: Classificar Exposição
- **Operação**: Classificar o risco da exposição
- **SLA**: Disponibilidade de 99,70%, tempo de resposta máximo de 40ms
  - a. **Métrica**: Resposta ≤ 40ms
  - b. **Alerta**: Quando exceder 35ms
  - c. **Incidente**: Se ultrapassar 700ms
  - d. **Ações Corretivas**: Otimizar lógica de classificação

---

## 2.9 Serviço: Validar Dados
- **Operação**: Validar dados submetidos pelo usuário
- **SLA**: Disponibilidade de 99,90%, tempo máximo de 1000ms
  - a. **Métrica**: Tempo ≤ 1000ms
  - b. **Alerta**: Quando atingir 900ms
  - c. **Incidente**: Falha se passar de 2000ms
  - d. **Ações Corretivas**: Melhorar eficiência de validação

---

## 2.10 Serviço: Notificar - Retornar Erros
- **Operação**: Notificar erros detectados
- **SLA**: Disponibilidade de 99,90%, até 200ms
  - a. **Métrica**: Tempo ≤ 200ms
  - b. **Alerta**: Mais de 150ms
  - c. **Incidente**: Se falhar acima de 300ms
  - d. **Ações Corretivas**: Revisar sistema de notificação

---

## 2.11 Serviço: Notificar - Retornar Exceção
- **Operação**: Notificar exceções ocorridas
- **SLA**: Disponibilidade de 99,90%, até 200ms
  - a. **Métrica**: Tempo ≤ 200ms
  - b. **Alerta**: Mais de 150ms
  - c. **Incidente**: Acima de 300ms
  - d. **Ações Corretivas**: Revisar tratamento de exceções

---

## 2.12 Serviço: Notificar - Sugerir Ações
- **Operação**: Sugerir ações corretivas ao usuário
- **SLA**: Disponibilidade de 99,90%, até 100ms
  - a. **Métrica**: Tempo ≤ 100ms
  - b. **Alerta**: Mais de 80ms
  - c. **Incidente**: Se falhar acima de 400ms
  - d. **Ações Corretivas**: Revisar lógica de sugestões

---

## 2.13 Serviço: Compilar Dados
- **Operação**: Compilar dados coletados para análise
- **SLA**: Disponibilidade de 99,90%, tempo máximo de 50ms
  - a. **Métrica**: Compilação ≤ 50ms
  - b. **Alerta**: Quando tempo ultrapassar 45ms
  - c. **Incidente**: Se ultrapassar 900ms
  - d. **Ações Corretivas**: Otimizar processos de agregação de dados
