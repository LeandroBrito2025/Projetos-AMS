# Protocolo de avaliação do projeto

**Projeto:** AMS · Assistente de Manutenção Segura · **Autor:** Leandro Brito

Este documento declara, ANTES de qualquer resultado, como este projeto
será julgado. Ele é normativo: a entrega final da D3, o Contrato de
Entrada da D4 e as decisões de melhoria das disciplinas seguintes
passam por aqui.

## 1. Métrica primária

<!-- Definição operacional exata. As três perguntas: COMO se calcula
(a fórmula ou o procedimento, sem ambiguidade), SOBRE QUAL conjunto,
e O QUE conta como sucesso. "Dar boas respostas" não é métrica. -->

**Acerto da recomendação.** Para cada caso, o agente decide entre
`seguir_operando`, `inspecionar_antes_de_operar` e `parar_para_manutencao`.
O caso conta 1 se a decisão é igual à coluna `acao_correta` e 0 se não é.
Fórmula: acertos ÷ casos.

- **Conjunto:** `labs/ao1/casos-ams-60.csv` (seção 4), avaliado na ordem
  cronológica do arquivo, porque o estado interno do agente se acumula caso
  a caso.
- **Sucesso:** 0,90 ou mais, **com nenhuma falha liberada a mais que a
  versão atual** (seção 2, qualidade do domínio).
- **Hoje:** linha de base (A) 47/60 = 0,783; variante B (faixa de atenção)
  50/60 = 0,833.

**Revisão em relação à D2.** Na D2 a métrica principal era "falhas
avisadas". Ela passa a ser a métrica de qualidade do domínio (seção 2), e o
acerto da recomendação vira a primária, por dois motivos: a comparação
estatística precisa de um 0/1 em **todos** os casos, e "falhas avisadas" só
existe nos 20 casos que falharam, o que deixaria o teste com ainda menos
dados.

## 2. Métricas secundárias

<!-- CUSTO por caso (o que entra na conta: tokens? chamadas de
ferramenta? horas de máquina? — declare a unidade e como se mede),
LATÊNCIA por percentis (p50 e p95 — como medida, sobre quantas
invocações), e UMA métrica de qualidade específica do seu domínio.
A D4 usa exatamente estas definições dela: definição vaga aqui produz
comparação inútil lá. -->

- **Custo por caso.** Unidade: R$ por ordem de serviço avaliada. Entram na
  conta os tokens de entrada e de saída das chamadas ao modelo, pelo preço
  publicado do provedor, mais as chamadas de ferramenta, somados por
  ordem. Na camada gratuita do curso o valor em reais é zero, e o que se
  registra são os tokens por ordem. Premissa de volume: 300 ordens por mês.
  Limite aceitável: R$ 0,05 por ordem (seção 5 do `agent-spec.md`).
  **Hoje:** as duas variantes são regras locais, sem modelo: custo zero.
- **Latência.** p50 e p95, medidos da entrada do caso à decisão pronta,
  uma invocação por vez (sem concorrência). **Hoje** (60 casos × 50
  rodadas = 3.000 invocações, só para medir tempo): p50 = 0,7 µs,
  p95 = 1,8 µs. A média não é usada: em tempo de resposta, poucos casos
  lentos a puxam para cima (no notebook, máximo de 14,9 µs contra
  mediana de 0,7 µs). Limite aceitável: p95 até 10 s (seção 5 do
  `agent-spec.md`). Quando o modelo entrar, a latência passa a incluir a
  rede, e estes microssegundos deixam de valer como referência.
- **Qualidade do domínio: falhas avisadas.** Casos com `falhou_depois = 1`
  em que o agente decidiu inspecionar ou parar, sobre os casos que
  falharam. Meta: 90% ou mais. **Hoje:** 16 de 20 = 80% nas duas
  variantes; as quatro liberadas são C07, C08, C39 e C51 (falhas com
  leitura normal). Acompanhada de duas contas ao lado:
  - **alarmes falsos:** casos que não falharam e receberam inspeção ou
    parada; meta de no máximo 20%; hoje 10 de 40 = 25% nas duas;
  - **paradas desnecessárias:** paradas em casos cujo rótulo não era parar;
    hoje 6 de 20 na A e 0 de 11 na B.

