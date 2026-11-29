# Plano de Segurança — SEGSI, Trabalho 3

> **Esqueleto de trabalho.** As linhas em `> TODO` são para substituir. As propostas de conteúdo (riscos, incidentes, controlos) são um ponto de partida: o grupo pode trocar, mas tem de manter a matriz de rastreabilidade (secção 0) coerente.
>
> **Entrega:** um único PDF no Moodle, `DAR_1260517_1230977_1260539.PDF` (sem prefixo `tp2_`/`tp3_`).
> **Limite:** 20 páginas × 3 alunos = **60 páginas**, sem contar anexos e referências.
> **Componentes obrigatórios (grupo de 3):** Política Geral · Inventário de ativos · Gestão de risco (≥2) · Gestão de incidentes (≥2) · Controlos técnicos e físicos (≥2).

| Secção | Responsável | Orçamento de páginas | Estado |
|---|---|---|---|
| 1. Introdução e enquadramento | > TODO | 3 | por fazer |
| 2. Política Geral de Segurança | > TODO | 8 | por fazer |
| 3. Inventário de ativos | > TODO | 7 | por fazer |
| 4. Gestão de risco | > TODO | 14 | por fazer |
| 5. Gestão de incidentes | > TODO | 12 | por fazer |
| 6. Controlos técnicos e físicos | > TODO | 12 | por fazer |
| 7. Conclusão | > TODO | 2 | por fazer |
| Anexos A–C (exercícios PL individuais) | cada aluno | fora do limite | por fazer |

---

## 0. Matriz de rastreabilidade (trabalho interno; entra também no relatório como resumo na secção 7 ou em anexo)

O enunciado avalia a **coerência entre partes**. Cada risco tem de ter pelo menos um incidente e um controlo associados, e cada controlo tem de responder a um risco. Propostas de partida:

| ID risco | Cenário | Ativos afetados | Incidente(s) | Controlo(s) |
|---|---|---|---|---|
| R1 | Exploração da aplicação web (ex.: SQL injection) a partir da Internet, com acesso à BD | A-S1, A-S2, A-D1, A-D2 | I1 — Fuga de dados de clientes do e-commerce | C1 — WAF + segmentação DMZ; C4 — backups |
| R2 | Ransomware introduzido por phishing num cliente interno e propagado à contabilidade | A-C, A-S3, A-S2, A-D2 | I2 — Cifra de dados da contabilidade | C2 — EDR + MFA + formação; C4 — backups imutáveis |
| R3 | Incêndio / falha de energia na sede (todos os servidores no mesmo local) | A-S1..S3, A-N1, A-N2 | I3 — Indisponibilidade total do e-commerce | C3 — UPS, deteção/extinção de incêndio, controlo de acesso físico; C4 — cópia fora do local |
| R4 *(opcional)* | Falha única do Router1 / ligação ao edifício separado | A-N2, A-N3 | (pode juntar-se a I3) | C5 — redundância de ligação |

> TODO: confirmar a lista final antes de cada um começar a escrever a sua secção.

---

## 1. Introdução e enquadramento

### 1.1 Objetivo do documento
> TODO: plano de segurança para a organização X, que cumpre a política de cibersegurança da UE.

### 1.2 Enquadramento legal e normativo
- **Diretiva NIS2** — Diretiva (UE) 2022/2555 (medidas de gestão de risco, art.º 21; notificação de incidentes, art.º 23).
- **RGPD** — Regulamento (UE) 2016/679: o e-commerce trata dados pessoais de clientes (notificação à CNPD em 72 h, art.º 33).
- Transposição nacional da NIS2 e papel do **CNCS**. > TODO: confirmar o diploma em vigor e citá-lo.
- Normas de referência: **ISO/IEC 27001:2022** e 27002 (controlos), **ISO/IEC 27005** (risco), **NIST SP 800-61** (incidentes).

### 1.3 Descrição da organização e do cenário
> TODO: dar nome e atividade à organização (ex.: PME de comércio eletrónico). Justificar se é entidade "essencial" ou "importante" na NIS2, ou assumir que adota a NIS2 voluntariamente.

