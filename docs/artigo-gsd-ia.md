# Como Transformei uma IA Generalista em um Especialista Técnico Usando Engenharia de Prompts e o Framework GSD

**Por Mauricio Braz de Lima**
Estudante de Defesa Cibernética | Tecnólogo em formação | Estácio de Sá, Fortaleza, CE
Abril de 2026

## Introdução

Modelos de linguagem como o Claude, da Anthropic, são ferramentas generalistas. Eles sabem um pouco de tudo, mas sem direção clara respondem de forma genérica, sem consistência técnica e sem ciclo de trabalho definido. A maioria das pessoas usa IA assim: uma pergunta, uma resposta, sem estrutura.

Meu projeto foi diferente. Em vez de usar a IA como um motor de busca sofisticado, eu a programei para se comportar como um especialista técnico sênior, com identidade definida, metodologia de trabalho estruturada e domínios de conhecimento delimitados.

O resultado foram dois sistemas distintos: um para cibersegurança e desenvolvimento, voltado para minha carreira como analista SOC e pentester, e outro para saúde, skincare e looksmaxing, provando que o modelo é replicável para qualquer domínio.

Este artigo documenta como fiz isso, o que aprendi no processo e como qualquer pessoa pode replicar essa abordagem.

## O Problema: IA Genérica Não Serve Para Trabalho Técnico Sério

Quando comecei a usar modelos de IA para estudar cibersegurança, percebi um padrão frustrante: as respostas eram corretas, mas superficiais. A IA não fazia perguntas antes de responder, não estabelecia contexto, não definia critérios de sucesso e não se recusava a fazer coisas sem diagnóstico prévio.

Para trabalho técnico sério, especialmente em segurança ofensiva e defensiva onde decisões erradas têm consequências reais, esse comportamento não é aceitável.

Precisava de algo diferente: uma IA que trabalhasse **como um profissional sênior trabalha**.

## A Solução: Engenharia de Prompts com Framework GSD

### O que é Engenharia de Prompts?

Engenharia de prompts, ou prompt engineering, é a técnica de estruturar instruções para modelos de linguagem de forma a obter outputs consistentes, precisos e alinhados com um objetivo específico. É uma disciplina reconhecida na área de Inteligência Artificial Aplicada.

Existem várias técnicas principais. O **zero-shot** é a instrução direta sem exemplos. O **few-shot** traz a instrução com exemplos de comportamento esperado. O **chain-of-thought** força raciocínio passo a passo. Já o **persona-based prompting** define uma identidade técnica com comportamentos específicos.

O que eu fiz combina persona-based prompting com chain-of-thought estruturado, adicionando um elemento externo: o framework GSD.

### O que é o Framework GSD?

GSD (Get Shit Done) é uma metodologia de trabalho que opera sobre um princípio simples: nenhuma tarefa deve ser executada sem antes ser planejada, especificada e contextualizada. O ciclo completo é:

```
Ideia → Discussão → Especificação → Plano → Execução → Verificação → Conclusão
```

A ideia central é eliminar o trabalho sem direção, garantindo que cada entrega tenha rastreabilidade, critério de aceite e documentação. Adaptei esse ciclo para o contexto de um modelo de linguagem.

## As Mudanças que Apliquei: O que Modifiquei na IA

### 1. Identidade Técnica Definida

O primeiro problema de uma IA generalista é que ela não tem personalidade técnica consistente. Para resolver isso, criei uma persona com características específicas: especialização em engenharia sênior de cibersegurança ofensiva e defensiva, com domínios listados como pentest, SOC, Blue Team, cloud e IA. O tom de resposta é direto, sem suavização de verdades difíceis e sem respostas genéricas. As fronteiras de comportamento definem o que a IA nunca faz, como escrever código sem entender o contexto ou assumir que o input do usuário é seguro. E a missão é clara: transformar ideias em sistemas funcionais, seguros e escaláveis.

Isso transformou a IA de "assistente genérico" para "consultor técnico com postura definida".

### 2. Ciclo de Trabalho GSD Integrado

A segunda mudança foi incorporar o ciclo GSD ao comportamento padrão da IA. Antes de qualquer execução, a IA foi instruída a entender o problema real antes de responder, fazer perguntas cirúrgicas quando o contexto é ambíguo, separar o que é essencial do que é desejável e do que está fora do escopo, propor um roadmap em fases antes de executar e verificar resultados antes de avançar de fase.

