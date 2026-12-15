# Cyber Quiz Battle

Jogo individual de revisão de Segurança da Informação, em português, desenvolvido com HTML, CSS e JavaScript puro.

## Configurações implementadas
- 20 segundos por questão.
- Progressão sequencial: cada rodada é liberada após a conclusão da anterior.
- Feedback imediato, com explicação após cada resposta.
- Rodada extra ao final com as questões respondidas incorretamente.
- Tema escuro, layout responsivo e uso em celular ou computador.
- 8 rodadas temáticas e banco com 48 questões; 4 questões são sorteadas em cada rodada.
- Pontuação: 100 XP por acerto, 50 XP por concluir uma rodada e 100 XP extras por rodada perfeita.
- Maior pontuação armazenada no navegador via localStorage.

## Como testar localmente
1. Extraia a pasta `cyber-quiz-battle`.
2. Abra `index.html` no navegador. Não é necessário instalar dependências ou iniciar servidor.

## Como publicar no Netlify
1. Acesse https://app.netlify.com/drop.
2. Extraia o arquivo ZIP.
3. Arraste a pasta `cyber-quiz-battle` (a pasta que contém `index.html`, `css` e `js`) para a área de publicação do Netlify.
4. Aguarde a publicação e abra o endereço gerado.

## Estrutura
```text
cyber-quiz-battle/
├── index.html
├── README.md
├── css/
│   └── style.css
└── js/
    ├── app.js
    └── questions.js
```

## Observações
- O jogo não exige cadastro, banco de dados, servidor ou bibliotecas JavaScript.
- O progresso da partida atual não é sincronizado entre dispositivos. A maior pontuação fica salva no navegador utilizado.
- A fonte Inter/Barlow Condensed é carregada do Google Fonts; se a internet estiver indisponível, fontes locais de substituição serão utilizadas.
- O banco de questões foi elaborado com base nos temas da apostila da disciplina. Não foram incluídas questões sobre modalidades White Box, Black Box ou Gray Box.
