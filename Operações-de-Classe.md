### Utilizador:
FazerLogin(email, senha): Permite ao utilizador acessar o sistema.

EditarPerfil(dados): Permite ao utilizador alterar informações de perfil.

VisualizarHistorico(): Retorna o histórico de transações do utilizador.

### Administrador:
GerirProdutos(): Permite adicionar, editar ou remover produtos.

GerirUtilizadores(): Permite visualizar e alterar informações dos utilizadores.

### Produto:
AtualizarEstoque(quantidade): Atualiza a quantidade disponível em estoque.

ExibirDetalhes(): Retorna informações detalhadas do produto.

### Carrinho:
AdicionarProduto(produto): Adiciona um produto ao carrinho.

RemoverProduto(produto): Remove um produto do carrinho.

CalcularTotal(): Calcula o valor total dos produtos no carrinho.

### Encomenda:
AtualizarStatus(novoStatus): Atualiza o status da encomenda.

ExibirDetalhes(): Retorna informações detalhadas da encomenda.

### Pagamento:
ProcessarPagamento(): Realiza o processamento do pagamento.

AtualizarStatus(novoStatus): Atualiza o status do pagamento.

### Envio:
AtualizarStatus(novoStatus): Atualiza o status de envio.

EstimativaEntrega(): Retorna a data estimada de entrega.

### Avaliação:
ExibirAvaliacao(): Exibe as avaliações de um produto.