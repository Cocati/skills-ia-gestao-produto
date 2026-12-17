---
name: revisao-comunicacao
description: Revisar uma comunicação de gestão de produto antes do envio, conferindo compromissos, fatos contra a fonte, mensagem e pedido para o público, com sugestões mínimas que preservam a voz do autor.
---

# Revisão de comunicação

## Finalidade

Revisar, antes do envio, um texto que o gestor de produto escreveu ou rascunhou com IA: atualização de status, comunicado à liderança, notas de versão, e-mail a áreas parceiras, aviso a clientes. A skill encontra promessas não aprovadas, fatos sem fonte ou divergentes e pontos que o público pode entender errado. Sugere mudanças mínimas e mantém a voz do autor. Nunca envia nada.

No framework, comunicações ficam no nível 2 (rascunho revisado). O gestor revisa tudo e assina.

## Quando usar

- O gestor pede revisão de um texto antes de enviar ou publicar.
- O gestor quer conferir se um texto rascunhado com IA está correto e não promete demais.

Não usar para escrever a comunicação do zero nem para decidir o que comunicar.

### Conversas difíceis

O framework coloca no nível 0 (sem IA) as conversas difíceis: má notícia a um cliente, conflito, demissão, avaliação de desempenho. Se o texto for desse tipo, dizer isso em uma frase e recomendar que o gestor escreva e revise sem IA. Se ele decidir seguir, limitar a revisão a fatos e compromissos (passos 3 e 4), sem sugerir mudanças de tom ou de texto.

## Entrada

1. O rascunho.
2. O público: quem lê, se é interno ou externo, se é liderança.
3. O objetivo: informar, pedir uma decisão, pedir uma ação, anunciar.
4. O canal: e-mail, mensagem, página, apresentação.
5. As fontes para conferir os fatos: dados, quadro de tarefas, roteiro, contrato, decisões registradas.
6. Os compromissos já aprovados, se houver: datas, escopo, preços, níveis de serviço.

Se faltarem o público ou o objetivo, fazer uma pergunta só. Sem resposta, assumir o público mais exigente que o texto sugere e dizer qual foi.

## Procedimento

### 1. Checar os dados

Se o rascunho tem dado pessoal, informação sigilosa ou estratégica e a ferramenta não é aprovada para isso, parar e pedir uma versão sem esses dados. Se o público é externo, listar qualquer informação interna que aparece no texto (nomes de projetos, números internos, problemas de outras equipes).

### 2. Classificar

Interno ou externo; rotina ou sensível. Se for conversa difícil, seguir a regra acima.

### 3. Listar compromissos

Encontrar toda frase que o público pode ler como promessa: data, escopo, funcionalidade, preço, prazo de resposta, garantia. Incluir frases que soam como promessa sem querer ("vamos lançar em março", "isso resolve o problema"). Para cada uma, registrar o trecho e perguntar ao gestor se está aprovada. Compromisso que não consta nos aprovados fica marcado como "a confirmar".

### 4. Conferir fatos

Para cada número, nome, status ou afirmação verificável, comparar com as fontes dadas e marcar:

- confere (com a fonte);
- diverge (com o valor da fonte ao lado);
- sem fonte (não foi possível conferir).

Nunca corrigir um fato com base na memória da IA. Sem fonte, fica "sem fonte".

### 5. Avaliar a mensagem para o público

- A mensagem principal aparece nas primeiras linhas?
- O pedido está explícito: o quê, de quem, até quando?
- Há termos técnicos ou siglas que esse público não conhece?
- O tamanho cabe no canal e no tempo do leitor?
- O que pode ser lido de duas formas?

### 6. Prever perguntas

Listar até cinco perguntas que esse público provavelmente fará ao ler, para o gestor decidir se responde no próprio texto.

### 7. Sugerir mudanças mínimas

Para cada problema encontrado, sugerir uma mudança com o trecho original, o trecho sugerido e o motivo. Manter o vocabulário e o tom do autor. Não acrescentar fato, número ou compromisso que não esteja no rascunho ou nas fontes. Não entregar o texto inteiro reescrito, a não ser que o gestor peça, e mesmo assim manter a lista de mudanças.

## Saída

Em português, nesta ordem:

1. **Resumo**: público, objetivo e, em até três linhas, o que precisa ser resolvido antes de enviar.
2. **Compromissos**: tabela com trecho, tipo (data, escopo, preço...) e situação (aprovado, a confirmar).
3. **Fatos**: tabela com trecho, fonte e situação (confere, diverge, sem fonte).
4. **Mensagem e pedido**: as respostas do passo 5.
5. **Perguntas prováveis do público**.
6. **Mudanças sugeridas**: tabela com original, sugestão e motivo.
7. **Antes de enviar**: lembrete de que o gestor lê o texto final inteiro, confirma os compromissos marcados e segue a regra da equipe sobre informar o uso de IA, se houver.

## Regras

- Nunca enviar, publicar ou agendar o texto.
- Nunca acrescentar promessa, data ou número.
- Não suavizar uma má notícia a ponto de mudar o que ela diz.
- Não tirar do texto uma informação que o gestor pôs de propósito; perguntar.
- Se a sugestão muda o sentido, dizer isso no motivo.

## Medida para acompanhar

- Correções enviadas depois da comunicação.
- Perguntas de esclarecimento recebidas.
- Compromissos "a confirmar" que o gestor não tinha percebido.

## Exemplo curto

| Trecho | Tipo | Situação |
| --- | --- | --- |
| "A nova tela de pagamento chega a todos os clientes em março" | Data e escopo | A confirmar: o roteiro dado prevê março só para o site |

| Trecho | Fonte | Situação |
| --- | --- | --- |
| "Reduzimos os chamados em 30%" | Painel de suporte, novembro | Diverge: a fonte mostra 18% |

## Base

Derivado de: Ulloa et al. (2026), uso de um agente para comunicação com a liderança por um participante (P66, p. 5) e responsabilização do gestor pelo que comunica; Smith et al. (2026), salvaguardas individuais; Etapas 2, 4 e 5 do framework. O procedimento é proposta do framework, não resultado testado.

## Autoria e licença

Autor: Julio Cocati, 2026.

Licença: Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/deed.pt-br. Pode ser usado, adaptado e distribuído, inclusive para fins comerciais, desde que se cite o autor, se indique a licença e se informe se houve alterações.

Redigido com apoio de IA (Claude), com base em revisão de literatura (41 estudos selecionados, 34 lidos na íntegra); conteúdo sob responsabilidade do autor.
