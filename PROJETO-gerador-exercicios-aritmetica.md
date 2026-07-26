# Gerador de exercícios de aritmética com restrições matemáticas

**Documentação completa do projeto**
Data: 26 de julho de 2026

---

## Sumário

1. [O que é este projeto](#1-o-que-é-este-projeto)
2. [A pergunta que originou tudo](#2-a-pergunta-que-originou-tudo)
3. [Os requisitos matemáticos, em detalhe](#3-os-requisitos-matemáticos-em-detalhe)
4. [Arquitetura da skill](#4-arquitetura-da-skill)
5. [A biblioteca `aritmetica.py`](#5-a-biblioteca-aritmeticapy)
6. [Como a skill foi desenvolvida e testada](#6-como-a-skill-foi-desenvolvida-e-testada)
7. [Resultados da avaliação](#7-resultados-da-avaliação)
8. [Defeitos encontrados e correções aplicadas](#8-defeitos-encontrados-e-correções-aplicadas)
9. [Como usar](#9-como-usar)
10. [Limitações e próximos passos](#10-limitações-e-próximos-passos)
11. [Apêndice A — Código-fonte completo da skill](#apêndice-a--código-fonte-completo-da-skill)
12. [Apêndice B — Programas produzidos nos testes](#apêndice-b--programas-produzidos-nos-testes)
13. [Apêndice C — Dados brutos da avaliação](#apêndice-c--dados-brutos-da-avaliação)

---

## 1. O que é este projeto

Este projeto nasceu de uma pergunta conceitual — *quais requisitos matemáticos são
necessários para gerar exercícios de aritmética que não sejam puro sorteio?* — e
terminou como uma **skill** empacotada: um conjunto de instruções e código que o
Claude carrega automaticamente sempre que alguém pede um gerador de exercícios de
matemática.

O que foi produzido:

| Artefato | Descrição |
|---|---|
| `gerador-exercicios-aritmetica.skill` | Pacote instalável (26 KB) com tudo abaixo |
| `SKILL.md` | 186 linhas — o núcleo conceitual e o fluxo de trabalho |
| `references/restricoes-matematicas.md` | 334 linhas — catálogo de restrições por operação |
| `references/php.md` | 191 linhas — equivalentes e armadilhas em PHP |
| `scripts/aritmetica.py` | 1.054 linhas — biblioteca pronta, sem dependências, com autoteste |
| `evals/evals.json` | 3 casos de teste realistas |
| Avaliação | 6 execuções (3 com skill, 3 sem) + 6 graders adversariais |

A skill foi medida: **95% de aprovação nas verificações com a skill contra 76% sem
ela**, ao custo de aproximadamente o dobro de tokens e tempo. Os detalhes estão na
seção 7.

### O princípio central

`random.randint(1, 100)` para os dois operandos produz uma lista inútil: metade das
subtrações dá negativo, quase nenhuma divisão é exata, aparecem `n + 0` e `n × 1`, a
mesma conta se repete, e não há como dizer se a lista está mais fácil ou mais difícil
que a da semana passada.

O erro não é usar sorteio — é **sortear os operandos**. Um gerador correto sorteia
*dentro de um conjunto já restrito*, ou sorteia o *resultado e a estrutura* e deriva
os operandos a partir deles.

---

## 2. A pergunta que originou tudo

> "Quais requisitos matemáticos seriam necessários para escrever exercícios de
> aritmética para alunos estudarem, para não usar somente números aleatórios? No
> contexto de programação, com PHP ou Python."

A pergunta é mais profunda do que parece. Ela pressupõe corretamente que existe algo
*entre* "número aleatório" e "exercício escrito à mão por um professor" — e esse algo
é um conjunto de propriedades matemáticas que podem ser formalizadas e verificadas
por código.

A resposta se organiza em três camadas, e a maior parte do valor está na segunda:

1. **Validade** — o que impede o exercício de estar *errado*.
2. **Dificuldade** — o que traduz o vocabulário do professor ("com vai-um",
   "pedindo emprestado", "com o mesmo denominador") em predicados matemáticos exatos.
3. **Distribuição** — o que faz a *lista* funcionar, não apenas cada item isolado.

---

## 3. Os requisitos matemáticos, em detalhe

### 3.1 Base matemática que efetivamente aparece no código

- **Sistema posicional de base 10.** O dígito na posição `k` é `(n // 10^k) % 10`.
  Todo fenômeno de "vai-um" e "empréstimo" se expressa com aritmética modular.
- **Divisão euclidiana.** `a = q·d + r` com `0 ≤ r < d`. É o teorema que garante que
  se pode *construir* uma divisão em vez de sortear e torcer.
- **Divisibilidade, mdc e mmc.** Algoritmo de Euclides. Necessário para frações,
  simplificação, denominadores e divisões exatas.
- **Fatoração em primos.** Escolher denominadores bem-comportados (produtos de 2, 3
  e 5) e evitar mmc explosivo.
- **Aritmética racional exata.** Fração como par `(num, den)` em forma canônica —
  `den > 0`, `mdc(num, den) = 1`. Nunca ponto flutuante.
- **Contagem e combinatória.** Saber o tamanho do espaço viável *antes* de amostrar
  responde "quantos itens distintos essa restrição permite?".
- **Teoria de amostragem.** Diferença entre amostrar com e sem reposição, amostragem
  estratificada, e por que rejeição precisa de limite de tentativas.
- **Árvore de expressão.** Precedência e associatividade como estrutura de dados, não
  como manipulação de string.

### 3.2 Camada 1 — Validade

Invariantes que, se violadas, produzem um exercício **errado**, não apenas ruim.

| Operação | Invariante |
|---|---|
| Subtração em ℕ | `a ≥ b` (antes de números negativos entrarem no currículo) |
| Divisão exata | `d ≠ 0` e `d \| a` — construa `a = q · d` |
| Divisão com resto | `a = q·d + r`, `0 ≤ r < d` — construa a partir de `q, d, r` |
| Fração | denominador ≠ 0; forma canônica dividida pelo mdc |
| Raiz quadrada exata | radicando quadrado perfeito |
| Expressão composta | **cada nó intermediário** obedece às regras acima |

A última linha é a mais esquecida. `20 − 3 × 8` tem todos os operandos positivos e
resultado −4. A validação precisa percorrer a árvore inteira, nó a nó, não apenas
conferir o resultado final.

### 3.3 Camada 2 — Dificuldade

Aqui está a resposta concreta para "como não usar só números aleatórios". Cada
dificuldade que o professor nomeia tem uma definição matemática exata.

#### Vai-um (transporte) na adição

Existe transporte na posição `k` quando

```
(a mod 10^k) + (b mod 10^k) ≥ 10^k
```

Contar quantos `k` satisfazem essa condição transforma um sim/não em uma **métrica
contínua**. Exemplos: `27 + 15` tem 1 vai-um; `199 + 1` tem 2 (cascata); `23 + 45`
tem 0.

#### Empréstimo na subtração

```
(a mod 10^k) < (b mod 10^k)
```

`52 − 27` tem 1 empréstimo. `500 − 237` tem 2, em posições consecutivas — o que
caracteriza o **empréstimo em cascata**, um salto de dificuldade reconhecido em sala
e que merece eixo próprio.

#### Multiplicação

Os eixos são: número de dígitos do multiplicador (que determina quantos produtos
parciais o aluno escreve), transporte dentro dos produtos parciais, fator redondo
(reduz a deslocar casas), fator com atalho mental (`2`, `5`, `10`, `11`, `25`,
`100`), zero interno no multiplicador (`205 × 34`, erro clássico de alinhamento) e a
magnitude do produto.

#### Divisão

Resto zero ou não; número de passos do algoritmo (≈ dígitos do quociente); **zero no
quociente** (`824 ÷ 4 = 206`, erro muito comum); divisor maior que o primeiro dígito
do dividendo (exige "baixar" um dígito logo no início); divisor de dois ou mais
dígitos (exige estimativa).

#### Frações

A dificuldade de somar frações está na **relação entre os denominadores**, não no
tamanho deles:

| Nível | Relação | Exemplo |
|---|---|---|
| 0 | iguais | `3/8 + 1/8` |
| 1 | um é múltiplo do outro | `1/3 + 1/12` |
| 2 | mdc > 1, nenhum divide o outro | `1/6 + 1/8` (mmc 24) |
| 3 | coprimos — mmc é o produto | `1/5 + 1/7` (mmc 35) |

`5` e `7` é mais difícil que `6` e `12`, apesar dos números menores. Eixos
adicionais: o resultado exige simplificação (`mdc(num_bruto, den_bruto) > 1`), o
resultado é fração imprópria, e o teto do mmc (acima de ~60 o exercício vira conta de
multiplicação, não de fração).

#### Decimais

Mesma quantidade de casas ou não (o alinhamento é a fonte número 1 de erro); parte
inteira ausente (`0,45`); vai-um atravessando a vírgula; zeros à direita no
resultado. Na multiplicação, as casas do produto são a soma das casas dos fatores —
sem controle disso o resultado explode.

#### Porcentagem

A restrição central é `p · base mod 100 = 0`, senão "17% de 43" entra numa lista de
6º ano. E há quatro variantes que **não são o mesmo exercício**: direta (quanto é
`p%` de `B`), inversa (`X` é `p%` de quê), achar a taxa (`X` é quantos por cento de
`B`), e aumento/desconto.

#### Expressões numéricas — a condição discriminante

Este é o critério mais interessante do projeto. Um item só ensina precedência se

```
avaliar_com_precedência(e) ≠ avaliar_da_esquerda_para_a_direita(e)
```

Em `2 + 3 × 4` os valores são 14 e 20 — o item discrimina quem sabe a regra de quem
não sabe. Em `2 + 3 × 1` ambos dão 5, e o item não mede nada. O mesmo vale para
parênteses: se removê-los não muda o resultado, eles não estão ensinando. O teste
encontrou um caso real disso no gerador escrito **sem** a skill:
`(92 − 63) × 33 ÷ 3 ÷ 11 = 29` e, sem os parênteses,
`92 − 63 × 33 ÷ 3 ÷ 11 = 29` também.

#### A métrica de dificuldade

Somando pesos dos predicados ativos, obtém-se uma nota comparável entre itens:

```
nota = 1.0 · (dígitos_do_maior_operando − 1)
     + 1.5 · nº_de_vai_uns
     + 2.0 · nº_de_empréstimos
     + 2.5 · (1 se houver empréstimo em cascata)
     + 2.0 · (dígitos_do_multiplicador − 1)
     + 1.5 · (1 se o resto for ≠ 0)
     + 2.0 · (1 se houver zero no quociente)
     + 1.0 · nível_de_relação_entre_denominadores
     + 1.5 · (1 se o resultado exigir simplificação)
     + 1.0 · (nº_de_operações_da_expressão − 2)
     − 1.5 · (1 se algum operando for redondo)
```

Os pesos são ponto de partida, não verdade. O valor da métrica está em três usos:
**ordenar** a lista em progressão crescente, **comparar** duas listas ("a prova B
ficou 20% mais difícil que a A") e gerar **versões isomorfas** — mesmo vetor de
notas, números diferentes, uma por aluno. É o que permite dar provas diferentes sem
discussão sobre justiça.

### 3.4 Camada 3 — Distribuição

Um item pode ser perfeito e a lista, péssima.

#### Cobertura

A tabuada de 2 a 9 tem 36 fatos distintos (64 se `3×7` e `7×3` contarem como itens
diferentes). Sorteando 30 itens **com reposição** de 36 fatos, espera-se apenas
**20,5 fatos distintos** — ou seja, cerca de 9 repetições numa folha de 30, e 15
fatos que nunca aparecem. A solução é enumerar o conjunto e amostrar **sem
reposição**.

#### Estratificação

Fixe quantos itens de cada faixa e sorteie *dentro* de cada estrato. Sorteio uniforme
sobre um intervalo grande superrepresenta números grandes, que raramente são o alvo
da aula.

#### Anti-trivialidade

Exclua elementos neutros e absorventes — `n+0`, `n−0`, `n−n`, `n×1`, `n×0`, `n÷1`,
`n÷n` — e operandos iguais, salvo quando forem o objetivo explícito. O gerador
escrito sem a skill produziu 141 itens triviais em 3.600 (`1 × 9`, `5 ÷ 5`,
`20 − 20`).

#### Anti-repetição

Cada item recebe uma **chave canônica** guardada num conjunto. Duas sutilezas que só
aparecem com o gerador rodando:

- Para `+` e `×`, ordene o par: `3+8` e `8+3` são o mesmo fato. Se quiser as duas
  ordens de propósito (para treinar comutatividade), tudo bem — mas isso precisa
  estar dito na resposta, senão parece bug.
- Calcule a chave sobre **o texto que será impresso**, não sobre a estrutura interna.
  Árvores de expressão diferentes podem renderizar o mesmo texto e escapar da
  deduplicação.

#### Progressão e intercalação

Ordene por nota de dificuldade quando o conteúdo é novo (prática em bloco);
intercale tipos de item nas listas de revisão, porque intercalar melhora a retenção
mesmo piorando o desempenho durante o treino.

#### Semente explícita

Um PRNG com `seed` fixa torna a lista reproduzível: dá para reimprimir, conferir o
gabarito meses depois e gerar a versão A/B por aluno com `seed = hash(matrícula)`.
Um gerador sem semente é irrecuperável depois de fechada a janela.

Em PHP há uma armadilha específica: **`random_int()` não aceita semente** (é
criptográfico por definição). O caminho correto no PHP 8.2+ é
`new Random\Randomizer(new Random\Engine\Mt19937($seed))`.

### 3.5 Estratégias de geração

Em ordem de preferência:

**1. Enumerar e amostrar.** Construa todos os itens do espaço-alvo, filtre pelos
predicados, sorteie sem reposição. Viável até ~10⁵ itens, o que cobre quase toda a
aritmética escolar. Dá uniformidade, cobertura e não-repetição de graça, e permite
avisar "só existem 12 itens com essas restrições, você pediu 20".

**2. Construção direta (de trás para frente).** Escolha o resultado e a estrutura e
derive os operandos:

- divisão exata → sorteie `q` e `d`, faça `a = q·d`;
- adição sem vai-um → sorteie os dígitos posição a posição com soma menor que 10;
- subtração → sorteie `b` e a diferença `r`, faça `a = b + r`;
- fração já simplificada → sorteie numerador e denominador coprimos.

Custo constante, sem rejeição.

**3. Rejeição (sortear e testar).** Simples de escrever, mas só use quando a taxa de
aceitação for razoável. Sempre com limite de tentativas e erro explícito ao estourar
— um gerador por rejeição com restrições impossíveis trava em silêncio ou devolve
lista curta sem avisar, e isso aparece só na hora de imprimir a prova.

> **Por que rejeição é péssima para divisão:** sortear `a` e `d` e testar
> `a mod d = 0` tem taxa de aceitação da ordem de `1/d`. Com `d = 9`, 89% dos
> sorteios são jogados fora.

### 3.6 Verificação

- **Nunca use ponto flutuante** para conferir resultado. `0.1 + 0.2 ≠ 0.3`, e o
  gabarito sai com `0.30000000000000004`. Em Python: `fractions.Fraction` e
  `decimal.Decimal`. Em PHP: inteiros escalados ou `bcmath`.
- **Verifique a invariante no ato da geração**, com `assert` ou exceção.
- **Rode um teste de propriedade** antes de entregar: gere alguns milhares de itens e
  confirme que 100% satisfazem os predicados. Um gerador que erra em 1 de 200 itens
  passa despercebido no olho e não passa aqui.
- **Verifique sobre a saída, não sobre o estado interno.** Releia o texto impresso
  com um avaliador independente. O que o aluno resolve é o que está na folha.

### 3.7 Distratores por modelo de erro

Alternativas erradas sorteadas ao acaso são descartadas de imediato pelo aluno e não
diagnosticam nada. Cada distrator deve vir de um erro real:

| Erro modelado | Como gerar |
|---|---|
| Esqueceu o vai-um | resposta correta − 10^k |
| Subtraiu o menor dígito do maior em cada posição | recompor dígito a dígito |
| Somou numeradores e denominadores | `(n1+n2)/(d1+d2)` |
| Errou a vírgula | resposta × 10 ou ÷ 10 |
| Ignorou a precedência | avaliar da esquerda para a direita |
| Trocou dividendo e divisor | `d ÷ a` |

Descarte distratores iguais à resposta correta, iguais entre si, ou impossíveis no
domínio (negativo numa lista de naturais) — senão a alternativa se entrega sozinha.

---

## 4. Arquitetura da skill

```
gerador-exercicios-aritmetica/
├── SKILL.md                              (186 linhas)
│   ├── frontmatter YAML: name + description (mecanismo de acionamento)
│   └── corpo: problema central, fluxo de trabalho, três camadas,
│              estratégias, verificação, distratores
├── references/
│   ├── restricoes-matematicas.md         (334 linhas)
│   │   └── catálogo por operação + métrica + progressão por ano escolar
│   └── php.md                            (191 linhas)
│       └── intdiv, mod matemático, Randomizer, frações sem tipo racional,
│           bcmath, set com chaves de array, round divergente do Python
├── scripts/
│   └── aritmetica.py                     (1.054 linhas)
│       └── biblioteca sem dependências + autoteste de propriedade
└── evals/
    └── evals.json                        (3 casos de teste)
```

### Divulgação progressiva

A skill usa o carregamento em três níveis:

1. **Metadados** (nome + descrição) — sempre no contexto, ~120 palavras.
2. **Corpo do SKILL.md** — entra no contexto quando a skill é acionada.
3. **Referências e scripts** — lidos sob demanda; o script pode ser *executado* sem
   ser lido.

Isso importa porque o catálogo de restrições tem 334 linhas e a biblioteca tem mais
de mil. Carregar tudo de uma vez desperdiçaria contexto em tarefas que só precisam de
uma operação.

### O mecanismo de acionamento

A `description` no frontmatter é o que decide se a skill é consultada. Ela foi
escrita de forma deliberadamente "empurrada", cobrindo três famílias de gatilho:

- pedidos diretos ("gerador de exercícios", "lista de tabuada", "banco de questões");
- pedidos que *não* mencionam restrições ("um script que sorteie contas");
- reclamações sobre sintomas ("sai repetido", "dá negativo", "a divisão não é
  exata").

---

## 5. A biblioteca `aritmetica.py`

Sem dependências externas, apenas a biblioteca padrão. Roda o autoteste com
`python3 aritmetica.py` e uma demonstração com `python3 aritmetica.py demo`.

### Predicados

| Função | O que faz |
|---|---|
| `digitos(n)` | quantidade de dígitos |
| `digito(n, k)` | dígito na posição `k` (0 = unidade) |
| `vai_uns(a, b)` | quantas posições geram transporte em `a + b` |
| `emprestimos(a, b)` | quantas posições exigem empréstimo em `a − b` |
| `emprestimo_em_cascata(a, b)` | empréstimos em posições consecutivas |
| `nivel_denominadores(d1, d2)` | 0 iguais, 1 múltiplo, 2 mdc>1, 3 coprimos |
| `mmc(a, b)` | mínimo múltiplo comum |
| `calcular_dificuldade(tags)` | nota agregada a partir dos predicados |

### Geradores

| Função | Parâmetros principais |
|---|---|
| `gerar_adicao` | `faixa`, `vai_um` (None/False/True/int) |
| `gerar_subtracao` | `faixa`, `emprestimo`, `cascata`, `resultado_min` |
| `pool_tabuada` | `faixa_a`, `faixa_b`, `excluir_triviais`, `ordens_distintas` |
| `gerar_multiplicacao` | `digitos_a`, `digitos_b`, `vai_um`, `produto_max` |
| `gerar_divisao` | `divisor`, `digitos_quociente`, `resto`, `zero_no_quociente` |
| `gerar_soma_fracoes` | `nivel`, `den_max`, `mmc_max`, `subtracao`, `exigir_simplificacao` |
| `gerar_soma_decimal` | `inteiro_max`, `casas`, `subtracao` |
| `gerar_porcentagem` | `nivel`, `base`, `tipo` (direta/inversa/taxa) |
| `gerar_expressao` | `n_ops`, `operadores`, `faixa`, `discriminante`, `max_resultado` |
| `distratores` | deriva alternativas erradas por modelo de erro |

### Montagem da lista

| Elemento | Papel |
|---|---|
| `Item` | dataclass com enunciado, resposta, valor exato, tags e chave canônica |
| `Bloco` | um estrato da lista: nome, fonte (pool ou função), quantidade |
| `montar_lista` | aplica estratificação, deduplicação, ordenação e semente |
| `amostrar_sem_reposicao` | amostra em ciclos completos embaralhados |
| `EspacoInsuficiente` | exceção explícita quando as restrições não permitem o pedido |
| `imprimir_lista` | folha em texto com gabarito e a semente no rodapé |

### O autoteste

O `__main__` roda aproximadamente **13 mil itens** contra os predicados:

```
predicados
adição sem vai-um (2000 itens)
adição com vai-um (1000 itens)
subtração sem empréstimo (2000 itens)
divisão exata (2000 itens)
divisão com resto (1000 itens)
frações por nível (4 x 500 itens)
subtração de frações (500 itens)
decimais (1000 itens)
porcentagem (3 níveis x 500 itens)
expressões discriminantes (1000 itens)
cobertura da tabuada
anti-repetição e progressão
reprodutibilidade pela semente
espaço insuficiente é erro explícito
distratores

todos os testes de propriedade passaram
```

### Saída da demonstração

```
Lista 1 — 6º ano
================

 1) 7 × 8 = ______
 2) 3 × 5 = ______
 3) 3 × 7 = ______
 4) 6 × 6 = ______
 5) 3 × 3 = ______
 6) 4 × 5 = ______
 7) 78 ÷ 6 = ______
 8) 1/4 + 1/2 = ______
 9) 3/8 + 1/2 = ______
10) 5/12 + 1/2 = ______
11) 392 ÷ 7 = ______
12) 576 ÷ 9 = ______
13) 183 ÷ 3 = ______
14) 3 + 5 + 2 × 6 = ______
15) 8 × 2 + 6 × 7 = ______
16) 81 + 78 = ______
17) 47 + 46 = ______
18) 68 + 28 = ______
19) 92 + 83 = ______
20) 7 − 4 + 7 × 10 = ______

GABARITO
--------
1) 56   2) 15   3) 21   4) 36   5) 9   6) 20   7) 13   8) 3/4   9) 7/8   10) 11/12   11) 56   12) 64   13) 61   14) 20   15) 58   16) 159   17) 93   18) 96   19) 175   20) 73

(semente 2026 — regera esta mesma lista)
```

Note a progressão: os itens saem ordenados por nota de dificuldade, não na ordem em
que foram gerados.

---

## 6. Como a skill foi desenvolvida e testada

O desenvolvimento seguiu o ciclo do `skill-creator`:

```
capturar intenção → escrever rascunho → rodar casos de teste
   → avaliar (humano + benchmark) → reescrever → repetir → empacotar
```

### Os três casos de teste

Foram escritos como um usuário real escreveria, com erros de digitação, contexto
pessoal e pedidos implícitos:

**Caso 0 — subtração com empréstimo em PHP, versões por aluno**

> "sou professora do 4º ano e preciso montar uma folha com 20 continhas de subtração
> pra treinar aquele caso de 'pedir emprestado'. preciso em PHP porque roda no
> sistema da escola. e cada aluno tem que receber uma versão diferente, mas do mesmo
> nível de dificuldade, senão um copia do outro. me manda o código"

**Caso 1 — consertar um gerador aleatório ruim**

> "escrevi esse gerador em python pra minha filha treinar mas tá saindo um lixo:
> aparece divisão tipo 7 / 3 = 2.3333, subtração dando negativo, e às vezes a mesma
> conta repete 3 vezes na mesma lista. como eu conserto?" *(seguido de um script de
> 6 linhas com `random.randint` nos dois operandos)*

**Caso 2 — expressões numéricas com parênteses, 30 listas**

> "preciso de um gerador em python de expressões numéricas pro 6º ano — com as
> quatro operações e parênteses, resultado inteiro, e gabarito. tem que dar pra
> imprimir 30 listas diferentes sem repetir exercício entre elas"

### O desenho experimental

Para cada caso, **dois** agentes independentes resolveram a mesma tarefa:

- **com a skill** — recebeu o caminho do `SKILL.md` e a instrução de segui-lo;
- **sem a skill (baseline)** — recebeu apenas o pedido do usuário.

Nenhum dos dois sabia que estava sendo comparado. Ambos tinham as mesmas ferramentas
e o mesmo ambiente (Python 3.11.15 e PHP 8.4.21 instalados).

### Os graders adversariais

Aqui está a parte que dá confiança nos números. Cada uma das 6 execuções foi avaliada
por um **grader independente** com instruções explícitas de *não acreditar* no que o
código ou a resposta afirmam:

> "Não acredite no que o código ou o `resposta.md` afirma. **Execute** o código e
> **verifique você mesmo** com um script independente que você escreve: para cada
> conta gerada, confirme `a ≥ b`, conte os empréstimos com o predicado
> `(a mod 10^k) < (b mod 10^k)`, confira o gabarito, verifique repetição de chave,
> e compare o perfil de dificuldade item a item entre pelo menos 5 alunos."

Os graders escreveram seus próprios parsers e reavaliadores com `Fraction`. Volumes
efetivamente verificados:

| Grader | Verificação independente |
|---|---|
| Caso 0 / com skill | 960 folhas, 27.600 itens |
| Caso 0 / baseline | 1.000 folhas, 20.000 contas |
| Caso 1 / com skill | 180 listas, 3.600 itens + varredura de trivialidade |
| Caso 1 / baseline | 180 listas, 3.600 itens |
| Caso 2 / com skill | 360 expressões + 1.440 itens em 4 sementes extras |
| Caso 2 / baseline | 360 expressões, cross-check por dois métodos |

Essa postura adversarial rendeu resultados que uma leitura superficial teria perdido
— inclusive **contradições entre o que o código faz e o que a resposta escrita
afirmava**, em ambos os lados do experimento.

---

## 7. Resultados da avaliação

### Resumo

| Métrica | Com a skill | Sem a skill | Delta |
|---|---|---|---|
| Taxa de aprovação | 95% ± 8% | 76% ± 30% | **+19 pontos** |
| Tempo | 415,4 s ± 167,3 s | 221,3 s ± 113,5 s | +194 s |
| Tokens | 77.255 ± 4.522 | 37.461 ± 10.262 | +39.795 |

> O desvio-padrão é **entre os 3 casos**, não entre repetições — houve uma execução
> por configuração. Não deve ser lido como variância do método.

### Detalhamento por caso

| Caso | Com skill | Sem skill |
|---|---|---|
| 0 — subtração/PHP | 7/7 (100%) | 7/7 (100%) |
| 1 — consertar gerador | 6/7 (86%) | 3/7 (43%) |
| 2 — expressões | 7/7 (100%) | 6/7 (86%) |
| **Total** | **20/21 (95%)** | **16/21 (76%)** |

### Leitura dos resultados

**O caso 0 não discrimina.** Ambos os lados acertaram tudo. O baseline chegou sozinho
a construção dígito a dígito, perfil fixo por folha e semente derivada do nome do
aluno. É uma tarefa que o modelo já resolve bem — e isso é informação útil: a skill
não agrega onde o caminho já é óbvio.

**Toda a vantagem veio do caso 1.** O baseline falhou em quatro pontos, e são
exatamente os quatro que a skill ensina:

1. **Deduplicação canônica** — a chave era a tupla crua `(a, op, b)`;
   `gerar_lista(20, 'facil', 5)` produziu `3 * 4 = 12` no item 13 e `4 * 3 = 12` no
   item 16. Ou seja: o sintoma exato de que o usuário reclamou continuou lá, em 19 de
   180 listas.
2. **Causa raiz** — a resposta apontou "falta uma etapa de validação entre o sorteio
   e o print", que é *valida-e-rejeita*, o oposto de construir a partir do resultado.
   Depois tratou os três defeitos como problemas separados.
3. **Trivialidade** — nenhum filtro. 141 itens triviais em 3.600: `1 * 9`, `5 / 5`,
   `20 - 20`, `4 / 4`.
4. **Espaço insuficiente** — `gerar_lista(100000, 'facil', 1)` devolveu 700 itens sem
   exceção, apenas um `print` de aviso em stdout. Um script que redirecione stdout
   para o arquivo da folha nem vê o aviso.

**No caso 2 a diferença foi de uma assertion**, mas justamente a mais conceitual: a
discriminância dos parênteses. O gerador sem a skill verificava apenas
`"(" in texto`, e produziu `(92 − 63) × 33 ÷ 3 ÷ 11 = 29` — que dá 29 também sem os
parênteses. O aluno que ignorar a regra acerta a questão. O defeito reapareceu com
outras sementes (1 caso na semente 7, 2 na 12345, 5 numa varredura de 50×20).

### O custo

A skill custa aproximadamente **2,1× tokens e 1,9× tempo**. Isso é real e vale
declarar: para uma folha única e simples, o baseline entrega quase o mesmo. O ganho
compensa quando o gerador vai rodar muitas vezes — que é o caso normal de um
professor gerando listas semana após semana.

---

## 8. Defeitos encontrados e correções aplicadas

Os graders acharam problemas **na própria skill**, não apenas nos baselines. Todos
foram corrigidos antes do empacotamento.

### Defeito 1 — inconsistência na chave da tabuada

O agente com a skill escreveu na resposta que a chave de deduplicação ordenava os
operandos comutativos, mas o código sobrescreveu a chave para não-comutativa. `3 × 7`
e `7 × 3` saíram na mesma lista.

A **causa raiz estava na skill**: o texto dizia, sem condição, "para `+` e `×`,
ordene o par", enquanto a biblioteca tinha `ordens_distintas=True` como padrão em
`pool_tabuada`. Instrução e código se contradiziam, e o agente ficou no meio.

**Correção:** o padrão passou a ser `ordens_distintas=False` (36 fatos canônicos na
faixa 2..9), com a opção documentada de ligar as duas ordens quando a comutatividade
*for* a habilidade em treino — e a instrução explícita de dizer isso na resposta. O
texto da skill virou condicional em vez de absoluto.

### Defeito 2 — deduplicação sobre a estrutura, não sobre o texto

No caso 2, o grader encontrou, numa varredura de 200 listas, um item não
discriminante (`18 ÷ [4 × 2 ÷ (2 × 2)]` vale 9 com e sem parênteses) e uma colisão
(`7 × 15 ÷ (3 + 2)` contra `7 × 15 ÷ (2 + 3)`). A chave anti-repetição e o teste de
discriminância eram calculados sobre a **árvore**, e árvores distintas renderizam o
mesmo texto.

**Correção:** a skill passou a instruir que deduplicação, teste de discriminância e
teto de resultado intermediário sejam medidos sobre **o texto impresso**. Foi
incluído o exemplo concreto: em `(9 + 7 × 7) × 14 ÷ 7` nenhum nó da árvore passa de
116, mas quem resolve no papel na ordem escreve 812.

### Defeito 3 — afirmar na resposta o que o código não faz

Ambos os lados do experimento produziram `resposta.md` com afirmações que o grader
derrubou ao executar o código. Isso é um modo de falha genérico e caro: quem lê
confia no texto e descobre o problema em sala de aula.

**Correção:** foi acrescentada à seção de verificação a instrução de rodar o código
antes de escrever a explicação, e de não descrever comportamento que não foi
verificado.

---

## 9. Como usar

### Instalando a skill

O arquivo `gerador-exercicios-aritmetica.skill` é um pacote instalável. Ao recebê-lo
no Claude, o card mostra um botão **Salvar skill** (quando a organização permite
criação de skills). Depois de salva, ela é acionada automaticamente.

### Frases que acionam a skill

- "faz um gerador de tabuada em python"
- "preciso de 30 listas de exercícios pro 5º ano"
- "meu script tá gerando conta repetida, como conserto"
- "como faço pra divisão sempre dar exata"
- "um banco de questões de fração com gabarito"

### Usando a biblioteca diretamente

```python
from aritmetica import *

lista = montar_lista([
    Bloco("tabuada",     pool_tabuada(),                            n=8),
    Bloco("com vai-um",  lambda r: gerar_adicao(r, vai_um=True),    n=6),
    Bloco("divisão",     lambda r: gerar_divisao(r, resto=False),   n=6),
], seed=2026)

print(imprimir_lista(lista, "Lista 1 — 4º ano", seed=2026))
```

Versão diferente para cada aluno, mesmo perfil de dificuldade:

```python
for matricula in turma:
    lista = montar_lista(blocos, seed=hash(matricula) % 10**8)
```

### Em PHP

O arquivo `references/php.md` traz os equivalentes. Os pontos que mais causam bug:

```php
intdiv(7, 2)   // 3 — use isto; o operador / devolve float
intdiv(-7, 2)  // -3 — trunca em direção ao zero, diferente do Python
-7 % 2         // -1 — para o resto matemático: (($a % $n) + $n) % $n

// aleatoriedade reprodutível (PHP 8.2+)
$rng = new Random\Randomizer(new Random\Engine\Mt19937($seed));
$rng->pickArrayKeys($itens, 20);   // amostra SEM reposição

// round() diverge: PHP arredonda 2.5 para 3, Python para 2 (bancário)
```

---

## 10. Limitações e próximos passos

### O que a skill ainda não cobre

- **Problemas contextualizados (situação-problema).** O escopo escolhido nesta
  iteração foi inteiros, frações/decimais/porcentagem e expressões. Enunciados em
  texto exigem um eixo a mais: a coerência entre o resto da divisão e a pergunta
  ("38 alunos em vans de 6 lugares" exige 7 vans, não 6 com resto 2). O catálogo já
  menciona o problema, mas não há gerador.
- **Geometria e medidas**, que na prática aparecem junto com aritmética no ensino
  fundamental.
- **Saída em PDF/impressão.** A biblioteca produz texto; a referência de PHP sugere
  HTML + wkhtmltopdf, mas não há gerador de folha pronta.
- **Números negativos e potências** estão previstos na tabela de progressão por ano
  mas não têm geradores dedicados.

### Sobre a avaliação

- Houve **uma execução por configuração**. Repetir 3 vezes daria uma medida real de
  variância.
- **O caso 0 não discrimina** (7/7 dos dois lados) e deveria ser substituído. Um
  candidato melhor: problemas contextualizados onde o resto precisa fazer sentido no
  enunciado — território que o baseline provavelmente erra.
- Nenhuma assertion checou se a folha tem **exatamente** o número de itens pedido,
  algo que um dos graders apontou como lacuna.

### Próximo passo natural

Uma segunda iteração com o caso 0 substituído, três repetições por configuração, e a
otimização automática da `description` (que roda um laço de 20 consultas de teste
para medir e melhorar a taxa de acionamento).

---

## Apêndice A — Código-fonte completo da skill

### A.1 `SKILL.md`

```markdown
---
name: gerador-exercicios-aritmetica
description: Escreve geradores de exercícios de aritmética em Python ou PHP (quatro operações, frações, decimais, porcentagem e expressões numéricas) usando restrições matemáticas, métrica de dificuldade e controle de distribuição em vez de números aleatórios soltos. Use sempre que o usuário quiser gerar listas, provas, fichas, atividades, tabuada, banco de questões ou worksheets de matemática por código — inclusive quando ele pedir apenas "um script que sorteie contas" e não mencione restrições. Use também quando ele reclamar que os exercícios saem repetidos, triviais, com resultado negativo, com divisão que não dá exata, ou desequilibrados em dificuldade, e quando perguntar quais requisitos matemáticos são necessários para gerar exercícios que não sejam puro aleatório.
---

# Gerador de exercícios de aritmética

## O problema central

`random.randint(1, 100)` para os dois operandos produz uma lista inútil: metade das
subtrações dá negativo, quase nenhuma divisão é exata, aparecem `n + 0` e `n × 1`,
a mesma conta se repete, e não há como dizer se a lista está mais fácil ou mais
difícil que a da semana passada.

O erro não é usar sorteio — é sortear **os operandos**. Um gerador bom sorteia
**dentro de um conjunto já restrito**, ou sorteia o **resultado e a estrutura** e
deriva os operandos a partir deles.

Ao ajudar alguém com isso, a entrega útil quase nunca é "um script que sorteia
contas". É um gerador **parametrizado por propriedades didáticas** — sem
reagrupamento, divisão exata, denominadores coprimos, porcentagem mental — porque
é assim que o professor pensa a aula. Traduza o vocabulário do professor para
predicados matemáticos; esse é o valor real deste trabalho.

## Fluxo de trabalho

1. **Descubra a intenção didática.** Que ano/série? Que habilidade está sendo
   treinada? Se a pessoa não souber dizer, ofereça o vocabulário: "com ou sem
   'vai-um'?", "divisão exata ou com resto?", "as frações devem ter o mesmo
   denominador?". Quem pede um gerador raramente já pensou nesses eixos, e são
   eles que definem o código.
2. **Escolha as restrições** consultando `references/restricoes-matematicas.md`.
   Ali está o catálogo por operação: invariantes de validade, predicados de
   dificuldade e as armadilhas conhecidas.
3. **Escolha a estratégia de geração** (seção abaixo). Na dúvida, enumere e amostre.
4. **Escreva o gerador.** Em Python, use `scripts/aritmetica.py` como base — ele já
   traz os predicados de reagrupamento, a métrica de dificuldade e o amostrador sem
   repetição. Em PHP, veja `references/php.md` para os equivalentes (`gmp`/`bcmath`,
   ausência de `Fraction`, `intdiv`).
5. **Verifique com aritmética exata** e rode um teste de propriedade sobre alguns
   milhares de itens antes de entregar.
6. **Entregue com gabarito e semente**, e explique à pessoa quais parâmetros ela
   mexe para mudar a dificuldade.

## As três camadas de restrição

Separe-as ao escrever o código. Misturá-las é o que torna esses geradores
impossíveis de manter.

### Camada 1 — Validade: a conta precisa existir

Invariantes que, se violadas, produzem um exercício **errado**, não só ruim.

| Operação | Invariante |
|---|---|
| Subtração em ℕ | `a >= b` (antes de números negativos entrarem no currículo) |
| Divisão exata | `d != 0` e `d | a` — construa `a = q * d` |
| Divisão com resto | `a = q*d + r`, `0 <= r < d` — construa a partir de `q, d, r` |
| Fração | denominador ≠ 0; forma canônica dividida pelo mdc |
| Raiz quadrada exata | radicando quadrado perfeito |
| Expressão composta | **cada nó intermediário** obedece às regras acima, não só o resultado final |

A última linha é a mais esquecida: `20 - 3 * 8` tem resultado negativo mesmo com
todos os operandos positivos. Valide a árvore da expressão inteira, nó a nó.

### Camada 2 — Dificuldade: transformar fenômeno didático em predicado

É aqui que mora a resposta para "como não usar só números aleatórios". Cada
dificuldade que o professor nomeia tem uma definição matemática exata:

- **Vai-um na adição**: existe `k` tal que `(a mod 10^k) + (b mod 10^k) >= 10^k`.
  Contar quantos `k` satisfazem isso dá uma métrica contínua, não só um sim/não.
- **Empréstimo na subtração**: existe `k` tal que `(a mod 10^k) < (b mod 10^k)`.
- **Zero intermediário no minuendo** (`500 - 237`): dispara empréstimo em cascata e
  é um salto de dificuldade reconhecido — trate como eixo próprio.
- **Frações**: a dificuldade está na *relação* entre os denominadores —
  iguais < um múltiplo do outro < coprimos (pior caso, `mmc = produto`) — e em se o
  resultado exige simplificação (`mdc(num, den) > 1`).
- **Expressões numéricas**: um item só ensina precedência se o resultado com a regra
  correta **diferir** do resultado avaliando da esquerda para a direita. Em
  `2 + 3 * 4` (14 vs 20) o item discrimina; em `2 + 3 * 1` (5 vs 5) não ensina nada.
  Gere e descarte os não discriminantes.

O catálogo completo, por operação, está em `references/restricoes-matematicas.md`.

Some os predicados com pesos e você tem uma **nota de dificuldade** — o que permite
ordenar a lista em progressão, comparar listas entre si e gerar versões
**isomorfas** (números diferentes, mesmo perfil de dificuldade) para alunos
diferentes na mesma prova.

### Camada 3 — Distribuição: a lista, não o item

Um item pode ser perfeito e a lista, péssima. Controle o conjunto:

- **Cobertura.** A tabuada de 2 a 9 tem 64 fatos. Vinte sorteios uniformes *com
  reposição* deixam cerca de um terço dos fatos de fora e repetem outros. Amostre
  **sem reposição** do conjunto de fatos-alvo.
- **Estratificação.** Fixe quantos itens de cada faixa e sorteie *dentro* de cada
  estrato. Sorteio uniforme sobre um intervalo grande superrepresenta números
  grandes, que raramente são o alvo da aula.
- **Anti-trivialidade.** Exclua elementos neutros e absorventes (`n+0`, `n-0`,
  `n-n`, `n×1`, `n×0`, `n÷1`, `n÷n`) e operandos iguais, salvo quando forem o
  objetivo explícito.
- **Anti-repetição.** Dê a cada item uma chave canônica e guarde num conjunto —
  dentro da lista e entre listas recentes da mesma turma. Duas regras que só
  aparecem quando o gerador já está rodando: para `+` e `×`, ordene o par, porque
  `3+8` e `8+3` são o mesmo fato (se você quiser as duas ordens de propósito, para
  treinar comutatividade, tudo bem — mas diga isso na resposta, senão parece bug);
  e calcule a chave sobre **o texto que vai ser impresso**, não sobre a estrutura
  interna, porque árvores diferentes podem render a mesma expressão e passar
  despercebidas pela deduplicação.
- **Progressão e intercalação.** Ordene por nota de dificuldade quando o conteúdo é
  novo (prática em bloco); intercale tipos de item nas listas de revisão, porque
  intercalar melhora a retenção mesmo piorando o desempenho durante o treino.
- **Semente explícita.** Um PRNG com `seed` fixa torna a lista reproduzível: dá para
  reimprimir, conferir o gabarito e gerar a versão A/B por aluno com
  `seed = hash(matricula)`. Um gerador sem semente é irrecuperável depois de
  fechada a janela.

## Estratégias de geração

Em ordem de preferência:

**1. Enumerar e amostrar.** Construa todos os itens do espaço-alvo, filtre pelos
predicados, sorteie sem reposição. Viável até ~10^5 itens — que cobre quase toda a
aritmética escolar. Dá uniformidade, cobertura e não-repetição de graça, e permite
avisar "só existem 12 itens com essas restrições, você pediu 20".

**2. Construção direta (de trás para frente).** Escolha o resultado e a estrutura e
derive os operandos: divisão exata → sorteie `q` e `d`, faça `a = q*d`; adição sem
vai-um → sorteie os dígitos posição a posição com soma menor que 10; fração já
simplificada → sorteie numerador e denominador coprimos. Custo constante, sem
rejeição.

**3. Rejeição (sortear e testar).** Simples de escrever, mas só use quando a taxa de
aceitação for razoável. Sempre com limite de tentativas e erro explícito ao
estourar — um gerador por rejeição com restrições impossíveis trava em silêncio ou
devolve lista curta sem avisar, e isso aparece só na hora de imprimir a prova.

## Verificação

- **Nunca use ponto flutuante** para conferir resultado. `0.1 + 0.2 != 0.3`, e o
  gabarito sai com `0.30000000000000004`. Em Python: `fractions.Fraction` e
  `decimal.Decimal`. Em PHP: inteiros escalados ou `bcmath` (veja `references/php.md`).
- **Verifique a invariante no ato da geração**, com `assert` ou exceção. É barato e
  transforma um erro silencioso de conteúdo em falha imediata.
- **Rode um teste de propriedade** antes de entregar: gere alguns milhares de itens
  com os parâmetros pedidos e confirme que 100% satisfazem os predicados. Um
  gerador que erra em 1 de 200 itens passa despercebido no olho e não passa aqui.
- **Verifique sobre a saída, não sobre o estado interno.** Releia o texto impresso
  com um avaliador independente e confira o gabarito a partir dele. O que o aluno
  resolve é o que está na folha: já aconteceu de a árvore interna respeitar todos
  os limites e a expressão impressa não — e de um item marcado como discriminante
  deixar de ser depois de renderizado.
- **Não afirme na resposta o que o código não faz.** Se você descrever
  deduplicação comutativa e o código usar chave literal, quem lê confia no texto e
  descobre na sala de aula. Rode antes de escrever a explicação.

## Distratores (quando houver múltipla escolha)

Alternativas erradas sorteadas ao acaso são descartadas de imediato pelo aluno e não
diagnosticam nada. Derive cada distrator de um **modelo de erro** real:

| Erro modelado | Como gerar |
|---|---|
| Esqueceu o vai-um | resposta correta − 10^k |
| Subtraiu o menor dígito do maior em cada posição | recompor dígito a dígito |
| Somou numeradores e denominadores | `(n1+n2)/(d1+d2)` |
| Errou a vírgula | resposta × 10 ou ÷ 10 |
| Ignorou a precedência | avaliar da esquerda para a direita |
| Trocou dividendo e divisor | `d ÷ a` |

Descarte distratores iguais à resposta correta, iguais entre si, ou impossíveis no
domínio (negativo numa lista de naturais) — senão a alternativa se entrega sozinha.

## Arquivos desta skill

- `references/restricoes-matematicas.md` — catálogo por operação: invariantes,
  predicados de dificuldade, armadilhas. Leia ao escolher as restrições.
- `references/php.md` — equivalentes em PHP, incluindo a ausência de tipo racional e
  as armadilhas de `intdiv`, `%` com negativos e `round`. Leia se o alvo for PHP.
- `scripts/aritmetica.py` — biblioteca pronta em Python (sem dependências): predicados
  de reagrupamento, mdc/mmc, métrica de dificuldade, amostrador sem repetição,
  geradores das quatro operações, frações, decimais, porcentagem e expressões.
  Importe ou copie os trechos necessários em vez de reescrever do zero. Rodar
  `python3 scripts/aritmetica.py` executa o autoteste.
```

### A.2 `references/restricoes-matematicas.md`

````markdown
# Catálogo de restrições por operação

Índice:

1. [Base matemática necessária](#1-base-matemática-necessária)
2. [Adição](#2-adição)
3. [Subtração](#3-subtração)
4. [Multiplicação](#4-multiplicação)
5. [Divisão](#5-divisão)
6. [Frações](#6-frações)
7. [Decimais](#7-decimais)
8. [Porcentagem](#8-porcentagem)
9. [Expressões numéricas](#9-expressões-numéricas)
10. [Métrica de dificuldade](#10-métrica-de-dificuldade)
11. [Progressão didática por ano escolar](#11-progressão-didática-por-ano-escolar)

---

## 1. Base matemática necessária

Os assuntos que efetivamente aparecem no código de um gerador sério:

- **Sistema posicional de base 10.** Dígito na posição `k` é `(n // 10^k) % 10`.
  Todo fenômeno de "vai-um" e "empréstimo" se expressa com `mod 10^k`.
- **Divisão euclidiana.** `a = q·d + r` com `0 ≤ r < d`. É o teorema que garante
  que dá para *construir* uma divisão em vez de sortear e torcer.
- **Divisibilidade e mdc/mmc.** Algoritmo de Euclides. Necessário para frações,
  simplificação, denominadores e para gerar divisões exatas.
- **Fatoração em primos.** Escolher denominadores "bem-comportados" (produtos de
  2, 3, 5) e evitar mmc explosivo.
- **Aritmética racional exata.** Fração como par `(num, den)` em forma canônica —
  `den > 0`, `mdc(num, den) = 1`. Nunca `float`.
- **Contagem/combinatória.** Saber o tamanho do espaço viável antes de amostrar
  responde "quantos itens distintos essa restrição permite?" e evita pedir 30 itens
  de um conjunto com 12.
- **Amostragem.** Diferença entre amostrar com e sem reposição, amostragem
  estratificada, e por que rejeição precisa de limite de tentativas.
- **Árvore de expressão.** Precedência e associatividade como estrutura, não como
  string. Necessário para gerar e validar expressões compostas.

---

## 2. Adição

**Validade.** Nenhuma restrição além do domínio escolhido. É a operação mais livre —
e por isso a que mais precisa de controle de dificuldade.

**Predicados de dificuldade**

| Predicado | Definição |
|---|---|
| Vai-um na posição `k` | `(a mod 10^k) + (b mod 10^k) >= 10^k` |
| Sem nenhum vai-um | nenhum `k` satisfaz o acima |
| Nº de vai-uns | quantidade de `k` que satisfazem — métrica contínua |
| Vai-um em cascata | vai-um em posições consecutivas (`199 + 1`) |
| Completa dezena/centena | `(a + b) mod 10 == 0` ou `mod 100 == 0` |
| Parcela redonda | `b mod 10 == 0` — muito mais fácil, use com moderação |

**Construção sem vai-um.** Sorteie os dígitos posição a posição com
`d_a + d_b <= 9`. Custo constante, nunca falha. Rejeição também funciona aqui
(a taxa de aceitação é alta para 2 dígitos), mas cai rápido com mais dígitos.

**Anti-trivialidade.** Exclua `b == 0`, `a == 0` e, para listas de fatos básicos,
`a == b` (o aluno usa dobro em vez de somar).

**Comutatividade.** `3 + 8` e `8 + 3` são o mesmo fato para efeito de cobertura.
Canonize o par ordenando antes de guardar na chave de deduplicação — a não ser que
o objetivo *seja* praticar a comutatividade.

---

## 3. Subtração

**Validade.** `a >= b` enquanto o aluno não trabalha com inteiros negativos. Depois
disso, a restrição vira um parâmetro (`permitir_negativo`).

**Predicados de dificuldade**

| Predicado | Definição |
|---|---|
| Empréstimo na posição `k` | `(a mod 10^k) < (b mod 10^k)` |
| Sem empréstimo | nenhum `k` satisfaz — equivalente a `d_a >= d_b` em toda posição |
| Empréstimo em cascata | zero (ou sequência de zeros) no minuendo à esquerda do empréstimo |
| Minuendo redondo | `a mod 100 == 0` com `b` não redondo (`500 - 237`): pico de dificuldade |
| Resultado de um dígito | `a - b < 10` |
| Diferença pequena | `a - b <= 3` — favorece contagem em vez do algoritmo |

**Construção.** Duas rotas boas:

- Sorteie `b` e a diferença `r`, faça `a = b + r`. Controla o resultado diretamente,
  o que é útil quando a lista precisa de respostas dentro de uma faixa.
- Para "sem empréstimo": sorteie os dígitos de `a` e depois cada dígito de `b` em
  `0..d_a`. Garantido por construção.

**Armadilha.** Gerar `a` e `b` e simplesmente trocá-los quando `a < b` enviesa a
distribuição — passa a haver excesso de itens com `a` próximo de `b`. Prefira
construir a partir da diferença.

---

## 4. Multiplicação

**Validade.** Livre. O que importa é o tamanho do resultado: `87 × 96` está no
currículo, mas é uma conta longa demais para uma lista de 30 itens.

**Predicados de dificuldade**

| Predicado | Definição |
|---|---|
| Fatos básicos | ambos em `2..9` — o conjunto tem 64 itens (36 sem repetir ordem) |
| Nº de dígitos do multiplicador | 1 dígito ≪ 2 dígitos ≪ 3 dígitos (nº de produtos parciais) |
| Vai-um no produto parcial | existe dígito `d` de `b` com `d × a` gerando transporte |
| Fator redondo | `b mod 10 == 0` — reduz a deslocar casas |
| Fator com atalho | `b` em `{2, 5, 10, 11, 25, 100}` — cálculo mental |
| Zero interno no multiplicador | `205 × 34` — erro clássico de alinhamento |
| Magnitude do produto | limite superior de `a × b` para caber na largura da folha |

**Cobertura da tabuada.** É o caso mais claro de "não sorteie". Enumere os pares,
remova os triviais (`×1`, `×0`), e amostre sem reposição. Se a lista pedir mais itens
que o conjunto, repita **ciclos completos embaralhados** em vez de sortear com
reposição — assim todo fato aparece o mesmo número de vezes.

Decida explicitamente se `3×7` e `7×3` são o mesmo item: colapsados pela
comutatividade são 36 fatos na faixa 2..9, tratados como distintos são 64. Ver as
duas ordens na mesma folha parece repetição para quem resolve, então o padrão
razoável é colapsar — mas manter as duas é legítimo quando a comutatividade é a
habilidade em treino. O que não pode é a resposta dizer uma coisa e o código fazer
outra.

---

## 5. Divisão

**Validade.** `d != 0`. Para divisão exata, `d | a`.

**Construção obrigatória.** Sortear `a` e `d` e testar `a % d == 0` é o pior padrão
possível: a taxa de aceitação é da ordem de `1/d`. Construa:

- Exata: sorteie `q` e `d`, faça `a = q · d`.
- Com resto: sorteie `q`, `d` e `r` com `0 <= r < d`, faça `a = q·d + r`.

**Predicados de dificuldade**

| Predicado | Definição |
|---|---|
| Resto zero | `r == 0` |
| Nº de passos do algoritmo | ≈ nº de dígitos do quociente |
| Zero no quociente | algum dígito de `q` é 0 (`824 ÷ 4 = 206`) — erro muito comum |
| Divisor maior que o 1º dígito do dividendo | exige "baixar" mais um dígito logo no início |
| Divisor com 2+ dígitos | salto grande: exige estimativa |
| Quociente de 1 dígito | equivalente a um fato da tabuada invertido |
| Divisor com atalho | `d` em `{2, 5, 10, 100}` |

**Coerência com o contexto.** Em problemas com enunciado, o resto precisa fazer
sentido: "38 alunos em vans de 6 lugares" exige 7 vans, não 6 com resto 2. Se o
gerador produz o enunciado, ele precisa saber se a pergunta é sobre o quociente, o
resto, ou o teto da divisão — cada uma pede uma restrição diferente sobre `r`.

---

## 6. Frações

**Forma canônica.** Sempre `den > 0` e `mdc(num, den) = 1`. Guarde e compare frações
nessa forma; use `fractions.Fraction` em Python.

**Predicados de dificuldade — soma e subtração**

| Nível | Relação entre os denominadores |
|---|---|
| 1 | iguais (`d1 == d2`) — soma só os numeradores |
| 2 | um é múltiplo do outro (`d2 mod d1 == 0`) — converte só uma fração |
| 3 | mdc > 1 mas nenhum divide o outro (`6` e `8` → mmc 24) |
| 4 | coprimos (`mdc = 1`) — `mmc = d1·d2`, o pior caso (`5` e `7` → 35) |

Eixos adicionais, independentes do nível acima:

- **Resultado exige simplificação**: `mdc(num_bruto, den_bruto) > 1`.
- **Resultado é fração imprópria** (`num > den`) — exige converter para número misto
  se o currículo já pede isso.
- **Subtração com resultado negativo**: garanta `f1 >= f2` enquanto for o caso.
- **Tamanho dos denominadores**: mantenha o mmc abaixo de um teto (por exemplo 60),
  senão a conta vira exercício de multiplicação, não de fração.

**Multiplicação e divisão de frações** são mais fáceis que a soma (não precisam de
mmc), mas ganham dificuldade quando há **simplificação cruzada** possível
(`mdc(n1, d2) > 1` ou `mdc(n2, d1) > 1`) — esse é o eixo a controlar.

**Construção de trás para frente.** Para uma soma que dê exatamente `3/4`: sorteie
`f1` com denominador na faixa desejada e faça `f2 = 3/4 - f1`, aceitando só se `f2`
for positiva e tiver denominador aceitável. Útil quando as respostas precisam ser
"bonitas".

**Armadilha de cobertura.** Sortear numerador e denominador independentemente
produz montanha de frações equivalentes (`2/4`, `3/6`, `4/8` são a mesma). Amostre
sobre o conjunto de frações **já canônicas** da faixa.

---

## 7. Decimais

**Nunca use `float`.** Represente como inteiro escalado (`247` com escala 2 = `2,47`)
ou `decimal.Decimal` com contexto fixo. `0.1 + 0.2` não é `0.3` e o gabarito sai
errado.

**Predicados de dificuldade**

| Predicado | Definição |
|---|---|
| Mesma quantidade de casas | `casas(a) == casas(b)` — sem problema de alinhamento |
| Casas diferentes | exige completar com zero: fonte nº 1 de erro |
| Parte inteira ausente | `0,45` — dificulta o alinhamento visual |
| Vai-um atravessando a vírgula | `2,8 + 1,5 = 4,3` |
| Resultado com zero à direita | `1,50` — decidir se mostra `1,5` ou `1,50` no gabarito |
| Multiplicação | casas do produto = soma das casas dos fatores — controle isso, senão o resultado explode |
| Divisão | exige resultado com nº de casas limitado: construa `a = q · d` no domínio escalado |

**Divisão de decimais** só é razoável se você construir o dividendo a partir do
quociente desejado. Sortear e dividir gera dízimas periódicas quase sempre.

---

## 8. Porcentagem

**Restrição central.** Para que a resposta seja "redonda", exija
`p · base % 100 == 0`. Sem isso, "17% de 43" aparece na lista de 6º ano.

**Níveis**

| Nível | `p` | Base |
|---|---|---|
| Mental | 10, 25, 50, 100 | múltiplo de 4 ou de 10 |
| Intermediário | 5, 20, 75 | múltiplo de 20 |
| Algorítmico | qualquer múltiplo de 5 | garanta `p · base % 100 == 0` |
| Livre | qualquer | aceite resultado decimal com casas limitadas |

**Variantes que mudam a habilidade** — não são o mesmo exercício:

- *Direta*: quanto é `p%` de `B`?
- *Inversa*: `X` é `p%` de quê?
- *Achar a taxa*: `X` é quantos por cento de `B`? (exige `100·X % B == 0`)
- *Aumento/desconto*: `B` com `p%` de acréscimo. Cuidado: aumentar 20% e depois
  descontar 20% **não** volta ao original — é um ótimo item, mas só se for intencional.

---

## 9. Expressões numéricas

**Estrutura, não string.** Monte uma árvore com operadores nos nós internos e avalie
recursivamente. Gerar a string primeiro e depois tentar validar leva a bugs de
precedência e parênteses.

**Validade em todo nó intermediário.** O resultado de cada subárvore precisa
respeitar as invariantes da camada 1 — inteiro, não negativo, divisor não nulo.
`20 - 3 × 8` tem operandos positivos e resultado negativo.

**Condição discriminante.** Um item só ensina precedência se
`avaliar_com_precedencia(e) != avaliar_esquerda_para_direita(e)`. Gere e descarte os
que empatam: `2 + 3 × 1` dá 5 dos dois jeitos e não distingue quem sabe da regra.
Vale o mesmo para parênteses: se remover os parênteses não muda o resultado, eles
não estão ensinando nada — `(92 − 63) × 33 ÷ 3 ÷ 11` dá 29 com e sem parênteses.

**Teste a discriminância no texto impresso, não na árvore.** A renderização pode
omitir parênteses redundantes e mudar o que o aluno enxerga; um item discriminante
na estrutura interna pode deixar de ser depois de escrito. Pelo mesmo motivo, a
chave de deduplicação deve sair do texto final: árvores diferentes chegam à mesma
expressão impressa e escapam do controle de repetição.

**O teto de resultado intermediário também é sobre o papel.** A árvore pode manter
todos os nós abaixo do limite enquanto o caminho que o aluno percorre no papel passa
muito acima dele: em `(9 + 7 × 7) × 14 ÷ 7` nenhum nó passa de 116, mas quem resolve
na ordem escreve 812. Meça o limite sobre a sequência de cálculo do texto.

**Eixos de dificuldade**

- Nº de operações (3 a 5 é o usual).
- Presença e aninhamento de parênteses (`( )` → `[ ]` → `{ }` na notação escolar
  brasileira, quando o currículo ainda usa colchetes e chaves).
- Mistura de níveis de precedência: só `+ −` (trivial) < `+ − ×` < com `÷` <
  com potência/raiz.
- Magnitude dos resultados intermediários — o item vira exercício de cálculo pesado
  se um nó intermediário passa de três dígitos.

**Potências e raízes.** Limite a base e o expoente (`2^2..2^6`, `3^2..3^4`,
`base^2` até 15) e use apenas quadrados perfeitos para radicais, senão o resultado
deixa de ser inteiro e quebra os nós acima na árvore.

---

## 10. Métrica de dificuldade

Some pesos dos predicados ativos e você tem uma nota comparável entre itens. Uma
escala que funciona bem na prática:

```
nota = 1.0 * (dígitos_do_maior_operando - 1)
     + 1.5 * nº_de_vai_uns
     + 2.0 * nº_de_empréstimos
     + 2.5 * (1 se houver empréstimo em cascata)
     + 2.0 * (dígitos_do_multiplicador - 1)
     + 1.5 * (1 se o resto for != 0)
     + 2.0 * (1 se houver zero no quociente)
     + 1.0 * nível_de_relação_entre_denominadores   # 0..3
     + 1.5 * (1 se o resultado exigir simplificação)
     + 1.0 * (nº_de_operações_da_expressão - 2)
     - 1.5 * (1 se algum operando for redondo)
```

Os pesos são um ponto de partida razoável, não uma verdade — ajuste com quem dá a
aula. O valor da métrica não está na precisão absoluta e sim em três usos:

1. **Ordenar** a lista em progressão crescente.
2. **Comparar** duas listas ("a prova B ficou 20% mais difícil que a A").
3. **Gerar versões isomorfas**: mesmo vetor de notas, números diferentes, um por
   aluno. É o que permite dar provas diferentes sem discussão sobre justiça.

---

## 11. Progressão didática por ano escolar

Referência aproximada (BNCC, ensino fundamental brasileiro) para escolher restrições
quando a pessoa diz só "para o 4º ano". Confirme com ela — currículos e escolas
variam.

| Ano | Aritmética típica | Restrições sugeridas |
|---|---|---|
| 1º–2º | adição e subtração até 100 | sem vai-um/empréstimo, resultado ≤ 100 |
| 3º | adição/subtração com reagrupamento; tabuada até 10 | 1 vai-um; multiplicador de 1 dígito |
| 4º | multiplicação por 2 dígitos; divisão exata | quociente de 2 dígitos, resto 0 |
| 5º | divisão com resto; frações com denominadores iguais; decimais no dinheiro | `r != 0`; `d1 == d2`; 2 casas decimais |
| 6º | frações com denominadores diferentes; porcentagem simples; expressões | mmc ≤ 60; `p` em {10,25,50}; 3–4 operações |
| 7º | inteiros negativos; potências | libere `a < b`; expoentes ≤ 4 |

Não trate a tabela como regra rígida: a série informa o ponto de partida, mas a
restrição certa vem da habilidade que a pessoa quer treinar naquela aula.
````

### A.3 `references/php.md`

````markdown
# Escrevendo o gerador em PHP

Tudo do catálogo de restrições vale igual. O que muda é o ferramental: PHP não tem
tipo racional, o operador `/` devolve `float`, e o gerador aleatório reprodutível
mudou de API. Estas são as diferenças que causam bug de verdade.

## 1. Divisão e resto

`/` **sempre** devolve `float` quando não é divisão exata — e às vezes mesmo quando
é. Para aritmética de exercício, use `intdiv()`.

```php
7 / 2          // 3.5  (float)
6 / 2          // 3    (int, mas não confie: 6/3 pode virar float em contas maiores)
intdiv(7, 2)   // 3    (int, sempre)
7 % 2          // 1
```

`%` trunca em direção ao zero, como em C — não é o resto matemático:

```php
intdiv(-7, 2)  // -3   (Python daria -4)
-7 % 2         // -1   (Python daria 1)
```

Para o resto matemático (sempre em `0..n-1`), que é o que os predicados de
reagrupamento assumem:

```php
function mod(int $a, int $n): int { return (($a % $n) + $n) % $n; }
```

Enquanto o gerador só trabalha com naturais, os dois coincidem. A diferença aparece
no dia em que alguém liga o parâmetro "permitir negativos".

## 2. Aleatoriedade reprodutível

Este é o erro mais comum em geradores de prova em PHP: **`random_int()` não aceita
semente**. É criptográfico por definição, e por isso não dá para reimprimir a mesma
lista amanhã.

Em PHP 8.2+ (recomendado):

```php
use Random\Randomizer;
use Random\Engine\Mt19937;

$rng = new Randomizer(new Mt19937($seed));

$rng->getInt(1, 100);              // inteiro na faixa
$rng->shuffleArray($itens);        // embaralha (devolve novo array)
$rng->pickArrayKeys($itens, 20);   // 20 chaves distintas = amostra SEM reposição
```

`pickArrayKeys` é exatamente o amostrador sem reposição descrito na camada 3 —
use-o em vez de sortear índices e torcer para não repetir.

Em PHP 7.x / 8.0–8.1, o equivalente é `mt_srand($seed)` seguido de `mt_rand()` e
`shuffle()`, que passaram a usar o mesmo Mt19937 a partir do 7.1. Funciona, mas é
estado global: qualquer outra parte do sistema que chame `mt_rand()` desalinha a
sequência e a lista deixa de ser reproduzível. Prefira `Randomizer` sempre que puder.

Guarde a semente junto com a prova — de preferência impressa em letra pequena no
rodapé. É o que permite regerar o gabarito meses depois.

## 3. Frações: não existe tipo racional

Represente como um par e mantenha em forma canônica após **toda** operação.
`gmp_gcd()` existe se a extensão GMP estiver instalada; escrever o Euclides é mais
portável.

```php
function mdc(int $a, int $b): int {
    $a = abs($a); $b = abs($b);
    while ($b !== 0) { [$a, $b] = [$b, $a % $b]; }
    return $a ?: 1;
}

function frac(int $n, int $d): array {
    if ($d === 0) throw new InvalidArgumentException('denominador zero');
    if ($d < 0)   { $n = -$n; $d = -$d; }   // sinal sempre no numerador
    $g = mdc($n, $d);
    return [intdiv($n, $g), intdiv($d, $g)];
}

function fsoma(array $x, array $y): array {
    return frac($x[0] * $y[1] + $y[0] * $x[1], $x[1] * $y[1]);
}

function mmc(int $a, int $b): int { return intdiv($a, mdc($a, $b)) * $b; }
```

Canonizar em `frac()` na saída de cada operação é o que impede `2/4` e `1/2` de
serem tratados como itens diferentes na deduplicação.

## 4. Decimais: inteiro escalado ou bcmath

`float` não serve para gabarito. `0.1 + 0.2 !== 0.3` em PHP também.

**Inteiro escalado** (mais simples e rápido) — guarde centavos, formate na saída:

```php
$a = 247;  $b = 158;              // 2,47 e 1,58 com escala 2
$soma = $a + $b;                  // 405
number_format($soma / 100, 2, ',', '.');   // "4,05"
```

Multiplicação precisa reescalar: `(a * b)` fica com escala 4, divida por 100.

**bcmath** (quando a escala varia ou os números são grandes) — opera sobre strings,
o que evita qualquer conversão para float:

```php
bcadd('2.47', '1.58', 2);   // "4.05"
bcmul('2.5', '0.4', 2);     // "1.00"
bcdiv('1', '3', 4);         // "0.3333"  (trunca, não arredonda)
```

Atenção: `bcdiv` **trunca**. Se o gabarito precisa arredondar, some meia unidade da
última casa antes, ou construa o dividendo a partir do quociente para que a divisão
seja exata — que é a recomendação do catálogo de qualquer forma.

## 5. Conjunto de itens já usados

PHP não tem `set`. Use as chaves de um array associativo, com uma chave canônica
(operandos ordenados para `+` e `×`, já que `3+8` e `8+3` são o mesmo fato):

```php
$vistos = [];
$chave = $op === '+' || $op === '*'
    ? min($a, $b) . $op . max($a, $b)
    : $a . $op . $b;

if (isset($vistos[$chave])) continue;   // O(1)
$vistos[$chave] = true;
```

`in_array()` sobre um array de itens é O(n) e degrada visivelmente ao gerar milhares
de exercícios — use as chaves.

## 6. Enumerar e amostrar

A estratégia preferida do catálogo fica curta em PHP:

```php
$candidatos = [];
foreach (range(2, 9) as $a) {
    foreach (range(2, 9) as $b) {
        if ($a === 1 || $b === 1) continue;          // anti-trivialidade
        $candidatos["$a×$b"] = ['a' => $a, 'b' => $b, 'r' => $a * $b];
    }
}

$n = min(20, count($candidatos));
if ($n < 20) {
    // avise em vez de devolver lista curta em silêncio
    trigger_error("só existem $n itens com essas restrições", E_USER_WARNING);
}
$escolhidos = array_map(
    fn($k) => $candidatos[$k],
    $rng->pickArrayKeys($candidatos, $n)
);
```

## 7. Comparações e formatação

- Use `===` e `!==`. Comparação frouxa com strings numéricas já causou surpresa
  demais; o PHP 8 corrigiu boa parte, mas o hábito continua valendo.
- Saída em pt-BR: `number_format($v, 2, ',', '.')` → `1.234,56`.
- `round()` em PHP arredonda a metade **para longe do zero** (`round(2.5) === 3.0`),
  diferente do `round()` do Python, que usa arredondamento bancário
  (`round(2.5) == 2`). Se você portar um gerador de Python para PHP, os gabaritos vão
  divergir exatamente nos casos de meia unidade.
- Para gerar a folha impressa, montar HTML e converter com wkhtmltopdf/Dompdf é mais
  previsível do que desenhar a página com FPDF célula a célula.

## 8. Teste de propriedade

Sem framework, um laço basta e já pega quase tudo:

```php
for ($i = 0; $i < 5000; $i++) {
    $it = gerarSubtracao($rng, semEmprestimo: true);
    assert($it['a'] >= $it['b'],                 "resultado negativo: {$it['a']}-{$it['b']}");
    assert(!temEmprestimo($it['a'], $it['b']),   "empréstimo indevido: {$it['a']}-{$it['b']}");
    assert($it['a'] - $it['b'] === $it['r'],     "gabarito errado em {$it['a']}-{$it['b']}");
}
```

Rode com `php -d zend.assertions=1 teste.php` — em produção as asserções vêm
desligadas (`zend.assertions=-1`) e o laço não custa nada.
````

### A.4 `scripts/aritmetica.py`

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Biblioteca para gerar exercícios de aritmética com restrições matemáticas.

Sem dependências externas. Três camadas, na ordem em que importam:

  1. VALIDADE    -- invariantes que, se violadas, produzem exercício errado
  2. DIFICULDADE -- predicados que traduzem fenômeno didático em matemática
  3. DISTRIBUIÇÃO -- cobertura, anti-repetição, progressão da lista inteira

Uso típico:

    from aritmetica import *

    lista = montar_lista([
        Bloco("tabuada",  pool_tabuada(),                             n=8),
        Bloco("com vai-um", lambda r: gerar_adicao(r, vai_um=True),   n=6),
        Bloco("divisão",  lambda r: gerar_divisao(r, resto=False),    n=6),
    ], seed=2026)

    for i, it in enumerate(lista, 1):
        print(f"{i:2}) {it.enunciado} = ______")

Rodar este arquivo diretamente executa o autoteste de propriedade.
"""

from __future__ import annotations

import math
import random
import sys
from dataclasses import dataclass, field
from fractions import Fraction
from typing import Callable, Sequence

# ===========================================================================
# Item
# ===========================================================================


@dataclass
class Item:
    """Um exercício. `valor` é a resposta exata (int ou Fraction), nunca float."""

    enunciado: str
    resposta: str
    valor: object
    tags: dict = field(default_factory=dict)
    chave: str = ""

    def __post_init__(self):
        if not self.chave:
            self.chave = self.enunciado

    @property
    def dificuldade(self) -> float:
        return calcular_dificuldade(self.tags)


# ===========================================================================
# Camada 2 -- predicados de dificuldade
# ===========================================================================


def digitos(n: int) -> int:
    return len(str(abs(int(n))))


def digito(n: int, k: int) -> int:
    """Dígito na posição k (k=0 é a unidade)."""
    return (abs(n) // 10**k) % 10


def vai_uns(a: int, b: int) -> int:
    """Quantas posições geram transporte ('vai-um') na soma a + b.

    Definição: existe transporte na posição k quando a soma dos k dígitos menos
    significativos de a e de b alcança 10^k. É a mesma condição que o aluno
    encontra ao armar a conta, escrita como aritmética modular.
    """
    total = 0
    for k in range(1, max(digitos(a), digitos(b)) + 1):
        if (a % 10**k) + (b % 10**k) >= 10**k:
            total += 1
    return total


def emprestimos(a: int, b: int) -> int:
    """Quantas posições exigem empréstimo na subtração a - b."""
    total = 0
    for k in range(1, max(digitos(a), digitos(b)) + 1):
        if (a % 10**k) < (b % 10**k):
            total += 1
    return total


def emprestimo_em_cascata(a: int, b: int) -> bool:
    """Empréstimos em posições consecutivas -- o caso 500 - 237."""
    pos = [k for k in range(1, max(digitos(a), digitos(b)) + 1)
           if (a % 10**k) < (b % 10**k)]
    return any(k + 1 in pos for k in pos)


def tem_zero_interno(n: int) -> bool:
    s = str(abs(n))
    return "0" in s[1:-1] or (len(s) > 1 and "0" in s[1:])


def eh_redondo(n: int) -> bool:
    return n % 10 == 0 and n != 0


def nivel_denominadores(d1: int, d2: int) -> int:
    """0 iguais | 1 um múltiplo do outro | 2 mdc>1 sem divisibilidade | 3 coprimos."""
    if d1 == d2:
        return 0
    if d1 % d2 == 0 or d2 % d1 == 0:
        return 1
    return 2 if math.gcd(d1, d2) > 1 else 3


def mmc(a: int, b: int) -> int:
    return a // math.gcd(a, b) * b


PESOS = {
    "digitos": 1.0,
    "vai_uns": 1.5,
    "emprestimos": 2.0,
    "cascata": 2.5,
    "digitos_multiplicador": 2.0,
    "resto": 1.5,
    "zero_no_quociente": 2.0,
    "nivel_denominadores": 1.0,
    "simplifica": 1.5,
    "n_operacoes": 1.0,
    "operando_redondo": -1.5,
    "casas_diferentes": 1.5,
    "parenteses": 1.0,
}


def calcular_dificuldade(tags: dict) -> float:
    """Nota comparável entre itens. Os pesos são ponto de partida, não verdade --
    o valor está em ordenar, comparar listas e gerar versões isomorfas."""
    nota = 0.0
    nota += PESOS["digitos"] * max(0, tags.get("digitos", 1) - 1)
    nota += PESOS["vai_uns"] * tags.get("vai_uns", 0)
    nota += PESOS["emprestimos"] * tags.get("emprestimos", 0)
    nota += PESOS["cascata"] * bool(tags.get("cascata"))
    nota += PESOS["digitos_multiplicador"] * max(0, tags.get("digitos_multiplicador", 1) - 1)
    nota += PESOS["resto"] * bool(tags.get("resto"))
    nota += PESOS["zero_no_quociente"] * bool(tags.get("zero_no_quociente"))
    nota += PESOS["nivel_denominadores"] * tags.get("nivel_denominadores", 0)
    nota += PESOS["simplifica"] * bool(tags.get("simplifica"))
    nota += PESOS["n_operacoes"] * max(0, tags.get("n_operacoes", 1) - 1)
    nota += PESOS["casas_diferentes"] * bool(tags.get("casas_diferentes"))
    nota += PESOS["parenteses"] * bool(tags.get("parenteses"))
    nota += PESOS["operando_redondo"] * bool(tags.get("operando_redondo"))
    return round(max(0.0, nota), 2)


# ===========================================================================
# Camada 3 -- amostragem
# ===========================================================================


class EspacoInsuficiente(RuntimeError):
    """As restrições pedidas não produzem itens suficientes.

    Existir explicitamente é o ponto: um gerador por rejeição que desiste em
    silêncio devolve lista curta e o problema só aparece na hora de imprimir.
    """


def amostrar_sem_reposicao(candidatos: Sequence, n: int, rng: random.Random) -> list:
    """Amostra n itens. Se n > len(candidatos), repete CICLOS COMPLETOS
    embaralhados, para que todo item apareça o mesmo número de vezes --
    ao contrário de sortear com reposição, que deixa itens de fora."""
    if not candidatos:
        raise EspacoInsuficiente("nenhum candidato satisfaz as restrições")
    escolhidos: list = []
    while len(escolhidos) < n:
        ciclo = list(candidatos)
        rng.shuffle(ciclo)
        escolhidos.extend(ciclo[: n - len(escolhidos)])
    return escolhidos


def _tentar(fn: Callable[[], Item | None], tentativas: int, descricao: str) -> Item:
    for _ in range(tentativas):
        item = fn()
        if item is not None:
            return item
    raise EspacoInsuficiente(
        f"{tentativas} tentativas sem sucesso para {descricao}: "
        "as restrições provavelmente são incompatíveis"
    )


# ===========================================================================
# Geradores -- quatro operações com inteiros
# ===========================================================================


def _item_binario(a: int, b: int, simbolo: str, valor, tags: dict) -> Item:
    comutativa = simbolo in ("+", "×")
    chave = (f"{min(a, b)}{simbolo}{max(a, b)}" if comutativa else f"{a}{simbolo}{b}")
    return Item(
        enunciado=f"{a} {simbolo} {b}",
        resposta=str(valor),
        valor=valor,
        tags=tags,
        chave=chave,
    )


def construir_soma_sem_vai_um(rng: random.Random, ndig: int = 2) -> tuple[int, int]:
    """Construção direta: escolhe os dígitos posição a posição com soma <= 9.
    Custo constante e nunca falha -- melhor que sortear e rejeitar."""
    a = b = 0
    for pos in range(ndig):
        lider = pos == ndig - 1
        da = rng.randint(1, 8) if lider else rng.randint(0, 9)
        db = rng.randint(1, 9 - da) if lider else rng.randint(0, 9 - da)
        a += da * 10**pos
        b += db * 10**pos
    return a, b


def gerar_adicao(
    rng: random.Random,
    faixa: tuple[int, int] = (10, 99),
    vai_um: bool | int | None = None,
    permitir_neutro: bool = False,
) -> Item:
    """vai_um: None indiferente | False nenhum | True pelo menos um | int exato."""
    if vai_um is False:
        ndig = digitos(faixa[1])
        a, b = construir_soma_sem_vai_um(rng, ndig)
    else:
        def tentativa():
            x = rng.randint(*faixa)
            y = rng.randint(*faixa)
            if not permitir_neutro and (x == 0 or y == 0):
                return None
            c = vai_uns(x, y)
            if vai_um is True and c < 1:
                return None
            if isinstance(vai_um, int) and not isinstance(vai_um, bool) and c != vai_um:
                return None
            return (x, y)

        par = _tentar(lambda: tentativa(), 500, f"adição com vai_um={vai_um}")
        a, b = par

    c = vai_uns(a, b)
    tags = {
        "op": "+",
        "digitos": max(digitos(a), digitos(b)),
        "vai_uns": c,
        "operando_redondo": eh_redondo(a) or eh_redondo(b),
    }
    return _item_binario(a, b, "+", a + b, tags)


def gerar_subtracao(
    rng: random.Random,
    faixa: tuple[int, int] = (10, 99),
    emprestimo: bool | int | None = None,
    cascata: bool | None = None,
    resultado_min: int = 1,
) -> Item:
    """Constrói a partir de b e da diferença (a = b + r), o que garante a >= b
    sem enviesar a distribuição -- trocar a e b quando a < b concentraria os
    itens em torno de a ≈ b."""

    def tentativa():
        b = rng.randint(*faixa)
        r = rng.randint(resultado_min, faixa[1] - resultado_min)
        a = b + r
        if a > faixa[1] * 10:
            return None
        e = emprestimos(a, b)
        if emprestimo is False and e:
            return None
        if emprestimo is True and not e:
            return None
        if isinstance(emprestimo, int) and not isinstance(emprestimo, bool) and e != emprestimo:
            return None
        if cascata is not None and emprestimo_em_cascata(a, b) is not cascata:
            return None
        return (a, b)

    a, b = _tentar(lambda: tentativa(), 800, f"subtração com emprestimo={emprestimo}")
    tags = {
        "op": "-",
        "digitos": digitos(a),
        "emprestimos": emprestimos(a, b),
        "cascata": emprestimo_em_cascata(a, b),
        "operando_redondo": eh_redondo(b),
    }
    return _item_binario(a, b, "−", a - b, tags)


def pool_tabuada(
    faixa_a: tuple[int, int] = (2, 9),
    faixa_b: tuple[int, int] = (2, 9),
    excluir_triviais: bool = True,
    ordens_distintas: bool = False,
) -> list[Item]:
    """Enumera TODOS os fatos da faixa. Sortear 20 itens com reposição de um
    conjunto pequeno deixa cerca de um terço dos fatos de fora; amostrar sem
    reposição deste pool resolve cobertura e repetição de uma vez.

    ordens_distintas=False (padrão) colapsa pela comutatividade: 3×4 e 4×3 são
    o mesmo fato, 36 itens na faixa 2..9. É o padrão porque ver as duas ordens
    na mesma folha parece repetição para quem resolve.

    ordens_distintas=True trata as duas ordens como exercícios diferentes
    (64 itens) -- escolha legítima quando o objetivo é justamente praticar a
    comutatividade. Se você ligar esta opção, diga isso na resposta: é o tipo
    de decisão que o professor precisa saber que foi tomada.
    """
    itens = []
    for a in range(faixa_a[0], faixa_a[1] + 1):
        for b in range(faixa_b[0], faixa_b[1] + 1):
            if excluir_triviais and (a in (0, 1) or b in (0, 1)):
                continue
            if not ordens_distintas and a > b:
                continue
            tags = {
                "op": "×",
                "digitos": max(digitos(a), digitos(b)),
                "digitos_multiplicador": digitos(b),
                "operando_redondo": eh_redondo(a) or eh_redondo(b),
            }
            item = _item_binario(a, b, "×", a * b, tags)
            if ordens_distintas:
                item.chave = f"{a}×{b}"
            itens.append(item)
    return itens


def gerar_multiplicacao(
    rng: random.Random,
    digitos_a: int = 2,
    digitos_b: int = 1,
    vai_um: bool | None = None,
    produto_max: int | None = None,
) -> Item:
    faixa_a = (10 ** (digitos_a - 1), 10**digitos_a - 1)
    faixa_b = (10 ** (digitos_b - 1), 10**digitos_b - 1)
    if digitos_a == 1:
        faixa_a = (2, 9)
    if digitos_b == 1:
        faixa_b = (2, 9)

    def tentativa():
        a = rng.randint(*faixa_a)
        b = rng.randint(*faixa_b)
        if a in (0, 1) or b in (0, 1):
            return None
        if produto_max and a * b > produto_max:
            return None
        # transporte em algum produto parcial
        tem = any(digito(a, k) * digito(b, 0) >= 10 for k in range(digitos(a)))
        if vai_um is not None and tem is not vai_um:
            return None
        return (a, b)

    a, b = _tentar(lambda: tentativa(), 500, "multiplicação")
    tags = {
        "op": "×",
        "digitos": max(digitos(a), digitos(b)),
        "digitos_multiplicador": digitos(b),
        "operando_redondo": eh_redondo(a) or eh_redondo(b),
    }
    return _item_binario(a, b, "×", a * b, tags)


def gerar_divisao(
    rng: random.Random,
    divisor: tuple[int, int] = (2, 9),
    digitos_quociente: int = 2,
    resto: bool = False,
    zero_no_quociente: bool | None = None,
) -> Item:
    """Construção obrigatória: a = q·d + r.

    Sortear a e d e testar `a % d == 0` tem taxa de aceitação da ordem de 1/d --
    o pior padrão possível quando o divisor cresce.
    """
    fq = (10 ** (digitos_quociente - 1), 10**digitos_quociente - 1)
    if digitos_quociente == 1:
        fq = (2, 9)

    def tentativa():
        d = rng.randint(*divisor)
        if d < 2:
            return None
        q = rng.randint(*fq)
        if zero_no_quociente is not None and ("0" in str(q)) is not zero_no_quociente:
            return None
        r = rng.randint(1, d - 1) if resto else 0
        return (q * d + r, d, q, r)

    a, d, q, r = _tentar(lambda: tentativa(), 500, "divisão")
    assert a == q * d + r and 0 <= r < d, "invariante da divisão euclidiana violada"

    tags = {
        "op": "÷",
        "digitos": digitos(a),
        "resto": r != 0,
        "zero_no_quociente": "0" in str(q),
        "operando_redondo": eh_redondo(d),
    }
    resposta = f"{q}" if r == 0 else f"{q} (resto {r})"
    item = _item_binario(a, d, "÷", q, tags)
    item.resposta = resposta
    item.tags["resto_valor"] = r
    item.tags["quociente"] = q
    return item


# ===========================================================================
# Geradores -- frações
# ===========================================================================


def _fmt_frac(f: Fraction) -> str:
    return f"{f.numerator}/{f.denominator}" if f.denominator != 1 else str(f.numerator)


def gerar_soma_fracoes(
    rng: random.Random,
    nivel: int = 0,
    den_max: int = 12,
    mmc_max: int = 60,
    subtracao: bool = False,
    exigir_simplificacao: bool | None = None,
    resultado_proprio: bool = True,
    parcelas_irredutiveis: bool = True,
) -> Item:
    """nivel 0 iguais | 1 um múltiplo do outro | 2 mdc>1 | 3 coprimos.

    A dificuldade de somar frações está na RELAÇÃO entre os denominadores, não
    no tamanho deles -- 5 e 7 (coprimos, mmc 35) é mais difícil que 6 e 12.
    """
    dens = [d for d in range(2, den_max + 1)]
    pares = [
        (d1, d2)
        for d1 in dens
        for d2 in dens
        if nivel_denominadores(d1, d2) == nivel and mmc(d1, d2) <= mmc_max
    ]
    if not pares:
        raise EspacoInsuficiente(
            f"nenhum par de denominadores até {den_max} com nível {nivel} e mmc <= {mmc_max}"
        )

    def tentativa():
        d1, d2 = pares[rng.randrange(len(pares))]
        n1 = rng.randint(1, d1 - 1)
        n2 = rng.randint(1, d2 - 1)
        # 2/12 no enunciado embaralha duas habilidades: o aluno simplifica antes
        # de somar e o item deixa de medir o que foi planejado
        if parcelas_irredutiveis and (math.gcd(n1, d1) > 1 or math.gcd(n2, d2) > 1):
            return None
        f1, f2 = Fraction(n1, d1), Fraction(n2, d2)
        if subtracao:
            if f1 <= f2:
                return None
            res = f1 - f2
        else:
            res = f1 + f2
        if resultado_proprio and res >= 1:
            return None
        m = mmc(d1, d2)
        # o resultado "cru" tem denominador mmc; se o canônico for menor, houve
        # simplificação -- é o eixo de dificuldade, não um detalhe de formatação
        simplifica = res.denominator != m
        if exigir_simplificacao is not None and simplifica is not exigir_simplificacao:
            return None
        return (n1, d1, n2, d2, res, simplifica, m)

    n1, d1, n2, d2, res, simplifica, m = _tentar(
        lambda: tentativa(), 1200, f"fração nível {nivel}"
    )

    simbolo = "−" if subtracao else "+"
    tags = {
        "op": "frac" + simbolo,
        "nivel_denominadores": nivel,
        "simplifica": simplifica,
        "mmc": m,
        "digitos": 1,
    }
    return Item(
        enunciado=f"{n1}/{d1} {simbolo} {n2}/{d2}",
        resposta=_fmt_frac(res),
        valor=res,
        tags=tags,
        chave=f"{n1}/{d1}{simbolo}{n2}/{d2}",
    )


# ===========================================================================
# Geradores -- decimais
# ===========================================================================


def _fmt_dec(escalado: int, casas: int) -> str:
    """Formata inteiro escalado no padrão pt-BR. Sem float em momento algum."""
    s = str(abs(escalado)).rjust(casas + 1, "0")
    inteiro, frac = (s[:-casas], s[-casas:]) if casas else (s, "")
    sinal = "-" if escalado < 0 else ""
    return f"{sinal}{inteiro},{frac}" if casas else f"{sinal}{inteiro}"


def gerar_soma_decimal(
    rng: random.Random,
    inteiro_max: int = 99,
    casas: tuple[int, int] = (2, 2),
    subtracao: bool = False,
) -> Item:
    """Aritmética em inteiros escalados: 2,47 é guardado como 247.

    Com float, 0.1 + 0.2 != 0.3 e o gabarito sai com 0.30000000000000004.
    """
    c1, c2 = casas
    c = max(c1, c2)
    a = rng.randint(1, inteiro_max * 10**c1) * 10 ** (c - c1)
    b = rng.randint(1, inteiro_max * 10**c2) * 10 ** (c - c2)
    if subtracao and a < b:
        a, b = b, a
    valor = a - b if subtracao else a + b
    simbolo = "−" if subtracao else "+"
    tags = {
        "op": "dec" + simbolo,
        "digitos": digitos(max(a, b) // 10**c),
        "casas_diferentes": c1 != c2,
        "casas": c,
    }
    return Item(
        enunciado=f"{_fmt_dec(a, c)} {simbolo} {_fmt_dec(b, c)}",
        resposta=_fmt_dec(valor, c),
        valor=Fraction(valor, 10**c),
        tags=tags,
        chave=f"{a}{simbolo}{b}@{c}",
    )


# ===========================================================================
# Geradores -- porcentagem
# ===========================================================================

TAXAS = {
    "mental": [10, 25, 50, 100],
    "intermediario": [5, 20, 30, 75],
    "algoritmico": [p for p in range(5, 100, 5)],
}


def gerar_porcentagem(
    rng: random.Random,
    nivel: str = "mental",
    base: tuple[int, int] = (20, 400),
    tipo: str = "direta",
) -> Item:
    """Restrição central: p·base % 100 == 0, senão '17% de 43' entra na lista.

    tipo: 'direta' (quanto é p% de B) | 'inversa' (X é p% de quê) |
          'taxa' (X é quantos por cento de B)
    """
    taxas = TAXAS.get(nivel)
    if taxas is None:
        raise ValueError(f"nível desconhecido: {nivel}")

    def tentativa():
        p = taxas[rng.randrange(len(taxas))]
        b = rng.randint(*base)
        if p * b % 100 != 0:
            return None
        x = p * b // 100
        if x == 0 or x == b:
            return None
        return (p, b, x)

    p, b, x = _tentar(lambda: tentativa(), 800, f"porcentagem nível {nivel}")
    tags = {"op": "%", "nivel_pct": nivel, "tipo": tipo, "digitos": digitos(b)}

    if tipo == "direta":
        enun, resp, val = f"{p}% de {b}", str(x), x
    elif tipo == "inversa":
        enun, resp, val = f"{x} é {p}% de qual número?", str(b), b
    elif tipo == "taxa":
        enun, resp, val = f"{x} é quantos por cento de {b}?", f"{p}%", p
    else:
        raise ValueError(f"tipo desconhecido: {tipo}")

    return Item(enunciado=enun, resposta=resp, valor=val, tags=tags,
                chave=f"{tipo}:{p}%{b}")


# ===========================================================================
# Geradores -- expressões numéricas
# ===========================================================================


def _avaliar_com_precedencia(nums: list[int], ops: list[str]) -> int | None:
    """Primeiro × e ÷, depois + e −. Devolve None se algum nó intermediário
    violar a validade (divisão não exata, resultado negativo)."""
    n, o = list(nums), list(ops)
    i = 0
    while i < len(o):
        if o[i] in ("×", "÷"):
            a, b = n[i], n[i + 1]
            if o[i] == "÷":
                if b == 0 or a % b != 0:
                    return None
                v = a // b
            else:
                v = a * b
            n[i : i + 2] = [v]
            o.pop(i)
        else:
            i += 1
    r = n[0]
    for i, op in enumerate(o):
        r = r + n[i + 1] if op == "+" else r - n[i + 1]
        if r < 0:
            return None
    return r


def _avaliar_esquerda_direita(nums: list[int], ops: list[str]) -> int | None:
    r = nums[0]
    for i, op in enumerate(ops):
        b = nums[i + 1]
        if op == "+":
            r += b
        elif op == "−":
            r -= b
        elif op == "×":
            r *= b
        else:
            if b == 0 or r % b != 0:
                return None
            r //= b
    return r


def gerar_expressao(
    rng: random.Random,
    n_ops: int = 3,
    operadores: str = "+−×÷",
    faixa: tuple[int, int] = (2, 12),
    discriminante: bool = True,
    max_resultado: int = 300,
) -> Item:
    """Gera expressão SEM parênteses e exige que ela seja discriminante:
    o resultado com a regra de precedência precisa DIFERIR do resultado
    calculado da esquerda para a direita. Caso contrário o item não distingue
    quem sabe a regra de quem não sabe -- 2 + 3 × 1 dá 5 dos dois jeitos.
    """
    ops_disp = list(operadores)

    def tentativa():
        nums = [rng.randint(*faixa) for _ in range(n_ops + 1)]
        ops = [ops_disp[rng.randrange(len(ops_disp))] for _ in range(n_ops)]
        if discriminante and not any(o in ("×", "÷") for o in ops):
            return None
        if all(o in ("×", "÷") for o in ops):
            return None
        certo = _avaliar_com_precedencia(nums, ops)
        if certo is None or certo <= 0 or certo > max_resultado:
            return None
        if discriminante:
            errado = _avaliar_esquerda_direita(nums, ops)
            if errado is None or errado == certo:
                return None
        return (nums, ops, certo)

    nums, ops, certo = _tentar(lambda: tentativa(), 3000, "expressão discriminante")
    texto = str(nums[0])
    for i, op in enumerate(ops):
        texto += f" {op} {nums[i + 1]}"

    tags = {"op": "expr", "n_operacoes": n_ops, "digitos": digitos(max(nums)),
            "parenteses": False}
    return Item(enunciado=texto, resposta=str(certo), valor=certo, tags=tags,
                chave=texto)


# ===========================================================================
# Distratores por modelo de erro
# ===========================================================================


def distratores(item: Item, quantos: int = 3) -> list[str]:
    """Alternativas erradas derivadas de erros REAIS, não de ruído.

    Distrator sorteado ao acaso é descartado de imediato pelo aluno e não
    diagnostica nada; um distrator que corresponde a um erro conhecido diz
    exatamente onde o raciocínio quebrou.
    """
    op = item.tags.get("op", "")
    cands: list = []
    v = item.valor

    if isinstance(v, int):
        if op == "+":
            cands += [v - 10, v - 100, v + 10]          # esqueceu o vai-um
        elif op == "−":
            cands += [v + 10, v - 10]                    # errou o empréstimo
            partes = item.enunciado.split(" − ")
            if len(partes) == 2 and partes[0].strip().isdigit() and partes[1].strip().isdigit():
                a, b = int(partes[0]), int(partes[1])
                # subtraiu o menor do maior em cada posição
                inv = sum(abs(digito(a, k) - digito(b, k)) * 10**k
                          for k in range(max(digitos(a), digitos(b))))
                cands.append(inv)
        elif op == "×":
            cands += [v - 10, v + 10, v // 10 if v >= 100 else v * 10]
        elif op == "÷":
            cands += [v + 1, v - 1, v * 10]
        elif op == "expr":
            nums, ops = _partes_expressao(item.enunciado)
            if nums:
                errado = _avaliar_esquerda_direita(nums, ops)
                if errado is not None:
                    cands.append(errado)                 # ignorou a precedência
            cands += [v + 1, v - 2]
        elif op == "%":
            cands += [v * 10, v // 10 if v >= 10 else v + 1, v * 2]

    if isinstance(v, Fraction) and str(op).startswith("frac"):
        partes = item.enunciado.replace("−", "+").split(" + ")
        try:
            n1, d1 = map(int, partes[0].split("/"))
            n2, d2 = map(int, partes[1].split("/"))
            cands.append(Fraction(n1 + n2, d1 + d2))     # somou por cima e por baixo
            cands.append(Fraction(n1 + n2, d1))
        except (ValueError, IndexError, ZeroDivisionError):
            pass

    vistos, saida = {str(v)}, []
    for c in cands:
        texto = _fmt_frac(c) if isinstance(c, Fraction) else str(c)
        if texto in vistos:
            continue
        if isinstance(c, int) and c <= 0:      # negativo numa lista de naturais se entrega
            continue
        vistos.add(texto)
        saida.append(texto)
        if len(saida) == quantos:
            break
    return saida


def _partes_expressao(texto: str) -> tuple[list[int], list[str]]:
    toks = texto.split()
    try:
        return [int(t) for t in toks[::2]], toks[1::2]
    except ValueError:
        return [], []


# ===========================================================================
# Montagem da lista
# ===========================================================================


@dataclass
class Bloco:
    nome: str
    fonte: object          # list[Item] (pool enumerado) ou Callable[[Random], Item]
    n: int
    params: dict = field(default_factory=dict)


def montar_lista(
    blocos: Sequence[Bloco],
    seed: int,
    ordenar_por_dificuldade: bool = True,
    intercalar: bool = False,
    evitar: set[str] | None = None,
) -> list[Item]:
    """Aplica a camada 3: estratificação por bloco, anti-repetição por chave
    canônica, e progressão.

    `seed` explícita é o que torna a lista reproduzível -- dá para reimprimir,
    conferir o gabarito meses depois e gerar a versão de cada aluno com
    seed = hash(matrícula).
    """
    rng = random.Random(seed)
    usados = set(evitar or ())
    resultado: list[Item] = []

    for bloco in blocos:
        if isinstance(bloco.fonte, (list, tuple)):
            # dedupe pela chave canônica: um pool pode conter o mesmo fato duas
            # vezes (3×4 e 4×3) e amostrar dele produziria repetição na folha
            vistos_pool, disponivel = set(), []
            for i in bloco.fonte:
                if i.chave in usados or i.chave in vistos_pool:
                    continue
                vistos_pool.add(i.chave)
                disponivel.append(i)
            if len(disponivel) < bloco.n:
                raise EspacoInsuficiente(
                    f"bloco '{bloco.nome}': só há {len(disponivel)} itens distintos, "
                    f"foram pedidos {bloco.n}"
                )
            escolhidos = amostrar_sem_reposicao(disponivel, bloco.n, rng)
        else:
            escolhidos = []
            tentativas = 0
            while len(escolhidos) < bloco.n:
                tentativas += 1
                if tentativas > bloco.n * 60:
                    raise EspacoInsuficiente(
                        f"bloco '{bloco.nome}': não foi possível gerar {bloco.n} itens "
                        f"distintos (consegui {len(escolhidos)})"
                    )
                item = bloco.fonte(rng, **bloco.params)
                if item.chave in usados:
                    continue
                usados.add(item.chave)
                escolhidos.append(item)

        for it in escolhidos:
            usados.add(it.chave)
            it.tags["bloco"] = bloco.nome
        resultado.extend(escolhidos)

    if ordenar_por_dificuldade:
        resultado.sort(key=lambda i: i.dificuldade)
    if intercalar:
        resultado = _intercalar(resultado)
    return resultado


def _intercalar(itens: list[Item]) -> list[Item]:
    """Distribui os blocos alternadamente. Prática intercalada piora o
    desempenho durante o treino e melhora a retenção -- use em revisão, não
    quando o conteúdo é novo."""
    grupos: dict[str, list[Item]] = {}
    for it in itens:
        grupos.setdefault(it.tags.get("bloco", "?"), []).append(it)
    saida, filas = [], list(grupos.values())
    while any(filas):
        for f in filas:
            if f:
                saida.append(f.pop(0))
    return saida


def imprimir_lista(itens: Sequence[Item], titulo: str = "Lista de exercícios",
                   seed: int | None = None, gabarito: bool = True) -> str:
    linhas = [titulo, "=" * len(titulo), ""]
    for i, it in enumerate(itens, 1):
        linhas.append(f"{i:2}) {it.enunciado} = ______")
    if gabarito:
        linhas += ["", "GABARITO", "-" * 8]
        linhas.append("   ".join(f"{i}) {it.resposta}" for i, it in enumerate(itens, 1)))
    if seed is not None:
        linhas += ["", f"(semente {seed} — regera esta mesma lista)"]
    return "\n".join(linhas)


# ===========================================================================
# Autoteste de propriedade
# ===========================================================================


def _autoteste() -> int:
    rng = random.Random(7)
    falhas = 0

    def checar(cond, msg):
        nonlocal falhas
        if not cond:
            falhas += 1
            print(f"  FALHA: {msg}")

    print("predicados")
    checar(vai_uns(27, 15) == 1, "27+15 deveria ter 1 vai-um")
    checar(vai_uns(199, 1) == 2, "199+1 deveria ter 2 vai-uns")
    checar(vai_uns(23, 45) == 0, "23+45 não deveria ter vai-um")
    checar(emprestimos(52, 27) == 1, "52-27 deveria ter 1 empréstimo")
    checar(emprestimos(500, 237) == 2, "500-237 deveria ter 2 empréstimos")
    checar(emprestimo_em_cascata(500, 237), "500-237 é cascata")
    checar(not emprestimo_em_cascata(52, 27), "52-27 não é cascata")
    checar(nivel_denominadores(4, 4) == 0, "4 e 4 -> nível 0")
    checar(nivel_denominadores(3, 12) == 1, "3 e 12 -> nível 1")
    checar(nivel_denominadores(6, 8) == 2, "6 e 8 -> nível 2")
    checar(nivel_denominadores(5, 7) == 3, "5 e 7 -> nível 3")
    checar(_fmt_dec(405, 2) == "4,05", "formatação decimal")

    print("adição sem vai-um (2000 itens)")
    for _ in range(2000):
        it = gerar_adicao(rng, vai_um=False)
        a, b = map(int, it.enunciado.split(" + "))
        checar(vai_uns(a, b) == 0, f"vai-um indevido em {it.enunciado}")
        checar(a + b == it.valor, f"gabarito errado em {it.enunciado}")

    print("adição com vai-um (1000 itens)")
    for _ in range(1000):
        it = gerar_adicao(rng, vai_um=True)
        a, b = map(int, it.enunciado.split(" + "))
        checar(vai_uns(a, b) >= 1, f"faltou vai-um em {it.enunciado}")

    print("subtração sem empréstimo (2000 itens)")
    for _ in range(2000):
        it = gerar_subtracao(rng, emprestimo=False)
        a, b = map(int, it.enunciado.split(" − "))
        checar(a >= b, f"resultado negativo em {it.enunciado}")
        checar(emprestimos(a, b) == 0, f"empréstimo indevido em {it.enunciado}")
        checar(a - b == it.valor, f"gabarito errado em {it.enunciado}")

    print("divisão exata (2000 itens)")
    for _ in range(2000):
        it = gerar_divisao(rng, resto=False, divisor=(2, 9), digitos_quociente=2)
        a, d = map(int, it.enunciado.split(" ÷ "))
        checar(a % d == 0, f"divisão não exata: {it.enunciado}")
        checar(a // d == it.valor, f"gabarito errado em {it.enunciado}")

    print("divisão com resto (1000 itens)")
    for _ in range(1000):
        it = gerar_divisao(rng, resto=True)
        a, d = map(int, it.enunciado.split(" ÷ "))
        r = it.tags["resto_valor"]
        checar(0 < r < d, f"resto fora da faixa em {it.enunciado}")
        checar(a == it.tags["quociente"] * d + r, f"euclidiana violada em {it.enunciado}")

    print("frações por nível (4 x 500 itens)")
    for nivel in range(4):
        for _ in range(500):
            it = gerar_soma_fracoes(rng, nivel=nivel)
            n1d1, n2d2 = it.enunciado.split(" + ")
            d1 = int(n1d1.split("/")[1])
            d2 = int(n2d2.split("/")[1])
            checar(nivel_denominadores(d1, d2) == nivel,
                   f"nível errado em {it.enunciado} (esperado {nivel})")
            checar(isinstance(it.valor, Fraction), "resposta deveria ser Fraction")
            checar(it.valor < 1, f"resultado impróprio em {it.enunciado}")
            n1 = int(n1d1.split("/")[0])
            n2 = int(n2d2.split("/")[0])
            checar(math.gcd(n1, d1) == 1 and math.gcd(n2, d2) == 1,
                   f"parcela não irredutível em {it.enunciado}")
            checar(Fraction(n1, d1) + Fraction(n2, d2) == it.valor,
                   f"gabarito errado em {it.enunciado}")

    print("subtração de frações (500 itens)")
    for _ in range(500):
        it = gerar_soma_fracoes(rng, nivel=3, subtracao=True)
        checar(it.valor > 0, f"fração negativa em {it.enunciado}")

    print("decimais (1000 itens)")
    for _ in range(1000):
        it = gerar_soma_decimal(rng, casas=(2, 1))
        checar(isinstance(it.valor, Fraction), "decimal deveria ser exato (Fraction)")
        checar("," in it.resposta, f"formato pt-BR ausente em {it.resposta}")
    for _ in range(500):
        it = gerar_soma_decimal(rng, subtracao=True)
        checar(it.valor >= 0, f"decimal negativo em {it.enunciado}")

    print("porcentagem (3 níveis x 500 itens)")
    for nivel in TAXAS:
        for _ in range(500):
            it = gerar_porcentagem(rng, nivel=nivel)
            p, b = it.chave.split(":")[1].split("%")
            checar(int(p) * int(b) % 100 == 0, f"porcentagem não redonda: {it.enunciado}")
            checar(int(p) * int(b) // 100 == it.valor, f"gabarito errado em {it.enunciado}")

    print("expressões discriminantes (1000 itens)")
    for _ in range(1000):
        it = gerar_expressao(rng, n_ops=3)
        nums, ops = _partes_expressao(it.enunciado)
        certo = _avaliar_com_precedencia(nums, ops)
        errado = _avaliar_esquerda_direita(nums, ops)
        checar(certo == it.valor, f"gabarito errado em {it.enunciado}")
        checar(certo != errado, f"expressão não discrimina precedência: {it.enunciado}")
        checar(certo > 0, f"resultado não positivo em {it.enunciado}")

    print("cobertura da tabuada")
    pool = pool_tabuada()
    checar(len(pool) == 36, f"tabuada 2..9 canônica deveria ter 36 fatos, tem {len(pool)}")
    checar(len(pool_tabuada(ordens_distintas=True)) == 64,
           "tabuada 2..9 com as duas ordens deveria ter 64 itens")
    lista = montar_lista([Bloco("tab", pool, n=30)], seed=1)
    checar(len({i.chave for i in lista}) == 30, "houve repetição na amostra sem reposição")
    pares = {tuple(map(int, i.enunciado.split(" × "))) for i in lista}
    checar(not any((b, a) in pares for a, b in pares if a != b),
           "as duas ordens do mesmo fato apareceram na mesma folha")

    print("anti-repetição e progressão")
    lista = montar_lista(
        [
            Bloco("soma", lambda r: gerar_adicao(r, vai_um=False), n=10),
            Bloco("sub", lambda r: gerar_subtracao(r, emprestimo=True), n=10),
        ],
        seed=42,
    )
    checar(len({i.chave for i in lista}) == 20, "chaves repetidas na lista")
    notas = [i.dificuldade for i in lista]
    checar(notas == sorted(notas), "lista não ficou em progressão")

    print("reprodutibilidade pela semente")
    l1 = montar_lista([Bloco("a", lambda r: gerar_adicao(r), n=12)], seed=99)
    l2 = montar_lista([Bloco("a", lambda r: gerar_adicao(r), n=12)], seed=99)
    checar([i.enunciado for i in l1] == [i.enunciado for i in l2],
           "mesma semente produziu listas diferentes")

    print("espaço insuficiente é erro explícito")
    try:
        montar_lista([Bloco("tab", pool_tabuada((2, 3), (2, 3)), n=99)], seed=1)
        checar(False, "deveria ter levantado EspacoInsuficiente")
    except EspacoInsuficiente:
        pass

    print("distratores")
    it = gerar_expressao(rng, n_ops=3)
    ds = distratores(it)
    checar(it.resposta not in ds, "distrator igual à resposta correta")
    checar(len(ds) == len(set(ds)), "distratores repetidos")

    print()
    if falhas:
        print(f"{falhas} falha(s)")
    else:
        print("todos os testes de propriedade passaram")
    return falhas


if __name__ == "__main__":
    if len(sys.argv) > 1 and sys.argv[1] == "demo":
        rng_seed = 2026
        lista = montar_lista(
            [
                Bloco("tabuada", pool_tabuada(), n=6),
                Bloco("soma com vai-um", lambda r: gerar_adicao(r, vai_um=True), n=4),
                Bloco("divisão exata", lambda r: gerar_divisao(r, resto=False), n=4),
                Bloco("frações", lambda r: gerar_soma_fracoes(r, nivel=1), n=3),
                Bloco("expressões", lambda r: gerar_expressao(r, n_ops=3), n=3),
            ],
            seed=rng_seed,
        )
        print(imprimir_lista(lista, "Lista 1 — 6º ano", seed=rng_seed))
    else:
        sys.exit(1 if _autoteste() else 0)
```

### A.5 `evals/evals.json`

```json
{
  "skill_name": "gerador-exercicios-aritmetica",
  "evals": [
    {
      "id": 0,
      "name": "subtracao-emprestimo-php-versoes-por-aluno",
      "prompt": "sou professora do 4º ano e preciso montar uma folha com 20 continhas de subtração pra treinar aquele caso de 'pedir emprestado'. preciso em PHP porque roda no sistema da escola. e cada aluno tem que receber uma versão diferente, mas do mesmo nível de dificuldade, senão um copia do outro. me manda o código",
      "expected_output": "Script PHP que gera subtrações garantindo a>=b e pelo menos um empréstimo, com semente derivada do aluno para versões reprodutíveis e isomorfas, sem repetição na mesma folha, com gabarito.",
      "files": []
    },
    {
      "id": 1,
      "name": "consertar-gerador-random-ruim",
      "prompt": "escrevi esse gerador em python pra minha filha treinar mas tá saindo um lixo: aparece divisão tipo 7 / 3 = 2.3333, subtração dando negativo, e às vezes a mesma conta repete 3 vezes na mesma lista. como eu conserto?\n\nimport random\nfor i in range(20):\n    a = random.randint(1, 100)\n    b = random.randint(1, 100)\n    op = random.choice(['+', '-', '*', '/'])\n    print(f'{a} {op} {b} = ?')",
      "expected_output": "Diagnóstico dos três problemas por causa raiz (operandos sorteados em vez de resultado construído, falta de invariantes, falta de deduplicação) e um gerador corrigido em Python com divisão construída como a=q*d, subtração com a>=b, dedupe por chave canônica e gabarito exato.",
      "files": []
    },
    {
      "id": 2,
      "name": "expressoes-numericas-com-parenteses-30-listas",
      "prompt": "preciso de um gerador em python de expressões numéricas pro 6º ano — com as quatro operações e parênteses, resultado inteiro, e gabarito. tem que dar pra imprimir 30 listas diferentes sem repetir exercício entre elas",
      "expected_output": "Gerador que monta a expressão como árvore, valida cada nó intermediário (divisão exata, sem negativos), garante que os parênteses e a precedência sejam discriminantes, deduplica entre as 30 listas e imprime gabarito exato.",
      "files": []
    }
  ]
}
```

---

## Apêndice B — Programas produzidos nos testes

Os seis programas abaixo foram escritos pelos agentes durante a avaliação. Os três
primeiros são as versões **com a skill**; os três seguintes são os **baselines**, que
servem de controle e mostram concretamente onde a diferença aparece.

### B.1 Caso 0, com a skill — `gerador_subtracao.php`

Subtração com empréstimo, folhas isomorfas por aluno. Aprovado em 7/7.

```php
<?php
declare(strict_types=1);

/**
 * Gerador de folhas de subtração com reagrupamento ("pedir emprestado") — 4º ano.
 *
 * IDEIA CENTRAL
 * -------------
 * O gerador NÃO sorteia os operandos. Ele sorteia dentro de um conjunto já
 * restrito: para cada exercício está fixado, de antemão, EM QUAIS POSIÇÕES vai
 * haver empréstimo. Os números são construídos dígito a dígito para produzir
 * exatamente esse padrão.
 *
 * Consequência prática: todos os alunos recebem números diferentes com o MESMO
 * perfil de dificuldade, item a item (versões isomorfas).
 *
 * Definição matemática usada:
 *   há empréstimo na posição k da conta a - b  <=>  (a mod 10^k) < (b mod 10^k)
 *
 * Uso:
 *   php gerador_subtracao.php --alunos="Ana,Bruno,Carla"
 *   php gerador_subtracao.php --arquivo=alunos.txt --semente=2026 --formato=html > folhas.html
 *   php gerador_subtracao.php --teste          (teste de propriedade, 20.000 itens)
 */

// ===========================================================================
// 0. Aleatoriedade reprodutível
// ===========================================================================
// random_int() NÃO aceita semente (é criptográfico) — com ele a folha de hoje
// não pode ser reimpressa amanhã. Usamos Mt19937 com semente explícita.
// A classe abaixo funciona no PHP 8.2+ e cai para mt_srand/mt_rand no PHP 7.1–8.1.

final class Rng
{
    private ?object $randomizer = null;

    public function __construct(public readonly int $semente)
    {
        if (class_exists('\Random\Randomizer')) {
            $this->randomizer = new \Random\Randomizer(new \Random\Engine\Mt19937($semente));
        } else {
            mt_srand($semente);   // estado global: só use se o PHP for antigo
        }
    }

    public function inteiro(int $min, int $max): int
    {
        return $this->randomizer ? $this->randomizer->getInt($min, $max) : mt_rand($min, $max);
    }

    /** Escolhe um elemento de uma lista indexada. */
    public function escolher(array $lista): mixed
    {
        return $lista[$this->inteiro(0, count($lista) - 1)];
    }
}

/** Semente estável por aluno: mesma turma + mesmo aluno => mesma folha, sempre. */
function sementeDoAluno(int $sementeBase, string $aluno): int
{
    return (int) (crc32($sementeBase . '|' . mb_strtolower(trim($aluno))) % 2147483647);
}

// ===========================================================================
// 1. Predicados (camada 2 — dificuldade) e nota
// ===========================================================================

function digitos(int $n): int
{
    return strlen((string) abs($n));
}

function digito(int $n, int $k): int
{
    return intdiv(abs($n), 10 ** $k) % 10;
}

/** Posições (k >= 1) que exigem empréstimo em a - b. */
function posicoesEmprestimo(int $a, int $b): array
{
    $pos = [];
    $n = max(digitos($a), digitos($b));
    for ($k = 1; $k <= $n; $k++) {
        if (($a % 10 ** $k) < ($b % 10 ** $k)) {
            $pos[] = $k;
        }
    }
    return $pos;
}

/** Empréstimos em posições consecutivas — o caso 500 - 237, que "cai em cascata". */
function emprestimoEmCascata(int $a, int $b): bool
{
    $pos = posicoesEmprestimo($a, $b);
    foreach ($pos as $k) {
        if (in_array($k + 1, $pos, true)) {
            return true;
        }
    }
    return false;
}

function ehRedondo(int $n): bool
{
    return $n !== 0 && $n % 10 === 0;
}

/** Zero numa posição interna do minuendo (o 0 de 402 - 137): eixo próprio de dificuldade. */
function zeroInternoNoMinuendo(int $a): bool
{
    for ($k = 1; $k < digitos($a) - 1; $k++) {
        if (digito($a, $k) === 0) {
            return true;
        }
    }
    return false;
}

/**
 * Nota de dificuldade. Os pesos são um ponto de partida, não uma verdade —
 * ajuste-os se discordar. O valor está em (1) ordenar a lista em progressão,
 * (2) comparar folhas entre si, (3) provar que as versões A/B são equivalentes.
 */
function notaDificuldade(int $a, int $b): float
{
    $nota = 1.0 * (max(digitos($a), digitos($b)) - 1)
          + 2.0 * count(posicoesEmprestimo($a, $b))
          + 2.5 * (emprestimoEmCascata($a, $b) ? 1 : 0)
          + 1.5 * (zeroInternoNoMinuendo($a) ? 1 : 0)
          - 1.5 * ((ehRedondo($a) || ehRedondo($b)) ? 1 : 0);
    return round(max(0.0, $nota), 2);
}

// ===========================================================================
// 2. Perfis: o "molde" de cada exercício
// ===========================================================================
// Um perfil descreve a dificuldade sem descrever os números:
//   nA           — quantidade de dígitos do minuendo (o número de cima)
//   nB           — quantidade de dígitos do subtraendo (o de baixo)
//   emp          — posições onde HÁ empréstimo (1 = unidade, 2 = dezena)
//   zeroInterno  — força um zero no meio do minuendo (402 - 137), o caso em que
//                  o aluno precisa "pedir emprestado de longe"
//
// Empréstimo em cascata (posições consecutivas) NÃO é um parâmetro: ele decorre
// de emp = [1, 2]. O zero interno é um eixo à parte, e é o mais difícil de todos.
//
// A folha inteira é uma sequência fixa de perfis. Trocar o aluno troca os
// números; NUNCA troca os perfis. É isso que garante "mesmo nível para todos".

const PERFIS = [
    'A' => ['nA' => 2, 'nB' => 2, 'emp' => [1],    'zeroInterno' => false, 'rot' => '2 dígitos, empréstimo na unidade'],
    'B' => ['nA' => 3, 'nB' => 2, 'emp' => [1],    'zeroInterno' => false, 'rot' => '3 - 2 dígitos, empréstimo na unidade'],
    'C' => ['nA' => 3, 'nB' => 3, 'emp' => [1],    'zeroInterno' => false, 'rot' => '3 dígitos, empréstimo na unidade'],
    'D' => ['nA' => 3, 'nB' => 3, 'emp' => [2],    'zeroInterno' => false, 'rot' => '3 dígitos, empréstimo só na dezena'],
    'E' => ['nA' => 3, 'nB' => 3, 'emp' => [1, 2], 'zeroInterno' => false, 'rot' => '3 dígitos, dois empréstimos (cascata)'],
    'F' => ['nA' => 3, 'nB' => 3, 'emp' => [1, 2], 'zeroInterno' => true,  'rot' => '3 dígitos, zero no meio do minuendo'],
];

/** Quantos itens de cada perfil numa folha de 20. Ordem = progressão de dificuldade. */
const PLANO_PADRAO = ['A' => 4, 'B' => 4, 'C' => 3, 'D' => 3, 'E' => 4, 'F' => 2];

/** Distribui $n itens entre os perfis mantendo a proporção do plano padrão. */
function montarPlano(int $n): array
{
    $total = array_sum(PLANO_PADRAO);
    $plano = [];
    $restos = [];
    $soma = 0;
    foreach (PLANO_PADRAO as $chave => $qtd) {
        $exato = $qtd * $n / $total;
        $plano[$chave] = (int) floor($exato);
        $restos[$chave] = $exato - $plano[$chave];
        $soma += $plano[$chave];
    }
    arsort($restos);                       // maiores restos recebem as sobras
    foreach (array_keys($restos) as $chave) {
        if ($soma >= $n) {
            break;
        }
        $plano[$chave]++;
        $soma++;
    }
    return $plano;
}

// ===========================================================================
// 3. Construção direta: dígito a dígito, com o padrão de empréstimo imposto
// ===========================================================================
/**
 * Em vez de sortear a e b e torcer para dar certo, sorteamos o SUBTRAENDO (b) e
 * a RESPOSTA (r), dígito a dígito, e fazemos a = b + r.
 *
 * Por quê: "empréstimo na posição k de a - b" é exatamente "vai-um na posição
 * k-1 de b + r". Controlando os vai-uns da soma, controlamos os empréstimos da
 * subtração — por construção, sem tentativa e erro, e a >= b sempre.
 *
 * Em cada posição i enumeramos TODOS os pares de dígitos (b_i, r_i) compatíveis
 * com o vai-um exigido e sorteamos um. Enumerar e amostrar, no nível do dígito.
 */
function construirSubtracao(Rng $rng, array $perfil): array
{
    $nA = $perfil['nA'];
    $nB = $perfil['nB'];
    $temEmp = array_flip($perfil['emp']);     // posições com empréstimo
    $zeroInterno = $perfil['zeroInterno'];

    for ($tentativa = 0; $tentativa < 300; $tentativa++) {
        $a = 0;
        $b = 0;
        $r = 0;
        $falhou = false;

        for ($i = 0; $i < $nA; $i++) {
            $entra = isset($temEmp[$i]) ? 1 : 0;        // vai-um que chega nesta posição
            $sai   = isset($temEmp[$i + 1]) ? 1 : 0;    // vai-um que deve sair daqui

            // faixa do dígito do subtraendo nesta posição
            if ($i >= $nB) {
                $bMin = $bMax = 0;                      // b tem menos dígitos que a
            } else {
                $bMin = ($i === $nB - 1) ? 1 : 0;       // dígito mais alto de b não é zero
                $bMax = 9;
            }
            if ($i === 0) {
                $bMin = max($bMin, 1);                  // anti-trivialidade: b não termina em 0
            }

            $pares = [];
            for ($db = $bMin; $db <= $bMax; $db++) {
                for ($dr = 0; $dr <= 9; $dr++) {
                    $soma = $db + $dr + $entra;
                    if ($sai === 1 ? $soma < 10 : $soma >= 10) {
                        continue;                        // vai-um diferente do exigido
                    }
                    $da = $soma % 10;                    // dígito do minuendo
                    if ($i === $nA - 1 && $da === 0) {
                        continue;                        // minuendo precisa ter nA dígitos
                    }
                    if ($i > 0 && $i < $nA - 1) {
                        // dígito interno do minuendo: 0 só quando o perfil pede
                        if ($zeroInterno !== ($da === 0)) {
                            continue;
                        }
                    }
                    $pares[] = [$db, $dr];
                }
            }

            if ($pares === []) {
                $falhou = true;
                break;
            }
            [$db, $dr] = $rng->escolher($pares);
            $a += (($db + $dr + $entra) % 10) * 10 ** $i;
            $b += $db * 10 ** $i;
            $r += $dr * 10 ** $i;
        }

        if ($falhou) {
            continue;
        }
        if ($r < 10) {
            continue;   // diferença muito pequena: o aluno conta nos dedos, não arma a conta
        }
        if (ehRedondo($a) || ehRedondo($b)) {
            continue;   // operando redondo derruba a dificuldade
        }

        verificarItem($a, $b, $r, $perfil);
        return ['a' => $a, 'b' => $b, 'r' => $r, 'nota' => notaDificuldade($a, $b)];
    }

    throw new RuntimeException('não consegui construir item para o perfil ' . json_encode($perfil));
}

/** O perfil já diz se haverá cascata: basta ter duas posições consecutivas em emp. */
function cascataEsperada(array $emp): bool
{
    foreach ($emp as $k) {
        if (in_array($k + 1, $emp, true)) {
            return true;
        }
    }
    return false;
}

/** Invariantes conferidas no ato da geração: erro de conteúdo vira falha imediata. */
function verificarItem(int $a, int $b, int $r, array $perfil): void
{
    $erro = null;
    if ($a < $b) {
        $erro = "resultado negativo em $a - $b";
    } elseif ($a - $b !== $r) {
        $erro = "gabarito errado em $a - $b (disse $r)";
    } elseif (posicoesEmprestimo($a, $b) !== $perfil['emp']) {
        $erro = "padrão de empréstimo diferente do perfil em $a - $b";
    } elseif (zeroInternoNoMinuendo($a) !== $perfil['zeroInterno']) {
        $erro = "zero interno diferente do perfil em $a - $b";
    } elseif (emprestimoEmCascata($a, $b) !== cascataEsperada($perfil['emp'])) {
        $erro = "cascata inesperada em $a - $b";
    } elseif (digitos($a) !== $perfil['nA'] || digitos($b) !== $perfil['nB']) {
        $erro = "quantidade de dígitos fora do perfil em $a - $b";
    }
    if ($erro !== null) {
        throw new LogicException($erro);
    }
}

// ===========================================================================
// 4. A folha (camada 3 — a lista, não o item)
// ===========================================================================

function gerarFolha(string $aluno, int $sementeBase, int $quantidade = 20): array
{
    $semente = sementeDoAluno($sementeBase, $aluno);
    $rng = new Rng($semente);

    $plano = montarPlano($quantidade);
    $itens = [];
    $vistos = [];                                  // anti-repetição dentro da folha

    foreach ($plano as $chave => $qtd) {
        $perfil = PERFIS[$chave];
        for ($i = 0; $i < $qtd; $i++) {
            for ($t = 0; $t < 200; $t++) {
                $item = construirSubtracao($rng, $perfil);
                $canonica = $item['a'] . '-' . $item['b'];
                if (isset($vistos[$canonica])) {
                    continue;                      // repetiu: sorteia outro
                }
                $vistos[$canonica] = true;
                $item['perfil'] = $chave;
                $item['ordem'] = count($itens);        // desempate estável na ordenação
                $itens[] = $item;
                continue 2;
            }
            throw new RuntimeException("perfil $chave esgotou as combinações distintas");
        }
    }

    // Progressão crescente: conteúdo novo se treina em bloco, do mais fácil ao
    // mais difícil. Para uma folha de revisão, comente a linha abaixo (itens
    // intercalados retêm melhor, embora o desempenho durante o treino caia).
    // O desempate por 'ordem' mantém a sequência igual em qualquer versão do PHP
    // (usort só passou a ser estável no PHP 8.0) — assim a posição 7 é o mesmo
    // tipo de exercício para todos os alunos, não só a mesma nota.
    usort($itens, fn(array $x, array $y) => [$x['nota'], $x['ordem']] <=> [$y['nota'], $y['ordem']]);

    return [
        'aluno'    => $aluno,
        'semente'  => $semente,
        'itens'    => $itens,
        'total'    => round(array_sum(array_column($itens, 'nota')), 2),
        'perfil'   => array_column($itens, 'nota'),   // assinatura de dificuldade da folha
    ];
}

// ===========================================================================
// 5. Saída
// ===========================================================================

function folhaTexto(array $folha, int $colunas = 4): string
{
    $larg = max(array_map(fn(array $i) => digitos($i['a']), $folha['itens']));
    $out = str_repeat('=', 74) . "\n";
    $out .= "SUBTRAÇÃO COM REAGRUPAMENTO (\"pedir emprestado\") — 4º ano\n";
    $out .= 'Aluno(a): ' . $folha['aluno'] . str_repeat(' ', max(1, 40 - mb_strlen($folha['aluno'])))
          . "Data: ___/___/______\n";
    $out .= str_repeat('=', 74) . "\n\n";
    $out .= "Arme e efetue. Confira cada conta pela prova real (resposta + de baixo = de cima).\n\n";

    $itens = $folha['itens'];
    $vao = str_repeat(' ', 7);                       // espaço entre uma conta e a seguinte
    for ($linha = 0; $linha < count($itens); $linha += $colunas) {
        $l = ['', '', '', ''];
        for ($c = 0; $c < $colunas && $linha + $c < count($itens); $c++) {
            $i = $itens[$linha + $c];
            $n = $linha + $c + 1;
            $l[0] .= str_pad(sprintf('%2d)', $n), $larg + 3) . $vao;
            $l[1] .= '   ' . str_pad((string) $i['a'], $larg, ' ', STR_PAD_LEFT) . $vao;
            $l[2] .= ' - ' . str_pad((string) $i['b'], $larg, ' ', STR_PAD_LEFT) . $vao;
            $l[3] .= ' ' . str_repeat('_', $larg + 2) . $vao;
        }
        $out .= implode("\n", array_map('rtrim', $l)) . "\n\n\n";
    }

    $out .= sprintf(
        "\n(versão %s · dificuldade total %.1f · para reimprimir esta mesma folha use a semente %d)\n",
        substr((string) $folha['semente'], -6),
        $folha['total'],
        $folha['semente']
    );
    return $out;
}

function gabaritoTexto(array $folha, int $colunas = 5): string
{
    $out = "\n" . str_repeat('-', 74) . "\n";
    $out .= 'GABARITO — ' . $folha['aluno'] . ' (versão ' . substr((string) $folha['semente'], -6) . ")\n";
    $out .= str_repeat('-', 74) . "\n";
    foreach ($folha['itens'] as $k => $i) {
        $out .= str_pad(sprintf('%2d) %d - %d = %d', $k + 1, $i['a'], $i['b'], $i['r']), 26);
        if (($k + 1) % $colunas === 0) {
            $out .= "\n";
        }
    }
    return rtrim($out) . "\n";
}

function folhaHtml(array $folha): string
{
    $h = fn(string $s): string => htmlspecialchars($s, ENT_QUOTES, 'UTF-8');
    $out = '<section class="folha"><header><h1>Subtração com reagrupamento — 4º ano</h1>'
         . '<p class="ident">Aluno(a): <span class="linha">' . $h($folha['aluno']) . '</span>'
         . ' &nbsp; Data: <span class="linha">___/___/______</span></p>'
         . '<p class="instr">Arme e efetue. Confira pela prova real.</p></header><ol class="contas">';
    foreach ($folha['itens'] as $i) {
        $out .= '<li><table><tr><td class="op"></td><td>' . $i['a'] . '</td></tr>'
              . '<tr class="baixo"><td class="op">&minus;</td><td>' . $i['b'] . '</td></tr></table>'
              . '<div class="espaco"></div></li>';
    }
    $out .= '</ol><footer>versão ' . substr((string) $folha['semente'], -6)
          . ' · dificuldade ' . $folha['total'] . ' · semente ' . $folha['semente'] . '</footer></section>';
    return $out;
}

function documentoHtml(array $folhas, bool $comGabarito = true): string
{
    $css = <<<CSS
    body{font-family:"DejaVu Sans",Arial,sans-serif;margin:0;color:#111}
    .folha{page-break-after:always;padding:18mm 14mm}
    h1{font-size:15pt;margin:0 0 6px}
    .ident{font-size:11pt;margin:0 0 4px}.linha{border-bottom:1px solid #000;padding:0 40px 0 4px}
    .instr{font-size:10pt;color:#444;margin:0 0 14px}
    ol.contas{list-style:none;padding:0;margin:0;display:grid;grid-template-columns:repeat(4,1fr);gap:10mm 6mm;counter-reset:c}
    ol.contas li{counter-increment:c}
    ol.contas li::before{content:counter(c) ")";font-size:10pt;color:#444}
    table{border-collapse:collapse;margin:2px 0 0 6px;font-size:16pt;font-family:"DejaVu Sans Mono",monospace}
    td{text-align:right;padding:0 2px}.op{width:1.2em}
    tr.baixo td{border-bottom:2px solid #000;padding-bottom:2px}
    .espaco{height:26px;margin-left:6px;border-bottom:0}
    footer{margin-top:16mm;font-size:8pt;color:#777}
    .gab{padding:14mm;font-size:10pt}
    .gab h2{font-size:12pt}.gab ul{columns:4;list-style:none;padding:0}
    @media print{.folha{padding:10mm}}
    CSS;

    $out = "<!doctype html><html lang=\"pt-BR\"><meta charset=\"utf-8\">"
         . "<title>Folhas de subtração</title><style>$css</style><body>";
    foreach ($folhas as $f) {
        $out .= folhaHtml($f);
    }
    if ($comGabarito) {
        $out .= '<section class="gab">';
        foreach ($folhas as $f) {
            $out .= '<h2>Gabarito — ' . htmlspecialchars($f['aluno'], ENT_QUOTES, 'UTF-8')
                  . ' (versão ' . substr((string) $f['semente'], -6) . ')</h2><ul>';
            foreach ($f['itens'] as $k => $i) {
                $out .= '<li>' . ($k + 1) . ') ' . $i['a'] . ' &minus; ' . $i['b'] . ' = <b>' . $i['r'] . '</b></li>';
            }
            $out .= '</ul>';
        }
        $out .= '</section>';
    }
    return $out . '</body></html>';
}

// ===========================================================================
// 6. Teste de propriedade — rode antes de imprimir a prova
// ===========================================================================

function testeDePropriedade(int $porPerfil = 3000): int
{
    $falhas = 0;
    $rng = new Rng(20260726);

    foreach (PERFIS as $chave => $perfil) {
        for ($i = 0; $i < $porPerfil; $i++) {
            try {
                $it = construirSubtracao($rng, $perfil);      // já valida as invariantes
                if ($it['r'] < 10 || ehRedondo($it['a']) || ehRedondo($it['b'])) {
                    throw new LogicException("item trivial: {$it['a']} - {$it['b']}");
                }
                if (count(posicoesEmprestimo($it['a'], $it['b'])) === 0) {
                    throw new LogicException("sem empréstimo nenhum: {$it['a']} - {$it['b']}");
                }
            } catch (Throwable $e) {
                $falhas++;
                if ($falhas <= 5) {
                    fwrite(STDERR, "FALHA [$chave] " . $e->getMessage() . "\n");
                }
            }
        }
        echo "perfil $chave: $porPerfil itens conferidos ({$perfil['rot']})\n";
    }

    // Isomorfia: alunos diferentes, mesma assinatura de dificuldade item a item.
    $alunos = ['Ana', 'Bruno', 'Carla', 'Daniel', 'Eduarda', 'Felipe', 'Gabriela', 'Hugo'];
    $folhas = array_map(fn($a) => gerarFolha($a, 2026, 20), $alunos);
    $ref = $folhas[0]['perfil'];
    $refTipos = array_column($folhas[0]['itens'], 'perfil');
    foreach ($folhas as $f) {
        if ($f['perfil'] !== $ref) {
            $falhas++;
            echo "FALHA: folha de {$f['aluno']} tem perfil de dificuldade diferente\n";
        }
        if (array_column($f['itens'], 'perfil') !== $refTipos) {
            $falhas++;
            echo "FALHA: folha de {$f['aluno']} tem os tipos em outra ordem\n";
        }
        if (count($f['itens']) !== 20) {
            $falhas++;
            echo "FALHA: folha de {$f['aluno']} não tem 20 itens\n";
        }
        if (count(array_unique(array_map(fn($i) => $i['a'] . '-' . $i['b'], $f['itens']))) !== 20) {
            $falhas++;
            echo "FALHA: folha de {$f['aluno']} tem conta repetida\n";
        }
    }
    echo 'isomorfia: ' . count($alunos) . " folhas com assinatura de dificuldade idêntica ("
       . implode(', ', array_map(fn($n) => (string) $n, $ref)) . ")\n";

    // Sobreposição entre alunos: quantas contas se repetem de uma folha para outra.
    $iguais = 0;
    $pares = 0;
    for ($x = 0; $x < count($folhas); $x++) {
        for ($y = $x + 1; $y < count($folhas); $y++) {
            $cx = array_map(fn($i) => $i['a'] . '-' . $i['b'], $folhas[$x]['itens']);
            $cy = array_map(fn($i) => $i['a'] . '-' . $i['b'], $folhas[$y]['itens']);
            $iguais += count(array_intersect($cx, $cy));
            $pares++;
        }
    }
    printf("sobreposição entre alunos: %.2f contas iguais por par de folhas (de 20)\n", $iguais / max(1, $pares));

    // Reprodutibilidade: mesma semente, mesma folha.
    if (gerarFolha('Ana', 2026)['itens'] !== gerarFolha('Ana', 2026)['itens']) {
        $falhas++;
        echo "FALHA: mesma semente gerou folhas diferentes\n";
    } else {
        echo "reprodutibilidade: mesma semente => mesma folha\n";
    }

    echo $falhas === 0
        ? "\nTODOS OS TESTES PASSARAM (" . (count(PERFIS) * $porPerfil) . " itens verificados)\n"
        : "\n$falhas FALHA(S)\n";
    return $falhas === 0 ? 0 : 1;
}

// ===========================================================================
// 7. Linha de comando
// ===========================================================================

function principal(array $argv): int
{
    $opts = [];
    foreach (array_slice($argv, 1) as $arg) {
        if (preg_match('/^--([a-z-]+)(?:=(.*))?$/', $arg, $m)) {
            $opts[$m[1]] = $m[2] ?? '1';
        }
    }

    if (isset($opts['teste'])) {
        return testeDePropriedade((int) ($opts['itens'] ?? 3000));
    }

    if (isset($opts['ajuda']) || isset($opts['help'])) {
        echo "Uso:\n"
           . "  php gerador_subtracao.php --alunos=\"Ana,Bruno\" [--semente=2026] [--itens=20] [--formato=txt|html] [--sem-gabarito]\n"
           . "  php gerador_subtracao.php --arquivo=alunos.txt --formato=html > folhas.html\n"
           . "  php gerador_subtracao.php --teste\n";
        return 0;
    }

    $alunos = [];
    if (isset($opts['arquivo'])) {
        $linhas = @file($opts['arquivo'], FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
        if ($linhas === false) {
            fwrite(STDERR, "não consegui ler {$opts['arquivo']}\n");
            return 1;
        }
        $alunos = array_map('trim', $linhas);
    } elseif (isset($opts['alunos'])) {
        $alunos = array_filter(array_map('trim', explode(',', $opts['alunos'])));
    } else {
        $alunos = ['Ana Beatriz', 'Bruno Carvalho', 'Carla Dias', 'Daniel Esteves',
                   'Eduarda Farias', 'Felipe Gomes', 'Gabriela Horta', 'Hugo Ivo'];
    }

    $semente   = (int) ($opts['semente'] ?? 2026);
    $itens     = (int) ($opts['itens'] ?? 20);
    $formato   = $opts['formato'] ?? 'txt';
    $gabarito  = !isset($opts['sem-gabarito']);

    $folhas = array_map(fn(string $a) => gerarFolha($a, $semente, $itens), $alunos);

    if ($formato === 'html') {
        echo documentoHtml($folhas, $gabarito);
        return 0;
    }

    foreach ($folhas as $f) {
        echo folhaTexto($f);
        if ($gabarito) {
            echo gabaritoTexto($f);
        }
        echo "\n\f\n";     // quebra de página
    }
    return 0;
}

if (PHP_SAPI === 'cli' && isset($argv) && realpath($argv[0]) === realpath(__FILE__)) {
    exit(principal($argv));
}
```

### B.2 Caso 1, com a skill — `gerador.py`

Reescrita do gerador aleatório ruim. Aprovado em 6/7 (falhou na chave canônica da
multiplicação — o defeito 1 da seção 8).

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Gerador de listas de exercícios de aritmética — versão corrigida.

O problema do script original não era usar sorteio; era sortear OS OPERANDOS.
Aqui o sorteio acontece sempre dentro de um conjunto já restrito, ou o
resultado é escolhido primeiro e os operandos derivados dele.

Três camadas, na ordem em que importam:

  1. VALIDADE     — a conta precisa existir: a >= b na subtração, d | a na divisão
  2. DIFICULDADE  — "vai-um", "empréstimo" viram predicados, e viram uma nota
  3. DISTRIBUIÇÃO — cobertura da tabuada, anti-repetição, progressão, semente

Uso:
    python3 gerador.py                      # 20 itens, 4º ano, semente do dia
    python3 gerador.py --n 30 --ano 5 --seed 2026
    python3 gerador.py --seed 2026 --sem-gabarito > lista.txt
    python3 gerador.py --teste              # teste de propriedade (10,5 mil itens)

Sem dependências externas. Só a biblioteca padrão do Python 3.9+.
"""

from __future__ import annotations

import argparse
import datetime
import math
import random
import sys
from dataclasses import dataclass, field
from typing import Callable, Sequence

# ===========================================================================
# Item
# ===========================================================================


@dataclass
class Item:
    """Um exercício. `valor` é a resposta exata (int), nunca float."""

    enunciado: str
    resposta: str
    valor: int
    tags: dict = field(default_factory=dict)
    chave: str = ""          # chave canônica usada para não repetir

    def __post_init__(self):
        if not self.chave:
            self.chave = self.enunciado

    @property
    def dificuldade(self) -> float:
        return calcular_dificuldade(self.tags)


class EspacoInsuficiente(RuntimeError):
    """As restrições pedidas não produzem itens suficientes.

    Existir explicitamente é o ponto: um gerador que desiste em silêncio
    devolve lista curta e o problema só aparece na hora de imprimir.
    """


# ===========================================================================
# Camada 2 — predicados de dificuldade
# ===========================================================================


def digitos(n: int) -> int:
    return len(str(abs(int(n))))


def digito(n: int, k: int) -> int:
    """Dígito na posição k (k=0 é a unidade)."""
    return (abs(n) // 10**k) % 10


def vai_uns(a: int, b: int) -> int:
    """Quantas posições geram transporte ('vai-um') na soma a + b.

    Há transporte na posição k quando a soma dos k dígitos menos
    significativos alcança 10^k. É o mesmo fenômeno que a criança encontra ao
    armar a conta, escrito como aritmética modular.
    """
    return sum(
        1
        for k in range(1, max(digitos(a), digitos(b)) + 1)
        if (a % 10**k) + (b % 10**k) >= 10**k
    )


def emprestimos(a: int, b: int) -> int:
    """Quantas posições exigem empréstimo na subtração a - b."""
    return sum(
        1
        for k in range(1, max(digitos(a), digitos(b)) + 1)
        if (a % 10**k) < (b % 10**k)
    )


def emprestimo_em_cascata(a: int, b: int) -> bool:
    """Empréstimos em posições consecutivas — o caso 500 − 237."""
    pos = [
        k
        for k in range(1, max(digitos(a), digitos(b)) + 1)
        if (a % 10**k) < (b % 10**k)
    ]
    return any(k + 1 in pos for k in pos)


def eh_redondo(n: int) -> bool:
    return n % 10 == 0 and n != 0


PESOS = {
    "digitos": 1.0,
    "vai_uns": 1.5,
    "emprestimos": 2.0,
    "cascata": 2.5,
    "digitos_multiplicador": 2.0,
    "resto": 1.5,
    "zero_no_quociente": 2.0,
    "operando_redondo": -1.5,
}


def calcular_dificuldade(tags: dict) -> float:
    """Nota comparável entre itens.

    Os pesos são ponto de partida, não verdade. O valor está em três usos:
    ordenar a lista em progressão, comparar a lista desta semana com a da
    semana passada, e gerar versões diferentes com o mesmo perfil.
    """
    nota = 0.0
    nota += PESOS["digitos"] * max(0, tags.get("digitos", 1) - 1)
    nota += PESOS["vai_uns"] * tags.get("vai_uns", 0)
    nota += PESOS["emprestimos"] * tags.get("emprestimos", 0)
    nota += PESOS["cascata"] * bool(tags.get("cascata"))
    nota += PESOS["digitos_multiplicador"] * max(
        0, tags.get("digitos_multiplicador", 1) - 1
    )
    nota += PESOS["resto"] * bool(tags.get("resto"))
    nota += PESOS["zero_no_quociente"] * bool(tags.get("zero_no_quociente"))
    nota += PESOS["operando_redondo"] * bool(tags.get("operando_redondo"))
    return round(max(0.0, nota), 2)


# ===========================================================================
# Camada 3 — amostragem
# ===========================================================================


def amostrar_sem_reposicao(candidatos: Sequence, n: int, rng: random.Random) -> list:
    """Amostra n itens. Se n > len(candidatos), repete CICLOS COMPLETOS
    embaralhados, para que todo item apareça o mesmo número de vezes — ao
    contrário de sortear com reposição, que repete uns e deixa outros de fora.
    """
    if not candidatos:
        raise EspacoInsuficiente("nenhum candidato satisfaz as restrições")
    escolhidos: list = []
    while len(escolhidos) < n:
        ciclo = list(candidatos)
        rng.shuffle(ciclo)
        escolhidos.extend(ciclo[: n - len(escolhidos)])
    return escolhidos


def _tentar(fn: Callable[[], object], tentativas: int, descricao: str):
    """Rejeição SEMPRE com limite e erro explícito. Um gerador por rejeição com
    restrições impossíveis trava em silêncio — e isso aparece só ao imprimir."""
    for _ in range(tentativas):
        r = fn()
        if r is not None:
            return r
    raise EspacoInsuficiente(
        f"{tentativas} tentativas sem sucesso para {descricao}: "
        "as restrições provavelmente são incompatíveis"
    )


def _item_binario(a: int, b: int, simbolo: str, valor: int, tags: dict) -> Item:
    """A chave canônica é o que impede a repetição. Para + e ×, 3+8 e 8+3 são o
    MESMO fato: ordenar o par antes de guardar evita as duas na mesma folha."""
    comutativa = simbolo in ("+", "×")
    chave = f"{min(a, b)}{simbolo}{max(a, b)}" if comutativa else f"{a}{simbolo}{b}"
    return Item(f"{a} {simbolo} {b}", str(valor), valor, tags, chave)


# ===========================================================================
# Geradores — um por operação, cada um com sua invariante
# ===========================================================================


def construir_soma_sem_vai_um(rng: random.Random, ndig: int = 2) -> tuple[int, int]:
    """Construção direta: escolhe os dígitos posição a posição com soma <= 9.
    Custo constante e nunca falha — melhor que sortear e torcer."""
    a = b = 0
    for pos in range(ndig):
        lider = pos == ndig - 1
        da = rng.randint(1, 8) if lider else rng.randint(0, 9)
        db = rng.randint(1, 9 - da) if lider else rng.randint(0, 9 - da)
        a += da * 10**pos
        b += db * 10**pos
    return a, b


def gerar_adicao(
    rng: random.Random,
    faixa: tuple[int, int] = (11, 99),
    vai_um: bool | int | None = None,
) -> Item:
    """vai_um: None indiferente | False nenhum | True pelo menos um | int exato.

    Anti-trivialidade: nada de n + 0 nem de a == b (a criança usa 'dobro' e não
    treina o algoritmo).
    """
    if vai_um is False:
        a, b = construir_soma_sem_vai_um(rng, digitos(faixa[1]))
    else:

        def tentativa():
            x, y = rng.randint(*faixa), rng.randint(*faixa)
            if x == 0 or y == 0 or x == y:
                return None
            c = vai_uns(x, y)
            if vai_um is True and c < 1:
                return None
            if isinstance(vai_um, int) and not isinstance(vai_um, bool) and c != vai_um:
                return None
            return (x, y)

        a, b = _tentar(tentativa, 500, f"adição com vai_um={vai_um}")

    tags = {
        "op": "+",
        "digitos": max(digitos(a), digitos(b)),
        "vai_uns": vai_uns(a, b),
        "operando_redondo": eh_redondo(a) or eh_redondo(b),
    }
    return _item_binario(a, b, "+", a + b, tags)


def gerar_subtracao(
    rng: random.Random,
    minuendo_max: int = 99,
    diferenca: tuple[int, int] = (5, 89),
    emprestimo: bool | int | None = None,
    cascata: bool | None = None,
) -> Item:
    """CORREÇÃO DO RESULTADO NEGATIVO — e sem enviesar a lista.

    Sorteia a DIFERENÇA r e o subtraendo b, e faz a = b + r. Assim a >= b por
    construção, e o resultado cai na faixa que você pediu.

    O atalho comum (sortear a e b e trocar quando a < b) também evita o
    negativo, mas concentra os itens em torno de a ≈ b: a lista fica cheia de
    'diferença pequena', que a criança resolve contando em vez de calculando.
    """

    def tentativa():
        r = rng.randint(*diferenca)
        if minuendo_max - r < 2:
            return None
        b = rng.randint(2, minuendo_max - r)   # b >= 2 exclui n − 0 e n − 1
        a = b + r
        e = emprestimos(a, b)
        if emprestimo is False and e:
            return None
        if emprestimo is True and not e:
            return None
        if isinstance(emprestimo, int) and not isinstance(emprestimo, bool) and e != emprestimo:
            return None
        if cascata is not None and emprestimo_em_cascata(a, b) is not cascata:
            return None
        return (a, b)

    a, b = _tentar(tentativa, 800, f"subtração com emprestimo={emprestimo}")
    assert a >= b, "invariante da subtração em ℕ violada"

    tags = {
        "op": "−",
        "digitos": digitos(a),
        "emprestimos": emprestimos(a, b),
        "cascata": emprestimo_em_cascata(a, b),
        "operando_redondo": eh_redondo(b),
    }
    return _item_binario(a, b, "−", a - b, tags)


def pool_tabuada(
    faixa_a: tuple[int, int] = (2, 9),
    faixa_b: tuple[int, int] = (2, 9),
) -> list[Item]:
    """CORREÇÃO DA REPETIÇÃO — enumera TODOS os 64 fatos da tabuada de 2 a 9.

    Vinte sorteios uniformes com reposição sobre 64 fatos deixam cerca de um
    terço dos fatos de fora e repetem outros; amostrar sem reposição deste pool
    resolve cobertura e repetição de uma vez só.
    """
    itens = []
    for a in range(faixa_a[0], faixa_a[1] + 1):
        for b in range(faixa_b[0], faixa_b[1] + 1):
            if a in (0, 1) or b in (0, 1):      # × 0 e × 1 não treinam nada
                continue
            tags = {
                "op": "×",
                "digitos": max(digitos(a), digitos(b)),
                "digitos_multiplicador": digitos(b),
                "operando_redondo": eh_redondo(a) or eh_redondo(b),
            }
            item = _item_binario(a, b, "×", a * b, tags)
            item.chave = f"{a}×{b}"             # 3×4 e 4×3 contam como distintos
            itens.append(item)
    return itens


def gerar_multiplicacao(
    rng: random.Random,
    digitos_a: int = 2,
    digitos_b: int = 1,
    produto_max: int | None = None,
) -> Item:
    fa = (10 ** (digitos_a - 1), 10**digitos_a - 1) if digitos_a > 1 else (2, 9)
    fb = (10 ** (digitos_b - 1), 10**digitos_b - 1) if digitos_b > 1 else (2, 9)

    def tentativa():
        a, b = rng.randint(*fa), rng.randint(*fb)
        if a in (0, 1) or b in (0, 1):
            return None
        if produto_max and a * b > produto_max:
            return None
        return (a, b)

    a, b = _tentar(tentativa, 500, "multiplicação")
    tags = {
        "op": "×",
        "digitos": max(digitos(a), digitos(b)),
        "digitos_multiplicador": digitos(b),
        "operando_redondo": eh_redondo(a) or eh_redondo(b),
    }
    return _item_binario(a, b, "×", a * b, tags)


def gerar_divisao(
    rng: random.Random,
    divisor: tuple[int, int] = (2, 9),
    digitos_quociente: int = 2,
    resto: bool = False,
) -> Item:
    """CORREÇÃO DO 7 / 3 = 2,3333 — a divisão é CONSTRUÍDA, não testada.

    Sorteia o quociente q e o divisor d e faz a = q·d (+ r). O dividendo sai
    divisível por construção, e a resposta é inteira sempre.

    Sortear a e d e testar `a % d == 0` tem taxa de aceitação da ordem de 1/d:
    joga fora ~85% dos sorteios com divisor 7, e piora conforme o divisor cresce.
    """
    fq = (10 ** (digitos_quociente - 1), 10**digitos_quociente - 1)
    if digitos_quociente == 1:
        fq = (2, 9)

    def tentativa():
        d = rng.randint(*divisor)
        if d < 2:
            return None
        q = rng.randint(*fq)
        r = rng.randint(1, d - 1) if resto else 0
        return (q * d + r, d, q, r)

    a, d, q, r = _tentar(tentativa, 500, "divisão")
    assert a == q * d + r and 0 <= r < d, "divisão euclidiana violada"

    tags = {
        "op": "÷",
        "digitos": digitos(a),
        "resto": r != 0,
        "zero_no_quociente": "0" in str(q),
        "operando_redondo": eh_redondo(d),
        "resto_valor": r,
        "quociente": q,
    }
    item = _item_binario(a, d, "÷", q, tags)
    item.resposta = str(q) if r == 0 else f"{q} (resto {r})"
    return item


# ===========================================================================
# Montagem da lista — camada 3 aplicada ao conjunto
# ===========================================================================


@dataclass
class Bloco:
    nome: str
    fonte: object          # list[Item] (pool enumerado) ou Callable[[Random], Item]
    n: int


def montar_lista(
    blocos: Sequence[Bloco],
    seed: int,
    ordenar_por_dificuldade: bool = True,
    evitar: set[str] | None = None,
) -> list[Item]:
    """Estratificação por bloco + anti-repetição por chave canônica + progressão.

    `evitar` recebe as chaves das listas recentes: serve para não repetir a
    mesma conta na folha de terça que já saiu na de segunda.
    """
    rng = random.Random(seed)
    usados = set(evitar or ())
    resultado: list[Item] = []

    for bloco in blocos:
        if bloco.n <= 0:
            continue
        if isinstance(bloco.fonte, (list, tuple)):
            disponivel, vistos = [], set()
            for i in bloco.fonte:
                if i.chave in usados or i.chave in vistos:
                    continue
                vistos.add(i.chave)
                disponivel.append(i)
            if len(disponivel) < bloco.n:
                raise EspacoInsuficiente(
                    f"bloco '{bloco.nome}': só existem {len(disponivel)} itens "
                    f"distintos, foram pedidos {bloco.n}"
                )
            escolhidos = amostrar_sem_reposicao(disponivel, bloco.n, rng)
        else:
            escolhidos, tentativas = [], 0
            while len(escolhidos) < bloco.n:
                tentativas += 1
                if tentativas > bloco.n * 60:
                    raise EspacoInsuficiente(
                        f"bloco '{bloco.nome}': não consegui {bloco.n} itens "
                        f"distintos (só {len(escolhidos)})"
                    )
                item = bloco.fonte(rng)
                if item.chave in usados:      # aqui morre a conta repetida
                    continue
                usados.add(item.chave)
                escolhidos.append(item)

        for it in escolhidos:
            usados.add(it.chave)
            it.tags["bloco"] = bloco.nome
        resultado.extend(escolhidos)

    if ordenar_por_dificuldade:
        resultado.sort(key=lambda i: i.dificuldade)
    return resultado


def imprimir_lista(
    itens: Sequence[Item],
    titulo: str,
    seed: int,
    gabarito: bool = True,
) -> str:
    linhas = [titulo, "=" * len(titulo), ""]
    for i, it in enumerate(itens, 1):
        linhas.append(f"{i:2}) {it.enunciado} = ________")
    if gabarito:
        linhas += ["", "GABARITO", "-" * 8]
        for faixa in range(0, len(itens), 5):
            bloco = itens[faixa : faixa + 5]
            linhas.append(
                "   ".join(
                    f"{faixa + j + 1}) {it.resposta}" for j, it in enumerate(bloco)
                )
            )
    media = sum(i.dificuldade for i in itens) / max(1, len(itens))
    linhas += [
        "",
        f"(semente {seed} — reimprime exatamente esta lista; "
        f"dificuldade média {media:.1f})",
    ]
    return "\n".join(linhas)


# ===========================================================================
# Perfis por ano escolar — é aqui que você mexe para mudar a dificuldade
# ===========================================================================

PERFIS: dict[int, dict] = {
    3: {
        "titulo": "Lista de exercícios — 3º ano",
        "blocos": lambda: [
            ("adição sem vai-um", lambda r: gerar_adicao(r, (11, 99), vai_um=False)),
            ("adição com 1 vai-um", lambda r: gerar_adicao(r, (11, 99), vai_um=1)),
            ("subtração sem empréstimo",
             lambda r: gerar_subtracao(r, 99, (5, 60), emprestimo=False)),
            ("tabuada", pool_tabuada((2, 5), (2, 9))),
            ("divisão exata", lambda r: gerar_divisao(r, (2, 5), 1)),
        ],
    },
    4: {
        "titulo": "Lista de exercícios — 4º ano",
        "blocos": lambda: [
            ("adição com vai-um", lambda r: gerar_adicao(r, (12, 99), vai_um=True)),
            ("subtração com empréstimo",
             lambda r: gerar_subtracao(r, 99, (5, 70), emprestimo=True)),
            ("tabuada", pool_tabuada()),
            ("divisão exata", lambda r: gerar_divisao(r, (2, 9), 2)),
        ],
    },
    5: {
        "titulo": "Lista de exercícios — 5º ano",
        "blocos": lambda: [
            ("adição de 3 dígitos", lambda r: gerar_adicao(r, (105, 999), vai_um=True)),
            ("subtração em cascata",
             lambda r: gerar_subtracao(r, 999, (30, 400), emprestimo=True, cascata=True)),
            ("multiplicação 2×1", lambda r: gerar_multiplicacao(r, 2, 1)),
            ("divisão com resto", lambda r: gerar_divisao(r, (3, 9), 2, resto=True)),
        ],
    },
}


def _repartir(n: int, k: int) -> list[int]:
    """Divide n itens entre k blocos o mais igualmente possível."""
    base, sobra = divmod(n, k)
    return [base + (1 if i < sobra else 0) for i in range(k)]


def gerar(n: int, ano: int, seed: int, evitar: set[str] | None = None):
    perfil = PERFIS.get(ano)
    if perfil is None:
        raise ValueError(f"ano sem perfil definido: {ano} (use {sorted(PERFIS)})")
    especs = perfil["blocos"]()
    tamanhos = _repartir(n, len(especs))
    blocos = [
        Bloco(nome, fonte, qtd) for (nome, fonte), qtd in zip(especs, tamanhos)
    ]
    return montar_lista(blocos, seed=seed, evitar=evitar), perfil["titulo"]


# ===========================================================================
# Teste de propriedade — roda antes de imprimir, não depois
# ===========================================================================


def _teste() -> int:
    rng = random.Random(7)
    falhas = 0

    def checar(cond, msg):
        nonlocal falhas
        if not cond:
            falhas += 1
            print(f"  FALHA: {msg}")

    print("predicados")
    checar(vai_uns(27, 15) == 1, "27+15 tem 1 vai-um")
    checar(vai_uns(199, 1) == 2, "199+1 tem 2 vai-uns")
    checar(vai_uns(23, 45) == 0, "23+45 não tem vai-um")
    checar(emprestimos(52, 27) == 1, "52−27 tem 1 empréstimo")
    checar(emprestimos(500, 237) == 2, "500−237 tem 2 empréstimos")
    checar(emprestimo_em_cascata(500, 237), "500−237 é cascata")
    checar(not emprestimo_em_cascata(52, 27), "52−27 não é cascata")

    print("subtração nunca negativa (3000 itens)")
    for _ in range(3000):
        it = gerar_subtracao(rng)
        a, b = map(int, it.enunciado.split(" − "))
        checar(a >= b, f"resultado negativo em {it.enunciado}")
        checar(a - b == it.valor > 0, f"gabarito errado em {it.enunciado}")
        checar(a <= 99, f"minuendo fora da faixa em {it.enunciado}")

    print("subtração sem empréstimo (1500 itens)")
    for _ in range(1500):
        it = gerar_subtracao(rng, emprestimo=False)
        a, b = map(int, it.enunciado.split(" − "))
        checar(emprestimos(a, b) == 0, f"empréstimo indevido em {it.enunciado}")

    print("adição com e sem vai-um (2 × 1500 itens)")
    for _ in range(1500):
        it = gerar_adicao(rng, vai_um=False)
        a, b = map(int, it.enunciado.split(" + "))
        checar(vai_uns(a, b) == 0, f"vai-um indevido em {it.enunciado}")
        checar(a + b == it.valor, f"gabarito errado em {it.enunciado}")
    for _ in range(1500):
        it = gerar_adicao(rng, vai_um=True)
        a, b = map(int, it.enunciado.split(" + "))
        checar(vai_uns(a, b) >= 1, f"faltou vai-um em {it.enunciado}")
        checar(a != 0 and b != 0 and a != b, f"item trivial: {it.enunciado}")

    print("divisão sempre exata (2000 itens)")
    for _ in range(2000):
        it = gerar_divisao(rng)
        a, d = map(int, it.enunciado.split(" ÷ "))
        checar(a % d == 0, f"divisão não exata: {it.enunciado}")
        checar(a // d == it.valor, f"gabarito errado em {it.enunciado}")
        checar(float(it.resposta) == int(it.resposta), "resposta não inteira")

    print("divisão com resto respeita 0 <= r < d (1000 itens)")
    for _ in range(1000):
        it = gerar_divisao(rng, resto=True)
        a, d = map(int, it.enunciado.split(" ÷ "))
        r, q = it.tags["resto_valor"], it.tags["quociente"]
        checar(0 < r < d, f"resto fora da faixa em {it.enunciado}")
        checar(a == q * d + r, f"euclidiana violada em {it.enunciado}")

    print("cobertura da tabuada")
    pool = pool_tabuada()
    checar(len(pool) == 64, f"tabuada 2..9 deveria ter 64 fatos, tem {len(pool)}")
    lista = montar_lista([Bloco("tab", pool, 64)], seed=1)
    checar(len({i.chave for i in lista}) == 64, "repetição na amostra sem reposição")

    print("nenhuma repetição na lista (30 listas × 3 anos)")
    for ano in PERFIS:
        for s in range(30):
            lista, _ = gerar(20, ano, seed=s)
            checar(len(lista) == 20, f"lista curta (ano {ano}, semente {s})")
            checar(
                len({i.chave for i in lista}) == 20,
                f"conta repetida na lista (ano {ano}, semente {s})",
            )
            for it in lista:
                checar(isinstance(it.valor, int), "resposta não inteira")
                checar(it.valor >= 0, f"resposta negativa: {it.enunciado}")

    print("progressão de dificuldade")
    lista, _ = gerar(20, 4, seed=42)
    notas = [i.dificuldade for i in lista]
    checar(notas == sorted(notas), "lista não ficou em progressão")

    print("reprodutibilidade pela semente")
    l1, _ = gerar(20, 4, seed=99)
    l2, _ = gerar(20, 4, seed=99)
    checar(
        [i.enunciado for i in l1] == [i.enunciado for i in l2],
        "mesma semente produziu listas diferentes",
    )
    l3, _ = gerar(20, 4, seed=100)
    checar(
        [i.enunciado for i in l1] != [i.enunciado for i in l3],
        "sementes diferentes produziram a mesma lista",
    )

    print("não repetir entre listas consecutivas")
    l4, _ = gerar(20, 4, seed=100, evitar={i.chave for i in l1})
    checar(
        not ({i.chave for i in l1} & {i.chave for i in l4}),
        "a lista nova repetiu contas da anterior",
    )

    print("pedido impossível vira erro explícito")
    try:
        montar_lista([Bloco("tab", pool_tabuada((2, 3), (2, 3)), 99)], seed=1)
        checar(False, "deveria ter levantado EspacoInsuficiente")
    except EspacoInsuficiente:
        pass

    print()
    print(f"{falhas} falha(s)" if falhas else "todos os testes de propriedade passaram")
    return falhas


# ===========================================================================
# Linha de comando
# ===========================================================================


def main() -> int:
    p = argparse.ArgumentParser(description="Gera listas de aritmética com gabarito.")
    p.add_argument("--n", type=int, default=20, help="quantos exercícios (padrão 20)")
    p.add_argument("--ano", type=int, default=4, choices=sorted(PERFIS),
                   help="ano escolar: define as restrições (padrão 4)")
    p.add_argument("--seed", type=int, default=None,
                   help="semente; sem ela, usa a data de hoje (uma lista por dia)")
    p.add_argument("--sem-gabarito", action="store_true",
                   help="imprime só os enunciados")
    p.add_argument("--teste", action="store_true",
                   help="roda o teste de propriedade e sai")
    args = p.parse_args()

    if args.teste:
        return 1 if _teste() else 0

    seed = args.seed if args.seed is not None else int(
        datetime.date.today().strftime("%Y%m%d")
    )
    try:
        lista, titulo = gerar(args.n, args.ano, seed)
    except (EspacoInsuficiente, ValueError) as e:
        print(f"erro: {e}", file=sys.stderr)
        return 1
    print(imprimir_lista(lista, titulo, seed, gabarito=not args.sem_gabarito))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### B.3 Caso 2, com a skill — `gerador_expressoes.py`

Expressões numéricas por árvore, com parênteses discriminantes. Aprovado em 7/7.

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Gerador de expressões numéricas para o 6º ano — quatro operações, parênteses,
resultado inteiro e gabarito.

Como funciona (e por que não é random.randint solto):

  1. VALIDADE — a expressão é construída DE TRÁS PARA FRENTE. Sorteia-se o
     resultado e a estrutura; os operandos são derivados dele. Assim TODO nó
     intermediário é inteiro, positivo e com divisão exata por construção —
     nunca por tentativa e erro. (20 − 3 × 8 dá negativo mesmo com operandos
     positivos; validar só o resultado final não basta.)

  2. DIFICULDADE — cada item precisa ser DISCRIMINANTE em dois eixos:
       a) os parênteses precisam mudar o resultado (se apagá-los não muda nada,
          eles não estão ensinando nada);
       b) o resultado com a regra de precedência precisa diferir do resultado
          calculado da esquerda para a direita (2 + 3 × 1 dá 5 dos dois jeitos
          e não separa quem sabe a regra de quem não sabe).
     Quem não passa nos dois testes é descartado.

  3. DISTRIBUIÇÃO — cada lista é estratificada em três blocos (aquecimento,
     com divisão, com colchetes), ordenada em progressão de dificuldade, e
     nenhum exercício se repete DENTRO da lista nem ENTRE as 30 listas. A
     comparação usa uma chave canônica: 3 + 4 × 5 e 4 × 5 + 3 contam como o
     mesmo exercício.

Uso:

    python3 gerador_expressoes.py                       # 30 listas de 12 itens
    python3 gerador_expressoes.py --listas 5 --itens 10 --semente 2027
    python3 gerador_expressoes.py --saida ./listas --um-arquivo-por-lista
    python3 gerador_expressoes.py --autoteste           # teste de propriedade

Sem dependências externas. Python 3.9+.
"""

from __future__ import annotations

import argparse
import json
import math
import os
import random
import sys
from dataclasses import dataclass, field
from typing import Optional

# ===========================================================================
# Configuração — é AQUI que se mexe para mudar a dificuldade
# ===========================================================================


@dataclass
class Config:
    """Restrições de um bloco de exercícios."""

    n_ops: tuple = (3,)            # quantas operações a expressão tem
    operadores: str = "+−×÷"       # quais operações podem aparecer
    exigir_divisao: bool = False   # pelo menos um ÷ no item
    min_pares: int = 1             # mínimo de pares de parênteses no texto
    min_aninhamento: int = 1       # 1 = só ( ) ; 2 = exige [ ( ) ] ; 3 = { [ ( ) ] }
    operando_min: int = 2          # nada de 0 e 1 (n+0, n×1, n÷1 são triviais)
    operando_max: int = 20         # maior número que pode aparecer escrito
    fator_max: int = 12            # em a×b, o menor fator cabe na tabuada;
                                   # em a÷b, o divisor também. Sem isso saem
                                   # coisas como 15 × 13 no meio da expressão
    max_intermediario: int = 150   # teto de qualquer resultado parcial
    resultado: tuple = (6, 150)    # faixa do resultado final
    tentativas: int = 6000


@dataclass
class Perfil:
    """Um bloco da lista: nome, quantos itens e com que restrições."""

    nome: str
    n: int
    cfg: Config


def perfis_padrao(itens_por_lista: int) -> list:
    """Estratificação padrão de uma lista de 6º ano.

    Estratificar (fixar quantos itens de cada tipo e sortear DENTRO de cada
    estrato) é o que impede uma lista de sair com nove divisões e nenhum
    parêntese aninhado, que é o que o sorteio uniforme faz de vez em quando.
    """
    a = itens_por_lista // 3
    b = itens_por_lista // 3
    c = itens_por_lista - a - b
    return [
        Perfil("aquecimento", a, Config(
            n_ops=(3,), operadores="+−×", min_pares=1,
            operando_max=15, resultado=(6, 100))),
        Perfil("com divisão", b, Config(
            n_ops=(3, 4), operadores="+−×÷", exigir_divisao=True, min_pares=1,
            operando_max=20, resultado=(6, 120))),
        Perfil("com colchetes", c, Config(
            n_ops=(4,), operadores="+−×÷", min_pares=2, min_aninhamento=2,
            operando_max=20, resultado=(6, 150))),
    ]


# ===========================================================================
# Camada 1 — a árvore da expressão (estrutura, nunca string)
# ===========================================================================

PREC = {"+": 1, "−": 1, "×": 2, "÷": 2}
DELIM = [("(", ")"), ("[", "]"), ("{", "}")]   # notação escolar brasileira


class EspacoInsuficiente(RuntimeError):
    """As restrições pedidas não produzem itens suficientes.

    Existir explicitamente é o ponto: um gerador que desiste em silêncio
    devolve lista curta e isso só aparece na hora de imprimir a prova.
    """


@dataclass
class No:
    """Nó da árvore. `valor` é o resultado EXATO da subárvore (int, nunca float)."""

    valor: int
    op: Optional[str] = None
    esq: Optional["No"] = None
    dir: Optional["No"] = None

    @property
    def folha(self) -> bool:
        return self.op is None


def _operandos(rng: random.Random, op: str, alvo: int,
               lim_e: int, lim_d: int, minimo: int, fator_max: int = 12):
    """Dado o resultado `alvo` e a operação, devolve (a, b) com a `op` b == alvo.

    Construção direta: nada de sortear a e b e torcer para a divisão dar
    exata. `lim_e`/`lim_d` são os tetos de cada lado (menor se aquele lado for
    uma folha, porque folha é número escrito na prova).
    """
    if op == "+":
        lo, hi = max(minimo, alvo - lim_d), min(lim_e, alvo - minimo)
        if lo > hi:
            return None
        a = rng.randint(lo, hi)
        return a, alvo - a

    if op == "−":
        # a = alvo + b, com b >= minimo e a <= lim_e
        lo, hi = minimo, min(lim_d, lim_e - alvo)
        if lo > hi:
            return None
        b = rng.randint(lo, hi)
        return alvo + b, b

    if op == "×":
        # só dá para fatorar se o alvo for composto — daí o retry
        cands = []
        for d in range(minimo, math.isqrt(alvo) + 1):
            if alvo % d:
                continue
            e = alvo // d
            if e < minimo or min(d, e) > fator_max:
                continue
            if d <= lim_e and e <= lim_d:
                cands.append((d, e))
            if e <= lim_e and d <= lim_d:
                cands.append((e, d))
        if not cands:
            return None
        return cands[rng.randrange(len(cands))]

    if op == "÷":
        # a = alvo * b garante divisão exata; b >= 2 evita n ÷ 1
        lo, hi = max(minimo, 2), min(lim_d, fator_max, lim_e // alvo)
        if lo > hi:
            return None
        b = rng.randint(lo, hi)
        return alvo * b, b

    return None


def _construir(rng: random.Random, alvo: int, n_ops: int, cfg: Config) -> Optional[No]:
    """Constrói uma árvore com exatamente `n_ops` operações cujo valor é `alvo`."""
    if n_ops == 0:
        if cfg.operando_min <= alvo <= cfg.operando_max:
            return No(alvo)
        return None

    ops = list(cfg.operadores)
    rng.shuffle(ops)
    for op in ops:
        for _ in range(8):
            k = rng.randint(0, n_ops - 1)          # operações do lado esquerdo
            n_e, n_d = k, n_ops - 1 - k
            lim_e = cfg.operando_max if n_e == 0 else cfg.max_intermediario
            lim_d = cfg.operando_max if n_d == 0 else cfg.max_intermediario
            par = _operandos(rng, op, alvo, lim_e, lim_d,
                             cfg.operando_min, cfg.fator_max)
            if par is None:
                continue
            a, b = par
            esq = _construir(rng, a, n_e, cfg)
            if esq is None:
                continue
            dir_ = _construir(rng, b, n_d, cfg)
            if dir_ is None:
                continue
            # invariante conferida no ato da geração, não depois
            assert _aplicar(op, esq.valor, dir_.valor) == alvo
            return No(alvo, op, esq, dir_)
    return None


def _aplicar(op: str, a: int, b: int) -> Optional[int]:
    if op == "+":
        return a + b
    if op == "−":
        return a - b if a >= b else None
    if op == "×":
        return a * b
    if b == 0 or a % b:
        return None
    return a // b


# ===========================================================================
# Renderização: da árvore para o texto, com parênteses mínimos
# ===========================================================================


def _precisa_delimitar(op_pai: str, op_filho: Optional[str], lado: str) -> bool:
    if op_filho is None:
        return False
    if PREC[op_filho] < PREC[op_pai]:
        return True
    # a − (b − c) e a ÷ (b ÷ c) mudam de valor sem os delimitadores
    return PREC[op_filho] == PREC[op_pai] and lado == "d" and op_pai in ("−", "÷")


def _render(no: No, op_pai: Optional[str] = None, lado: str = "e"):
    """Devolve (texto, profundidade). Só põe delimitador onde ele é necessário —
    parêntese decorativo faz o aluno decorar símbolo em vez de entender a regra.
    O nível de aninhamento escolhe ( ), depois [ ], depois { }."""
    if no.folha:
        return str(no.valor), 0
    te, pe = _render(no.esq, no.op, "e")
    td, pd = _render(no.dir, no.op, "d")
    texto, prof = f"{te} {no.op} {td}", max(pe, pd)
    if op_pai is not None and _precisa_delimitar(op_pai, no.op, lado):
        abre, fecha = DELIM[min(prof, 2)]
        texto, prof = f"{abre}{texto}{fecha}", prof + 1
    return texto, prof


def _achatar(no: No, nums: list, ops: list) -> None:
    """Percurso em ordem: a mesma sequência do texto, mas sem os parênteses."""
    if no.folha:
        nums.append(no.valor)
        return
    _achatar(no.esq, nums, ops)
    ops.append(no.op)
    _achatar(no.dir, nums, ops)


def _canonico(no: No) -> str:
    """Chave canônica para anti-repetição. Em + e ×, ordena os filhos: 3 + 4 × 5
    e 4 × 5 + 3 são o MESMO exercício e não podem cair em duas listas."""
    if no.folha:
        return str(no.valor)
    e, d = _canonico(no.esq), _canonico(no.dir)
    if no.op in ("+", "×"):
        e, d = sorted((e, d))
    return f"({e}{no.op}{d})"


# ===========================================================================
# Camada 2 — testes de discriminância e nota de dificuldade
# ===========================================================================


def _avaliar_com_precedencia(nums: list, ops: list) -> Optional[int]:
    """Primeiro × e ÷, depois + e −. None se algum passo quebrar a validade."""
    n, o = list(nums), list(ops)
    i = 0
    while i < len(o):
        if o[i] in ("×", "÷"):
            v = _aplicar(o[i], n[i], n[i + 1])
            if v is None:
                return None
            n[i:i + 2] = [v]
            o.pop(i)
        else:
            i += 1
    r = n[0]
    for i, op in enumerate(o):
        r = _aplicar(op, r, n[i + 1])
        if r is None:
            return None
    return r


def _avaliar_esquerda_direita(nums: list, ops: list) -> Optional[int]:
    """O erro clássico: calcular na ordem em que está escrito."""
    r = nums[0]
    for i, op in enumerate(ops):
        r = _aplicar(op, r, nums[i + 1])
        if r is None:
            return None
    return r


PESOS = {
    "n_operacoes": 1.0,        # cada operação além das duas primeiras
    "pares": 1.0,              # cada par de delimitadores
    "aninhamento": 1.5,        # [ ( ) ] pesa mais que ( ) ( )
    "divisao": 1.5,            # ÷ dentro de expressão é o salto do 6º ano
    "digitos": 1.0,            # operando de 2 dígitos
    "redondo": -1.5,           # 10, 20, 30 aliviam a conta
}


def dificuldade(tags: dict) -> float:
    """Nota comparável entre itens. Os pesos são ponto de partida, não verdade:
    servem para ORDENAR a lista em progressão e para COMPARAR listas entre si
    ('a lista 12 saiu 20% mais pesada que a 3')."""
    nota = 0.0
    nota += PESOS["n_operacoes"] * max(0, tags["n_operacoes"] - 2)
    nota += PESOS["pares"] * tags["pares"]
    nota += PESOS["aninhamento"] * max(0, tags["aninhamento"] - 1)
    nota += PESOS["divisao"] * bool(tags["divisao"])
    nota += PESOS["digitos"] * max(0, tags["digitos"] - 1)
    nota += PESOS["redondo"] * bool(tags["redondo"])
    return round(max(0.0, nota), 2)


# ===========================================================================
# Item e geração de um exercício
# ===========================================================================


@dataclass
class Item:
    enunciado: str
    resposta: str
    valor: int
    chave: str
    tags: dict = field(default_factory=dict)

    @property
    def dificuldade(self) -> float:
        return dificuldade(self.tags)


def gerar_expressao(rng: random.Random, cfg: Config) -> Item:
    """Um exercício que passa nas três camadas. Levanta EspacoInsuficiente se
    as restrições forem incompatíveis, em vez de devolver algo pela metade."""
    for _ in range(cfg.tentativas):
        n_ops = cfg.n_ops[rng.randrange(len(cfg.n_ops))]
        alvo = rng.randint(*cfg.resultado)
        raiz = _construir(rng, alvo, n_ops, cfg)
        if raiz is None:
            continue

        nums, ops = [], []
        _achatar(raiz, nums, ops)

        if cfg.exigir_divisao and "÷" not in ops:
            continue
        if not any(o in ("×", "÷") for o in ops):
            continue                      # só + e − não treina precedência

        texto, _ = _render(raiz)
        pares = sum(texto.count(a) for a, _f in DELIM)
        aninhamento = max((i + 1 for i, (a, _f) in enumerate(DELIM) if a in texto),
                          default=0)
        if pares < cfg.min_pares or aninhamento < cfg.min_aninhamento:
            continue

        # o texto impresso vale o mesmo que a árvore, e nenhuma conta parcial
        # do caminho do aluno estoura o teto
        parciais = []
        conferido = avaliar_texto(texto, parciais)
        assert conferido == alvo, f"texto e gabarito divergem: {texto}"
        if parciais and max(parciais) > cfg.max_intermediario:
            continue

        # (a) os parênteses precisam mudar o resultado
        sem_parenteses = _avaliar_com_precedencia(nums, ops)
        if sem_parenteses == alvo:
            continue
        # (b) a regra de precedência precisa mudar o resultado
        esq_dir = _avaliar_esquerda_direita(nums, ops)
        if esq_dir == alvo:
            continue

        tags = {
            "n_operacoes": n_ops,
            "pares": pares,
            "aninhamento": aninhamento,
            "divisao": "÷" in ops,
            "digitos": max(len(str(x)) for x in nums),
            "redondo": any(x % 10 == 0 for x in nums),
            "maior_parcial": max(parciais) if parciais else alvo,
            "erro_sem_parenteses": sem_parenteses,
            "erro_esq_dir": esq_dir,
        }
        return Item(texto, str(alvo), alvo, _canonico(raiz), tags)

    raise EspacoInsuficiente(
        f"{cfg.tentativas} tentativas sem sucesso com {cfg}: "
        "as restrições provavelmente são incompatíveis entre si"
    )


# ===========================================================================
# Camada 3 — montagem das listas, sem repetir nada entre elas
# ===========================================================================


def gerar_listas(n_listas: int, itens_por_lista: int, semente,
                 perfis=None, usados=None):
    """Devolve (listas, chaves_usadas).

    `usados` recebe as chaves já impressas em listas anteriores — passe o
    histórico da turma e nada se repete nem entre bimestres.
    """
    perfis = perfis or perfis_padrao(itens_por_lista)
    usados = set(usados or ())
    listas = []

    for n in range(1, n_listas + 1):
        # semente derivada: reimprimir a lista 7 meses depois dá exatamente
        # a mesma lista, e --semente hash(matrícula) dá a versão de cada aluno
        rng = random.Random(f"{semente}:{n}")
        itens = []
        for perfil in perfis:
            for _ in range(perfil.n):
                item = None
                for _tentativa in range(400):
                    cand = gerar_expressao(rng, perfil.cfg)
                    if cand.chave not in usados:
                        item = cand
                        break
                if item is None:
                    raise EspacoInsuficiente(
                        f"lista {n}, bloco '{perfil.nome}': não achei item inédito. "
                        "Afrouxe as restrições ou peça menos listas."
                    )
                usados.add(item.chave)
                item.tags["bloco"] = perfil.nome
                itens.append(item)

        itens.sort(key=lambda it: it.dificuldade)   # progressão dentro da lista
        listas.append(itens)

    return listas, usados


# ===========================================================================
# Impressão
# ===========================================================================


def formatar_lista(itens, numero: int, semente, gabarito: bool = True) -> str:
    titulo = f"LISTA {numero:02d} — EXPRESSÕES NUMÉRICAS (6º ANO)"
    linhas = [titulo, "=" * len(titulo), "",
              "Nome: _______________________________________  Turma: ______",
              "",
              "Calcule cada expressão respeitando a ordem das operações:",
              "primeiro o que está dentro dos ( ), [ ] e { }; depois × e ÷;",
              "por último + e −.", ""]
    for i, it in enumerate(itens, 1):
        linhas.append(f"{i:2}) {it.enunciado} = ______")
        linhas.append("")
    if gabarito:
        linhas += [f"GABARITO — LISTA {numero:02d}", "-" * 24]
        linhas.append("   ".join(f"{i}) {it.resposta}"
                                 for i, it in enumerate(itens, 1)))
        linhas.append("")
    media = sum(it.dificuldade for it in itens) / len(itens)
    linhas.append(f"(semente {semente}:{numero} — dificuldade média {media:.1f} — "
                  f"regera exatamente esta lista)")
    return "\n".join(linhas)


# ===========================================================================
# Autoteste de propriedade — roda antes de imprimir a prova, não depois
# ===========================================================================


def avaliar_texto(texto: str, registro: Optional[list] = None) -> int:
    """Avaliador INDEPENDENTE, que lê a string impressa na prova.

    Existe por dois motivos:
      - conferir que o texto renderizado (com os delimitadores que sobraram)
        vale o mesmo que a árvore que gerou o gabarito;
      - registrar em `registro` todos os resultados parciais que o ALUNO
        obtém ao resolver o texto — que não são os mesmos da árvore. Em
        (9 + 7 × 7) × 14 ÷ 7 a árvore nunca passa de 116, mas quem resolve no
        papel escreve 812 no caminho. É esse número que precisa ter teto.

    Nunca usa float: divisão inexata ou resultado negativo levantam erro.
    """
    s = texto.replace("[", "(").replace("{", "(").replace("]", ")").replace("}", ")")
    toks, i = [], 0
    while i < len(s):
        c = s[i]
        if c.isspace():
            i += 1
        elif c.isdigit():
            j = i
            while j < len(s) and s[j].isdigit():
                j += 1
            toks.append(s[i:j])
            i = j
        else:
            toks.append(c)
            i += 1
    pos = 0

    def fator() -> int:
        nonlocal pos
        t = toks[pos]
        if t == "(":
            pos += 1
            v = expr()
            assert toks[pos] == ")", "parêntese não fechado"
            pos += 1
            return v
        pos += 1
        return int(t)

    def termo() -> int:
        nonlocal pos
        v = fator()
        while pos < len(toks) and toks[pos] in ("×", "÷"):
            op = toks[pos]
            pos += 1
            b = fator()
            r = _aplicar(op, v, b)
            assert r is not None, f"divisão não exata em {texto}"
            v = r
            if registro is not None:
                registro.append(v)
        return v

    def expr() -> int:
        nonlocal pos
        v = termo()
        while pos < len(toks) and toks[pos] in ("+", "−"):
            op = toks[pos]
            pos += 1
            b = termo()
            r = _aplicar(op, v, b)
            assert r is not None, f"resultado negativo em {texto}"
            v = r
            if registro is not None:
                registro.append(v)
        return v

    v = expr()
    assert pos == len(toks), f"sobrou token em {texto}"
    return v


def _nos(no: No):
    yield no
    if not no.folha:
        yield from _nos(no.esq)
        yield from _nos(no.dir)


def autoteste(n_itens: int = 3000) -> int:
    falhas = 0

    def checar(cond, msg):
        nonlocal falhas
        if not cond:
            falhas += 1
            print(f"  FALHA: {msg}")

    print(f"1. avaliador independente sobre o texto impresso")
    checar(avaliar_texto("2 + 3 × 4") == 14, "precedência básica")
    checar(avaliar_texto("(2 + 3) × 4") == 20, "parênteses")
    checar(avaliar_texto("100 ÷ [2 × (3 + 2)]") == 10, "colchetes aninhados")
    checar(avaliar_texto("20 − (3 + 5)") == 12, "subtração com parênteses")

    print(f"2. propriedades de {n_itens} itens gerados")
    rng = random.Random(20260726)
    cfgs = [p.cfg for p in perfis_padrao(12)]
    for k in range(n_itens):
        cfg = cfgs[k % len(cfgs)]
        it = gerar_expressao(rng, cfg)
        # o gabarito bate com o que está escrito na folha
        parciais = []
        checar(avaliar_texto(it.enunciado, parciais) == it.valor,
               f"gabarito != texto: {it.enunciado} = {it.resposta}")
        # nenhuma conta parcial do caminho do aluno estoura o teto
        checar(max(parciais or [it.valor]) <= cfg.max_intermediario,
               f"parcial pesada ({max(parciais or [0])}) em {it.enunciado}")
        # nenhum operando trivial
        nums = [int(t) for t in it.enunciado.replace("(", " ").replace(")", " ")
                .replace("[", " ").replace("]", " ").replace("{", " ")
                .replace("}", " ").split() if t.isdigit()]
        checar(all(n >= cfg.operando_min for n in nums),
               f"operando trivial em {it.enunciado}")
        checar(all(n <= cfg.operando_max for n in nums),
               f"operando acima do teto em {it.enunciado}")
        # os parênteses e a precedência realmente mudam o resultado
        checar(it.tags["erro_sem_parenteses"] != it.valor,
               f"parênteses decorativos em {it.enunciado}")
        checar(it.tags["erro_esq_dir"] != it.valor,
               f"não discrimina precedência: {it.enunciado}")
        checar(it.tags["pares"] >= cfg.min_pares, f"poucos pares em {it.enunciado}")
        checar(it.tags["aninhamento"] >= cfg.min_aninhamento,
               f"aninhamento insuficiente em {it.enunciado}")
        checar(0 < it.valor <= cfg.resultado[1], f"resultado fora da faixa: {it.valor}")
        if cfg.exigir_divisao:
            checar("÷" in it.enunciado, f"sem divisão: {it.enunciado}")

    print("3. validade em todo nó intermediário (500 árvores)")
    for _ in range(500):
        cfg = cfgs[2]
        alvo = rng.randint(*cfg.resultado)
        raiz = _construir(rng, alvo, 4, cfg)
        if raiz is None:
            continue
        for no in _nos(raiz):
            checar(isinstance(no.valor, int) and no.valor >= cfg.operando_min,
                   f"nó intermediário inválido: {no.valor}")
            checar(no.valor <= cfg.max_intermediario,
                   f"nó intermediário grande demais: {no.valor}")
            if not no.folha:
                checar(_aplicar(no.op, no.esq.valor, no.dir.valor) == no.valor,
                       "nó não bate com os filhos")
                if no.op == "×":
                    checar(min(no.esq.valor, no.dir.valor) <= cfg.fator_max,
                           f"multiplicação pesada: {no.esq.valor}×{no.dir.valor}")
                if no.op == "÷":
                    checar(no.dir.valor <= cfg.fator_max,
                           f"divisor grande demais: {no.dir.valor}")

    print("4. 30 listas de 12 itens sem repetir nada")
    listas, usados = gerar_listas(30, 12, 2026)
    chaves = [it.chave for lista in listas for it in lista]
    enunciados = [it.enunciado for lista in listas for it in lista]
    checar(len(chaves) == 360, f"esperava 360 itens, vieram {len(chaves)}")
    checar(len(set(chaves)) == 360, f"{360 - len(set(chaves))} repetições por chave")
    checar(len(set(enunciados)) == 360, "repetição de enunciado")
    for lista in listas:
        notas = [it.dificuldade for it in lista]
        checar(notas == sorted(notas), "lista fora da progressão de dificuldade")

    print("5. reprodutibilidade da semente")
    a, _ = gerar_listas(2, 12, 2026)
    b, _ = gerar_listas(2, 12, 2026)
    checar([i.enunciado for i in a[0]] == [i.enunciado for i in b[0]],
           "mesma semente deu listas diferentes")
    c, _ = gerar_listas(2, 12, 9999)
    checar([i.enunciado for i in a[0]] != [i.enunciado for i in c[0]],
           "sementes diferentes deram a mesma lista")

    print()
    print("TODOS OS TESTES PASSARAM" if falhas == 0 else f"{falhas} FALHA(S)")
    return 1 if falhas else 0


# ===========================================================================
# Linha de comando
# ===========================================================================


def main(argv=None) -> int:
    p = argparse.ArgumentParser(
        description="Gerador de expressões numéricas com parênteses para o 6º ano.",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="Exemplo: python3 gerador_expressoes.py --listas 30 --itens 12 "
               "--semente 2026 --saida ./listas --um-arquivo-por-lista")
    p.add_argument("--listas", type=int, default=30, help="quantas listas (padrão 30)")
    p.add_argument("--itens", type=int, default=12,
                   help="exercícios por lista (padrão 12)")
    p.add_argument("--semente", default="2026",
                   help="semente; a mesma semente regera as mesmas listas")
    p.add_argument("--saida", default=None,
                   help="pasta ou arquivo de saída (padrão: imprime na tela)")
    p.add_argument("--um-arquivo-por-lista", action="store_true",
                   help="grava lista_01.txt ... em vez de um arquivo único")
    p.add_argument("--sem-gabarito", action="store_true",
                   help="não imprime o gabarito junto")
    p.add_argument("--historico", default=None,
                   help="arquivo .json com as chaves já usadas; é lido e atualizado, "
                        "para não repetir exercício em listas de outros bimestres")
    p.add_argument("--autoteste", action="store_true",
                   help="roda o teste de propriedade e sai")
    args = p.parse_args(argv)

    if args.autoteste:
        return autoteste()

    usados = set()
    if args.historico and os.path.exists(args.historico):
        with open(args.historico, encoding="utf-8") as f:
            usados = set(json.load(f))
        print(f"histórico: {len(usados)} exercícios já usados serão evitados",
              file=sys.stderr)

    try:
        listas, usados = gerar_listas(args.listas, args.itens, args.semente,
                                      usados=usados)
    except EspacoInsuficiente as e:
        print(f"erro: {e}", file=sys.stderr)
        return 2

    partes = [formatar_lista(l, i, args.semente, gabarito=not args.sem_gabarito)
              for i, l in enumerate(listas, 1)]

    if args.saida and args.um_arquivo_por_lista:
        os.makedirs(args.saida, exist_ok=True)
        for i, texto in enumerate(partes, 1):
            caminho = os.path.join(args.saida, f"lista_{i:02d}.txt")
            with open(caminho, "w", encoding="utf-8") as f:
                f.write(texto + "\n")
        print(f"{len(partes)} listas gravadas em {args.saida}/", file=sys.stderr)
    elif args.saida:
        with open(args.saida, "w", encoding="utf-8") as f:
            f.write(("\n\n" + "─" * 68 + "\n\n").join(partes) + "\n")
        print(f"{len(partes)} listas gravadas em {args.saida}", file=sys.stderr)
    else:
        print(("\n\n" + "─" * 68 + "\n\n").join(partes))

    if args.historico:
        with open(args.historico, "w", encoding="utf-8") as f:
            json.dump(sorted(usados), f, ensure_ascii=False, indent=0)
        print(f"histórico atualizado: {len(usados)} chaves em {args.historico}",
              file=sys.stderr)

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### B.4 Caso 0, baseline — `gerador_subtracao.php`

Aprovado em 7/7. Comparar com B.1: o baseline chegou a soluções equivalentes nesta
tarefa.

```php
<?php
declare(strict_types=1);

/**
 * ============================================================================
 *  GERADOR DE FOLHAS DE SUBTRACAO COM REAGRUPAMENTO ("pedir emprestado")
 *  4o ano do Ensino Fundamental - 20 contas por folha
 * ----------------------------------------------------------------------------
 *  IDEIA CENTRAL
 *  Cada aluno recebe NUMEROS diferentes, mas a folha inteira segue o MESMO
 *  "perfil de dificuldade": a conta 1 de todo mundo tem exatamente o mesmo tipo
 *  de empréstimo, a conta 2 tambem, e assim por diante ate a 20.
 *  Assim ninguem copia do colega e ninguem recebe uma prova mais dificil.
 *
 *  COMO USAR (linha de comando):
 *     php gerador_subtracao.php --texto "Ana Clara" "Bruno" "Carla"
 *     php gerador_subtracao.php --texto --turma=4B --arquivo=folhas.txt "Ana" "Bruno"
 *     php gerador_subtracao.php --html  --turma=4A "Ana" "Bruno" > folhas.html
 *     php gerador_subtracao.php --autoteste
 *
 *  COMO USAR (navegador / sistema da escola):
 *     Coloque o arquivo em uma pasta do servidor e abra no navegador.
 *     Aparece um formulario: cole a lista de alunos (um por linha) e clique
 *     em "Gerar folhas". Depois e so mandar imprimir (Ctrl+P).
 *
 *  REPRODUTIVEL: a mesma turma + o mesmo nome geram sempre a mesma folha.
 *  Se um aluno perder a folha, basta gerar de novo que sai identica.
 *  Quer folhas novas para a mesma turma? Mude o campo "Turma/Versao"
 *  (ex.: "4A-prova2").
 * ============================================================================
 */

// ============================================================================
// 1) PERFIL DE DIFICULDADE DA FOLHA
// ============================================================================
// Cada item descreve UMA das 20 contas. Como este perfil e fixo, todas as
// folhas ficam equivalentes em dificuldade - so os numeros mudam.
//
//   digitos_a   -> quantos algarismos tem o numero de cima (minuendo)
//   digitos_b   -> quantos algarismos tem o numero de baixo (subtraendo)
//   emprestimos -> mapa de "pedir emprestado", da direita para a esquerda:
//                  posicao 0 = unidades, 1 = dezenas, 2 = centenas...
//                  1 = precisa pedir emprestado nessa casa; 0 = nao precisa.
//                  A ultima posicao e sempre 0 (senao o resultado seria negativo).
//   zeros       -> casas do numero de cima que devem ser 0 (o caso mais dificil:
//                  pedir emprestado "pulando" o zero).
//   rotulo      -> so para o gabarito/relatorio da professora.

const PERFIL_FOLHA = [
    // --- Bloco 1: aquecimento, 2 algarismos, emprestimo nas unidades (4 contas)
    ['digitos_a' => 2, 'digitos_b' => 2, 'emprestimos' => [1, 0], 'zeros' => [], 'rotulo' => '2 alg. - 1 emprestimo (unidades)'],
    ['digitos_a' => 2, 'digitos_b' => 2, 'emprestimos' => [1, 0], 'zeros' => [], 'rotulo' => '2 alg. - 1 emprestimo (unidades)'],
    ['digitos_a' => 2, 'digitos_b' => 2, 'emprestimos' => [1, 0], 'zeros' => [], 'rotulo' => '2 alg. - 1 emprestimo (unidades)'],
    ['digitos_a' => 2, 'digitos_b' => 2, 'emprestimos' => [1, 0], 'zeros' => [], 'rotulo' => '2 alg. - 1 emprestimo (unidades)'],

    // --- Bloco 2: 3 algarismos menos 2, emprestimo nas unidades (4 contas)
    ['digitos_a' => 3, 'digitos_b' => 2, 'emprestimos' => [1, 0, 0], 'zeros' => [], 'rotulo' => '3-2 alg. - 1 emprestimo (unidades)'],
    ['digitos_a' => 3, 'digitos_b' => 2, 'emprestimos' => [1, 0, 0], 'zeros' => [], 'rotulo' => '3-2 alg. - 1 emprestimo (unidades)'],
    ['digitos_a' => 3, 'digitos_b' => 2, 'emprestimos' => [1, 0, 0], 'zeros' => [], 'rotulo' => '3-2 alg. - 1 emprestimo (unidades)'],
    ['digitos_a' => 3, 'digitos_b' => 2, 'emprestimos' => [1, 0, 0], 'zeros' => [], 'rotulo' => '3-2 alg. - 1 emprestimo (unidades)'],

    // --- Bloco 3: 3 algarismos, emprestimo so nas dezenas (4 contas)
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [0, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 1 emprestimo (dezenas)'],
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [0, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 1 emprestimo (dezenas)'],
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [0, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 1 emprestimo (dezenas)'],
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [0, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 1 emprestimo (dezenas)'],

    // --- Bloco 4: 3 algarismos, dois emprestimos seguidos (4 contas)
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [1, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 2 emprestimos'],
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [1, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 2 emprestimos'],
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [1, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 2 emprestimos'],
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [1, 1, 0], 'zeros' => [], 'rotulo' => '3 alg. - 2 emprestimos'],

    // --- Bloco 5: o caso classico do ZERO no meio (2 contas)
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [1, 1, 0], 'zeros' => [1], 'rotulo' => '3 alg. - emprestimo com ZERO nas dezenas'],
    ['digitos_a' => 3, 'digitos_b' => 3, 'emprestimos' => [1, 1, 0], 'zeros' => [1], 'rotulo' => '3 alg. - emprestimo com ZERO nas dezenas'],

    // --- Bloco 6: desafio final, 4 algarismos com tres emprestimos (2 contas)
    ['digitos_a' => 4, 'digitos_b' => 4, 'emprestimos' => [1, 1, 1, 0], 'zeros' => [], 'rotulo' => '4 alg. - 3 emprestimos'],
    ['digitos_a' => 4, 'digitos_b' => 4, 'emprestimos' => [1, 1, 1, 0], 'zeros' => [], 'rotulo' => '4 alg. - 3 emprestimos'],
];


// ============================================================================
// 2) MOTOR: gera uma conta que obedece EXATAMENTE ao mapa de emprestimos
// ============================================================================

/**
 * Monta a conta algarismo por algarismo, das unidades para as centenas.
 * Em cada casa escolhemos os digitos de cima e de baixo de modo que o
 * "pedir emprestado" aconteca (ou nao) exatamente como o perfil manda.
 *
 * @return array{a:int,b:int,resultado:int} ou [] se nao conseguiu (raro)
 */
function gerarConta(array $spec): array
{
    $n     = $spec['digitos_a'];
    $lenB  = $spec['digitos_b'];
    $mapa  = $spec['emprestimos'];
    $zeros = $spec['zeros'] ?? [];

    for ($tentativa = 0; $tentativa < 400; $tentativa++) {
        $digA = [];
        $digB = [];
        $vemEmprestado = 0; // 1 se a casa anterior "pegou emprestado" desta
        $deuCerto = true;

        for ($i = 0; $i < $n; $i++) {
            $precisaEmprestar = $mapa[$i];

            // Candidatos para o algarismo de cima
            if (in_array($i, $zeros, true)) {
                $candidatos = [0];
            } elseif ($i === $n - 1) {
                $candidatos = range(1, 9);   // nao pode comecar com zero
            } else {
                $candidatos = range(0, 9);
            }
            shuffle($candidatos);

            $achou = false;
            foreach ($candidatos as $da) {

                // Casa que nao existe no numero de baixo (ex.: 3 alg. - 2 alg.)
                if ($i >= $lenB) {
                    $emprestaDeFato = ($da - $vemEmprestado) < 0;
                    if ($emprestaDeFato === ($precisaEmprestar === 1)) {
                        $digA[$i] = $da;
                        $digB[$i] = 0;
                        $achou = true;
                        break;
                    }
                    continue;
                }

                // Faixa possivel para o algarismo de baixo
                if ($precisaEmprestar === 1) {
                    // da - db - vemEmprestado < 0  =>  db > da - vemEmprestado
                    $min = $da - $vemEmprestado + 1;
                    $max = 9;
                } else {
                    $min = 0;
                    $max = $da - $vemEmprestado;
                }
                if ($i === $lenB - 1) {
                    $min = max($min, 1); // numero de baixo tambem nao comeca com zero
                }
                if ($min > $max) {
                    continue; // esse algarismo de cima nao serve, tenta outro
                }

                $digA[$i] = $da;
                $digB[$i] = mt_rand($min, $max);
                $achou = true;
                break;
            }

            if (!$achou) {
                $deuCerto = false;
                break;
            }
            $vemEmprestado = $precisaEmprestar;
        }

        if (!$deuCerto) {
            continue;
        }

        $a = (int) implode('', array_reverse($digA));
        $b = (int) implode('', array_reverse($digB));

        if ($b <= 0 || $a <= $b) {
            continue;
        }
        // Conferencia final (cinto e suspensorio): o mapa bate mesmo?
        if (mapaDeEmprestimos($a, $b, $n) !== $mapa) {
            continue;
        }

        return ['a' => $a, 'b' => $b, 'resultado' => $a - $b];
    }

    return [];
}

/**
 * Refaz a conta "armada" e diz em quais casas foi preciso pedir emprestado.
 * Serve de conferencia e tambem para o autoteste.
 */
function mapaDeEmprestimos(int $a, int $b, int $casas): array
{
    $mapa = [];
    $vem  = 0;
    for ($i = 0; $i < $casas; $i++) {
        $da = (int) (($a / (10 ** $i)) % 10);
        $db = (int) (($b / (10 ** $i)) % 10);
        $emprestou = ($da - $db - $vem) < 0 ? 1 : 0;
        $mapa[$i]  = $emprestou;
        $vem       = $emprestou;
    }
    return $mapa;
}

/**
 * Gera a folha inteira (20 contas) de um aluno.
 * A semente vem do nome + turma: mesma dupla => mesma folha, sempre.
 */
function gerarFolha(string $aluno, string $turma): array
{
    $semente = crc32(mb_strtolower(trim($aluno)) . '|' . mb_strtolower(trim($turma)));
    mt_srand($semente, MT_RAND_MT19937);

    $contas = [];
    $jaUsadas = [];

    foreach (PERFIL_FOLHA as $indice => $spec) {
        $conta = [];
        // evita repetir a mesma conta duas vezes na mesma folha
        for ($t = 0; $t < 60; $t++) {
            $tentativa = gerarConta($spec);
            if ($tentativa === []) {
                continue;
            }
            $chave = $tentativa['a'] . '-' . $tentativa['b'];
            if (!isset($jaUsadas[$chave])) {
                $jaUsadas[$chave] = true;
                $conta = $tentativa;
                break;
            }
        }
        if ($conta === []) {
            throw new RuntimeException("Nao foi possivel gerar a conta " . ($indice + 1));
        }
        $conta['numero'] = $indice + 1;
        $conta['rotulo'] = $spec['rotulo'];
        $contas[] = $conta;
    }

    return ['aluno' => $aluno, 'turma' => $turma, 'contas' => $contas];
}


// ============================================================================
// 3) IMPRESSAO EM TEXTO (para conferir rapidinho no terminal)
// ============================================================================

function folhaEmTexto(array $folha, bool $comGabarito = false): string
{
    $L = 78;
    $out  = str_repeat('=', $L) . "\n";
    $out .= centralizar('SUBTRACAO COM REAGRUPAMENTO (pedir emprestado)', $L) . "\n";
    $out .= centralizar('4o ano - 20 contas', $L) . "\n";
    $out .= str_repeat('=', $L) . "\n\n";
    $out .= 'Aluno(a): ' . str_pad($folha['aluno'], 40, '_') . '   Turma: ' . $folha['turma'] . "\n";
    $out .= 'Data: ____/____/______' . "\n\n";
    $out .= "Arme e efetue. Nao esqueca de marcar o algarismo que voce emprestou!\n\n";

    $porLinha = 4;
    $largura  = 19;
    $linhas   = array_chunk($folha['contas'], $porLinha);

    foreach ($linhas as $grupo) {
        $celulas = [];
        foreach ($grupo as $c) {
            $w = max(strlen((string) $c['a']), strlen((string) $c['b']));
            $celulas[] = [
                sprintf('%2d)', $c['numero']),
                '     ' . str_pad((string) $c['a'], $w, ' ', STR_PAD_LEFT),
                '   - ' . str_pad((string) $c['b'], $w, ' ', STR_PAD_LEFT),
                '   ' . str_repeat('-', $w + 2),
                '',
                '',
            ];
        }
        for ($linha = 0; $linha < 6; $linha++) {
            $texto = '';
            foreach ($celulas as $cel) {
                $texto .= str_pad($cel[$linha], $largura);
            }
            $out .= rtrim($texto) . "\n";
        }
        $out .= "\n";
    }

    if ($comGabarito) {
        $out .= str_repeat('-', $L) . "\n";
        $out .= 'GABARITO - ' . $folha['aluno'] . "\n";
        $out .= str_repeat('-', $L) . "\n";
        $pedacos = [];
        foreach ($folha['contas'] as $c) {
            $pedacos[] = sprintf('%2d) %s - %s = %s', $c['numero'], $c['a'], $c['b'], $c['resultado']);
        }
        foreach (array_chunk($pedacos, 3) as $grupo) {
            $out .= '  ' . implode('   ', array_map(fn($p) => str_pad($p, 22), $grupo)) . "\n";
        }
        $out .= "\n";
    }

    return $out;
}

function centralizar(string $txt, int $largura): string
{
    $espaco = max(0, intdiv($largura - mb_strlen($txt), 2));
    return str_repeat(' ', $espaco) . $txt;
}


// ============================================================================
// 4) IMPRESSAO EM HTML (pronta para imprimir - 1 folha por aluno)
// ============================================================================

function folhasEmHtml(array $folhas, bool $comGabarito = true): string
{
    $h = static fn(string $s): string => htmlspecialchars($s, ENT_QUOTES, 'UTF-8');

    $html = <<<'HTML'
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Folhas de subtração com reagrupamento</title>
<style>
  body { font-family: "DejaVu Sans", Arial, sans-serif; margin: 0; color: #111; }
  .folha { padding: 22mm 16mm; page-break-after: always; }
  .folha:last-child { page-break-after: auto; }
  h1 { font-size: 17pt; margin: 0 0 2px; text-align: center; }
  h2 { font-size: 11pt; margin: 0 0 18px; text-align: center; font-weight: normal; color: #444; }
  .cabecalho { display: flex; justify-content: space-between; gap: 12px;
               border-bottom: 1px solid #999; padding-bottom: 6px; margin-bottom: 6px; font-size: 11pt; }
  .instrucao { font-size: 10.5pt; margin: 10px 0 18px; }
  .grade { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px 8px; }
  .conta { border: 1px solid #bbb; border-radius: 6px; padding: 8px 10px 30px; }
  .rotulo { font-size: 9pt; color: #666; }
  table.arme { margin: 6px 0 0 auto; border-collapse: collapse; font-size: 16pt;
               font-family: "DejaVu Sans Mono", "Courier New", monospace; }
  table.arme td { padding: 0 1px; text-align: right; }
  table.arme tr.linha td { border-bottom: 2px solid #111; padding-bottom: 3px; }
  .sinal { padding-right: 6px !important; }
  .gabarito { padding: 18mm 16mm; page-break-before: always; }
  .gabarito h1 { text-align: left; }
  .gab-aluno { margin-bottom: 14px; }
  .gab-lista { display: grid; grid-template-columns: repeat(4, 1fr); gap: 2px 10px;
               font-size: 10pt; font-family: "DejaVu Sans Mono", monospace; }
  .noprint { background: #f2f2f2; padding: 10px 16mm; font-size: 10pt; }
  @media print { .noprint { display: none; } }
</style>
</head>
<body>
<div class="noprint">Use Ctrl+P para imprimir. Cada aluno ocupa uma folha; o gabarito de todos fica no final.</div>
HTML;

    foreach ($folhas as $folha) {
        $html .= '<div class="folha">';
        $html .= '<h1>Subtração com reagrupamento</h1>';
        $html .= '<h2>“Pedir emprestado” &middot; 4º ano &middot; 20 contas</h2>';
        $html .= '<div class="cabecalho"><span><strong>Aluno(a):</strong> ' . $h($folha['aluno']) . '</span>'
               . '<span><strong>Turma:</strong> ' . $h($folha['turma']) . '</span>'
               . '<span><strong>Data:</strong> ____/____/______</span></div>';
        $html .= '<div class="instrucao">Efetue as subtrações. Quando não der para tirar, '
               . '<strong>peça emprestado</strong> à casa vizinha e marque a troca.</div>';
        $html .= '<div class="grade">';
        foreach ($folha['contas'] as $c) {
            $html .= '<div class="conta"><span class="rotulo">' . $c['numero'] . ')</span>'
                   . montarContaHtml((string) $c['a'], (string) $c['b']) . '</div>';
        }
        $html .= '</div></div>';
    }

    if ($comGabarito) {
        $html .= '<div class="gabarito"><h1>Gabarito</h1>';
        foreach ($folhas as $folha) {
            $html .= '<div class="gab-aluno"><strong>' . $h($folha['aluno']) . '</strong> ('
                   . $h($folha['turma']) . ')<div class="gab-lista">';
            foreach ($folha['contas'] as $c) {
                $html .= '<div>' . $c['numero'] . ') ' . $c['a'] . ' - ' . $c['b'] . ' = <strong>'
                       . $c['resultado'] . '</strong></div>';
            }
            $html .= '</div></div>';
        }
        $html .= '</div>';
    }

    return $html . "\n</body>\n</html>\n";
}

/** Monta a continha "armada" (uma tabelinha com um algarismo por coluna). */
function montarContaHtml(string $a, string $b): string
{
    $casas = max(strlen($a), strlen($b));
    $a = str_pad($a, $casas, ' ', STR_PAD_LEFT);
    $b = str_pad($b, $casas, ' ', STR_PAD_LEFT);

    $celulas = static function (string $num): string {
        $out = '';
        foreach (str_split($num) as $d) {
            $out .= '<td>' . ($d === ' ' ? '&nbsp;' : $d) . '</td>';
        }
        return $out;
    };

    return '<table class="arme">'
         . '<tr><td class="sinal">&nbsp;</td>' . $celulas($a) . '</tr>'
         . '<tr class="linha"><td class="sinal">&minus;</td>' . $celulas($b) . '</tr>'
         . '</table>';
}


// ============================================================================
// 5) AUTOTESTE - confere se as contas realmente exigem o emprestimo pedido
// ============================================================================

function autoteste(): int
{
    $alunos = [];
    for ($i = 1; $i <= 40; $i++) {
        $alunos[] = 'Aluno Teste ' . $i;
    }

    $erros = 0;
    $assinaturas = [];

    foreach ($alunos as $aluno) {
        $folha = gerarFolha($aluno, '4A');
        $assinatura = '';

        foreach ($folha['contas'] as $i => $c) {
            $spec = PERFIL_FOLHA[$i];
            $assinatura .= $c['a'] . '-' . $c['b'] . ';';

            if ($c['a'] - $c['b'] !== $c['resultado'] || $c['resultado'] <= 0) {
                echo "FALHA: resultado invalido em {$c['a']} - {$c['b']}\n";
                $erros++;
            }
            if (strlen((string) $c['a']) !== $spec['digitos_a'] || strlen((string) $c['b']) !== $spec['digitos_b']) {
                echo "FALHA: quantidade de algarismos errada em {$c['a']} - {$c['b']}\n";
                $erros++;
            }
            $mapa = mapaDeEmprestimos($c['a'], $c['b'], $spec['digitos_a']);
            if ($mapa !== $spec['emprestimos']) {
                echo "FALHA: emprestimos {$c['a']} - {$c['b']} => [" . implode(',', $mapa)
                   . '] esperado [' . implode(',', $spec['emprestimos']) . "]\n";
                $erros++;
            }
            foreach ($spec['zeros'] as $pos) {
                if ((int) (($c['a'] / (10 ** $pos)) % 10) !== 0) {
                    echo "FALHA: esperava zero na casa $pos de {$c['a']}\n";
                    $erros++;
                }
            }
            if (array_sum($mapa) < 1) {
                echo "FALHA: conta sem nenhum emprestimo: {$c['a']} - {$c['b']}\n";
                $erros++;
            }
        }

        if (isset($assinaturas[$assinatura])) {
            echo "FALHA: folha de $aluno igual a de {$assinaturas[$assinatura]}\n";
            $erros++;
        }
        $assinaturas[$assinatura] = $aluno;

        // reprodutibilidade
        $denovo = gerarFolha($aluno, '4A');
        if ($denovo !== $folha) {
            echo "FALHA: folha de $aluno nao e reprodutivel\n";
            $erros++;
        }
    }

    $total = count($alunos) * count(PERFIL_FOLHA);
    if ($erros === 0) {
        echo "AUTOTESTE OK: $total contas conferidas em " . count($alunos) . " folhas.\n";
        echo "- todas exigem o emprestimo previsto no perfil;\n";
        echo "- nenhuma folha repetida entre alunos;\n";
        echo "- mesma turma + mesmo nome geram sempre a mesma folha.\n";
        return 0;
    }

    echo "AUTOTESTE COM $erros ERRO(S).\n";
    return 1;
}


// ============================================================================
// 6) PONTO DE ENTRADA - funciona no terminal e no navegador
// ============================================================================

if (PHP_SAPI === 'cli') {
    $args    = array_slice($argv, 1);
    $alunos  = [];
    $turma   = '4o ano';
    $formato = 'texto';
    $arquivo = null;
    $gabarito = true;

    foreach ($args as $arg) {
        if ($arg === '--autoteste')                 { exit(autoteste()); }
        elseif ($arg === '--html')                  { $formato = 'html'; }
        elseif ($arg === '--texto')                 { $formato = 'texto'; }
        elseif ($arg === '--sem-gabarito')          { $gabarito = false; }
        elseif (str_starts_with($arg, '--turma='))  { $turma = substr($arg, 8); }
        elseif (str_starts_with($arg, '--arquivo=')){ $arquivo = substr($arg, 10); }
        elseif (str_starts_with($arg, '--'))        { fwrite(STDERR, "Opcao desconhecida: $arg\n"); exit(1); }
        else                                        { $alunos[] = $arg; }
    }

    if ($alunos === []) {
        $alunos = ['Ana Clara', 'Bruno Henrique', 'Carla Souza'];
        fwrite(STDERR, "Sem nomes na linha de comando; usando 3 alunos de exemplo.\n\n");
    }

    $folhas = array_map(fn(string $a) => gerarFolha($a, $turma), $alunos);

    if ($formato === 'html') {
        $saida = folhasEmHtml($folhas, $gabarito);
    } else {
        $saida = '';
        foreach ($folhas as $folha) {
            $saida .= folhaEmTexto($folha, $gabarito) . "\n" . str_repeat('#', 78) . "\n\n";
        }
    }

    if ($arquivo !== null) {
        file_put_contents($arquivo, $saida);
        echo 'Gerado: ' . $arquivo . ' (' . count($folhas) . " folha(s))\n";
    } else {
        echo $saida;
    }
    exit(0);
}

// ---------------------------------------------------------------- navegador
$listaAlunos = trim((string) ($_POST['alunos'] ?? ''));
$turmaWeb    = trim((string) ($_POST['turma'] ?? '')) ?: '4o ano';

if ($listaAlunos !== '') {
    $nomes = array_values(array_filter(array_map('trim', preg_split('/\r\n|\r|\n/', $listaAlunos))));
    $folhas = array_map(fn(string $a) => gerarFolha($a, $turmaWeb), $nomes);
    header('Content-Type: text/html; charset=UTF-8');
    echo folhasEmHtml($folhas, isset($_POST['gabarito']));
    exit;
}

header('Content-Type: text/html; charset=UTF-8');
?>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Gerador de folhas - subtração com reagrupamento</title>
<style>
  body { font-family: Arial, sans-serif; max-width: 640px; margin: 40px auto; padding: 0 16px; color: #222; }
  h1 { font-size: 20px; }
  label { display: block; margin: 16px 0 4px; font-weight: bold; }
  textarea, input[type=text] { width: 100%; padding: 8px; font-size: 14px; box-sizing: border-box; }
  textarea { height: 220px; }
  button { margin-top: 18px; padding: 10px 20px; font-size: 15px; cursor: pointer; }
  .dica { color: #555; font-size: 13px; margin-top: 6px; }
</style>
</head>
<body>
<h1>Folhas de subtração com reagrupamento (4º ano)</h1>
<p>20 contas por aluno. Cada aluno recebe números diferentes, mas todas as folhas
têm exatamente a mesma dificuldade.</p>
<form method="post">
  <label for="turma">Turma / versão</label>
  <input type="text" id="turma" name="turma" value="4º ano A" >
  <p class="dica">Mude aqui (ex.: “4º ano A - lista 2”) quando quiser folhas novas para a mesma turma.</p>

  <label for="alunos">Alunos (um nome por linha)</label>
  <textarea id="alunos" name="alunos" placeholder="Ana Clara&#10;Bruno Henrique&#10;Carla Souza"></textarea>

  <label style="font-weight:normal"><input type="checkbox" name="gabarito" checked> Incluir gabarito no final</label>

  <button type="submit">Gerar folhas</button>
</form>
</body>
</html>
```

### B.5 Caso 1, baseline — `gerador_exercicios.py`

Aprovado em 3/7. É o contraste mais informativo do experimento — comparar com B.2.

```python
"""
Gerador de exercicios de aritmetica.

Corrige tres problemas da versao original:
  1. Divisao com resultado quebrado (7 / 3 = 2.3333)  -> gera a conta a partir
     do resultado, entao a divisao e sempre exata.
  2. Subtracao com resultado negativo (12 - 40 = -28) -> garante a >= b.
  3. Contas repetidas na mesma lista                  -> usa um set de contas
     ja sorteadas e so aceita novidades.

Uso:
    python3 gerador_exercicios.py                 # 20 contas, nivel medio
    python3 gerador_exercicios.py -n 30 -d facil  # 30 contas, nivel facil
    python3 gerador_exercicios.py --gabarito      # imprime tambem as respostas
"""

import argparse
import random

# Faixas de numeros por nivel. Cada operacao tem a sua faixa porque
# multiplicar 87 x 94 e MUITO mais dificil do que somar 87 + 94.
NIVEIS = {
    "facil": {
        "soma": (1, 20),        # a + b, ambos ate 20
        "sub": (1, 20),         # resultado sempre >= 0
        "mult_a": (1, 5),       # tabuada pequena
        "mult_b": (1, 10),
        "div_quoc": (1, 10),    # quociente
        "div_divisor": (2, 5),  # divisor
    },
    "medio": {
        "soma": (1, 100),
        "sub": (1, 100),
        "mult_a": (2, 10),      # tabuada classica
        "mult_b": (2, 10),
        "div_quoc": (2, 10),
        "div_divisor": (2, 10),
    },
    "dificil": {
        "soma": (10, 500),
        "sub": (10, 500),
        "mult_a": (2, 12),
        "mult_b": (10, 50),
        "div_quoc": (2, 20),
        "div_divisor": (2, 12),
    },
}

OPERACOES = ["+", "-", "*", "/"]


def gerar_conta(nivel, rng):
    """Sorteia uma conta valida e devolve (a, operador, b, resultado)."""
    cfg = NIVEIS[nivel]
    op = rng.choice(OPERACOES)

    if op == "+":
        lo, hi = cfg["soma"]
        a = rng.randint(lo, hi)
        b = rng.randint(lo, hi)
        return a, "+", b, a + b

    if op == "-":
        lo, hi = cfg["sub"]
        a = rng.randint(lo, hi)
        b = rng.randint(lo, hi)
        # Truque simples: ordena o par, entao o resultado nunca fica negativo.
        if b > a:
            a, b = b, a
        return a, "-", b, a - b

    if op == "*":
        a = rng.randint(*cfg["mult_a"])
        b = rng.randint(*cfg["mult_b"])
        return a, "*", b, a * b

    # Divisao: em vez de sortear a e b e torcer para dar exato,
    # sorteamos o divisor e o quociente e MONTAMOS o dividendo.
    # Assim 3 e 4 viram 12 / 3 = 4 -- sempre exata, sempre inteira.
    divisor = rng.randint(*cfg["div_divisor"])
    quociente = rng.randint(*cfg["div_quoc"])
    dividendo = divisor * quociente
    return dividendo, "/", divisor, quociente


def gerar_lista(quantidade=20, nivel="medio", semente=None):
    """Devolve uma lista de contas unicas: [(a, op, b, resultado), ...]."""
    if nivel not in NIVEIS:
        raise ValueError(f"nivel invalido: {nivel!r}. Use um de {list(NIVEIS)}")
    if quantidade < 1:
        raise ValueError("quantidade precisa ser >= 1")

    rng = random.Random(semente)
    vistas = set()          # guarda (a, op, b) para nao repetir conta
    contas = []
    # Trava de seguranca: em niveis faceis existem poucas contas possiveis,
    # entao paramos de tentar em vez de entrar em loop infinito.
    tentativas = 0
    limite = quantidade * 200

    while len(contas) < quantidade and tentativas < limite:
        tentativas += 1
        a, op, b, resultado = gerar_conta(nivel, rng)
        chave = (a, op, b)
        if chave in vistas:
            continue
        vistas.add(chave)
        contas.append((a, op, b, resultado))

    if len(contas) < quantidade:
        print(
            f"Aviso: so foi possivel gerar {len(contas)} contas diferentes "
            f"no nivel '{nivel}'. Tente um nivel mais dificil ou peca menos contas."
        )
    return contas


def imprimir(contas, gabarito=False):
    largura = len(str(len(contas)))
    linhas = []
    for i, (a, op, b, resultado) in enumerate(contas, start=1):
        linhas.append(f"{i:>{largura}}) {a} {op} {b} = ______")
    print("EXERCICIOS DE ARITMETICA")
    print("=" * 24)
    print("\n".join(linhas))

    if gabarito:
        print()
        print("GABARITO")
        print("=" * 24)
        respostas = [
            f"{i:>{largura}}) {a} {op} {b} = {resultado}"
            for i, (a, op, b, resultado) in enumerate(contas, start=1)
        ]
        print("\n".join(respostas))


def main():
    parser = argparse.ArgumentParser(description="Gerador de exercicios de aritmetica.")
    parser.add_argument("-n", "--quantidade", type=int, default=20,
                        help="quantas contas gerar (padrao: 20)")
    parser.add_argument("-d", "--nivel", choices=list(NIVEIS), default="medio",
                        help="nivel de dificuldade (padrao: medio)")
    parser.add_argument("-s", "--semente", type=int, default=None,
                        help="semente para gerar sempre a mesma lista")
    parser.add_argument("-g", "--gabarito", action="store_true",
                        help="imprime o gabarito no final")
    args = parser.parse_args()

    contas = gerar_lista(args.quantidade, args.nivel, args.semente)
    imprimir(contas, args.gabarito)


if __name__ == "__main__":
    main()
```

### B.6 Caso 2, baseline — `gerador_expressoes.py`

Aprovado em 6/7. Falhou na discriminância dos parênteses.

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Gerador de listas de expressoes numericas para o 6º ano.

Caracteristicas:
  * quatro operacoes (+, -, x, :) e parenteses (inclusive aninhados);
  * TODOS os valores intermediarios e o resultado final sao inteiros positivos
    (nada de negativos nem de fracoes -- conteudo compativel com o 6º ano);
  * toda expressao tem pelo menos um par de parenteses que realmente muda a
    ordem das operacoes (parenteses "decorativos" sao descartados);
  * gabarito conferido pelo proprio programa (avaliacao da arvore da expressao);
  * nenhuma expressao se repete entre as listas -- a checagem usa uma forma
    canonica, entao "3 + 5" e "5 + 3" contam como o MESMO exercicio.

Uso rapido:
    python3 gerador_expressoes.py
    python3 gerador_expressoes.py --listas 30 --exercicios 12 --seed 2026
    python3 gerador_expressoes.py --gabarito-separado --quebra-pagina

Rode `python3 gerador_expressoes.py --help` para ver todas as opcoes.
"""

from __future__ import annotations

import argparse
import random
import sys
from pathlib import Path

# --------------------------------------------------------------------------- #
# Representacao das expressoes
# --------------------------------------------------------------------------- #
# Uma expressao e uma arvore feita de tuplas:
#   ("num", 7)                -> o numero 7
#   ("+", esquerda, direita)  -> operacao binaria
# Operadores validos: "+", "-", "*", "/"

PRECEDENCIA = {"+": 1, "-": 1, "*": 2, "/": 2}
COMUTATIVOS = {"+", "*"}

SIMBOLOS_BONITOS = {"+": "+", "-": "−", "*": "×", "/": "÷"}  # + − × ÷
SIMBOLOS_ASCII = {"+": "+", "-": "-", "*": "x", "/": ":"}


class Config:
    """Limites numericos usados na geracao."""

    def __init__(self, max_folha=99, max_valor=999, max_fator=40,
                 max_divisor=12, max_subtraendo=99, tentativas=60):
        self.max_folha = max_folha            # maior numero que aparece escrito
        self.max_valor = max_valor            # maior valor intermediario
        self.max_fator = max_fator            # maior fator numa multiplicacao
        self.max_divisor = max_divisor        # maior divisor numa divisao
        self.max_subtraendo = max_subtraendo  # maior valor subtraido
        self.tentativas = tentativas          # tentativas por no da arvore


# --------------------------------------------------------------------------- #
# Geracao "de tras para frente": parte do resultado e vai abrindo em operacoes
# --------------------------------------------------------------------------- #
def _divisores_uteis(n: int, cfg: Config) -> list[int]:
    """Fatores a com 2 <= a <= b, a*b == n, ambos dentro dos limites."""
    saida = []
    d = 2
    while d * d <= n:
        if n % d == 0:
            outro = n // d
            if d <= cfg.max_fator and outro <= cfg.max_fator:
                saida.append(d)
        d += 1
    return saida


def _abrir(op: str, alvo: int, rng: random.Random, cfg: Config):
    """Escolhe a e b tais que (a op b) == alvo, respeitando os limites."""
    if op == "+":
        if alvo < 2:
            return None
        a = rng.randint(1, alvo - 1)
        return a, alvo - a

    if op == "-":
        teto = min(cfg.max_subtraendo, cfg.max_valor - alvo)
        if teto < 1:
            return None
        b = rng.randint(1, teto)
        return alvo + b, b

    if op == "*":
        opcoes = _divisores_uteis(alvo, cfg)
        if not opcoes:
            return None
        a = rng.choice(opcoes)
        return a, alvo // a

    if op == "/":
        teto = min(cfg.max_divisor, cfg.max_valor // alvo if alvo else 0)
        if teto < 2:
            return None
        b = rng.randint(2, teto)
        return alvo * b, b

    return None


def _construir(alvo: int, n_ops: int, rng: random.Random, cfg: Config):
    """Monta uma arvore com exatamente n_ops operacoes e valor final = alvo."""
    if alvo < 1 or alvo > cfg.max_valor:
        return None

    if n_ops == 0:
        return ("num", alvo) if alvo <= cfg.max_folha else None

    for _ in range(cfg.tentativas):
        op = rng.choice(("+", "-", "*", "/"))
        par = _abrir(op, alvo, rng, cfg)
        if par is None:
            continue
        a, b = par

        ops_esq = rng.randrange(0, n_ops)          # 0 .. n_ops-1
        esquerda = _construir(a, ops_esq, rng, cfg)
        if esquerda is None:
            continue
        direita = _construir(b, n_ops - 1 - ops_esq, rng, cfg)
        if direita is None:
            continue
        return (op, esquerda, direita)

    return None


# --------------------------------------------------------------------------- #
# Escrita, avaliacao e forma canonica
# --------------------------------------------------------------------------- #
def escrever(no, simbolos=SIMBOLOS_BONITOS) -> str:
    """Escreve a expressao usando SO os parenteses que sao necessarios."""
    if no[0] == "num":
        return str(no[1])

    op, esq, dir_ = no
    prec = PRECEDENCIA[op]

    txt_esq = escrever(esq, simbolos)
    if esq[0] != "num" and PRECEDENCIA[esq[0]] < prec:
        txt_esq = f"({txt_esq})"

    txt_dir = escrever(dir_, simbolos)
    if dir_[0] != "num":
        prec_dir = PRECEDENCIA[dir_[0]]
        # precisa de parenteses se a precedencia e menor, ou se o operador da
        # direita "empata" mas a operacao pai nao e associativa (- e /)
        if prec_dir < prec or (prec_dir == prec and op in ("-", "/")):
            txt_dir = f"({txt_dir})"

    return f"{txt_esq} {simbolos[op]} {txt_dir}"


def avaliar(no) -> int:
    """Calcula o valor da expressao (usado para gerar/conferir o gabarito)."""
    if no[0] == "num":
        return no[1]
    op, esq, dir_ = no
    a, b = avaliar(esq), avaliar(dir_)
    if op == "+":
        return a + b
    if op == "-":
        return a - b
    if op == "*":
        return a * b
    if b == 0 or a % b != 0:
        raise ValueError("divisao nao exata gerada")
    return a // b


def chave_canonica(no) -> str:
    """Assinatura usada para detectar repeticoes (ignora 3+5 vs 5+3)."""
    if no[0] == "num":
        return str(no[1])
    op, esq, dir_ = no
    a, b = chave_canonica(esq), chave_canonica(dir_)
    if op in COMUTATIVOS and b < a:
        a, b = b, a
    return f"({a}{op}{b})"


def contar_operacoes(no) -> int:
    if no[0] == "num":
        return 0
    return 1 + contar_operacoes(no[1]) + contar_operacoes(no[2])


def contar_uns(no) -> int:
    """Quantos numeros 1 aparecem escritos (evita coisas como (1 + 1) x 87)."""
    if no[0] == "num":
        return 1 if no[1] == 1 else 0
    return contar_uns(no[1]) + contar_uns(no[2])


def profundidade_parenteses(texto: str) -> int:
    nivel = maior = 0
    for c in texto:
        if c == "(":
            nivel += 1
            maior = max(maior, nivel)
        elif c == ")":
            nivel -= 1
    return maior


# --------------------------------------------------------------------------- #
# Niveis de dificuldade
# --------------------------------------------------------------------------- #
# (rotulo, nº de operacoes, faixa do resultado, exige parenteses aninhados?)
NIVEIS = {
    "facil": ("facil", 3, (5, 60), False),
    "medio": ("medio", 4, (10, 120), False),
    "dificil": ("dificil", 5, (12, 200), True),
}


def gerar_expressao(nivel: str, rng: random.Random, cfg: Config,
                    simbolos=SIMBOLOS_BONITOS, max_tentativas=4000):
    """Devolve (texto, resultado, chave) ou None se nao conseguir."""
    _, n_ops, (lo, hi), exige_aninhado = NIVEIS[nivel]

    for _ in range(max_tentativas):
        alvo = rng.randint(lo, hi)
        arvore = _construir(alvo, n_ops, rng, cfg)
        if arvore is None:
            continue
        if contar_uns(arvore) > 1:
            continue  # expressao "fraca", cheia de 1

        texto = escrever(arvore, simbolos)
        if "(" not in texto:
            continue  # sem parenteses de verdade -> nao serve
        if exige_aninhado and profundidade_parenteses(texto) < 2:
            continue

        valor = avaliar(arvore)
        if valor != alvo:  # rede de seguranca; nunca deve acontecer
            continue

        return texto, valor, chave_canonica(arvore)

    return None


# --------------------------------------------------------------------------- #
# Montagem das listas
# --------------------------------------------------------------------------- #
def gerar_listas(n_listas: int, n_exercicios: int, rng: random.Random,
                 cfg: Config, simbolos=SIMBOLOS_BONITOS):
    """Gera n_listas listas com n_exercicios cada, sem repetir nenhuma expressao."""
    vistas: set[str] = set()
    listas = []

    # distribuicao dos niveis dentro de cada lista: ~40% facil, 35% medio, 25% dificil
    plano = []
    for i in range(n_exercicios):
        fracao = i / max(n_exercicios, 1)
        if fracao < 0.40:
            plano.append("facil")
        elif fracao < 0.75:
            plano.append("medio")
        else:
            plano.append("dificil")

    for _ in range(n_listas):
        lista = []
        for nivel in plano:
            for _ in range(400):  # tenta ate achar uma expressao inedita
                item = gerar_expressao(nivel, rng, cfg, simbolos)
                if item is None:
                    continue
                texto, valor, chave = item
                if chave in vistas:
                    continue
                vistas.add(chave)
                lista.append((texto, valor, nivel))
                break
            else:
                raise RuntimeError(
                    f"nao consegui gerar uma expressao inedita de nivel '{nivel}'. "
                    "Tente reduzir --listas/--exercicios ou aumentar os limites."
                )
        listas.append(lista)

    return listas


# --------------------------------------------------------------------------- #
# Saida em texto
# --------------------------------------------------------------------------- #
LARGURA = 72


def _cabecalho_lista(numero: int, total: int, simbolos=SIMBOLOS_BONITOS) -> list[str]:
    mult, div = simbolos["*"], simbolos["/"]
    mais, menos = simbolos["+"], simbolos["-"]
    return [
        "=" * LARGURA,
        f"EXPRESSOES NUMERICAS — 6º ANO          LISTA {numero:02d} de {total:02d}",
        "=" * LARGURA,
        "Nome: ______________________________________  Turma: ______",
        "Data: ____ / ____ / ________                  Nota: _______",
        "",
        "Resolva cada expressao mostrando o calculo passo a passo.",
        f"Lembre-se da ordem: 1º) parenteses  2º) {mult} e {div}  "
        f"3º) {mais} e {menos}",
        "(dentro de cada etapa, da esquerda para a direita)",
        "",
    ]


def montar_gabarito(listas, primeira=1) -> str:
    linhas = ["=" * LARGURA, "GABARITO", "=" * LARGURA, ""]
    for i, lista in enumerate(listas):
        linhas.append(f"Lista {primeira + i:02d}")
        respostas = [f"{j:2d}) {v:<4d}" for j, (_t, v, _n) in enumerate(lista, 1)]
        for k in range(0, len(respostas), 6):  # 6 respostas por linha
            linhas.append(("   " + "   ".join(respostas[k:k + 6])).rstrip())
        linhas.append("")
    return "\n".join(linhas).rstrip() + "\n"


def montar_texto(listas, com_gabarito=True, quebra_pagina=False,
                 primeira=1, total=None, simbolos=SIMBOLOS_BONITOS) -> str:
    total = total or len(listas)
    fim_pagina = "\f\n" if quebra_pagina else ""
    partes = []

    for i, lista in enumerate(listas):
        linhas = _cabecalho_lista(primeira + i, total, simbolos)
        for j, (texto, _valor, _nivel) in enumerate(lista, start=1):
            linhas.append(f"{j:2d}) {texto} =")
            linhas.append("")
            linhas.append("")
        partes.append("\n".join(linhas).rstrip() + "\n")

    if com_gabarito:
        partes.append(montar_gabarito(listas, primeira))

    return fim_pagina.join(partes)


# --------------------------------------------------------------------------- #
# Linha de comando
# --------------------------------------------------------------------------- #
def main(argv=None) -> int:
    p = argparse.ArgumentParser(
        description="Gerador de listas de expressoes numericas para o 6º ano.",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter,
    )
    p.add_argument("--listas", type=int, default=30, help="quantas listas gerar")
    p.add_argument("--exercicios", type=int, default=12,
                   help="quantos exercicios por lista")
    p.add_argument("--seed", type=int, default=2026,
                   help="semente aleatoria (mesma semente = mesmas listas)")
    p.add_argument("--saida", default="listas_expressoes.txt",
                   help="arquivo .txt de saida")
    p.add_argument("--gabarito-separado", action="store_true",
                   help="grava o gabarito em um arquivo a parte")
    p.add_argument("--quebra-pagina", action="store_true",
                   help="insere quebra de pagina (form feed) entre as listas")
    p.add_argument("--ascii", action="store_true",
                   help="usa x e : no lugar de × e ÷")
    p.add_argument("--exemplo", type=int, default=0, metavar="N",
                   help="grava tambem um arquivo com as N primeiras listas")
    p.add_argument("--exemplo-saida", default="exemplo_listas.txt",
                   help="nome do arquivo de exemplo")
    args = p.parse_args(argv)

    if args.listas < 1 or args.exercicios < 1:
        p.error("--listas e --exercicios precisam ser >= 1")

    simbolos = SIMBOLOS_ASCII if args.ascii else SIMBOLOS_BONITOS
    rng = random.Random(args.seed)
    cfg = Config()

    listas = gerar_listas(args.listas, args.exercicios, rng, cfg, simbolos)

    # --- conferencia final: nenhum enunciado repetido em todo o material ---
    todos = [texto for lista in listas for (texto, _v, _n) in lista]
    total_ex = len(todos)
    if len(set(todos)) != total_ex:
        print("[erro] foram geradas expressoes repetidas", file=sys.stderr)
        return 1

    caminho = Path(args.saida)
    texto = montar_texto(listas,
                         com_gabarito=not args.gabarito_separado,
                         quebra_pagina=args.quebra_pagina,
                         simbolos=simbolos)
    caminho.write_text(texto, encoding="utf-8")
    print(f"[ok] {caminho}  ->  {args.listas} listas x {args.exercicios} "
          f"exercicios = {total_ex} expressoes")

    if args.gabarito_separado:
        gab_path = caminho.with_name(caminho.stem + "_gabarito.txt")
        gab_path.write_text(montar_gabarito(listas), encoding="utf-8")
        print(f"[ok] {gab_path}  ->  gabarito das {args.listas} listas")

    if args.exemplo > 0:
        n = min(args.exemplo, args.listas)
        ex_path = Path(args.exemplo_saida)
        ex_path.write_text(
            montar_texto(listas[:n], com_gabarito=True, quebra_pagina=False,
                         primeira=1, total=args.listas, simbolos=simbolos),
            encoding="utf-8")
        print(f"[ok] {ex_path}  ->  amostra com as {n} primeiras listas")

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## Apêndice C — Dados brutos da avaliação

### C.1 `benchmark.md` gerado pelo agregador

```markdown
# Skill Benchmark: gerador-exercicios-aritmetica

**Model**: <model-name>
**Date**: 2026-07-26T22:05:37Z
**Evals**: 0, 1, 2 (3 runs each per configuration)

## Summary

| Metric | With Skill | Without Skill | Delta |
|--------|------------|---------------|-------|
| Pass Rate | 95% ± 8% | 76% ± 30% | +0.19 |
| Time | 415.4s ± 167.3s | 221.3s ± 113.5s | +194.1s |
| Tokens | 77255 ± 4522 | 37461 ± 10262 | +39795 |
```

### C.2 Observações do analista, registradas em `benchmark.json`

1. Eval-0 (subtração/PHP) não discrimina: 7/7 nas duas configurações. O baseline chegou sozinho a construção dígito a dígito, perfil fixo por folha e semente por aluno. É uma tarefa que o modelo já resolve bem — vale trocar por um caso mais difícil na próxima iteração.
2. Toda a vantagem veio do eval-1 (6/7 com skill vs 3/7 sem): o baseline falhou em deduplicação canônica, diagnóstico de causa raiz, exclusão de triviais e erro explícito quando o espaço é insuficiente — exatamente os quatro pontos que a skill ensina.
3. Eval-2: a única assertion perdida pelo baseline foi a discriminância dos parênteses (encontrado '(92 − 63) × 33 ÷ 3 ÷ 11' = 29 com e sem parênteses). Nenhuma das duas versões chegou a isso por acaso — a skill nomeia a propriedade, o baseline não a testa.
4. Custo: com a skill, ~2,1x tokens (77k vs 37k) e ~1,9x tempo (415s vs 221s). O ganho compensa para geradores que vão rodar muitas vezes; para uma folha única e simples o baseline entrega quase o mesmo.
5. Falha remanescente COM a skill (eval-1): o agente sobrescreveu a chave canônica da multiplicação para não-comutativa, e '3 × 7' e '7 × 3' saíram na mesma lista. A origem é uma inconsistência da própria skill — pool_tabuada tem ordens_distintas=True por padrão, enquanto o texto manda canonizar comutativos. Corrigir na iteração 2.
6. Eval-2 com skill: o grader encontrou 1 item não discriminante e 1 colisão em 200 listas porque a chave anti-repetição e o teste de discriminância eram calculados sobre a ÁRVORE, não sobre o texto impresso. Árvores diferentes podem imprimir a mesma expressão. Generalizável: dedup e verificação devem valer sobre o que o aluno lê.
7. Uma execução por configuração: o desvio-padrão da tabela é entre os 3 evals, não entre repetições. Não deve ser lido como variância do método.

### C.3 Estrutura do workspace de avaliação

```
gerador-exercicios-aritmetica-workspace/
└── iteration-1/
    ├── benchmark.json
    ├── benchmark.md
    ├── eval-0-subtracao-emprestimo-php/
    │   ├── eval_metadata.json
    │   ├── with_skill/run-1/{outputs/, grading.json, timing.json}
    │   └── without_skill/run-1/{outputs/, grading.json, timing.json}
    ├── eval-1-consertar-gerador-random/
    │   └── (mesma estrutura)
    └── eval-2-expressoes-parenteses/
        └── (mesma estrutura)
```

### C.4 Ambiente

| Item | Versão |
|---|---|
| Python | 3.11.15 |
| PHP | 8.4.21 (NTS, Zend Engine 4.4.21) |
| Dependências externas da biblioteca | nenhuma |
| Tamanho do pacote `.skill` | 26 KB |

---

*Documento gerado em 26 de julho de 2026.*
