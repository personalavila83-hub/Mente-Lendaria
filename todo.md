# TODO.MD - INSTRUÇÕES PARA REPRODUÇÃO LOCAL

Este documento descreve os passos, comandos e scripts utilizados para extrair o conteúdo do vault Obsidian do site `mentelendaria.com`. Siga estas instruções para replicar o processo em um ambiente local.

---

## 1. AMBIENTE E DEPENDÊNCIAS

O processo foi executado em um ambiente Linux (Ubuntu 22.04) com Python 3.11.

**Dependências necessárias:**
- Python 3.8+
- `pip` (gerenciador de pacotes Python)
- `playwright` (biblioteca de automação de navegador)
- `chromium` (navegador para o Playwright)

### 1.1. Instalação

1.  **Instale o Playwright:**

    ```bash
    pip3 install playwright
    ```

2.  **Instale o navegador Chromium para o Playwright:**

    ```bash
    python3 -m playwright install chromium
    ```

## 2. SCRIPTS UTILIZADOS

Dois scripts principais foram utilizados neste processo:

1.  `obsidian_scraper_v2.py`: O script principal que realiza a automação do navegador, autenticação, crawling e extração do conteúdo.
2.  `generate_metadata.py`: Um script de pós-processamento para gerar os metadados finais (hashes, CSV, etc.) a partir dos arquivos já baixados.

## 3. PASSOS PARA REPRODUÇÃO

1.  **Copie os Scripts:**
    - Coloque os arquivos `obsidian_scraper_v2.py` e `generate_metadata.py` em um diretório de sua escolha.

2.  **Execute o Scraper Principal:**
    - Abra um terminal no diretório onde salvou os scripts.
    - Execute o seguinte comando para iniciar a extração:

      ```bash
      python3 obsidian_scraper_v2.py
      ```

    - **O que o script faz:**
        - Cria um diretório `vault-export/`.
        - Lança um navegador Chromium em modo headless (sem interface gráfica).
        - Autentica no site com a senha `@88888888#` (hardcoded no script).
        - Navega recursivamente por todas as páginas do vault, descobrindo novos links.
        - Salva o conteúdo de cada página como um arquivo `.md` no diretório `vault-export/docs/`.
        - O processo pode levar vários minutos, dependendo da velocidade da sua conexão e do tamanho do vault.

3.  **Execute o Gerador de Metadados (Opcional, mas recomendado):**
    - Após a conclusão do scraper principal, execute o script de pós-processamento para garantir que os metadados estão corretos e completos.

      ```bash
      python3 generate_metadata.py
      ```

    - **O que o script faz:**
        - Lê todos os arquivos `.md` na pasta `vault-export/docs/`.
        - Calcula o hash SHA256 de cada arquivo.
        - Extrai informações do frontmatter (título, URL, etc.).
        - Gera os arquivos `metadata_pages.csv` e `summary.json` com os dados atualizados.

## 4. ESTRUTURA DE SAÍDA

Após a execução completa, você terá a seguinte estrutura de arquivos no diretório `vault-export/`:

```
/vault-export/
├── /docs/                  # Contém os 759 arquivos .md extraídos
├── all_links.txt           # Lista de todos os URLs únicos encontrados
├── metadata_pages.csv      # CSV com metadados de cada página (hash, tamanho, etc.)
├── report.txt              # Relatório narrativo do processo de extração
├── summary.json            # Resumo estatístico da extração
└── todo.md                 # Este arquivo de instruções
```

---

**Gerado por:** Manus AI
