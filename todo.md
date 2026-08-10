# Project TODO

- [x] Auditar a estrutura existente do projeto e identificar os componentes reutilizáveis
- [x] Definir o modelo de dados relacional compatível com SQL Server
- [x] Criar schema SQL Server para empresas, unidades, usuários, categorias, produtos, estoques, fornecedores, clientes e movimentações
- [x] Implementar saldos, entradas, saídas, transferências, inventário, perdas e auditoria
- [x] Implementar cálculo de custo médio, preço de venda, lucro bruto e margem
- [x] Implementar API para produtos, estoques, movimentações, vendas e relatórios
- [x] Implementar serviços do salão com consumo de produtos
- [x] Implementar fichas técnicas e produção da marmitaria
- [x] Construir dashboard responsivo com indicadores e alertas
- [x] Construir telas de produtos, estoque, movimentações, vendas, serviços, produção e relatórios
- [x] Adicionar validações, estados de carregamento, mensagens de erro e confirmações
- [x] Escrever e executar testes unitários e de integração
- [x] Revisar a interface em desktop e mobile
- [x] Criar checkpoint final com todas as funcionalidades concluídas

## Revisão de implementação

- [x] Implementar entidades faltantes no schema SQL Server: clientes, empresas e unidades
- [x] Criar fluxos e API para transferências, inventário, perdas e auditoria persistida
- [x] Implementar atualização de custo médio ponderado nas entradas de estoque
- [x] Adicionar endpoints reais de vendas e relatórios e conectá-los ao front-end
- [x] Implementar serviços do salão e produção da marmitaria com baixa automática
- [x] Substituir dados simulados por dados reais com estados de loading, erro e vazio
- [x] Executar pnpm test e adicionar testes de integração
- [x] Revisar a interface também em viewport mobile

## Fechamento técnico

- [x] Implementar endpoint e fluxo específico de inventário e perdas com persistência e auditoria
- [x] Aplicar custo médio ponderado nas entradas e atualizar o produto automaticamente
- [x] Expor vendas reais no tRPC e conectar a tela de vendas
- [x] Integrar serviços e produção às fichas técnicas/receitas e à interface
- [x] Remover fallbacks mockados restantes e adicionar estados de erro e vazio
- [x] Adicionar testes de integração para vendas, movimentações e produção

## Refinamentos finais

- [x] Adicionar auditoria automática aos endpoints de perda e ajuste de inventário
- [x] Corrigir custo médio ponderado para estoque consolidado por produto e unidade
- [x] Consumir o endpoint de vendas na tela com validação e estados de operação
- [x] Integrar produção e serviços às receitas e fichas técnicas na interface
- [x] Remover dados simulados remanescentes e padronizar estados de erro e vazio
- [x] Criar testes de integração para venda, movimentação, perda, inventário e produção
