# Atividades do Planejamento do Projeto

## 2.1 Levantamento de Necessidades

### HISTÓRIAS DE USUÁRIO

| ID  | Descrição de Histórias                                                                                                                                 |
|-----|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| H1  | Como usuário ou empresa preocupada com segurança digital, quero verificar se minhas credenciais foram expostas para que eu possa tomar medidas.       |
| H2  | Como usuário ou empresa, quero cadastrar meu e-mail para receber alertas futuros, permitindo reação rápida a novos vazamentos.                       |
| H3  | Como usuário, quero acessar detalhes dos vazamentos identificados para entender quais dados foram comprometidos e como me proteger.                 |
| H4  | Como administrador, quero atualizar o banco de dados com novas violações para que os usuários consultem informações sempre atualizadas.              |

### CRITÉRIOS DE ACEITAÇÃO DAS HISTÓRIAS

| ID  | Critérios de Aceitação                                                                                                                                       |
|-----|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| H1  | Dado que estou na tela inicial, quando eu inserir um e-mail, nome de usuário ou senha e clicar em "Verificar", então o sistema deve informar se houve vazamento. |
| H2  | Dado que estou na seção de alertas, quando eu cadastrar meu e-mail, então o sistema deve enviar notificações em caso de novos vazamentos.                      |
| H3  | Dado que houve vazamento, quando eu clicar em um item da lista, então devo visualizar informações como data da violação e dados comprometidos.                |
| H4  | Dado que uma nova base foi recebida, quando o administrador fizer upload, então o sistema deve processar e disponibilizar os dados para consulta.              |

### REQUISITOS NÃO FUNCIONAIS

| ID     | Descrição                                                                                                                   |
|--------|------------------------------------------------------------------------------------------------------------------------------|
| RNF01  | O sistema não deve armazenar informações sensíveis dos usuários.                                                             |
| RNF02  | A comunicação de dados deve ser criptografada.                                                                               |
| RNF03  | Deve seguir normas de segurança e privacidade de dados.                                                                      |
| RNF04  | Deve implementar defesas contra ataques cibernéticos comuns.                                                                 |
| RNF05  | Consultas devem ser processadas de forma rápida.                                                                             |
| RNF06  | A aplicação deve suportar múltiplos acessos simultâneos.                                                                     |
| RNF07  | A base de dados e o sistema devem ser atualizados periodicamente.                                                            |
| RNF08  | A plataforma deve estar disponível de forma contínua, com alta confiabilidade.                                               |
| RNF09  | Alterações críticas devem ser revisadas e aprovadas antes da implementação.                                                  |
| RNF10  | Deve haver suporte via e-mail ou canal de atendimento online.                                                                |
| RNF11  | A arquitetura deve permitir integração futura com outros serviços.                                                           |
| RNF12  | As tecnologias utilizadas devem ser interoperáveis e documentadas.                                                           |
| RNF13  | A interface deve funcionar bem em diferentes dispositivos e tamanhos de tela.                                                |
| RNF14  | Compatibilidade com os principais navegadores do mercado.                                                                    |
| RNF15  | A estrutura de código deve ser modular e preparada para crescimento.                                                         |
| RNF16  | A infraestrutura do sistema deve estar baseada em nuvem.                                                                     |
| RNF17  | O desenvolvimento deve seguir boas práticas de segurança e qualidade de software.                                            |

## 2.2 Definição do Escopo

### BACKLOG INICIAL DO PRODUTO

| ID  | História de Usuário                                                                                                          | Funcionalidades                                                                                                                                   | Priorização |
|-----|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| H1  | Como usuário, quero verificar se minhas credenciais foram expostas em algum vazamento.                                     | Formulário de inserção de credencial <br> Validação de formato <br> Envio à API de verificação <br> Início da varredura OSINT                    | Alta        |
| H2  | Como usuário, quero cadastrar meu e-mail para receber notificações de novos vazamentos.                                    | Campo de cadastro de e-mail <br> Mecanismo de notificação automática por e-mail                                                                  | Média       |
| H3  | Como usuário, quero visualizar os detalhes dos vazamentos encontrados.                                                     | Tela com histórico de resultados <br> Exibição do tipo de dado exposto <br> Classificação de risco <br> Recomendações de segurança              | Média       |
| H4  | Como administrador, quero importar novos bancos de dados de vazamentos.                                                    | Painel administrativo <br> Upload de base externa <br> Processamento e deduplicação dos dados <br> Atualização da base consultável pelo sistema | Alta        |
