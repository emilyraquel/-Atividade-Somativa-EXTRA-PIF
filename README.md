# Exercícios Práticos: Evolução do Uso de Ponteiros e Alocação Dinâmica em C

Este repositório contém uma série de 5 atividades práticas e incrementais desenvolvidas em linguagem C. O objetivo principal é consolidar o entendimento sobre ponteiros, passagem por referência, manipulação de estruturas (`structs`), aritmética de ponteiros em arrays e alocação dinâmica de memória (`malloc` e `free`).

---

## 🚀 Estrutura das Atividades

O projeto foi construído de forma modular/incremental, onde cada etapa adiciona uma nova camada de complexidade sobre a anterior:

### 🧩 Atividade 1: Fundamentos de Ponteiros e Modificação Direta
* **Objetivo:** Compreender a sintaxe de declaração e a inicialização de ponteiros.
* **O que foi feito:** Declaração de uma variável `float` para armazenar o preço de um produto e manipulação direta de seu valor na memória através de um ponteiro, aplicando um aumento de 10%.

### 🔄 Atividade 2: Passagem por Referência
* **Objetivo:** Entender o encapsulamento de lógica em funções alterando valores por escopo de referência.
* **O que foi feito:** Criação da função `aplicar_desconto`, que recebe o endereço de memória da variável de preço e um percentual, alterando o valor original diretamente na memória.

### 🏢 Atividade 3: Ponteiros para Structs
* **Objetivo:** Agrupar dados relacionados e manipulá-los eficientemente.
* **O que foi feito:** Criação da `struct Produto` (contendo `id` e `preco`). A função `aplicar_desconto` foi atualizada para receber um ponteiro para a struct, utilizando o operador seta (`->`) para acesso aos membros.

### 📐 Atividade 4: Aritmética de Ponteiros em Arrays
* **Objetivo:** Dominar a navegação em arrays sem depender da sintaxe tradicional de colchetes (`[]`).
* **O que foi feito:** Criação de um array estático de 3 produtos e implementação da função `imprimir_produtos`, que percorre e exibe o estoque utilizando estritamente a aritmética de ponteiros: `(ptr + i)->preco`.

### 💾 Atividade 5: Alocação Dinâmica de Memória (`malloc` e `free`)
* **Objetivo:** Permitir a criação de estruturas de dados flexíveis cujo tamanho é definido em tempo de execução.
* **O que foi feito:** Modificação do programa principal para perguntar ao usuário quantos produtos deseja cadastrar. Alocação dinâmica do array usando `malloc`, preenchimento via iteração de ponteiros, exibição dos dados e liberação correta da memória da Heap com `free`.

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem C** (padrão C99 ou superior)
* **Compilador GCC**

---

## 💻 Como Compilar e Executar o Código

Você pode compilar o arquivo principal utilizando qualquer terminal com o GCC instalado.

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git](https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git)
   cd NOME-DO-REPOSITORIO# -Atividade-Somativa-EXTRA-PIF