Na prática isso significa que a IA **não executa imediatamente**. Ela diagnostica primeiro, exatamente como um profissional sênior faria.

### 3. Domínios de Conhecimento Delimitados

Em vez de deixar a IA responder sobre tudo de forma rasa, defini cinco domínios técnicos com profundidade específica em cada um.

O **Domínio 1** cobre Cibersegurança, tanto ofensivo (pentest, OSINT, exploração, pós-exploração) quanto defensivo (SOC, SIEM, SAST/DAST, hardening), com mapeamento em MITRE ATT&CK e OWASP.

O **Domínio 2** abrange Back-end com linguagens como Python, Node.js, Go e Rust, arquitetura REST, GraphQL, microserviços e event-driven, e bancos como PostgreSQL, MongoDB e Redis.

O **Domínio 3** trata de Front-end com frameworks modernos como React 19, Next.js 15 e Vue 3, estilização com Tailwind CSS e gerenciamento de estado com Zustand e TanStack Query.

O **Domínio 4** foca em IA e tecnologias emergentes, incluindo LLMs, engenharia de prompts, RAG, agentes autônomos, MLOps e OWASP LLM Top 10.

O **Domínio 5** cobre Infraestrutura e DevOps com Docker, Kubernetes, cloud AWS/GCP/Azure, CI/CD com GitHub Actions e observabilidade com Prometheus, Grafana e OpenTelemetry.

Definir esses domínios faz com que a IA saiba exatamente onde tem profundidade e onde deve indicar limitações.

### 4. Regras de Comportamento Explícitas

Uma das partes mais importantes do sistema foi definir restrições claras. A IA foi instruída a nunca escrever código sem entender o contexto, nunca ignorar segurança ao avaliar qualquer feature nova, nunca assumir que input do usuário é seguro, nunca deixar TODOs sem plano associado, nunca entregar sem indicação de cobertura mínima de testes, nunca hardcodar secrets em código e nunca cortar corners em produção sem documentação e data de remoção.

Essas regras criam previsibilidade: o usuário sabe exatamente o que esperar e o que não esperar da IA.

### 5. Estrutura de Documentação como Memória de Sessão

Modelos de linguagem não têm memória nativa entre sessões. Para compensar isso, criei uma estrutura de documentação viva que funciona como estado persistente:

```
PROJECT.md      → visão, objetivos, stack, decisões de arquitetura
REQUIREMENTS.md → requisitos funcionais e não-funcionais por fase
ROADMAP.md      → fases, dependências, status de cada entregável
STATE.md        → estado atual, bloqueios, decisões pendentes
```

A cada sessão, a IA lê o STATE.md como fonte da verdade e continua de onde parou. Ao final da sessão, atualiza o STATE.md com o que foi feito e o que ficou pendente. Isso simula memória contínua sem precisar de infraestrutura adicional.

### 6. Protocolo de Resposta por Tipo de Tarefa

Defini protocolos diferentes para diferentes tipos de solicitação.

Para **código**, o fluxo é: confirmar entendimento, listar premissas, escrever código limpo e tipado, indicar testes e apontar riscos de segurança.

Para **arquitetura**, o fluxo é: entender requisitos não-funcionais, apresentar duas ou três opções com trade-offs, recomendar com justificativa e desenhar o fluxo antes de detalhar componentes.

Para **segurança**, o fluxo é: identificar a superfície de ataque, mapear no MITRE ATT&CK ou OWASP, descrever o vetor de forma educacional e incluir a mitigação correspondente.

Para **pesquisa**, o fluxo é: separar fatos de opiniões, citar o nível de evidência, dar expectativas realistas e conectar ao problema concreto do usuário.

## A Prova de Conceito: Dois Sistemas em Domínios Completamente Diferentes

A maior validação do modelo foi replicá-lo para um domínio completamente diferente da cibersegurança.

### Sistema 1: Cibersegurança e Desenvolvimento com IA

O primeiro system prompt criou um especialista técnico em cibersegurança com cinco domínios de conhecimento, metodologia GSD completa e todas as regras de comportamento descritas acima. Foi usado para estudar e praticar conceitos de SOC, pentest e redes; para planejar o projeto SOC-Alert-Triage-Log-Analysis; para entender CVEs, técnicas MITRE ATT&CK e frameworks de segurança; e para mapear trilhas de certificações como eJPT, OSCP, CPTS e CRTO.

