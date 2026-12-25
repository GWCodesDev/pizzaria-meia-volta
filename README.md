# Meia Volta

Site de pizzaria para montar a pizza meio a meio. O cliente vê a pizza mudar na tela, e o pedido fica escrito do jeito que chegaria no WhatsApp da loja.

A Meia Volta é uma marca fictícia. Os preços são de exemplo e nenhum pedido é enviado.

**[Montar uma pizza](https://gwcodes.com.br/pizzaria/)**

![Pizza meio cogumelo, meio margherita, com a lista de sabores](docs/pizza.jpg)

## O que dá para fazer

- Escolher um sabor para cada metade, o tamanho e a borda.
- Ver o total na hora. Vale o preço da metade mais cara.
- Escolher entrega ou retirada e a forma de pagamento.
- Ler a mensagem do pedido, montada enquanto a pessoa preenche.

![Dados da entrega e a mensagem do pedido](docs/pedido.jpg)

## Como funciona

HTML, CSS e JavaScript, sem bibliotecas. A pizza é desenhada em um `canvas`, com uma foto para cada metade.

- `assets/pizza.js`: sabores, preços e o desenho da pizza.
- `pizzaria.js`: as escolhas, a conta e a mensagem.

## Como rodar

```bash
git clone https://github.com/GWCodesDev/pizzaria-meia-volta.git
cd pizzaria-meia-volta
python -m http.server 8000
```

Abra http://localhost:8000. Precisa de internet para carregar as fotos.

As fotos são do Unsplash, com os autores em `creditos.html`. As fontes Archivo e Instrument Serif têm a licença junto dos arquivos.

Este projeto também está dentro do meu [portfólio](https://gwcodes.com.br).

## Autor

Gabriel William · [Portfólio](https://gwcodes.com.br) · [LinkedIn](https://www.linkedin.com/in/gabriel-william7/)
