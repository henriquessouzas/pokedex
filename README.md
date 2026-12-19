# Pokédex

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

Pokédex em React com os 151 Pokémon da primeira geração e 12 treinadores com suas equipes.

![Tela da Pokédex com busca, filtros por tipo e cards](docs/pokedex.png)

| Detalhes do Charizard | Aba de treinadores |
|---|---|
| ![Detalhes do Charizard](docs/telas/detalhes.png) | ![Aba de treinadores](docs/telas/treinadores.png) |

## Funcionalidades

- Busca por nome ou número
- Filtro por tipo, combinável com a busca
- Modal de detalhes com arte oficial, tipos e atributos base (fecha com `Esc` ou clique fora)
- Aba de treinadores: clicar em um Pokémon da equipe abre os detalhes dele
- Layout responsivo

## Como rodar

Requer Node.js 20 ou superior.

```bash
git clone https://github.com/henriquessouzas/pokedex.git
cd pokedex
npm install
npm run dev
```

Abra http://localhost:5173. Para gerar a versão de produção, use `npm run build`.

## Estrutura

```
src/
├── App.jsx        Estado da tela: aba, busca, filtro e modal
├── components/    Header, busca, filtros, listas, cards e detalhes
├── css/           Um arquivo de estilo por componente
└── data/          JSON da Pokédex, funções de leitura e cores dos tipos
```

Os dados ficam em um JSON local. Só as imagens vêm da internet, do repositório [PokeAPI/sprites](https://github.com/PokeAPI/sprites).

## Licença

[MIT](LICENSE). Pokémon é marca da Nintendo, Game Freak e Creatures; este é um projeto de estudo sem fins comerciais.
