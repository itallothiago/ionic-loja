# 🛍️ LojaApp

Aplicativo de loja virtual desenvolvido com **Ionic + Angular (Standalone)**. A página inicial lista os produtos vindos de uma API pública e, ao clicar em um produto, o usuário é levado a uma segunda página com os detalhes completos.

Projeto acadêmico desenvolvido em grupo, com preços em **Real (R$)** e nomes, descrições e categorias traduzidos para **português do Brasil**.

---

## 📸 Funcionalidades

- Listagem de produtos em cards com imagem, título, descrição resumida, preço e avaliação em estrelas
- Busca por nome ou categoria
- Filtro por categoria
- Página de detalhes com descrição completa, avaliação, preço e parcelamento em 3x
- Navegação entre páginas passando o **ID do produto pela rota**
- Indicador de carregamento (spinner) enquanto os dados chegam da API
- Efeito visual de destaque ao passar o mouse sobre os cards
- Layout responsivo com componentes do Ionic

---

## 🧰 Tecnologias

| Tecnologia | Uso |
|---|---|
| [Ionic](https://ionicframework.com/) | Componentes de interface |
| [Angular](https://angular.dev/) (Standalone) | Framework principal |
| TypeScript | Linguagem |
| HttpClient | Requisições HTTP |
| RxJS | Tratamento de dados assíncronos (Observables) |
| SCSS | Estilização |
| [Fake Store API](https://fakestoreapi.com/) | Fonte dos produtos |

---

## ✅ Requisitos do projeto e onde estão no código

| # | Requisito | Onde está |
|---|---|---|
| 1 | Mínimo de 2 páginas | `src/app/home/` e `src/app/product-detail/` |
| 2 | Uso do `HttpClient` | `src/main.ts` (`provideHttpClient()`) e `product.service.ts` |
| 3 | API com método GET | Fake Store API, em `product.service.ts` |
| 4 | Pipe builtin | `currency` e `titlecase`, nos arquivos `.html` das duas páginas |
| 4 | Pipes personalizadas | `src/app/pipes/truncate.pipe.ts` e `src/app/pipes/stars.pipe.ts` |
| 5 | Service para o HttpClient | `src/app/services/product.service.ts` |
| 6 | Diretiva personalizada | `src/app/directives/highlight.directive.ts` |
| 6 | Diretivas estruturais `@if` e `@for` | `home.page.html` e `product-detail.page.html` |
| ⭐ | Parâmetro passado por rota | `home.page.ts` (envia) → `product-detail.page.ts` (recebe) |

---

## 📁 Estrutura do projeto

```
src/
├── main.ts                        # Bootstrap, HttpClient e locale pt-BR
└── app/
    ├── app.component.ts           # Componente raiz (ion-app + router-outlet)
    ├── app.routes.ts              # Rotas da aplicação
    ├── home/                      # Página 1: lista de produtos
    │   ├── home.page.ts
    │   ├── home.page.html
    │   └── home.page.scss
    ├── product-detail/            # Página 2: detalhes do produto
    │   ├── product-detail.page.ts
    │   ├── product-detail.page.html
    │   └── product-detail.page.scss
    ├── services/
    │   └── product.service.ts     # Comunicação com a API + traduções
    ├── pipes/
    │   ├── truncate.pipe.ts       # Pipe personalizada: corta textos longos
    │   └── stars.pipe.ts          # Pipe personalizada nova: nota → estrelas
    └── directives/
        └── highlight.directive.ts # Diretiva personalizada: destaque no hover
```

---

## 🌐 API utilizada

**Fake Store API** — `https://fakestoreapi.com`

API pública e gratuita, sem necessidade de cadastro ou token.

| Método | Endpoint | Função no projeto |
|---|---|---|
| GET | `/products` | Lista todos os produtos |
| GET | `/products/{id}` | Busca um produto específico |
| GET | `/products/categories` | Lista as categorias |
| GET | `/products/category/{categoria}` | Filtra produtos por categoria |

Como a API retorna os dados em inglês, o `ProductService` aplica um mapa de traduções (títulos, descrições e categorias) usando o operador `map` do RxJS antes de entregar os dados às páginas.

---

## 🪄 Pipes

**Builtin (do Angular)**
- `currency`: formata o preço em Real. Ex.: `{{ product.price | currency:'BRL':'symbol':'1.2-2' }}` → `R$ 109,95`
- `titlecase`: coloca a primeira letra de cada palavra em maiúscula nas categorias

**Personalizadas**
- `truncate`: corta textos longos e adiciona reticências. Ex.: `{{ product.title | truncate:55 }}`
- `stars`: converte a nota numérica em estrelas. Ex.: `{{ 4.2 | stars }}` → `★★★★☆` *(pipe criada do zero, não existe no Angular)*

---

## 🎨 Diretivas

- **`@if`**: exibe o spinner durante o carregamento e a lista/detalhes quando os dados chegam
- **`@for`**: gera um card para cada produto e uma opção para cada categoria
- **`appHighlight`** (personalizada): usa `@HostBinding` e `@HostListener` para aplicar cor de fundo e leve zoom quando o mouse passa sobre o elemento. Uso: `<ion-card [appHighlight]="'#eef6ff'">`

---

## 🧭 Navegação com parâmetro de rota

1. Em `app.routes.ts`, a rota é declarada como `product-detail/:id`
2. Em `home.page.ts`, ao clicar no produto: `this.router.navigate(['/product-detail', id])`
3. Em `product-detail.page.ts`, o ID é lido com `this.route.snapshot.paramMap.get('id')` e usado para buscar o produto na API

---

## 🚀 Como rodar o projeto

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão LTS)
- [Git](https://git-scm.com/)
- Ionic CLI:

```bash
npm install -g @ionic/cli
```

### Passo a passo

```bash
# 1. Clonar o repositório
git clone https://github.com/itallothiago/ionic-loja.git

# 2. Entrar na pasta
cd ionic-loja

# 3. Instalar as dependências
npm install

# 4. Rodar o projeto
ionic serve
```

O app abrirá automaticamente em **http://localhost:8100**.

---

## 📄 Licença

Projeto desenvolvido para fins educacionais.
