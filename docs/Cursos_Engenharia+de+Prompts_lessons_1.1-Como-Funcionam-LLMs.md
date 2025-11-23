---
title: 1.1-Como-Funcionam-LLMs - Mente Lendár[IA] | Alan Nicolas
url: https://mentelendaria.com/Cursos/Engenharia+de+Prompts/lessons/1.1-Como-Funcionam-LLMs
captured_at: 2025-11-23T15:06:36.483167
---

# 1.1-Como-Funcionam-LLMs - Mente Lendár[IA] | Alan Nicolas

Mente Lendár[IA] | Alan Nicolas
bem-vindo(a)
Sobre Mim
IA
MOCs
Cursos
Aulas Avulsas
Didática Lendária
Dominando Obsidian
Engenharia de Prompts
lessons
templates
0.0-Engenharia-de-Prompts-Superpoder
1.0-O-que-e-Engenharia-de-Prompts
1.1-Como-Funcionam-LLMs
1.2-Os-10-Mandamentos
1.3-Zero-Shot-vs-Few-Shot
1.4-Chain-of-Thought
1.5-Voz-Tom-e-Estilo
1.6-Tokenizacao
2.0-Tree-of-Thoughts
2.1-Self-Consistency
2.2-Emocoes-na-IA
2.3-Seguranca-Injecao-Prompt
2.4-Do-Prompt-ao-Clone
3.0-Qual-IA-Escolher
3.1-Biblioteca-36-Prompts
3.2-Masterclass-Engenharia-Voz
3.3-Do-Teorico-ao-Pratico
3.4-BONUS-Monetizacao
MELHORIAS-IMPLEMENTADAS
PLANO-ORGANIZACAO
README
REVIEW-REPORT
GPTs
Mente Lendária
Meu Clone IA
Segundo Cérebro com IA
Workshop MVP IA
Zettelkasten
Zona de Genialidade
📇 Index
25 Cursos do Combo Lendário
TEMPLATE-ESTRUTURA-CURSO
Vida Lendária
Recursos
Conhecimento
_notes
Autores & Pensadores
Livros
Como Funcionam as LLMs: O Modelo Mental Certo 

Você usa ChatGPT como uma "caixa mágica"?

Escreve algo, aperta Enter, espera a resposta, e quando o resultado é ruim você pensa "a IA errou"?

Problema: Você não sabe como a IA realmente funciona.

E se eu te dissesse que LLMs (Large Language Models) não são "inteligentes" no sentido tradicional? Que eles são essencialmente compressores probabilísticos de conhecimento?

Nesta aula, você vai entender exatamente como LLMs funcionam. E esse entendimento vai mudar completamente como você escreve prompts.

Por Que Estudar Como LLMs Funcionam? 

Porque saber como funciona = escrever prompts 10x melhores.

Aqui está por quê:

1. Limites Reais vs Hype 

Sem entender a arquitetura interna, você não sabe o que é limitação fundamental vs o que é problema de prompt.

Exemplo:

❌ "Por que a IA não lembra o que eu disse há 2 horas?" → Limitação (janela de contexto)
✅ "Por que a IA escreveu texto genérico?" → Problema de prompt (falta de contexto)
2. Prompts Eficientes 

Engenharia de prompts efetiva não é sobre "fórmulas mágicas". É sobre trabalhar com as restrições do modelo:

Tokens (cada palavra/símbolo tem um custo)
Janela de contexto (memória de trabalho finita)
Padrões estatísticos (a IA não "pensa", ela prevê)
3. Debugging Inteligente 

Quando um LLM falha, você sabe diagnosticar:

É um problema de tokens?
De conhecimento (fora do cutoff date)?
De raciocínio?
4. Vantagem Competitiva 

Enquanto outros seguem receitas de prompt da internet, você entende exatamente:

Quais modelos escolher para cada caso
Como extrair potencial máximo
Por que certas técnicas funcionam (e outras não)

Citação de Andrej Karpathy (ex-OpenAI): "É difícil hackear um sistema que você não entende completamente."

O Conceito Fundamental: "ZIP Probabilístico" 

