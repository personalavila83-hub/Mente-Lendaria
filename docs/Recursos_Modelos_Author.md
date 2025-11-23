---
title: Author - Mente Lendár[IA] | Alan Nicolas
url: https://mentelendaria.com/Recursos/Modelos/Author
captured_at: 2025-11-23T14:34:48.683117
---

# Author - Mente Lendár[IA] | Alan Nicolas

Mente Lendár[IA] | Alan Nicolas
bem-vindo(a)
Sobre Mim
IA
MOCs
Cursos
Vida Lendária
Recursos
ChatGPT
Excalidraw
Frameworks
ibook
Jogos
Modelos
5 min (simples)
Author
Chamada
Default
INDEX
Livro
Nota Diária
Pessoa
Prep Notes
Obsidian
Podcasts
Textos
YouTube
+ Lista Livros (Quick View)
+ Orfãos
+ Sobre Recursos
📇 Index
PLANO_INTEGRACAO_IBOOKS
Conhecimento
_notes
Autores & Pensadores
Livros

<%* let title = tp.file.title if (title.startsWith("Untitled")) { title = await tp.system.prompt("Title"); await tp.file.rename(title); }

tR += "" %>

Faça o resumo deste autor <%* tR += title %> com base na estrutura abaixo com uma saída em markdown, nas listagens faça a impressão sempre usando [[Item]] - Descrição do item e como ele interage com o <%* tR += title %>.


Tag: #escritor Principais Tópicos:

Bio Curta 
Personalidade: 
Pensadores: 

5 pensadores que inspiraram <%* tR += title %>

Filosofias: 

As principais filosofias que inspiraram <%* tR += title %>.

Tipologia de Personalidade e Desenvolvimento 

Eneagrama:

Tipo, asa e seta:
Instinto:
Nível de Consciência:

MBTI:

DISC:

Espiral Dinâmica:

Big Five:

Valores:

Níveis de Clare Graves:

Livros: 
Livros Preferidos: 

Quais os 5 livros preferidos de <%* tR += title %>? Os que ele(a) mais cita.

Autores Similares 

Quais os 5 autores similares, com o mesmo estilo de escrita, filosofia e/ou modelo metal de <%* tR += title %>?

Autores Opostos 

Quais os 5 autores com ideias, filosofia e/ou modelo metal mais opostos de <%* tR += title %>?

Livros Próprios 

Quais os livros de autoria de <%* tR += title %>?

Lista de Livros resumidos: 

Quais são os livros de autoria de <%* tR += title %>?

Table ("![|100](" + cover + ")") as Capa, total as Páginas, rating as Avaliação 
From "Recursos/Livros" 
WHERE contains(author, "<%* tR += title %>") 


<%* const root = "Recursos/Autores" await tp.file.move(root + "/" + title) %>

LINKS TO THIS PAGE
📇 Index
INDEX
INDEX
Author
INTERACTIVE GRAPH
ON THIS PAGE
Bio Curta
Personalidade:
Pensadores:
Filosofias:
Tipologia de Personalidade e Desenvolvimento
Livros:
Livros Preferidos:
Autores Similares
Autores Opostos
Livros Próprios
Lista de Livros resumidos:
Powered by Obsidian Publish
