# 🧠 GSD AI Frameworks

> System prompts especializados e templates GSD para transformar IA generalista em especialista técnico.

**Por Mauricio Braz de Lima**
Estudante de Defesa Cibernética | Tecnólogo em formação | Estácio de Sá, Fortaleza, CE

---

## O que é este repositório?

A maioria das pessoas usa IA como motor de busca sofisticado: uma pergunta, uma resposta, sem estrutura.

Este repositório documenta uma abordagem diferente: **transformar modelos de linguagem generalistas em especialistas técnicos** com identidade definida, metodologia de trabalho estruturada e domínios de conhecimento delimitados — usando apenas engenharia de prompts e o framework GSD.

O resultado são **sistemas de IA especializados** que:
- Diagnosticam antes de executar
- Operam com ciclo de trabalho definido
- Têm restrições explícitas de comportamento
- Produzem outputs técnicos com qualidade consistente

---

## 🗂️ Estrutura do repositório

```
gsd-ai-frameworks/
├── frameworks/
│   ├── cybersec/
│   │   └── SYSTEM_PROMPT.md     → Especialista em cibersegurança e desenvolvimento
│   └── looksmaxing/
│       └── SYSTEM_PROMPT.md     → Especialista em otimização física e skincare
├── templates/
│   ├── PROJECT.md               → Template de visão e arquitetura do projeto
│   ├── REQUIREMENTS.md          → Template de requisitos funcionais e não-funcionais
│   ├── ROADMAP.md               → Template de fases e entregáveis
│   └── STATE.md                 → Template de estado de sessão (memória da IA)
└── docs/
    └── artigo-gsd-ia.md         → Artigo completo explicando a metodologia
```

---

## ⚙️ O Framework GSD

GSD (Get Shit Done) é uma metodologia de trabalho que opera sobre um princípio simples: nenhuma tarefa deve ser executada sem antes ser planejada, especificada e contextualizada.

```
Ideia → Discussão → Especificação → Plano → Execução → Verificação → Conclusão
```

Adaptei esse ciclo para o contexto de modelos de linguagem, criando um padrão de operação que elimina respostas genéricas e força diagnóstico antes da execução.

---

## 🚀 Como usar

### 1. Escolha o framework para o seu domínio

Cada pasta em `frameworks/` contém um system prompt pronto para uso.

### 2. Cole o system prompt no campo de instruções do sistema

Em qualquer plataforma que suporte system prompts (Claude, ChatGPT, etc.), cole o conteúdo do `SYSTEM_PROMPT.md` no campo de instruções do sistema ou custom instructions.

### 3. Use os templates GSD para manter contexto entre sessões

A pasta `templates/` contém os arquivos de documentação viva do GSD. Cole o conteúdo relevante no início de cada sessão para que a IA retome de onde parou.

### 4. Adapte para o seu domínio

A estrutura é replicável. Para criar um novo framework especializado:
1. Defina a identidade e missão do especialista
2. Liste os domínios de conhecimento com profundidade específica
3. Escreva as regras de comportamento explícitas
4. Integre o ciclo GSD ao comportamento padrão
5. Crie a estrutura de documentação viva correspondente

---

## 📦 Frameworks disponíveis

### 🔐 Cybersegurança e Desenvolvimento com IA
Especialista sênior em cibersegurança ofensiva e defensiva, desenvolvimento full-stack e integração de IA em sistemas produtivos.

**Domínios:** Pentest / Red Team · Blue Team / SOC · Back-end · Front-end · IA e LLMs · DevOps e Infraestrutura

→ [`frameworks/cybersec/SYSTEM_PROMPT.md`](frameworks/cybersec/SYSTEM_PROMPT.md)

---

### 💎 Looksmaxing e Otimização Física com IA
Especialista em otimização física masculina e feminina, looksmaxing baseado em evidências, skincare, nutrição e hábitos de alto impacto estético.

**Domínios:** Looksmaxing / PSL · Nutrição · Skincare · Cabelo · Treino · Hábitos · Análise facial com rating engine

→ [`frameworks/looksmaxing/SYSTEM_PROMPT.md`](frameworks/looksmaxing/SYSTEM_PROMPT.md)

---

## 📖 Leia o artigo completo

O artigo [`docs/artigo-gsd-ia.md`](docs/artigo-gsd-ia.md) documenta todo o processo: o problema que motivou o projeto, as técnicas de engenharia de prompts aplicadas, as mudanças específicas feitas nos modelos e os princípios consolidados após uso real.

---

## 🔬 Conceitos técnicos aplicados

- **Persona-based prompting** — identidade técnica com comportamentos específicos
- **Chain-of-thought estruturado** — o ciclo GSD como pipeline de raciocínio obrigatório
- **Domain-specific AI** — especialização de modelos generalistas para aplicações verticais
- **AI Systems Design** — sistema de operação com regras, domínios, ciclos e documentação
- **Simulated memory** — STATE.md como fonte da verdade entre sessões

---

## 👤 Autor

**Mauricio Braz de Lima**
Estudante de Defesa Cibernética — Estácio de Sá, Fortaleza, CE
Abril de 2026

- LinkedIn: [linkedin.com/in/mauricio-braz](https://linkedin.com/in/mauricio-braz)
- Email: marketingmauricio64@gmail.com
- Projeto prático associado: SOC-Alert-Triage-Log-Analysis

---

## 📄 Licença

MIT License — livre para usar, adaptar e distribuir com atribuição.
