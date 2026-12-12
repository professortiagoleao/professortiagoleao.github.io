---
title: "Vagão de minério em plano inclinado"
collection: talks
type: "Exercício de Física"
permalink: /talks/vagao-minerio-plano-inclinado
venue: "Mecânica Clássica"
date: 2026-12-08
---

<div style="text-align: center; margin-bottom: 30px;">
  <h2 style="color: #00e5c3; font-weight: bold; margin-bottom: 5px;">Vagão de minério em plano inclinado</h2>
  <p style="margin: 0;"><strong>Professor:</strong> Tiago Leão | <strong>Data:</strong> 8 de dezembro de 2026</p>
</div>

---

## Enunciado

Um vagão de minério tem massa própria de \(600\ \text{kg}\) e capacidade de carga de \(8\ \text{t}\). Quando carregado, ele é abandonado do repouso no topo de um declive de \(30^\circ\) e percorre um trajeto total de \(4\ \text{km}\) até um amortecedor no ponto final.

Sabe-se que:

- \(50\%\) do percurso ocorre no declive de \(30^\circ\);
- o restante do percurso ocorre em um trecho plano horizontal;
- no declive, o coeficiente de atrito com os trilhos é \(\mu_d = 0{,}06\);
- no trecho plano, o coeficiente de atrito é \(\mu_p = 0{,}1\);
- no ponto final, o vagão carregado é parado por um amortecedor e a carga é liberada;
- a energia do impacto é absorvida por um mecanismo, acoplado ao amortecedor, que aplica um impulso durante \(0{,}6\ \text{s}\) em outro vagão vazio, inicialmente em repouso no ponto final, para lançá-lo de volta até o topo do declive;
- no retorno, o vagão vazio sofre apenas o atrito de \(\mu_r = 0{,}05\) em todo o trajeto;
- considere \(g = 10\ \text{m/s}^2\) e despreze a resistência do ar e as perdas na transição entre o declive e o plano;
- \(\sen 30^\circ = 0{,}5\);
- \(\cos 30^\circ = 0{,}87\).

## Calcule

a) a altura do ponto de liberação do vagão carregado em relação ao amortecedor;  
b) a velocidade do vagão carregado ao final do declive;  
c) a energia cinética no fim do declive na descida do vagão;  
d) a energia cinética do vagão carregado no momento do impacto com o amortecedor de parada;  
e) o trabalho realizado pela força de atrito no trecho plano com o vagão carregado;  
f) o impulso necessário para lançar o vagão vazio do ponto final até o topo do declive;  
g) a força média aplicada ao vagão vazio durante os \(0{,}6\ \text{s}\) de atuação do impulso;  
h) a energia cinética do vagão, no início do declive no retorno (com vagão vazio).

---

## Dados

\[
\begin{aligned}
m_v &= 600\ \text{kg} && \text{(massa do vagão vazio)} \\
m_{\text{carga}} &= 8\ \text{t} = 8000\ \text{kg} \\
m_c &= m_v + m_{\text{carga}} = 8600\ \text{kg} && \text{(massa do vagão carregado)} \\
d &= 4000\ \text{m} && \text{(percurso total)} \\
d_d &= 2000\ \text{m} && \text{(trecho no declive)} \\
d_p &= 2000\ \text{m} && \text{(trecho plano)} \\
\theta &= 30^\circ \\
\mu_d &= 0{,}06,\quad \mu_p = 0{,}10,\quad \mu_r = 0{,}05 \\
g &= 10\ \text{m/s}^2,\quad \sen 30^\circ = 0{,}5,\quad \cos 30^\circ = 0{,}87
\end{aligned}
\]

---

<!-- INÍCIO DO BOTÃO DE RESOLUÇÃO -->
<details style="margin-top: 30px; background-color: #f4f4f4; padding: 15px; border-radius: 8px; border-left: 4px solid #00e5c3; cursor: pointer;">
  <summary style="font-size: 1.2em; font-weight: bold; color: #00e5c3; text-align: center; outline: none;">
    👉 Clique aqui para ver a Resolução Completa
  </summary>
  
  <div style="margin-top: 25px; padding-top: 15px; border-top: 1px solid #ccc;">

