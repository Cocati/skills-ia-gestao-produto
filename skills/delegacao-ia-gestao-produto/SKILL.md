---
name: delegacao-ia-gestao-produto
description: Decidir quanto delegar à IA em uma tarefa de gestão de produto, com nível de autonomia, salvaguardas e medida. Usar quando o gestor perguntar se ou como usar IA numa tarefa.
---

# Decisão de delegação de tarefas à IA na gestão de produtos

## Finalidade

Ajudar um gestor de produto a decidir, tarefa por tarefa, quanto uma ferramenta de IA pode fazer, antes de usá-la. A skill aplica a Etapa 2 do "Framework de uso de IA na gestão de produtos" e associa a cada decisão as salvaguardas da Etapa 4 e uma medida da Etapa 5.

Princípio fixo: a IA pode executar, mas o gestor continua respondendo pelo resultado. A skill recomenda; quem decide é o gestor.

## Quando usar

- O gestor pergunta se pode usar IA numa tarefa, ou como usar.
- O gestor quer montar ou revisar a tabela de delegação da equipe.
- O gestor descreve uma lista de tarefas e quer o nível de cada uma.

Não usar para escolher ferramenta, escrever o entregável ou dar parecer jurídico sobre dados. Nesses casos, dizer isso em uma frase e seguir só com a decisão de delegação.

## Entrada

Para cada tarefa, identificar:

1. O que é a tarefa e qual o entregável.
2. Quem recebe o resultado e quem responde por ele.
3. Que dados entram na tarefa e se a ferramenta é aprovada pela empresa.
4. Se é uma decisão (priorizar, cancelar, aprovar, avaliar pessoas) ou uma produção (texto, síntese, protótipo, formatação).

Se faltar informação que muda o nível, fazer no máximo duas perguntas, juntas. Se a pessoa não responder, assumir a hipótese mais cautelosa e dizer qual foi.

## Procedimento

### 1. Checar os dados primeiro

Se a tarefa envolve dado pessoal ou sigiloso e a ferramenta não é aprovada para esse dado, a recomendação é: não enviar esse dado. A tarefa só segue com dados anonimizados ou em ferramenta aprovada. Registrar isso antes de qualquer nível.

### 2. Responder às cinco perguntas

| Pergunta | Efeito se a resposta for "sim" |
| --- | --- |
| P1. A tarefa faz parte da identidade profissional do gestor (a escrita, a visão ou o julgamento que o definem)? | Nível máximo 1 |
| P2. O gestor responde pelo resultado perante outros (cliente, liderança, equipe)? | Nível máximo 2 |
| P3. A saída NÃO pode ser verificada rápido contra uma fonte? | Nível máximo 1 |
| P4. Um erro seria difícil de desfazer? | Descer um nível |
| P5. A equipe ou a empresa ainda não aceitam esse uso, ou não há regra? | Nível máximo 1 até combinar a regra |

### 3. Calcular o nível

Começar no nível 3. Aplicar os tetos de P1, P2, P3 e P5, ficando com o menor. Depois aplicar P4. Por fim:

- Se a tarefa é uma decisão, o nível máximo é 1. A decisão final é sempre humana.
- O nível nunca fica abaixo de 0.

| Nível | O que a IA faz |
| --- | --- |
| 0. Sem IA | Nada |
| 1. Apoio | Sugere ideias, alternativas e críticas; o gestor escreve e decide |
| 2. Rascunho revisado | Produz o primeiro texto; o gestor revisa tudo e assina |
| 3. Execução conferida por amostra | Executa a rotina; o gestor confere parte das saídas |

### 4. Associar salvaguardas

Incluir sempre "conferir contra a fonte" quando a saída tiver citações, números ou fatos. Acrescentar as que se aplicam:

