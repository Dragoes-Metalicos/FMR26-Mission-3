# 🏆 Missão 3 — FMR 2026 | Dragões Metálicos

> **1º Lugar em Programação (Categoria Avançada — Missão 3)** e **2º Lugar Geral Nacional** no **18º Festival Marista de Robótica (FMR 2026)**, realizado em Belo Horizonte – MG.

Este repositório contém o código-fonte completo utilizado na **Missão 3** pela equipe **Dragões Metálicos** (Colégio Marista Sant'Ana — Uruguaiana, RS), que garantiu o prêmio de melhor programação autônoma da competição.

---

## ⚙️ Sobre o Projeto e Algoritmo

Para superar variações mecânicas, atrito da arena e instabilidades na bateria durante as rodadas oficiais, desenvolvemos uma rotina de navegação autônoma baseada em controle **PID (Proporcional, Integral e Derivativo)** acoplado ao **sensor giroscópico** do Hub.

### Como o controle PID atua na movimentação:
* **Proporcional ($K_p$):** Corrige o desvio angular imediato comparando o ângulo atual do giroscópio com o ângulo alvo (*setpoint*).
* **Integral ($K_i$):** Compensa pequenos erros acumulados ao longo do percurso que o termo proporcional sozinho não zera.
* **Derivativo ($K_d$):** Amortece a velocidade de correção para evitar oscilações bruscas ("zigue-zague") e estabilizar a trajetória reta.

---

## 🛠️ Hardware e Ambiente

* **Plataforma:** LEGO Education SPIKE Prime
* **Linguagem / Ambiente:** `[Ex: Python (SPIKE App / Pybricks) ou Blocos Word]`
* **Configuração de Portas:**
  * **Motor Esquerdo:** Porta `[Ex: A]`
  * **Motor Direito:** Porta `[Ex: B]`
  * **Motores de Garra / Atuadores:** Portas `[Ex: C e D]`
  * **Sensores Auxiliares:** `[Ex: Sensor de Cor na Porta E, Ultrassônico na Porta F]`

---

## 🚀 Como Executar

A programação da Missão 3 é dividida em **Etapa 1** e **Etapa 2**, organizadas diretamente na raiz do repositório (`FMR26-mission-3`):

* **Etapa 1 (`v6#3 etapa 1`):** Primeira parte da rotina autônoma da missão.
* **Etapa 2 (`v4 etapa 2 24 2026`):** Segunda parte da rotina autônoma da missão.

### Passo a passo:
1. Baixe os arquivos das etapas (`v6#3 etapa 1` e `v4 etapa 2 24 2026`) diretamente na raiz do repositório.
2. Abra cada arquivo no **[LEGO Education SPIKE App / Pybricks]**.
3. Verifique se as portas dos motores e sensores correspondem à montagem do seu robô.
4. Ajuste as constantes `Kp`, `Ki` e `Kd` de acordo com o peso, centro de gravidade e diâmetro das rodas do seu chassi.
5. Posicione o robô na base inicial da arena e execute a **Etapa 1**, seguida pela **Etapa 2**.

---

## 🤝 Apoie a Equipe (Sponsor)

A **Dragões Metálicos** é uma equipe de robótica educacional de Uruguaiana (RS) que representa nossa escola e cidade em torneios nacionais. 

Se este código ajudou sua equipe ou se você deseja incentivar a educação científica e tecnológica, considere apoiar nosso projeto clicando no botão **Sponsor** no topo deste repositório ou entrando em contato conosco!

* 🌐 **Site Oficial:** [dragoesmetalicos.com](https://dragoesmetalicos.com)
* 📸 **Instagram:** [@roboticasantana](https://instagram.com/roboticasantana)
* 📧 **Email Para Contato:** contato@dragoesmetalicos.com

---

## 📄 Licença

Este projeto é de código aberto para fins educacionais e compartilhamento com a comunidade de robótica. Sinta-se à vontade para estudar, adaptar e evoluir o código — apenas lembre-se de dar os devidos créditos à equipe **Dragões Metálicos**.
