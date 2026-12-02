# PSD_Therapies

Repositório público de recursos comuns e packs de experiências demonstrativas do projeto **PSD Serious Game** em Godot 4.

A aplicação consulta `terapias/catalogo.json` e permite descarregar individualmente os ficheiros de cada terapia para a pasta local do utilizador.

## Recursos comuns

A pasta `common/office/` está reservada ao modelo `office.glb`, partilhado por todas as terapias. O jogo deverá descarregar o modelo apenas quando não existir na instalação local (`user://environments/office/office.glb`). Esta pasta é independente do catálogo de terapias.

## Packs disponíveis

- **Tripanofobia** — protótipo inicial com manifesto e prompt de demonstração. O identificador interno `tricofobia_seringas` é mantido por compatibilidade com instalações existentes.
- **Aracnofobia** — exemplo incompleto.
- **Claustrofobia** — exemplo incompleto.

Os packs ainda não constituem tratamentos clínicos funcionais ou validados. A cena 3D e a IA terapêutica ainda não estão implementadas.

## Adicionar conteúdo a um pack

Colocar os recursos na pasta `terapias/<id>/` e manter o respetivo `manifest.json` atualizado. O catálogo principal em `terapias/catalogo.json` identifica os packs apresentados pela aplicação.

Não incluir dados pessoais, credenciais ou informação confidencial neste repositório público.
