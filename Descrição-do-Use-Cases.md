## Use Case 01: Fazer Login
Ator: Utilizador

Descrição: O utilizador insere as suas credenciais (nome de utilizador e palavra-passe) para aceder ao sistema.

Comportamento normal:
* O utilizador insere o nome de utilizador e a palavra-passe.
* O sistema verifica as credenciais.
* O utilizador é autenticado com sucesso e é redirecionado para a página inicial.

Comportamento alternativo:
* Se as credenciais forem inválidas, o sistema exibe uma mensagem de erro e solicita que o utilizador tente novamente.
* Se o utilizador esquecer a palavra-passe, poderá aceder ao Use Case "Recuperar Palavra-passe".

## Use Case 02: Recuperar Palavra-passe

Ator: Utilizador

Descrição: O utilizador solicita a redefinição da sua palavra-passe através do email.

Comportamento normal:
* O utilizador solicita a recuperação de palavra-passe inserindo o seu email.
* O sistema envia um link para redefinir a palavra-passe.
* O utilizador clica no link e redefine a sua palavra-passe com sucesso.

Comportamento alternativo:
* O email inserido não está registado. O sistema exibe uma mensagem de erro e pede que tente novamente.
* Se o link de redefinição expirar, o utilizador terá que solicitar um novo.

## UC03: Consultar Perfil

Ator: Utilizador

Descrição: O utilizador pode visualizar os detalhes do seu perfil, incluindo informações como nome, email e histórico de transações.

Comportamento normal:
* O utilizador acede ao seu perfil a partir do menu.
* O sistema exibe as informações pessoais e o histórico de transações do utilizador.

Comportamento alternativo:
* Se o utilizador não estiver autenticado, será redirecionado para a página de login.

## Use Case 04: Editar Perfil

Ator: Utilizador

Descrição: O utilizador pode editar as suas informações de perfil, como o nome, email ou foto de perfil.

Comportamento normal:
* O utilizador navega até a página de edição de perfil.
* O utilizador altera os campos necessários.
* O sistema guarda as novas informações e exibe uma mensagem de sucesso.

Comportamento alternativo:
* Se ocorrer um erro ao salvar os dados, o sistema exibirá uma mensagem de erro.

## Use Case 05: Consultar Histórico de Transações

Ator: Utilizador

Descrição: O utilizador pode visualizar o seu histórico de compras realizadas no sistema.

Comportamento normal:
* O utilizador acede à página de histórico de transações.
* O sistema exibe a lista de todas as transações feitas pelo utilizador, incluindo detalhes como data e valor.

Comportamento alternativo:
* Se o utilizador não tiver transações, o sistema exibe uma mensagem informativa.

## Use Case 06: Pesquisar Produtos

Ator: Utilizador

Descrição: O utilizador pode pesquisar produtos utilizando critérios como nome, categoria e preço.

Comportamento normal:
* O utilizador insere os termos de pesquisa.
* O sistema exibe os produtos correspondentes aos critérios.

Comportamento alternativo:
* Se não forem encontrados produtos que correspondam à pesquisa, o sistema exibe uma mensagem de "nenhum resultado encontrado".

## Use Case 07: Adicionar Produtos ao Carrinho

Ator: Utilizador

Descrição: O utilizador adiciona um ou mais produtos ao carrinho para compra futura.

Comportamento normal:
* O utilizador seleciona o produto desejado.
* O sistema adiciona o produto ao carrinho.
* O utilizador pode continuar a adicionar produtos ou proceder para a finalização da compra.

Comportamento alternativo:
* Se o produto estiver indisponível, o sistema exibe uma mensagem informando sobre a indisponibilidade.

## Use Case 08: Finalizar Compra

Ator: Utilizador

Descrição: O utilizador finaliza a compra dos produtos que estão no carrinho.

Comportamento normal:
* O utilizador verifica os produtos no carrinho.
* O utilizador insere as informações de envio e escolhe o método de pagamento.
* O sistema comunica com o Sistema de Pagamento para processar o pagamento.
* O utilizador recebe a confirmação da compra.

Comportamento alternativo:
* Se o pagamento falhar, o sistema exibe uma mensagem de erro e pede que o utilizador tente novamente ou selecione outro método de pagamento.

## Use Case 09: Acompanhar Encomenda

Ator: Utilizador

Descrição: O utilizador pode acompanhar o estado das suas encomendas.

Comportamento normal:
* O utilizador acede à página de encomendas.
* O sistema exibe o estado da encomenda (ex.: em preparação, enviado, entregue).

Comportamento alternativo:
* Se não houver encomendas pendentes, o sistema exibe uma mensagem informativa.

## Use Case 10: Avaliar Produtos

Ator: Utilizador

Descrição: O utilizador pode avaliar um produto adquirido, deixando uma classificação e um comentário.

Comportamento normal:
* O utilizador seleciona o produto que deseja avaliar.
* O utilizador insere a avaliação e comentário.
* O sistema salva a avaliação e exibe uma mensagem de sucesso.

Comportamento alternativo:
* Se o utilizador tentar avaliar um produto que não comprou, o sistema exibe uma mensagem de erro.

## Use Case 11: Gerir Produtos (Administrador)

Ator: Administrador

Descrição: O administrador pode adicionar, editar ou remover produtos no sistema.

Comportamento normal:
* O administrador acede à área de gestão de produtos.
* O administrador escolhe adicionar, editar ou remover um produto.
* O sistema realiza a operação escolhida e exibe uma mensagem de sucesso.

Comportamento alternativo:
* Se ocorrer um erro durante a operação, o sistema exibe uma mensagem de erro.

## Use Case 12: Gerir Utilizadores (Administrador)

Ator: Administrador

Descrição: O administrador pode gerir as contas de utilizadores, como editar ou remover perfis.

Comportamento normal:
* O administrador acede à área de gestão de utilizadores.
* O administrador seleciona um utilizador e escolhe editar ou remover o perfil.
* O sistema realiza a operação e exibe uma mensagem de sucesso.

Comportamento alternativo:
* Se o administrador tentar editar um utilizador inexistente, o sistema exibe uma mensagem de erro.