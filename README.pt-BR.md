# Sistema de Gestão para Restaurantes

[English version](README.md)

Aplicativo que conecta garçom, caixa, gerência, cozinha, bar e o cliente na mesa em tempo real. Desenvolvido em dupla como Trabalho de Conclusão de Curso do Técnico em Informática (Colégio SATC, 2026), em fase de implantação no Restaurante Garcia.

> O código-fonte é privado por se tratar de um produto comercial. Este repositório apresenta o projeto: o problema, as funcionalidades, as decisões técnicas e as telas. Posso demonstrar o sistema funcionando em uma entrevista.

<p align="center">
  <img src="imagens/capa.jpg" width="820" alt="O app no computador do caixa, no tablet da mesa e no celular do garçom">
</p>

---

## O problema

Em um restaurante movimentado, o pedido passa por várias mãos: o garçom anota no papel, leva até a cozinha, o caixa precisa descobrir o que cada mesa consumiu e o gerente só sabe quanto vendeu no fim do dia. Isso gera pedido perdido, conta errada, cliente esperando para ser atendido e nenhum dado para tomar decisões.

## A solução

Um único aplicativo, com uma área para cada função, em que todos enxergam a mesma informação no mesmo instante:

| Perfil | O que faz no app |
|---|---|
| **Garçom** (celular) | Vê o mapa de mesas (livre, ocupada, chamando, pediu a conta, reservada), com cada mesa ficando com o garçom que a abriu, lança o pedido pelo cardápio, envia a comanda para a cozinha e o bar, marca o que foi entregue e vê há quanto tempo cada mesa espera a comida. |
| **Atendente / caixa** (computador ou celular) | Recebe o pagamento (dinheiro, Pix, débito, crédito), divide a conta por pessoa ou por item, aplica desconto com autorização do gerente, reserva mesas e fecha a mesa. |
| **Gerente** (computador) | Acompanha o salão ao vivo, cadastra cardápio, funcionários, mesas, reservas, eventos e promoções de happy hour, configura impressoras e tablets e vê relatórios por período, prato, forma de pagamento, equipe e tempo de espera, com exportação em planilha, PDF e Word. |
| **Cliente** (tablet na mesa) | Consulta o cardápio com fotos, monta o próprio pedido (tamanho, adicionais, o que retirar, como servir a bebida), que o garçom confirma antes de ir para a cozinha e o bar, acompanha o que já chegou, chama o garçom e pede a conta. |
| **Cozinha e bar** | Recebem a comanda impressa automaticamente, separada por setor, só com o que mudou desde o último envio. |

---

## Telas

> Imagens com dados fictícios, de um banco de demonstração.

### Garçom

<p>
  <img src="imagens/garcom-mesas.png" width="230" alt="Mapa de mesas">
  <img src="imagens/garcom-cardapio.png" width="230" alt="Cardápio para lançar o pedido">
  <img src="imagens/garcom-comanda.png" width="230" alt="Comanda com a entrega da comida">
  <img src="imagens/garcom-modo-escuro.png" width="230" alt="Modo escuro">
</p>

Mapa de mesas com uma cor para cada situação, chamados em destaque e tempo de espera da comida; cardápio com busca; comanda com a entrega de cada prato; e modo escuro.

### Atendente

<img src="imagens/atendente-pagamento.png" width="800" alt="Tela de pagamento em três passos: ajustes, forma de pagamento e confirmação">

Pagamento em três passos: ajustes se precisar (desconto, cortesia, CPF na nota), como o cliente vai pagar e a confirmação, com o total sempre no topo. A conta também pode ser dividida por pessoa ou por item.

### Tablet do cliente

<img src="imagens/tablet-inicio.png" width="800" alt="Tela inicial do tablet da mesa">

<img src="imagens/tablet-cardapio.png" width="800" alt="Cardápio do tablet: tocar no preço adiciona o prato ao pedido">

