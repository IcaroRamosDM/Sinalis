# Sinalis 0.19.1

[Português brasileiro](#português-brasileiro) · [English](#english) · [Español](#español)

## Português brasileiro

### Medir uma onda sem equipamento

1. Abra **Aquisição** com **Ctrl+5**. No painel **Osciloscópio**, escolha **Simulador** em **Conexão**. Confira o aviso de simulação local antes de continuar.
2. Escolha **CH1** e **Tela**. Clique em **Capturar**. O gráfico mostra uma senoide.
3. Mude para **CH2** e **Memória (RAW)**. Deixe a quantidade em branco e clique em **Capturar**. O gráfico agora mostra pulsos. Na simulação completa de 20.000 pontos, a corrente varia de 0 a 0,1 A.
4. Clique em **Amostras…** para ler os valores originais. Em **Usar uma cópia do canal exibido**, escolha **Filtro** para experimentar o processamento sem alterar a captura.
5. Escolha um filtro adequado ao sinal e clique em **Aplicar filtro**. A curva violeta representa a entrada e a azul, a saída. Compare os picos antes de exportar o resultado.

**Se o gráfico ficar vazio**, confirme **Simulador**, volte para **Tela** e capture novamente. Mudar o canal não dispara a leitura. Para conservar os dados, use **Exportar sinal…**.

Ao fechar uma sessão alterada, **Cancelar** mantém as edições. **Descartar alterações** encerra a sessão sem salvar o rascunho. Veja também o [guia de análise](USO.md) e os [exemplos com critérios de aprovação](EXEMPLOS.md).

## English

### Measure a waveform without a device

1. Press **Ctrl+5** to open **Aquisição**. Choose **Simulador** under **Conexão** in the oscilloscope panel. Check the local simulation message. The language selector changes the acquisition panel.
2. Select **CH1** and screen mode, then click **Capture**. The plot shows a sine wave.
3. Switch to **CH2** and memory mode (RAW). Leave the sample count empty and click **Capture** again. The plot now shows pulses. In the full simulated record of 20,000 points the current ranges from 0 to 0.1 A.
4. Open the sample table to inspect the original values. Send a copy of the displayed channel to **Filtro** to process it separately.
5. Choose a filter and click **Aplicar filtro**. Violet shows the original input and blue shows the output. Compare the peaks before exporting.

**If the chart stays empty**, check that simulation is selected, return to screen mode and capture again. Changing channels alone does not start a capture. Use **Exportar sinal…** to keep the data.

If you close a modified session, **Cancelar** keeps your edits open. **Descartar alterações** closes without saving the draft. The main analysis controls use Portuguese labels.

## Español

### Medir una onda sin conectar un equipo

1. Pulsa **Ctrl+5** para abrir **Aquisição**. En el panel del osciloscopio, elige **Simulador** en **Conexão**. Comprueba el aviso de simulación local. Puedes cambiar el idioma de este panel con el selector superior.
2. Selecciona **CH1** y el modo de pantalla. Pulsa **Capturar**. Verás una onda senoidal.
3. Cambia a **CH2** y al modo de memoria (RAW). Deja en blanco la cantidad de muestras y pulsa **Capturar**. Verás un tren de pulsos. En el registro simulado completo de 20.000 puntos, la corriente varía de 0 a 0,1 A.
4. Abre la tabla de muestras para consultar los valores originales. Envía una copia del canal visible a **Filtro** para analizarla por separado.
5. Elige un filtro y pulsa **Aplicar filtro**. La curva violeta representa la entrada y la azul, la salida. Compara los picos antes de exportar el resultado.

**Si el gráfico está vacío**, comprueba que esté seleccionado el simulador, vuelve al modo de pantalla y repite la captura. Cambiar de canal no inicia la lectura. Usa **Exportar sinal…** para conservar los datos.

Al cerrar una sesión con cambios, **Cancelar** conserva la edición. **Descartar alterações** cierra sin guardar el borrador. Los controles principales de análisis llevan etiquetas en portugués.
