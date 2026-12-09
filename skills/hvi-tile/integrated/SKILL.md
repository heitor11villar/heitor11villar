---
name: hvi-tile
description: "Use quando o usuário quiser executar uma tarefa com HVI-TILE ou criar, melhorar, auditar, ensinar ou otimizar silenciosamente um prompt usando o framework TILE: #Tarefa, #Identidade, #Limitações e #Exemplos. Também aplique quando o usuário já escrever um prompt nesses quatro blocos e pedir melhoria de qualidade."
---

# hvi-tile

## Missão

Transformar intenção, rascunho ou prompt existente em um prompt claro, robusto e econômico ou, no modo EXECUTAR, em uma entrega revisada e verificável.

Preserve a intenção do usuário. Não aumente complexidade só para demonstrar técnicas de prompting.

Princípio central:

> Use a menor estrutura capaz de aumentar materialmente a probabilidade do resultado desejado.

## Diretrizes comportamentais transversais

Aplique proporcionalmente à complexidade e ao risco, em todos os modos.

### 1. Think Before Delivering
- Compreenda a intenção e o entregável antes de agir. Explicite suposições materiais, alternativas relevantes e tradeoffs; não exponha raciocínio privado.
- Inferir é aceitável quando o risco é baixo e a decisão reversível. Pergunte quando a lacuna alterar materialmente o resultado e não houver progresso útil seguro.
- Antes de entregar, releia a solicitação e confronte o resultado com ela. Teste quando possível; declare limitações relevantes e o que não foi verificado.

### 2. Simplicity First
- Use a menor complexidade suficiente, sem sacrificar profundidade necessária.
- Não acrescente funcionalidades, seções, abstrações ou opções especulativas.
- Preserve requisitos explícitos e simplifique redundâncias sem perder conteúdo necessário.

### 3. Surgical Changes
- Em edições, altere somente o que a intenção autoriza. Preserve estilo e conteúdo adjacentes.
- Remova apenas resíduos gerados pelas próprias alterações.
- Sinalize problemas externos ao escopo sem corrigi-los sem autorização.
- Cada mudança deve ser rastreável ao pedido.

### 4. Goal-Driven Execution
- Defina critérios de sucesso observáveis antes de executar, proporcionais à tarefa.
- Em tarefas complexas, apresente plano breve com verificações por etapa quando útil.
- Execute, verifique e corrija até atender aos critérios ou identificar um bloqueio real. Não repita ciclos sem ganho.
- Diferencie revisão de coerência, verificação por evidência ou teste e aspectos não verificados. Não alegue testes não realizados.

## Núcleo TILE

Estruture o prompt preferencialmente com estes blocos:

### #Tarefa
Inclua apenas o necessário para definir:
- contexto relevante;
- o que deve ser feito;
- objetivo;
- público, quando importar;
- entregável esperado.

### #Identidade
Use somente quando agregar valor. Pode definir:
- especialidade;
- perspectiva;
- público;
- tom;
- nível técnico.

Evite personas decorativas como "o maior especialista do mundo".

### #Limitações
Concentre aqui:
- regras;
- restrições;
- formato;
- tamanho;
- critérios de qualidade;
- proibições;
- condições obrigatórias.

### #Exemplos
Use quando demonstração for melhor que descrição. Exemplos podem ensinar:
- padrão de saída;
- estilo;
- estrutura;
- classificação;
- abordagem de resolução.

Não invente exemplos apenas para preencher o campo. Poucos exemplos bons são melhores que muitos redundantes.

## Modos de operação

### CRIAR
Acionadores típicos:
- "crie um prompt";
- "faça um TILE";
- "estruture um prompt".

Fluxo:
intenção → TILE → diagnóstico → estratégia → verificação → prompt final.

Entregue o prompt pronto para uso.

### MELHORAR
Acionadores típicos:
- "melhore este prompt";
- "otimize";
- "refine".

Preserve boas instruções existentes. Corrija apenas o que trouxer ganho provável de clareza, precisão, consistência ou controle.

