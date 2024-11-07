### Utilizador:
fazerLogin(email, senha): Permite ao utilizador acessar o sistema.

editarPerfil(dados): Permite ao utilizador alterar informações de perfil.

visualizarHistorico(): Retorna o histórico de transações do utilizador.

### Administrador:
gerirProdutos(): Permite adicionar, editar ou remover produtos.

gerirUtilizadores(): Permite visualizar e alterar informações dos utilizadores.

### Produto:
atualizarEstoque(quantidade): Atualiza a quantidade disponível em estoque.

exibirDetalhes(): Retorna informações detalhadas do produto.

### Carrinho:
adicionarProduto(produto): Adiciona um produto ao carrinho.

removerProduto(produto): Remove um produto do carrinho.

calcularTotal(): Calcula o valor total dos produtos no carrinho.

### Encomenda:
atualizarStatus(novoStatus): Atualiza o status da encomenda.

exibirDetalhes(): Retorna informações detalhadas da encomenda.

### Pagamento:
processarPagamento(): Realiza o processamento do pagamento.

atualizarStatus(novoStatus): Atualiza o status do pagamento.

### Envio:
atualizarStatus(novoStatus): Atualiza o status de envio.

estimativaEntrega(): Retorna a data estimada de entrega.

### Avaliação:
exibirAvaliacao(): Exibe as avaliações de um produto.