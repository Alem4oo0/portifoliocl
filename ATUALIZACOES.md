# Correções de imagens — versão CLT

- Caminhos relativos normalizados com `./` para publicação em repositório de projeto no GitHub Pages.
- Imagens replicadas em `assets/` como rota alternativa.
- JavaScript tenta raiz, `assets/` e `images/` se uma imagem falhar.
- Fundos decorativos em azulejo também têm camada de fallback.
- Página `verificar-imagens.html` incluída para testar os arquivos depois do deploy.
- ZIP sem pasta externa envolvendo o site; `index.html` está diretamente na raiz do arquivo.
- Arquivos de prévia antigos e da versão de preços não foram incluídos.