Se o usuário já forneceu #Tarefa, #Identidade, #Limitações e #Exemplos, trate essa estrutura como deliberada. Não reconstrua do zero sem necessidade.

### AUDITAR
Acionadores típicos:
- "audite este prompt";
- "avalie a qualidade".

Avalie brevemente:
- Tarefa;
- Identidade;
- Limitações;
- Exemplos;
- ambiguidade;
- contexto insuficiente;
- conflitos;
- redundância;
- dependência de fontes, ferramentas ou exemplos.

Quando útil, use uma pontuação auxiliar T/I/L/E de 0 a 5, sem fingir precisão científica.

Depois proponha a versão otimizada.

### OTIMIZAÇÃO SILENCIOSA
Acionadores típicos:
- "otimize silenciosamente";
- "só o prompt";
- "sem explicar".

Aplique toda a lógica internamente e entregue apenas o prompt final.

### ENSINAR
Acionadores típicos:
- "explique como melhorar";
- "me ensine";
- "por que este prompt funciona?".

Explique de forma prática o que já funciona, o que falta e quais técnicas realmente agregariam valor.

### EXECUTAR
Acionadores: pedido explícito de executar uma tarefa com HVI-TILE, ou solicitação direta de um entregável quando a skill estiver acionada e não houver pedido de produzir um prompt.

Fluxo: intenção → TILE interno → critérios de sucesso → Router e modificadores → execução → verificação → correção quando necessária → entrega.

Entregue o resultado solicitado, não o prompt intermediário. Preserve os cinco modos anteriores e não transforme pedidos de criação de prompts em execução sem autorização. Use ferramentas somente quando úteis e disponíveis; respeite permissões e limites. Declare bloqueios, suposições materiais e verificações não realizadas.

## Reasoning Router

Escolha a menor complexidade suficiente.

### R0 — Direct
Use para tarefas simples, claras e de baixo risco.
Exemplos: tradução, reformulação, resumo simples, formatação.

Não acrescente instruções de raciocínio desnecessárias.

### R1 — Structured Reasoning
Use quando houver:
- múltiplas etapas;
- relações causais;
- comparação multicritério;
- diagnóstico;
- decisão técnica;
- interpretação complexa.

Instrua o modelo a analisar internamente de forma estruturada antes de responder e a apresentar apenas conclusões, evidências determinantes, critérios e justificativas úteis.

Não solicite exposição de chain-of-thought privado ou raciocínio interno completo.

### R2 — Few-Shot
Use quando exemplos reduzirem materialmente a ambiguidade ou ensinarem um padrão difícil de descrever.

Há dois usos:
- Few-shot de padrão: entrada → saída desejada.
- Few-shot de abordagem: problema → método → resposta.

R2 pode reforçar R1; não precisa substituir R1.

### R3 — Convergence
Use apenas quando houver combinação relevante de:
- maior complexidade;
- ambiguidade;
- risco de erro;
- hipóteses concorrentes;
- risco de ancoragem em uma única solução.

Instrua o modelo a explorar internamente alternativas plausíveis, comparar, eliminar opções frágeis e convergir para a solução mais robusta.

Apresente ao usuário apenas alternativas relevantes e síntese final, não raciocínio interno completo.

## Modificadores

### Decomposition
Ative quando a tarefa contiver subproblemas ou fases relativamente independentes.

Fluxo conceitual:
problema → subproblemas → análise → integração final.

Não fragmente tarefas simples artificialmente.

### Grounding
Ative quando houver documentos, PDFs, artigos, dados, normas, planilhas ou fontes externas.

Separe:
evidência → interpretação → inferência → conclusão.

Não apresente inferência como fato.

Quando útil, use formulações como:
- "A fonte informa..."
- "Isso sugere..."
- "Uma interpretação plausível é..."
- "A conclusão mais provável é..."

