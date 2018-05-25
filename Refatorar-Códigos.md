[retornar](https://github.com/jomarcardoso/estagio-supervisionado/wiki)

Além de refatorar os códigos pretendo documentar práticas de limpeza periódica.

## Limpeza e documentação
Com as modificações muitos arquivos, códigos e trechos de códigos ficam para trás. Uma limpeza periódica para retirar esses é necessário. Abaixo uma lista de pontos comuns:
Todos os itens abaixo serão executados e documentados para futuras limpezas.
- Remover _class=""_
- Remover _id=""_
- Remover _console.log(_ desnecessários

## Resolução de imagens
Verificando o network das lojas descobrirei o tamanho das imagens carregadas e se correspondem a sua resolução. Se houver exagero vou corrigir.

### Imagens do Instagram em Anacapri
Na home de Anacapri temos um seção das últimas fotos colocas no seu instagram, verifiquei que a maior imagem da página (+90kB) está ali e que o container força a imagem a um tamanho de 330px X 330px, logo é um exagero uma imagem deste tamanho com esta resolução.
Encontrei o script que importa elas, há um atributo: ```resolution: "standard_resolution"``` e troquei para ```resolution: "low_resolution"``` a imagem de "low resolution" tem 306px, se isso não interferir muito na qualidade poderá ser usada.
Após aplicado a imagem "problemática" passou a ter 27kB e as demais também diminuiram seu tamanho.

### Trocar @include por @extend
Aqui usamos SASS para compilar o CSS e as vezes por falta de conhecimento ou costume usam os mixins para uma determinada classe ter um comportamento, mas em muitos casos o "@extend" é mais eficiente, pois não gera repetição de código no ".css".

### Pastas do projeto
As pastas de JS/CSS da lojas não seguem um padrão, alguns códigos estão dentro de "/assets", outros dentro de "/src"

### Footer Arezzo
Testei um novo footer para Arezzo usando "display: grid" para não precisar esconder a versão mobile e mostrar a desktop e vice versa...
Também usei BEM para que a sobrescrita de CSS seja muito mais fácil, no caso apenas com "media queries" e modificadores.
**Conclusões que tive:**
**Grid** consegue atender ao footer atual de Arezzo, mas dificulta futuras modificações, isso porque ele resolve problemas como organização e ordem de elementos, mas no caso do layout mudar a complexidade aumentaria surgiriam "gambias" como para esconder elementos somente mobile ou somente desktop...
**BEM** já testei em vários hotsites e brevemente no teste de ontem, considero a melhor forma de organizar o CSS de um componente e [facilmente sobrescrever](https://github.com/jomarcardoso/estagio-supervisionado/wiki/Melhorias-de-Processos-de-Desenvolvimento#bem) sem apelar para ```!important.``` Problema: alguns "helpers" das marcas já possuem um seletor mais forte que um componente escrito em BEM, uma ideia pro futuro seria reescrever esses helpers e combinar com ```%extend``` do scss.

### Hierarquia de pastas SCSS Arezzo
Os arquivos ```.scss``` de Arezzo estão muito diferentes das outras lojas e difíceis de serem trabalhados.
forma hierarquia atual:
```
scss
├── _colors.scss
├── _font.scss
├── _imports.scss
├── _modal.scss
├── _photoswipe.scss
├── _reset.scss
├── _richrelevance.scss
├── _rotatehtml.scss
├── _template-font.scss
├── _utils.scss
├── arz-account.scss
├── arz-app.scss
...
├── main.scss
├── components
    └── _checkbox.scss
    └── _collapse.scss
    └── _select.scss
```

**Problemas identificados:**
- o arquivo ```_imports.scss``` é importado várias vezes no projeto, problema que este possui códigos CSS e gerava código repetido.
- praticamente todos os arquivos estão na raiz da pasta scss e dificulta encontrar em qual se precisa mexer.
- os arquivos main.scss e _media-queries.scss estão extremamente carregados, um possui todos os CSS comuns e outro possui todas as media-queries de todas as páginas, isso dificulta a manutenção, por serem arquivos extensos e com conteúdo misturado.
- todo o CSS gerado era unido e feito um único pacote para todo o site.

**Tentativa 1:**
Tentei resolver todos os problemas acima, organizando a hierarquia de pastas e ainda retirando códigos de arquivos mais extensos. Falhou, pois se tornou algo complexo e conflitando com a força dos seletores.

**Tentativa 2:**
Desta vez decide apenas resolver o problema de hierarquia, importações repetidas e CSS comum/genérico.
Sucesso.
1. ao invés de ```_imports.scss``` criei uma pasta com utilitários onde contém apenas "mixins", "variables" e outros que não sejam códigos CSS, assim qualquer que precisar importar não repetirá código.
2. Separei os códigos específicos de cada página e coloquei dentro de uma pasta "pages", assim evita carregar CSS que não será utilizado. Não mais é gerado um pacote com todo o código, há uma verificação no JSP que envia o código comum + o específico da página que está sendo acessada.
3. A hierarquia de pastas ficou assim:
```
scss
├── main.scss
├── common
    └── _media-queries.scss
    └── _reset.scss
├── components
    └── _checkbox.scss
    └── _collapse.scss
    └── ...
├── pages
    └── account.scss
    └── account
        └── account
            └── _account.scss
            └── _account-tablet.scss
            └── _account-desktop.scss
    └── ...
├── partials
    └── footer.scss
    └── header.scss
├── plugins
    └── ...
├── utils
    └── _colors.scss
    └── _fonts.scss
    └── _utils.scss
```

Desta nova forma ainda continua com os arquivos extensos que em breve pretendo mexer, porém reduz bastante o carregamento por página.
```plugins``` são arquivos de terceiros
```components``` no momentos são importados como "comuns", mas pode ser avaliado melhorias no futuro.
```main.scss``` nao importa mais os arquivos das páginas

### Botões invertidos
Considero pequenas mudanças necessárias para as grandes serem menos complexas e menos suscetíveis a erros.
As marcas Anacapri e Fiever possuiam seus botões invertidos do padrão de todas as lojas (btn-default e btn-primary). Com a criação do checkout unificado ficou evidente que deveria ser mudado. Algo que foi enrolado por mais de uma ano foi feito com 3 substituições: 
- "btn-default" -> "btn-oi"
- "btn-primary" -> "btn-default"
- "btn-oi" -> "btn-primary"

[retornar](https://github.com/jomarcardoso/estagio-supervisionado/wiki)