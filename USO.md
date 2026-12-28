# Guia de uso do Sinalis 0.20.0

No cabeçalho, escolha o idioma ao lado de **Sobre**. Salve seu trabalho antes de fechar. A escolha é aplicada ao reabrir o programa. O [guia de primeira utilização](HOW_TO_USE.md) está disponível em português, inglês e espanhol.

## Experimentar o osciloscópio sem equipamento

1. Na aba **Aquisição** (Ctrl+5), no painel **Osciloscópio**, mude **Conexão** para **Simulador**.
2. Selecione o canal 1 e use **Identificar**. Confira a indicação de simulação.
3. Use **Capturar** para examinar o sinal de exemplo. Os valores são fictícios.

A integração física com o DHO802 é experimental. A leitura da memória exige
que a aquisição já esteja parada (STOP) no aparelho. Para verificar os cálculos,
use o simulador ou importe uma captura conhecida. O suporte ao equipamento
real e a execução no Windows ainda aguardam validação nativa.

O Sinalis analisa arquivos locais. Uma tela de pelo menos 1024 × 660 permite
usar a interface; 1280 × 900 oferece mais espaço para gráficos e critérios.

## Começar por uma captura

1. Clique em **Abrir sinal…** e escolha um JSON, CSV, TSV ou TXT numérico.
2. Se o arquivo contiver vários conjuntos possíveis, confira a prévia e escolha
   o sinal correto. Uma recuperação de arquivo defeituoso exige confirmação.
3. Em **Caracterização**, confira os pontos, as unidades e os metadados.
4. Em **Validação**, configure ou carregue o modelo que representa seu ensaio.
5. Clique em **Avaliar modelo** e confira os resultados e suas justificativas.

O sinal que acompanha a abertura do programa é um exemplo. Os limites dos
modelos de demonstração são fictícios. Para ler uma amostra, aponte para a curva. A caixa mostra o ponto, X e Y com suas unidades.

Clique em **Eixos…** ou no rótulo de um eixo para escolher uma unidade ou digitar a sua. A alteração identifica as amostras na escala em que foram registradas. Por exemplo, se X contém 250 e esse número representa milissegundos, escolha **ms**. O valor continuará sendo 250. O modelo de validação mantém suas próprias unidades exigidas.

No cabeçalho, **Tema escuro** alterna as cores. A preferência é mantida na próxima abertura. Os menus **Sessão**, **Analisar** e **Exportar** ficam acima das cinco abas.

## Selecionar os canais do instrumento

Ao abrir uma tabela CSV ou TSV, confira **Primeira linha contém os nomes das
colunas**. Selecione **Coordenada X**, **Grandeza Y**, o tipo de captura e as
unidades. Para medir por etapas, você pode usar a posição da amostra como X.
Para medir tempos, escolha a coluna de tempo em ordem crescente.

Por exemplo, numa tabela com as colunas `Tempo (ms)`, `CH1 (V)` e `CH2 (mA)`,
selecione o tempo como X e CH2 como Y para analisar a corrente. Escolha
**Tempo**, informe `ms` e `mA` e confira a prévia. Se o arquivo mudar e os
dados da prévia divergirem, abra-o de novo para conferir a seleção.

Para repetir essa escolha, marque **Guardar esta configuração para o
instrumento**, dê um nome e clique em **Importar captura**. A configuração fica
neste computador. O programa identifica as colunas pelos nomes, mesmo quando
a ordem muda. Use cabeçalhos distintos e preenchidos para ativar a seleção
automática.

## Modelo e sessão

**Salvar modelo…** guarda os critérios em `TEST_nome.json`. É útil para aplicar
as mesmas exigências a outras capturas. Alterações do modelo precisam ser
avaliadas ou salvas antes de exportar um resultado atualizado.

**Sessão → Salvar sessão…** guarda o trabalho completo em `.sinalis`: sinais,
modelo, estado dos filtros, configurações, observações, campos em edição e
visualização. Campos numéricos ainda incompletos podem ser guardados sem
aplicá-los. Ao retomar, a sessão utiliza os dados que contém; não abre
automaticamente os caminhos históricos registrados nela.

O asterisco no título indica alterações ainda não guardadas na sessão. Ao
fechar ou abrir outra sessão, você pode salvar, descartar ou cancelar a ação.
Cancelar a escolha do arquivo de salvamento também cancela a substituição.

Salvar um modelo ou exportar um sinal não substitui salvar a sessão. Mantenha
cópias de segurança dos arquivos importantes.

