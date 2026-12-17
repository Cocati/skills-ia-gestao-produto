---
name: registro-uso-ia
description: Registrar o uso de IA em entregáveis de gestão de produto e resumir o registro por período, para rever os níveis de delegação com dados e não só com impressão.
---

# Registro de uso de IA

## Finalidade

Manter um registro curto de cada uso de IA em entregáveis de gestão de produto e, de tempos em tempos, resumir esse registro para rever os níveis de delegação. É a base das medidas da Etapa 5 do framework.

O registro guarda só metadados do uso: que tarefa, que nível, quem revisou, quanto foi corrigido. Não guarda o conteúdo do entregável.

## Quando usar

- Depois de usar IA num entregável, para registrar o uso.
- Ao fim de uma semana, mês ou trimestre, para resumir o registro.
- Quando o gestor quer saber se deve subir ou descer o nível de uma tarefa.

## Modo 1: registrar

### Campos

| Campo | Obrigatório | Valores |
| --- | --- | --- |
| data | sim | AAAA-MM-DD |
| tarefa | sim | descrição curta, sem dado pessoal ou sigiloso |
| categoria | sim | descoberta, pesquisa, especificação, comunicação, priorização, rotina, outra |
| nivel_usado | sim | 0, 1, 2 ou 3 |
| nivel_recomendado | não | 0 a 3, se a skill de delegação foi usada |
| revisor | sim | quem revisou (papel, não nome, se o registro for compartilhado) |
| correcoes | sim | nenhuma (aceito na primeira), poucas, muitas |
| erro_depois | sim | não, ou sim com uma frase; vale para erro encontrado depois da versão aprovada |
| erro_encontrado_por | se houve erro depois | revisor, equipe, ferramenta, liderança, cliente (inclui usuário do produto) |
| tempo_com_ia_min | não | minutos até a versão aprovada |
| tempo_sem_ia_min | não | estimativa do gestor, em minutos |
| dados_sensiveis | não | não, anonimizado, sim |
| skill | não | nome da skill usada, se houver |
| obs | não | uma frase |

### Procedimento

1. Preencher o que já se sabe pela conversa (por exemplo, a tarefa e o nível, se outra skill acabou de ser usada).
2. Perguntar, de uma vez, só os campos obrigatórios que faltam. Se erro_depois for sim, perguntar também quem encontrou o erro. Se o gestor não responder, gravar "não informado".
3. Se houver um arquivo de registro acessível, acrescentar a linha ao final, sem alterar as linhas anteriores. Se não houver, criar `registro_uso_ia.csv` com este cabeçalho, ou entregar a linha pronta para colar:

```
data,tarefa,categoria,nivel_usado,nivel_recomendado,revisor,correcoes,erro_depois,erro_encontrado_por,tempo_com_ia_min,tempo_sem_ia_min,dados_sensiveis,skill,obs
```

4. Confirmar em uma linha o que foi gravado e onde.

Se nivel_usado for maior que nivel_recomendado, registrar sem julgar e mencionar a diferença em uma frase.

## Modo 2: resumir o período

### Procedimento

1. Ler o registro do período pedido. Fazer as contas com código ou planilha, não de cabeça.
2. Mostrar:
   - número de usos por categoria e por nível;
   - por categoria: proporção de usos com "muitas" correções, número de erros depois e quem os encontrou;
   - tempo com IA e tempo estimado sem IA, só onde os dois foram preenchidos, com o número de registros usados;
   - usos com dados sensíveis não anonimizados;
   - usos acima do nível recomendado.
3. Propor revisão de nível por categoria, com estas regras:
   - **Subir um nível pode ser considerado** se houver pelo menos 5 usos no período, nenhum erro depois e "muitas" correções em no máximo 1 deles.
   - **Descer um nível** se houver qualquer erro depois encontrado por cliente ou liderança, ou se "muitas" correções aparecerem em metade dos usos ou mais. Erros depois encontrados pelo revisor, pela equipe ou por ferramenta não descem o nível sozinhos, mas impedem subir.
   - Se erro_encontrado_por estiver vazio num erro depois, tratar como encontrado por cliente ou liderança e dizer isso no resumo.
   - **Manter** nos demais casos, ou quando houver menos de 5 usos.
   - Nenhuma categoria de decisão (priorização) sobe acima do nível 1.
4. Listar o que o registro não permite concluir: campos pouco preenchidos, poucos usos, categorias sem dados.

### Saída do resumo

1. Período e número de registros.
2. Tabela por categoria: usos, nível mais usado, % com muitas correções, erros depois (com quem encontrou), proposta (subir, manter, descer) e motivo.
3. Tempo: só com os registros completos, e marcado como estimativa do gestor.
4. Alertas: dados sensíveis, usos acima do nível recomendado.
5. Limites do registro.

A proposta de nível é uma sugestão. A decisão é do gestor e, se o uso for da equipe, da regra combinada com ela.

## Regras

- Não registrar nomes de clientes, dados pessoais ou trechos do entregável.
- Não usar o registro para avaliar o desempenho de pessoas. Se o gestor pedir isso, dizer que o framework não prevê esse uso e oferecer o resumo por categoria.
- Tempo sem IA é estimativa, e tempo com IA informado pelo gestor é percepção. Quando houver medida tirada de sistema (data de abertura e de aprovação no quadro de tarefas, por exemplo), preferir a medida de sistema e dizer qual foi usada.
- Não arredondar a favor da IA nem apresentar economia de tempo como fato.
- Não alterar nem apagar linhas antigas. Correção vira nova linha com "correção de AAAA-MM-DD" em obs.

## Exemplo curto

Linha registrada:

```
2026-12-18,Resumo da reunião de refinamento,rotina,3,3,PM,poucas,não,,10,30,não,,
```

Resumo de um mês, categoria comunicação: 8 usos, nível 2, 1 com muitas correções, nenhum erro depois. Proposta: subir um nível pode ser considerado; antes, conferir se a equipe aceita.

## Base

Derivado de: Ulloa et al. (2026), diferença entre percepção de esforço e medida de uso; Yılmaz e Meyer (2026), medida de produtividade com dados de sistema; Smith et al. (2026), salvaguardas organizacionais, como registro e transparência do uso; Etapa 5 do framework. Os campos, os limites para subir ou descer de nível e o formato do resumo são proposta do framework, não resultado testado.

## Autoria e licença

Autor: Julio Cocati, 2026.

Licença: Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/deed.pt-br. Pode ser usado, adaptado e distribuído, inclusive para fins comerciais, desde que se cite o autor, se indique a licença e se informe se houve alterações.

Redigido com apoio de IA (Claude), com base em revisão de literatura (41 estudos selecionados, 34 lidos na íntegra); conteúdo sob responsabilidade do autor.