A melhor analogia para entender LLMs vem de Andrej Karpathy:

"Um LLM é um arquivo ZIP probabilístico da internet."

Deixa eu explicar:

1. Compressão 
Internet: Petabytes de texto (bilhões de páginas, livros, artigos)
Modelo: ~1 terabyte (GPT-4 tem ~1.76 trilhões de parâmetros)
Processo: Compressão lossy (com perdas)

A IA não guarda tudo. Ela guarda padrões estatísticos sobre o que leu.

2. Armazenamento 

Os parâmetros do modelo (1.76 trilhões de números) representam conhecimento de forma implícita:

Não é um banco de dados tradicional
Não é busca de texto
É conhecimento comprimido estatisticamente

Analogia:

Imagine que você lê 10.000 livros sobre marketing. Você não lembra cada palavra, mas lembra padrões: "campanhas de email funcionam melhor com CTAs claras", "headlines curtas convertem mais", etc.

LLMs fazem isso em escala massiva.

3. Descompressão 

Quando você escreve um prompt, a IA descomprime o conhecimento relevante e gera texto probabilisticamente.

Processo:

Prompt: "Escreva 3 dicas de marketing digital"

IA pensa (internamente):
1. "Marketing digital" → ativa padrões sobre [SEO, ads, email, social media]
2. "3 dicas" → gerar lista numerada
3. Token-by-token: calcula probabilidade do próximo token

Resultado:
"1. Use SEO para tráfego orgânico..."


A cada token, a IA calcula: "qual a próxima palavra mais provável?"

Não é mágica. É estatística avançada.

As 2 Fases de Treinamento 

Entender essas 2 fases é crucial:

Fase 1: Pré-Treinamento (O Conhecimento) 

O que acontece:

Modelo lê trilhões de tokens da internet (livros, artigos, sites, código)
Aprende a prever o próximo token em uma sequência
Captura conhecimento geral do mundo

Estatísticas:

Custo: $10-100 milhões
Infraestrutura: Milhares de GPUs por meses
Dados: ~15 trilhões de tokens (GPT-4)

Resultado: Um modelo que "sabe" coisas, mas não sabe como ser útil.

Analogia: É como ter lido a internet inteira, mas sem saber como conversar com pessoas.

Fase 2: Pós-Treinamento (A Personalidade) 

O que acontece:

RLHF (Reinforcement Learning from Human Feedback)
SFT (Supervised Fine-Tuning)
Alinhamento com preferências humanas
Transformação de "conhecedor passivo" em "assistente ativo"

Resultado: O modelo aprende:

Como responder perguntas
Que tom usar
O que é apropriado vs inapropriado
Como seguir instruções

Analogia: É como ensinar alguém que leu a internet inteira a conversar educadamente e ser útil.

Insight crítico:

Conhecimento vem do pré-treinamento
Personalidade vem do pós-treinamento

Por que isso importa?

Se você perguntar algo fora do conhecimento do modelo (pós cutoff date), o pós-treinamento vai "forçar" uma resposta (alucinação).

Exemplo:

Você: "Quem ganhou a eleição presidencial de 2024?"
IA (cutoff 2023): [inventa resposta plausível]


Conhecer as fases ajuda você a identificar quando a IA está "adivinhando".

O Ecossistema Atual (2025) 

Aqui estão os principais players:

Empresa	Modelos	Pontos Fortes	Limitações
OpenAI	GPT-4o, GPT-4	Raciocínio, multimodalidade, plugins	API cara, pouco transparente
Anthropic	Claude 3.7 (Sonnet/Opus)	Segurança, contexto longo (200k tokens), escrita humana	Menos integrado com ferramentas
Google	Gemini 1.5	Multimodalidade, contexto longo	Menos potente em código
Meta	Llama 3	Open-source, adaptável, grátis	Requer customização
xAI	Grok 2	Personalidade diferenciada, menos filtros	Menos madura

Modelos emergentes:

DeepSeek (China): Raciocínio avançado
Mistral (França): Eficiência
Cohere: Empresarial
Como Escolher o Modelo Certo? 

GPT-4: Tarefas complexas, raciocínio, análise

