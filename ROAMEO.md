# Roameo

Planejador gratuito de viagens em grupo.

## Pesquisa de destinos
- Nominatim (OpenStreetMap) para localizar o destino.
- Overpass API (OpenStreetMap) para pesquisar atrações, museus, pontos históricos, parques, restaurantes e cafés num raio de 12 km.
- Cada atração permite abrir uma pesquisa direta no Tripadvisor e consultar o objeto correspondente no OpenStreetMap.
- Quando mapeados, endereço, site e horário são apresentados.
- Cache local de seis horas reduz chamadas repetidas.
- Resultados, votos e roteiro ficam salvos localmente no navegador.
- Não exige chave de API, IA paga, backend pago ou assinatura.

## Tripadvisor
O Roameo oferece links de pesquisa para o Tripadvisor. Não faz scraping, não copia avaliações nem declara notas/horários como dados do Tripadvisor. Consulte a plataforma para avaliações, disponibilidade e informações atualizadas.

## Fontes, políticas e atribuição
Dados geográficos © OpenStreetMap contributors, licenciados sob ODbL: https://www.openstreetmap.org/copyright
Política do Nominatim: https://operations.osmfoundation.org/policies/nominatim/
Overpass API: https://wiki.openstreetmap.org/wiki/Overpass_API
Tripadvisor: https://www.tripadvisor.com/

## Limitações
A cobertura depende dos dados voluntários do OpenStreetMap e da disponibilidade dos serviços públicos. A busca pode não retornar todos os estabelecimentos. Não há reserva, preços ou avaliações em tempo real. Os dados devem ser confirmados nas fontes originais.

## Executar
Abra o repositório com um servidor estático, por exemplo: `python -m http.server 8000`.
