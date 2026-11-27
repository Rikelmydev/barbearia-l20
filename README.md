# Barbearia L20 — Site

Site estático com a tabela de serviços e valores da Barbearia L20, com links para agendamento online e Instagram.

- **Agendamento:** https://chat.inbarberapp.com/Barbearial20
- **Instagram:** https://www.instagram.com/barbearia__l20/

## Estrutura

```
index.html          # página única (HTML + CSS + JS inline)
assets/
  logo.png          # logo otimizado para web
  logo-original.png # logo em alta, fundo transparente
  cardapio.png      # cardápio em imagem (2160×3240)
```

## Editar serviços

Os serviços ficam no objeto `servicos` no final do `index.html`, no formato `[nome, preço, minutos]`.

## Deploy

Sem build. Na Vercel: importe o repositório, framework **Other**, sem comando de build e com output directory `./`.
