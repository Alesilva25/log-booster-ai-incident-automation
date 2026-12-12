# Log Booster
> Solução semiautomatizada para triagem, classificação e registro de incidentes operacionais a partir de conversas corporativas.

## Sobre o projeto
Este projeto apresenta uma solução criada e utilizada em um **ambiente profissional real** para reduzir o trabalho manual envolvido no registro de incidentes relacionados a dados, dashboards, integrações, pipelines e sistemas corporativos.
A rotina original exigia a leitura individual das conversas em um canal de suporte, a interpretação do contexto do incidente e o preenchimento manual de diversos campos em uma planilha do Excel. Entre as informações registradas estavam sistema afetado, sintoma reportado, solicitante, responsável pelo atendimento, datas de abertura e conclusão, prioridade, impacto, urgência, status e histórico do atendimento.
Como não havia licenças e recursos disponíveis para automatizar integralmente o processo, foi implementada uma abordagem **human-in-the-loop**. A solução combina um agente multimodal, JSON estruturado, Microsoft Teams, Power Automate e Excel. A intervenção humana permanece apenas na captura da conversa, validação do resultado e envio do JSON para o fluxo.

> Este repositório contém uma reprodução anonimizada para portfólio. Nomes de pessoas, sistemas, grupos, arquivos, dados, regras internas e exemplos corporativos foram removidos, generalizados ou substituídos por dados fictícios.

## Problema
Os incidentes eram relatados em conversas de um grupo corporativo. Para registrar cada ocorrência, era necessário:
1. Ler toda a conversa e organizar os acontecimentos cronologicamente.
2. Identificar o sistema ou produto afetado.
3. Interpretar o principal sintoma reportado.
4. Identificar o autor da solicitação.
5. Identificar quem assumiu e concluiu o atendimento.
6. Localizar os horários de abertura, triagem, início e encerramento.
7. Classificar impacto, urgência, prioridade, complexidade e tipo de solicitação.
8. Consolidar o histórico do atendimento.
9. Preencher manualmente uma linha na planilha de controle.
Além de repetitivo, o processo estava sujeito a inconsistências de classificação, campos esquecidos e diferenças na forma de registrar incidentes semelhantes.

## Solução implementada
A solução foi dividida em dois componentes principais:
- **Agente multimodal:** recebe uma captura de tela da conversa, interpreta o conteúdo visível e devolve exatamente um objeto JSON de acordo com um esquema predefinido.
- **Fluxo no Power Automate:** recebe o JSON por meio de um Adaptive Card no Microsoft Teams, valida a estrutura, adiciona uma linha à tabela do Excel e publica uma confirmação no canal.
Essa arquitetura não elimina totalmente a interação manual, mas automatiza as etapas mais demoradas: leitura, consolidação, classificação e preenchimento de múltiplos campos.

## Fluxo da solução
```mermaid
flowchart LR
    A[Incidente relatado no chat corporativo] --> B[Captura de tela da conversa]
    B --> C[Envio da imagem ao agente multimodal]
    C --> D[Extração e classificação das informações]
    D --> E[Objeto JSON validado]
    E --> F[Colagem do JSON no Adaptive Card]
    F --> G[Power Automate analisa o JSON]
    G --> H[Inclusão de uma linha no Excel]
    H --> I[Confirmação publicada no Teams]
```

### Etapas detalhadas
1. Um incidente é relatado no grupo corporativo.
2. A pessoa responsável pelo registro captura uma imagem da conversa relevante.
3. A imagem é enviada ao agente multimodal.
4. O agente identifica e classifica as informações disponíveis, sem completar dados ausentes.
5. O agente retorna um JSON compatível com `JSON.parse()` e com a ação **Analisar JSON** do Power Automate.
6. O JSON é revisado e copiado para um Adaptive Card disponibilizado em outro canal do Teams.
7. O Power Automate processa o conteúdo e adiciona uma nova linha à tabela do Excel.
8. O fluxo publica uma mensagem de confirmação ou informa uma condição de tratamento.

## Demonstração
As imagens apresentam uma reprodução anonimizada do fluxo do **Log Booster**, utilizando exclusivamente dados fictícios.

### Conversa de origem
assets/teams-chat-demo.png

### Extração e geração do JSON
assets/log-booster-demo.png

### Envio pelo Microsoft Teams
assets/teams-responsive-card-demo.png

### Processamento da automação
assets/power-automate-flow-demo.png

> Nenhuma das imagens contém dados corporativos reais.

## Comparação do processo
| Etapa | Processo manual | Processo semiautomatizado |
|---|---|---|
| Leitura da conversa | Manual | Agente multimodal |
| Consolidação cronológica | Manual | Agente multimodal |
| Classificação dos campos | Manual | Agente multimodal |
| Geração do registro | Digitação campo a campo | JSON estruturado |
| Inserção no Excel | Manual | Power Automate |
| Validação final | Humana | Humana, antes do envio |

