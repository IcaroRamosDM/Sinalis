# Histórico do Sinalis

## 0.20.0

O menu de idioma ao lado de **Sobre** permite usar o Sinalis em português brasileiro, inglês ou espanhol. Salve a sessão e reabra o aplicativo para aplicar a escolha. O seletor do osciloscópio continua disponível para o painel de aquisição.

Choose **English** in the top bar, save your work and reopen Sinalis. All five tabs, dialogs, help and reports use the selected language.

Selecciona **Español** en la barra superior, guarda tu trabajo y vuelve a abrir Sinalis. Las cinco pestañas, los diálogos, la ayuda y los informes usan el idioma elegido.

## 0.19.1

- A aba Aquisição reúne captura simulada e leitura do osciloscópio com o atalho Ctrl+5.
- As cinco abas e os diálogos de confirmação usam os temas claro e escuro.
- A comparação no Filtro distingue a entrada violeta da saída azul.
- No Linux, o encerramento libera as fontes e os ícones antes de fechar a conexão gráfica.

## 0.19.0

Em **Osciloscópio**, escolha **Simulador** na lista de conexões para explorar
uma captura sem ligar um equipamento. A versão inclui suporte experimental ao
Rigol DHO802 por USB e rede. A verificação usou simulação. A operação em
equipamento físico e a execução nativa no Windows ainda precisam de validação.

## 0.18.0

- **Ver falha no gráfico** leva ao ponto que violou um limite. Os controles de inspeção percorrem as ocorrências na ordem das amostras.
- **Medir A/B…** mostra diferenças, extremos, média e RMS. Os trechos com nome ficam na sessão e suas medidas entram nos relatórios.
- A importação de CSV e TSV permite escolher canais e guardar a configuração de cada instrumento. O lote permite ordenar capturas por margem e abrir a captura com o modelo correspondente.
- Os modelos aceitam critérios de período, frequência, ciclo de trabalho e tempos de subida e descida. É possível duplicar um critério e ajustar a cópia.
- A medição de período e ciclo de trabalho voltou a reconhecer ciclos completos quando os dois limiares escolhidos ficam do mesmo lado de 50%. A busca de picos usa menos memória em sinais constantes e rampas.

## 0.17.0

- Os eixos X e Y aceitam unidades personalizadas. Ao apontar para uma amostra, o gráfico mostra o número do ponto e as duas coordenadas.
- Patamares e picos de uma amostra permanecem visíveis no gráfico de capturas densas e nas exportações.
- O Laboratório permite combinar vários trechos constantes e falhas pontuais. A sessão guarda cada entrada para edição posterior.
- A janela principal reúne as ferramentas nos menus Sessão, Analisar e Exportar. O tema escuro pode ser ativado no cabeçalho, e a abertura e a gravação de arquivos usam o seletor do sistema quando disponível.

## 0.16.0

- A recuperação automática pode guardar uma cópia local da sessão a cada 30 segundos. A opção fica no menu **Sessão**.
- Os editores de modelos e filtros permitem desfazer e refazer alterações, inclusive em campos ainda incompletos.
- O menu **Exemplos guiados…** inclui uma sequência de nove posições e uma senoide de 100 Hz.

A revisão 1 dos pacotes atualiza os manuais desta versão.

## 0.15.1

- Sessões portáteis em `.sinalis` guardam capturas, modelos, filtros e anotações. Ao fechar, o aplicativo oferece salvar, descartar ou continuar editando.
- Comparação entre duas capturas e medição de picos, período e tempos de subida e descida.
- Cadeias de até 16 filtros, avaliação de uma pasta de capturas e exportação de gráficos, tabelas e relatórios.
- Correções ao reabrir sessões e ao escolher um destino de gravação que já está em uso. Ajuda e atalhos disponíveis pelo teclado.

## 0.14.2

Primeira distribuição pública para Windows e Linux, com análise de sinais,
gerador de formas de onda, filtros e avaliação por critérios, envelope e
interpolação de Lagrange.