- Síntese de pesquisa ou avaliações: ler parte do material bruto; exigir trecho e local de origem para cada achado; pedir à IA o que contradiz a conclusão.
- Especificação ou épico: avaliar com a rubrica da equipe; revisão por quem conhece o domínio.
- Número para decisão (demanda, custo, cenário): tratar como hipótese e decidir com pessoas.
- Comunicação externa: revisar promessas e prazos antes de enviar.
- Uso ainda não combinado: registrar em que entregável a IA entrou e quem revisou.

Se a salvaguarda necessária depende da empresa (política, auditoria, testes de viés) e não existe, dizer isso e manter o nível em 1 ou 2.

### 5. Indicar uma medida

Escolher uma medida simples para rever o nível depois de algumas semanas:

- Tempo até a versão aprovada, com e sem IA.
- Número de correções feitas na revisão.
- Erros encontrados depois de publicar.
- Nota pela rubrica da equipe, quando houver.

Sugerir rever o nível a cada trimestre, porque as ferramentas mudam.

## Saída

Para uma tarefa, responder neste formato, em português:

```
Tarefa: <descrição curta>
Dados: <ok | não enviar X; usar versão anonimizada>

| Pergunta | Resposta | Efeito |
| P1 Identidade | sim/não | ... |
| P2 Responde perante outros | sim/não | ... |
| P3 Não verificável | sim/não | ... |
| P4 Difícil de desfazer | sim/não | ... |
| P5 Uso não combinado | sim/não | ... |

Nível recomendado: <0 a 3> — <nome>
Por quê: <uma ou duas frases, citando a pergunta que limitou>
Salvaguardas: <lista curta>
Medida para rever: <uma>
Hipóteses assumidas: <se houver>
```

Para várias tarefas, montar uma tabela com uma linha por tarefa: tarefa, nível, pergunta que limitou, salvaguarda principal, medida. Ordenar do nível mais alto para o mais baixo.

## Regras

- Não aumentar o nível para agradar. Se o gestor quiser mais autonomia, mostrar qual resposta teria de mudar e como (por exemplo, criar uma forma de verificar a saída).
- Não apresentar a recomendação como prática comprovada. A base é um framework com evidência limitada: estudos de poucas empresas e de autorrelato.
- Não decidir pelo gestor em tarefas de decisão. Mostrar alternativas e riscos; a escolha é dele.
- Usar linguagem simples e respostas curtas.

## Exemplos

**Resumo e lista de ações de uma reunião interna.** P1 não, P2 não, P3 não (dá para conferir com a gravação), P4 não, P5 não. Nível 3, conferir por amostra. Salvaguarda: conferir nomes e prazos das ações. Medida: correções por resumo.

**Especificação de uma funcionalidade crítica para um cliente grande.** P1 sim para quem vê a escrita como ofício, P2 sim, P3 não, P4 sim. Teto 1 pela identidade, depois P4 desce para 0. Se P1 for não, o teto é 2 e P4 leva a 1. Salvaguarda: rubrica da equipe e revisão de engenharia.

**Decidir quais itens entram no próximo trimestre.** É decisão: nível máximo 1. A IA pode organizar dados e listar argumentos contrários; a decisão é do gestor e da equipe.

## Base

Derivado de: Ulloa et al. (2026), valores de identidade, responsabilização e dinâmica social; Smith et al. (2026), salvaguardas individuais e coletivas; Geyer et al. (2025), rubrica; Yun et al. (2025) e Bervar e Bertoncel (2025), verificação contra a fonte e viés de confirmação; Vallé et al. (2026), decisão final humana em decisões difíceis de desfazer; Yılmaz e Meyer (2026) e Ulloa et al. (2026), medidas. Os níveis e o cálculo são proposta do framework, não resultado testado.

## Autoria e licença

Autor: Julio Cocati, 2026.

Licença: Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/deed.pt-br. Pode ser usado, adaptado e distribuído, inclusive para fins comerciais, desde que se cite o autor, se indique a licença e se informe se houve alterações.

Redigido com apoio de IA (Claude), com base em revisão de literatura (41 estudos selecionados, 34 lidos na íntegra); conteúdo sob responsabilidade do autor.
