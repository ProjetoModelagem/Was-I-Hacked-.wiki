# 📌 Backlog do Projeto - Was I Hacked?

## 📋 Descrição do Projeto
*"Was I Hacked?"* é uma plataforma web que permite aos usuários verificarem se suas credenciais (e-mail, senha e nome de usuário) vazaram em alguma violação de dados. O sistema notifica os usuários sobre novos vazamentos identificados e exibe detalhes sobre os incidentes encontrados. O objetivo do projeto é aumentar a conscientização sobre segurança digital e incentivar a adoção de boas práticas.

## 📌 Backlog do Produto

| ID  | História de Usuário | Prioridade |
|-----|---------------------|------------|
| H1  | **COMO** um usuário preocupado com segurança digital, **QUERO** pesquisar se minhas credenciais vazaram, **PARA QUE** eu possa tomar medidas para protegê-las. **DADO** que estou na página principal do site, **QUANDO** eu inserir meu e-mail, nome de usuário ou senha, **ENTÃO** o sistema deverá me informar se houve um vazamento. | ALTA |
| H2  | **COMO** um usuário que deseja ser notificado sobre vazamentos futuros, **QUERO** cadastrar meu e-mail para receber alertas, **PARA QUE** eu possa agir rapidamente caso meus dados sejam comprometidos. **DADO** que eu esteja na interface de notificações, **QUANDO** eu cadastrar meu e-mail, **ENTÃO** receberei alertas sobre novos vazamentos. | ALTA |
| H3  | **COMO** um usuário, **QUERO** visualizar detalhes sobre os vazamentos encontrados, **PARA QUE** eu entenda quais informações foram comprometidas e como mitigar riscos. **DADO** que meus dados foram encontrados em um vazamento, **QUANDO** eu clicar no resultado da pesquisa, **ENTÃO** poderei ver detalhes como a data do vazamento e quais informações foram expostas. | MÉDIA |
| H4  | **COMO** administrador do sistema, **QUERO** atualizar a base de dados com novas violações de segurança, **PARA QUE** os usuários tenham acesso a informações atualizadas. **DADO** que uma nova base de dados de vazamentos está disponível, **QUANDO** eu fizer o upload dela no sistema, **ENTÃO** os dados serão processados e disponibilizados para consulta. | ALTA |
| H5  | **COMO** um usuário, **QUERO** que a plataforma tenha uma interface intuitiva e responsiva, **PARA QUE** eu possa utilizá-la em qualquer dispositivo. **DADO** que eu estou acessando o site em um dispositivo móvel, **QUANDO** eu realizar uma pesquisa, **ENTÃO** a interface deverá se adaptar para garantir uma boa experiência de uso. | MÉDIA |
| H6  | **COMO** um usuário preocupado com segurança, **QUERO** que o site não armazene minhas informações sensíveis, **PARA QUE** eu tenha certeza de que meus dados não serão comprometidos. **DADO** que o sistema não armazena senhas, **QUANDO** eu fizer uma pesquisa por uma credencial, **ENTÃO** o sistema apenas verificará os vazamentos sem salvar os dados informados. | ALTA |
| H7  | **COMO** um usuário avançado ou empresa, **QUERO** a possibilidade de integrar a plataforma com outros serviços de segurança, **PARA QUE** eu possa automatizar a verificação de vazamentos. **DADO** que eu tenha uma chave de API, **QUANDO** eu fizer requisições autenticadas, **ENTÃO** o sistema deverá retornar os resultados da busca programaticamente. | BAIXA |

## 📌 Considerações
- O sistema **não armazenará** informações sensíveis dos usuários.
- As **APIs utilizadas devem ser seguras e bem documentadas**.
- A plataforma será desenvolvida seguindo **boas práticas de segurança digital**.

---

📅 **Prazo de MVP**: 3 meses  
🚀 **Prazo da versão final**: 5 meses  
👥 **Equipe:**  
🔹 **DEV:** Guilherme de Abreu  
🔹 **PO:** Gustavo Flores  
🔹 **Gerente:** Kaique Fernandes  
