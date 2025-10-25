# Mapeamento de Domínio - Sistema de Gerenciamento de Estoque

## Entidades de Domínio

1. **Produto**
   - ID único
   - Nome
   - Tamanho
   - Cor
   - Quantidade em estoque
   - Quantidade mínima

2. **Estoque**
   - Quantidade disponível
   - Histórico de movimentações

3. **Alerta**
   - Tipo (e-mail, notificação)
   - Produto relacionado
   - Mensagem
   - Data/hora

4. **Venda**
   - Produto
   - Quantidade vendida
   - Data
   - Lucro gerado

5. **Ordem de Compra**
   - Produtos
   - Quantidade
   - Status
   - Fornecedor
   - Data prevista de entrega

6. **Fornecedor**
   - Nome
   - Contato
   - Prazo de entrega
   - Produtos fornecidos

## Casos de Uso

1. **Rastrear produto individualmente**
   - Cadastrar produtos com ID único e atributos adicionais
   - Registrar movimentações de estoque

2. **Definir quantidades mínimas de estoque**
   - Configurar limite mínimo por produto

3. **Receber alertas de estoque baixo**
   - Gerar alerta quando estoque atingir o mínimo
   - Enviar alerta por e-mail ou notificação no sistema

4. **Visualizar histórico de vendas e estoque**
   - Consultar vendas por período
   - Consultar lucro por produto
   - Analisar tendências de estoque e vendas

5. **Gerenciar ordens de compra automaticamente**
   - Criar ordens de compra baseadas nas quantidades mínimas e tendências de vendas
   - Acompanhar status da ordem

6. **Integrar com fornecedores**
   - Receber informações sobre prazos de entrega
   - Atualizar automaticamente status das ordens de compra
