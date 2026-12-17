# SEGSI – M3

Materiais e trabalhos da UC **Segurança de Sistemas e de Informação** (Mestrado em Engenharia Informática, ISEP, 2026/27).

Grupo: Bruno, Leonor, Liane

## Calendário

- **Entrega: sexta-feira, 18 de dezembro de 2026** (no Moodle).

## Avaliação

- Final = 30% M1 + 30% M2 + **40% M3** (sem exame final)
- Cada momento = 70% documento + 30% discussão individual

## Enunciado

Ficheiro: [`M03.pdf`](M03.pdf). Esqueleto do relatório: [`relatorio-m3-esqueleto.md`](relatorio-m3-esqueleto.md).

**Assignment 3 — Security Plan.** O grupo define e propõe um plano de segurança que cumpra a política de cibersegurança da UE (NIS2). Como somos 3, o plano tem de ter **todos** os componentes:

- Política Geral de Segurança (obrigatória)
- Inventário de ativos
- Gestão de risco (pelo menos 2 riscos)
- Gestão de incidentes (pelo menos 2 incidentes)
- Controlos técnicos e físicos (pelo menos 2 controlos)

As partes têm de ser **coerentes entre si**: cada risco tem de reaparecer nos incidentes e nos controlos.

Cenário fixo: na **sede** estão o Server1 (frontend web), o Server2 (BD do e-commerce e da contabilidade), o Server3 (contabilidade), o Switch1 e o Router1, com ligação à Internet. No **edifício separado** estão o Switch2 e os clientes internos (Client1…N).

## ⚠️ Decisões já tomadas (ler antes de escrever)

O inventário (secção 3) está feito: ver o [esqueleto, secção 3](relatorio-m3-esqueleto.md#3-inventário-de-ativos) e o Word em [`Bruno/`](Bruno/). O que muda para todos:

- **Escala 1–4 para o impacto** (Marginal, Moderado, Crítico, Catastrófico) e **1–5 para a probabilidade**, igual à matriz do professor no TP02. Risco = P × I (1–20): 1–3 Baixo · 4–6 Médio · 8–9 Sério · 10–20 Alto. **Não usar 1–5 × 1–5.**
- **IDs dos ativos (usar exatamente estes):** A-S1–S3, A-C, A-N1–N5, A-SW1–SW5, A-D1–D5, A-P1–P2, A-F1, A-F2, A-E1.
  - **A-F1 é só a sede**; o edifício separado é agora o **A-F2**.
  - Novos: A-N5 (ligação entre edifícios), A-SW1–SW5 (software), A-D4 (credenciais), A-D5 (logs), A-P2 (equipa de TI), A-E1 (energia).
- **Backups:** assume-se que **existem, mas na sede** e acessíveis pela rede, sem cópia fora do local nem imutável. O C4 (Liane) é **melhorar** os backups, não criá-los.
- **Outros pressupostos:** logs locais em cada sistema; email externo (cloud); sem UPS nem gerador. Lista completa no esqueleto, 3.2.

## Divisão de tarefas

A divisão é **em cadeia**: quem escreve uma secção fica também com a secção que depende dela, para as partes baterem certo.

| Pessoa | Secções | ≈ Páginas | Porquê |
|---|---|---|---|
| Bruno | 3. Inventário de Ativos + 4. Gestão de Risco | ~21 | Inventário e risco andam juntos (ativo → ameaça → risco). |
| Leonor | 1. Introdução + 5. Gestão de Incidentes + 7. Conclusão | ~17 | A introdução tem o cenário e a legislação (NIS2, RGPD), que é o enquadramento das notificações de incidentes; a conclusão fecha o que a introdução abre. |
| Liane | 2. Política Geral + 6. Controlos Técnicos e Físicos | ~20 | Os controlos põem em prática as regras da política (ex.: a política exige MFA → o controlo C2 é o MFA). Faz também a revisão final de coerência. |

- Cada pessoa faz o seu **anexo** com o exercício PL que lhe foi atribuído.
- As **referências** vão sendo acrescentadas por quem as cita.
- Se trocarem secções, mantenham juntos os pares **Inventário + Risco** e **Política + Controlos**.

### Ordem de trabalho

1. **Reunião curta com os 3:** decidir o nome e a atividade da empresa e fechar a matriz R1–R3 / I1–I3 / C1–C4 (secção 0 do esqueleto). Ninguém começa a escrever antes disto.
2. **O inventário vem primeiro**, porque todos usam os IDs dos ativos (A-S1, A-D1…).
3. **Depois cada um escreve a sua parte em paralelo**, usando os mesmos IDs de riscos, incidentes e controlos.
4. **Revisão final (Liane):** lê o relatório inteiro de seguida e confirma que os IDs e os nomes coincidem em todas as secções.

## Exercícios individuais atribuídos

Grupo 4.

| Elemento | Nº | Guião | Exercício | Tema |
|---|---|---|---|---|
| Bruno | 1260517 | PL11 | 1 | Firewalls (iptables, Windows Firewall, IPSec) |
| Leonor | 1230977 | PL09 | 1 | Security Monitoring |
| Liane | 1260539 | PL11 | 2 | Proxies (Squid) |

Fonte: email do professor Dílio Ribeiro, "RE: Apresentação M2", de 4/12/2026 (distribuição em imagem). Guias em [`docs/exercicios/`](../docs/exercicios/).

## Entrega

- Máximo de 20 páginas por aluno (60 no total), sem contar anexos e referências.
- Cada aluno anexa individualmente um exercício dos guias PL.
- Submetido no Moodle em PDF por um só elemento do grupo.
- Nome do ficheiro: `SIGLA-PROF_NUM1_NUM2_NUM3.PDF`, por exemplo `DAR_1260517_1230977_1260539.PDF`. A sigla DAR é a que usámos no M2; confirmar no Moodle. Ao contrário do M2, o nome **não leva o prefixo `tp2_`/`tp3_`**.