Claude: Escrita criativa, textos longos, tom humano

Llama 3: Código, tarefas técnicas, quando você precisa de controle total

Gemini: Multimodalidade (imagem + texto)

Regra geral: Teste múltiplos modelos no seu caso de uso. Prompts que funcionam bem em um podem não funcionar em outro.

Limitações Fundamentais dos LLMs 

Nenhum LLM é perfeito. Aqui estão as limitações inerentes:

1. Knowledge Cutoff 

A IA só sabe até a data de treinamento.

GPT-4: Cutoff em janeiro 2025 Claude 3.7: Cutoff em dezembro 2024

Solução: Use ferramentas de busca (plugins, RAG).

2. Alucinações 

IA gera informações plausíveis mas falsas.

Por quê? Ela prevê tokens prováveis, não fatos verdadeiros.

Exemplo:

Você: "Cite 5 estudos sobre produtividade publicados em 2024"
IA: [inventa estudos com nomes, datas, autores plausíveis]


Solução: Peça fontes verificáveis. Use Chain-of-Thought.

3. Janela de Contexto Limitada 

A IA tem "memória de trabalho" finita.

GPT-4: ~128k tokens (~100k palavras) Claude 3.7: ~200k tokens (~150k palavras)

Se você ultrapassar, a IA "esquece" o início da conversa.

Solução: Seja conciso. Resuma conversas longas.

4. Raciocínio Inconsistente 

LLMs são incríveis em padrões linguísticos, mas frágeis em lógica e matemática.

Exemplo:

Pergunta: "Se 5 máquinas fazem 5 widgets em 5 minutos, quantas máquinas
          precisam para fazer 100 widgets em 100 minutos?"

Resposta comum (errada): "100 máquinas"
Resposta correta: "5 máquinas"


Solução: Use Chain-of-Thought (CoT) para forçar raciocínio passo a passo.

5. Falta de Experiência do Mundo 

LLMs não experimentam o mundo físico. Eles só leem sobre ele.

Resultado: Podem gerar sugestões teoricamente corretas mas impraticáveis.

Solução: Validar outputs com experiência real.

Pensando em Tokens 

Para escrever prompts eficientes, você precisa pensar em tokens.

O Que São Tokens? 

Tokens são "pedaços" de texto que a IA processa.

Exemplos:

Texto: "No mundo dos LLMs, a tokenização é fundamental"

Tokens: ["No", " mundo", " dos", " L", "LM", "s", ",", " a", " token",
         "ização", " é", " fundamental"]

Total: ~12 tokens


Regra geral:

1 token ≈ 0.75 palavras (inglês)
1 token ≈ 0.5-0.6 palavras (português)
Por Que Tokens Importam? 
Custo: APIs cobram por token
Janela de contexto: Limite de tokens por prompt
Performance: Prompts muito longos = mais lentos

Ferramenta: Use o tokenizer da OpenAI para visualizar tokens: → platform.openai.com/tokenizer

Dica Prática 

Se você tem um prompt de 5.000 palavras, pergunte:

Isso é realmente necessário?
Posso condensar?
Posso usar Few-Shot em vez de explicação longa?

Prompts concisos = mais baratos, mais rápidos, mais eficazes.

Como Isso Muda Seus Prompts? 

Agora que você sabe como LLMs funcionam, aqui estão as implicações práticas:

1. Trabalhe com Padrões, Não Fatos 

LLMs são ótimos em:

✅ Padrões linguísticos ("escreva como X")
✅ Estruturas conhecidas ("formato de email")
✅ Analogias e comparações

LLMs são fracos em:

❌ Fatos específicos (datas, números, nomes raros)
❌ Raciocínio lógico complexo
❌ Informações pós-cutoff

Ação: Use IA para padrões. Valide fatos você mesmo.

2. Forneça Contexto Sempre 

LLMs descomprimem conhecimento baseado no seu prompt. Sem contexto, a descompressão é genérica.

Ruim: "Escreva um email" Bom: "Escreva um email de follow-up para cliente que pediu demo, tom casual, objetivo: agendar call de 15 min"

Quanto mais contexto, melhor a descompressão.

