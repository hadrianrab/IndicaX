# Componentes do IndicaX 1.23.6.0-1

Revisão de 23/12/2026, baseada no IndicaX 1.23.5.0-17. O firmware da Nintendo não faz parte do ZIP. O suporte a 23.6.0 é o declarado pelos projetos de inicialização. Cada aplicativo tem requisitos próprios.

## Inicialização e menu

| Componente | Versão incluída | O que mudou |
| --- | --- | --- |
| [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere/releases/tag/1.12.3) | 1.12.3, revisão `5a18bc2f0` | Substitui 1.12.2 e inclui a correção de emuMMC de 13/12, o fusee correspondente, Daybreak e USB File Transfer. |
| [Hekate e Nyx](https://github.com/CTCaer/hekate/releases/tag/v6.5.6) | 6.5.6 e 1.9.5 | Hekate 6.5.5 foi atualizado nas três cópias. Os ícones, as opções de inicialização e o logotipo do IndicaX foram preservados. |
| [Sphaira](https://github.com/NaGaa95/sphaira/releases/tag/1.1.5) | 1.1.5 | Substitui 1.1.1 na raiz (`hbmenu.nro`) e em `switch/sphaira/`. Inclui o plugin de vídeo da versão para Switch. |
| [KitNX](https://github.com/sthetix/KitNX/releases/tag/1.1.0) | 1.1.0 | Inclui os arquivos opcionais de compatibilidade do autor. O sistema inicia com o `package3` oficial do Atmosphère. |
| [FuseCheck](https://github.com/sthetix/FuseCheck/releases/tag/1.0.5) | 1.0.5 | O binário já estava atualizado. A base de consulta acompanha o pacote. |

## Módulos e sobreposições

| Projeto | Versão incluída | Alteração |
| --- | --- | --- |
| [MissionControl](https://github.com/ndeadly/MissionControl/releases/tag/v0.16.2) | 0.16.2 | Atualizado de 0.16.1 para suporte a 23.6.0. |
| [sys-con](https://github.com/o0Zz/sys-con/releases/tag/2.1.3) | 2.1.3 | Atualizado de 2.1.0. O X Updater preserva o arquivo de controles existente. |
| [sys-clk](https://github.com/retronx-team/sys-clk/releases/tag/2.0.2) | 2.0.2 | Módulo, gerenciador e sobreposição da mesma versão. Permanece desligado por padrão. |
| [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.5) | 2.6.5 | Atualizado de 2.6.3 com idiomas, sons e temas. |
| [nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader/releases/tag/v2.0.4) e [sys-tune](https://github.com/ppkantorski/sys-tune/releases/tag/v2.1.0%2Br3) | 2.0.4 e 2.1.0+r3 | Metadados corrigidos. Os executáveis já coincidiam com os publicados. |
| [Sysmodules](https://github.com/ppkantorski/ovl-sysmodules/releases/tag/v1.5.3) | 1.5.3 | Atualizado de 1.5.2. |
| [Fizeau](https://github.com/averne/Fizeau/releases/tag/v2.8.3) | 2.8.3 | Aplicativo, módulo e sobreposição do mesmo lançamento. |
| [MasterVolume](https://github.com/averne/MasterVolume/releases/tag/v1.2.3) | 1.2.3 | Atualizado de 1.2.2 com arquivos de áudio correspondentes. |
| [Status Monitor](https://github.com/ppkantorski/Status-Monitor-Overlay/releases/tag/1.4.1%2Br5) | 1.4.1+r5 | Traduções do autor em `config/status-monitor/lang/`. |

O NSParentalControl e seu atalho foram retirados da distribuição. O X Updater 1.4.19 preserva arquivos que não constam no ZIP. Quem já usava o pacote pode consultar as notas da versão no GitHub para retirar os dois itens antigos. A mudança não interfere no controle parental da Nintendo.

## Aplicativos

| Aplicativo | Versão incluída | Alteração |
| --- | --- | --- |
| [Tinfoil](https://tinfoil.io/Download) | 20.0 v2 | Aplicativo e instalador oficiais, com ícones, bases e licenças. Leia `switch/tinfoil/LEIA-ME.txt`. |
| [DBI em português do Brasil](https://github.com/rashevskyv/DBIPatcher/releases/tag/921) | 921 | Substitui 912. Executável e tradução PT-BR da revisão 0.0.124 de 21/12. |
| [Akira](https://github.com/chiaki-ng/akira/releases/tag/v1.1.0) | 1.1.0 | Atualizado de 0.6.3. |
| [Nexus Manager](https://github.com/TechRepairs4U/Nexus-Manager/releases/tag/v0.2.95) | 0.2.95 | Atualizado de 0.2.7, com licença e avisos de terceiros. |
| [NX Activity Log](https://github.com/zdm65477730/NX-Activity-Log/releases/tag/v1.6.0) | 1.6.0 | Atualizado de 1.5.7. |
| [EdiZon SE](https://github.com/tomvita/EdiZon-SE/releases/tag/3.8.37a) | 3.8.37a | Compilação padrão e perfil. O aplicativo exibe 3.8.37. |

### Verificações adicionais

Os binários de [Xfoil 0.7.13](https://github.com/hadrianrab/Xfoil/releases/tag/v0.7.13) e [X Updater 1.4.19](https://github.com/hadrianrab/XUpdater/releases/tag/v1.4.19) coincidem com os arquivos publicados. O conjunto de certificados do Xfoil confere com o [distribuído pelo curl](https://curl.se/docs/caextract.html).

As versões conferidas de JKSV, Moonlight, PortNX, NX Region Manager, AmiiboGenerator, Hekate Toolbox, Battery Desync Fix, SysDVR, emuiibo, EdiZon Overlay e NXThemes Installer foram mantidas. Os 22 arquivos de [temas](https://github.com/exelix11/theme-patches) já coincidiam com a origem.

Foram preservadas as variantes anteriores de Linkalho, Safe Reboot, SwitchPoff, LiteFoil, Nexus USB Content, NX-FanControl, sys-screenuploader, sys-patch e os demais patches e payloads sem atualização validada nesta revisão. Nenhum módulo adicional foi ativado na inicialização. Registros de execução e estado temporário de atualização do cartão anterior foram excluídos do ZIP.
