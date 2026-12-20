# Changelog — Site Avina

Registro de versões do projeto. Sempre que um arquivo de código for
atualizado, uma nova entrada é adicionada aqui, e o arquivo principal
(`index.html`) recebe um cabeçalho com o número da versão, data/hora e a
descrição da mudança.

---

**V58** — 20/12/2026
Molduras das fotos (página inicial, produto, miniaturas e zoom) agora são
quadradas, como as fotos. A peça não é mais cortada nas laterais. O zoom
grande voltou (uma troca de banner o havia removido sem querer).

**V57** — 20/12/2026
Página Quem somos com o texto da fundadora. Rodapé com hierarquia: títulos
em branco, negrito e com linha; links em tom mais suave.

**V56** — 20/12/2026
Banner de Natal com botão "Conheça a coleção" (banner-colecao.webp e
botao-colecao.webp). O botão leva às peças.

**V55** — 20/12/2026
Marrom escuro do site (cabeçalho, menu, botões, rodapé) padronizado em #352B28.

**V54** — 19/12/2026
Banner de Natal (banner-natal.webp) no lugar do anterior, sem botão. O
botão de sobreposição foi removido.

**V53** — 18/12/2026
Fotos otimizadas (WebP, até 1200 px). O site agora verifica se a foto existe
sem baixá-la e carrega as fotos dos cartões só quando aparecem na tela.

**V52** — 17/12/2026
Zoom da foto do produto agora é maior que a foto da página (formato 4:5,
ocupa a altura da tela) e as setas ficam dentro da foto.

**V51** — 16/12/2026
No celular o banner aparece inteiro (com as bolas de discoteca), sem cortes.

**V50** — 16/12/2026
Banner clicável e "Conheça a nova coleção" como botão de verdade (arquivo
botao-nova-colecao.webp), com a mesma aparência e efeito ao passar o mouse.

**V49** — 16/12/2026
Banner da nova coleção (banner-nova-colecao.webp) no lugar da mensagem da
marca. Clicar nele leva aos produtos. "Quem somos" abre uma página própria.

**V48** — 16/12/2026
Trocas e devoluções: foto e vídeo do produto adicionados à lista de dados.

**V47** — 16/12/2026
Página Trocas e devoluções preenchida. Categoria Anel removida do menu,
rodapé, filtros e textos.

**V46** — 15/12/2026
Ao finalizar o pedido, o total muda na hora conforme a forma de pagamento:
Pix com 5% de desconto, demais formas com o preço normal. A mensagem do
WhatsApp usa o mesmo valor.

**V45** — 15/12/2026
Política de privacidade sem CPF, Correios e armazenamento local. FAQ de
prazo de entrega sem Correios.

**V44** — 15/12/2026
Página Política de privacidade preenchida (7 seções, LGPD).

**V43** — 15/12/2026
Página Guia de medidas mostra a imagem guia-de-medidas.svg em tamanho
grande (quase a tela toda no celular).

**V42** — 15/12/2026
Página Perguntas frequentes (rodapé) com 16 perguntas numeradas e, abaixo de
cada produto, as mesmas perguntas em balões que abrem ao clicar.

**V41** — 14/12/2026
Descrição reorganizada em blocos: texto sobre a peça, detalhes em lista e
Qualidade & Acabamento, com largura de leitura de 720px.

**V40** — 14/12/2026
Cores mais fortes, menu e rodapé em marrom escuro, descrição ao lado da
foto com destaques em negrito e lista de informações da compra.

**V39** — 14/12/2026
Textos, preços e botões maiores; menu de categorias no computador; cartões
com parcela e botão Comprar; recomendações na página do produto.

**V38** — 14/12/2026
Removido o quadrado com o nome do banho na página do produto. Preço da
página inicial em marrom escuro. Texto sobre o banho (ouro ou prata) após a
descrição.

**V37** — 13/12/2026
Os preços do produtos.csv podem ser escritos com vírgula (69,99), ponto
(69.99) ou com R$. A planilha passou a usar vírgula.

**V36** — 13/12/2026
A página do produto mostra o preço normal, o preço no Pix (5% de desconto)
e a parcela em 3x no crédito. O produtos.csv ganhou as colunas preco_pix e
parcela_3x (se vazias, o site calcula).

**V35** — 13/12/2026
A página do produto agora mostra o código (ex.: BR-01). Na mensagem do
pedido pelo WhatsApp, o código aparece entre parênteses no lugar do banho.

