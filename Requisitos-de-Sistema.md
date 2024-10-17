# Requisitos de Sistema
## Relacionado com RU01 - Registo de Participantes
### RS01.01 - Formulário de Registo de Participantes
Descrição: O sistema deve fornecer um formulário online onde os utilizadores podem registar-se para o evento, preenchendo informações como nome, e-mail e número de identificação.
### RS01.02 - Armazenamento de Dados de Participantes
Descrição: O sistema deve armazenar as informações de registo dos participantes numa base de dados segura.
### RS01.03 - Validação de Dados de Registo
Descrição: O sistema deve validar os dados inseridos pelos utilizadores no momento do registo (e.g., formato de e-mail correto, campos obrigatórios preenchidos).
## Relacionado com RU02 - Inscrição em Torneios
### RS02.01 - Interface para Inscrição em Torneios
Descrição: O sistema deve oferecer uma interface onde os participantes podem escolher e inscrever-se nos torneios disponíveis.
### RS02.02 - Atualização Automática de Vagas em Torneios
Descrição: O sistema deve atualizar automaticamente o número de vagas restantes nos torneios à medida que os participantes se inscrevem.
## Relacionado com RU03 - Gestão de Pagamentos
### RS03.01 - Integração com Serviço de Pagamentos
Descrição: O sistema deve integrar-se com um serviço de pagamentos online (e.g., Stripe, PayPal) para permitir que participantes externos efetuem pagamentos.
### RS03.02 - Armazenamento Seguro de Registos de Pagamentos
Descrição: O sistema deve armazenar registos de todas as transações de forma segura e em conformidade com os padrões de segurança (PCI-DSS).
### RS03.03 - Confirmação de Pagamento
Descrição: O sistema deve enviar uma confirmação automática por e-mail aos participantes após o pagamento ser concluído com sucesso.
## Relacionado com RU04 - Consulta de Resultados de Torneios em Tempo Real
### RS04.01 - Atualização de Resultados em Tempo Real
Descrição: O sistema deve suportar a atualização em tempo real dos resultados dos torneios através de WebSockets ou outra tecnologia de comunicação em tempo real.
### RS04.02 - Interface de Visualização de Resultados
Descrição: O sistema deve fornecer uma interface onde os utilizadores possam consultar os resultados em tempo real, mostrando o progresso dos torneios e os resultados das partidas.
## Relacionado com RU05 - Histórico de Resultados de Torneios
### RS05.01 - Armazenamento de Resultados de Torneios
Descrição: O sistema deve armazenar todos os resultados e estatísticas dos torneios para que possam ser consultados após o evento.
### RS05.02 - Interface de Histórico de Resultados
Descrição: O sistema deve disponibilizar uma página onde os utilizadores possam consultar o histórico completo dos torneios, incluindo os vencedores e dados de cada jogo.
## Relacionado com RU06 - Edição de Inscrição
### RS06.01 - Edição de Informações de Participantes
Descrição: O sistema deve permitir que os participantes editem as suas informações de registo até uma data limite definida antes do evento.
### RS06.02 - Edição de Inscrição em Torneios
Descrição: O sistema deve permitir que os participantes modifiquem as suas inscrições em torneios, se houver vagas disponíveis, antes do início do evento.
## Relacionado com RU07 - Notificações aos Participantes
### RS07.01 - Sistema de Notificações por E-mail
Descrição: O sistema deve enviar notificações automáticas aos participantes sobre mudanças no estado da inscrição, confirmação de pagamento e alterações de horários.
### RS07.02 - Sistema de Notificações In-App
Descrição: O sistema deve fornecer notificações internas na aplicação (in-app), permitindo que os participantes sejam notificados dentro da plataforma.
## Relacionado com RU08 - Autenticação de Administradores
### RS08.01 - Sistema de Autenticação Segura
Descrição: O sistema deve implementar um mecanismo de autenticação seguro para os administradores, utilizando encriptação de senhas e suporte a autenticação de dois fatores (2FA).
## Relacionado com RU09 - Gestão de Participantes
### RS09.01 - Painel de Administração de Participantes
Descrição: O sistema deve fornecer um painel onde os administradores possam visualizar, adicionar, editar e remover participantes.
### RS09.02 - Pesquisa de Participantes
Descrição: O sistema deve permitir que os administradores pesquisem participantes por nome, e-mail ou número de identificação.
## Relacionado com RU10 - Gestão de Torneios
### RS10.01 - Painel de Administração de Torneios
Descrição: O sistema deve fornecer um painel onde os administradores possam criar, modificar ou eliminar torneios, bem como definir as suas regras e horários.
### RS10.02 - Atualização Automática de Brackets
Descrição: O sistema deve gerar automaticamente as tabelas eliminatórias (brackets) e atualizá-las com base nos resultados dos jogos.
## Relacionado com RU11 - Inserção de Resultados de Torneios
### RS11.01 - Formulário para Inserção de Resultados
Descrição: O sistema deve permitir que os organizadores dos torneios inseriam manualmente os resultados de cada jogo.
### RS11.02 - Validação de Resultados
Descrição: O sistema deve validar os resultados inseridos para garantir que correspondem ao formato esperado e que todos os dados necessários estão presentes.
## Relacionado com RU12 - Exportação de Relatórios
### RS12.01 - Exportação de Dados em CSV e PDF
Descrição: O sistema deve permitir a exportação de listas de participantes, estatísticas dos torneios e relatórios financeiros nos formatos CSV e PDF.