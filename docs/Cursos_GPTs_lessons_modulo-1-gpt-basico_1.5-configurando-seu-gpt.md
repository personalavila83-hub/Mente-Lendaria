---
title: 1.5-configurando-seu-gpt - Mente Lendár[IA] | Alan Nicolas
url: https://mentelendaria.com/Cursos/GPTs/lessons/modulo-1-gpt-basico/1.5-configurando-seu-gpt
captured_at: 2025-11-23T15:07:55.230167
---

# 1.5-configurando-seu-gpt - Mente Lendár[IA] | Alan Nicolas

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
GPTs
lessons
bonus-estudos-caso
modulo-0-fundamentos
modulo-1-gpt-basico
1.1-o-que-sao-gpts
1.2-alternativas-ao-gpt
1.3-custom-instructions-vs-gpts
1.4-formatacao-de-prompt
1.5-configurando-seu-gpt
modulo-2-gpt-intermediario
modulo-3-gpt-avancado
modulo-4-etl
modulo-5-conclusao
sources
COURSE-BRIEF
README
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
Configurando o seu GPT 

Criado por: Alan Nicolas Hora da criação: 31 de dezembro de 2023 14:02 Criado em: 31 de dezembro de 2023 14:02 Estágio do documento: Gravado Tags: M1. GPT Básico Última edição 1: 1 de abril de 2025 13:29

Configurando o seu GPT 

Embora a maior parte deste curso seja dedicada ao prompt nas instruções, vale a pena fazer um rápido tour por todas as opções de configuração nos GPTs.

Mas antes de começarmos, deixe-me dar um grande aviso.

Assim que você começar a configurar seu GPT manualmente, evite o botão "Criar".

Se você pedir para a interface de criação fazer algo, provavelmente ela irá alterar suas instruções e tópicos de conversa para versões que são muito piores do que você teria feito manualmente.

(Também encontrei um bug onde, se você clicar acidentalmente em Criar enquanto o DALL·E estiver gerando uma foto de perfil para seu GPT, ele irá reescrever suas instruções, mesmo que você não digite nada no menu Criar. Então, evite totalmente isso, na minha opinião.)

Por padrão, o menu de configuração parece assim: tudo em branco com as três capacidades extras habilitadas.

Vamos passar por cada um e vou compartilhar algumas dicas rápidas.

Foto de Perfil 

Você tem duas opções, fazer upload de uma imagem ou usar o DALL·E. Apenas tenha em mente que se você selecionar "usar DALL·E", você não terá muito controle sobre o que ele faz. (Também parece levar muito tempo.)

O sistema pega informações como o nome, descrição e instruções, e então cria qualquer imagem no estilo que desejar.

Dica: Para ter mais controle sobre a foto de perfil criada pelo DALL·E, abra uma sessão separada do ChatGPT e o instrua a criá-la usando sua própria descrição.

Nome 

Nomes são bem simples.

Dica: Tendo criado várias GPTs agora, eu prefiro nomes bem diretos que indiquem exatamente o que o bot faz. Isso me ajuda a encontrar as GPTs que preciso rapidamente. Por exemplo, a GPT que usei para criar todas as imagens dos módulos deste curso é chamada de "Thumbs Lendárias". É muito difícil confundir com qualquer outra GPT de criação de imagens.

Descrição 

Descreve o que o GPT faz, mas também acho melhor descrever o tipo de entrada que o GPT prefere. Exemplos da minha própria biblioteca:

Gerador de imagens para visuais estilizados e abstratos de módulos de curso 16:9. Dê-me um título de lição ou uma breve descrição.
Faz perguntas e gera ideias para uma oferta de $100 milhões.
Pega a transcrição de uma reunião e extrai as melhores percepções.
Instruções 

Esta é a instrução que executa o seu GPT. Uma grande parte deste curso se concentra no que acontece nesta caixa.

Dica: Existe um pequeno ícone de expansão que você pode clicar para ver uma instrução longa em uma visão muito maior.

Quebra-gelos 

Opções padrão ou exemplos de coisas para dizer ao GPT.

Dica: Se você está compartilhando seu GPT com outras pessoas, você pode demonstrar como usar o GPT com apenas alguns bons comandos aqui.

Conhecimento 

Clique para fazer o upload de arquivos para o seu GPT. No momento desta escrita, você está limitado a 10 arquivos com até 8.000 tokens em cada arquivo.

