# Resumo: Tradução Dirigida por Sintaxe (Syntax Directed Translation - SDT)

Este documento resume os conceitos fundamentais sobre Tradução Dirigida por Sintaxe abordados no Handout 13 de CS143 (Summer 2008).

---

## 1. O que é Tradução Dirigida por Sintaxe?

### 📘 Explicação Técnica
É um método de implementação de compiladores onde a tradução do código fonte é totalmente guiada pelo processo de análise sintática (parsing).
Utiliza-se **Gramáticas de Atributos**, que são gramáticas convencionais aumentadas com:
1.  **Atributos:** Informações associadas a cada símbolo da gramática (ex: valor de um número, tipo de uma variável).
2.  **Regras Semânticas (Ações):** Código associado a cada produção que define como calcular esses atributos.

### 💡 Analogia
Imagine uma linha de montagem de carros (o Parser).
A **SDT** é como colar post-its nas peças conforme elas passam.
*   Quando chega uma porta (Símbolo), o operário cola um post-it (Atributo) dizendo "Cor: Azul".
*   Quando a porta é montada na carroceria (Produção), o operário lê o post-it da porta e anota na ficha do carro: "Carroceria com porta Azul".
O processo de montar o carro (Sintaxe) dirige o preenchimento da ficha técnica (Tradução/Semântica).

---

## 2. Tipos de Atributos

### 📘 Explicação Técnica
Existem duas formas principais de passar informações na árvore de análise:

1.  **Atributos Sintetizados (Synthesized):** A informação sobe da folha para a raiz. O atributo do pai é calculado com base nos filhos.
    *   Exemplo: `E -> E1 + T`. O valor de `E` é a soma dos valores de `E1` e `T`.
2.  **Atributos Herdados (Inherited):** A informação desce da raiz (ou dos irmãos) para os filhos. O atributo do filho depende do pai ou dos irmãos à esquerda.
    *   Exemplo: Declaração de tipo `int a, b, c`. O tipo `int` é definido no início e "passado para baixo" para as variáveis `a`, `b` e `c`.

### 💡 Analogia
*   **Sintetizado (Subindo):** É como uma votação. Cada pessoa (filho) vota, e o resultado da urna (pai) depende da soma dos votos individuais. A informação vai da base para o topo.
*   **Herdado (Descendo):** É como uma herança genética ou ordem do chefe. O chefe (pai) diz "Todos usem gravata vermelha". Os funcionários (filhos) recebem essa informação de cima e a aplicam.

---

## 3. Implementação: Top-Down vs. Bottom-Up

### 📘 Explicação Técnica
*   **Top-Down (Descendente):** Fácil de implementar atributos herdados, pois o pai é processado antes dos filhos. Pode-se passar atributos como parâmetros de função em um analisador recursivo.
*   **Bottom-Up (Ascendente):** Ideal para atributos sintetizados. Como as folhas são processadas antes da raiz, é natural "subir" os valores. Ferramentas como **Yacc/Bison** usam isso.
    *   Em Yacc, `$1`, `$2` são os atributos dos filhos, e `$$` é o atributo do pai (resultado).

### 💡 Analogia
*   **Top-Down:** Você é um gerente que delega tarefas. Você chama o funcionário e já passa as instruções (Atributo Herdado). Quando ele volta, te traz o relatório (Atributo Sintetizado).
*   **Bottom-Up:** Você é um operário que monta caixas. Você pega os itens da esteira (filhos), coloca na caixa e fecha (redução). Você só sabe o peso final da caixa (Atributo Sintetizado) depois de colocar tudo dentro. É difícil saber "para quem é a caixa" (Atributo Herdado) antes de ela estar pronta, a menos que alguém tenha avisado antes.

---

## 4. Exemplo Prático com Yacc

### 📘 Explicação Técnica
No Yacc, associamos tipos C (int, char*, struct) aos símbolos da gramática usando `%union`.
As ações são blocos de código C `{ ... }` inseridos nas regras gramaticais.

**Exemplo de Calculadora:**
```yacc
E : E '+' E   { $$ = $1 + $3; }  /* $$ (Pai) recebe $1 (Esq) + $3 (Dir) */
  | T_Int     { $$ = $1; }       /* $$ recebe o valor do token inteiro */
```

### 💡 Analogia
O Yacc é uma máquina que aceita fichas.
*   `%union` é definir que tipos de fichas a máquina aceita (fichas de número, fichas de texto).
*   `$$ = $1 + $3` é a engrenagem que diz: "Quando caírem duas fichas de número com um sinal de mais no meio, solte uma nova ficha com a soma delas".

---
*Resumo gerado a partir do Handout 13 de CS143.*