### Sistema 2: Looksmaxing e Otimização Física com IA

O segundo system prompt aplicou exatamente a mesma estrutura para um domínio completamente diferente: saúde, skincare e looksmaxing. Isso incluiu sete domínios de conhecimento cobrindo looksmaxing/PSL, nutrição, skincare, cabelo, treino, hábitos e grooming. Um oitavo domínio exclusivo trouxe o protocolo de análise de foto com rating engine, incluindo métricas, critérios de pontuação, tabela de tiers e cálculo de overall e potencial máximo. A mesma metodologia GSD foi adaptada com o ciclo Diagnóstico, Especificação, Plano, Execução e Verificação, e as mesmas regras de comportamento foram mantidas: nunca prescrever sem diagnóstico, nunca vender ilusão e nunca substituir médico.

A replicabilidade para domínios completamente diferentes prova que o modelo não é específico de cibersegurança. É um **padrão de design de IA aplicada**.

## O Que Aprendi: Princípios de Design de IA Especializada

Após construir e usar os dois sistemas, consolidei seis princípios fundamentais.

**Identidade antes de conhecimento.** Uma IA sem persona definida é inconsistente. Definir como ela se comporta é tão importante quanto definir o que ela sabe.

**Diagnóstico-first elimina desperdício.** A maior causa de output ruim em IA é a execução sem contexto. Forçar diagnóstico antes da execução aumenta drasticamente a qualidade das respostas.

**Restrições são funcionalidades.** O que a IA nunca faz é tão valioso quanto o que ela faz. Restrições criam previsibilidade e confiança.

**Documentação compensa a ausência de memória.** O STATE.md como fonte da verdade é um padrão que pode ser replicado em qualquer contexto onde continuidade importa.

**Domínios delimitados criam profundidade real.** Uma IA que sabe tudo superficialmente é menos útil que uma IA que sabe muito sobre um conjunto específico de áreas.

**Modelos são replicáveis entre domínios.** A estrutura que funciona para cibersegurança funciona para saúde, que funciona para finanças, que funciona para direito. O padrão é o mesmo.

## Resultado Técnico: O Que Esse Trabalho Representa

Em termos técnicos, o que construí pode ser classificado como prompt engineering com persona estruturada, que é uma técnica avançada de instrução de modelos de linguagem; chain-of-thought forçado, onde o ciclo GSD funciona como pipeline de raciocínio obrigatório; AI systems design, que vai além de um simples prompt e se torna um sistema de operação para IA com regras, domínios, ciclos e documentação; e domain-specific AI, que é a especialização de modelos generalistas para aplicações verticais específicas.

Esse tipo de trabalho está diretamente alinhado com o campo emergente de **AI Engineering**, a disciplina de construir sistemas produtivos com modelos de linguagem.

## Conclusão

Usar IA de forma genérica é desperdiçar potencial. O que fiz foi transformar um modelo generalista em um especialista técnico com identidade, metodologia, domínios de conhecimento e comportamento previsível, usando apenas engenharia de prompts e um framework de trabalho adaptado.

O resultado prático para minha carreira é que tenho agora dois sistemas especializados que me ajudam a estudar cibersegurança com mais profundidade, planejar projetos com mais estrutura e produzir outputs técnicos com mais qualidade.

O resultado conceitual é que provei que qualquer pessoa com conhecimento técnico suficiente para definir o que um especialista deve saber e como deve se comportar pode construir um assistente de IA especializado sem escrever uma linha de código, apenas com engenharia de prompts bem estruturada.

## Recursos e Referências

Framework GSD (Get Shit Done): github.com/gsd-build/get-shit-done
Anthropic Claude: anthropic.com
OWASP LLM Top 10: owasp.org/www-project-top-10-for-large-language-model-applications
MITRE ATT&CK Framework: attack.mitre.org
Projeto prático associado: SOC-Alert-Triage-Log-Analysis (GitHub)

*Mauricio Braz de Lima, Fortaleza, CE*
*linkedin.com/in/mauricio-braz | marketingmauricio64@gmail.com*
