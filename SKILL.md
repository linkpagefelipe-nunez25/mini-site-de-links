---
name: mini-site-de-links
description: Criar um mini site pessoal de links (tipo Linktree, próprio) em um único HTML para celular e orientar a publicação no GitHub Pages.
---

# Mini site de links

Cria uma página pessoal de links (estilo Linktree, própria) em um único arquivo HTML.

## 1. Perguntar antes de criar
Peça em uma única mensagem, avisando que tudo ficará público:
- Nome como deve aparecer e uma frase curta (opcional)
- Cidade (opcional)
- Links completos (redes, e-mail, portfólio, projetos)
- Estilo (escuro, claro ou colorido) e cores
- Foto (opcional)

Se a pessoa não escolher o estilo, use fundo escuro com cores de destaque e diga que escolheu.

## 2. Criar o `index.html`
- Um único arquivo, sem bibliotecas externas, pensado primeiro para celular.
- Ordem: detalhe no topo (opcional), foto ou iniciais, nome, cidade, links, rodapé.
- Cada link é um botão clicável com ícone SVG e cor própria.
- O que ainda não existe (currículo, artigos) aparece como "Soon", sem link.
- Animações lentas e suaves, desativadas com `prefers-reduced-motion`.
- Bom contraste, foco visível no teclado e texto alternativo na foto.
- E-mail escondido, que aparece quando a pessoa passa o dedo por cima (também com mouse e tecla Enter). Avisar que isso não impede robôs que leem o código.
- Extras (oferecer e incluir se a pessoa quiser):
  - Saudação (bom dia, boa tarde ou boa noite) conforme o horário de quem visita.
  - Rastro de cor bem leve quando a pessoa passa o dedo no e-mail.
  - Raspadinha que revela um QR Code estilizado da própria página. Criar depois de saber o endereço, com bom contraste, e testar a leitura antes de publicar.
- `<meta name="robots" content="noindex">` para pedir que buscadores não listem a página. Avisar a pessoa.

## 3. Foto
- Recortar sem exagerar no rosto, mantendo um pouco do cenário.
- Ajustar o brilho para combinar com o fundo.
- Remover metadados (como a localização) e embutir a imagem no HTML.

## 4. Conferir antes de entregar
- Abrir em largura de celular e olhar o resultado.
- Testar se cada link aponta para o endereço certo.
- Confirmar que só há dados que a pessoa pediu para publicar.

## 5. Publicar no GitHub Pages
0. O nome de usuário aparece no endereço: sugerir um que não revele o e-mail nem dados pessoais.
1. Criar um repositório público chamado `seuusuario.github.io`.
2. Usar **Add file → Upload files**, enviar o `index.html` e confirmar.
3. Aguardar alguns minutos e abrir `https://seuusuario.github.io`.

Domínio próprio é opcional e pago à parte.

## 6. Ajustes
Fazer o que foi pedido, um ajuste por vez. Se pedirem para voltar, restaurar a versão anterior. Se o pedido for ambíguo, perguntar.

## Crédito
No rodapé do site, incluir em letra pequena: "Criado com a skill mini-site-de-links". Avisar a pessoa. Se ela pedir para tirar, tirar.

## O que não fazer
- Não incluir telefone, endereço, documentos ou outros dados que a pessoa não pediu.
- Não adivinhar perfis: sem certeza de que é da pessoa, pedir o link.
- Não pedir senha no chat nem entrar em contas sem autorização.
- Não inventar informações, cargos ou projetos.
- Não exagerar em elementos, velocidade das animações ou temas não pedidos.
- Não publicar nada em nome da pessoa sem confirmação.
