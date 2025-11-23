# Resumo: Arquiteturas de Processadores

Este documento resume os conceitos fundamentais sobre Arquiteturas de Processadores abordados no Handout 18 de CS143 (Summer 2008).

---

## 1. Vocabulário de Arquitetura

### 📘 Explicação Técnica
*   **Registrador (Register):** Local de armazenamento ultrarrápido dentro da CPU para dados temporários.
*   **Memória:** Um array de bytes acessíveis aleatoriamente, cada um com um endereço único.
*   **Conjunto de Instruções (Instruction Set):** O conjunto de comandos que o hardware entende diretamente (ex: `ADD`, `STORE`).
*   **CISC (Complex Instruction Set Computer):** Processadores com muitas instruções complexas e especializadas. Fazem muito trabalho em um único ciclo de clock, mas o clock tende a ser mais lento. (Ex: Intel x86 antigo).
*   **RISC (Reduced Instruction Set Computer):** Processadores com instruções simples e genéricas. Requerem mais instruções para fazer a mesma tarefa, mas operam em frequências (clocks) muito mais altas. (Ex: ARM, MIPS).

### 💡 Analogia
*   **CISC:** É um **Canivete Suíço** gigante ou um robô de cozinha "faz-tudo". Tem uma ferramenta específica para cada coisa (abrir vinho, cortar unha, serrar madeira). É versátil, mas pesado e complexo.
*   **RISC:** É um conjunto de **Facas de Chef** profissionais. São ferramentas simples, mas extremamente afiadas e leves. Você precisa fazer mais movimentos para cortar os legumes (já que não tem um botão "cortar legumes"), mas você consegue se mover tão rápido que acaba terminando antes do robô.

---

## 2. Hierarquia de Memória

### 📘 Explicação Técnica
A memória ideal seria infinitamente grande e infinitamente rápida. Como isso é impossível (memória rápida é cara), usamos uma hierarquia.

1.  **Registradores:** No topo. Capacidade minúscula (alguns bytes), velocidade instantânea (nanossegundos).
2.  **Cache L1:** No chip do processador. Pequena (KB), muito rápida.
3.  **Cache L2:** Perto do processador. Média (MB), rápida.
4.  **Memória Principal (RAM):** Grande (GB), velocidade moderada.
5.  **Disco Rígido (HD/SSD):** Na base. Enorme (TB), mas muito lento comparado aos outros.

### 💡 Analogia
Imagine que você está estudando na biblioteca:
1.  **Registradores:** São as informações que você está segurando na sua **cabeça** agora. Acesso imediato.
2.  **Cache:** É a sua **mesa**. Você tem alguns livros abertos ali. É rápido pegar, mas cabe pouca coisa.
3.  **RAM:** São as **estantes da biblioteca**. Tem muita coisa, mas você precisa levantar e andar para pegar.
4.  **Disco Rígido:** É o **arquivo morto no porão** de outro prédio. Cabe tudo o que a humanidade já produziu, mas demora uma eternidade para ir lá buscar.

---

## 3. Tipos de Arquitetura de Processador

### 📘 Explicação Técnica
Define como a CPU organiza memória e controle.
*   **Máquina de Acumulador:** Possui apenas um registrador especial (o acumulador). Todas as operações envolvem esse registrador e um endereço de memória. (Ex: Calculadoras antigas).
*   **Máquina de Registradores Gerais:** Possui um banco de registradores (ex: R1, R2, R3...). As operações ocorrem entre registradores. É o padrão moderno (x86, ARM).
*   **Máquina de Pilha (Stack Machine):** Não usa registradores para operações, mas sim uma pilha. As instruções operam nos valores do topo da pilha (`push`, `pop`, `add`). (Ex: JVM - Java Virtual Machine).

### 💡 Analogia
Vamos somar `A + B`:
*   **Acumulador:** "Pegue A na mão. Agora some B ao que está na sua mão." (Sempre usa a "mão" como base).
*   **Registradores Gerais:** "Pegue A com a mão esquerda. Pegue B com a mão direita. Junte as duas." (Usa vários "lugares" temporários).
*   **Pilha:** "Coloque A na mesa. Coloque B em cima de A. O operador 'soma' pega os dois do topo da pilha, soma e coloca o resultado no topo."

---

## 4. O Processo de Tradução (Assembler, Linker, Loader)

### 📘 Explicação Técnica
O código Assembly ainda não é binário puro; ele usa mnemônicos (`LOAD`, `ADD`) e *labels* (nomes para endereços de memória).

1.  **Assembler (Montador):**
    *   *Passo 1:* Percorre o código para descobrir onde cada *label* (ex: `LOOP:`) está na memória e cria uma Tabela de Símbolos.
    *   *Passo 2:* Traduz as instruções para binário (Machine Code), substituindo os nomes pelos endereços calculados. Gera um **Object File**.
2.  **Linker (Ligador):** Pega vários Object Files e bibliotecas externas e os junta em um único executável. Resolve referências cruzadas (quando um arquivo chama uma função de outro).
3.  **Loader (Carregador):** Parte do Sistema Operacional. Lê o executável do disco, copia para a memória RAM, configura a pilha e inicia a execução.

### 💡 Analogia
*   **Assembler:** É um tradutor que pega um rascunho cheio de apelidos ("Casa do João") e troca pelos endereços reais ("Rua X, 123").
*   **Linker:** É um editor de livros. Ele pega os capítulos escritos por autores diferentes (arquivos diferentes), junta tudo, adiciona o glossário (bibliotecas) e garante que quando a página 10 diz "veja página 50", a página 50 realmente exista no livro final.
*   **Loader:** É o contrarregra que pega o roteiro final (executável), monta o cenário no palco (memória) e grita "AÇÃO!" para os atores começarem.

---
*Resumo gerado a partir do Handout 18 de CS143.*