**Infraestrutura (do enunciado):**
- **Sede:** Server1 (frontend web), Server2 (BD do e-commerce e da contabilidade), Server3 (contabilidade), Switch1, Router1 (ligação à Internet).
- **Edifício separado:** Switch2, clientes internos Client1…ClientN, ligados à sede pelo Router1.

> TODO: inserir o diagrama do enunciado (redesenhado) e notar as fragilidades à partida: BD partilhada entre e-commerce e contabilidade; frontend sem DMZ aparente; ponto único de falha no Router1; todos os servidores no mesmo edifício.

### 1.4 Âmbito e pressupostos
> TODO: o que fica dentro/fora do âmbito; número estimado de colaboradores e clientes; pressupostos assumidos pelo grupo.

---

## 2. Política Geral de Segurança

### 2.1 Objetivo e âmbito
### 2.2 Princípios (confidencialidade, integridade, disponibilidade; menor privilégio; defesa em profundidade; necessidade de conhecer)
### 2.3 Organização da segurança — papéis e responsabilidades
> TODO: administração/gestão de topo (responsabilidade NIS2, art.º 20), responsável de segurança (CISO), equipa de TI, DPO, colaboradores, fornecedores.

### 2.4 Políticas específicas (uma subsecção curta cada)
- 2.4.1 Classificação e tratamento da informação
- 2.4.2 Controlo de acessos e autenticação (MFA, palavras-passe, revisão de privilégios)
- 2.4.3 Utilização aceitável dos recursos
- 2.4.4 Cópias de segurança
- 2.4.5 Segurança física e ambiental
- 2.4.6 Gestão de fornecedores e cadeia de abastecimento
- 2.4.7 Formação e sensibilização
- 2.4.8 Continuidade do negócio

### 2.5 Conformidade, sanções e revisão
> TODO: periodicidade de revisão (ex.: anual ou após incidente grave), aprovação, consequências do incumprimento.

---

## 3. Inventário de ativos

### 3.1 Metodologia
> TODO: critérios de classificação (ex.: valor C/I/D de 1 a 5, dono do ativo, localização).

### 3.2 Tabela de ativos

| ID | Ativo | Tipo | Localização | Dono | C | I | D | Criticidade |
|---|---|---|---|---|---|---|---|---|
| A-S1 | Server1 — frontend web | Hardware/serviço | Sede | > TODO | | | | |
| A-S2 | Server2 — BD e-commerce + contabilidade | Hardware/serviço | Sede | | | | | |
| A-S3 | Server3 — contabilidade | Hardware/serviço | Sede | | | | | |
| A-N1 | Switch1 | Rede | Sede | | | | | |
| A-N2 | Router1 | Rede | Sede | | | | | |
| A-N3 | Switch2 | Rede | Edifício separado | | | | | |
| A-N4 | Ligação à Internet (ISP) | Serviço externo | — | | | | | |
| A-C | Client1…N | Postos de trabalho | Edifício separado | | | | | |
| A-D1 | Dados de clientes (pessoais) | Informação | Server2 | | | | | |
| A-D2 | Dados contabilísticos/financeiros | Informação | Server2/Server3 | | | | | |
| A-D3 | Cópias de segurança | Informação | > TODO | | | | | |
| A-P1 | Colaboradores | Pessoas | — | | | | | |
| A-F1 | Edifícios (sede e separado) | Instalações | — | | | | | |

> TODO: acrescentar software (SO, SGBD, aplicação web), credenciais/contas privilegiadas e dependências (energia, ISP).

---

## 4. Gestão de risco

### 4.1 Metodologia
> TODO: baseada na ISO/IEC 27005. Risco = Probabilidade × Impacto, escala 1–5; definir os níveis de aceitação (ex.: ≥15 inaceitável, 8–14 tratar, ≤7 aceitar).

### 4.2 Identificação de ameaças e vulnerabilidades
### 4.3 Análise e avaliação dos riscos

