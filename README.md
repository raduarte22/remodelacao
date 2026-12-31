# Remodelação

Planeamento de remodelações da casa: topologia (divisões e áreas), obra por divisão e obra geral, e orçamento com preços indicativos por m² ou por unidade. Mostra o total com IVA em três escalões (económico, médio e premium), custos por categoria e por divisão, e compara o total com o orçamento disponível.

Funciona no iPhone como app instalada no ecrã principal (Safari → Partilhar → Adicionar ao Ecrã Principal).

Os dados ficam neste dispositivo (localStorage). Usa **Exportar backup** de vez em quando para não perderes nada.

## Como usar

1. **Novo projeto**: nome, área habitável, área de cobertura (telhado), percentagem de imprevistos (sugestão: 10 a 15%), IVA e orçamento disponível (opcional).
2. **Planta**: adiciona as divisões à mão ou usa um modelo (T2, T3 ou garagem). A app avisa se as áreas das divisões não batem com a área total.
3. **Obra**: por cada divisão, toca em **Sugerir itens** e ajusta. Os itens que se aplicam dependem do tipo da divisão (ex.: azulejos só em casa de banho e cozinha). A **Obra geral da casa** tem canalizações, eletricidade, telhado, projeto e licenças.
4. **Resumo**: compara os três escalões, mostra o peso de cada categoria e o custo por divisão.

## Como os valores são calculados

- Itens por m² usam a área da divisão, com um fator (ex.: paredes = 2,5 × área do piso, aproximação de área de parede).
- Canalizações, eletricidade e limpeza usam a área total. Telhado e cobertura usam a área de cobertura.
- Itens por unidade (louças, portas, janelas, bombas de calor) contam 1 por defeito. Podes alterar a quantidade.
- Total = subtotal + imprevistos + IVA.

## Notas

- Os preços são **indicativos de mercado em Portugal**, sem IVA, com mão de obra e materiais. Não incluem mobiliário solto.
- A taxa de IVA depende do tipo de obra (normal, reduzida ou isenta). Confirma com o empreiteiro ou um contabilista.
- Pede sempre 2 a 3 orçamentos antes de decidir. A app serve para planear, não para contratar.
- Para publicar: cria um repositório no GitHub, faz push e ativa **Settings → Pages → Deploy from a branch → main / (root)**.
