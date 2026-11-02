# Sistema de Gestão para Restaurantes

Aplicativo que conecta garçom, caixa, gerência e o cliente na mesa em tempo real. Desenvolvido em dupla como Trabalho de Conclusão de Curso do Técnico em Informática (Colégio SATC, 2026) e **hoje em uso em um restaurante real**.

> O código-fonte é privado por se tratar de um produto em uso comercial. Este repositório apresenta o projeto: o problema, as funcionalidades, as decisões técnicas e as telas. Posso demonstrar o sistema funcionando em uma entrevista.

<p align="center">
  <img src="imagens/garcom-mesas.png" width="250" alt="Mapa de mesas do garçom">
  <img src="imagens/gerente-inicio.png" width="560" alt="Painel do gerente">
</p>

---

## O problema

Em um restaurante movimentado, o pedido passa por várias mãos: o garçom anota no papel, leva até a cozinha, o caixa precisa descobrir o que cada mesa consumiu e o gerente só sabe quanto vendeu no fim do dia. Isso gera pedido perdido, conta errada, cliente esperando para ser atendido e nenhum dado para tomar decisões.

## A solução

Um único aplicativo, com uma área para cada função, em que todos enxergam a mesma informação no mesmo instante:

| Perfil | O que faz no app |
|---|---|
| **Garçom** (celular) | Vê o mapa de mesas (livre, ocupada, chamando, pediu a conta, reservada), lança o pedido pelo cardápio, envia a comanda para a cozinha e o bar e marca o que foi entregue. |
| **Atendente / caixa** (computador ou tablet) | Recebe o pagamento (dinheiro, Pix, débito, crédito), divide a conta, aplica desconto com regra de autorização e fecha a mesa. |
| **Gerente** (computador) | Acompanha o salão ao vivo, cadastra cardápio, funcionários e eventos, configura impressoras e tablets e vê relatórios de vendas. |
| **Cliente** (tablet na mesa) | Consulta o cardápio com fotos, acompanha o próprio pedido, chama o garçom e pede a conta sem precisar levantar a mão. |
| **Cozinha e bar** | Recebem a comanda impressa automaticamente, separada por setor, só com o que mudou desde o último envio. |

---

## Telas

> Imagens geradas com dados fictícios, a partir de um banco de dados simulado usado nos testes automatizados.

### Garçom

<p>
  <img src="imagens/garcom-mesas.png" width="230" alt="Mapa de mesas">
  <img src="imagens/garcom-cardapio.png" width="230" alt="Cardápio para lançar o pedido">
  <img src="imagens/garcom-comanda.png" width="230" alt="Comanda antes do envio">
  <img src="imagens/garcom-modo-escuro.png" width="230" alt="Modo escuro">
</p>

Mapa de mesas com chamados em destaque, cardápio por categoria, comanda com observações por item e modo escuro.

### Atendente

<img src="imagens/atendente-pagamento.png" width="800" alt="Tela de pagamento">

Conta da mesa, formas de pagamento, desconto ou cortesia e CPF na nota.

### Gerente

<img src="imagens/gerente-inicio.png" width="800" alt="Painel inicial do gerente">

<img src="imagens/gerente-relatorios.png" width="800" alt="Relatórios de vendas">

Painel com o que precisa de atenção agora e relatórios por período, prato, forma de pagamento e funcionário, com exportação em planilha, PDF e Word.

### Tablet do cliente

<img src="imagens/tablet-inicio.png" width="800" alt="Tela inicial do tablet da mesa">

<img src="imagens/tablet-cardapio.png" width="800" alt="Cardápio no tablet">

### Login

<img src="imagens/login.png" width="250" alt="Tela de login">

Cada funcionário entra com a própria conta e cai direto na área da sua função.

---

## Minha parte no projeto

- **Fluxo de pedidos do garçom:** lançamento dos itens, envio da comanda e controle de entrada e saída dos pedidos de cada mesa.
- **Módulo do atendente completo:** validação do pedido antes de cobrar, descontos e formas de pagamento.
- **Banco de dados:** modelagem e manutenção das coleções no Firebase, junto com meu colega de equipe.

## Tecnologias

- **React Native + Expo**: um único código para Android, tablet e navegador
- **Firebase Authentication**: login e perfis de acesso
- **Cloud Firestore**: banco em tempo real, com regras de segurança por perfil
- **Cloud Functions**: notificações push e integrações no servidor
- **React Navigation**: uma pilha de telas para cada perfil
- **Impressão térmica em rede (ESC/POS)**: comandas para cozinha e bar
- **GitHub Actions**: testes automáticos a cada envio de código

## Decisões técnicas e desafios

- **Tempo real sem conflito.** Mesas, pedidos e chamados são atualizados ao vivo em todos os aparelhos. Operações com dinheiro (receber, cancelar, mover mesa) rodam em **transações**: dois atendentes na mesma mesa nunca registram a venda duas vezes.
- **Segurança no servidor, não só na tela.** O perfil de cada usuário é conferido pelas regras do Firestore em toda escrita. Esconder um botão no app não é tratado como segurança.
- **Funciona sem internet.** Se a conexão cair, a comanda e outras ações ficam guardadas no aparelho e são enviadas quando a internet volta, sem duplicar nem perder pedidos.
- **Regra de negócio separada da tela.** Cálculo de conta, Pix, caixa e relatórios ficam em funções puras, fáceis de testar.
- **Testes automatizados.** Mais de 300 testes cobrem a lógica, as regras de segurança do banco e o uso real das telas no navegador (garçom, caixa, gerente e tablet), com o Firebase simulado.
- **Pensado para quem usa.** Modo claro e escuro, botões grandes para o salão e avisos claros em vez de mensagens técnicas.

## Equipe

- **Kaiki Pereira Mariano**: [LinkedIn](https://www.linkedin.com/in/kaiki-mariano) · [GitHub](https://github.com/1kaiki)
- **Gustavo Budny**: [GitHub](https://github.com/Gustavobudny)

Contato: kaikipereiramariano@gmail.com