## Entender a avaliação

- **Aprovado:** os dados atenderam aos critérios configurados.
- **Reprovado:** pelo menos uma exigência necessária falhou.
- **Inconclusivo:** algum dado ou condição impediu a conclusão; leia o motivo.
- **Sem critérios:** nenhum requisito de aprovação foi ativado.

Em **Todos passarem**, cada regra ativa é necessária. Em **Pelo menos um
passar**, basta uma. Em **Parcial**, todas as regras do mesmo conjunto precisam
passar; basta um conjunto completo aprovado.

Mostrar a curva de Lagrange não ativa sua validação. Nós utilizados na
construção da curva não constituem uma comparação independente. Envelope e
critérios de Lagrange habilitados acrescentam suas próprias exigências.

### Localizar uma falha

Quando uma falha corresponde a uma amostra, clique em **Ver falha no gráfico**.
Use **Anterior** e **Próxima** para percorrer as ocorrências em ordem de ponto.
Confira o valor, o limite e o desvio. Clique em **Fechar inspeção** para voltar
a marcar o gráfico. Uma média fora da faixa, por exemplo, diz respeito ao
conjunto da captura e não identifica um ponto isolado.

### Validar uma forma de onda

Para testar o período, informe os limites em segundos. Para 100 Hz com período
aceitável de 9,5 a 10,5 ms, os limites de período são `0.0095` e `0.0105`.
Frequência usa Hz e ciclo de trabalho usa porcentagem. Subida e descida usam
segundos e os níveis de 10% e 90% da amplitude da captura. Essas regras exigem
amostragem regular e unidade de tempo reconhecida. Se faltarem transições
para a medida, o critério fica inconclusivo.

Para repetir uma condição em dois pontos, use **Editar → Ações → Duplicar
critério**. Dê nomes diferentes às regras e ajuste os índices de cada uma.

## Medir um trecho do gráfico

1. Em **Validação** ou **Caracterização**, dê um duplo clique no ponto A e outro no ponto B.
2. Abra **Medir A/B…**. ΔX e ΔY são as diferenças de B em relação a A. Mínimo, máximo, média e RMS incluem os dois pontos.
3. Dê um nome ao trecho e clique em **Salvar trecho A/B**. Para encontrá-lo depois, selecione-o na lista e use **Ver no gráfico**.
4. Salve a sessão para conservar os trechos com a captura. As medições também aparecem nos relatórios JSON, HTML e PDF.

## Comparar e medir

**Analisar → Comparar capturas…** recebe uma referência e informa erros e diferenças.
Escolha entre coordenadas exatas e interpolação linear explícita. O programa
confere domínios e unidades; não extrapola a referência nem converte unidades
automaticamente. Correlação pode ficar indisponível para sinais constantes.

**Analisar → Medir características…** localiza picos e, quando há base temporal regular
e transições suficientes, calcula período, frequência, duty e tempos de
subida/descida. O overshoot exige níveis de referência manuais. Um resultado
indisponível não é substituído por zero nem se torna um critério de aprovação
automaticamente.

## Gerar e filtrar

Em **Laboratório**, configure a forma de onda, quantidade/duração, frequência e
níveis antes de gerar. Ruído com semente fixa permite repetir o experimento.
Escolha a **Unidade de Y** do sinal. A base do gerador é em segundos.

Para simular defeitos, marque **Adicionar perturbações controladas**. Ative **Trechos constantes** ou **Falhas pontuais** e informe a primeira ocorrência. Em **Editar lista…**, preencha outra ocorrência e clique em **Adicionar**. Para corrigir uma entrada, selecione-a na lista, altere os campos e clique em **Atualizar seleção**. **Remover** exclui a entrada selecionada. Confirme em **Aplicar lista** e clique em **Gerar e visualizar**.

Os pontos começam em P1 e os extremos dos trechos são inclusivos. Se dois trechos se sobrepõem, prevalece o último da lista. Em seguida, o gerador soma as falhas. Dois ajustes no mesmo ponto se acumulam. A sessão guarda as duas listas.

Use **Enviar para Validação** para analisar a prévia ou, na aba **Filtro**, escolha a entrada do Laboratório.

Em **Filtro**, confira a amostragem, escolha o processamento e compare a entrada
com a saída. A entrada preservada aparece em violeta e a saída em azul.
As sugestões são estimativas. Características úteis também podem ser
suavizadas. Um processamento demorado permite navegar por outras abas; aguarde
sua conclusão antes de substituir a sessão.

