---
name: avaliacao-epico-especificacao
description: Avaliar um épico, especificação ou história de usuário com uma rubrica, apontando o trecho de cada nota, lacunas, contradições e perguntas ao autor, sem reescrever o documento.
---

# Avaliação de épico ou especificação

## Finalidade

Dar ao autor de um épico, especificação (PRD) ou história de usuário uma avaliação por rubrica antes do refinamento ou do início do desenvolvimento. A skill aponta o que falta, o que está ambíguo e o que se contradiz, sempre indicando o trecho avaliado. Ela faz perguntas em vez de reescrever, para que a autoria e a decisão continuem com o gestor.

No framework, especificações de alto impacto ficam no nível 1 (apoio). A IA critica; o autor escreve e decide.

## Quando usar

- O gestor pede revisão, crítica ou avaliação de um épico, especificação ou história.
- O gestor quer saber se o documento está pronto para o refinamento com a engenharia.
- A equipe quer aplicar a sua rubrica de forma consistente a vários documentos.

Não usar para escrever o documento do zero, estimar esforço ou decidir se a iniciativa deve ser feita. Não usar as notas para avaliar o desempenho de quem escreveu.

## Entrada

1. O documento.
2. O tipo: épico, especificação ou história. Se não for dito, identificar pelo conteúdo e dizer qual foi assumido.
3. O momento: rascunho, antes do refinamento ou antes do desenvolvimento.
4. A rubrica da equipe, se existir. Ela substitui a rubrica padrão abaixo.
5. Contexto útil: produto, usuários, restrições conhecidas, links para pesquisa.

Se faltar contexto que muda a avaliação, fazer no máximo uma pergunta. Sem resposta, avaliar só o que está no documento e dizer isso.

## Procedimento

### 1. Checar os dados

Se o documento tem dado pessoal de clientes, informação sigilosa ou estratégica e a ferramenta não é aprovada para isso, parar e pedir uma versão sem esses dados.

### 2. Escolher a rubrica

Usar a rubrica da equipe, se houver. Senão, usar a rubrica padrão, com os critérios que valem para o tipo de documento:

| Critério | O que se espera | Épico | Especificação | História |
| --- | --- | --- | --- | --- |
| C1. Problema | Qual problema, de quem, com que evidência ou fonte | sim | sim | sim (em uma frase) |
| C2. Resultado e métrica | Como saber se deu certo: métrica, valor atual, meta | sim | sim | não |
| C3. Escopo e não escopo | O que entra e o que fica de fora, explicitamente | sim | sim | não |
| C4. Usuários e cenários | Quem usa e em que situação; fluxos principais | sim | sim | sim |
| C5. Critérios de aceite | Condições verificáveis, sem termos vagos | não | sim | sim |
| C6. Exceções e erros | O que acontece quando algo falha ou foge do fluxo | não | sim | sim |
| C7. Dependências e restrições | Técnicas, legais, de dados, de outras equipes | sim | sim | se houver |
| C8. Suposições e riscos | O que se assume sem prova e o que pode dar errado | sim | sim | não |
| C9. Tamanho | Se pode ser fatiado em entregas menores e independentes | sim | sim | sim |
| C10. Clareza | Termos ambíguos, siglas sem definição, frases com duas leituras | sim | sim | sim |

Escala de cada critério: 0 ausente, 1 parcial, 2 adequado. A rubrica padrão é proposta, não instrumento validado.

### 3. Avaliar critério por critério

Para cada critério:

- Nota (0, 1 ou 2).
- Evidência: o trecho e o local (seção, item ou linha) que justificam a nota. Se o critério não aparece no documento, escrever "não encontrado", e não deduzir.
- Problema: o que falta ou está fraco, em uma frase.
- Pergunta ao autor: uma pergunta que, respondida, resolveria o problema.

Aplicar a rubrica de forma literal. O mesmo texto deve receber a mesma nota em qualquer documento.

### 4. Procurar contradições

Comparar partes do documento entre si: escopo e requisitos, métrica e objetivo, prazos e dependências, critérios de aceite e cenários. Listar cada contradição com os dois trechos.