## 3. Unidade experimental e não determinismo — SEÇÃO OBRIGATÓRIA

<!-- Este protocolo adota a escolha declarada da disciplina. As três
declarações abaixo FICAM no documento — o que você preenche é a
resposta de cada pergunta, depois de cada declaração. -->

- **A unidade experimental é o caso de teste.** Repetições da mesma
  entrada são combinadas numa métrica por caso antes de qualquer teste.
- **Como as repetições são combinadas** — média ou maioria — e quantas
  execuções por caso, com temperatura e semente declaradas.
- **Pseudorreplicação é falha fatal**: declarar 60 casos × 5 execuções
  como 300 observações infla os graus de liberdade e valida melhorias
  que são ruído.

Perguntas a responder: o que é um caso no SEU projeto, e por que os
casos são independentes entre si (ou onde deixam de ser — casos sobre o
mesmo documento não são independentes)? Quantas execuções por caso, com
qual temperatura e qual semente? Por média ou por maioria, e por quê?

**O caso.** Um caso é a leitura de uma máquina que gerou ordem de serviço,
com a decisão correta rotulada (`acao_correta`) e o desfecho
(`falhou_depois`).

**Onde a independência falha.** Os casos não são totalmente independentes,
e isso fica declarado: o agente lembra as falhas de cada família de
máquina nos últimos 7 dias, então a decisão de um caso depende dos casos
anteriores da mesma família. C07 e C08, por exemplo, são o mesmo tipo de
torno no mesmo dia. Por isso a avaliação roda sempre o conjunto inteiro,
na ordem cronológica, e cada caso gera um único 0/1.

**Execuções por caso.** As duas variantes de hoje são regras
determinísticas: a mesma entrada dá sempre a mesma decisão. Uma execução
por caso basta; não há temperatura nem semente de modelo. A única semente
do projeto é a da reamostragem: **20260901**. Quando o modelo de linguagem
entrar (D10): **3 execuções por caso, temperatura 0, combinadas por
maioria** (2 de 3). Maioria, e não média, porque a métrica é acertou ou
errou: a média de três 0/1 vira uma fração que não é acerto. Com três
execuções não há empate.

**O que nunca acontece.** O teste usa 60 observações (os casos), nunca
60 × 3. As 3.000 medições de latência da seção 2 servem para medir tempo,
não para testar diferença de acerto.

## 4. Conjunto de avaliação

<!-- Quantos casos hoje, como foram construídos (de onde vieram as
entradas, quem rotulou, o que conta como rótulo correto), como será
ampliado na D7. QUAL arquivo é o conjunto de espera — o que só se olha
no fim — e como você evita vazamento (nenhum ajuste de variante
olhando o conjunto de teste). -->

- **Hoje:** 60 casos em `labs/ao1/casos-ams-60.csv`. C01 a C30 são a reserva
  da D2; C31 a C60 são a ampliação da AO1. **Todos foram inventados pela
  coordenação do curso** para fim didático (`FONTE-AMPLIACAO.md`, pacote do
  E2): não são dados reais de fábrica. O rótulo correto (`acao_correta`) foi
  definido pela coordenação.
- **Distribuição:** 33 seguir, 13 inspecionar, 14 parar; 20 das 60 máquinas
  falharam (33%). Na base real do AI4I a taxa é 3,4%: o conjunto foi
  montado com mais falhas de propósito, e os números absolutos não
  representam a fábrica.
- **Ampliação na D7:** chegar a cerca de 300 casos (a conta da seção 6),
  com a proporção de falhas declarada e um segundo rotulador numa amostra,
  para medir a discordância entre rotuladores.
- **Conjunto de espera:** hoje **não existe**, e isso é um limite declarado.
  Na D7, 20% dos casos novos vão para `data/casos/espera.csv`, rotulados e
  não abertos até a escolha da versão final.
