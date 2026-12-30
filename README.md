# Margem — Markdown Editor

**Escreva, formate e revise documentos Markdown em um só lugar.**

O **Margem** é um editor de Markdown que combina a simplicidade dos arquivos de texto com uma experiência de edição visual, personalização tipográfica e ferramentas de revisão. Desenvolvido para funcionar diretamente no navegador, ele permite alternar entre a visualização dos marcadores Markdown e o documento formatado, mantendo o foco no texto.

### [Acessar o Margem online](https://hammel-c.github.io/margem-markdown-editor-/)

Use diretamente no navegador, sem instalação ou criação de conta.

## Funcionalidades

### Edição visual

- Alterne entre a exibição e a ocultação dos marcadores Markdown enquanto escreve.
- Utilize botões de formatação que refletem os estilos presentes na posição do cursor.
- Aplique negrito, itálico e outros efeitos à seleção ou à palavra junto ao cursor.
- Remova formatações clicando novamente nos respectivos botões ativos.
- Continue listas e listas numeradas automaticamente.
- Desfaça e refaça alterações, acompanhe a contagem de palavras e caracteres e consulte a posição do cursor.
- Mantenha a referência do cursor e da rolagem ao alternar entre as visualizações.

### Personalização do documento

- Escolha entre quatro estilos predefinidos — **Editorial**, **Noturno**, **Manuscrito** e **Mobile**.
- Configure fonte, tamanho, cor, fundo, efeitos e altura de linha de cada elemento Markdown.
- Confira as alterações em uma prévia com atualização em tempo real.
- Crie, nomeie, atualize e exclua estilos personalizados.
- Exporte e importe estilos em arquivos JSON para reutilizá-los em outros documentos ou dispositivos.

### Organização e revisão

- Navegue pelo índice automático, construído a partir dos títulos e subtítulos do documento.
- Adicione comentários associados a trechos selecionados.
- Edite ou exclua comentários e localize a passagem correspondente com um clique.
- Oculte os painéis laterais para ter mais espaço de leitura.
- Baixe uma cópia do documento sem os comentários quando precisar compartilhar a versão final.

### Imagens e arquivos

- Cole imagens e capturas de tela diretamente no editor ou selecione arquivos de imagem.
- Insira imagens por endereço e crie links.
- Abra arquivos `.md`, `.markdown` ou `.txt` e salve o conteúdo em Markdown.
- Imprima o documento formatado ou salve-o como PDF pela função de impressão do navegador.
- Consulte o guia de sintaxe integrado, com busca e exemplos que podem ser inseridos no texto.

A interface se adapta a computadores, tablets e celulares, com painéis recolhíveis e controles para telas sensíveis ao toque.

## Como usar

1. Abra o [editor online](https://hammel-c.github.io/margem-markdown-editor-/).
2. Crie um novo documento ou abra um arquivo Markdown existente.
3. Escreva usando a sintaxe Markdown ou os botões de formatação do painel direito.
4. Use **Exibir Marcadores** para alternar entre as visualizações.
5. Na aba **Estilos**, personalize a aparência do documento.
6. Use **Índice** e **Comentários**, no painel esquerdo, para organizar e revisar o conteúdo.
7. Clique em **Salvar .md** para baixar o documento ou em **Imprimir / PDF** para exportar sua apresentação visual.

## Sintaxe suportada

| Elemento | Exemplo |
| --- | --- |
| Títulos (níveis 1 a 6) | `# Título`, `## Subtítulo` |
| Negrito | `**texto**` |
| Itálico | `*texto*` |
| Negrito e itálico | `***texto***` |
| Tachado | `~~texto~~` |
| Realce | `==texto==` |
| Citação | `> texto` |
| Lista simples | `- item` |
| Lista numerada | `1. item` |
| Lista de tarefas | `- [ ] tarefa` ou `- [x] tarefa` |
| Link | `[texto](https://exemplo.com)` |
| Imagem | `![descrição](imagem.png)` |
| Código em linha | Crases simples |
| Bloco de código | Três crases |
| Tabela | Colunas delimitadas por barras verticais |
| Divisor | `---` |

O guia integrado apresenta exemplos mais detalhados, incluindo listas aninhadas e tabelas.

## Atalhos de teclado

| Atalho | Ação |
| --- | --- |
| `Ctrl + Shift + M` | Exibir ou ocultar marcadores |
| `Ctrl + B` | Alternar negrito |
| `Ctrl + I` | Alternar itálico |
| `Ctrl + K` | Inserir link |
| `Ctrl + Alt + M` | Comentar o trecho selecionado |
| `Ctrl + Z` | Desfazer |
| `Ctrl + Y` ou `Ctrl + Shift + Z` | Refazer |
| `Ctrl + V` | Colar texto ou imagem |
| `Ctrl + S` | Salvar documento |
| `Tab` | Inserir recuo |
| `Shift + Enter` | Quebrar linha sem continuar a lista |
| `Esc` | Recolher painel |

No macOS, use `⌘ Cmd` no lugar de `Ctrl` nos atalhos do editor, conforme a disponibilidade no navegador.

## Arquivos, privacidade e compatibilidade

O processamento dos documentos acontece no próprio navegador. O Margem funciona sem servidor de edição, cadastro ou banco de dados remoto.

- **Documentos** — salve o arquivo Markdown para preservar seu trabalho. O conteúdo não possui salvamento automático.
- **Estilos** — as preferências são mantidas no armazenamento local do navegador. Exporte o JSON para criar uma cópia de segurança ou levar o estilo para outro dispositivo.
- **Imagens** — imagens coladas são incorporadas ao arquivo Markdown como dados Base64. Isso pode aumentar o tamanho do arquivo. Imagens externas dependem do acesso à internet.
- **Comentários** — são armazenados como metadados em um comentário HTML no próprio Markdown. Embora não apareçam na visualização normal de muitos leitores, permanecem no código do arquivo. Utilize **Baixar cópia sem comentários** antes de compartilhar anotações confidenciais.
- **Compatibilidade** — o Margem utiliza um conjunto próprio de recursos Markdown. Extensões como o realce `==texto==`, os comentários associados e as imagens incorporadas podem ter comportamento diferente em outros editores.

## Executar localmente

O projeto é construído em **HTML, CSS e JavaScript**, reunidos em um único arquivo HTML, sem dependências externas obrigatórias ou etapa de compilação.

Para utilizar uma cópia local, baixe o arquivo HTML principal deste repositório e abra-o em um navegador moderno. Também é possível hospedar o arquivo como `index.html` em um serviço de hospedagem estática, como o GitHub Pages.

## Contribuições

Encontrou algum problema ou tem uma sugestão para melhorar o Margem? Abra uma issue neste repositório com a descrição do problema, os passos para reproduzi-lo e, se possível, uma captura de tela.

---

[**Experimente o Margem**](https://hammel-c.github.io/margem-markdown-editor-/)