A resolução utiliza o formalismo integral para o trabalho e o impulso:

\[
W = \int F\,dx, \qquad I = \int F\,dt.
\]

Como as forças são constantes em cada trecho, as integrais se reduzem a produtos, mas o método é geral.

### a) Altura do ponto de liberação

Parametrizando o declive por \(s \in [0, d_d]\), a altura é a integral da componente vertical:

\[
h = \int_0^{d_d} \sen\theta \, ds = \sen\theta \int_0^{d_d} ds = d_d \sen\theta.
\]

\[
h = 2000 \cdot 0{,}5 = 1000\ \text{m}.
\]

\[
\boxed{h = 1000\ \text{m}}
\]

---

### b) Velocidade do vagão carregado ao final do declive

No declive, a força resultante ao longo de \(s\) é constante:

\[
F_R = m_c g \sen\theta - \mu_d m_c g \cos\theta.
\]

O trabalho realizado é

\[
W_R = \int_0^{d_d} F_R \, ds = F_R \, d_d.
\]

Pelo teorema trabalho–energia cinética:

\[
W_R = \int_{v_0}^{v} \frac{d}{dt}\left(\frac12 m_c v^2\right) dt
= \frac12 m_c v^2 - \frac12 m_c v_0^2.
\]

Como \(v_0 = 0\):

\[
\frac12 m_c v^2 = F_R \, d_d
\quad\Rightarrow\quad
v^2 = 2g\left(\sen\theta - \mu_d \cos\theta\right) d_d.
\]

\[
v^2 = 2 \cdot 10 \left(0{,}5 - 0{,}06 \cdot 0{,}87\right) \cdot 2000
= 17912.
\]

\[
\boxed{v \approx 133{,}8\ \text{m/s}}
\]

---

### c) Energia cinética no fim do declive

\[
E_{c,d} = \int_0^{v} \frac{d}{dt}\left(\frac12 m_c v^2\right) dt = \frac12 m_c v^2.
\]

\[
E_{c,d} = \frac12 \cdot 8600 \cdot 17912 = 77\,021\,600\ \text{J}.
\]

\[
\boxed{E_{c,d} \approx 7{,}70 \times 10^7\ \text{J}}
\]

---

### d) Energia cinética no impacto com o amortecedor

No trecho plano, o atrito é constante e oposto ao movimento:

\[
W_{at,p} = \int_0^{d_p} (-\mu_p m_c g) \, dx
= -\mu_p m_c g \int_0^{d_p} dx
= -\mu_p m_c g \, d_p.
\]

\[
W_{at,p} = -0{,}1 \cdot 8600 \cdot 10 \cdot 2000 = -1{,}72 \times 10^7\ \text{J}.
\]

Pelo teorema trabalho–energia:

\[
E_{c,f} = E_{c,d} + W_{at,p}.
\]

\[
E_{c,f} = 77\,021\,600 - 17\,200\,000 = 59\,821\,600\ \text{J}.
\]

\[
\boxed{E_{c,f} \approx 5{,}98 \times 10^7\ \text{J}}
\]

---

### e) Trabalho do atrito no trecho plano

Já calculado por integração:

\[
W_{at,p} = \int_0^{d_p} (-\mu_p m_c g) \, dx = -\mu_p m_c g \, d_p.
\]

\[
\boxed{W_{at,p} = -1{,}72 \times 10^7\ \text{J}}
\]

---

### f) Impulso para lançar o vagão vazio até o topo

No retorno, o vagão vazio sofre atrito em todo o trajeto. A energia mínima necessária no ponto final é a soma das integrais de trabalho resistente.

**Trecho plano:**