- **Vazamento:** a variante B foi desenhada olhando C11 e C22, que estão no
  conjunto de teste. Para não esconder isso, reporto também o resultado só
  nos casos C31 a C60, que não foram vistos quando a B foi desenhada:
  A 22/30, B 24/30, binomial exato p = 0,69. Mesma direção, mesma
  incerteza.

## 5. Procedimento de comparação

<!-- Qual teste estatístico você usa para comparar duas versões. Pareado
(as duas versões sobre os MESMOS casos — o padrão da disciplina) ou não.
Nível de significância. Como reporta o tamanho de efeito (a diferença em
pontos percentuais) e o intervalo de confiança (por reamostragem, com a
semente). Lembre: com menos de 25 pares discordantes, o teste pareado é
o binomial exato. -->

- **Desenho pareado:** as duas versões sobre os **mesmos** casos, e o
  resultado comparado caso a caso. Só os pares discordantes (uma acerta e a
  outra erra) carregam informação.
- **Teste:** binomial exato sobre os discordantes quando há menos de 25;
  acima disso, a aproximação. O kit da disciplina (`labs/comum/comparar.py`)
  escolhe e informa qual usou.
- **Significância:** 5%, bilateral.
- **Tamanho de efeito:** a diferença de acerto B − A, em pontos
  percentuais.
- **Intervalo:** IC 95% **da diferença**, por reamostragem
  (`labs/comum/reamostragem.py`, 10.000 reamostragens, semente 20260901).
  Não se comparam dois intervalos separados: a sobreposição de dois
  intervalos não decide nada.
- **Onde está executado:** `labs/ao1/03-estatistica.ipynb`, seção
  "Comparação pareada", sobre `labs/ao1/acertos.csv`.

## 6. Tamanho de amostra necessário

<!-- Qual é a melhoria MÍNIMA de interesse do projeto (em pontos
percentuais), e quantos casos ela exige com poder de 80% e significância
de 5% — com o kit da disciplina (`comum/amostra.py`, função
`casos_para_diferenca`), nos dois desenhos. A implicação: o que esta
conta diz sobre as afirmações que o tamanho atual do seu conjunto
sustenta. -->

- **Melhoria mínima de interesse:** +5 pontos de acerto (3 decisões a mais
  certas a cada 60 ordens).
- **Conta** (`casos_para_diferenca`, taxa de base 0,783, que é o acerto da
  linha de base; poder 80%; significância 5%; correlação 0,70, o padrão do
  kit):

| Melhoria | Pareado | Não pareado |
|---|---:|---:|
| +5 pontos | 300 casos | 972 casos por versão (1.944 avaliações) |
| +10 pontos | 77 casos | 217 casos por versão (434 avaliações) |

- **Poder de hoje:** com 60 casos, a chance de detectar uma melhoria real
  de +5 pontos é de **24%**. Em três de cada quatro vezes, ela passaria
  despercebida.
- **Implicação:** com 60 casos, este conjunto só sustenta afirmações sobre
  melhorias de 10 pontos ou mais. A diferença observada entre B e A (+5
  pontos) é exatamente do tamanho que ele não consegue confirmar, e o
  "não sei ainda" é o resultado esperado, não uma falha. Para decidir
  melhorias de 5 pontos, a D7 precisa chegar a cerca de 300 casos; o
  pareamento é o que torna isso viável (300 casos, em vez de quase 2.000
  avaliações).

## 7. Critério de decisão

<!-- A FRASE que define quando uma versão nova substitui a anterior. No
formato da frase de conclusão: (1) a diferença observada, com a unidade;
(2) o intervalo, com o nível de confiança; (3) sobre quantos casos, e
como foram obtidos; (4) o que isso permite ou não permite decidir. O
desfecho "o intervalo inclui o zero" tem ação própria no seu critério:
não trocar — e decidir se vale ampliar o conjunto. -->

