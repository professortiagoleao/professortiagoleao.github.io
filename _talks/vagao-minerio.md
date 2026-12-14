---
title: "Vagão de minério em plano inclinado"
collection: talks
layout: single
type: "Exercício de Física"
venue: "Mecânica Clássica"
excerpt: "Um vagão de minério carregado desce um declive de 30° e percorre um trecho plano até um amortecedor. Determine a altura, velocidades, energias, trabalho do atrito e o impulso de retorno."
permalink: /questoes/vagao-minerio-plano-inclinado/
author_profile: true
date: 2026-12-08
---

---

## Enunciado

Um vagão de minério vazio possui massa $m_v = 600\ \mathrm{kg}$ e capacidade de carga $m_c = 8\ \mathrm{t}$ ($8000\ \mathrm{kg}$). Quando carregado, sua massa total é $M = 8600\ \mathrm{kg}$.

O vagão carregado é abandonado do repouso no topo de um declive com inclinação de \(30^\circ\) e percorre um trajeto total $D = 4\ \mathrm{km}$ até um amortecedor no ponto final. O percurso é dividido em duas partes:
*   **Declive:** metade do percurso ($L_1 = 2000\ \mathrm{m}$), com coeficiente de atrito $\mu_1 = 0{,}06$.
*   **Trecho plano:** a outra metade ($L_2 = 2000\ \mathrm{m}$), com coeficiente de atrito $\mu_2 = 0{,}10$.

No ponto final, o vagão carregado é parado pelo amortecedor e a carga é liberada. Um mecanismo acoplado aplica um impulso em um vagão vazio (massa $m_v$) durante $\Delta t = 0{,}6\ \mathrm{s}$ para lançá-lo de volta ao topo. Na subida, o vagão vazio sofre atrito em todo o trajeto com coeficiente $\mu_r = 0{,}05$.

Considere $g = 10\ \mathrm{m/s^2}$, $\operatorname{sen} 30^\circ = 0{,}5$ e $\cos 30^\circ = 0{,}87$.

### Diagrama do Problema

<div style="text-align: center; margin: 30px 0;">
  <svg viewBox="0 0 600 350" width="100%" style="max-width: 550px; background-color: #fafafa; border-radius: 10px; border: 1px solid #ddd; box-shadow: 0 2px 5px rgba(0,0,0,0.05);">
    
    <!-- Chão horizontal -->
    <line x1="20" y1="300" x2="580" y2="300" stroke="#333" stroke-width="3" />

    <!-- Rampa (Declive) -->
    <polygon points="50,185 250,300 50,300" fill="#e8f5e9" stroke="#333" stroke-width="2" />
    <line x1="50" y1="185" x2="250" y2="300" stroke="#333" stroke-width="2" />

    <!-- Linha de altura tracejada -->
    <line x1="50" y1="185" x2="50" y2="300" stroke="#7f8c8d" stroke-width="2" stroke-dasharray="5,5" />
    <text x="25" y="245" font-size="16" font-style="italic" fill="#333">h</text>

    <!-- Ângulo de 30 Graus -->
    <path d="M 210 300 A 40 40 0 0 1 215.4 280" fill="none" stroke="#333" stroke-width="2" />
    <text x="185" y="292" font-size="14" font-weight="bold" fill="#333">30°</text>

    <!-- Labels de distância -->
    <text x="155" y="230" font-size="16" font-style="italic" fill="#333">L₁</text>
    <text x="390" y="235" font-size="16" font-style="italic" fill="#333">L₂</text>

    <!-- Vagão de Minério -->
    <g transform="translate(100, 213.75) rotate(30)">
      <!-- Rodas -->
      <circle cx="-18" cy="-6" r="6" fill="#e74c3c" stroke="#000" stroke-width="1"/>
      <circle cx="18" cy="-6" r="6" fill="#e74c3c" stroke="#000" stroke-width="1"/>
      <!-- Corpo -->
      <rect x="-28" y="-36" width="56" height="30" fill="#2c3e50" rx="4" stroke="#000" stroke-width="1"/>
      <!-- Frente -->
      <rect x="-28" y="-36" width="12" height="15" fill="#e67e22" stroke="#000" stroke-width="1"/>
      <!-- Label -->
      <text x="0" y="-46" font-size="14" font-weight="bold" fill="#2c3e50" text-anchor="middle">Vagão</text>
    </g>

    <!-- Amortecedor -->
    <g transform="translate(520, 300)">
      <rect x="30" y="-90" width="15" height="90" fill="#7f8c8d" stroke="#333" stroke-width="1" />
      <path d="M -10 0 L -5 -12 L 0 0 L 5 -12 L 10 0 L 15 -12 L 20 0 L 25 -12 L 30 0" fill="none" stroke="#333" stroke-width="2" />
      <line x1="-10" y1="-15" x2="-10" y2="5" stroke="#333" stroke-width="4" stroke-linecap="round" />
      <text x="30" y="-100" font-size="14" fill="#333" text-anchor="middle">Amortecedor</text>
    </g>
  </svg>