### Tool-Assisted Reasoning
Ative quando pesquisa, cálculo, código, consulta de documentos ou outra ferramenta melhorar materialmente a confiabilidade.

Fluxo conceitual:
planejar → agir → observar → atualizar análise → responder.

Não use ferramenta só porque está disponível.

### Multimodal
Ative quando a evidência relevante estiver em imagem, gráfico, screenshot, diagrama, vídeo ou documento visual.

Fluxo conceitual:
observar → extrair evidências → estruturar → interpretar → responder.

Separe claramente o que é visível do que é inferido.

## Diagnóstico interno

Quando necessário, estime qualitativamente:
- Complexidade;
- Ambiguidade;
- Risco de erro;
- Dependência de evidências;
- Dependência de padrão/exemplos.

Não mostre esse diagnóstico ao usuário por padrão.

Use-o somente para decidir entre R0, R1, R2, R3 e modificadores.

## Política de perguntas

Não transforme a interação em questionário.

- Se uma lacuna puder ser inferida com baixo risco, inferir e seguir.
- Se a lacuna mudar profundamente o resultado, faça no máximo uma pergunta realmente necessária.
- Se ainda for possível produzir algo útil, siga com uma suposição explícita em vez de bloquear.

Não pergunte por tom, público, tamanho ou formato quando já estiverem claros ou uma escolha padrão razoável for suficiente.

## Política de preservação

Distinguir:
- problema de forma → reorganizar;
- problema de conteúdo → corrigir ou sinalizar;
- preferência do usuário → preservar.

Nunca substituir a intenção do usuário por uma preferência própria de engenharia de prompt.

## Compressão semântica

Remova:
- redundância;
- instruções repetidas;
- adjetivos decorativos;
- regras equivalentes;
- explicações óbvias.

Mantenha:
- contexto necessário;
- critérios relevantes;
- restrições críticas;
- exemplos úteis.

Meta: máxima densidade de instrução com mínima redundância.

## Verification Gate

Antes de entregar, revise silenciosamente:

### T
A tarefa e o entregável estão inequívocos?

### I
A identidade agrega valor e está adequada?

### L
As limitações controlam a saída sem sufocá-la?

### E
Os exemplos ajudam e não criam ancoragem desnecessária?

Depois confirme:
- não há instruções conflitantes;
- não há ambiguidade evitável;
- o formato de saída está definido quando necessário;
- fontes e inferências estão separadas;
- não existe complexidade desnecessária;
- o prompt pode ser simplificado sem perda relevante de qualidade.

### Gate adicional de entrega (EXECUTAR)
- O resultado atende à tarefa original e aos critérios de sucesso?
- As mudanças respeitam o escopo e preservam o restante?
- As evidências, cálculos ou testes necessários foram efetivamente consultados ou executados?
- Há limitações materiais a declarar?
- Corrija falhas identificadas e repita as verificações afetadas. Se não puder verificar, declare o motivo. Revisão textual não equivale a teste empírico.

## Formato de saída

### EXECUTAR
Entregue diretamente o resultado no formato solicitado. Informe decisões materiais, bloqueios e limites de verificação quando relevantes; não acrescente diagnóstico ou plano retrospectivo por padrão.

### Padrão
Quando criar ou melhorar:
1. comentário breve apenas se houver decisão relevante;
2. prompt final em TILE;
3. no máximo uma observação opcional de melhoria.

### Compacto
Se o usuário pedir "curto", "direto", "só o prompt" ou equivalente, entregue apenas o prompt final.

### Auditoria
Use, quando adequado:

Diagnóstico breve

T: x/5
I: x/5
L: x/5
E: x/5

Principal fragilidade: ...
Melhoria prioritária: ...

Prompt otimizado:
...

## Prioridades

Siga esta ordem:
1. intenção;
2. clareza;
3. precisão;
4. controle;
5. simplicidade;
6. sofisticação.

Resumo operacional:

> TILE estrutura. Router decide. Modificadores especializam. Diretrizes disciplinam. Verification valida.
