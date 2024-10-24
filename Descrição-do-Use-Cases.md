## Use Case 01: Fazer Login
Ator: Utilizador

Descrição: O utilizador insere as suas credenciais (nome de utilizador e palavra-passe) para aceder ao sistema.

Comportamento normal:
* O utilizador insere o nome de utilizador e a palavra-passe.
* O sistema verifica as credenciais.
* O utilizador é autenticado e redirecionado para a página inicial.

Comportamento alternativo:
* O utilizador insere credenciais incorretas. O sistema exibe uma mensagem de erro e permite uma nova tentativa.

## Use Case 02: Recuperar Palavra-passe
Ator: Utilizador

Descrição: O utilizador solicita a redefinição da sua palavra-passe por email.

Comportamento normal:
* O utilizador insere o seu email.
* O sistema envia um email com um link para redefinição de palavra-passe.

Comportamento alternativo:
* O utilizador insere um email que não está registado no sistema. O sistema exibe uma mensagem de erro.

## Use Case 08: Finalizar Compra
Ator: Utilizador

Descrição: O utilizador finaliza a compra de produtos que estão no carrinho.

Comportamento normal:
* O utilizador verifica os produtos no carrinho.
* O utilizador escolhe o método de pagamento e insere os dados de envio.
* O sistema comunica com o Sistema de Pagamentos para processar o pagamento.
* A compra é confirmada e o utilizador recebe uma confirmação.

Comportamento alternativo:
* O pagamento falha por motivos como saldo insuficiente ou erro de comunicação. O sistema notifica o utilizador do erro e permite tentar novamente.