#

- Problemas NP-Completos não admitem algoritmos eficientes, mas mesmo assim ainda são linguagem decidívies, regulares.

Problemas intratáveis, são problemas que não há algoritmos eficientes para decidí-los 

Problemas indecidíveis, são problemas que não há algortimos para decídi-los, são além de difícies, e sim impossíveis de decidir.

Obs: É considerável que instâncias muito grandes para problemas intratavéis podem ser impossíveis de serem resolvidas, por limitação físicas de espaço e de tempo.

**Complexidade de Tempo**, refere-se ao número de transições que ela executa antes de *parar* em função do tamanho da entrada.

**Complexidade de Espaço**, refere-se a quantidade de células da fita utilizadas antes de *parar* em função do tamanho da entrada. 

A notação poli(n), é usada para se referir a uma função que seja assintoticamente limitada por um polinômio em n, ou seja, se f(n) = O(n^r) para algum r pertencente aos naturais constante e independente de n, dessa forma, f(n) = poli(n).

**Complexidade de tempo ou espaço *polinomial* :** se uma MT M tem complexidade de tempo poli(n), dizemos que M é *polinomial*. Se M tem complexidade de espaço poli(n), dizemos que M é de *espaço polinomial*.
OBS: a fuunção poli(n) não precisa ser necessariamente um polinômio, mas sim ser limitada por um. 

**Complexidade de tempo polinomial em MTNs**, uma MTN é polinomial se, dada uma entrada de tamanho n, todos os ramos da árvore de computações possíveis têm profundidade poli(n).

**Complexidade de tempo exponencial**, se uma MT M tem complexidade de tempo O(2^poli(n)), dizemos que M é exponencial.

## As Classes P, NP, PSPACE e EXP
**Decisão em tempo polinomial**, dizemos que uma linguagem L é decidível em tempo polinomial se existe uma MT polinomial que decide L. E, dizemos que uma linguagem é decidível em tempo polinomial não determinístico se existe uma MTN polinomial que decide L.

**Decisão em espaço polinomial**, diz que uma linguagem L é
decidível em espaço polinomial se existe uma MT de espaço polinomial que decide L. E, diz que uma linguagem L é decidível em espaço polinomial não determinístico se existe uma MTN que decide L em espaço polinomial.

***Exercício 9.1: fazer a def. para tempo exponencial***

**A classe P**, o conjunto de todas as linguagens decidíveis deterministicamente em tempo polinomial é denotado por *P*.
**A classe NP**, o conjunto de todas as linguagens decidíveis não deterministicamente em tempo polinomial é denotado por *NP*.
**A classe PSPACE**, o conjunto de todas as linguagens decidíveis deterministicamente em espaço polinomial é denotado por *PSPACE*.
**A classe EXP**, conjunto de todas as linguagens decidívies deterministicamente em tempo exponencial é denotado por *EXP*.

*Provar que P está contido igual em NP*.
*Provar que P, NP, PSPACE, EXP*

**A classe TIME(f(n))**, é o conjunto de todas as linguagens que podem ser decididas por uma MT com complexidade de tempo c.f(n) para alguma constante c.
EX:-> Time(n³), é o conjutno de todas as linguagens que podem ser decididas por uma MT que execute no máximo, c.|x|³ transições, para alguma constante c>0. para qualquer string x fornecida como entrada.

**A classe SPACE(f(n))**, é o conjunto de troas as linguagnes que pode ser decididas por uma MT com complexidade de espaço c.f(n), para alguma constante c.

***Exercícios 9.3 à 9.9***


- **A Classe NP**
-> Mais facil **decidir** se existe uma solução para uma dada instância de um problema ou **verificar** se uma solução entregue a nós está correta

**Decidir ou Verificar**,

