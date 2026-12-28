<p align="center"><img src="logo.png" width="100" alt="Logo do Sinalis"></p>

# Sinalis

O Sinalis é um aplicativo de análise de sinais para Windows e Linux. Abra uma
captura em JSON, CSV, TSV ou TXT, examine a forma de onda e compare as medidas com
os limites do seu ensaio. Você pode salvar os dados, os critérios e os filtros
numa sessão para retomar o trabalho depois. A análise é feita no seu computador.

[Primeira captura](HOW_TO_USE.md) · [English](#english) · [Español](#español)

**Idioma da interface.** No cabeçalho, ao lado de **Sobre**, escolha **Português**, **English** ou **Español**. Salve o trabalho e reabra o Sinalis para aplicar a escolha às cinco abas. O seletor do osciloscópio permite mudar somente o painel de aquisição durante uma leitura simulada.

**Experimente sem equipamento.** Pressione **Ctrl+5**, selecione **Simulador** em **Conexão** e clique em **Capturar**. O canal CH1 gera uma senoide e o CH2 mostra pulsos. A imagem exibe o CH2 em modo de memória.

![Captura simulada de pulsos no canal CH2, com 20.000 pontos e valores de 0 a 0,1 A](sinalis.png)

## Download

| Sistema | Sinalis 0.20.0 |
|---|---|
| Ubuntu 24.04/26.04 e Debian 12/13 (amd64) | [Baixar instalador Linux](https://github.com/IcaroRamosDM/Sinalis/releases/download/v0.20.0/sinalis_0.20.0_amd64.deb) |
| Windows x64 | [Baixar ZIP para Windows](https://github.com/IcaroRamosDM/Sinalis/releases/download/v0.20.0/Sinalis-0.20.0-Windows-x64.zip) |

No Linux, abra um terminal na pasta do download e instale o pacote. Depois,
procure **Sinalis** no menu de aplicativos.

```sh
sudo apt install ./sinalis_0.20.0_amd64.deb
```

No Windows, extraia o ZIP inteiro e abra `Sinalis.exe` na pasta `Sinalis`.
Mantenha a pasta `examples` junto ao executável. O pacote Windows ainda aguarda
teste nativo e o executável está sem assinatura digital.

[Outras versões](https://github.com/IcaroRamosDM/Sinalis/releases) · [Hashes SHA-256 dos downloads](https://github.com/IcaroRamosDM/Sinalis/releases/download/v0.20.0/SHA256SUMS.txt)

## O que mudou na versão 0.20.0

A seleção de idioma inclui as abas, os menus, a ajuda, as mensagens e os relatórios. O idioma é uma preferência do aplicativo. Nomes de sinais, notas, unidades e valores guardados pelo usuário são preservados.

Em **Aquisição → Osciloscópio**, escolha **Simulador** na lista de conexões para explorar
uma captura sem ligar um equipamento. A versão inclui suporte experimental ao
Rigol DHO802 por USB e rede. A verificação usou simulação. A operação em
equipamento físico e a execução nativa no Windows ainda precisam de validação.

## Importar e medir

Em **Validação**, use **Ver falha no gráfico** para ir à amostra que violou
um limite. Para medir só uma parte da curva, dê um duplo clique em cada
extremidade e abra **Medir A/B…**. Você pode dar nomes aos trechos e
recuperá-los ao reabrir a sessão.

Também é possível escolher os canais de um CSV, guardar a configuração do
instrumento e ordenar as capturas de um lote pela margem até o limite de cada
critério. Veja [como investigar uma falha no exemplo de nove etapas](EXEMPLOS.md).

## Primeiro uso

Em **Sessão → Exemplos guiados…**, escolha **Medições por etapas** para avaliar
nove posições em milímetros ou **Sinal temporal e filtragem** para trabalhar
com uma senoide de 100 Hz. Para analisar seus dados, clique em **Abrir sinal…**.

- **Validação** compara a captura com as regras do modelo e mostra o resultado de cada critério.
- **Caracterização** mostra estatísticas, picos e espectro. Com uma base de tempo regular, também mede período e frequência.
- **Laboratório** gera sinais de teste e permite acrescentar ruído, pulsos e falhas pontuais.
- **Filtro** sobrepõe a entrada em violeta e a saída em azul. Você pode exportar o resultado ou encadear filtros.
- **Aquisição** permite simular uma captura e enviar uma cópia do canal para análise.

[Guia de uso e atalhos](USO.md) · [Exemplos passo a passo](EXEMPLOS.md) · [Formatos de arquivo](COMPATIBILIDADE.md) · [Histórico de versões](CHANGELOG.md)

## English

**Choose your language.** Next to **Sobre** at the top, select **English**. Save your work, close Sinalis and reopen it. All five tabs will use English. The oscilloscope panel also has a separate language control for the current session.

Sinalis opens waveform files, measures peaks, checks signals against limits and compares filtered results with the original data. Files stay on your computer.

- **Linux amd64** — Download the [.deb](https://github.com/IcaroRamosDM/Sinalis/releases/download/v0.20.0/sinalis_0.20.0_amd64.deb). From the download directory, run `sudo apt install ./sinalis_0.20.0_amd64.deb` and open Sinalis from the application menu.
- **Windows x64** — Extract the entire [ZIP](https://github.com/IcaroRamosDM/Sinalis/releases/download/v0.20.0/Sinalis-0.20.0-Windows-x64.zip) and open `Sinalis.exe`. This cross-compiled package is unsigned and has not been tested on a Windows desktop.
- **First capture** — Press **Ctrl+5**, choose **Simulator** and capture the synthetic signal. The [step-by-step guide](HOW_TO_USE.md#english) explains how to inspect the samples and compare filtered data.

Use **Validation** for test limits, **Characterization** for peaks and timing, **Laboratory** for synthetic data, **Filter** for processing and **Acquisition** for captures. Physical DHO802 operation is experimental. See the [license](LICENSE.md) for terms and contact details.

## Español

**Elige el idioma.** En la parte superior, junto a **Sobre**, selecciona **Español**. Guarda tu trabajo, cierra Sinalis y vuelve a abrirlo. Las cinco pestañas usarán español. El osciloscopio tiene un selector adicional para cambiar solo el idioma del panel durante la sesión.

Sinalis permite abrir capturas, medir picos, comprobar límites y comparar una señal filtrada con los datos originales. El análisis se realiza en tu equipo.

- **Linux amd64** — Descarga el paquete [.deb](https://github.com/IcaroRamosDM/Sinalis/releases/download/v0.20.0/sinalis_0.20.0_amd64.deb). Desde la carpeta de descargas, ejecuta `sudo apt install ./sinalis_0.20.0_amd64.deb` y abre Sinalis desde el menú de aplicaciones.
- **Windows x64** — Extrae todo el archivo [ZIP](https://github.com/IcaroRamosDM/Sinalis/releases/download/v0.20.0/Sinalis-0.20.0-Windows-x64.zip) y abre `Sinalis.exe`. El paquete se compiló desde Linux, no está firmado y aún no se ha probado en un escritorio Windows.
- **Primera captura** — Pulsa **Ctrl+5**, elige **Simulador** y captura la señal de prueba. La [guía paso a paso](HOW_TO_USE.md#español) explica cómo consultar las muestras y comparar el filtrado.

La comunicación con el DHO802 físico es experimental. Consulta la [licencia](LICENSE.md) antes de usar el programa.

## Licença

O Sinalis é um aplicativo de código fechado, escrito em C17 e C++17 com FLTK.
O uso pessoal e educacional é gratuito, inclusive em instituições de ensino
particulares. O uso comercial requer autorização prévia do autor.
[Licença de uso](LICENSE.md)

## Autoria e contato

**Icaro Ramos Rodrigues dos Santos**<br>
Engenheiro Eletrônico

Embedded Systems | Firmware | C | C++ | Python | Dart | Assembly | Hardware Design | PCB Design | STM32 | ARM Cortex-M | Linux | Windows | RISC-V | Verilog | SystemVerilog | UVM | Design Verification | Instrumentation | Signal Processing | Qt | FLTK

GitHub: [IcaroRamosDM](https://github.com/IcaroRamosDM)<br>
LinkedIn: [icaro-ramos-r](https://www.linkedin.com/in/icaro-ramos-r/)<br>
[icaroelt@gmail.com](mailto:icaroelt@gmail.com)

[Relatar problema](https://github.com/IcaroRamosDM/Sinalis/issues)

Ao relatar um problema, informe versão do programa, sistema operacional e passos
para reproduzi-lo. Anexe somente exemplos que possam ser tornados públicos,
sem dados de clientes, medições confidenciais ou informações pessoais.

## Agradecimentos e dependências

Sinalis is based in part on the work of the FLTK project (https://www.fltk.org).
This software is based in part on the work of the Independent JPEG Group.

Consulte [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Os textos das licenças
de terceiros acompanham os pacotes de download na pasta `licenses` (Windows)
ou em `/usr/share/doc/sinalis/licenses` (Linux).

[![Distribution checks](https://github.com/IcaroRamosDM/Sinalis/actions/workflows/checks.yml/badge.svg)](https://github.com/IcaroRamosDM/Sinalis/actions/workflows/checks.yml)
