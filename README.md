# Projeto de Instalações Elétricas Industriais (NBR 5410 & NBR 5419)

Projeto completo de instalações elétricas de uma planta industrial (áreas administrativas, de vivência e galpão operacional), desenvolvido na disciplina **SEL0453 — Instalações Elétricas** (Departamento de Engenharia Elétrica — **EESC-USP**, Prof. Dr. Benvindo Rodrigues Pereira Junior).

## Visão Geral e Arquitetura da Planta

* **Alimentação e Subestação:** Entrada em média tensão ($13{,}8\,\text{kV}$) rebaixada por transformador a óleo **WEG CST-ONAN de $500\,\text{kVA}$** para $380\,\text{V}$ trifásico e $220\,\text{V}$ monofásico.
* **Setorização de Quadros:**
  * **QGF (Quadro Geral de Força):** Alimentação principal da planta ($15\,\text{m}$ do transformador, condutores de $800\,\text{mm}^2$).
  * **QL1 / QLuz (Quadro de Iluminação):** Circuitos terminais de iluminação industrial e administrativa.
  * **QF1 / QF (Quadro de Força):** Tomadas de Uso Geral (TUGs $2P+T$ em $220\,\text{V}$) e Tomadas de Uso Específico (TUEs de climatização, chuveiros elétricos de $7{,}5\,\text{kW}$ e tomadas trifásicas $3P+T$ em $380\,\text{V}$).
  * **CCM (Centro de Comando de Motores):** Alimentação dedicada às cargas motrizes trifásicas do armazém.
* **Condutores e Instalação:** Cabos de cobre com isolação em PVC, dimensionados pelo método de referência **B1** da **NBR 5410** (critérios de capacidade de condução de corrente e queda de tensão) em eletrodutos aparentes de seção circular.

## Resumo Técnico de Cargas e Proteção

### 1. Quadros Principais e Seletividade

| Quadro | Alimentador ($\text{mm}^2$) | Corrente Nominal ($I_n$) | $I_{cc}$ máx ($\text{A}$) | Disjuntor Principal |
| :--- | :---: | :---: | :---: | :--- |
| **QGF** | $800$ | $706{,}70\,\text{A}$ | $826{,}31\,\text{A}$ | WEG DWA800 ($800\,\text{A}$) |
| **QF** | $185$ | $285{,}77\,\text{A}$ | $817{,}81\,\text{A}$ | Soprano DI400-X ($300\,\text{A}$) |
| **QLuz** | $6$ | $36{,}60\,\text{A}$ | $224{,}16\,\text{A}$ | WEG MDW-B40 ($40\,\text{A}$) |
| **CCM** | $240$ | $388{,}50\,\text{A}$ | $797{,}13\,\text{A}$ | Soprano DI400-X ($400\,\text{A}$) |

### 2. Cargas Motrizes (Armazém — CCM)

| Equipamento | Potência | Circuito | Condutor ($\text{mm}^2$) | Fusível NH | Relé Térmico |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Motores M1 e M4** | $2 \times 50\,\text{cv}$ | 20 | $25$ | WEG FNH00-125U | Siemens 3UA58-00-8W |
| **Motores M2 e M3** | $2 \times 75\,\text{cv}$ | 21 | $35$ | WEG FNH00-250U | Siemens 3UA62-00-3K |
| **Motor M5** | $1 \times 35\,\text{cv}$ | 22 | $6$ | WEG FNH000-100K-A | Siemens 3UA58-00-2F |

* **Proteção na Alta Tensão do Transformador:** Fusível **WEG HH $15\,\text{kV}$ — $40\,\text{A}$**.
* **Iluminação:** Luminárias Philips de vapor metálico (`CDMTMWEL315W942`, $315\,\text{W}$) no galpão e fluorescentes (`TLTRS40W-S84-25`, $40\,\text{W}$) nas demais áreas, com fator de potência $0{,}95$.

## Aterramento e SPDA

* **Esquema de Aterramento (**NBR 5410**):** **TN-S**, com ponto único de alimentação diretamente aterrado e condutores de neutro (`N`) e proteção (`PE`) totalmente separados em toda a instalação, garantindo coordenação segura dos dispositivos de proteção.
* **SPDA (**NBR 5419**):** Método da **Gaiola de Faraday** (método das malhas) na cobertura integrado a malha de aterramento perimetral e múltiplos condutores de descida equipotencializados.

## Estrutura do Repositório

```text
├── docs/
│   └── memorial-descritivo-instalacoes-eletricas.pdf   # Memorial descritivo, tabelas de carga, proteção, aterramento e SPDA
└── README.md
