# Agência Criativa Web
 
Site institucional responsivo de uma agência de design digital fictícia, com as seções Home, Sobre Nós, Serviços, Depoimentos e Contato.
 
O CSS foi organizado com a metodologia **BEM** (módulo anterior) e agora é escrito em **SASS**, dividido em partials e compilado para um CSS final. Nenhum layout ou seção novo foi adicionado.
 
## Tecnologias
 
- HTML5 semântico
- CSS3 (Flexbox, Grid, unidades relativas, media queries)
- SASS (partials, variáveis, mixins, operadores e aninhamento moderado)
- Node.js + npm para compilar o SASS
 
## Estrutura
 
```
.
├── index.html
├── package.json
├── scss/
│   ├── estilos.scss          # arquivo principal (importa os partials com @use)
│   ├── _variaveis.scss       # cores, espaçamentos, fontes e breakpoints
│   ├── _mixins.scss          # mixins reutilizáveis
│   ├── _base.scss            # reset e estilos gerais
│   ├── _layout.scss          # cabeçalho, home, seções, grids e rodapé
│   └── _componentes.scss     # botão, card, depoimento e formulário
└── css/
    └── estilos.css           # CSS compilado (referenciado no index.html)
```
 
## Recursos SASS utilizados
 
- **Variáveis:** cores, espaçamentos, fontes e breakpoints em `_variaveis.scss`
- **Mixins:** `botao-padrao`, `espacamento-secao`, `superficie`, `flex-centro` e `ate` (media query)
- **Operadores:** `calc($espaco-md / 2)` para valores proporcionais
- **Aninhamento moderado:** uso de `&__elemento` e `&--modificador`, mantendo as classes BEM e o CSS final com seletores simples
