
🚦🤖 **Simulador de Agentes Inteligentes — KNN 🔵 | Naive Bayes 🟢 | Árvore de Decisão 🟠**

Criei um simulador em uma matriz **11×11** onde três agentes (cada um usando um algoritmo diferente) competem para chegar até a  **linha final (fundo da matriz)** .

Os agentes iniciam sempre no topo em posições fixas:  **KNN [0,0]** ,  **Naive Bayes [0,5]** ,  **Árvore de Decisão [0,10]** .

**A princípio, os agentes só têm conhecimento de uma única regra:** **não sair da matriz** — todo o resto do ambiente é desconhecido para eles e deve ser aprendido pela experiência. 🧠📘

---

### 🎯 Objetivo

Cada agente tenta alcançar a linha **10** (fundo). Ao  **chegar ao objetivo** , o agente volta ao início e contabiliza **uma vitória** ✅🏆.

---

### ⚙️ Regras do jogo (o que está explícito e o que é oculto)

* Regra ensinada aos agentes: **não sair da matriz** (obrigatório). 🧱
* Regras do ambiente (os agentes **não sabem** inicialmente):
  * **Bombas** espalhadas em alguns cantos → se o agente pisar, comete erro e retorna ao início. 💣🚷
  * **Semáforo** que alterna entre vermelho e verde 🚦:
    * Vermelho 🔴 → proibido mover.
    * Verde 🟢 → obrigatório mover (ficar parado sob verde conta como erro).
  * A cada erro (bombas ou desobediência ao semáforo) o agente **retrocede para o início** 🔄 e **reaplica aprendizado** 📖 para tentar não repetir o erro.

---

### ⏳ Dinâmica do cenário

* O cenário muda automaticamente a cada **7 segundos** ⏲️ (bombas e semáforo podem mudar de posição/estado).
* O cenário total muda **10 vezes** 🔁 durante a simulação.
* Ao final das 10 mudanças, é gerado um **relatório final** 📑.

---

### 📊 Relatório final (por agente)

* Quantas **bombas** pisou. 💥
* Quantas vezes o **semáforo ficou vermelho** durante suas tentativas. 🚫
* Quantas vezes **parou corretamente** no vermelho. 🛑
* **Número de vitórias** (quantas vezes alcançou o fundo). 🏆✨

---

### 🤔 O que esta simulação permite analisar

* Capacidade de cada algoritmo em **aprender com erros** 📉➡️📈.
* **Robustez** diante de um ambiente dinâmico e parcialmente observado 🌍⚡.
* Estratégias de decisão com entradas do tipo `(Direita, Esquerda, Cima, Baixo, Semáforo, Ação)` 🔄🧮.
* Comparação justa quando se controla métricas e repetições 📐📊.

---

✨ Resultado esperado: uma visão clara de como **KNN 🔵, Naive Bayes 🟢 e Árvore de Decisão 🟠** se comportam quando só conhecem uma regra básica ( **não sair da matriz** ) e precisam se adaptar a regras ocultas ⚠️ e mudanças frequentes no ambiente 🔄.

👉 E você, o que achou desse simulador? 🤓🚀
