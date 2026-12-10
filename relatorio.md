# Atividade Prática — Computabilidade e Complexidade de Algoritmos

**Aluno(a):** Fernanda Barbosa  
**Opção escolhida:** 3 — Simulador de Autômato Finito Determinístico (AFD)  
**Linguagem:** Python

## 1. Objetivo e definição formal

O programa reconhece a linguagem **L = { w ∈ {a,b}* | w possui quantidade par de símbolos `a` e termina com `b` }**. Foi construído um AFD **M = (Q, Σ, δ, q0, F)**, em que:

- **Q** = {q0, q1, q2, q3};
- **Σ** = {a, b};
- **q0** = estado inicial;
- **F** = {q1}, conjunto dos estados de aceitação.

Os estados guardam duas informações: se a quantidade de `a` lida é par ou ímpar e se o último símbolo lido é `b`. Assim, q0 representa quantidade par sem terminar em `b`; q1, quantidade par terminando em `b`; q2, quantidade ímpar sem terminar em `b`; e q3, quantidade ímpar terminando em `b`. Somente q1 é final, pois atende simultaneamente às duas condições da linguagem.

## 2. Tabela de transição

| Estado atual | Lê `a` | Lê `b` |
|---|---|---|
| → q0 | q2 | q1 |
| * q1 | q2 | q1 |
| q2 | q0 | q3 |
| q3 | q0 | q3 |

A seta (→) indica o estado inicial e o asterisco (*) indica o estado de aceitação.

## 3. Como executar

É necessário ter Python 3 instalado. No terminal ou no Google Colab, entre na pasta do arquivo e execute:

```bash
python afd.py
```

Digite uma cadeia formada por `a` e `b` e pressione ENTER. Para testar a cadeia vazia (ε), basta pressionar ENTER sem digitar símbolos. O programa apresenta cada transição, o caminho percorrido e o resultado final. Símbolos fora do alfabeto `{a, b}` são rejeitados.

## 4. Testes realizados

| Cadeia | Resultado esperado | Resultado obtido |
|---|---|---|
| ε (vazia) | Rejeitada | Rejeitada |
| b | Aceita | Aceita |
| aab | Aceita | Aceita |
| ab | Rejeitada | Rejeitada |
| aa | Rejeitada | Rejeitada |
| baab | Aceita | Aceita |

As seis execuções foram realizadas com o programa. As evidências estão na pasta `evidencias`, dentro deste pacote: `teste_1.png` a `teste_6.png`.

## 5. Conclusão

O AFD decide se uma cadeia pertence à linguagem acompanhando apenas o estado atual e o próximo símbolo. A cada `a`, a paridade da quantidade de letras `a` é alternada; a cada `b`, a paridade é mantida e o estado passa a registrar que a cadeia termina em `b`. Ao final da leitura, a cadeia é aceita somente se o estado for q1. Como cada símbolo é lido uma única vez e cada transição exige trabalho constante, o tempo de execução é **Θ(n)**, em que n é o tamanho da cadeia. Para a cadeia vazia, n = 0 e o estado inicial q0 não é de aceitação.
