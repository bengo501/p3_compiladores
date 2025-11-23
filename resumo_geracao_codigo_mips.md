# Resumo: Geração de Código Final e MIPS

Este documento resume os conceitos de Geração de Código Final, focando na arquitetura MIPS R2000/R3000 e estratégias de implementação, baseado no Handout 19 de CS143 e nos slides de apoio.

---

## 1. O que é Geração de Código Final?

### 📘 Explicação Técnica
É a última fase do compilador. Ela recebe a Representação Intermediária (IR) e produz código de máquina (ou Assembly) específico para a arquitetura alvo.
Ao contrário das fases anteriores, esta é totalmente dependente da máquina. O gerador deve respeitar a **ABI (Application Binary Interface)**, que define:
*   Conjunto de instruções.
*   Uso de registradores.
*   Convenções de chamada de função.
*   Layout de memória.

### 💡 Analogia
Imagine que o compilador é uma equipe de construção.
*   **Front-end:** É o arquiteto que desenha a planta (código fonte -> IR).
*   **Otimizador:** É o engenheiro que revisa a planta para gastar menos material (IR -> IR Otimizada).
*   **Gerador de Código:** É o mestre de obras que grita ordens específicas para os pedreiros: "Pegue o tijolo X, coloque na posição Y". Ele precisa falar a língua exata dos pedreiros (Assembly MIPS) e conhecer as regras do canteiro de obras (ABI).

---

## 2. A Arquitetura MIPS R2000/R3000

### 📘 Explicação Técnica
O MIPS é um processador **RISC** (Reduced Instruction Set Computer).
*   **Registradores:** Possui 32 registradores de 32 bits.
*   **Load/Store:** Operações aritméticas ocorrem *apenas* entre registradores. Para mexer na memória, usa-se explicitamente `lw` (load word) e `sw` (store word).

**Principais Registradores:**
*   `$zero`: Sempre contém o valor 0.
*   `$v0 - $v1`: Retorno de funções.
*   `$a0 - $a3`: Argumentos de funções.
*   `$t0 - $t9`: Temporários (o chamador deve salvar se quiser preservar).
*   `$s0 - $s7`: Salvos (o chamado deve salvar se usar).
*   `$sp`: Stack Pointer (aponta para o topo da pilha).
*   `$fp`: Frame Pointer (aponta para a base do registro de ativação atual).
*   `$ra`: Return Address (endereço para voltar após uma função).

### 💡 Analogia
Os registradores são o **cinto de utilidades** do operário.
*   A memória RAM é o **depósito** (grande, mas longe).
*   Para somar dois números, você não pode somar o que está no depósito. Você tem que ir lá, buscar, colocar no cinto (`lw`), somar usando as ferramentas do cinto (`add`), e depois levar o resultado de volta pro depósito (`sw`).
*   O `$zero` é como um nível de bolha que sempre marca o zero absoluto.
*   O `$ra` é um post-it que você cola na testa dizendo: "Quando terminar isso, volte para a tarefa X".

---

## 3. Layout de Memória

### 📘 Explicação Técnica
O espaço de endereçamento é dividido em segmentos:
1.  **Text Segment:** Onde fica o código (instruções) do programa. Tamanho fixo.
2.  **Static Data:** Variáveis globais e constantes (strings). Tamanho fixo.
3.  **Heap:** Memória dinâmica (`malloc`, `new`). Cresce de baixo para cima.
4.  **Stack:** Memória local de funções. Cresce de cima para baixo.

Existe um espaço vazio entre o Heap e o Stack para permitir que ambos cresçam.

### 💡 Analogia
*   **Text:** O manual de instruções plastificado na parede. Ninguém pode rabiscar.
*   **Static Data:** O quadro de avisos da empresa. As informações lá são fixas e visíveis a todos.
*   **Heap:** O chão de fábrica. Você monta estruturas complexas conforme a demanda.
*   **Stack:** Uma pilha de pratos sujos. Cada vez que uma função começa (almoço), ela coloca um prato novo na pilha. Quando termina, o prato é retirado e lavado.

