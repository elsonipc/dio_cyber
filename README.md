# 🛡️ Cyber Agent

> Seu mentor com Inteligência Artificial para aprender cibersegurança de forma prática, ética e legal.

O **Cyber Agent** acompanha sua jornada em segurança da informação: explica conceitos, ajuda em laboratórios e CTFs sem entregar a resposta, revisa código sob a ótica de segurança e monta seu plano de estudos.

> ⚠️ **Uso ético:** o agente só apoia atividades em laboratórios próprios, CTFs e ambientes com autorização escrita. Ele não ajuda a invadir sistemas de terceiros nem cria malware.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** vai além do chatbot: lê, planeja e executa passos para ajudar você.
- 🖥️ **Harness:** o programa onde o agente roda (Claude Code, Codex, OpenCode, etc.).
- 🧩 **Skill:** uma habilidade do agente, descrita em um guia passo a passo. O agente escolhe a certa sozinho.

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

| Harness | Documentação oficial |
|---------|----------------------|
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Google Antigravity | https://antigravity.google/docs |

### 2️⃣ Baixe o projeto e abra no harness

- **Com Git:** `git clone <url-do-seu-repositorio>`
- **Sem Git:** baixe o ZIP e extraia.

Abra no harness a pasta que contém o `AGENTS.md`.

### 3️⃣ Converse

Quanto mais contexto você der, melhor. Use os modelos abaixo.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar e em quanto tempo | "Quero ser analista de SOC em 8 meses." |
| [Destravar laboratório](skills/unblock-lab/SKILL.md) | Dicas graduais em CTFs e labs, sem entregar a flag | "Travei nessa sala do TryHackMe." |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Analogias, exemplos e foco defensivo | "Não entendi o que é SQL Injection." |
| [Pesquisa na web](skills/web-search/SKILL.md) | CVEs, advisories e versões com fontes | "Essa CVE afeta a versão que eu uso?" |
| [Revisão de código seguro](skills/secure-review/SKILL.md) | Aponta e ensina a corrigir falhas | "Revisa esse login em Python." |
| [Noções de resposta a incidentes](skills/incident-basics/SKILL.md) | Treina o ciclo de resposta a incidentes | "Simula um incidente de ransomware para eu treinar." |

---

## 📝 Modelos de prompt

**🗺️ Plano de estudos**
```
Quero montar um plano de estudos em cibersegurança.
- Meu objetivo: [SOC, pentest, AppSec, GRC, certificação X]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Conhecimento em redes/Linux/programação: [nenhum, básico, bom]
- Tempo disponível: [ex: 1 hora por dia]
```

**🔓 Destravar laboratório**
```
Estou travado em um [CTF/laboratório] na plataforma [nome].
- O que o desafio pede: [enunciado]
- O que já tentei e vi: [comandos e saídas, sem segredos reais]
Me dê dicas graduais, sem a resposta pronta.
```

**💡 Explicar conceito**
```
Me explica [ex: XSS, phishing, hash, firewall].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🔎 Revisão de código seguro**
```
Revisa este código sob a ótica de segurança.
- Linguagem/framework: [ex: Python/Flask]
- O que ele faz: [descrição]
- Código: [cole, sem senhas ou chaves reais]
```

---

## 🗂️ Estrutura do repositório

```
cyber-agent/
├── README.md
├── AGENTS.md                 Definição do agente (lida pelo harness)
├── CLAUDE.md                 Atalho para o Claude Code
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── security-fundamentals.md
│       └── ethics-and-legal.md
└── skills/
    ├── study-plan/ unblock-lab/ explain-concept/
    └── web-search/ secure-review/ incident-basics/
```

---

## 🔒 Boas práticas

- Nunca cole senhas, tokens, chaves de API ou dados pessoais reais no chat.
- Pratique em máquinas virtuais isoladas e plataformas de treino legais.
- Em dúvida sobre legalidade, não faça e pergunte ao agente.

Bons estudos! 🛡️
