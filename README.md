# Portal de Aulas Interativas — Educação Digital, Programação & Front-End

Repositório oficial do portal educacional desenvolvido pelo **Prof. Flávio** (`flavifaria/aulasinterativas`), voltado ao ensino de Computação, Lógica de Programação e Desenvolvimento Web para estudantes da rede pública de ensino do Paraná.

A plataforma reúne materiais teóricos objetivos, apresentações interativas em tela cheia com simuladores visuais em tempo real, atividades práticas organizadas em abas e quizzes com correção automática.

---

## Estrutura do Projeto

```text
aulasinterativas/
├── index.html                           # Página inicial com filtro por componente curricular
├── EducacaoDigital/                     # Trilha: Educação Digital e Programação
│   ├── aula-01.html                     # Unidade 01: Introdução à computação
│   ├── aula-02.html                     # Unidade 02: Arte interativa com P5.js
│   ├── aula-03.html                     # Unidade 03: Jogo de corrida (Listas, funções e repetição)
│   ├── aula-04.html                     # Unidade 04: Agrinho 2026 - Desenvolvimento Front-End
│   └── aula-05.html                     # Unidade 05: Página web: do zero à primeira interação
├── FrontEnd/                            # Trilha: Desenvolvimento Front-End
│   └── frontend-aula-01.html            # Aula 01: Como a Internet funciona (Web, URLs e HTTP)
├── LICENSE                              # Licença do repositório
└── README.md                            # Documentação do projeto
```

---

## Trilhas e Conteúdos Disponíveis

### 1. Desenvolvimento Front-End (`FrontEnd/`)
* **Aula 01 — Como a Internet Funciona: A Web e o Protocolo HTTP (`frontend-aula-01.html`):**
  * **10 Laboratórios Interativos + Portal de Conclusão:** Resolução DNS (Nome → IP), dissecador de URL (Absoluta vs. Relativa), formato ASCII e arquitetura *Stateless*, anatomia de Pedidos e Respostas HTTP, métodos (`GET`, `HEAD`, `POST`, `PUT`, `DELETE`), códigos de status (`200`, `304`, `401`, `403`, `404`, `500`), tabela de tipos MIME (`Content-Type`), negociação de conteúdo (`If-Modified-Since`) e performance com conexões TCP persistentes, Proxy e Web Cache.
  * **Atividades Práticas em 5 Abas:** Montador de pedido HTTP em ASCII, verificador de métodos e URLs, diagnóstico de códigos de status, tabela de extensões MIME e roteiro de inspeção real no navegador (`DevTools / F12`).
  * **Quiz de Validação:** 8 questões com explicação detalhada.

### 2. Educação Digital e Programação (`EducacaoDigital/`)
* **Unidade 01 (`aula-01.html`):** Introdução à computação: tecnologias na sociedade do futuro (Hardware, Software, ciclo Entrada–Processamento–Saída, simulador de sistema binário de 4 bits e pilares do Pensamento Computacional).
* **Unidade 02 (`aula-02.html`):** Lógica de programação: criando arte interativa com P5.js (`setup()`, `draw()`, plano cartesiano `(x, y)`, misturador RGB e rastreamento de `mouseX`/`mouseY`).
* **Unidade 03 (`aula-03.html`):** Listas, funções e repetição: criando um jogo de corrida (modularização, inspetor de arrays/vetores e simulador de corrida com laço `for`).
* **Unidade 04 (`aula-04.html`):** Agrinho 2026 — Categoria Desenvolvimento Front-End (arquitetura HTML5 semântica, boas práticas de CSS, acessibilidade com `alt`, responsividade e checklist técnico).
* **Unidade 05 (`aula-05.html`):** Página web: do zero à primeira interação (integração HTML, CSS e JavaScript, manipulação do DOM via `getElementById()` e eventos `onclick`).

---

## Principais Recursos da Plataforma

* **Navegação por Componente Curricular:** Filtro rápido na página inicial (`index.html`) entre *Todos os Componentes*, *Desenvolvimento Front-End* e *Educação Digital e Programação*.
* **Modo Aula Interativa em Tela Cheia:** Apresentações divididas em fases com barra de progresso, controle de zoom de fonte (`70%` a `150%`), atalhos de teclado (`←`, `→`, `Esc`) e suporte a tela cheia nativa.
* **Simuladores Visuais Integrados:** Experimentos interativos executados diretamente no navegador, sem necessidade de instalação de dependências locais.
* **Fixação e Avaliação:** Atividades práticas guiadas e quizzes interativos com feedback imediato para cada alternativa.

---

## Tecnologias Utilizadas

* **HTML5** semântico
* **CSS3** (variáveis customizadas, layouts responsivos e estilos dedicados por componente)
* **JavaScript (Vanilla ES5/ES6)** para simuladores, navegação entre fases, controle de estado e correção de quizzes
* **Bootstrap 5.3** e **Bootstrap Icons** via CDN
* **Prism.js** para destaque de sintaxe em blocos de código
* **Google Fonts** (`Plus Jakarta Sans`, `Inter` e `Roboto Mono`)

---

## Como Executar Localmente ou Publicar

Como o projeto é construído inteiramente com arquivos estáticos (HTML, CSS e JavaScript):

1. **Execução Local:**
   * Baixe ou clone este repositório.
   * Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge ou Safari) ou utilize a extensão **Live Server** no VS Code.
2. **Publicação (GitHub Pages):**
   * Acesse **Settings → Pages** no repositório do GitHub.
   * Em **Source**, selecione a branch principal (`main`) e a pasta raiz (`/root`).
   * Salve e aguarde a geração do link público.

---

## Licença

Este projeto está licenciado sob os termos do arquivo [LICENSE](./LICENSE).
