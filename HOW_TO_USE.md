# Sinalis 0.20.0

[Português brasileiro](#português-brasileiro) · [English](#english) · [Español](#español)

## Português brasileiro

No topo da janela, escolha **Português** ao lado de **Sobre** e reabra o aplicativo. **Ctrl+1** a **Ctrl+5** alternam entre as cinco abas.

### Medir uma onda sem equipamento

1. Abra **Aquisição** com **Ctrl+5**. No painel **Osciloscópio**, escolha **Simulador** em **Conexão**. Confira o aviso de simulação local antes de continuar.
2. Escolha **CH1** e **Tela**. Clique em **Capturar**. O gráfico mostra uma senoide.
3. Mude para **CH2** e **Memória (RAW)**. Deixe a quantidade em branco e clique em **Capturar**. O gráfico agora mostra pulsos. Na simulação completa de 20.000 pontos, a corrente varia de 0 a 0,1 A.
4. Clique em **Amostras…** para ler os valores originais. Em **Usar uma cópia do canal exibido**, escolha **Filtro** para experimentar o processamento sem alterar a captura.
5. Escolha um filtro adequado ao sinal e clique em **Aplicar filtro**. A curva violeta representa a entrada e a azul, a saída. Compare os picos antes de exportar o resultado.

**Se o gráfico ficar vazio**, confirme **Simulador**, volte para **Tela** e capture novamente. Mudar o canal não dispara a leitura. Para conservar os dados, use **Exportar sinal…**.

Ao fechar uma sessão alterada, **Cancelar** mantém as edições. **Descartar alterações** encerra a sessão sem salvar o rascunho. Veja também o [guia de análise](USO.md) e os [exemplos com critérios de aprovação](EXEMPLOS.md).

### Medir, testar e guardar

1. Use **Sessão → Exemplos guiados** e escolha o exemplo de nove etapas. Em **Validação**, avalie o modelo. O pico simulado é 4 mm no ponto 5. Reduza o limite superior para 3,5 mm e repita a avaliação para ver a falha.
2. Abra o exemplo da senoide em **Caracterização** para conferir a frequência de 100 Hz. Em **Laboratório**, gere uma onda ou use uma cópia da captura para experimentar ruído.
3. Salve uma sessão `.sinalis` antes de alterar critérios. Exporte um relatório HTML ou PDF para compartilhar a leitura. Guarde a sessão para continuar a análise depois.

O idioma do aplicativo preserva o conteúdo digitado e o formato dos arquivos. Os nomes de campos e resultados lidos por outras ferramentas continuam estáveis. Para testar sem alterar sua preferência, inicie o programa com `SINALIS_LANG=es sinalis` no Linux. Use `pt-BR`, `en` ou `es`.

## English

Choose **English** in the language menu next to **Sobre**, save your work and reopen Sinalis. **Ctrl+1** through **Ctrl+5** switch between tabs.

### Measure a waveform without a device

1. Press **Ctrl+5** to open **Acquisition**. Choose **Simulator** under **Connection** in the oscilloscope panel. Check the local simulation message. The language selector changes the acquisition panel.
2. Select **CH1** and screen mode, then click **Capture**. The plot shows a sine wave.
3. Switch to **CH2** and memory mode (RAW). Leave the sample count empty and click **Capture** again. The plot now shows pulses. In the full simulated record of 20,000 points the current ranges from 0 to 0.1 A.
4. Open the sample table to inspect the original values. Send a copy of the displayed channel to **Filter** to process it separately.
5. Choose a filter and click **Apply filter**. Violet shows the original input and blue shows the output. Compare the peaks before exporting.

**If the chart stays empty**, check that simulation is selected, return to screen mode and capture again. Changing channels alone does not start a capture. Use **Export signal…** to keep the data.

If you close a modified session, **Cancel** keeps your edits open. **Discard changes** closes without saving the draft.

### Measure, test and save

1. Open the nine-step lesson under **Session → Guided examples**. In **Validation**, evaluate the model. The simulated peak is 4 mm at point 5. Lower the upper limit to 3.5 mm and evaluate again to inspect the failure.
2. Open the sine-wave lesson in **Characterization** and check its 100 Hz frequency. Use **Laboratory** to create a waveform or add noise to a copy.
3. Save a `.sinalis` session before changing the criteria. Export a PDF or HTML report to share your results. Keep the session file to continue working.

Changing languages preserves user text, file keys and machine-readable results. For a single session on Linux, run `SINALIS_LANG=en sinalis`. Accepted codes are `pt-BR`, `en` and `es`.

## Español

Elige **Español** junto a **Sobre**, guarda el trabajo y vuelve a abrir Sinalis. **Ctrl+1** a **Ctrl+5** cambian de pestaña.

### Medir una onda sin conectar un equipo

1. Pulsa **Ctrl+5** para abrir **Adquisición**. En el panel del osciloscopio, elige **Simulador** en **Conexión**. Comprueba el aviso de simulación local. Puedes cambiar el idioma de este panel con el selector superior.
2. Selecciona **CH1** y el modo de pantalla. Pulsa **Capturar**. Verás una onda senoidal.
3. Cambia a **CH2** y al modo de memoria (RAW). Deja en blanco la cantidad de muestras y pulsa **Capturar**. Verás un tren de pulsos. En el registro simulado completo de 20.000 puntos, la corriente varía de 0 a 0,1 A.
4. Abre la tabla de muestras para consultar los valores originales. Envía una copia del canal visible a **Filtro** para analizarla por separado.
5. Elige un filtro y pulsa **Aplicar filtro**. La curva violeta representa la entrada y la azul, la salida. Compara los picos antes de exportar el resultado.

**Si el gráfico está vacío**, comprueba que esté seleccionado el simulador, vuelve al modo de pantalla y repite la captura. Cambiar de canal no inicia la lectura. Usa **Exportar señal…** para conservar los datos.

Al cerrar una sesión con cambios, **Cancelar** conserva la edición. **Descartar cambios** cierra sin guardar el borrador.

### Medir, probar y guardar

1. En **Sesión → Ejemplos guiados**, abre el ejemplo de nueve etapas. Evalúa el modelo en **Validación**. El pico simulado es de 4 mm en el punto 5. Reduce el límite superior a 3,5 mm y repite la evaluación para investigar el fallo.
2. Abre el ejemplo de la onda senoidal en **Caracterización** y comprueba que la frecuencia sea de 100 Hz. Usa **Laboratorio** para generar una onda o añadir ruido a una copia.
3. Guarda una sesión `.sinalis` antes de modificar los criterios. Exporta un informe en PDF o HTML para compartir los resultados. Conserva la sesión para continuar el análisis.

El idioma no modifica los textos del usuario, las claves de los archivos ni los resultados que leen otros programas. Para una sola sesión en Linux, ejecuta `SINALIS_LANG=es sinalis`. Se admiten `pt-BR`, `en` y `es`.
