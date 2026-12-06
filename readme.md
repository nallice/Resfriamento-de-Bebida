# Resolução Numérica de EDO — Tema 1: Resfriamento de uma Bebida

Projeto desenvolvido para a disciplina de **Cálculo Numérico** (Turma **EC6MA**, **CESUPA**), sob orientação da Profa. Suzane Alfaia Dias.

## 1. Descrição do modelo e parâmetros

O script `resfriamento_bebida_euler.py` (e o notebook correspondente) modela a variação da temperatura $T(t)$ de uma bebida em um ambiente a temperatura constante $T_a$ por meio da Lei do Resfriamento de Newton:

$$
\frac{dT}{dt} = -k(T - T_a), \quad T(0) = T_0, \quad t \in [0, 60]\text{ min}
$$

Parâmetros e condições iniciais configurados no código (dados simulados/sugeridos):

* **Condição inicial:** $T(0) = 90,0\text{ }^\circ\text{C}$
* **Temperatura ambiente:** $T_a = 25,0\text{ }^\circ\text{C}$
* **Constante de resfriamento:** $k = 0,08\text{ min}^{-1}$
* **Intervalo principal de simulação:** $t \in [0, 60]\text{ min}$
* **Temperatura de referência para estimativa de tempo:** $40,0\text{ }^\circ\text{C}$
* **Sequência de passos avaliada ($\Delta t$, $\Delta t/2$, $\Delta t/4$):** $5,0\text{ min}$, $2,5\text{ min}$ e $1,25\text{ min}$
* **Experimento com passo grande:** $\Delta t = 26,0\text{ min}$ no intervalo $[0, 78]\text{ min}$

## 2. Linguagem e dependências

* **Linguagem:** Python 3.10 ou superior
* **Bibliotecas necessárias:**
  * `numpy`
  * `pandas`
  * `matplotlib`
  * `scipy` (utilizada apenas para verificação cruzada com `solve_ivp` frente à solução analítica)

Instalação das dependências via `pip`:

```bash
pip install numpy pandas matplotlib scipy
```

## 3. Como executar e reproduzir os resultados

1. Coloque `resfriamento_bebida_euler.py` (ou o notebook `.ipynb`) em um diretório de trabalho.
2. Execute o script no terminal (ou rode todas as células do notebook):

```bash
python resfriamento_bebida_euler.py
```

3. Ao final da execução:
   * As tabelas com os erros (erro absoluto no instante final e maior erro absoluto na malha), estimativas do tempo para atingir $40,0\text{ }^\circ\text{C}$ e o experimento com $\Delta t = 26,0\text{ min}$ serão exibidos no terminal.
   * A figura com os gráficos comparativos será salva automaticamente no mesmo diretório com o nome `tema1_resfriamento_euler.png`.
   * A imagem tabelada com os resultados numéricos da sequência de passos e do experimento com passo grande será salva automaticamente com o nome `tema1_tabelas_output.png` (destacando em vermelho os valores fora da faixa física $[25,0\text{ }^\circ\text{C}, 90,0\text{ }^\circ\text{C}]$).

## 4. Estrutura dos arquivos

* `resfriamento_bebida_euler.py`: implementação dos métodos de Euler explícito e implícito, comparação analítica, cálculo de erros, experimento de estabilidade e geração dos gráficos e da imagem tabelada.
* `tema1_resfriamento_euler.png`: figura com 4 painéis (curvas de resfriamento, convergência do erro máximo em escala log-log, erro absoluto na malha e teste de estabilidade com passo grande).
* `tema1_tabelas_output.png`: imagem em alta resolução contendo as tabelas comparativas de passos e do experimento com passo grande.
* `README.md`: instruções de reprodução e documentação do projeto.# Resfriamento-de-Bebida
# Resfriamento-de-Bebida