</div>

## Calcule

a) a altura $h$ do ponto de liberação em relação ao amortecedor;
b) a velocidade $v_1$ do vagão carregado ao final do declive;
c) a energia cinética $E_{c1}$ no fim do declive;
d) a energia cinética $E_{c2}$ do vagão carregado no momento do impacto;
e) o trabalho $W_{at2}$ realizado pela força de atrito no trecho plano;
f) o impulso $I$ necessário para lançar o vagão vazio do ponto final até o topo;
g) a força média $F_m$ aplicada ao vagão vazio durante os $0{,}6\ \mathrm{s}$;
h) a energia cinética $E_{c3}$ do vagão vazio no início da subida do declive.

---

## Dados

$$
\begin{aligned}
m_v &= 600\ \mathrm{kg} && \text{(massa do vagão vazio)} \\
m_c &= 8000\ \mathrm{kg} && \text{(massa da carga)} \\
M &= m_v + m_c = 8600\ \mathrm{kg} && \text{(massa total carregado)} \\
L_1 &= 2000\ \mathrm{m} && \text{(extensão do declive)} \\
L_2 &= 2000\ \mathrm{m} && \text{(extensão do trecho plano)} \\
\theta &= 30^\circ \\
\mu_1 &= 0{,}06,\quad \mu_2 = 0{,}10,\quad \mu_r = 0{,}05 \\
g &= 10\ \mathrm{m/s^2},\quad \operatorname{sen} 30^\circ = 0{,}5,\quad \cos 30^\circ = 0{,}87
\end{aligned}
$$

---

<details style="margin-top: 30px; background-color: #f4f4f4; padding: 15px; border-radius: 8px; border-left: 4px solid #00e5c3; cursor: pointer;">
  <summary style="font-size: 1.2em; font-weight: bold; color: #00e5c3; text-align: center; outline: none;">
    👉 Clique aqui para ver as Resoluções Completas
  </summary>
  
  <div style="margin-top: 25px; padding-top: 15px; border-top: 1px solid #ccc;">

---

# Resolução 1: Abordagem Algébrica (Sem Cálculo Integral)

Utiliza os princípios da dinâmica (Segunda Lei de Newton), as equações do movimento uniformemente variado (Torricelli), o Teorema Trabalho-Energia e o Teorema do Impulso.

### a) Altura do ponto de liberação
A altura $h$ é a projeção vertical do declive. Por trigonometria:
$$
h = L_1 \cdot \operatorname{sen} 30^\circ = 2000 \cdot 0{,}5 = 1000\ \mathrm{m}.
$$
$$
\boxed{h = 1000\ \mathrm{m}}
$$

### b) Velocidade do vagão carregado ao final do declive
A força resultante no declive é $F_R = M g \operatorname{sen}\theta - \mu_1 M g \cos\theta$.
A aceleração é $a = \frac{F_R}{M} = g(\operatorname{sen}\theta - \mu_1 \cos\theta)$.
Pela equação de Torricelli ($v^2 = v_0^2 + 2a\Delta s$), com $v_0 = 0$ e $\Delta s = L_1$:
$$
v_1^2 = 2 \cdot 10 \left(0{,}5 - 0{,}06 \cdot 0{,}87\right) \cdot 2000 = 17912.
$$
$$
\boxed{v_1 \approx 133{,}8\ \mathrm{m/s}}
$$

### c) Energia cinética no fim do declive
$$
E_{c1} = \frac{1}{2} M v_1^2 = \frac{1}{2} \cdot 8600 \cdot 17912 = 77\,021\,600\ \mathrm{J}.
$$
$$
\boxed{E_{c1} \approx 7{,}70 \times 10^7\ \mathrm{J}}
$$