**V34** — 13/12/2026
Nova logo da Avina no cabeçalho, recortada, com fundo transparente e na
cor marrom da paleta (#352B28). O favicon e o ícone de tela inicial não
foram alterados.

**V33** — 13/12/2026
Removida a seção escura "Fale com a Avina" (os contatos ficam no rodapé;
o botão "Contatos" do menu e "Fale conosco" rolam até o rodapé). Ícone do
Instagram maior. Novo balão flutuante verde de WhatsApp no canto inferior
direito (abre conversa com mensagem pronta). Meios de pagamento agora
mostram as bandeiras (Visa, Mastercard, Elo, Amex, Hipercard) e o Pix.

**V32** — 13/12/2026
Novo rodapé no fim do site: Departamentos (categorias do menu), Navegação
(Quem somos, Trocas e devoluções, Perguntas frequentes, Política de
privacidade, Fale conosco, Guia de medidas), Contatos (WhatsApp e e-mail),
Instagram e linhas de meios de pagamento e de envio. Criadas as páginas
informativas em #/info/NOME; os textos ficam em INFO_PAGES, no código
(ainda vazios: mostram "Conteúdo em breve.").

**V31** — 13/12/2026
Dentro de cada categoria (Brinco, Colar, Pulseira, Anel) aparecem os
botões "Ordenar" e "Filtrar", que abrem gavetas laterais. Ordenar: padrão,
preço (menor/maior), A-Z, Z-A, mais novo/mais antigo (pela ordem do
produtos.csv). Filtrar: banho e preço (de/até). Os filtros zeram ao trocar
de categoria.

**V30** — 13/12/2026
Na página do produto, o rótulo "Acabamento" virou "Banho". Corrigido o
problema dos acentos (ex.: "ZircÃ´nias"): o site agora lê o produtos.csv
tanto em UTF-8 quanto em ANSI/Windows-1252 (salvo pelo Excel). A coluna
do CSV pode se chamar "banho" ou "acabamentos".

**V29** — 13/12/2026
Cada produto passa a ter sua própria página (estilo loja virtual): ao
clicar no cartão abre a tela com fotos (miniaturas + foto grande com
zoom), preço, acabamento, quantidade, Comprar, Adicionar ao Carrinho e
descrição. O endereço muda para #/produto/TAG (o botão Voltar do
navegador funciona e dá para compartilhar o link). Removido o campo de
tamanho/medida em todo o site (página, carrinho, pedido e WhatsApp). O
produtos.csv troca a coluna "tamanhos" por "descricao".

**V28** — 13/12/2026
Novo mapa de categorias por prefixo da tag: BR=Brinco, CL=Colar,
PL=Pulseira, AN=Anel. Choker e Conjuntos saíram do menu lateral por
enquanto. Catálogo de exemplo atualizado para os novos prefixos.

