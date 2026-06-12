# 🚀 Wiki Oficial: WalkWord Smart Store

Bem-vindo à documentação técnica e funcional oficial da **WalkWord Smart Store**. Este espaço centraliza todas as informações sobre a arquitetura, funcionalidades, requisitos e o modelo de dados desenvolvido para o projeto.

---

## 📌 1. Visão Geral do Projeto

O **WalkWord Smart Store** é uma plataforma web de e-commerce inteligente voltada para o segmento de **moda sustentável**, especializada na comercialização de roupas **novas e seminovas**. O projeto foi concebido sob uma abordagem interdisciplinar, integrando Engenharia de Software, Banco de Dados, Inteligência Artificial, Big Data e Infraestrutura de Redes.

### 🎯 Objetivos
* **Geral:** Desenvolver uma solução digital robusta e moderna que promova a economia circular no setor da moda, garantindo uma experiência de compra fluida e personalizada.
* **Específicos:**
  * Implementar uma interface responsiva, intuitiva e focada na experiência do utilizador (UX/UI).
  * Construir um motor de recomendação inteligente baseado no comportamento do utilizador.
  * Garantir a integridade, segurança e escalabilidade dos dados transacionais.
  * Otimizar a infraestrutura utilizando boas práticas de redes e protocolos seguros (HTTPS).

### 🏭 O Problema de Negócio
O mercado de moda sustentável necessita de plataformas que superem a desconfiança na compra de itens seminovos. A WalkWord Smart Store resolve isso oferecendo descrições detalhadas, rastreabilidade, filtros avançados (estado de conservação, cor, tamanho) e um sistema inteligente que conecta o produto certo ao cliente ideal.

---

## ⚙️ 2. Arquitetura e Tecnologias

A solução adota uma arquitetura distribuída e moderna, dividida em camadas bem definidas:

* **Frontend:** Interface rica construída com HTML5, CSS3, JavaScript estruturado e Frameworks SPA (React ou Vue.js), focando em performance e responsividade.
* **Backend:** API RESTful robusta desenvolvida em ecossistemas de alta performance (Node.js, Java ou Python), responsável pelas regras de negócio e integrações.
* **Banco de Dados:** Modelo relacional (PostgreSQL) para consistência transacional ACID de pedidos e utilizadores, com possibilidade de suporte híbrido para Big Data (MongoDB).
* **Inteligência Artificial & Big Data:** Algoritmos de filtragem colaborativa e baseada em conteúdo para análise de comportamento e geração de recomendações de produtos.
* **Infraestrutura:** Hospedagem em nuvem (AWS/Azure/GCP), containerização e comunicação protegida via criptografia SSL/TLS (HTTPS).

---

## 🗄️ 3. Modelagem de Banco de Dados (Dicionário de Dados)

O banco de dados relacional foi estruturado em **9 tabelas principais**, normalizadas para evitar redundâncias e garantir a integridade dos dados (até a 3ª Forma Normal).

### 👥 Módulo de Clientes e Localização

#### Tabela: `clientes`
Armazena as informações cadastrais e credenciais dos utilizadores do sistema.

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_cliente` | Integer | PK, Auto-increment | Identificador único do cliente. |
| `nome` | Varchar | - | Nome completo do utilizador. |
| `email` | Varchar | Not Null, Unique | Endereço de e-mail (usado para login). |
| `senha` | Varchar | - | Hash seguro da senha do utilizador. |
| `cpf` | Varchar | Unique | Cadastro de Pessoa Física. |
| `telefone` | Varchar | - | Telefone de contacto com DDD. |
| `data_nascimento` | Date | - | Data de nascimento para validação de idade. |
| `ativo` | Boolean | Default True | Estado da conta no sistema. |
| `data_cadastro` | Timestamp | - | Data e hora em que a conta foi criada. |

#### Tabela: `enderecos`
Gerencia múltiplos endereços de entrega associados a cada cliente.

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_endereco` | Integer | PK, Auto-increment | Identificador único do endereço. |
| `id_cliente` | Integer | FK (`clientes`) | Vínculo com o proprietário do endereço. |
| `apelido` | Varchar | - | Etiqueta de identificação (Ex: "Casa", "Trabalho"). |
| `cep` | Varchar | - | Código de Endereçamento Postal. |
| `logradouro` | Varchar | - | Nome da rua, avenida, praça, etc. |
| `numero` | Varchar | - | Número do imóvel. |
| `complemento` | Varchar | - | Apartamento, bloco, referências, etc. |
| `bairro` | Varchar | - | Bairro correspondente. |
| `cidade` | Varchar | - | Cidade de entrega. |
| `estado` | Char(2) | - | Sigla do estado (UF). |
| `principal` | Boolean | - | Define se é o endereço padrão para entregas. |

---

### 🛍️ Módulo de Catálogo e Inventário

