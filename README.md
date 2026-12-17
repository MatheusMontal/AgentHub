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
5. Com o firmware 3.0, toque em **Autorizar** no canto superior do painel. Confira o computador e segure o botão de autorização em um registro livre.
6. Inicie uma nova conversa. Com o serviço ativo, o painel volta a se conectar automaticamente.

O painel usa USB–serial. Se o sistema não detectar a porta, confira o cabo e o suporte do sistema à ponte CH340. O software dos agentes e as contas de acesso são configurados separadamente. O Mac precisa de processador Apple Silicon e macOS 14.4 ou superior, sujeito à compatibilidade das bibliotecas.

## Personalizar e atualizar

No Desktop, abra **Meu AgentHub** para escolher widgets, cor, mascote, avisos e tempos de repouso e bloqueio. Na placa, abra **Central → Meu painel** para configurar o PIN, revogar computadores e ver conquistas. Em Atividade, abra Decisões para ver os quatro últimos resultados recebidos.

A consulta ao GitHub é opcional. Se ativada, o Desktop procura versões ao conectar e a cada seis horas. Em **Atualizações**, mantenha o botão pressionado para baixar uma versão verificada. O instalador do Desktop pede confirmação no sistema. No Windows, feche o app e pare o serviço antes de substituir arquivos em uso. Para o firmware, use somente a placa ESP32-4848S040C_I 16 MB com o AgentHub 3 instalado. Mantenha a USB conectada até o painel reiniciar. O arquivo BIN é somente a aplicação e não deve ser gravado no endereço zero.

## Privacidade

O controlador usa comunicação local e não envia prompts a um serviço de monitoramento. Os pedidos podem mostrar argumentos sensíveis na tela. Ative o controle apenas em equipamentos de confiança. O pareamento identifica a placa por ID, sem autenticação criptográfica. O histórico é local. Apenas os dados fornecidos pelas integrações podem ser exibidos.

Para desativar, selecione Desativado e Aplicar nas integrações configuradas, depois Parar e desativar login. No Windows, o aplicativo fica em `%LOCALAPPDATA%\Programs\AgentHub`. No Mac fica em `/Applications/AgentHub.app`.

## Componentes

Python, PySide6 e Qt, PySerial e psutil. Bibliotecas Qt distribuídas dinamicamente. Consulte [Python](https://docs.python.org/3/license.html), [Qt for Python](https://doc.qt.io/qtforpython-6/licenses.html), [código-fonte de Qt](https://download.qt.io/archive/qt/), [PySerial](https://github.com/pyserial/pyserial) e [psutil](https://github.com/giampaolo/psutil).
