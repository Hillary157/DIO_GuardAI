# 🛡️ GuardAI — Especializando o DIO Agent em Análise de Vulnerabilidades

> Este projeto é a minha jornada transformando o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) genérico em um mentor de cibersegurança — um agente que não apenas aponta falhas, mas raciocina sobre impacto, probabilidade e severidade antes de sugerir qualquer correção, exatamente como um profissional de AppSec faria.

---

## 🎯 A especialização que dei ao agente — e por quê

Quando comecei, o DIO Agent respondia de forma genérica, sem contexto de segurança. Minha decisão foi especializá-lo em **análise de vulnerabilidades de código (AppSec)**, por um motivo simples: é o ponto onde a maioria dos times de desenvolvimento mais sente falta de apoio — entender *por que* uma linha de código é perigosa, não só *que* ela é.

Em vez de um agente que devolve respostas prontas, busquei construir um que:

- Pergunta pelo contexto antes de agir (ex.: "esse servidor está exposto à internet? é ambiente de produção ou laboratório?");
- Avalia a vulnerabilidade pela lógica de **impacto × probabilidade × severidade**, em vez de só dizer "isso está errado";
- Cita a técnica correspondente no **MITRE ATT&CK**, trazendo rastreabilidade para a análise;
- Orienta a correção, mas não a entrega pronta sem explicar o raciocínio por trás dela.

Nenhum modelo foi treinado nesse processo — toda a "inteligência extra" do agente vem de arquivos Markdown que ensinam o comportamento esperado. Isso, pra mim, foi a parte mais interessante do desafio: perceber o quanto é possível moldar o comportamento de um agente só com documentação bem estruturada.

---

## 🗂️ O que eu criei ou alterei

| Arquivo | Tipo | O que ele faz |
|---|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Skill (regras) | Roteiro que o agente segue ao analisar uma vulnerabilidade: como investigar, avaliar e orientar a correção |
| `skills/vulnerability-analysis/README.md` | Documentação | Explica a skill em linguagem humana, para quem for ler o repositório |
| `agent/knowledge/security-basics.md` | Base de conhecimento | Define vulnerabilidade, ameaça, risco, a tríade CID (Confidencialidade, Integridade, Disponibilidade) e boas práticas de segurança |
| `agent/persona.md` | Persona | Trecho adicionado orientando o agente a se portar como um especialista em AppSec, sempre perguntando contexto antes de agir |
| `AGENTS.md` | Roteamento de skills | Nova linha na tabela indicando quando o agente deve acionar a skill `vulnerability-analysis` |

### Como pensei a skill (sem receitas prontas)

A ideia por trás do `SKILL.md` não foi escrever "se encontrar X, responda Y". Foi escrever um **roteiro de raciocínio**:

```text
AO ANALISAR UM TRECHO DE CÓDIGO OU CENÁRIO:
  1. Pergunte o contexto antes de qualquer coisa
     (ambiente, exposição, criticidade, dados envolvidos)
  2. Identifique a vulnerabilidade e classifique-a
     (ex.: injeção, autenticação quebrada, configuração insegura)
  3. Avalie:
     - Impacto: o que acontece se for explorada?
     - Probabilidade: quão fácil é explorar, dado o contexto?
     - Severidade: combinação das duas anteriores
  4. Relacione com uma técnica conhecida (MITRE ATT&CK),
     quando aplicável
  5. Sugira a correção, explicando o raciocínio —
     nunca apenas "troque isso por aquilo"
  6. Recomende uma nova validação após a correção
```

Esse formato de roteiro é o que torna a skill reutilizável para outros tipos de vulnerabilidade além da que testei — e foi justamente isso que validei na prática.

---

## 🧪 Colocando a mão na massa: testando com código vulnerável

Para validar a especialização, segui o caminho sugerido no desafio:

1. **Criei um `app.py` vulnerável** — um login que monta a consulta SQL concatenando diretamente o que o usuário digita, um caso clássico de **SQL Injection**.
2. **Pedi ao agente**, já especializado, para analisar o código como um especialista em AppSec. Ele:
   - Identificou a construção insegura da query;
   - Explicou como a exploração funcionaria na prática (ex.: `' OR '1'='1`);
   - Citou a técnica correspondente no MITRE ATT&CK;
   - Reescreveu o trecho usando **consulta parametrizada**.