**V27** — 13/12/2026
Nova paleta de cores aplicada em todo o site: marrom escuro #352B28
(antes #523F31) e cinza-bege #D2CDC3 (antes #C6BDAE). Marrom médio
#856F56 e areia #B79F7B continuam iguais. Atualizados também o hover do
botão principal, as linhas divisórias, a cor do navegador no celular
(theme-color / manifest) e as fotos provisórias.

**V26** — 20/09/2026
"Sobre nós" (menu lateral) agora rola até a mensagem da marca no topo.
Criada a seção "Fale com a Avina" no final do site, em fundo marrom, com
três botões no estilo do site: WhatsApp (abre conversa com mensagem
pronta), Instagram (@usoavina) e E-mail (usoavina@gmail.com). O botão
"Contatos" do menu lateral rola até essa seção.

**V25** — 20/09/2026
Removido o título "Geral" que aparecia acima dos produtos. O nome da
categoria continua aparecendo apenas quando uma categoria específica é
escolhida no menu (Brinco, Colar, etc.).

**V24** — 20/09/2026
Nova seção de destaque no topo do site, logo abaixo do cabeçalho, com a
mensagem da marca ("Por que esperar por um grande evento se o seu hoje já
é especial?..."). Fundo em tom areia, ornamentos finos em dourado
(linha + losango), título maior e a frase final em destaque, seguindo a
paleta e a tipografia do site.

**V23** — 20/09/2026
Novo topo: ícone de três riscos horizontais (à esquerda) abre um menu
lateral com as categorias de produtos (Geral, Brinco, Colar, etc.) e, no
final, os botões "Sobre nós" e "Contatos" (ainda sem ação). A faixa de
filtros marrom foi substituída por uma faixa marrom bem mais fina, colada
ao topo. Corrigido também um detalhe no celular: o carrinho lateral
escondido deixava uma faixa/sombra visível na borda direita da tela.

**V22** — 20/09/2026
Fonte de todo o site (letras e números, incluindo preços) trocada para
Montserrat, para ficar igual ao estilo do site de referência. Removidas a
Cormorant Garamond e a Georgia; tamanhos de texto reduzidos para
compensar a fonte maior; itálico removido. A fonte fica na variável CSS
`--font` (no `:root`), facilitando trocar no futuro.

**V21** — Corrigido de vez o desalinhamento dos números: a fonte
Cormorant Garamond não suporta os recursos de OpenType usados
anteriormente (lining/tabular nums), então aquele ajuste não tinha efeito
visual. Agora todos os preços do site (cards do catálogo, zoom de fotos,
modal de compra, resumo do checkout e carrinho lateral) usam uma fonte
serifada com algarismos padronizados (Georgia), garantindo alinhamento
consistente em qualquer lugar que apareça um valor em R$.

**V20** — Corrigido bug no campo "Celular para contato": ao digitar, o
cursor não era reposicionado após a formatação automática, fazendo alguns
celulares selecionarem parte do número digitado — se a pessoa continuasse
digitando, essa parte selecionada era sobrescrita, corrompendo o número
final enviado no pedido. Agora o cursor é mantido na posição correta a
cada tecla digitada.

**V19** — Ajustes de tipografia em todo o site: peso da fonte aumentado
(Cormorant Garamond ficava fina/apagada) para todo o texto, inputs, selects
e botões; algarismos padronizados para "lining nums" tabulares em todo o
site, corrigindo o desalinhamento visual dos números causado pelos
algarismos old-style da fonte; texto de apoio "Confirme seus dados..." da
tela de checkout escurecido para melhor destaque.

**V18** — Ajustes na tela de "Finalizar pedido" e na mensagem do WhatsApp:
mensagem agora começa direto na saudação (sem linha de título); marcador
"▪" (que ainda dava erro em alguns aparelhos) trocado por "➤"; linha em
branco adicionada antes da lista de itens; números do resumo do pedido
agora alinhados (colunas numéricas tabulares); labels dos campos do
formulário com fonte maior e mais escura; campo "Celular para contato"
agora formata automaticamente no padrão (xx) xxxxx-xxxx enquanto o
cliente digita.

**V17** — Mensagem do WhatsApp padronizada: emojis (📦🛍️💰💳🚚📍📱) trocados
por símbolos simples e universalmente compatíveis (▪ para títulos de seção,
- para itens da lista, ➤ para campos de dados), corrigindo o erro de
codificação (losango com interrogação) que aparecia em alguns aparelhos ao
abrir o link do WhatsApp.

**V16** — 08/09/2026 02:29
Adicionado cabeçalho de controle de versão no topo do `index.html`
(título, data/hora, descrição da última mudança e número da versão) e
criado este changelog centralizado.

**V15** — Favicon + ícone de tela inicial (iPhone/Android) + `manifest.json`.

**V14** — Textos da tela de "Finalizar pedido" aumentados (rótulos, campos,
resumo do pedido e total).

**V13** — Mensagem do WhatsApp com formato final mesclado (saudação com
emoji, nome do produto em negrito, abreviação "Tam:", endereço só quando
aplicável).

**V12** — Mensagem do WhatsApp reorganizada: negrito nos rótulos, ícones
por seção, separador de milhar no preço, título de identificação.

**V11** — Fluxo de checkout completo: tela de dados finais do cliente
(nome, pagamento, entrega, celular, endereço) e envio automático do
pedido formatado para o WhatsApp da loja.

**V10** — Sistema de produtos por tag + CSV: catálogo passa a ser
controlado pelo arquivo `produtos.csv` e pela pasta `fotos/`, com
descoberta automática de imagens por tag. Criados `produtos.csv` de
exemplo e o guia `COMO-ATUALIZAR-PRODUTOS.md`. Arquivo principal
renomeado para `index.html`.

**V9** — Preço aumentado em todas as telas do site (cartão, zoom, modal
de compra).

**V8** — Preço e botões "Comprar" / "Adicionar ao Carrinho" aumentados.

**V7** — Cada produto passa a ficar dentro de um cartão delimitado
(fundo, borda e leve sombra ao passar o mouse).

**V6** — Faixa de filtros refinada: mais fina, texto maior, marcação
discreta (fundo suave) no item ativo em vez de sublinhado.

**V5** — Fonte Cormorant Garamond aplicada em todo o site (antes só nos
nomes dos produtos).

**V4** — Faixa de filtros com destaque: fundo escuro sólido, texto maior
e com mais contraste.

**V3** — Logo da Avina incorporada diretamente no código
