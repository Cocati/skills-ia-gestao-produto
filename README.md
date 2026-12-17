# Skills de IA para gestão de produtos

Cinco skills para o Claude que põem em prática um framework de uso de IA na gestão de produtos. O framework foi construído a partir de uma revisão de literatura: 41 estudos selecionados, 34 lidos na íntegra.

As skills seguem o formato de Agent Skills: cada uma é uma pasta com um arquivo `SKILL.md` de instruções, que o Claude carrega quando a tarefa combina com a descrição da skill.

**Situação:** as skills são proposta do autor, derivadas da literatura, e ainda estão em teste. Nenhum dos estudos de base avaliou estas skills; eles sustentam os princípios, não o procedimento.

## As skills

| Skill | Para que serve | Nível de IA no framework |
| --- | --- | --- |
| [delegacao-ia-gestao-produto](skills/delegacao-ia-gestao-produto/SKILL.md) | Decidir quanto delegar à IA em uma tarefa, com nível de autonomia, salvaguardas e uma medida | — |
| [sintese-pesquisa-com-fonte](skills/sintese-pesquisa-com-fonte/SKILL.md) | Sintetizar entrevistas, avaliações ou chamados em achados que apontam o trecho e o local de origem, com contraprova | 2. Rascunho revisado |
| [avaliacao-epico-especificacao](skills/avaliacao-epico-especificacao/SKILL.md) | Avaliar épico, especificação ou história com rubrica, perguntando ao autor em vez de reescrever | 1. Apoio |
| [revisao-comunicacao](skills/revisao-comunicacao/SKILL.md) | Revisar uma comunicação antes do envio: compromissos, fatos contra a fonte, mensagem e pedido | 2. Rascunho revisado |
| [registro-uso-ia](skills/registro-uso-ia/SKILL.md) | Registrar o uso de IA e resumir por período para rever os níveis de delegação | — |

Os níveis do framework vão de 0 (sem IA) a 3 (execução conferida por amostra). Decisões de produto, como priorizar ou cancelar, nunca passam do nível 1.

## Como as skills se encaixam

1. **Decisão de delegação**: define o nível de IA para a tarefa.
2. **Síntese de pesquisa, avaliação de épico ou revisão de comunicação**: conforme a tarefa.
3. **Registro de uso**: grava o uso e, por período, propõe rever os níveis.

Princípio comum: a IA pode executar, mas o gestor continua respondendo pelo resultado.

## Como instalar

### No Claude (web e desktop)

1. Baixe o arquivo da skill na pasta [`dist/`](dist/).
2. No Claude, abra a página Plugins (claude.ai/plugins), escolha "Add" e depois "Upload plugin", que também aceita o ZIP de uma skill.
3. Em planos Team e Enterprise, a organização precisa permitir skills e plugins.

Para montar o ZIP você mesmo, compacte a pasta da skill de forma que ela seja o nível superior do arquivo (`nome-da-skill/SKILL.md` dentro do ZIP). O nome da pasta precisa ser igual ao campo `name` do `SKILL.md`.

### No Claude Code

Copie a pasta da skill de [`skills/`](skills/) para `~/.claude/skills/` (uso pessoal) ou para `.claude/skills/` dentro do projeto.

### Em outras ferramentas

Ferramentas que adotam o formato aberto de Agent Skills (agentskills.io) leem a mesma pasta com o `SKILL.md`.

## Como testar

1. Escolha três ou quatro tarefas reais da sua rotina.
2. Rode a skill em cada uma.
3. Anote onde a resposta não fez sentido, faltou informação ou exigiu correção.
4. Abra uma *issue* neste repositório com o que encontrou, sem dados de clientes ou da empresa.

## Estudos de base

Estes são os estudos citados nas skills. A revisão completa tem 41 estudos.

- Bervar, M., & Bertoncel, T. (2025). Good Practice for Product Management Decision-Making: Using Amazon’s Dataset and ChatGPT. *Amfiteatru Economic*, *27*(69), 675-687. https://doi.org/10.24818/ea/2025/69/675
- Geyer, W., He, J., Sarkar, D., Brachman, M., Hammond, C., Heins, J., Ashktorab, Z., Rosemberg, C., & Hill, C. (2025). A Case Study Investigating the Role of Generative AI in Quality Evaluations of Epics in Agile Software Development. In *Proceedings of the 4th Annual Symposium on Human-Computer Interaction for Work* (pp. 1-18). https://doi.org/10.1145/3729176.3729200
- Smith, G., Luka, N., Osborne, M., Lattimore, B., Newman, J., Mittelstadt, B., & Nonnecke, B. (2026). Guardrails versus Gatekeepers: Understanding Product Managers' Ethical Decision-Making in Generative AI. In *Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency* (pp. 6156-6179). https://doi.org/10.1145/3805689.3812395
- Ulloa, M., Butler, J. L., Haniyur, S., Miller, C., Amos, B., Sarkar, A., & Storey, M.-A. (2026). Product Manager Practices for Delegating Work to Generative AI: “Accountability must not be delegated to non-human actors”. In *Proceedings of the IEEE/ACM 48th International Conference on Software Engineering: Software Engineering in Practice* (pp. 10-21). https://doi.org/10.1145/3786583.3786849
- Vallé, R., Seitz, J., Kanbach, D. K., & Schuhmacher, M. C. (2026). The use of artificial intelligence in new product development: A systematic literature review, conceptual framework, and future research agenda. *Technovation*, *153*, 103541. https://doi.org/10.1016/j.technovation.2026.103541
- Yılmaz, E. D., & Meyer, T. (2026). The impact of generative artificial intelligence on innovation: Evidence from software products. *Strategic Management Journal*. https://doi.org/10.1002/smj.70118
- Yun, B., Feng, D., Chen, A. S., Nikzad, A., & Salehi, N. (2025). Generative AI in Knowledge Work: Design Implications for Data Navigation and Decision-Making. In *Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems* (pp. 1-19). https://doi.org/10.1145/3706598.3713337

As skills resumem ideias desses trabalhos e não reproduzem seus textos. Os direitos sobre os estudos pertencem a seus autores e editoras.

## Autoria e licença

Autor: Julio Cocati, 2026.

Este repositório está licenciado sob a Creative Commons Atribuição 4.0 Internacional (CC BY 4.0). Pode ser usado, adaptado e distribuído, inclusive para fins comerciais, desde que se cite o autor, se indique a licença e se informe se houve alterações. Ver [LICENSE](LICENSE).

Como citar: Cocati, J. (2026). *Skills de IA para gestão de produtos*. https://github.com/Cocati/skills-ia-gestao-produto. Licença CC BY 4.0.

Redigido com apoio de IA (Claude), com base em revisão de literatura (41 estudos selecionados, 34 lidos na íntegra); conteúdo sob responsabilidade do autor.