\[
|W_{at,p}^{(r)}| = \int_0^{d_p} \mu_r m_v g \, dx
= \mu_r m_v g \, d_p = 6{,}0 \times 10^5\ \text{J}.
\]

**Declive (subida):** o peso realiza trabalho

\[
W_P = -\int_0^{d_d} m_v g \sen\theta \, ds
= -m_v g \sen\theta \, d_d = -m_v g h = -6{,}0 \times 10^6\ \text{J},
\]

e o atrito:

\[
|W_{at,d}^{(r)}| = \int_0^{d_d} \mu_r m_v g \cos\theta \, ds
= \mu_r m_v g \cos\theta \, d_d = 5{,}22 \times 10^5\ \text{J}.
\]

Energia cinética inicial necessária:

\[
E_{c,0} = m_v g h + \mu_r m_v g \, d_p + \mu_r m_v g \cos\theta \, d_d.
\]

\[
E_{c,0} = 6{,}0 \times 10^6 + 6{,}0 \times 10^5 + 5{,}22 \times 10^5
= 7{,}122 \times 10^6\ \text{J}.
\]

Velocidade inicial:

\[
v_0 = \sqrt{\frac{2E_{c,0}}{m_v}}
= \sqrt{\frac{2 \cdot 7{,}122 \times 10^6}{600}}
\approx 154{,}1\ \text{m/s}.
\]

O impulso é a integral da força no tempo:

\[
I = \int_0^{\Delta t} F(t) \, dt = \Delta p = m_v v_0.
\]

\[
I = 600 \cdot 154{,}1 \approx 9{,}25 \times 10^4\ \text{N}\cdot\text{s}.
\]

\[
\boxed{I \approx 9{,}25 \times 10^4\ \text{N}\cdot\text{s}}
\]

---

### g) Força média durante \(0{,}6\ \text{s}\)

Por definição de força média:

\[
F_m = \frac{1}{\Delta t} \int_0^{\Delta t} F(t) \, dt = \frac{I}{\Delta t}.
\]

\[
F_m = \frac{9{,}25 \times 10^4}{0{,}6} \approx 1{,}54 \times 10^5\ \text{N}.
\]

\[
\boxed{F_m \approx 1{,}54 \times 10^5\ \text{N} \approx 154\ \text{kN}}
\]

---

### h) Energia cinética no início do declive no retorno

A energia cinética ao iniciar a subida é a energia inicial menos o trabalho do atrito no trecho plano:

\[
E_{c,i} = E_{c,0} - \int_0^{d_p} \mu_r m_v g \, dx
= E_{c,0} - \mu_r m_v g \, d_p.
\]

\[
E_{c,i} = 7{,}122 \times 10^6 - 6{,}0 \times 10^5 = 6{,}522 \times 10^6\ \text{J}.
\]

\[
\boxed{E_{c,i} \approx 6{,}52 \times 10^6\ \text{J}}
\]

---

## Resumo das respostas

| Item | Resultado |
|------|-----------|
| a) | \(h = 1000\ \text{m}\) |
| b) | \(v \approx 133{,}8\ \text{m/s}\) |
| c) | \(E_{c,d} \approx 7{,}70 \times 10^7\ \text{J}\) |
| d) | \(E_{c,f} \approx 5{,}98 \times 10^7\ \text{J}\) |
| e) | \(W_{at,p} = -1{,}72 \times 10^7\ \text{J}\) |
| f) | \(I \approx 9{,}25 \times 10^4\ \text{N}\cdot\text{s}\) |
| g) | \(F_m \approx 1{,}54 \times 10^5\ \text{N}\) |
| h) | \(E_{c,i} \approx 6{,}52 \times 10^6\ \text{J}\) |

---

## Observações

- O sinal negativo no trabalho do atrito indica que essa força retira energia do vagão.
- A formulação integral foi utilizada para explicitar que \(W = \int F\,dx\) e \(I = \int F\,dt\). Como as forças são constantes em cada trecho, os resultados coincidem com os obtidos pela abordagem algébrica.

  </div>
</details>
