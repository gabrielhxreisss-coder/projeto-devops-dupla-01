
# Projeto DevOps: dupla-01

Site: https://gabrielhxreisss-coder.github.io/projeto-devops-dupla-01/
Status: https://gabrielhxreisss-coder.github.io/projeto-devops-dupla-01/status.html

Imagem: ghcr.io/gabrielhxreisss-coder/projeto-devops-dupla-01

## O fluxo completo

Quando fazemos um git push, o código é enviado ao GitHub.
O GitHub Actions executa os testes automatizados da aplicação.
Quando enviamos uma tag, como v1, v2 ou v3, o fluxo constrói uma imagem Docker.
A imagem é publicada no GitHub Container Registry (GHCR).
Depois, usamos docker pull e docker run para executar a versão escolhida e verificar a API com curl.

## Linha do tempo

- v1: primeira versão publicada no GHCR, funcionando na porta 5000.
- v2: a porta da aplicação foi alterada para 5001. Os testes passaram, mas a API não respondeu na porta 5000.
- v3: a alteração foi desfeita com git revert, restaurando a porta 5000 e o funcionamento da aplicação.

## O que os testes não pegaram

Os testes automatizados verificavam as respostas das rotas usando o cliente de testes do Flask, mas não conferiam se a aplicação respondia pela porta de rede esperada.

Por isso, a v2 passou nos testes mesmo utilizando a porta errada.

Para evitar esse problema, poderíamos adicionar um teste que inicia o container Docker e faz uma requisição HTTP para a porta 5000 antes da publicação da imagem.

## Quem fez o quê

**Aluno A — Gabriel Henrique Xavier dos Reis**

Fiquei responsável pela página de status da aplicação, atualizando o workflow pages.yml para executar os testes antes de publicar o site. Também conferi a visibilidade e as permissões da imagem no GHCR. Executei as versões da API, identifiquei a falha da v2 e fiz o rollback operacional para a v1. Depois, utilizei git revert para desfazer a alteração da porta e publiquei a v3, confirmando que a aplicação voltou a funcionar.

**Aluna B — Ariely Eduarda Albieri da Silva**

Responsável por atualizar o Dockerfile, adicionando as instruções ARG e ENV para identificar a versão da aplicação, e criar o workflow publicar-imagem.yml, utilizado para automatizar os testes e a publicação das imagens no GitHub Container Registry (GHCR).

Também fui responsável por publicar as versões v1 e v2. Durante a publicação da v1, ocorreu um problema de permissão no GHCR, que foi resolvido pelo aluno A ao ajustar as permissões do pacote.

Na simulação da falha, alterei a porta da aplicação no arquivo app/app.py, de 5000 para 5001. Com isso, a versão v2 foi publicada, mas apresentou falha ao tentar acessar a aplicação pela porta esperada (5000). Após identificar o problema por meio dos logs do Docker, realizei o rollback operacional, voltando a executar a imagem v1, que respondeu corretamente.