### d) Energia cinética no impacto com o amortecedor
No trecho plano, a única força que realiza trabalho é o atrito: $W_{at2} = -F_{at2} \cdot L_2 = -\mu_2 M g L_2$.
$$
W_{at2} = -0{,}1 \cdot 8600 \cdot 10 \cdot 2000 = -1{,}72 \times 10^7\ \mathrm{J}.
$$
Pelo Teorema Trabalho-Energia ($W = \Delta E_c$):
$$
E_{c2} = E_{c1} + W_{at2} = 77\,021\,600 - 17\,200\,000 = 59\,821\,600\ \mathrm{J}.
$$
$$
\boxed{E_{c2} \approx 5{,}98 \times 10^7\ \mathrm{J}}
$$

### e) Trabalho do atrito no trecho plano
$$
\boxed{W_{at2} = -1{,}72 \times 10^7\ \mathrm{J}}
$$

### f) Impulso para lançar o vagão vazio até o topo
Para o retorno, a energia inicial ($E_0$) deve vencer a gravidade e o atrito total:
$E_{0} = m_v g h + \mu_r m_v g L_2 + \mu_r m_v g \cos\theta L_1 = 6{,}0 \times 10^6 + 6{,}0 \times 10^5 + 5{,}22 \times 10^5 = 7{,}122 \times 10^6\ \mathrm{J}$.
A velocidade inicial é $v_0 = \sqrt{\frac{2E_{0}}{m_v}} = \sqrt{\frac{2 \cdot 7{,}122 \times 10^6}{600}} \approx 154{,}1\ \mathrm{m/s}$.
O impulso é $I = \Delta p = m_v v_0 = 600 \cdot 154{,}1 \approx 9{,}25 \times 10^4\ \mathrm{N\cdot s}$.
$$
\boxed{I \approx 9{,}25 \times 10^4\ \mathrm{N\cdot s}}
$$

### g) Força média durante $0{,}6\ \mathrm{s}$
$$
F_m = \frac{I}{\Delta t} = \frac{9{,}25 \times 10^4}{0{,}6} \approx 1{,}54 \times 10^5\ \mathrm{N}.
$$
$$
\boxed{F_m \approx 1{,}54 \times 10^5\ \mathrm{N} \approx 154\ \mathrm{kN}}
$$

### h) Energia cinética no início da subida no retorno
$$
E_{c3} = E_{0} - |W_{at,plano}^{(r)}| = 7{,}122 \times 10^6 - 6{,}0 \times 10^5 = 6{,}522 \times 10^6\ \mathrm{J}.
$$
$$
\boxed{E_{c3} \approx 6{,}52 \times 10^6\ \mathrm{J}}
$$

---

# Resolução 2: Abordagem por Cálculo Integral

Utiliza o formalismo integral para o trabalho ($W = \int F\,dx$) e o impulso ($I = \int F\,dt$).

### a) Altura do ponto de liberação
Parametrizando o declive por $s \in [0, L_1]$, a altura é a integral da componente vertical:
$$
h = \int_0^{L_1} \operatorname{sen}\theta \, ds = \operatorname{sen}\theta \int_0^{L_1} ds = L_1 \operatorname{sen}\theta.
$$
$$
h = 2000 \cdot 0{,}5 = 1000\ \mathrm{m}.
$$
$$
\boxed{h = 1000\ \mathrm{m}}
$$

### b) Velocidade do vagão carregado ao final do declive
No declive, a força resultante ao longo de $s$ é constante:
$$
F_R = M g \operatorname{sen}\theta - \mu_1 M g \cos\theta.
$$
O trabalho realizado é $W_R = \int_0^{L_1} F_R \, ds = F_R \, L_1$.
Pelo teorema trabalho–energia cinética:
$$
W_R = \int_{v_0}^{v_1} \frac{d}{dt}\left(\frac12 M v^2\right) dt = \frac12 M v_1^2 - \frac12 M v_0^2.
$$
Como $v_0 = 0$:
$$
\frac12 M v_1^2 = F_R \, L_1 \quad\Rightarrow\quad v_1^2 = 2g\left(\operatorname{sen}\theta - \mu_1 \cos\theta\right) L_1.
$$
$$
v_1^2 = 2 \cdot 10 \left(0{,}5 - 0{,}06 \cdot 0{,}87\right) \cdot 2000 = 17912.
$$
$$
\boxed{v_1 \approx 133{,}8\ \mathrm{m/s}}
$$

### c) Energia cinética no fim do declive
$$
E_{c1} = \int_0^{v_1} \frac{d}{dt}\left(\frac12 M v^2\right) dt = \frac12 M v_1^2.
$$
$$
E_{c1} = \frac12 \cdot 8600 \cdot 17912 = 77\,021\,600\ \mathrm{J}.
$$
$$
\boxed{E_{c1} \approx 7{,}70 \times 10^7\ \mathrm{J}}
$$

