# FinControl | FIAP

Implementação de **uma tela**, Visão Geral, do projeto acadêmico Fintech.
O layout foi baseado na primeira página do PDF visual da fase 2 fornecido pelo aluno.

Repositório público: https://github.com/tibito013/fincontrol-fiap

## Abrir o projeto

1. Extraia o ZIP inteiro, mantendo as pastas.
2. Abra `index.html` no Chrome, Edge ou Firefox atualizado.

A tela funciona offline, por abertura direta do HTML, sem servidor, JavaScript ou instalação.
O CSS do Tailwind já está compilado em `css/styles.css`; as fontes Inter e o favicon são locais.

## Escopo

- Visão Geral com saldo, receitas, despesas, gráfico e movimentações recentes.
- Menu lateral no computador e menu em grade no celular.
- Links Dashboard e Transações navegam para seções da mesma página.
- Nova transação, Dívidas e Metas permanecem visíveis como na referência, mas desabilitados. A atividade solicita apenas uma tela.
- Dados fictícios. Os quatro lançamentos recentes são uma amostra; não representam todo o movimento do mês.
- O gráfico reproduz as proporções visuais da referência; não constitui uma série monetária calculada.
- Não há cadastro, autenticação, persistência ou integração bancária nesta interface estática.

## Organização

```text
index.html                Estrutura semântica da tela
css/styles.css            Tailwind compilado e estilos próprios
src/input.css             Fonte editável dos estilos e tema
assets/                   Fontes locais, licença e favicon
docs/                     Verificações e licenças
package.json              Comandos de compilação e versões fixas
package-lock.json         Dependências travadas para reprodução
.gitignore                Exclusões do versionamento
```

## Editar e recompilar (opcional)

Apenas quem alterar classes ou estilos precisa do Node.js e npm. O professor não precisa executar estes comandos.

```sh
npm ci
npm run build
```

O comando compila `src/input.css` para `css/styles.css`, lendo as classes de `index.html`.
Tailwind CSS 4.3.5 e CLI 4.3.5. Inter 5.3.1, distribuída por Fontsource.

Documentação: https://tailwindcss.com/docs/installation/tailwind-cli

## Identidade visual

Preserva o nome FinControl, menu azul-escuro, fundo claro, cartões brancos, verde para receitas e vermelho para despesas. Os valores e textos principais foram mantidos da referência. O tom de textos verdes e vermelhos foi escurecido para melhorar a leitura no branco. A legenda do gráfico e o aviso de protótipo esclarecem o conteúdo estático.

## Git e publicação

O ZIP não inclui `node_modules` nem a pasta interna `.git`. O projeto está publicado no repositório acima. Para publicar uma cópia em outro repositório, uma sequência possível é:

```sh
git init -b main
git add .
git commit -m "Implementa tela Visão Geral do FinControl"
git remote add origin URL_REAL_DO_REPOSITORIO
git push -u origin main
```

Substitua `URL_REAL_DO_REPOSITORIO` pela URL fornecida pelo próprio GitHub. Esse marcador é uma instrução, não um link de entrega. Verifique o acesso público sem estar conectado antes de informar a URL no PDF.

## Entrega na FIAP ON

Enviar o ZIP do projeto e um PDF contendo o link público real do repositório.
O PDF final de entrega contém a URL pública do repositório. Abra o link para consultar e baixar os arquivos.
O prazo indicado no enunciado recuperado é 09/12/2026.

## Licenças

Inter: SIL Open Font License, em `assets/OFL.txt`.
Tailwind CSS: MIT, em `docs/TAILWIND-LICENSE.txt`.
Sem bibliotecas, imagens ou fontes carregadas por CDN.
