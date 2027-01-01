---
lang: pt
key: research
title: Pesquisa
permalink: /pesquisa/
---
<p class="lead">Minha pesquisa se concentra em como incorporar conhecimento prévio a modelos de aprendizado de máquina, com garantias matemáticas. Esse conhecimento pode vir de um modelo mecanístico, como o balanço de populações em epidemiologia; de operadores que codificam um modelo físico reduzido ou aproximado, em métodos de kernel; da estrutura de uma equação de evolução; ou da opinião de especialistas, como as <em>views</em> de Black–Litterman em seleção de portfólios online.</p>

## Linhas da tese

Minha tese, *Informed Machine Learning with Guarantees: Prior Structure in Prediction, Identification and Decision*, estuda modelos em que uma estrutura conhecida é completada por uma parte aprendida. Ela se organiza em torno de quatro problemas.

### Predição: *splitting* neural de operadores

Muitas equações de evolução combinam um operador linear com um termo não linear. No modelo, o termo não linear é aprendido por uma rede neural $$N_\theta$$, e o operador linear $$L_\phi$$ pode ser conhecido ou depender de parâmetros $$\phi$$ a identificar:

$$
\widehat U' = L_\phi \widehat U + N_\theta(\widehat U).
$$

O *splitting* de operadores trata, então, cada parte com o método numérico adequado a ela. O foco é a estabilidade desses modelos.

### Identificação: taxas funcionais em epidemiologia

Em modelos compartimentais, o balanço de populações é conhecido, mas taxas como a de transmissão mudam com o tempo e com o estado da epidemia. O problema é recuperar as taxas $$u_\ell$$ a partir de observações parciais e ruidosas dos compartimentos $$\mathbf{x}$$:

$$
\mathbf{x}' = f_0(\mathbf{x}) + \sum_{\ell} u_\ell(t, \mathbf{x})\, f_\ell(\mathbf{x}).
$$

Trata-se de um problema inverso, em que o conhecimento prévio entra tanto pela estrutura do modelo compartimental quanto pela regularização.

### Identificação em espaços de kernel: kernels informados por física

Uma função $$h^*$$ é estimada a partir de amostras ruidosas, com a ajuda de um modelo físico reduzido ou aproximado, dado de antemão (por exemplo, uma equação diferencial com suas condições de contorno) e escrito com operadores lineares conhecidos $$\mathbf{A}_j$$:

$$
y_i = h^*(x_i) + \varepsilon_i, \qquad \mathbf{A}_j h^* \approx b_j.
$$

O problema é formulado em espaços de Hilbert com núcleo reprodutor, em que métodos de kernel e problemas inversos se encontram.

### Decisão: *views* de Black–Litterman em seleção de portfólios online

Na seleção de portfólios online, um investidor escolhe um portfólio $$\mathbf{w}_t$$ a cada período e depois observa os preços relativos $$\mathbf{x}_t$$. A perda é a log-riqueza do período com sinal trocado:

$$
f_t(\mathbf{w}) = -\log \langle \mathbf{w}, \mathbf{x}_t \rangle.
$$

O modelo de Black–Litterman combina um equilíbrio de mercado com as opiniões de especialistas. O objetivo é entender o uso dessas opiniões no aprendizado online.

## Outros temas

### Inversão sísmica e redes informadas por física

No projeto IMPA–Petrobras, a velocidade de propagação $$c$$ no subsolo é recuperada a partir dos sismogramas $$r$$, por meio do problema de otimização

$$
\min_c \tfrac12 \lVert G(c) - r \rVert^2 + \alpha R(c),
$$

em que $$G$$ é dado por uma equação de onda. Entre as publicações sobre esse tema estão arquiteturas neuroespectrais, desenvolvidas em coautoria, em que a equação de evolução é projetada em uma base espectral e os coeficientes são integrados por uma EDO neural, o que impõe causalidade no tempo.

### Escoamentos em redes fluviais

Uma rede fluvial é modelada como um grafo orientado: cada canal é uma aresta, com suas próprias equações, e cada junção é um vértice. Em um canal, as equações de águas rasas para a velocidade $$u$$ e a profundidade $$h$$, linearizadas em torno de um escoamento estacionário e uniforme $$(U, H)$$, formam um sistema hiperbólico:

$$
\frac{\partial \mathbf{w}}{\partial t} + \mathbf{A} \frac{\partial \mathbf{w}}{\partial x} = 0, \qquad \mathbf{w} = \begin{pmatrix} u \\ h \end{pmatrix}, \qquad \mathbf{A} = \begin{pmatrix} U & g \\ H & U \end{pmatrix}, \qquad \lambda = U \pm \sqrt{gH}.
$$

A boa colocação do problema depende do número de condições de compatibilidade em cada junção e do número de condições de contorno em cada extremidade aberta. A contagem vem das ondas que se afastam do ponto. Se $$\mathbf{A}$$ tem $$n$$ autovalores, $$r$$ deles negativos, uma confluência de dois canais em um só exige $$n + r$$ condições, e uma bifurcação exige $$2n - r$$. No escoamento subcrítico, $$n = 2$$ e $$r = 1$$, e ambas exigem três. Elas vêm dos balanços de massa e de quantidade de movimento na junção dos canais $$i$$, $$j$$ e $$k$$, de larguras $$B_i$$, $$B_j$$ e $$B_k$$:

$$
B_i\, u(t, x_i) \pm B_j\, u(t, x_j) = B_k\, u(t, x_k), \qquad h(t, x_i) = h(t, x_j) = h(t, x_k),
$$

em que o sinal depende do tipo de junção. A mesma contagem vale para um leito móvel, cujo nível $$e$$ muda à medida que o escoamento transporta sedimentos. No modelo de Gradowczyk, com vazão de sólidos $$Q_s(u, h)$$ por unidade de largura,

$$
\frac{\partial u}{\partial t} + u \frac{\partial u}{\partial x} + g \frac{\partial (h + e)}{\partial x} = 0, \qquad \frac{\partial h}{\partial t} + \frac{\partial (uh)}{\partial x} = 0, \qquad \frac{\partial e}{\partial t} + \frac{\partial Q_s}{\partial x} = 0.
$$

O sistema linearizado tem um terceiro autovalor, próximo de zero quando o transporte de sedimentos é fraco. Quando ele é positivo e o escoamento é subcrítico, uma confluência exige quatro condições, e a condição adicional é o balanço de massa de sólidos.

## Publicações

{% include publications.html %}

## Projetos

<ul class="dated">
<li><span class="when">2023–2026</span><span class="what"><strong>IMPA – Petrobras</strong> (Centro de Projetos e Inovação do IMPA). Inversão sísmica com redes neurais informadas por física e quantificação de incerteza. Bolsista de projeto.</span></li>
<li><span class="when">2023</span><span class="what"><strong>IMPA – Hurb.</strong> Estimação de demanda e precificação de pacotes de viagem.</span></li>
</ul>
