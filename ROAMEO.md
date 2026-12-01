# Roameo

Planejador gratuito de viagens em grupo.

## Pesquisa de destinos
- Nominatim (OpenStreetMap) localiza o destino informado.
- Overpass API (OpenStreetMap) pesquisa atrações, museus, pontos históricos, parques, restaurantes e cafés num raio de 12 km.
- Resultados podem conter endereço, site e horário quando esses dados existem no mapa.
- Cada atração oferece pesquisa direta no Tripadvisor e acesso ao objeto no OpenStreetMap.
- Preferências de estilo priorizam categorias compatíveis quando há dados categorizados.
- Cache local de seis horas reduz consultas repetidas; viagem, resultados, votos e roteiro ficam no navegador.
- O roteiro distribui os locais selecionados por dia, prioriza proximidade em linha reta e apresenta mapas OSM e links de rota a pé no Google Maps.
- Não exige chave de API, IA paga, backend pago ou assinatura.

## Tripadvisor
O Roameo oferece links de pesquisa para o Tripadvisor. Não faz scraping, não copia avaliações nem declara notas/horários como dados do Tripadvisor. Consulte a plataforma para avaliações, disponibilidade e informações atualizadas.

## Fontes, políticas e atribuição
Dados geográficos © OpenStreetMap contributors, licenciados sob ODbL: https://www.openstreetmap.org/copyright
Política do Nominatim: https://operations.osmfoundation.org/policies/nominatim/
Overpass API: https://wiki.openstreetmap.org/wiki/Overpass_API
Tripadvisor: https://www.tripadvisor.com/
Google Maps URLs: https://developers.google.com/maps/documentation/urls/get-started

## Limitações atuais
- A cobertura depende do mapeamento voluntário do OpenStreetMap e da disponibilidade dos serviços públicos.
- O Nominatim público é para uso moderado, com pesquisas iniciadas pelo usuário, cache e limite absoluto de uma solicitação por segundo para o aplicativo inteiro. Esta versão é um MVP de baixo volume; não deve ser divulgada para tráfego intenso sem migrar para uma instância/serviço adequado e controlar a taxa global. A política pode mudar: https://operations.osmfoundation.org/policies/nominatim/
- Os votos ficam apenas no navegador atual. Ainda não há contas, sala compartilhada, sincronização em tempo real ou votos multiusuário.
- As distâncias usadas para agrupar paradas são aproximações em linha reta, não tempos de caminhada ou rotas calculadas.
- Não há reserva, preços, avaliações nem disponibilidade em tempo real. Confirme os dados nas fontes originais.

## Executar
Abra o repositório com um servidor estático, por exemplo: `python -m http.server 8000`.