3. Use Técnicas que Combatam Limitações 
Alucinações? → Use Chain-of-Thought (CoT)
Raciocínio fraco? → Force explicação passo a passo
Contexto curto? → Resuma conversas longas
Knowledge cutoff? → Use plugins de busca
Objetivos de Aprendizagem (Resumo) 

Após esta aula, você:

✅ Sabe como LLMs funcionam (ZIP Probabilístico)

✅ Entende as 2 fases de treinamento (pré-treinamento = conhecimento, pós-treinamento = personalidade)

✅ Conhece as limitações fundamentais (cutoff, alucinações, contexto, raciocínio)

✅ Pensa em tokens (custo, performance, janela de contexto)

✅ Usa esse conhecimento para escrever prompts melhores

Exercício Prático: Testando Limitações 

Desafio: Teste as limitações dos LLMs na prática.

Teste 1: Knowledge Cutoff 
Pergunte ao ChatGPT algo que aconteceu depois do cutoff (jan 2025)
Observe se ele alucina ou diz "não sei"
Teste 2: Alucinação 
Peça para citar 5 estudos científicos sobre um tópico específico
Verifique se os estudos existem (busque no Google Scholar)
Teste 3: Raciocínio 
Faça uma pergunta de lógica/matemática complexa
Compare resultado sem CoT vs com CoT (explique passo a passo)
Teste 4: Tokens 
Acesse platform.openai.com/tokenizer
Cole um prompt que você usa. Veja quantos tokens consome
Tente reduzir em 30% sem perder clareza
🎯 Key Takeaways 
LLMs = ZIP Probabilístico da internet (compressão lossy de conhecimento)
2 fases: Pré-treinamento (conhecimento) + Pós-treinamento (personalidade)
Limitações: Cutoff, alucinações, contexto, raciocínio, falta de experiência
Tokens: Unidade básica de processamento (custo, performance, janela de contexto)
Modelo mental correto = Prompts 10x melhores
🚀 Próximos Passos 

A próxima aula é: "Os 10 Mandamentos da Engenharia de Prompts" — Os 10 princípios fundamentais que todo prompt eficaz deve seguir.

→ 1.2-Os-10-Mandamentos — Próxima aula

Última reflexão:

A maioria das pessoas usa IA como "caixa mágica". Você agora sabe como ela funciona.

Isso te coloca anos-luz à frente.

Use esse conhecimento para escrever prompts que trabalham com as limitações, não contra elas.

Próxima aula: os 10 princípios universais de prompts eficazes.

LINKS TO THIS PAGE
1.0-O-que-e-Engenharia-de-Prompts
README
1.1-Como-Funcionam-LLMs
INTERACTIVE GRAPH
ON THIS PAGE
Como Funcionam as LLMs: O Modelo Mental Certo
Por Que Estudar Como LLMs Funcionam?
1. Limites Reais vs Hype
2. Prompts Eficientes
3. Debugging Inteligente
4. Vantagem Competitiva
O Conceito Fundamental: "ZIP Probabilístico"
1. Compressão
2. Armazenamento
3. Descompressão
As 2 Fases de Treinamento
Fase 1: Pré-Treinamento (O Conhecimento)
Fase 2: Pós-Treinamento (A Personalidade)
O Ecossistema Atual (2025)
Como Escolher o Modelo Certo?
Limitações Fundamentais dos LLMs
1. Knowledge Cutoff
2. Alucinações
3. Janela de Contexto Limitada
4. Raciocínio Inconsistente
5. Falta de Experiência do Mundo
Pensando em Tokens
O Que São Tokens?
Por Que Tokens Importam?
Dica Prática
Como Isso Muda Seus Prompts?
1. Trabalhe com Padrões, Não Fatos
2. Forneça Contexto Sempre
3. Use Técnicas que Combatam Limitações
Objetivos de Aprendizagem (Resumo)
Exercício Prático: Testando Limitações
Teste 1: Knowledge Cutoff
Teste 2: Alucinação
Teste 3: Raciocínio
Teste 4: Tokens
🎯 Key Takeaways
🚀 Próximos Passos
Powered by Obsidian Publish
