# Currículo — Pedro Augusto Ferreira Cardoso

Currículo pessoal em página única, escrito à mão em HTML, CSS e JavaScript puro. Sem framework, sem build, sem dependências: é abrir o `index.html` e pronto.

**Português e inglês na mesma página**, com um botão que troca todo o conteúdo, o título da aba e o texto alternativo da foto.

---

## O que tem

- **Dois idiomas** — PT/EN com dicionário completo em JavaScript. A escolha fica salva no navegador.
- **Tema claro e escuro** — segue a preferência do sistema na primeira visita e respeita a escolha depois.
- **Impressão pensada para A4** — o botão *Imprimir / PDF* usa uma folha de estilo própria: fundo branco, texto escuro, sem menus, quebras de página controladas.
- **Navegação com scrollspy** — o item do menu acompanha a seção visível.
- **Acessibilidade** — link para pular ao conteúdo, `aria-label` traduzidos, foco visível, contraste conferido nos dois temas e respeito a `prefers-reduced-motion`.
- **Responsivo** — de 390px a telas largas, sem rolagem horizontal.
- **Sem requisições externas** — nenhuma fonte, ícone ou imagem vem de CDN. Os ícones são SVG inline e o retrato é local.

## Conteúdo

Resumo, experiência profissional, projetos, competências, formação, certificações, formação complementar, idiomas e interesses.

Os dados vêm do currículo Lattes, do perfil do LinkedIn e dos projetos pessoais. Nada de certificação, proficiência ou número inventado.

## Estrutura

```
Curriculum/
├── index.html        # marcação e conteúdo em português (padrão)
├── Curriculum.css    # tema, layout, responsivo e impressão
├── script.js         # dicionários PT/EN, tema, scrollspy e impressão
├── avatar.png        # retrato usado como favicon e no cabeçalho
└── .gitignore        # mantém PDFs exportados fora do repositório
```

## Como rodar

Não precisa de servidor nem de instalação.

```bash
git clone https://github.com/PedroAu-gusto/Curriculum.git
cd Curriculum
```

Depois abra o `index.html` no navegador — duplo clique basta. Se preferir um servidor local:

```bash
python -m http.server 8000
```

E acesse `http://localhost:8000`.

## Como editar

### Texto

Cada elemento traduzível carrega uma chave:

```html
<h2 data-i18n="summary.title">Resumo</h2>
```

O valor correspondente fica nos dois dicionários em `script.js`:

```js
const I18N = {
  pt: { "summary.title": "Resumo" },
  en: { "summary.title": "Summary" }
};
```

Ao adicionar uma chave, inclua nos **dois** blocos. Para conferir se nada ficou de fora:

```bash
node -e "
const fs=require('fs');
const html=fs.readFileSync('index.html','utf8');
const js=fs.readFileSync('script.js','utf8');
const keys=[...new Set([...html.matchAll(/data-i18n(?:-aria|-alt)?=\"([^\"]+)\"/g)].map(m=>m[1]))];
const d=js.slice(js.indexOf('const I18N'), js.indexOf('const STORAGE_LANG'));
const pt=d.slice(d.indexOf('pt:'), d.indexOf('en:')), en=d.slice(d.indexOf('en:'));
const has=(b,k)=>b.includes('\"'+k+'\"');
console.log('faltando PT:', keys.filter(k=>!has(pt,k)));
console.log('faltando EN:', keys.filter(k=>!has(en,k)));
"
```

Três atributos são suportados: `data-i18n` (texto), `data-i18n-aria` (`aria-label`) e `data-i18n-alt` (`alt`).

### Cores

Tudo sai de variáveis CSS no topo de `Curriculum.css`. O tema escuro é o `:root`; o claro é `html[data-theme="light"]`; a impressão redefine as mesmas variáveis dentro de `@media print`.

## Publicação

O repositório pode ser servido direto pelo GitHub Pages, sem ajuste: *Settings → Pages → Deploy from a branch → main / root*.

## Contato

- E-mail: pedroaugustof.cardoso@gmail.com
- LinkedIn: [in/pedro-augusto31](https://www.linkedin.com/in/pedro-augusto31/)
- GitHub: [PedroAu-gusto](https://github.com/PedroAu-gusto)
- Lattes: [3146914931835117](https://busca-cv-lattes.cnpq.br/curriculo/3146914931835117)

---

## English

Single-page résumé written by hand in plain HTML, CSS and JavaScript. No framework, no build step, no dependencies — open `index.html` and it runs.

**Portuguese and English on the same page**, with a button that swaps all content, the tab title and the photo's alt text.

- **Two languages** — full PT/EN dictionary in JavaScript, choice persisted in the browser.
- **Light and dark themes** — follows the system preference on first visit, then remembers your choice.
- **Print-ready A4** — the *Print / PDF* button uses a dedicated stylesheet: white background, dark text, no menus, controlled page breaks.
- **Scrollspy navigation**, **accessible** (skip link, translated `aria-label`s, visible focus, reduced-motion support) and **responsive** from 390px up.
- **No external requests** — inline SVG icons, local portrait, no CDN fonts or images.

To edit text, add a `data-i18n` key to the markup and the matching entry to both dictionaries in `script.js`. The snippet above checks that neither language is missing a key.
