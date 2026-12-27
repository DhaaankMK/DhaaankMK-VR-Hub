# Nyvora Website

Site da Nyvora. Feito por DhaaankMK.

## Identidade
- Tudo em roxo: fundo `#090014`, neon `#C855FF`, lilás `#E4CCFF`.
- O Nyvi (pinguim) é o emblema da marca: `Assets/nyvora.png`.
- A arte do Nyvi foi gerada por IA: não usar na página do Modrinth.

## Arquivos
- `index.html`: página.
- `mods.json`: app e mods (versões e links). Edite aqui, sem mexer no código.
- `Assets/`: imagens e arquivos para baixar.

## App
O botão baixa `Nyvora.apk` da Release com a tag `Mobile`:
https://github.com/DhaaankMK/Nyvora-Website/releases/download/Mobile/Nyvora.apk
O nome do arquivo e a tag precisam ser exatamente esses.

## Faixa "Em Manutenção!"
No `mods.json`, troque `"manutencao": false` por `true` (e volte para `false` ao terminar).

## Testar no PC
`python -m http.server` na raiz e abra http://localhost:8000