**Certificado e Verificadores Polinomiais**, seja L ⊆ Σ^∗ um problema de decisão. Dizemos que o problema de L pode ser *verificado* em tempo polinomial se existe uma MT polinomial Vl, chamada de verificador de L, e existe um polinômio poly(n) tal que o seguinte é satisfeito:
(a) Para cada string x pertence a L, existe pelo menos uma string c pertecente a Σ^*, chamada de certficado de x talque, Vl(x,c) = 1. Além disso, a string c é no máximo "polinomialmente grande" em funçaõ de |x|. Mais precisamente, |c| = poly(|x|).
(b) Por outro lado, se x não pertence a L, então ∀c ∈ Σ^∗, VL(x, c) = 0 (em outras palavras, se x é uma instância falsa de L, qualquer string c (candidato a certificado) passado, o verificador Vl vai semrpe rejeitar a entrada).

***Exercício 10.1**
***Exercício 10.2** (Usar a ideia de ter em mão o Grafo G e um certificado c (permutação do conjunto V(G), tal que, precisa verificar, primeiro verifica se c é uma permutação válida de V(G)(basta ver se não há repetições na permutação dada e que ela possui |c| = n sendo n = |V(G)|), após isso, basta fornecer um algoritmo que faz essa verificação (descrever um algoritmo que vai pegar i e i+1 na sequencia e testar se a aresta ii+1 está no E(G) ou se somente há uma aresta entre eles)(pode usar que o algoritmo recebe a matris de adjacência do grafo, podendo consultar direto na matriz se M[i][i+1] != 0 para todos os pares da permutação e M[n][1] != 0, temos que o grafo é Hamiltoniano).

Teorema: Seja L contida igual em Sigma^* se L pertence a *P*, então L pode ser verificada em tempo polinomial.

Teorema: Seja V a classe de problemas que podem ser verificados em tempo polinomial, então V = NP.

**Redefinindo a classe NP(equivalente)**, uma linguagem L ⊆ Σ^∗ está em NP, se existe um polinômio p:N->N e uma MT M com complexidade de tempo polinomial (esta MT é a chamada verificador de L) talque ∀x ∈ Σ^∗:
**x ∈ L ⇔ ∃u ∈ Σ^(p(|x|)); M(x,u) = 1
Para x ∈ L e u ∈ Σ^(p(|x|)) satisfazendo M(x,u) = 1, a string u é chamada de certificado de x (com relação à linguagem L e à MT M).

***Exercícios: 10.3 à 10.5***

- **NP-Completude**

**Redução em tempo polinomial**, sejam L1 e L2 linguagens sobre Σ. Dizemos que L1 é polinomialmenteredutível à L2 se existe uma MT polinomial T tal que x ∈ L1 ⇔ R(x) ∈ L2. Nesse caso escrevemos, L1 <=p L2. Para simplificar, diremos, L1 é redutível a L2 (ao invés de polinomialmente redutível).
***Exercício 11.1**
**Teorema**, se L1 <=p L2 e L2 pertence a P, então L1 pertence a P.

**Problemas NP-dificeis**, a classe NP-díficl é o conjunto de problemas de decisão L tal que ∀L' ∈ NP, L' ≤p L. Se L ∈ NP-difícil, normalmente dizemos que L é
NP-difícil

**Problemas NP-Completos**, a classe NP-Completo é conjunto de problemas de decisão L tal que o seguinte é satisfeito:
	- L é NP-difícil
	- L pertence a NP
	Dizemos também que L é NP-Completo no caso em que L pertence a NP-Completo.

***Terorema** Seja L pertencente a NP-completo. Se L pertence a P, então P = NP. Prova: Suponha que o problema NP-completo L esteja contido na classe P. Seja L' um problema qualquer de NP. Como L é NP-completo, então L' ≤p L, e portanto, pelo Teorema 11.1.1, L' ∈ P. Consequentemente NP ⊆ P. Como P ⊆ NP (ver Exercício 9.2), então P = NP.

**Teorema de Cook-Levin** Lsat é NP-Completo.
*Corolário* se Lsat admite um algoritmo polinomial, então P=NP.

Exercício 11.2

**Problemas de Buscas, Otimização e Decisão**











