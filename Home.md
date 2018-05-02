# CraftFolioGotchi Wiki

***

## Entregas obrigatórias concluídas
- Fundo da página
- Chão
- Caixa de texto (Console)
- Galeria de imagens (Outdoor)

## Funcionalidades Extras
- Páginas responsivas
- Favicon
- Framework CSS: Bootstrap
- Pré-processador CSS: Sass
- Framework Javascript: Angular
- Dividir código em múltiplos arquivos + recursos ES6 (Webpack + babel)
- Configuração de Widgets na própria página
- Novos tipos de Widgets
  - Plaquinha fincada no chão
  - Selecionar Avatar (Sugestão do grupo)
- Sobre o personagem
  - Salto
  - Máquina de estados (mudança de estado via console ou comando de voz)
    - Estados: dormindo, com fome, doente
    - Ações: dormir, acordar, fome, comer, adoecer, mediar, etc...
  - Iteração do personagem com o cenário
    - Imaginamos o mundo em um plano 3D. Nesse sentido existem 3 níveis: Plaquinha, Avatar, Outdoor. A sobreposicão dos componentes deve seguir essa hierarquia.
- Extras gerais
  - Speech Recognition API

## Débito técnico

- Extrair novos módulos do arquivo `src/modules/home/home.controller.js`. Esse arquivo ainda está bastante extenso.
- Extrair a diretiva Carousel do módulo home, juntamente com toda a sua lógica.
- Automatizar deploy com CircleCI
- Testes unitários
- Testes end-to-end

## Roadmap
- Widgets de áudio e vídeo utilizando o Outdoor.
- Widgets de condição do tempo

## Highlights
- Docker
- ESLint
- Cloud (GCP + Kubernetes)
- Bastante ES6