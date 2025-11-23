# Resumo: Análise Semântica

Este documento resume os conceitos fundamentais sobre Análise Semântica abordados no Handout 14 de CS143 (Autumn 2007).

---

## 1. O que é Análise Semântica?

### 📘 Explicação Técnica
A análise sintática (Parsing) garante apenas que a estrutura gramatical está correta (sujeito + verbo + predicado). A **Análise Semântica** verifica se essa estrutura faz sentido.
É a última fase do front-end do compilador. Ela verifica:
*   Se variáveis e funções foram declaradas antes do uso.
*   Se os tipos são compatíveis (ex: não somar string com inteiro).
*   Se os argumentos de uma função batem com a declaração.
*   Regras de escopo e visibilidade.

### 💡 Analogia
*   **Sintaxe:** "A cadeira comeu o arroz." Gramaticalmente, está perfeito (Sujeito + Verbo + Objeto).
*   **Semântica:** Isso não faz sentido! Cadeiras não comem. A análise semântica é o revisor que diz: "Ei, isso está escrito certo, mas é absurdo".

---

## 2. Tipos e Declarações

### 📘 Explicação Técnica
Um **Tipo** define um conjunto de valores e operações possíveis.
*   **Base:** int, float, char, bool.
*   **Composto:** arrays, structs, classes.
*   **Complexo:** listas, árvores (ADTs).

Uma **Declaração** avisa ao compilador o nome e o tipo de um dado. Em linguagens fortemente tipadas, isso é obrigatório para criar a tabela de símbolos.

### 💡 Analogia
*   **Tipo:** É a "espécie" do animal. Se é um "Cachorro" (int), ele pode latir e correr. Se é um "Peixe" (float), ele pode nadar.
*   **Declaração:** É o registro no zoológico. "O animal chamado 'Rex' é um 'Cachorro'". Se você tentar jogar o Rex no aquário, o tratador (Compilador) vai impedir porque sabe que cachorros não respiram na água.

---

## 3. Verificação de Tipos (Type Checking)

### 📘 Explicação Técnica
O processo de garantir que as operações respeitam as regras de tipos.
*   **Estática (Compile-time):** Verifica tudo antes de rodar. Mais seguro e rápido na execução, mas pode rejeitar programas que funcionariam (ex: `if (false) erro_tipo()`). Linguagens: C++, Java, Pascal.
*   **Dinâmica (Runtime):** Verifica durante a execução. Mais flexível, mas mais lento e erros aparecem pro usuário. Linguagens: Lisp, Python, JavaScript.
*   **Coerção:** Conversão automática de tipos (ex: `int` para `float` em uma soma). C faz muito isso; Pascal/Ada evitam.

### 💡 Analogia
*   **Estática:** O segurança revista todos na entrada da festa. Se você estiver com o sapato errado, nem entra.
*   **Dinâmica:** Não tem segurança na porta. Mas se você tentar dançar valsa de chinelo no meio do salão, um fiscal te expulsa na hora.
*   **Coerção:** O segurança vê que você está de tênis, mas a festa é formal. Ele te empresta um sapato social (converte o tipo) para você poder entrar.

---

## 4. Equivalência de Tipos

### 📘 Explicação Técnica
Quando dois tipos são considerados "iguais"?
*   **Equivalência Nominal (Named):** Dois tipos são iguais apenas se tiverem o **mesmo nome**. (Pascal usa isso).
    *   `type A = array[10] of int; type B = array[10] of int;` -> A e B são diferentes.
*   **Equivalência Estrutural (Structural):** Dois tipos são iguais se tiverem a **mesma estrutura** interna. (C usa isso para quase tudo, exceto structs com tags diferentes).
    *   No exemplo acima, A e B seriam iguais.

### 💡 Analogia
Você tem dois copos idênticos, um com uma etiqueta "Água" e outro com etiqueta "H2O".
*   **Nominal:** "Não misturo! Um é Água, o outro é H2O. Nomes diferentes."
*   **Estrutural:** "É o mesmo líquido, a mesma quantidade, o mesmo copo. Pra mim é tudo igual."

---

## 5. Escopo (Scope Checking)

### 📘 Explicação Técnica
Define onde uma variável é visível.
*   **Escopo Estático (Léxico):** Definido pela estrutura do código (blocos `{}`). O compilador sabe exatamente quem é quem olhando o texto. (C, Java, Pascal).
*   **Escopo Dinâmico:** Definido pela pilha de execução. Uma função pode ver variáveis da função que a chamou. (Lisp antigo, Perl opcional).

**Implementação:**
*   **Pilha de Tabelas de Símbolos:** Uma tabela para cada escopo aberto. Empilha ao entrar (`{`), desempilha ao sair (`}`). Procura do topo para o fundo.
*   **Tabela Única Numerada:** Uma tabela global, mas cada entrada tem um ID de escopo.

### 💡 Analogia
*   **Escopo Estático:** Você está no seu quarto (função). Você só pode usar as coisas do seu quarto ou as da casa toda (global). Não pode pegar coisas do quarto do vizinho, mesmo que ele tenha te chamado.
*   **Escopo Dinâmico:** Você está no quarto do vizinho porque ele te chamou. No escopo dinâmico, enquanto você está lá, você pode usar as coisas dele como se fossem suas.

---

## 6. Polimorfismo e Objetos

### 📘 Explicação Técnica
*   **Subtipagem:** Se `B` é subtipo de `A` (herança), posso usar um objeto `B` onde se espera um `A`.
*   **Polimorfismo (C++/Java):** Objetos de classes diferentes respondem à mesma mensagem de formas diferentes (Funções Virtuais). A decisão de qual método chamar é feita em tempo de execução (**Late Binding**) usando uma VTable.

### 💡 Analogia
*   **Subtipagem:** Todo "Fusca" é um "Carro". Se a vaga é para "Carro", posso estacionar o "Fusca".
*   **Polimorfismo:** O comando é "Tocar Alarme".
    *   O Carro faz "Bi-Bi".
    *   O Relógio faz "Trim-Trim".
    *   O Celular vibra.
    *   Você manda o comando genérico "Tocar Alarme" para uma lista de objetos misturados, e cada um sabe como reagir do seu jeito.

---
*Resumo gerado a partir do Handout 14 de CS143.*
