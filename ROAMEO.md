# Roameo

Planejador gratuito de viagens em grupo.

## Pesquisa de destinos
- O campo de destino começa vazio: informe cidade e país (por exemplo, `São Paulo, Brasil`, `Roma, Itália` ou `Tóquio, Japão`).
- Nominatim (OpenStreetMap) localiza o destino.
- Overpass API (OpenStreetMap) pesquisa atrações, museus, pontos históricos, parques, restaurantes e cafés num raio de 12 km.
- Os resultados são carregados para o destino digitado; a lista de Lisboa não é mais usada como catálogo inicial.
- Cada atração oferece pesquisa direta no Tripadvisor e acesso ao objeto no OpenStreetMap.
- Cache local de seis horas reduz consultas repetidas; resultados, votos e roteiro ficam no navegador.
- O Service Worker foi atualizado para invalidar o cache antigo do aplicativo.

## Tripadvisor
O Roameo oferece links de pesquisa para o Tripadvisor. Não faz scraping nem importa avaliações. Consulte a plataforma para notas, comentários e disponibilidade.

## Fontes e atribuição
Dados geográficos © OpenStreetMap contributors, ODbL: https://www.openstreetmap.org/copyright
Nominatim usage policy: https://operations.osmfoundation.org/policies/nominatim/
Overpass API: https://wiki.openstreetmap.org/wiki/Overpass_API
Tripadvisor: https://www.tripadvisor.com/

## Limitações
A cobertura depende do mapeamento voluntário do OpenStreetMap e da disponibilidade dos serviços públicos. A busca é de baixo volume e não fornece reservas, preços ou avaliações em tempo real. Votos permanecem locais ao navegador, sem sincronização entre viajantes. O agrupamento do roteiro usa proximidade em linha reta.

## Executar
Sirva os arquivos em um servidor estático, por exemplo: `python -m http.server 8000`.