**Cadeia de filtros…** permite organizar até 16 etapas, desativar ou reordenar
filtros e experimentar uma parte da cadeia. Cada execução começa pela entrada.

## Lotes e exportações

**Avaliar pasta…** aplica um modelo ou procura os `TEST_` correspondentes às
capturas selecionadas. O processamento não percorre subpastas nem segue links
de arquivos. Confira o resumo CSV: ele distingue avaliações, arquivos
existentes, erros e cancelamento.

Para CSV ou TSV de um instrumento, selecione a configuração em **Colunas dos
arquivos CSV** antes de iniciar o lote. Ao terminar, clique em **Comparar
resultados…**. Clique no título de um critério para ordenar pela margem até
o limite mais próximo. Uma margem negativa indica quanto a medida excedeu a
faixa. Se a margem for zero, confira se o limite aceita igualdade. Selecione
uma linha e clique em **Abrir captura e modelo** para examinar o sinal.

No lote, `ensaio.csv` gera `EVAL_ensaio.csv.json`. O nome inclui a extensão da
captura para distinguir arquivos como `ensaio.csv` e `ensaio.json`.

No fluxo de arquivos, `ensaio.json` corresponde a `TEST_ensaio.json` e produz
`EVAL_ensaio.json`. Os originais são preservados; um relatório existente exige
uma decisão de sobrescrita.

**Exportar sinal…** guarda todas as amostras em JSON, CSV ou TXT, com metadados.
O zoom não reduz essa exportação. CSV/TXT utilizam ponto decimal e um cabeçalho
de metadados que o Sinalis consegue reimportar.

**Exportar** oferece PNG, SVG, PDF e HTML. PNG representa o gráfico
visível; os relatórios utilizam os dados completos da avaliação. PDF inclui a
configuração no anexo `configuracao.json`; HTML apresenta a configuração no
próprio documento. Há também exportação CSV para espectro, picos e diferenças.

## Atalhos

| Tecla | Ação |
|---|---|
| Ctrl+1 a Ctrl+5 | Validação, Caracterização, Laboratório, Filtro e Aquisição |
| Ctrl+O | Abrir sinal |
| Ctrl+Shift+O | Abrir sessão |
| Ctrl+Shift+S | Salvar sessão |
| Ctrl+S | Salvar modelo em Validação, configuração em Filtro ou sessão nas outras abas |
| Ctrl+Enter | Avaliar, gerar ou aplicar filtro na aba correspondente |
| Tab / Shift+Tab | Percorrer os controles |
| F1 | Ajuda do campo em foco; guia quando não há ajuda contextual |
| Espaço / Enter no ícone (?) | Mostrar a explicação |
| Esc na janela principal | Dispensar ajuda |
| Ctrl+Q | Fechar, verificando alterações da sessão |

O menu **Sessão → Ajuda e atalhos…** oferece o guia dentro do aplicativo.

## Quando um resultado parecer estranho

Confira primeiro o arquivo escolhido, unidades, taxa de amostragem, critérios
ativos e avisos de recuperação. Considere a quantidade de amostras disponível:
poucos pontos não permitem inferir o movimento entre eles.

Para relatar um problema, informe versão, sistema, passos e resultado esperado.
Compartilhe somente exemplos que possam se tornar públicos. O Sinalis não
substitui calibração, ensaios físicos ou validação técnica independente.

## Recuperação e histórico de edição

Em **Sessão → Recuperação automática…**, ative a opção para guardar uma cópia
local a cada 30 segundos de alterações. Ela começa desativada e não substitui
salvar sua sessão ou fazer backup. Após uma falha, o aplicativo oferece recuperar,
descartar ou manter a cópia para depois. Recuperar produz trabalho ainda não
salvo; escolha um arquivo permanente com **Salvar sessão**.

Use **Sessão → Desfazer edição do modelo/filtro** e **Refazer edição do
modelo/filtro**, ou Ctrl+Alt+Z/Ctrl+Alt+Shift+Z. O histórico guarda configurações e
campos, incluindo textos numéricos incompletos, sem duplicar as capturas. Ele não
persiste ao fechar o aplicativo; uma sessão carregada inicia novo histórico.
Dentro de campos de texto, Ctrl+Z mantém o desfazer de texto habitual.

Os dois exercícios ficam em **Sessão → Exemplos guiados…**.
[Passo a passo dos exemplos](EXEMPLOS.md) · [Formatos e pasta de recuperação](COMPATIBILIDADE.md)
