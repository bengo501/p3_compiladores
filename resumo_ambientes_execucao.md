# Resumo: Ambientes de Execução (Runtime Environments)

Este documento resume os conceitos fundamentais sobre Ambientes de Execução abordados no Handout 15 de CS143 (Summer 2008).

---

## 1. Representação de Dados

### 📘 Explicação Técnica
Antes de gerar código, é preciso entender como os dados são organizados na memória.
*   **Variáveis Simples:** Inteiros, chars e booleanos usam representação binária (complemento de dois para negativos). Floats seguem o padrão IEEE.
*   **Ponteiros:** São essencialmente inteiros sem sinal que armazenam endereços de memória (geralmente 4 bytes em arquiteturas de 32 bits).
*   **Arrays:**
    *   *Unidimensionais:* Blocos contíguos de memória. Endereço = `base + tamanho_elemento * indice`.
    *   *Multidimensionais:* Podem ser um bloco contíguo (Row-Major ou Column-Major) ou um "Array de Arrays" (usado em Decaf e Java), onde o array externo contém ponteiros para as linhas.
*   **Structs e Objetos:** Campos alocados sequencialmente. Objetos podem ter um ponteiro extra (`vptr`) para uma tabela virtual (`vtable`) para lidar com despacho dinâmico de métodos.

### 💡 Analogia
*   **Array Contíguo:** É como uma cartela de ovos. Os ovos (dados) estão fixos em posições calculáveis matematicamente (linha x coluna).
*   **Array de Arrays:** É como uma lista de endereços de casas. A primeira lista não tem as casas (dados), mas sim o endereço onde cada casa fica. Para achar o quarto da casa 2, você primeiro vai ao endereço da casa 2, entra nela, e então procura o quarto.
*   **Struct:** É um formulário preenchido. Tem campos de tamanhos diferentes (Nome, Idade, Foto) colados um após o outro na folha.

---

## 2. Classes de Armazenamento e Layout de Memória

### 📘 Explicação Técnica
A memória de um programa é dividida em segmentos:
1.  **Code:** Instruções do programa.
2.  **Global/Static:** Variáveis que existem por toda a vida do programa.
3.  **Heap:** Memória alocada dinamicamente (`malloc`, `new`).
4.  **Stack:** Memória para variáveis locais e chamadas de função.

*   **Global/Static:** Endereço fixo decidido na compilação.
*   **Local (Stack):** Criadas ao entrar na função, destruídas ao sair.
*   **Dinâmica (Heap):** Criadas explicitamente, sobrevivem até serem liberadas ou coletadas pelo Garbage Collector.

### 💡 Analogia
Imagine um escritório:
*   **Global:** O bebedouro e a cafeteira. Estão lá sempre, para todos usarem, no mesmo lugar fixo.
*   **Stack (Pilha):** A mesa de trabalho. Quando você começa uma tarefa (função), coloca os papéis na mesa. Se é interrompido por outra tarefa urgente, coloca os novos papéis *em cima* dos antigos. Quando termina a urgente, tira os papéis dela e volta para os de baixo.
*   **Heap:** O almoxarifado/depósito. Se você precisa de uma caixa grande para guardar algo por tempo indeterminado, você pede ao almoxarife. Ela fica lá até você mandar jogar fora.

---

## 3. A Pilha de Execução (Runtime Stack)

### 📘 Explicação Técnica
Cada chamada de função ativa cria um **Stack Frame** (ou Registro de Ativação) contendo:
1.  **Frame Pointer:** Aponta para o frame anterior (para poder voltar).
2.  **Static Link:** Para linguagens com funções aninhadas (acesso ao escopo pai).
3.  **Return Address:** Onde o código deve continuar após a função terminar.
4.  **Parâmetros e Locais:** Os dados da função.

**Fluxo de Chamada:**
O chamador empilha argumentos e endereço de retorno -> Pula para a função -> Função salva registradores, cria novo frame, executa -> Função restaura tudo e pula de volta.

### 💡 Analogia
Pense em um navegador de internet:
*   Cada vez que você clica em um link (chama uma função), você carrega uma nova página.
*   O botão "Voltar" precisa saber exatamente para onde retornar (Return Address).
*   O navegador mantém um histórico (Stack) de onde você veio. A página atual é o "Topo da Pilha".

---

## 4. Passagem de Parâmetros

### 📘 Explicação Técnica
*   **Pass by Value (C, Decaf):** O valor é copiado. Alterar o parâmetro dentro da função não afeta a variável original.
*   **Pass by Reference:** Passa-se um endereço/ponteiro. A função pode alterar a variável original.
*   **Pass by Value-Result:** Copia o valor na entrada, e copia o resultado de volta para a original na saída.
*   **Pass by Name:** (Raro, usado em Algol) Substituição textual, como macros.

### 💡 Analogia
Você tem um documento importante (a variável) e alguém precisa trabalhar nele.
*   **By Value:** Você tira uma xerox e entrega a cópia. Se a pessoa rabiscar a cópia, seu original continua intacto.
*   **By Reference:** Você diz "O documento está na gaveta 3" (dá o endereço). A pessoa vai lá e rabisca o original.

---

## 5. Gerenciamento de Memória

### 📘 Explicação Técnica
O programa pede memória ao SO (geralmente em páginas de 4-8KB) e gerencia a subdivisão.
*   **Manual (C/C++):** `malloc` e `free`. Erros comuns: vazamento de memória (memory leaks) e ponteiros pendentes (dangling pointers).
*   **Automático (Garbage Collection - Java, ML):** O runtime detecta memória não usada e recicla.
    *   *Reference Counting:* Conta quantos ponteiros apontam para o objeto. Se zero, deleta. Problema: ciclos.
    *   *Mark and Sweep:* Percorre a memória a partir das raízes marcando o que é acessível. Depois varre e deleta o que não foi marcado.

### 💡 Analogia
*   **Manual:** Você faz uma festa (programa). Cada convidado (variável) que chega pega um prato. Quando vão embora, você exige que eles lavem e guardem o prato. Se alguém esquecer, o prato fica sujo na mesa para sempre (Leak).
*   **Garbage Collection (Garçom Robô):**
    *   *Mark and Sweep:* De tempos em tempos, o robô passa pelo salão. Ele coloca um adesivo em quem está segurando um prato. Depois, ele olha: "Tem algum prato sem adesivo? Se sim, ninguém está usando, vou levar para lavar".

---
*Resumo gerado a partir do Handout 15 de CS143.*
