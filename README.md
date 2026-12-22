# O Mistério da Mansão — multiplayer

## GitHub e Render
1. Extraia o ZIP. Crie um repositório no GitHub e envie os arquivos da pasta (package.json, server.js, render.yaml, public e README.md) para a raiz.
2. No Render, crie um Web Service, conecte o repositório e selecione Node. Build command: `npm install`. Start command: `npm start`. Alternativamente use Blueprint com render.yaml.
3. Abra o endereço HTTPS fornecido pelo Render. Crie uma sala e compartilhe o código. São necessários 5 a 15 jogadores.

## Teste local
Node.js 20+: `npm install` e `npm start`. Abra http://localhost:3000 em cinco abas.

## Limitações
Protótipo: estado em memória, sem reconexão, sem banco de dados, sem moderação de chat. O painel mostra participantes, não é um moderador independente. Validação de conclusão de minigames no cliente; servidor valida sala e papel. Não testado em hospedagem real. Use nomes fictícios e supervisão em sala de aula. Reiniciar o servidor encerra as partidas.
