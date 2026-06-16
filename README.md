# Finca — Tela Dashboard

Tela **Dashboard** da fintech **Finca** (app de finanças pessoais), recriada em **HTML + CSS + Tailwind CSS** a partir do protótipo desenhado na Fase 2 do projeto.

> Atividade: *Criar as Páginas do Fintech e subir o seu site no GIT.*

## Objetivo

Recriar uma tela do projeto Fintech usando HTML, CSS e Tailwind CSS, com identidade
visual consistente, responsividade para mobile e o projeto publicado em um
repositório público no GitHub.

## O que foi feito

- **Tela Dashboard** do Finca com:
  - Sidebar de navegação (desktop) e barra de navegação inferior (mobile)
  - Cartões de resumo: saldo total, receitas, despesas e economia do mês
  - Lista de transações recentes
  - Gráfico de gastos por categoria (barras de progresso)
- **Responsividade** total: layout em coluna única no mobile → grade com sidebar no desktop
- **Identidade visual única**: tema dark, marca Finca, gradiente índigo → violeta,
  tipografia e componentes padronizados (cartões, itens de navegação, chips)
- **Ícones em SVG inline** — sem dependências externas, abre offline
- **HTML separado do CSS**: o HTML só contém estrutura e classes; todo o estilo
  vive no `styles.css` (Tailwind compilado + tema customizado)

## Como visualizar

Basta abrir o arquivo **`index.html`** no navegador (duplo clique). O `styles.css`
já está compilado e incluído — **não precisa de internet nem de build** para abrir.

```
finca-dashboard/
├── index.html      ← a tela (abrir este arquivo)
├── styles.css      ← Tailwind compilado (estilos)
└── src/input.css   ← fonte do Tailwind (tema + componentes)
```

## Como recompilar o CSS (opcional, para desenvolvimento)

Caso queira editar os estilos e gerar o `styles.css` novamente:

```bash
npm install
npm run build      # gera styles.css minificado
# ou
npm run dev        # recompila ao salvar (watch)
```

## Tecnologias

- HTML5
- Tailwind CSS v4 (compilado para um arquivo `.css` estático)
- SVG inline para ícones

## Observações

- A fonte usada é a **Inter** (via Google Fonts), com fallback automático para
  fontes do sistema (Segoe UI / system-ui) caso não haja internet — o layout
  não quebra.
- O projeto não utiliza JavaScript (não é necessário para esta tela).
- O Finca chama-se assim por **finanças + âncora financeira**.
