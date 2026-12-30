# Componentes do IndicaX 1.23.6.0-6

Revisão de 30/12/2026, baseada no IndicaX 1.23.6.0-5. O único executável atualizado é o X Updater 1.4.26. As tabelas registram também mudanças das versões anteriores. O firmware da Nintendo não faz parte do ZIP. O suporte a 23.6.0 é o declarado pelos projetos de inicialização. Cada aplicativo tem requisitos próprios.

## Inicialização e menu

| Componente | Versão incluída | O que mudou |
| --- | --- | --- |
| [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere/releases/tag/1.12.3) | 1.12.3, revisão `5a18bc2f0` | Substitui 1.12.2 e inclui a correção de emuMMC de 13/12, o fusee correspondente, Daybreak e USB File Transfer. |
| [Hekate e Nyx](https://github.com/CTCaer/hekate/releases/tag/v6.5.6) | 6.5.6 e 1.9.5 | Hekate 6.5.5 foi atualizado nas três cópias. Os ícones, as opções de inicialização e o logotipo do IndicaX foram preservados. |
| [Sphaira](https://github.com/NaGaa95/sphaira/releases/tag/1.1.7) | 1.1.7 | Atualização de 1.1.5 na raiz e no diretório do aplicativo. Inclui o plugin de vídeo para Switch e correções para unidades USB. |
| [KitNX](https://github.com/sthetix/KitNX/releases/tag/1.1.1) | 1.1.1 | Atualiza o payload opcional. A inicialização padrão continua no Atmosphère oficial. |
| [FuseCheck](https://github.com/sthetix/FuseCheck/releases/tag/1.0.5) | 1.0.5 | O binário já estava atualizado. A base de consulta acompanha o pacote. |

## Módulos e sobreposições

| Projeto | Versão incluída | Alteração |
| --- | --- | --- |
| [MissionControl](https://github.com/ndeadly/MissionControl/releases/tag/v0.16.2) | 0.16.2 | Atualizado de 0.16.1 para suporte a 23.6.0. |
| [sys-con](https://github.com/o0Zz/sys-con/releases/tag/2.2.0) | 2.2.0 | Traz correções de tela preta e novas opções de mapeamento. O módulo permanece desligado em instalações novas. |
| [sys-clk](https://github.com/retronx-team/sys-clk/releases/tag/2.0.2) | 2.0.2 | Módulo, gerenciador e sobreposição da mesma versão. Permanece desligado por padrão. |
| [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.5) | 2.6.5 | Atualizado de 2.6.3 com idiomas, sons e temas. |
| [nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader/releases/tag/v2.0.4) e [sys-tune](https://github.com/ppkantorski/sys-tune/releases/tag/v2.1.0%2Br3) | 2.0.4 e 2.1.0+r3 | Metadados corrigidos. Os executáveis já coincidiam com os publicados. |
| [Sysmodules](https://github.com/ppkantorski/ovl-sysmodules/releases/tag/v1.5.3) | 1.5.3 | Atualizado de 1.5.2. |
| [Fizeau](https://github.com/averne/Fizeau/releases/tag/v2.8.3) | 2.8.3 | Aplicativo, módulo e sobreposição do mesmo lançamento. |
| [MasterVolume](https://github.com/averne/MasterVolume/releases/tag/v1.2.3) | 1.2.3 | Atualizado de 1.2.2 com arquivos de áudio correspondentes. |
| [Status Monitor](https://github.com/ppkantorski/Status-Monitor-Overlay/releases/tag/1.4.1%2Br5) | 1.4.1+r5 | Traduções do autor em `config/status-monitor/lang/`. |

O NSParentalControl e o overlay continuam fora do ZIP. O X Updater 1.4.26 pode remover cópias obsoletas de origem verificada durante a atualização. O controle parental da Nintendo permanece inalterado.

## Aplicativos

| Aplicativo | Versão incluída | Alteração |
| --- | --- | --- |
| [Tinfoil Installer](https://tinfoil.io/Download) | 23.0 R6 | O X Updater substitui o Installer 15.0 e o Applet do IndicaX -2 após verificar o SHA-256. A versão exibida no HOME pode ser diferente. Inclui a base US/en do Installer. O cache de ícones e o banco de cheats ficam fora do ZIP. |
| [DBI em português do Brasil](https://github.com/rashevskyv/DBIPatcher/releases/tag/921) | 921 | Executável e tradução PT-BR da revisão 0.0.125, publicados juntos em 26/12. |
| [Akira](https://github.com/chiaki-ng/akira/releases/tag/v1.2.0) | 1.2.0 | Atualizado de 1.1.0. |
| [Nexus Manager](https://github.com/TechRepairs4U/Nexus-Manager/releases/tag/v0.2.96) | 0.2.96 R1 | Atualizado de 0.2.95. Inclui correções de leitura USB e os avisos de licença. |
| [NX Activity Log](https://github.com/zdm65477730/NX-Activity-Log/releases/tag/v1.6.0) | 1.6.0 | Atualizado de 1.5.7. |
| [EdiZon SE](https://github.com/tomvita/EdiZon-SE/releases/tag/3.8.37a) | 3.8.37a | Compilação padrão e perfil. O aplicativo exibe 3.8.37. |

### Verificações adicionais

O [X Updater 1.4.26](https://github.com/hadrianrab/XUpdater/releases/tag/v1.4.26) acompanha o pacote e preserva a base de títulos se já houver conteúdo. O [Xfoil 0.7.14](https://github.com/hadrianrab/Xfoil/releases) preserva a fila na atualização da mesma fonte e oferece nova tentativa individual após falha.

As versões conferidas de JKSV, Moonlight, PortNX, NX Region Manager, AmiiboGenerator, Hekate Toolbox, Battery Desync Fix, SysDVR, emuiibo, EdiZon Overlay e NXThemes Installer foram mantidas. Os 22 arquivos de [temas](https://github.com/exelix11/theme-patches) já coincidiam com a origem.

Foram preservadas as variantes anteriores de Linkalho, Safe Reboot, SwitchPoff, LiteFoil, Nexus USB Content, NX-FanControl, sys-screenuploader, sys-patch e os demais patches e payloads sem atualização validada nesta revisão. Nenhum módulo adicional foi ativado na inicialização. Registros de execução e estado temporário de atualização do cartão anterior foram excluídos do ZIP.
