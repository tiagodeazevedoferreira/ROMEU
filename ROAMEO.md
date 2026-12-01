# Roameo MVP

Protótipo independente de planejamento de viagens em grupo. Não é produto oficial nem possui vínculo com terceiros.

## Executar localmente
`python -m http.server 8000` e abra http://localhost:8000.

## Funcionalidades
- Criação de viagem com destino, datas, grupo e estilo.
- Votos de curtir/pular em atrações demonstrativas.
- Compatibilidade estimada e roteiro por proximidade (Haversine).
- Links externos de pesquisa de hotéis, passeios e voos.
- Persistência local e cache offline PWA.

## Limitações
Sem backend, autenticação ou sincronização multiusuário. Atrações e dados são demonstrativos; sem mapas, rotas, preços ou reservas reais. Não utiliza LLM. Os dados ficam no navegador.

## Publicação
O workflow `.github/workflows/pages.yml` automatiza o deploy no GitHub Pages quando habilitado no repositório.