<img src="imagens/tablet-pedido.png" width="800" alt="Passo a passo do prato no tablet">

O cliente monta o próprio pedido: tocar no preço adiciona o prato naquele tamanho, o cardápio marca o que já foi escolhido e uma barra verde mostra o total. Prato com opções abre um passo a passo curto (tirar um ingrediente, adicionais, observação). O garçom confirma o pedido antes de ir para a cozinha e o bar; o restaurante também pode escolher mandar direto.

### Gerente

<img src="imagens/gerente-inicio.png" width="800" alt="Painel inicial do gerente">

<img src="imagens/gerente-relatorios.png" width="800" alt="Relatórios de vendas">

Painel com as reservas do dia, o que precisa de atenção agora (chamados, comida atrasada) e o salão ao vivo. Relatórios por assunto, com exportação em planilha, PDF e Word.

### Login

<img src="imagens/login.png" width="250" alt="Tela de login">

Cada funcionário entra com a própria conta e cai direto na área da sua função. O tablet entra com a conta da mesa dele.

---

## Minha parte no projeto

- **Tablet do cliente:** cardápio, pedido feito pelo próprio cliente com personalização do prato e envio para o garçom confirmar ou direto para a cozinha e o bar.
- **Fluxo de pedidos do garçom:** lançamento dos itens, envio da comanda e controle de entrega de cada mesa.
- **Módulo do atendente completo:** validação do pedido antes de cobrar, descontos e formas de pagamento.
- **Banco de dados:** modelagem e manutenção das coleções no Firebase, junto com meu colega de equipe.

## Tecnologias

- **React Native + Expo**: um único código para Android, tablet e navegador
- **Firebase Authentication**: login e perfis de acesso
- **Cloud Firestore**: banco em tempo real, com regras de segurança por perfil
- **Cloud Functions**: integrações no servidor (notificações push e nota fiscal, prontas para publicar)
- **React Navigation**: uma pilha de telas para cada perfil
- **Impressão térmica em rede (ESC/POS)**: comandas para cozinha e bar
- **GitHub Actions**: testes automáticos a cada envio de código

## Decisões técnicas e desafios

- **Tempo real sem conflito.** Mesas, pedidos e chamados são atualizados ao vivo em todos os aparelhos. Operações com dinheiro (receber, cancelar, mover mesa) rodam em **transações**: dois atendentes na mesma mesa nunca registram a venda duas vezes.
- **Segurança no servidor, não só na tela.** O perfil de cada usuário é conferido pelas regras do Firestore em toda escrita. Esconder um botão no app não é tratado como segurança. O tablet da mesa só enxerga a própria mesa, e o nome de quem reservou fica num documento que só a equipe lê.
- **Funciona sem internet.** Se a conexão cair, a comanda e outras ações ficam guardadas no aparelho e são enviadas quando a internet volta, sem duplicar nem perder pedidos.
- **Regra de negócio separada da tela.** Cálculo de conta, divisão, caixa, tempo de espera e relatórios ficam em funções puras, fáceis de testar.
- **Testes automatizados.** Mais de 400 testes cobrem a lógica, as regras de segurança do banco e o uso das telas no navegador. Um deles roda um dia inteiro do restaurante (reserva, pedido pelo tablet, entrega, pagamento, estorno) com uma conta por pessoa e as regras reais do Firestore nos emuladores. Esse teste já encontrou dois defeitos que os testes com banco simulado não pegavam.
- **Pensado para quem usa.** Modo claro e escuro, botões grandes para o salão, uma cor para cada situação da mesa e avisos claros em vez de mensagens técnicas.

## Equipe

- **Kaiki Pereira Mariano**: [LinkedIn](https://www.linkedin.com/in/kaiki-mariano) · [GitHub](https://github.com/1kaiki)
- **Gustavo Budny**: [GitHub](https://github.com/Gustavobudny)

Contato: kaikipereiramariano@gmail.com