## Resultado obtido
Antes da solução, o registro dos incidentes consumia aproximadamente **30 a 60 minutos por dia**, dependendo do volume e da complexidade das conversas.
Com o fluxo semiautomatizado, o tempo diário estimado caiu para cerca de **5 minutos**. Isso representa:
- redução aproximada de **83% a 92%** no tempo gasto;
- economia estimada de **25 a 55 minutos por dia**;
- economia projetada de aproximadamente **8 a 18 horas por mês**, considerando 20 dias úteis;
- maior padronização dos registros;
- menor risco de esquecer campos;
- histórico operacional mais consistente;
- processo mais simples para consultas e análises posteriores.
Os percentuais e projeções são estimativas baseadas nos tempos observados durante o uso profissional da solução e podem variar conforme o volume diário de incidentes.

## Exemplo de saída
O exemplo abaixo utiliza dados totalmente fictícios:
```json
{
  "solicitante": "Colaborador A",
  "titulo": "Dashboard Operacional com dados desatualizados",
  "descricao_demanda": "O dashboard apresenta informações anteriores ao último processamento esperado.",
  "natureza_atendimento": "Incident Handling",
  "tipo_solicitacao": "Dados desatualizados",
  "complexidade": "M - Medium",
  "canal_entrada": "Chat corporativo",
  "categoria_valor": "Correção / Continuidade Operacional",
  "impacto": "Médio",
  "urgencia": "Alta",
  "prioridade": "Alta",
  "responsavel": "Colaborador B",
  "trilho": "Data Analytics",
  "data_entrada": "10/03/2026 09:15",
  "data_triagem": "10/03/2026 09:22",
  "data_pronto_execucao": "10/03/2026 09:22",
  "data_inicio_execucao": "10/03/2026 09:25",
  "data_conclusao": "10/03/2026 09:48",
  "data_prevista": "10/03/2026 09:48",
  "sprint": "Extra",
  "status": "Concluído",
  "diario_de_bordo": "[10/03/2026 09:15] Colaborador A: O dashboard está desatualizado.\n[10/03/2026 09:22] Colaborador B: Análise iniciada.\n[10/03/2026 09:48] Colaborador B: Processamento concluído e dados normalizados.",
  "sistema_produto": "BI - Dashboard Operacional",
  "sintoma_reportado": "Dados desatualizados",
  "causa_raiz": "O pipeline diário não concluiu o processamento."
}
```

## Tecnologias e conceitos aplicados
- **Agente multimodal:** interpretação de texto presente em capturas de tela.
- **Prompt engineering:** regras de classificação, normalização e serialização.
- **JSON / RFC 8259:** saída estruturada e interoperável.
- **Microsoft Teams:** origem dos relatos e interface de interação com o fluxo.
- **Adaptive Cards:** entrada controlada do JSON.
- **Power Automate:** análise do JSON, condições, integração e mensagens de retorno.
- **Microsoft Excel:** armazenamento estruturado dos registros.
- **Human-in-the-loop:** revisão humana antes da persistência dos dados.

## Decisões de arquitetura

### Por que a solução é semiautomatizada?
A implementação foi adaptada às licenças e aos recursos disponíveis no ambiente profissional. Sem acesso aos conectores, APIs ou componentes necessários para capturar e processar todas as mensagens automaticamente, foi mantida uma etapa manual curta entre o agente e o Power Automate.
A decisão priorizou um ganho real e imediato em vez de aguardar uma arquitetura ideal. O resultado foi um **MVP funcional**, de baixo custo e aderente às restrições do ambiente.

### Por que utilizar JSON?
O JSON cria um contrato claro entre o agente e a automação. Cada informação possui uma chave definida, o que facilita:
- validação pelo Power Automate;
- mapeamento para as colunas do Excel;
- tratamento de valores ausentes com `null`;
- evolução futura para banco de dados ou API;
- auditoria da resposta antes do registro.

### Por que manter a validação humana?
Capturas de tela podem conter mensagens incompletas, nomes truncados, horários ausentes e contextos ambíguos. A revisão humana reduz o risco de registrar classificações incorretas e evita que a IA seja tratada como fonte definitiva.

## Limitações
- A captura de tela e a transferência do JSON ainda são manuais.
- A qualidade da extração depende da resolução e do conteúdo visível na imagem.
- Mensagens fora da captura não podem ser consideradas.
- O agente pode interpretar incorretamente conversas ambíguas.
- O Excel atende ao MVP, mas possui limitações para concorrência, auditoria e crescimento de volume.
- O processo exige revisão humana antes da gravação.

## Estrutura do repositório
```text
log-booster/
├── README.md
├── prompt/
│   └── agent-prompt.txt
└── assets/
    ├── teams-responsive-card-demo.png
    └── power-automate-flow-demo.png
    └── log-booster-demo.png
    └── teams-chat-demo.png
```

## Aprendizados
O projeto demonstra como uma automação parcial pode gerar valor mesmo quando não existem recursos para implementar uma integração ponta a ponta. A combinação de IA multimodal, saída estruturada e ferramentas low-code transformou uma atividade repetitiva em um fluxo rápido, padronizado e auditável.
Além do ganho de produtividade, a implementação envolveu definição de regras de negócio, desenho de contrato JSON, tratamento de dados ausentes, validação de serialização, integração entre ferramentas e cuidados com privacidade.

## Aviso
Este repositório é uma demonstração técnica independente e anonimizada. A publicação não representa a empresa em que a solução original foi utilizada e não contém dados, ativos ou código proprietário da organização.