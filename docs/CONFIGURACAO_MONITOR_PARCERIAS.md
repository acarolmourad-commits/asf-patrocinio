# Configuração do monitor de respostas de parceria

O workflow `ASF — Monitor de Respostas de Parceria` consulta o Gmail por meio da API Composio para identificar respostas a leads da ASF, classificar a intenção e gerar rascunhos de acompanhamento.

## Configuração obrigatória

No repositório **acarolmourad-commits/asf-patrocinio**:

1. Acesse **Settings → Secrets and variables → Actions → Secrets**.
2. Crie o secret `COMPOSIO_API_KEY` com a chave de API da integração Composio autorizada para este projeto.
3. Não coloque a chave em arquivos, commits, logs, issues ou mensagens públicas.

## Variáveis opcionais

Em **Settings → Secrets and variables → Actions → Variables**:

- `COMPOSIO_USER_ID`: identificador de usuário Composio. Se ausente, o workflow usa `default`.
- `AUTO_SEND`: deve permanecer `false` para criar rascunhos sem enviar mensagens automaticamente. Só alterar para `true` após uma decisão explícita e uma validação dos modelos de resposta.

## Comportamento seguro

- O workflow executa um preflight e verifica apenas se o secret está presente; o valor nunca é impresso.
- Sem `COMPOSIO_API_KEY`, o job de monitoramento é ignorado e o resumo da execução registra a configuração pendente.
- Com a integração configurada, o monitor processa respostas e persiste o estado de deduplicação.
- O modo padrão não envia e-mails automaticamente.

## Verificação

Após cadastrar o secret, execute manualmente **Actions → ASF — Monitor de Respostas de Parceria → Run workflow** e confira o resumo, os rascunhos gerados e o arquivo `data/relatorio.json`.
