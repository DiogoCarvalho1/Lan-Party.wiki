# Requisitos Não Funcionais
## RNF01 - Segurança
Descrição: O sistema deve garantir que todas as comunicações que envolvam dados sensíveis (como pagamentos e informações de utilizadores) sejam protegidas por encriptação SSL/TLS.

Relacionado com: RU01 (Registo de Participantes), RU03 (Gestão de Pagamentos), RS01.02 (Armazenamento de Dados de Participantes), RS03.02 (Armazenamento Seguro de Registos de Pagamentos)
## RNF02 - Escalabilidade
Descrição: O sistema deve ser capaz de escalar horizontalmente para suportar até 5000 participantes simultâneos, sem comprometer o desempenho.

Relacionado com: RU01 (Registo de Participantes), RU02 (Inscrição em Torneios), RS01.01 (Formulário de Registo de Participantes), RS02.01 (Interface para Inscrição em Torneios)
## RNF03 - Tempo de Resposta
Descrição: O tempo de resposta do sistema para operações críticas, como registo e consulta de resultados em tempo real, não deve exceder 2 segundos.

Relacionado com: RU01 (Registo de Participantes), RU04 (Consulta de Resultados de Torneios em Tempo Real), RS04.01 (Atualização de Resultados em Tempo Real), RS01.01 (Formulário de Registo de Participantes)
## RNF04 - Disponibilidade
Descrição: O sistema deve garantir uma disponibilidade mínima de 99.9% durante o período do evento, especialmente para as funcionalidades de registo, inscrição e consulta de resultados.

Relacionado com: RU01 (Registo de Participantes), RU04 (Consulta de Resultados de Torneios em Tempo Real), RS04.01 (Atualização de Resultados em Tempo Real), RS01.02 (Armazenamento de Dados de Participantes)
## RNF05 - Compatibilidade de Navegadores
Descrição: O sistema deve ser compatível com os principais navegadores web, incluindo Chrome, Firefox, Safari e Edge, em suas versões mais recentes.

Relacionado com: RU01 (Registo de Participantes), RU02 (Inscrição em Torneios), RU04 (Consulta de Resultados), RS01.01 (Formulário de Registo de Participantes)
## RNF06 - Compatibilidade com Dispositivos Móveis
Descrição: O sistema deve ser responsivo e acessível através de dispositivos móveis (smartphones e tablets), garantindo uma experiência de utilizador adequada nesses dispositivos.

Relacionado com: RU01 (Registo de Participantes), RU04 (Consulta de Resultados de Torneios em Tempo Real), RS01.01 (Formulário de Registo de Participantes), RS04.02 (Interface de Visualização de Resultados)
## RNF07 - Conformidade com GDPR
Descrição: O sistema deve estar em conformidade com o Regulamento Geral sobre a Proteção de Dados (GDPR), garantindo que os dados pessoais dos participantes sejam tratados de forma segura e que os participantes possam gerir o consentimento para o uso dos seus dados.

Relacionado com: RU01 (Registo de Participantes), RS01.02 (Armazenamento de Dados de Participantes), RS06.01 (Edição de Informações de Participantes)
## RNF08 - Capacidade de Processamento de Pagamentos
Descrição: O sistema deve ser capaz de processar pagamentos de forma eficiente, com latência mínima e segurança, suportando uma carga de até 5000 participantes, caso todos necessitem realizar pagamentos.

Relacionado com: RU03 (Gestão de Pagamentos), RS03.01 (Integração com Serviço de Pagamentos)
## RNF09 - Facilidade de Manutenção
Descrição: O sistema deve ser desenvolvido de maneira a permitir fácil manutenção e atualização de componentes sem interromper a disponibilidade durante o evento.

Relacionado com: RU08 (Autenticação de Administradores), RS08.01 (Sistema de Autenticação Segura)
## RNF10 - Tolerância a Falhas
Descrição: O sistema deve ser capaz de recuperar de falhas técnicas menores sem comprometer o funcionamento geral ou a perda de dados, utilizando backups e replicação de dados em tempo real.

Relacionado com: RS01.02 (Armazenamento de Dados de Participantes), RS03.02 (Armazenamento Seguro de Registos de Pagamentos)
## RNF11 - Usabilidade
Descrição: O sistema deve ser intuitivo e fácil de usar tanto para os participantes quanto para os administradores, permitindo uma navegação simples e clara, com instruções explícitas para todas as principais operações.

Relacionado com: RU01 (Registo de Participantes), RU02 (Inscrição em Torneios), RS01.01 (Formulário de Registo de Participantes), RS02.01 (Interface para Inscrição em Torneios)
## RNF12 - Performance Sob Carga
Descrição: O sistema deve ser capaz de funcionar sob uma carga elevada, mantendo uma performance aceitável, sem queda de qualidade ou atrasos perceptíveis para os utilizadores.

Relacionado com: RU01 (Registo de Participantes), RU04 (Consulta de Resultados de Torneios em Tempo Real), RS01.02 (Armazenamento de Dados de Participantes), RS04.01 (Atualização de Resultados em Tempo Real)