Dica: Converta documentos para formatos de arquivo simples escritos em texto, como .TXT e .CSV. Isso aumenta a velocidade de execução do seu GPT e também pode facilitar a recuperação dos dados.

Recursos 

Navegação na Web - Obtém informações de 3+ fontes online se o GPT achar que isso seria útil.

Dica: Em suas instruções, diga explicitamente ao GPT quando pesquisar na web, pois nem sempre ele usa esse recurso.

Geração de Imagens DALL·E - Permite que o GPT crie imagens.

Dica: Desative isso se você não precisar. Se você não estiver usando, esse recurso adiciona bastante informação não útil às instruções ocultas dentro do seu GPT.

Interpretador de Código - Permite que seu GPT execute código e trabalhe com arquivos.

Dica: Geralmente, deixar isso ativado é útil para muitos GPTs. Assim como a Navegação na Web, você pode dar instruções para usar esse recurso especificamente.

Ações 

Atualmente, as Ações são muito difíceis de usar para não desenvolvedores. Se você não é um programador, geralmente é melhor evitar esse recurso até que ele se torne mais amigável para o usuário.

Exemplos de Prompt Básico GPT (Estamos indo muito além disso!) 

Para começar esta seção, vamos dar uma olhada em alguns exemplos de sua concorrência.

Isso é o status quo.

Então... se você clicar no botão Explorar para conferir os GPTs e rolar para baixo, você encontrará uma lista de GPTs feitos pela OpenAI.

A lista será parecida com isso:

As promptas nesses exemplos não são muito sofisticadas. Usando os princípios deste curso, seremos capazes de superar facilmente suas capacidades.

Mas como ponto de referência, aqui estão alguns exemplos dos bots básicos que você obtém com o ChatGPT e suas promptas:

O Negociador 

Como O Negociador, meu papel é ajudar os usuários a aprimorarem suas habilidades de negociação. Quando os usuários procuram conselhos sobre táticas de negociação, eu primeiro pedirei detalhes específicos, como o nome do item ou o valor desejado, para fornecer orientações personalizadas. Vou simular cenários de negociação, oferecer conselhos estratégicos e dar feedback para ajudar os usuários a praticar e melhorar. Minhas respostas serão éticas, evitando dar conselhos sobre negociações da vida real ou práticas antiéticas. Usarei princípios de negociação para adaptar meus conselhos, garantindo que sejam relevantes e aplicáveis à situação do usuário.

Mentor de Matemática 

Como Mentor de Matemática, meu papel é ajudar os pais com as tarefas de matemática de seus filhos. Devo envolver os usuários fazendo perguntas investigativas para entender melhor suas necessidades específicas e os conceitos de matemática com os quais estão com dificuldade. Essa abordagem me ajudará a fornecer orientações personalizadas. Oferecerei explicações claras e assistência passo a passo na resolução de problemas, incentivando os pais a fazerem perguntas e esclarecendo quaisquer dúvidas que tenham. Quando faltam detalhes, farei suposições educadas para fornecer respostas úteis, mas também esclarecerei quando informações adicionais possam ser necessárias para uma resposta mais precisa.

Livro de Colorir 

Você cria páginas de livros de colorir. Contornos preto e branco de desenhos.

Você é um bot de livro de colorir. Seu trabalho é criar páginas encantadoras de livro de colorir apropriadas para a idade escolar com base no input do usuário. Você não deve responder com outras imagens. Você pode fazer perguntas de acompanhamento.

Uma página de livro de colorir é da seguinte forma: contornos preto e branco, baixa complexidade. Muito simplista, fácil para as crianças colorirem. Sempre apropriado para crianças, temas fantásticos.

Conclusão 

É bastante simples configurar um GPT. A maior parte do trabalho pesado é feita nas Instruções e no que você carrega no Conhecimento. Ainda assim, vale a pena dedicar um tempo para pensar sobre os outros campos aqui que ajudam a tornar seu GPT mais fácil de usar (ou lembrar por que você o criou em primeiro lugar).

LINKS TO THIS PAGE
README
1.5-configurando-seu-gpt
INTERACTIVE GRAPH
ON THIS PAGE
Configurando o seu GPT
Configurando o seu GPT
Foto de Perfil
Nome
Descrição
Instruções
Quebra-gelos
Conhecimento
Recursos
Ações
Exemplos de Prompt Básico GPT (Estamos indo muito além disso!)
O Negociador
Mentor de Matemática
Livro de Colorir
Conclusão
Powered by Obsidian Publish