#### Tabela: `categorias`
Classificação dos produtos da loja (Ex: Casacos, Calças, Calçado).

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_categoria` | Integer | PK, Auto-increment | Identificador único da categoria. |
| `nome` | Varchar | Not Null | Nome descritivo da categoria. |
| `descricao` | Varchar | - | Explicação detalhada da categoria. |
| `ativo` | Boolean | - | Status de exibição no menu de navegação. |

#### Tabela: `tamanhos`
Grade de tamanhos e medidas aceitas pela loja.

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_tamanho` | Integer | PK, Auto-increment | Identificador único do tamanho. |
| `nome` | Varchar | Not Null | Sigla ou número (Ex: P, M, G, 42). |
| `tipo` | Varchar | - | Segmento (Ex: "Adulto", "Infantil", "Calçado"). |

#### Tabela: `produtos`
Entidade abstrata que representa o produto global disponível no catálogo.

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_produto` | Integer | PK, Auto-increment | Identificador único do produto. |
| `id_categoria` | Integer | FK (`categorias`) | Categoria à qual o produto pertence. |
| `nome` | Varchar | - | Nome comercial do item. |
| `descricao` | Text | - | Detalhes do item, material, estado (novo/seminovo). |
| `marca` | Varchar | - | Fabricante ou marca original da peça. |
| `preco` | Numeric | - | Preço base de venda do produto. |
| `imagem_url` | Varchar | - | Link para o armazenamento da foto do item (S3/Cloud). |
| `destaque` | Boolean | - | Define se o produto aparece na home do site. |
| `ativo` | Boolean | - | Status se o item está visível para compras. |
| `data_cadastro` | Timestamp | - | Data de inclusão do produto no sistema. |

#### Tabela: `variacoes_produto`
A instância física real do produto em stock, combinando cor, tamanho e identificador único (SKU).

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_variacao` | Integer | PK, Auto-increment | Identificador único da variação. |
| `id_produto` | Integer | FK (`produtos`) | Vínculo com a entidade mãe do produto. |
| `id_tamanho` | Integer | FK (`tamanhos`) | Vínculo com a grade de tamanhos. |
| `cor` | Varchar | - | Cor física do item específico. |
| `sku` | Varchar | Unique | Stock Keeping Unit (Código de barras interno). |
| `estoque` | Integer | - | Quantidade física disponível para venda imediata. |

---

### 💳 Módulo Transacional (Vendas e Checkout)

#### Tabela: `pedidos`
Regista o cabeçalho das intenções de compra fechadas na plataforma.

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_pedido` | Integer | PK, Auto-increment | Código único do pedido/encomenda. |
| `id_cliente` | Integer | FK (`clientes`) | Comprador responsável pelo pedido. |
| `id_endereco` | Integer | FK (`enderecos`) | Local escolhido para o envio. |
| `status` | Varchar | - | Estado atual (Ex: "Pendente", "Pago", "Enviado"). |
| `valor_produtos` | Numeric | - | Somatório dos subtotais dos itens. |
| `valor_frete` | Numeric | - | Custo cobrado pela entrega Logística. |
| `valor_desconto` | Numeric | - | Deduções aplicadas por cupões ou promoções. |
| `valor_total` | Numeric | - | Valor final cobrado ao cliente (`produtos + frete - desconto`). |
| `data_pedido` | Timestamp | - | Carimbo de data/hora do fecho da compra. |

#### Tabela: `itens_pedido`
Tabela pivô que discrimina quais itens e variações compõem o pedido.

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_item_pedido` | Integer | PK, Auto-increment | Identificador de linha do item. |
| `id_pedido` | Integer | FK (`pedidos`) | Associação com o pedido pai. |
| `id_variacao` | Integer | FK (`variacoes_produto`) | A variação exata de cor/tamanho comprada. |
| `quantidade` | Integer | - | Unidades adquiridas deste item específico. |
| `preco_unitario` | Numeric | - | Preço praticado no momento exato do checkout. |
| `subtotal` | Numeric | - | Valor calculado (`quantidade * preco_unitario`). |

#### Tabela: `pagamentos`
Controlo financeiro e de gateways transacionais das compras realizadas.

| Campo | Tipo de Dados | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_pagamento` | Integer | PK, Auto-increment | Código interno da transação financeira. |
| `id_pedido` | Integer | FK (`pedidos`) | Pedido associado a este pagamento. |
| `forma_pagamento` | Varchar | - | Método de liquidação (Ex: "Pix", "Cartao", "Boleto"). |
| `status` | Varchar | - | Estado no gateway (Ex: "Aprovado", "Estornado"). |
| `valor` | Numeric | - | Montante efetivamente processado. |
| `codigo_transacao` | Varchar | Unique | Código localizador devolvido pela operadora/banco. |
| `data_pagamento` | Timestamp | - | Confirmação da liquidação do valor. |

---

## 🚀 Impacto Social e Ambiental

O modelo operacional da WalkWord foca de forma direta nos objetivos de desenvolvimento sustentável através da **Economia Circular**:
1. **Redução do Desperdício Têxtil:** Prolonga a vida útil de peças que seriam descartadas precocemente.
2. **Consumo Consciente:** Facilita o acesso a peças de vestuário de alta qualidade por uma fração do preço original do mercado, gerando economia doméstica substancial.

---

## 👥 Equipe de Desenvolvimento
Projeto Acadêmico integrado, desenvolvido sob os padrões do SENAI pelos alunos:
* **Enzo Gabriel**
* **Guilherme Bueno**
* **Gustavo Gomes**
* **Vinicius Pereira**