3. **Apliquei a correção sugerida** e pedi uma nova varredura ao agente, que confirmou a mitigação da falha.
4. **Testei o mesmo cenário num chat genérico** (sem a especialização), só para comparar — a diferença no nível de profundidade e nas perguntas de contexto feitas pelo GuardAI foi nítida.

> 📸 *Prints do processo (análise do `app.py`, perguntas de contexto do agente e a comparação com o chat genérico) estão na pasta `/evidencias` deste repositório.*

---

## ⚙️ Como rodar o GuardAI

1. **Instale o Hermes**, seguindo a documentação indicada no [repositório base do DIO Agent](https://github.com/digitalinnovationone/dio-agent).
2. **Baixe este repositório** (clone ou ZIP) e, **muito importante**, abra o terminal do Hermes diretamente na pasta do projeto — se ele for aberto em outro diretório, o agente simplesmente não encontra os arquivos de skill, conhecimento e persona.
3. Inicie uma conversa descrevendo um cenário real de teste, por exemplo:
   > "Encontrei um servidor Ubuntu de laboratório exposto na internet, parece ter uma porta SSH aberta sem restrição de IP. O que você recomenda?"
4. Confirme que o agente **pergunta pelo contexto** antes de sugerir qualquer comando ou ação — esse foi, pra mim, o principal sinal de que a especialização funcionou de verdade.

---

## 🚀 A melhoria que escolhi

Entre as sugestões de evolução do desafio, optei por padronizar a saída da análise sempre no mesmo formato — **impacto, probabilidade e severidade** — independentemente do tipo de vulnerabilidade analisada. A razão foi prática: isso torna possível comparar diferentes achados lado a lado, como faria uma matriz de risco real usada em times de segurança.

Na prática, isso significou ajustar o `SKILL.md` para sempre fechar a análise com um bloco estruturado, por exemplo:

```text
RESUMO DA ANÁLISE
──────────────────
Vulnerabilidade: SQL Injection
Impacto: Alto (acesso não autorizado a dados de usuários)
Probabilidade: Alta (exploração trivial, sem necessidade de ferramentas avançadas)
Severidade: Crítica
Técnica MITRE ATT&CK: T1190 — Exploit Public-Facing Application
Correção recomendada: consulta parametrizada / prepared statements
```

Esse pequeno ajuste tornou a resposta do agente muito mais próxima de um relatório real de pentest ou de uma análise de SAST, o que achei um ganho relevante para o portfólio.

---

## 🧭 O que essa jornada me ensinou

- **Especializar um agente não exige treinar um modelo** — exige escrever bem. Um bom `SKILL.md` vale mais do que qualquer ajuste de parâmetro.
- **Perguntar antes de agir é, por si só, uma boa prática de segurança.** Um agente (ou uma pessoa) que sugere comandos sem entender o contexto é um risco, não uma ajuda.
- **Padronizar a saída da análise (impacto/probabilidade/severidade) muda tudo na usabilidade** — comparar vulnerabilidades deixa de ser subjetivo e passa a ser estruturado.
- **A tríade CID continua sendo o alicerce de qualquer análise de segurança** — toda vulnerabilidade que estudei, de um jeito ou de outro, ataca confidencialidade, integridade ou disponibilidade.

---

## ✅ Checklist do desafio

- [x] Skill nova em `skills/vulnerability-analysis/`, com `SKILL.md` (contendo `name` e `description`) e `README.md`
- [x] Arquivo de conhecimento em `agent/knowledge/security-basics.md`
- [x] Trecho adicionado em `agent/persona.md`
- [x] Nova linha na tabela de skills do `AGENTS.md`
- [x] Teste com código vulnerável (`app.py` com SQL Injection) e validação da correção
- [x] Testes realizados apenas em código e servidores próprios, de laboratório
- [x] Evidências (prints) documentadas

---

## 📚 Referências

- [Repositório base — DIO Agent](https://github.com/digitalinnovationone/dio-agent)
- MITRE ATT&CK® Framework — [attack.mitre.org](https://attack.mitre.org)
- OWASP Top 10 — [owasp.org](https://owasp.org)

---

*Projeto desenvolvido para fins educacionais, como parte da minha jornada de estudos em Segurança da Informação e Quality Assurance.*