| ID | Ameaça | Vulnerabilidade | Ativos | P | I | Risco | Nível |
|---|---|---|---|---|---|---|---|
| R1 | Atacante externo explora a app web | Input não validado; BD acessível a partir do frontend | A-S1, A-S2, A-D1, A-D2 | | | | |
| R2 | Ransomware via phishing | Utilizadores sem formação; rede plana até aos servidores | A-C, A-S3, A-S2, A-D2 | | | | |
| R3 | Incêndio / falha de energia | Todos os servidores e backups na sede | A-S1..S3, A-N1, A-N2 | | | | |

### 4.4 Tratamento do risco
> TODO: para cada risco, a opção (mitigar, transferir, evitar ou aceitar), os controlos (ligar à secção 6) e o risco residual.

### 4.5 Matriz de risco (antes/depois)
> TODO: heatmap 5×5 com a posição inicial e a residual de cada risco.

### 4.6 Monitorização e revisão do risco

---

## 5. Gestão de incidentes

### 5.1 Processo (NIST SP 800-61)
Preparação → Deteção e análise → Contenção, erradicação e recuperação → Atividades pós-incidente.

### 5.2 Equipa e papéis (CSIRT interna), contactos e escalonamento
### 5.3 Classificação e severidade dos incidentes
### 5.4 Obrigações de notificação
- **NIS2 (art.º 23):** alerta precoce em 24 h, notificação do incidente em 72 h e relatório final no prazo de 1 mês, à autoridade/CSIRT nacional.
- **RGPD (art.º 33):** notificação à CNPD em 72 h se houver violação de dados pessoais.

### 5.5 Playbooks

#### I1 — Fuga de dados de clientes (ligado a R1)
- Deteção:
- Contenção:
- Erradicação:
- Recuperação:
- Notificação (NIS2 + RGPD):
- Lições aprendidas:

#### I2 — Ransomware na contabilidade (ligado a R2)
- Deteção:
- Contenção (isolar o segmento dos clientes, desligar o Server3…):
- Erradicação:
- Recuperação (a partir dos backups imutáveis — C4):
- Notificação:
- Lições aprendidas:

#### I3 — Indisponibilidade da sede (ligado a R3)
- (mesma estrutura; liga ao plano de continuidade, 2.4.8)

### 5.6 Registo e melhoria contínua

---

## 6. Controlos técnicos e físicos

Para cada controlo: objetivo, risco(s) que trata, controlo ISO 27001:2022 Anexo A correspondente, implementação no cenário, custo/esforço e como se verifica a eficácia.

### 6.1 Arquitetura proposta
> TODO: diagrama redesenhado com DMZ para o Server1, firewall entre DMZ / servidores internos / edifício separado, VLANs, e a BD separada do frontend.

### 6.2 C1 — Segmentação de rede e WAF (→ R1)
### 6.3 C2 — Proteção de postos: EDR, MFA, formação anti-phishing (→ R2)
### 6.4 C3 — Controlos físicos e ambientais: controlo de acesso à sala de servidores, deteção/extinção de incêndio, UPS/gerador (→ R3)
### 6.5 C4 — Cópias de segurança 3-2-1, com cópia imutável/fora do local (→ R1, R2, R3)
### 6.6 C5 *(opcional)* — Redundância da ligação e do router (→ R4)

### 6.7 Resumo: controlo × risco × ISO 27001

| Controlo | Riscos | ISO 27001:2022 Anexo A |
|---|---|---|
| C1 | R1 | > TODO (ex.: 8.20, 8.22) |
| C2 | R2 | > TODO |
| C3 | R3 | > TODO (cláusulas 7.x — controlos físicos) |
| C4 | R1, R2, R3 | > TODO (ex.: 8.13) |

> TODO: confirmar cada número de controlo na norma antes de entregar.

---

## 7. Conclusão
> TODO: síntese, risco residual aceite, próximos passos e plano de revisão.

## Referências
> TODO: NIS2, RGPD, diploma nacional, ISO/IEC 27001/27002/27005, NIST SP 800-61, materiais da UC.

---

## Anexos (fora do limite de páginas)

> Cada aluno junta **individualmente** um exercício dos guias PL que lhe foi atribuído.

- **Anexo A** — Exercício PL de 1260517: > TODO (guia / exercício)
- **Anexo B** — Exercício PL de 1230977: > TODO
- **Anexo C** — Exercício PL de 1260539: > TODO
