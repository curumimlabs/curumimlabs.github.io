# Curumim Labs — site institucional

Site estático para GitHub Pages: HTML, CSS, fontes locais e assets da marca. Não requer npm, framework, servidor, analytics ou build.

## Revisão antes de publicar

- Confirmar canal público de suporte (e-mail ou outro meio que realmente esteja acessível).
- Substituir “Canal público de suporte pendente de confirmação.” na política e o comentário CONTACT_FOOTER nos HTML por um canal confirmado.
- Remover a indicação de rascunho em `irrelevantblock/privacy.html` e inserir a data de atualização após aprovar o teor. O texto foi elaborado a partir de docs/PRIVACY.md e das fontes atuais da versão 1.2.4; é uma proposta, não uma revisão jurídica.
- Validar a URL e inserir o link oficial da loja quando houver.
- Manter o código da extensão no repositório privado; este repositório contém apenas materiais públicos.

## Publicação

Criar um repositório público na organização: `curumimlabs.github.io`.
Copiar TODO o conteúdo desta pasta para o branch `main` do repositório.
Em Settings > Pages, selecionar Deploy from a branch > main > /(root).
O arquivo .nojekyll desativa o processamento de Jekyll.
URLs previstas:
- https://curumimlabs.github.io/
- https://curumimlabs.github.io/irrelevantblock/
- https://curumimlabs.github.io/irrelevantblock/privacy.html

## Prévia local
Execute `python -m http.server 8080` nesta pasta e acesse http://localhost:8080/.
