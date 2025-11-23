# Resumo: Tabela de Símbolos

Este documento resume os conceitos fundamentais sobre Tabelas de Símbolos abordados no material de Compiladores (baseado no curso da JKU).

---

## 1. O que é a Tabela de Símbolos?

### 📘 Explicação Técnica
A Tabela de Símbolos é uma estrutura de dados central no compilador. Suas principais responsabilidades são:
1.  **Armazenar:** Guardar todos os nomes declarados no programa (variáveis, funções, classes, constantes) e seus atributos (tipo, valor, endereço, parâmetros).
2.  **Recuperar:** Permitir a busca rápida desses atributos dado um nome. É um mapeamento: `Nome -> (Tipo, Valor, Endereço...)`.

### 💡 Analogia
Imagine a Tabela de Símbolos como o **Departamento de Recursos Humanos (RH)** de uma empresa.
*   Cada vez que alguém é contratado (Declaração), o RH cria uma ficha com nome, cargo, salário e departamento.
*   Quando alguém precisa saber "Quem é o gerente de vendas?", o RH consulta seus arquivos e devolve a informação. Sem o RH, ninguém saberia quem faz o quê.

---

## 2. Estruturas de Dados para a Tabela

### 📘 Explicação Técnica
Como organizar esses dados na memória?
*   **Lista Linear:** Simples, mantém a ordem de declaração, mas a busca é lenta (O(n)) se houver muitos itens.
*   **Árvore Binária:** Busca rápida (O(log n)), mas gasta mais memória e perde a ordem de declaração.
*   **Tabela Hash:** Busca muito rápida (O(1)), mas é mais complexa e perde a ordem.

*Nota:* Para escopos locais (que geralmente têm poucas variáveis), uma lista linear costuma ser suficiente e eficiente.

### 💡 Analogia
*   **Lista Linear:** Um **Pergaminho**. Você escreve os nomes um embaixo do outro. Para achar o último, tem que desenrolar tudo.
*   **Árvore Binária:** Um **Arquivo de Pastas em Ordem Alfabética**. Fácil de achar, mas ocupa espaço físico no armário.
*   **Tabela Hash:** Um **Armário de Correspondência** com nichos (A-C, D-F...). Você joga a ficha direto no nicho certo. É instantâneo.

---

## 3. Símbolos e Objetos

### 📘 Explicação Técnica
Cada nome declarado vira um **Nodo Símbolo**. Em vez de criar classes diferentes para cada tipo de símbolo (Variável, Método, Classe), muitas implementações usam uma classe única "achatada" (`Symbol`) com campos para tudo, para evitar *casts* excessivos.
*   **Campos Comuns:** Nome, Tipo, Próximo Símbolo.
*   **Campos Específicos:** Valor (Constantes), Endereço (Variáveis), Nº de Args (Métodos).

### 💡 Analogia
É o **Crachá Universal**. Em vez de ter um crachá diferente para Visitante, Funcionário e Diretor, a empresa usa um modelo único de cartão plástico.
*   Se for Visitante, preenche o campo "Validade".
*   Se for Diretor, preenche o campo "Sala Privativa".
*   Campos não usados ficam em branco, mas o formato do cartão é o mesmo para facilitar a leitura na catraca.

---

## 4. Escopos (Scopes)

### 📘 Explicação Técnica
O escopo define a região onde um nome é válido.
*   **Universo:** Nomes pré-declarados da linguagem (`int`, `char`, `null`).
*   **Global:** Nomes do programa/classe principal.
*   **Local:** Nomes dentro de um método.

A busca por um nome começa no escopo atual (topo da pilha). Se não encontrar, busca no escopo externo (pai), e assim por diante até o Universo.

### 💡 Analogia
Imagine **Caixas Matrioskas** (aquelas bonecas russas) ou **Vidros Fumê**.
*   Você está dentro da boneca menor (Escopo Local). Você vê o que está dentro dela.
*   Se não achar o que quer, você olha para fora, para a boneca média (Escopo Global).
*   Quem está na boneca média **não** consegue ver o que está dentro da pequena (variáveis locais são privadas).
*   O "Universo" é a sala onde as bonecas estão. O ar, a luz (tipos básicos) estão disponíveis para todas.

---

## 5. Tipos e Compatibilidade

### 📘 Explicação Técnica
Os tipos são representados por **Nodos de Estrutura**.
*   **Primitivos (int, char):** Existe apenas um nodo para `int` em toda a tabela. Todos apontam para ele.
*   **Arrays/Classes:** Criam-se novos nodos estruturais.

**Equivalência de Tipos:**
*   **Nominal (Name Equivalence):** Usado em Java, C++, Z#. Dois tipos são iguais se referenciam o *mesmo nodo* de tipo (têm o mesmo nome). `T1 a; T2 b;` -> `a` e `b` são diferentes, mesmo que `T1` e `T2` sejam idênticos por dentro.
*   **Estrutural (Structural Equivalence):** Usado em Modula-3. Dois tipos são iguais se tiverem a *mesma estrutura* interna.

### 💡 Analogia
*   **Nominal:** Dois clubes exclusivos. O "Clube A" tem piscina e sauna. O "Clube B" tem piscina e sauna. Mas a carteirinha do Clube A não entra no Clube B. O que importa é o **nome** no cartão.
*   **Estrutural:** Você precisa de uma peça de Lego 2x4 vermelha. Não importa se ela veio da caixa "Star Wars" ou da caixa "Cidade". Se ela tem 2 pinos por 4 e é vermelha (**estrutura**), ela serve.

---

## 6. Resolvendo Conflitos LL(1)

### 📘 Explicação Técnica
Às vezes, a gramática é ambígua para o parser apenas olhando o próximo token.
Exemplo: `T x;` (Declaração) vs `T = x;` (Atribuição, se T for uma variável).
Se o parser vê `identificador`, ele não sabe se é um Tipo (início de declaração) ou uma Variável (início de comando).
A Tabela de Símbolos resolve isso: o parser consulta a tabela para saber se o identificador `T` é um tipo ou não.

### 💡 Analogia
Você lê a frase: "Manga é bom".
Sem contexto, você não sabe se "Manga" é a fruta ou a parte da camisa.
A Tabela de Símbolos é o **Dicionário** que você consulta. Se lá diz "Manga (neste contexto): Fruta", você sabe como interpretar a frase. O parser usa a tabela como um oráculo para desempate.

---
*Resumo gerado a partir do material de Compiladores (J.K.U).*
