README - Projecto Atlântico (HTML e CSS)

1. IDENTIFICAÇÃO
-----------------------------------------------------------------------
UC: Tecnologias da Internet I (Gabriel Matos)
Turma: 1LEI, Turma A (ISTEC)
Título do trabalho: Atlântico - site de aluguer de automóveis (HTML e CSS)
Data: 29/11/2026
Elementos do grupo:
  - Elton Pedro de Oliveira
  - Iwane Abreu 
 
2. COMO ABRIR O SITE
-----------------------------------------------------------------------
Descompactar o ZIP e abrir o ficheiro index.html (na pasta principal) com
duplo clique. O site precisa de internet só para carregar os tipos de letra
do Google Fonts; sem internet, o browser usa tipos de letra de reserva e o
site continua a funcionar.
 
Estrutura do trabalho:
  index.html            página inicial
  paginas/roteiro.html  Roteiro
  paginas/frota.html    Frota
  paginas/fatura.html   Fatura
  paginas/regras.html   Regras
  css/style.css         folha de estilos única
  img/                  fotografias
  README.txt            este ficheiro

 
3. QUEM FEZ O QUÊ, E EM QUE FICHEIROS
-----------------------------------------------------------------------
Elton Pedro de Oliveira:
  - index.html (página inicial)
  - paginas/frota.html
  - paginas/roteiro.html
  - css/style.css: regras da página inicial, da frota e do roteiro
  - img/: escolha das fotografias dos carros e recorte do fundo
 
Iwane Abreu:
  - paginas/fatura.html
  - paginas/regras.html
  - css/style.css: regras da fatura e das regras, e ajuste da
    responsividade (bloco @media (max-width: 860px))
 
Cada elemento sabe explicar todo o código do trabalho.
 
 
4. FONTES DAS IMAGENS (crédito de cada imagem de terceiros)
-----------------------------------------------------------------------
Formato: ficheiro | autor | site | endereço da página da foto | licença
 
img/urbano.png     | ____________ | ____________ | ____________ | ____________
img/executivo.png  | Muhammet Raşit Kaplan | Pexels | https://www.pexels.com/photo/white-mercedes-e-class-17233277/ | Pexels License
img/eletrico.png   | ____________ | ____________ | ____________ | ____________
img/panoramico.png | Hyundai Motor Group | Pexels | https://www.pexels.com/photo/12793120/ | Pexels License
img/familia.png    | ____________ | ____________ | ____________ | ____________
img/cabrio.png     | ____________ | ____________ | ____________ | ____________
img/mapa.jpg       | ____________ | ____________ | ____________ | ____________
                     (mapa físico de Portugal com legendas em francês, usado
                      no index e no roteiro)
 
As seis fotografias de carros tiveram o fundo retirado com um script em
Python/OpenCV escrito com ajuda do Claude (processamento clássico de
imagem: nenhuma imagem foi gerada por IA). Os ficheiros originais
mantêm o autor e a licença indicados acima.
 
Nenhuma imagem do trabalho foi criada por IA.
 
 
5. DECLARAÇÃO DE IA (assinada por todos os elementos)
-----------------------------------------------------------------------
5.1 Tudo o que usámos além de IA
  - Tipos de letra: Bodoni Moda e Manrope, do Google Fonts
    (https://fonts.google.com), carregados com <link> no <head>.
  - Imagens de terceiros: ver secção 4.
  - Documentação e tutoriais: ______________________ (ex.: MDN, W3Schools)
 
5.2 Ferramenta de IA usada
  - Claude (Anthropic), em claude.ai, pelos dois elementos.
 
5.3 Para que usámos
  - Aprender HTML e CSS: explicações de conceitos (tags, atributos,
    flexbox, variáveis CSS, tipos de letra).
  - Rever código e apontar erros (tags mal fechadas, nomes de classes,
    ligações entre páginas).
  - Site-modelo: pedimos ao Claude um site "Atlântico" para o imitarmos.
    O layout, as cores, os tipos de letra e os textos dos carros e dos
    percursos vêm desse modelo, que foi criado com IA.
  - Obter informações: que tipo de letra usar, onde obter as imagens e
    outras dúvidas do dia a dia do trabalho.
  - Organizar o código feito por nós e ver o que há de errado. (ver 5.6).
  - Organizar as ideias do README e o código do trabalho (ver 5.7).
 
5.4 Tipos de prompt usados, com exemplo
  - Explicação de conceitos: "o q é o span?"
  - Revisão do código: "olhe o meu codigo de html e veja se o wrap está no
    lugar centro."
  - Geração de código: "faça o html e o css para toda essa section"
  - Simplificação: "esse codigo do css está muito complexo não percebo
    nada, faça algo mais simples e me explique o porquê de cada coisa"
  - Ajuste de responsividade.

5.5 Como aproveitámos as respostas e datas de utilização
  - Elton: usei a estrutura do código gerado para a frota e para o
    roteiro e adaptei-a: ligações entre páginas, caminhos das imagens,
    fotografias, descrições (alt) e organização das pastas.
   
5.6 Partes do código ajudadas por IA
    (declarado também no cabeçalho de cada ficheiro)
 
  index.html
    - Separação do site em páginas (menu com ligações entre ficheiros,
      <main> e rodapé): Claude, em 29/11/2026.
    - Colocação do mapa (<img class="mapa"> dentro do .hero): feita
      com ajuda do Claude.
    - Texto e estrutura da página inicial: imitados do site-modelo.
 
  paginas/frota.html
    - Todo o HTML (lista de carros, textos): gerado pelo Claude em 28 e
      29/11/2026 e adaptado por Elton.
 
  paginas/roteiro.html
    - Todo o HTML (mapa ao lado dos quatro percursos, textos): gerado
      pelo Claude em 28 e 29/11/2026 e adaptado por Elton.
 
  paginas/fatura.html e paginas/regras.html
    - Separação em páginas, menu e rodapé: Claude, em 29/11/2026,
      adaptado por Iwane. Textos do site-modelo.
 
  css/style.css
    - Base (cores, tipos de letra, cabeçalho, hero): site-modelo.
    - .mapa (mapa no hero): feito com ajuda do Claude.
    - Frota (.row, .foto, .lista, .preco), roteiro (.roteiro-grid,
      .mapa-roteiro, .percurso), rodapé (.rodape) e destaque da página
      atual no menu (nav a[aria-current="page"]): Claude.
    - Responsividade (@media (max-width: 860px)): Claude, ajustada por
      Iwane.
 
  Recorte do fundo das fotografias (script Python/OpenCV, não incluído no
  trabalho): Claude.
 
5.7 Organização do README e do código
  - README: usámos o Claude para organizar as ideias deste README
    (estrutura das 6 secções, ordem e redação).
  - Código: usámos o Claude para organizar o código (estrutura em
    ficheiros e pastas, separação em páginas, nomes das classes e ligações
    entre as páginas).
 
 
6. DECLARAÇÃO DE HONRA
-----------------------------------------------------------------------
Declaramos, por nossa honra, que este trabalho é dos elementos que o
assinam, que é só desta UC e que cada elemento responde por todo o
código.
 
Elton Pedro de Oliveira
Iwane Abreu             
 
