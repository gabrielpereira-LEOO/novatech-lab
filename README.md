# NovaTech Lab

Simulador didático da **Leoo Personalization Academy** para praticar os Módulos 4 (Web Templates) e 5 (Web Campaigns) do curso de Salesforce Marketing Cloud Personalization, no cenário fictício da loja NovaTech.

> **Não é o Marketing Cloud Personalization.** O Lab reproduz os conceitos do curso a partir da documentação pública da Salesforce, não as telas do produto. Nomes de tela e opções do MCP real podem ser diferentes.

## Acessar

**👉 https://gabrielpereira-leoo.github.io/novatech-lab/**

Não precisa instalar nada nem criar conta. Funciona em qualquer navegador atual (Chrome, Edge, Firefox ou Safari), no computador ou no celular. O computador é o mais confortável para editar código.

## Para quem é

- **Alunos:** fazer as Tarefas 8 a 11 sem precisar de uma conta do Marketing Cloud.
- **Instrutores:** demonstrar os conceitos em aula e revisar a entrega dos alunos.

## O que tem em cada aba

| Aba | Módulo | O que você faz |
| --- | --- | --- |
| **Site** | 4 e 5 | Escolhe o visitante (Gabriel, Renata, Tati ou anônimo), navega pela loja e acompanha o **Depurador de campanhas** e o **Event Stream**. |
| **Template** | 4 | Edita as quatro abas do template (Serverside, Handlebars, CSS e Clientside), com pré-visualização e inspetor do `context`. |
| **Sitemap** | 4 | Declara pageTypes e Content Zones e confere quais zonas o template conhece. |
| **Campanhas** | 5 | Monta a campanha com experiências, segmento, zona e regras de targeting (AND, OR, NOT). |
| **Regras globais** | 5 | Configura o limite de frequência e a prioridade entre campanhas. |
| **Teste A/B** | 5 | Configura Controle × Variação, simula o teste e calcula quantos visitantes são necessários. |
| **Tarefas** | 4 e 5 | Mostra os critérios de aceite das Tarefas 8 a 11, que se verificam sozinhos. |
| **Guia** | — | Explica o que o simulador faz, o que não faz e como cada parte se liga ao MCP real. |

## Como usar (alunos)

1. Abra o link acima e comece pela caixa **"Comece por aqui"**, na aba Site.
2. Faça as tarefas na ordem do curso: 8 e 9 (Módulo 4), depois 10 e 11 (Módulo 5).
3. Acompanhe os critérios na aba **Tarefas**. Quando tudo estiver verde, clique em **Copiar entrega** e envie o texto pelo canal da turma.

**Importante:** o trabalho fica salvo **no navegador que você está usando** (armazenamento local). Ele não vai junto se você trocar de computador ou de navegador, e some se você limpar os dados do site ou usar uma janela anônima. Copie a entrega antes de trocar de máquina.

## Para instrutores

- Em **Tarefas → Carregar entrega (instrutor)**, cole o JSON que o aluno enviou para revisar o trabalho dele no Lab. Isso substitui o trabalho salvo no seu navegador.
- O estado inicial reproduz os arquivos das tarefas, **incluindo os problemas que o aluno precisa encontrar**. Não os descreva antes da tarefa.

## Rodar localmente

O Lab é um único arquivo HTML, sem build e sem dependências para instalar.

```bash
git clone https://github.com/gabrielpereira-LEOO/novatech-lab.git
cd novatech-lab
# abra o index.html no navegador ou sirva a pasta:
python -m http.server 8000   # depois acesse http://localhost:8000
```

É preciso internet para carregar as fontes (Google Fonts) e o Handlebars (cdnjs).

## Publicação

O site é publicado pelo **GitHub Pages** a partir da branch `main` (pasta raiz). Toda alteração enviada para a `main` entra no ar em cerca de 1 minuto.

## Estrutura

```
index.html   o simulador completo (HTML, CSS e JavaScript)
README.md    este arquivo
.nojekyll    faz o GitHub Pages servir os arquivos como estão
```

---

Leoo Personalization Academy · material didático. Salesforce e Marketing Cloud Personalization são marcas da Salesforce, Inc.; este projeto não tem vínculo oficial com a Salesforce.
