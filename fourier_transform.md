### **Fourier Transform Formula Sheet (GATE ECE Revision)**

#### **1. Core Definitions**
[cite_start]The Fourier Transform represents a non-periodic, absolutely integrable signal in the frequency domain[cite: 1266, 1270].

| Terminology | Angular Frequency ($\omega$ in rad/sec) | Frequency ($f$ in Hz) |
| :--- | :--- | :--- |
| **Analysis (Forward)** | [cite_start]$X(\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}dt$ [cite: 1142, 1268] | [cite_start]$X(f)=\int_{-\infty}^{\infty}x(t)e^{-j2\pi ft}dt$ [cite: 1268] |
| **Synthesis (Inverse)** | [cite_start]$x(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}X(\omega)e^{j\omega t}d\omega$ [cite: 1273] | [cite_start]$x(t)=\int_{-\infty}^{\infty}X(f)e^{j2\pi ft}df$ [cite: 1274] |

---

#### **2. Fundamental Properties**
[cite_start]These properties are essential for simplifying complex GATE problems[cite: 1280].

| Property | Signal $x(t)$ | Transform $X(\omega)$ | Transform $X(f)$ |
| :--- | :--- | :--- | :--- |
| **Linearity** | $ax_1(t) + bx_2(t)$ | [cite_start]$aX_1(\omega) + bX_2(\omega)$ [cite: 1285] | $aX_1(f) + bX_2(f)$ |
| **Time Shifting** | $x(t - t_0)$ | [cite_start]$e^{-j\omega t_0}X(\omega)$ [cite: 1148, 1287] | [cite_start]$e^{-j2\pi f t_0}X(f)$ [cite: 1287] |
| **Freq. Shifting** | $e^{j\omega_0 t}x(t)$ | [cite_start]$X(\omega - \omega_0)$ [cite: 1292] | $X(f - f_0)$ |
| **Time Scaling** | $x(at)$ | [cite_start]$\frac{1}{|a|}X(\frac{\omega}{a})$ [cite: 1315] | [cite_start]$\frac{1}{|a|}X(\frac{f}{a})$ [cite: 1315] |
| **Time Reversal** | $x(-t)$ | [cite_start]$X(-\omega)$ [cite: 1307] | [cite_start]$X(-f)$ [cite: 1307] |
| **Duality** | $X(t)$ | [cite_start]$2\pi x(-\omega)$ [cite: 1371] | [cite_start]$x(-f)$ [cite: 1371] |
| **Differentiation** | $\frac{d^n x(t)}{dt^n}$ | [cite_start]$(j\omega)^n X(\omega)$ [cite: 1055, 1317] | [cite_start]$(j2\pi f)^n X(f)$ [cite: 1318] |
| **Integration** | $\int_{-\infty}^{t}x(\tau)d\tau$ | [cite_start]$\frac{X(\omega)}{j\omega} + \pi X(0)\delta(\omega)$ [cite: 1431] | $\frac{X(f)}{j2\pi f} + \frac{1}{2}X(0)\delta(f)$ |
| **Convolution** | $x_1(t) * x_2(t)$ | [cite_start]$X_1(\omega)X_2(\omega)$ [cite: 1422] | $X_1(f)X_2(f)$ |
| **Multiplication** | $x_1(t) \cdot x_2(t)$ | [cite_start]$\frac{1}{2\pi} [X_1(\omega) * X_2(\omega)]$ [cite: 1428] | [cite_start]$X_1(f) * X_2(f)$ [cite: 1429] |

---

#### **3. Standard Transform Pairs**
| Time Domain $x(t)$ | Transform $X(\omega)$ | Transform $X(f)$ |
| :--- | :--- | :--- |
| **Impulse** $\delta(t)$ | [cite_start]$1$ [cite: 1149, 1320] | $1$ |
| **Constant (DC)** $1$ | [cite_start]$2\pi\delta(\omega)$ [cite: 1359] | [cite_start]$\delta(f)$ [cite: 1360] |
| **Signum** $sgn(t)$ | [cite_start]$2/j\omega$ [cite: 1232] | $1/j\pi f$ |
| **Unit Step** $u(t)$ | [cite_start]$\frac{1}{j\omega} + \pi\delta(\omega)$ [cite: 1165, 1431] | $\frac{1}{j2\pi f} + \frac{1}{2}\delta(f)$ |
| **One-sided Exp.** $e^{-at}u(t)$ | [cite_start]$\frac{1}{a + j\omega}$ [cite: 1325, 1327] | $\frac{1}{a + j2\pi f}$ |
| **Two-sided Exp.** $e^{-a|t|}$ | [cite_start]$\frac{2a}{a^2 + \omega^2}$ [cite: 1328] | $\frac{2a}{a^2 + (2\pi f)^2}$ |
| **Gaussian Pulse** $e^{-at^2}$ | [cite_start]$\sqrt{\frac{\pi}{a}}e^{-\frac{\omega^2}{4a}}$ [cite: 1464] | [cite_start]$e^{-\pi f^2}$ (if $a=\pi$) [cite: 1465] |
| **Rect. Pulse** $A \cdot rect(\frac{t}{T})$ | [cite_start]$AT \cdot Sa(\frac{\omega T}{2})$ [cite: 1155] | $AT \cdot sinc(fT)$ |
| **Tri. Pulse** $A \cdot tri(\frac{t}{T})$ | [cite_start]$AT \cdot Sa^2(\frac{\omega T}{2})$ [cite: 1161, 1340] | $AT \cdot sinc^2(fT)$ |
| **Sinc Function** $\frac{sin(at)}{\pi t}$ | [cite_start]$rect(\frac{\omega}{2a})$ [cite: 1387] | - |

---

#### **4. Area and Energy Theorems**
* [cite_start]**Area in Time:** $X(0) = \int_{-\infty}^{\infty} x(t) dt$[cite: 1417].
* [cite_start]**Area in Frequency:** $2\pi x(0) = \int_{-\infty}^{\infty} X(\omega) d\omega$[cite: 1418].
* [cite_start]**Parseval's Theorem:** Total energy is conserved across domains[cite: 1456].
  [cite_start]$E = \int_{-\infty}^{\infty} |x(t)|^2 dt = \frac{1}{2\pi} \int_{-\infty}^{\infty} |X(\omega)|^2 d\omega = \int_{-\infty}^{\infty} |X(f)|^2 df$[cite: 1458, 1461].

---

#### **5. Symmetry Relations**
* [cite_start]**Real Signal:** $|X(\omega)|$ is Even, $\angle X(\omega)$ is Odd[cite: 1432, 1445, 1451].
* [cite_start]**Even Signal:** $X(\omega)$ is Even[cite: 1436, 1437].
* [cite_start]**Odd Signal:** $X(\omega)$ is Odd[cite: 1438, 1439].
* [cite_start]**Real & Even (RE):** $X(\omega)$ is Real & Even[cite: 1455].
* [cite_start]**Real & Odd (RO):** $X(\omega)$ is Imaginary & Odd[cite: 1455].