# Mente Lendária - Vault Obsidian Exportado

> Extração completa do vault Obsidian do site [mentelendaria.com](https://mentelendaria.com/bem-vindo(a))

[![Páginas Extraídas](https://img.shields.io/badge/Páginas-759-blue)](./docs)
[![Integridade](https://img.shields.io/badge/Integridade-100%25-success)](./metadata_pages.csv)
[![Formato](https://img.shields.io/badge/Formato-Markdown-informational)](./docs)

---

## 📖 Sobre

Este repositório contém a **extração completa** do segundo cérebro digital de **Alan Nicolas**, criador do podcast Vida Lendária e especialista em IA, desenvolvimento pessoal e empreendedorismo.

O conteúdo foi extraído em **23 de Novembro de 2025** utilizando técnicas avançadas de web scraping com automação de navegador (Playwright), garantindo a captura de todo o conteúdo dinâmico renderizado via JavaScript.

---

## 📊 Estatísticas

| Métrica | Valor |
|---------|-------|
| **Total de Páginas** | 759 |
| **Tamanho Total** | 3.99 MB |
| **Links Internos** | 47 únicos |
| **Taxa de Completude** | 100% (conteúdo real) |
| **Formato** | Markdown (.md) |
| **Integridade** | Verificada (SHA256) |

---

## 📁 Estrutura do Repositório

```
vault-export/
├── docs/                           # 759 arquivos Markdown extraídos
│   ├── bem-vindo(a).md            # Página inicial do vault
│   ├── Sobre+Mim_*.md             # Informações sobre Alan Nicolas
│   ├── Cursos_*.md                # Conteúdo de cursos
│   ├── IA_*.md                    # Prompts e ferramentas de IA
│   ├── Livros_*.md                # Resumos e análises de livros
│   ├── MOCs_*.md                  # Mapas de Conteúdo (MOCs)
│   └── ...                        # Outros conteúdos
│
├── metadata_pages.csv             # Metadados completos (hash SHA256, URLs)
├── summary.json                   # Estatísticas da extração
├── report.txt                     # Relatório narrativo do processo
├── todo.md                        # Instruções para reprodução
├── RESUMO_EXECUTIVO.md           # Visão geral dos resultados
├── CHECKLIST_VERIFICACAO.txt     # Verificação de critérios
├── RELATORIO_ANALISE_LINKS.md    # Análise detalhada dos links
└── README.md                      # Este arquivo
```

---

## 🎯 Conteúdo Principal

O vault está organizado nas seguintes categorias:

### 📚 Conhecimento
- **IA e Tecnologia**: Prompts, GPTs, ferramentas digitais
- **Desenvolvimento Pessoal**: Filosofia, mindset, transformação
- **Empreendedorismo**: Marketing, vendas, estratégia

### 🎓 Cursos
- Meu Clone IA
- Mente Lendária
- Dominando Obsidian
- Engenharia de Prompts
- Zona de Genialidade

### 🎙️ Vida Lendária
- Episódios do podcast
- Manifesto e cultura
- Filosofia de vida

### 📖 Livros e Autores
- Resumos e análises
- Autores e pensadores
- Citações e insights

### 🗺️ MOCs (Maps of Content)
- Mapas temáticos organizados
- Conexões entre conceitos
- Navegação estruturada

---

## 🔍 Como Usar

### Opção 1: Navegação Direta

Navegue pelos arquivos Markdown diretamente no GitHub ou clone o repositório:

```bash
git clone https://github.com/SEU_USUARIO/Mente-Lendaria.git
cd Mente-Lendaria
```

### Opção 2: Importar para Obsidian

1. Clone ou baixe este repositório
2. Abra o Obsidian
3. Clique em "Open folder as vault"
4. Selecione a pasta `vault-export/docs`
5. Explore o conteúdo com todas as funcionalidades do Obsidian

### Opção 3: Busca por Metadados

Use o arquivo `metadata_pages.csv` para encontrar páginas específicas:

```bash
# Buscar por título
grep -i "produtividade" metadata_pages.csv

# Buscar por URL
grep "mentelendaria.com/IA" metadata_pages.csv
```

---

## ✅ Verificação de Integridade

Todos os arquivos possuem hash **SHA256** para verificação de integridade. Para verificar:

```bash
# Verificar um arquivo específico
sha256sum docs/bem-vindo\(a\).md

# Comparar com o hash no metadata_pages.csv
grep "bem-vindo(a).md" metadata_pages.csv
```

---

## 📋 Metadados

Cada página extraída contém **frontmatter YAML** com:

```yaml
---
title: Título da Página
url: URL original no site
captured_at: Data e hora da captura
---
```

---

## 🔗 Links Internos

O vault contém **47 links internos únicos** no formato `[[Link]]`:

- ✅ **16 links (34%)** apontam para páginas extraídas
- ⚠️ **31 links (66%)** são exemplos didáticos, placeholders ou recursos privados

Para análise detalhada, consulte: [RELATORIO_ANALISE_LINKS.md](./RELATORIO_ANALISE_LINKS.md)

---

## 📄 Documentação Completa

- **[RESUMO_EXECUTIVO.md](./RESUMO_EXECUTIVO.md)** - Visão geral dos resultados
- **[report.txt](./report.txt)** - Relatório narrativo do processo
- **[todo.md](./todo.md)** - Instruções para reprodução local
- **[CHECKLIST_VERIFICACAO.txt](./CHECKLIST_VERIFICACAO.txt)** - Verificação de critérios
- **[RELATORIO_ANALISE_LINKS.md](./RELATORIO_ANALISE_LINKS.md)** - Análise de links internos

---

## 🛠️ Metodologia

A extração foi realizada usando:

1. **Playwright** - Automação de navegador para JavaScript dinâmico
2. **Python 3.11** - Scripts de scraping e pós-processamento
3. **BeautifulSoup** - Parsing de HTML (tentativa inicial)
4. **Crawling Recursivo** - Descoberta automática de todas as páginas
5. **Verificação SHA256** - Garantia de integridade dos dados

### Conformidade

✅ **robots.txt verificado**: `User-agent: * Allow: /`  
✅ **Rate limiting aplicado**: 1 segundo entre requisições  
✅ **Respeito às políticas**: Extração ética e responsável

---

## 📊 Estatísticas Detalhadas

```json
{
  "total_pages": 759,
  "successful_pages": 759,
  "failed_pages": 0,
  "total_size_mb": 3.99,
  "total_internal_links": 47,
  "average_page_size": 5513
}
```

---

## 🤝 Contribuições

Este é um repositório de arquivo/backup. Para contribuições ao conteúdo original, visite:

- **Site**: [mentelendaria.com](https://mentelendaria.com)
- **Podcast**: [Vida Lendária](https://mentelendaria.com/Vida+Lendária)
- **Instagram**: [@alanicolas](https://instagram.com/alanicolas)
- **LinkedIn**: [Alan Nicolas](https://linkedin.com/in/alanicolas)

---

## 📜 Licença e Créditos

**Conteúdo Original**: © Alan Nicolas - Mente Lendária  
**Extração**: Realizada por Manus AI em 23/11/2025  
**Propósito**: Backup, preservação e acesso offline ao conhecimento

⚠️ **Nota**: Este repositório é apenas para fins de backup e estudo pessoal. Todo o conteúdo pertence ao autor original.

---

## 📞 Contato

Para questões sobre o conteúdo original:
- **Email**: contato@alanicolas.com
- **Suporte**: suporte@academialendaria.com.br

---

**Última Atualização**: 23 de Novembro de 2025  
**Versão**: 1.0.0