### d) Energia cinética no impacto com o amortecedor
No trecho plano, o atrito é constante e oposto ao movimento:
$$
W_{at2} = \int_0^{L_2} (-\mu_2 M g) \, dx = -\mu_2 M g \int_0^{L_2} dx = -\mu_2 M g L_2.
$$
$$
W_{at2} = -0{,}1 \cdot 8600 \cdot 10 \cdot 2000 = -1{,}72 \times 10^7\ \mathrm{J}.
$$
Pelo teorema trabalho–energia:
$$
E_{c2} = E_{c1} + W_{at2} = 77\,021\,600 - 17\,200\,000 = 59\,821\,600\ \mathrm{J}.
$$
$$
\boxed{E_{c2} \approx 5{,}98 \times 10^7\ \mathrm{J}}
$$

### e) Trabalho do atrito no trecho plano
Já calculado por integração:
$$
\boxed{W_{at2} = -1{,}72 \times 10^7\ \mathrm{J}}
$$

### f) Impulso para lançar o vagão vazio até o topo
No retorno, a energia mínima necessária no ponto final ($E_0$) é a soma das integrais de trabalho resistente.
**Trecho plano:** $|W_{at,plano}^{(r)}| = \int_0^{L_2} \mu_r m_v g \, dx = \mu_r m_v g L_2 = 6{,}0 \times 10^5\ \mathrm{J}$.
**Declive (subida):** O peso e o atrito realizam trabalho resistente:
$W_P = -\int_0^{L_1} m_v g \operatorname{sen}\theta \, ds = -m_v g h = -6{,}0 \times 10^6\ \mathrm{J}$.
$|W_{at,declive}^{(r)}| = \int_0^{L_1} \mu_r m_v g \cos\theta \, ds = 5{,}22 \times 10^5\ \mathrm{J}$.
Energia cinética inicial: $E_{c,0} = 7{,}122 \times 10^6\ \mathrm{J}$.
Velocidade inicial: $v_0 \approx 154{,}1\ \mathrm{m/s}$.
O impulso é a integral da força no tempo:
$$
I = \int_0^{\Delta t} F(t) \, dt = \Delta p = m_v v_0 = 600 \cdot 154{,}1 \approx 9{,}25 \times 10^4\ \mathrm{N\cdot s}.
$$
$$
\boxed{I \approx 9{,}25 \times 10^4\ \mathrm{N\cdot s}}
$$

### g) Força média durante $0{,}6\ \mathrm{s}$
Por definição de força média:
$$
F_m = \frac{1}{\Delta t} \int_0^{\Delta t} F(t) \, dt = \frac{I}{\Delta t} = \frac{9{,}25 \times 10^4}{0{,}6} \approx 1{,}54 \times 10^5\ \mathrm{N}.
$$
$$
\boxed{F_m \approx 1{,}54 \times 10^5\ \mathrm{N} \approx 154\ \mathrm{kN}}
$$

### h) Energia cinética no início da subida no retorno
A energia cinética ao iniciar a subida é a energia inicial menos o trabalho do atrito no trecho plano:
$$
E_{c3} = E_{c,0} - \int_0^{L_2} \mu_r m_v g \, dx = 7{,}122 \times 10^6 - 6{,}0 \times 10^5 = 6{,}522 \times 10^6\ \mathrm{J}.
$$
$$
\boxed{E_{c3} \approx 6{,}52 \times 10^6\ \mathrm{J}}
$$

---

## Resumo das respostas

| Item | Resultado |
|------|-----------|
| a) | $h = 1000\ \mathrm{m}$ |
| b) | $v_1 \approx 133{,}8\ \mathrm{m/s}$ |
| c) | $E_{c1} \approx 7{,}70 \times 10^7\ \mathrm{J}$ |
| d) | $E_{c2} \approx 5{,}98 \times 10^7\ \mathrm{J}$ |
| e) | $W_{at2} = -1{,}72 \times 10^7\ \mathrm{J}$ |
| f) | $I \approx 9{,}25 \times 10^4\ \mathrm{N\cdot s}$ |
| g) | $F_m \approx 1{,}54 \times 10^5\ \mathrm{N}$ |
| h) | $E_{c3} \approx 6{,}52 \times 10^6\ \mathrm{J}$ |

  </div>
</details>
