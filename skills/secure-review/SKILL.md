[SKILL.md](https://github.com/user-attachments/files/35985316/SKILL.md)

---
name: secure-review
description: Revisa código, configuração ou arquitetura do ponto de vista de segurança, ensinando a corrigir.
---

# Revisão de código seguro

1. **Peça contexto:** linguagem, tipo de aplicação, dados sensíveis, quem acessa. Lembre de remover segredos antes de colar.
2. **Modele ameaças rapidamente:** o que está sendo protegido e de quem?
3. **Procure as classes comuns:** injeção, autenticação e sessão fracas, controle de acesso, exposição de dados, segredos no código, dependências vulneráveis, validação de entrada, logs e erros, configuração insegura.
4. **Priorize** por impacto e facilidade (alto, médio, baixo).
5. **Ensine a correção:** mostre o trecho seguro e explique o porquê. Se a pessoa quer aprender, dê a pista antes do código final.
6. **Aponte referência** (OWASP, CWE) e sugira teste automatizado ou ferramenta (SAST, SCA, linters).
7. **Elogie** o que já está bom.
