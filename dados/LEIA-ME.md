# Dados da Poképédia de Golpes (pokeAFK) — para IA e planilha

Gerado em 2026-12-20. Site: https://mafil-glitch.github.io/pokepedia/

## Arquivos
- `pokepedia.json`: tudo junto (meta, tipos, golpes, tms, pokemon). É o melhor para outra IA ler.
- `pokemon.csv`, `golpes.csv`, `tms.csv`: as mesmas informações em tabela (separador `;`, UTF-8).

## O que é dado do jogo e o que é estimativa
- **Dado do jogo** (código do cliente público, build main-4Vr2L2Xs / roster-DWs3vSC- (pokeafk.io, 20/12/2026)): tipos e tabela de tipos, atributos base, golpes (tipo, categoria, poder, precisão, recarga, forma), regras de dano especial (`regra_dano`), quem aprende cada TM/HM e onde conseguir, golpes por nível.
- **Estimativa (modelo)**: `farm`, `pvp`, `nota_*`, `natureza`, `buff_pvp`, `contra_tipo`. Comparativas, calculadas com Nv 150, IV 31, natureza neutra, treinador Nv 269. Não são XP/h garantido.

## Campos principais
- `tipos.tabela_atacante_x_defensor[i][j]`: multiplicador do tipo atacante `lista[i]` contra o defensor `lista[j]`.
- `golpes[].forma`: melee (corpo a corpo), dash (investida, 1 alvo), projectile, homing (teleguiado), beam (raio), cone, circle (círculo em volta), area, leap, rampage (fúria). `acerta_varios` = forma de área.
- `pokemon[].farm`: melhor conjunto de 4 golpes para o líder da caça (`sem_tm` = só relembrar com Escama do Coração; `com_tm` = também TM/HM). `cacas_de_referencia` = onde foi avaliado.
- `pokemon[].pvp`: melhor conjunto contra os 44 da tier list (peso S×3, A×2, B×1); `contra_tipo` = melhor conjunto contra os da lista de um tipo.
- `pokemon[].natureza`: melhor natureza (sobe/desce: atk, def, spa, spd, spe) e o ganho sobre a neutra, por modo.
- `pokemon[].buff_pvp`: estimativa de usar um golpe de buff (Calm Mind, Swords Dance, Dragon Dance, Bulk Up) + 3 de dano.

## Mudanças do jogo já aplicadas
- Slaking: atributos 150/160/100/95/65/100 -> 110/130/100/95/65/70 (BST 670 -> 570)
- Psychic: raio largo 3x7, recarga 5 s -> circulo de raio 3 em volta do Pokemon, recarga 6 s
- Thunder: preparo 0,8 s -> 0,3 s
- Novo golpe Discharge (Eletrico, especial, 80, circulo r2, recarga 5 s) para 20 especies eletricas
- Elite Four: desvio 50% -> 38% (igual ao 8o ginasio)

Bonus de IV total: de 163 a 185 sobe aos poucos ate +2,5% em todos os atributos; com IV 186 (perfeito) e +5% (selectStyle:9785). As builds daqui nao mudam com isso.
