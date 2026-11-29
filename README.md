 Aluguer de automóveis

Website de aluguer de automóveis em Portugal, desenvolvido em HTML e CSS.


Nome : Elton e Iwane 
Curso : Engenharia e Informática, 1.º ano 
Turma :  A 



Criamos um ficheiro html , em seguida abriu-se um h1 para colocar o nome do site no topo.

Depois criamos um ficheiro css separado (estilo.css) e ligamos ao html com a tag link no head.

Colocamos as fontes do Google Fonts: a Bodoni Moda nos títulos e no logótipo, e a Manrope no texto.

Corrigimos o link da Bodoni, porque só carregava o itálico. Agora carrega a normal e o itálico.

Mudamos os id e os links do menu para minúsculas (#frota, #roteiro), para o menu funcionar.

Tiramos os br do título e do parágrafo, porque quem decide as quebras de linha é o css.

Apagamos o hr e a linha passou a ser a borda de baixo do header.

O header ficou fixo no topo (position sticky), com fundo e espaçamento.

No menu, ao passar o rato, aparece uma linha dourada por baixo do link.

Criamos a secção da fatura (id fatura) com um formulário (form), para o cliente pedir a fatura.

Dentro do formulário colocamos uma caixa de texto (textarea) já preenchida com o modelo do pedido: nome, WhatsApp do cliente, carro, dia de levantamento, dia de devolução, local e extras.

A caixa de texto tem name="text", porque é esse o nome que o WhatsApp reconhece como mensagem.

O formulário tem action com o link wa.me e o número da empresa, e method get, por isso funciona sem JavaScript.

Colocamos o botão "Enviar pelo WhatsApp" (type submit), que abre o WhatsApp com a mensagem preenchida. O target="_blank" abre num novo separador.

Os botões "Calcular" de cada carro na frota levam para a secção da fatura (href="#fatura").

Criamos a secção das regras (id regras) com uma lista (ul) e seis itens (li): condutor, quilómetros, caução, combustível, segundo condutor e cancelamento.

Em cada regra usamos a tag strong para o título, e a frase da explicação fica logo a seguir.

No css criamos o estilo do formulário (.pedido), da caixa de texto (textarea) e da lista de regras (.regras), com as cores das variáveis do :root.
