# Fitobentos das Ilhas Costeiras de Santa Catarina

Portal estatico para consulta, visualizacao e apresentacao dos dados do projeto de fitobentos das ilhas costeiras de Santa Catarina.

## Pagina principal

- `index.html` - portal de entrada com dashboards, mapas e artigo de referencia.

## Visualizacoes

- `products/article/dashboard_artigo_benticos_sc.html` - dashboard do artigo bentico.
- `dashboard_fitobentos_ilhas.html` - dashboard integrado do dataset de fitobentos.
- `products/maps/mapa_google_fitobentos.html` - mapa simples das amostras.
- `products/maps/mapa_google_fitobentos_clone_fiel_camadas.html` - mapa avancado com camadas.
- `products/maps/mapa_fitobentos_ilhas_clone_fiel.html` - mapa clone fiel das ilhas.

## Artigo

- `assets/articles/biodiversidade_estrutura_espacial_conectividade_comunidades_benticas_ilhas_costeiras_sc.pdf`

## Dados

Arquivos principais em `data/`:

- `fitobentos_integrado.csv`
- `fitobentos_grupos_morfofuncionais.csv`
- `fitobentos_ambiental_espacial.csv`

## Publicacao no GitHub Pages

Este projeto esta pronto para publicacao como site estatico.

1. Criar um novo repositorio no GitHub.
2. Enviar todos os arquivos deste diretorio para a branch `main`.
3. No GitHub, abrir `Settings > Pages`.
4. Em `Build and deployment`, selecionar `Deploy from a branch`.
5. Selecionar branch `main` e pasta `/ (root)`.
6. Salvar e aguardar a URL publica do GitHub Pages.

O arquivo `.nojekyll` ja esta incluido para evitar processamento automatico pelo Jekyll.
