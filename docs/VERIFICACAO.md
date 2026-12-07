# Verificação da entrega

Verificação em 07/12/2026, no Chrome instalado no Windows.

## Referência da fase 2

Utilizada a página 1 (Visão Geral) do PDF visual FinControl fornecido pelo aluno. Somente essa tela foi implementada. O modelo de dados localizado anteriormente não foi tratado como referência visual.

## Abertura offline

- `index.html` aberto diretamente por endereço `file:///`, sem servidor.
- Recarregamento com a simulação de rede do Chrome em Offline: layout, fontes, valores e gráfico permaneceram disponíveis.
- Nenhum script, estilo embutido ou dependência remota é necessário para exibir a página.
- Fontes, favicon e CSS compilado estão incluídos no pacote.

## Responsividade

- 320 px: menu em duas colunas, cartões e painéis empilhados; textos e valores legíveis. O último lançamento pode quebrar em duas linhas para evitar cortes.
- 390 px: captura da página completa em formato de celular.
- 768 px: menu superior em quatro colunas e três cartões de resumo; painéis inferiores empilhados.
- 1024 px: menu lateral; três cartões sem cortes visíveis; painéis inferiores empilhados.
- 1440 px: captura de página completa com menu lateral e painéis inferiores lado a lado, como na referência.

A inspeção foi visual. Não foi executada uma auditoria automatizada integral de acessibilidade nem verificação em todos os navegadores.

## Organização e Tailwind

- HTML em `index.html`; estilos em arquivos `.css` separados.
- Classes responsivas Tailwind aplicadas ao layout; tema e componentes definidos em `src/input.css`.
- Compilação local realizada com sucesso pelo Tailwind CLI 4.3.5.
- Gráfico construído com elementos HTML e CSS, sem JavaScript.
- Cabeçalhos, regiões semânticas, link para pular ao conteúdo, foco visível e descrição acessível do gráfico.

## Limite do protótipo

Os botões que pertencem a outras telas estão desabilitados. Links internos navegam na própria tela. Os dados são demonstrativos e não são salvos.

## GitHub

Repositório público: https://github.com/tibito013/fincontrol-fiap

Repositório criado em 07/12/2026 na conta tibito013. Visibilidade pública confirmada pelos metadados do GitHub. O conteúdo publicado deve conter os mesmos 17 arquivos do ZIP; não inclui node_modules nem a pasta interna .git.

A entrega usa o PDF final FinControl-GitHub.pdf. O relatório preliminar da etapa anterior não deve ser utilizado como PDF de entrega.
