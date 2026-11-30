# Imovva — Protótipo navegável de aplicativo imobiliário

Protótipo interativo de alta fidelidade de um aplicativo para o mercado
imobiliário, construído para validação de conceito com corretores e
imobiliárias antes do investimento em desenvolvimento.

**[Abrir o protótipo](https://SEU-USUARIO.github.io/prototipo-app-imobiliario/)**

> Estudo de caso de design de produto. Imóveis, corretores e dados são
> fictícios. Sem backend, sem banco de dados, sem integrações reais.

---

<p align="center">
  <img src="images/04-home.png" width="42%" alt="Home do aplicativo Imovva">
</p>

## Sobre o projeto

Ideias de aplicativo costumam morrer em dois momentos: na conversa em que
ninguém entende o que está sendo proposto, ou no desenvolvimento caro de algo
que o mercado não queria. Este protótipo existe para resolver o primeiro antes
que o segundo aconteça.

O objetivo era criar uma experiência que pudesse ser colocada na mão de um
corretor, num celular, e parecesse um aplicativo real. Não uma sequência de
imagens bonitas, mas algo em que a pessoa pudesse tocar, filtrar, favoritar,
agendar e conversar, e a partir da reação dela extrair evidência sobre o
conceito.

## Telas

São 12 telas em três fluxos, cobrindo a jornada completa do usuário.

### Acesso e onboarding

<p align="center">
  <img src="images/01-login.png" width="45%" alt="Tela de login e cadastro">
  <img src="images/02-selecao-perfil.png" width="45%" alt="Seleção de perfil">
</p>

1. Login e cadastro em tela única
2. Seleção de perfil (comprador, corretor ou imobiliária)

<p align="center">
  <img src="images/03-preferencias-busca.png" width="45%" alt="Preferências de busca">
</p>

3. Preferências de busca: tipo, faixa de preço, região, quartos e vagas

### Busca e descoberta

<p align="center">
  <img src="images/05-resultados-lista.png" width="45%" alt="Resultados em lista">
  <img src="images/06-filtros.png" width="45%" alt="Filtros avançados">
</p>

4. Home com busca, categorias e destaques
5. Resultados em lista, com carregamento por esqueletos
6. Filtros avançados com faixa de preço, quartos, vagas e comodidades

<p align="center">
  <img src="images/07-mapa.png" width="45%" alt="Visualização em mapa">
  <img src="images/08-favoritos-comparacao.png" width="45%" alt="Favoritos e comparação">
</p>

7. Visualização em mapa com pinos de preço
8. Favoritos com comparação lado a lado

### Detalhe e contato

<p align="center">
  <img src="images/09-detalhe-imovel.png" width="45%" alt="Detalhe do imóvel">
  <img src="images/10-galeria.png" width="45%" alt="Galeria de fotos">
</p>

9. Detalhe do imóvel com galeria, atributos e card do corretor
10. Galeria de fotos em tela cheia

<p align="center">
  <img src="images/11-agendamento.png" width="45%" alt="Agendamento de visita">
  <img src="images/12-chat-corretor.png" width="45%" alt="Conversa com o corretor">
</p>

11. Agendamento de visita com calendário e horários
12. Confirmação com chat do corretor

Além das 12 telas, cada fluxo inclui estados de erro, carregamento e lista
vazia.

## Navegação

Para conduzir uma demonstração existe um menu lateral retrátil que lista as 12
telas agrupadas por fluxo. Ele permite pular direto para qualquer ponto e marca
as telas já visitadas, o que evita repetir ou pular etapa na frente do cliente.

<p align="center">
  <img src="images/menu-lateral.png" width="70%" alt="Índice de telas do protótipo">
</p>

Dentro do app, a navegação acontece pelos próprios elementos: barra inferior com
quatro abas, botão de voltar no topo das telas internas e transições suaves.
No desktop, as setas do teclado também navegam entre telas.

## Estados e comparação

<p align="center">
  <img src="images/comparacao-ativa.png" width="45%" alt="Comparação entre dois imóveis">
  <img src="images/estado-vazio.png" width="45%" alt="Estado vazio de favoritos">
</p>

## Decisões de projeto

**O escopo foi fechado em 12 telas, não em 30.** Validação com corretor precisa
de foco. Protótipo longo vira demonstração de funcionalidade e a pessoa se perde
antes de chegar no que importa. Doze telas cobrem a jornada inteira, da busca ao
contato, que é exatamente a hipótese a ser testada.

**Estados vazios, de erro e de carregamento entraram no escopo.** São eles que
fazem a experiência parecer um produto real. Uma tela que nunca falha e nunca
está vazia denuncia o protótipo no primeiro toque.

**A comparação lado a lado ficou em Favoritos.** É a tela que responde à
pergunta que todo comprador faz em voz alta: qual dos dois vale mais a pena.
Para o corretor, é o momento em que o app deixa de ser catálogo e passa a ser
ferramenta de decisão.

**As fotos são blocos com gradiente, não imagens.** Imagem que não carrega na
apresentação é pior do que ausência de imagem. Os blocos também deixam claro que
o conteúdo é fictício, sem comprometer a avaliação do layout.

**Interação real, não telas estáticas.** Filtros respondem, sliders funcionam,
favoritos alternam, galeria troca de foto, chat aceita digitação. O ponto do
protótipo é medir reação, e reação só existe quando há resposta ao toque.

**Layout construído para não quebrar.** Cada tela usa coluna flex com
`min-height: 0` no contêiner rolável, e rodapés de ação no fluxo normal, sem
posicionamento absoluto. Isso garante que nenhum botão cubra conteúdo em
qualquer altura de tela.

## Como rodar

O projeto é um único arquivo HTML, sem dependências, sem build e sem chamadas de
rede.

```bash
git clone https://github.com/SEU-USUARIO/prototipo-app-imobiliario.git
cd prototipo-app-imobiliario
open index.html