---

## 4. Convenções de Chamada (Calling Conventions)

### 📘 Explicação Técnica
Define o protocolo de "quem salva o quê" e como o controle é passado.
Cada função ativa possui um **Stack Frame** (Registro de Ativação) delimitado por `$fp` (base) e `$sp` (topo).

**Passo a Passo de uma Chamada:**
1.  **Caller (Quem chama):**
    *   Empilha argumentos.
    *   Salva registradores temporários (`$t`) se precisar deles depois.
    *   Executa `jal` (Jump and Link), que salva o endereço atual em `$ra` e pula.
2.  **Callee (Quem é chamado):**
    *   Salva o `$fp` antigo e o `$ra` na pilha.
    *   Atualiza `$fp` para o novo frame.
    *   Aloca espaço para variáveis locais (move `$sp` para baixo).
    *   Executa a tarefa.
    *   Coloca resultado em `$v0`.
    *   Restaura `$fp` e `$ra`.
    *   Retorna com `jr $ra`.

### 💡 Analogia
É como uma **Corrida de Revezamento**:
*   Antes de passar o bastão, o corredor atual (Caller) garante que seus sapatos estão amarrados (salva temps).
*   Ele passa o bastão (argumentos) e grita "VAI!" (`jal`).
*   O novo corredor (Callee) anota onde recebeu o bastão (`$ra`) para saber onde devolver depois. Ele prepara seu espaço na pista (Stack Frame).
*   Quando termina, ele devolve o bastão (resultado em `$v0`) e volta para o ponto de troca (`jr $ra`).

---

## 5. Alocação de Registradores e "Spilling"

### 📘 Explicação Técnica
Registradores são recursos escassos (apenas 32). O gerador de código tenta manter as variáveis mais usadas nos registradores ("slaved").
Quando todos os registradores estão cheios e precisamos carregar uma nova variável, ocorre o **Spilling**:
1.  Escolhe-se um registrador ocupado.
2.  Salva-se seu valor atual na memória (Stack ou Data Segment).
3.  Usa-se o registrador agora livre para a nova tarefa.

### 💡 Analogia
Você tem apenas **duas mãos** (registradores), mas precisa segurar **cinco laranjas** (variáveis).
Você segura duas. Para pegar a terceira, você precisa colocar uma das que está na mão em cima da mesa (memória). Isso é o "spill". Se precisar dela de novo, terá que soltar outra laranja e pegar aquela da mesa. É um troca-troca constante se você tiver poucas mãos para muitas laranjas.

---

## 6. Tradução de Controle de Fluxo

### 📘 Explicação Técnica
Estruturas de alto nível como `IF` e `WHILE` são traduzidas usando **Labels** (rótulos) e **Jumps** (saltos condicionados).

*   **IF (cond) THEN A ELSE B:**
    1.  Calcula `cond`.
    2.  `BranchIfZero` (se falso) para Label_ELSE.
    3.  Código A.
    4.  `Jump` para Label_FIM.
    5.  Label_ELSE: Código B.
    6.  Label_FIM: ...

*   **WHILE (cond) DO A:**
    1.  Label_INICIO:
    2.  Calcula `cond`.
    3.  `BranchIfZero` para Label_FIM.
    4.  Código A.
    5.  `Jump` para Label_INICIO.
    6.  Label_FIM: ...

### 💡 Analogia
Imagine trilhos de trem:
*   O código normal é um trilho reto.
*   O `IF` é uma chave de desvio. Se a bandeira for verde (condição verdadeira), o trem segue reto. Se for vermelha, a chave muda e o trem pega o desvio para a direita.
*   O `WHILE` é um trilho em círculo (loop). O trem fica rodando ali até que alguém mude a chave para ele sair.

---
*Resumo gerado a partir do Handout 19 de CS143 e slides de apoio.*
