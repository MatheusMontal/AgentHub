# AgentHub

Controle seus agentes de IA pelo painel USB. O instalador já inclui as dependências do aplicativo. Não é necessário instalar o Python.

## Baixar

- **[Windows 10/11 x64 • AgentHub-Setup.exe](https://github.com/MatheusMontal/AgentHub/releases/latest/download/AgentHub-Setup.exe)**
- **[Mac com Apple Silicon • AgentHub-Setup.pkg](https://github.com/MatheusMontal/AgentHub/releases/latest/download/AgentHub-Setup.pkg)**

[Verificação SHA-256](https://github.com/MatheusMontal/AgentHub/releases/latest/download/SHA256SUMS.txt) · [Versões](https://github.com/MatheusMontal/AgentHub/releases)

## Primeira conexão

1. Conecte o painel com um cabo USB de dados. Se leu o QR Code no celular, abra **github.com/MatheusMontal/AgentHub** no computador.
2. Abra o instalador correspondente ao seu sistema. Esta distribuição de teste não possui assinatura de editor nem notarização. Verifique a procedência e respeite as políticas de segurança do computador.
3. Abra **AgentHub** no menu Iniciar ou em Aplicativos caso a janela não apareça. Confirme se o identificador corresponde ao da sua placa.
4. Selecione as integrações e se deseja iniciar com o computador. Deixe as decisões desmarcadas para usar somente leitura. Confirme a configuração. No Codex, revise os hooks em Ajustes ou use `/hooks`.
5. A partir do firmware 3.0, toque em **Autorizar** no canto superior do painel. Confira o computador e segure o botão de autorização em um registro livre.
6. Inicie uma nova conversa. Com o serviço ativo, o painel volta a se conectar automaticamente.

O painel usa USB–serial. Se o sistema não detectar a porta, confira o cabo e o suporte do sistema à ponte CH340. O software dos agentes e as contas de acesso são configurados separadamente. O Mac precisa de processador Apple Silicon e macOS 14.4 ou superior, sujeito à compatibilidade das bibliotecas.

## Personalizar e atualizar

No Desktop, abra **Meu AgentHub** para escolher widgets, cor, mascote, avisos e tempos de repouso e bloqueio. Na placa, abra **Central → Meu painel** para configurar o PIN, revogar computadores e ver conquistas. Em Atividade, abra Decisões para ver os quatro últimos resultados recebidos.

A consulta ao GitHub é opcional. Se ativada, o Desktop procura versões ao conectar e a cada seis horas. Em **Atualizações**, mantenha o botão pressionado para baixar uma versão verificada. O instalador do Desktop pede confirmação no sistema. No Windows, feche o app e pare o serviço antes de substituir arquivos em uso. Para o firmware, use somente a placa ESP32-4848S040C_I 16 MB com o AgentHub 3 instalado. Mantenha a USB conectada até o painel reiniciar. O arquivo BIN é somente a aplicação e não deve ser gravado no endereço zero.

## Supervisão de ferramentas

Em **Integrações**, selecione o modo de cada IA, clique em **Aplicar** e abra uma nova conversa. Em **Minhas IAs**, o ESP mostra a configuração local. O indicador não comprova que a ferramenta carregou o hook ou que a conta está autenticada.

- **Monitoramento** acompanha os eventos disponíveis.
- **Decisões no painel** responde aos pedidos de permissão enviados pelo Claude Code e pelo Codex.
- **Supervisão · comandos e edições** usa [BeforeTool no Gemini CLI](https://geminicli.com/docs/hooks/reference/#beforetool) e [PreToolUse no Antigravity](https://antigravity.google/docs/hooks/). O AgentHub revisa comandos de terminal e ferramentas reconhecidas de gravação, substituição e edição. Leituras diretas permanecem em monitoramento. Um comando de terminal usado apenas para leitura também passa por revisão. Ferramentas com nomes desconhecidos, inclusive integrações MCP, podem ficar de fora.
- **Supervisão · todas as ferramentas** revisa também as leituras e as demais chamadas que a integração enviar ao hook.

No ESP, confira a pasta, os argumentos e as alterações propostas. **Continuar** libera a etapa de supervisão e preserva as verificações da própria IA. **Bloquear** devolve uma negativa. Mantenha o botão de confirmação pressionado. A liberação exige chegar à última página.

Se o hook estiver funcionando, ele devolve uma negativa quando o serviço ou painel estiver indisponível, o pedido não couber na revisão ou a decisão não chegar em 30 segundos. Uma falha que impeça a execução do hook pode deixar uma ação passar. A supervisão não substitui as proteções do sistema. Para trabalhar sem o ESP, volte a **Monitoramento**, aplique e abra outra conversa.

Para testar sem alterar arquivos, peça à IA que execute apenas o comando de terminal `echo teste-agenthub`. Confira o texto no painel e escolha **Bloquear**. Verifique se o terminal da IA informa a recusa. Repita com **Continuar** para testar o outro caminho.

## Atalhos personalizados

No Desktop, abra **Personalizar atalhos da placa**. Escolha Trabalho, Estudos, Desenvolvimento ou Lazer. Os atalhos da versão anterior aparecem em Trabalho enquanto você não salvar os perfis pela primeira vez.

1. Selecione **+ Novo atalho** e **+ Ação**. Escolha aplicativo, pasta, arquivo, site, terminal, agente, comando ou webhook do n8n.
2. Para abrir um agente no projeto certo, selecione **Agente de IA** e a pasta de trabalho. Para executar testes, use **Comando**, informe o programa e os argumentos, por exemplo `npm test`, e escolha a pasta do projeto. Use caminhos completos se o serviço não localizar o programa. O campo não interpreta pipes ou redirecionamentos de shell.
3. Escolha nome, ícone e cor. Para iniciar várias ações pelo mesmo botão, adicione até oito e arraste para ordenar. Os aplicativos recebem o pedido de abertura em sequência, sem esperar o encerramento de cada processo.
4. **Testar** pede confirmação e executa as ações de verdade no computador, inclusive comandos e automações. Use apenas destinos que você conhece. O teste não altera o perfil salvo.
5. Toque em **Aplicar**, arraste os atalhos para reordenar e clique em **Salvar perfis**. Cada grupo de seis forma uma página, com até oito páginas por perfil.

Na placa, abra **Central → Atalhos**. Toque no perfil para passar ao seguinte. Deslize para o lado ou toque no número da página para navegar. Toque no atalho e mantenha a confirmação pressionada. Se solicitado, digite o PIN criado em **Central → Meu painel → Segurança**.

Comandos, webhooks e arquivos identificados como executáveis exigem PIN no painel. Você pode marcar outros atalhos para exigir PIN. O PIN protege a interação local na tela. A conexão serial continua identificada por ID, sem autenticação criptográfica.

O n8n recebe um POST com JSON vazio. Use um webhook HTTPS ou HTTP em localhost. As URLs, os comandos e os caminhos são guardados no arquivo local shortcuts.json na pasta de dados do AgentHub, sem criptografia adicional. Evite credenciais nos comandos e mantenha o arquivo privado. A placa recebe somente os rótulos e a apresentação dos atalhos. A mensagem de envio confirma o disparo, sem garantir a conclusão de um processo ou fluxo.

## Privacidade

O controlador usa comunicação local e não envia prompts a um serviço de monitoramento. Os pedidos podem mostrar argumentos sensíveis na tela. Ative o controle apenas em equipamentos de confiança. O pareamento identifica a placa por ID, sem autenticação criptográfica. O histórico é local. Apenas os dados fornecidos pelas integrações podem ser exibidos.

Para desativar, selecione Desativado e Aplicar nas integrações configuradas, depois Parar e desativar login. No Windows, o aplicativo fica em `%LOCALAPPDATA%\Programs\AgentHub`. No Mac fica em `/Applications/AgentHub.app`.

## Componentes

Python, PySide6 e Qt, PySerial e psutil. Bibliotecas Qt distribuídas dinamicamente. Consulte [Python](https://docs.python.org/3/license.html), [Qt for Python](https://doc.qt.io/qtforpython-6/licenses.html), [código-fonte de Qt](https://download.qt.io/archive/qt/), [PySerial](https://github.com/pyserial/pyserial) e [psutil](https://github.com/giampaolo/psutil).