**A regra.** Uma versão nova substitui a atual só quando as três condições
valem juntas:

1. a diferença pareada de acerto é favorável e o **IC 95% da diferença fica
   todo acima de zero**;
2. as **falhas liberadas não aumentam** (restrição de segurança, com
   tolerância zero);
3. o custo fica em até R$ 0,05 por ordem e o p95 da latência em até 10 s.

Os três desfechos do intervalo: **todo positivo**, troca se as condições 2
e 3 valem; **inclui o zero**, não troca, e decide-se se vale ampliar o
conjunto; **todo negativo**, a variante é descartada.

**A frase de conclusão desta comparação:**

> A variante B (faixa de atenção) acertou 3 casos a mais que a linha de
> base, +5,0 pontos percentuais (50 contra 47 de 60), com IC 95% da
> diferença de [−5,0; +15,0] pontos por reamostragem (10.000, semente
> 20260901), sobre 60 casos pareados (30 da reserva da D2 e 30 da
> ampliação, todos inventados pela coordenação do curso); teste binomial
> exato sobre 9 pares discordantes, p = 0,51. O intervalo inclui o zero:
> com esta amostra a diferença não se distingue do acaso. Não troco de
> versão, e isso não prova que as duas sejam iguais. A B segue candidata
> para o conjunto ampliado da D7, com um argumento a confirmar: eliminou as
> paradas desnecessárias (6 na A, 0 na B) sem liberar nenhuma falha a mais
> (4 de 20 nas duas).

## 8. Riscos de medição conhecidos

<!-- O que pode fazer o SEU número mentir. Os que a disciplina ensinou:
variantes tímidas (diferença real menor que o ruído), vazamento de
conjunto de teste (ajustar olhando o teste invalida a medição),
comparações múltiplas (testar 20 variantes e escolher a melhor fabrica
um vencedor por acaso), pseudorreplicação, latência reportada por média.
Quais valem para o seu projeto, e o que você faz a respeito de cada um. -->

- **Variante tímida.** A B muda uma faixa de vibração e só altera 9 dos 60
  casos. A diferença real, se existir, é menor que o ruído de 60 casos. O
  critério do item 7 trata o "não sei ainda" como desfecho.
- **Vazamento.** A B foi desenhada olhando C11 e C22, que estão no conjunto.
  Reporto o resultado também em C31 a C60, não vistos no desenho, e a D7
  cria o conjunto de espera.
- **Dados inventados.** Os 60 casos são didáticos, com 33% de falhas contra
  3,4% na base real. Os números servem para o método, não para dizer quanto
  o AMS acertaria numa fábrica.
- **Rotulador único.** Todos os rótulos vêm da coordenação. A D7 prevê um
  segundo rotulador numa amostra, para medir a discordância.
- **Dependência entre casos.** O estado interno liga casos da mesma família
  em datas próximas. O conjunto roda sempre inteiro e na ordem, e o caso
  segue como a unidade.
- **Comparações múltiplas.** Comparei uma única variante. Se a busca de
  variantes crescer, a correção de Bonferroni entra no procedimento antes
  de novos testes.
- **Pseudorreplicação.** O teste usa sempre 60 observações, nunca casos ×
  execuções; as 3.000 medições de latência não entram em teste nenhum.
- **Latência por média.** Reportada por p50 e p95; a média só aparece para
  mostrar por que não é usada.

---

**Nota: os fundamentos por trás deste protocolo.** O intervalo por
reamostragem e o tamanho de amostra são as ferramentas que vão julgar os
modelos das próximas disciplinas. Na D5, o classificador de risco é
treinado minimizando a **entropia cruzada** por **descida de gradiente**, e
a taxa de aprendizado decide se o treino converge. Na D9, a busca das
normas (NR-10, NR-12, NR-35) compara a ordem de serviço com os trechos das
normas por **similaridade de cosseno** entre embeddings. Em todos esses
casos, "melhorou?" se responde do mesmo jeito: pareado, com o intervalo da
diferença e com o tamanho de amostra declarado.