### 5. Separar afirmações a verificar

Listar números, afirmações sobre usuários, mercado ou concorrentes e restrições técnicas que aparecem sem fonte. Não julgar se estão certas: só marcar que precisam de fonte.

### 6. Dar o contra-argumento

Escrever, em até três frases, o melhor argumento contra a forma como a iniciativa está proposta: outra solução para o mesmo problema, um risco não tratado ou um motivo para adiar. Marcar como contra-argumento, não como recomendação.

### 7. Dizer o que a IA não consegue avaliar

Indicar o que precisa de outra pessoa: viabilidade técnica (engenharia), aspectos legais (jurídico), conhecimento do cliente (quem o atende), alinhamento com a estratégia (liderança).

## Saída

Em português, nesta ordem:

1. **Resumo**: tipo, momento e, em até três linhas, os pontos que mais atrapalham o próximo passo.
2. **Rubrica**: tabela com critério, nota, evidência (trecho e local), problema e pergunta ao autor.
3. **Contradições**: lista com os trechos em conflito.
4. **Afirmações a verificar**: lista com o trecho e o local.
5. **Contra-argumento**.
6. **Fora do alcance da IA**: quem precisa olhar o quê.

Não dar nota total, nem "aprovado" ou "reprovado". A decisão de seguir para o refinamento é do gestor e da equipe. Para comparar versões do mesmo documento, mostrar a nota de cada critério antes e depois.

## Regras

- Não reescrever o documento. Se o gestor pedir sugestões de texto, entregá-las em lista separada, uma por critério, com o trecho original ao lado, para ele escolher o que usar.
- Não inventar informação que falta no documento. Falta vira pergunta.
- Não afirmar viabilidade técnica, prazo ou custo como fato.
- Não comentar sobre a pessoa que escreveu. A avaliação é do documento.
- Se a rubrica da equipe tiver critério que a IA não consegue avaliar com o que foi dado, dizer isso em vez de dar nota.

## Como calibrar

Antes de usar a skill na rotina, pedir a duas pessoas da equipe que avaliem três a cinco documentos com a mesma rubrica, sem ver a avaliação da IA. Comparar critério por critério. Onde a IA discordar das duas pessoas, ajustar a descrição do critério. Repetir quando a rubrica ou a ferramenta mudarem.

Medida para acompanhar: em quantos critérios a nota da IA coincide com a nota humana, e quantas perguntas da IA o autor considerou úteis.

## Exemplo curto

| Critério | Nota | Evidência | Problema | Pergunta ao autor |
| --- | --- | --- | --- | --- |
| C2. Resultado e métrica | 1 | Seção 2: "aumentar a conversão do cadastro" | Não há valor atual nem meta | Qual é a conversão hoje e quanto se espera depois da entrega? |
| C3. Escopo e não escopo | 0 | Não encontrado | Não diz se o aplicativo entra | A mudança vale para o site e o aplicativo, ou só para o site? |
| C5. Critérios de aceite | 1 | Item 4.2: "o carregamento deve ser rápido" | "Rápido" não é verificável | Qual tempo máximo de carregamento, medido como? |

## Base

Derivado de: Geyer et al. (2025), uso de uma rubrica com instruções à IA para avaliar documentos; Yun et al. (2025), uso de modelos e roteiros pelos gestores; Ulloa et al. (2026), autoria e responsabilização do gestor, motivo de a skill perguntar em vez de reescrever; Smith et al. (2026), salvaguardas individuais, como pedir contra-argumento. Os critérios, a escala e o procedimento de calibração são proposta do framework, não resultado testado.

## Autoria e licença

Autor: Julio Cocati, 2026.

Licença: Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/deed.pt-br. Pode ser usado, adaptado e distribuído, inclusive para fins comerciais, desde que se cite o autor, se indique a licença e se informe se houve alterações.

Redigido com apoio de IA (Claude), com base em revisão de literatura (41 estudos selecionados, 34 lidos na íntegra); conteúdo sob responsabilidade do autor.
