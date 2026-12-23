# IndicaX

Pacote de homebrew para Nintendo Switch. A versão **1.23.6.0-1** traz [Atmosphère 1.12.3](https://github.com/Atmosphere-NX/Atmosphere/releases/tag/1.12.3), [Hekate 6.5.6 com Nyx 1.9.5](https://github.com/CTCaer/hekate/releases/tag/v6.5.6) e Sphaira 1.1.5 como menu padrão. A base de inicialização oferece suporte ao firmware 23.6.0. O firmware da Nintendo não acompanha o pacote.

[Baixar a versão mais recente](https://github.com/hadrianrab/IndicaX/releases/latest) · [Consultar versões e fontes dos componentes](COMPONENTES.md)

## Como atualizar

Faça uma cópia do microSD. Use o [X Updater 1.4.19](https://github.com/hadrianrab/XUpdater/releases/tag/v1.4.19) ou baixe o ZIP e o arquivo `.sha256` da mesma versão. Na instalação manual, confira a integridade do ZIP antes de extrair o conteúdo na raiz do cartão. Preserve suas configurações pessoais. Os payloads ficam em `bootloader/payloads/`.

A versão instalada está em `indicax.txt`. O X Updater preserva os arquivos de configuração existentes, então o texto do menu do Hekate pode continuar mostrando a versão anterior.

O módulo opcional NSParentalControl foi removido. Para retirar uma cópia antiga, com o console desligado, mova a pasta `atmosphere/contents/4200000000003103/` e o arquivo `switch/.overlays/parental_control.ovl` para o backup fora do microSD. O X Updater não apaga esses itens. A mudança não afeta o controle parental da Nintendo.

## Aplicativos

- **[Tinfoil 20.0 v2](https://tinfoil.io/Download)** inclui o aplicativo e o instalador opcional. Para abrir o aplicativo diretamente, use o Sphaira com memória completa. O autor alerta para conflito com o sys-clk, que vem desativado. O filtro de rede da emuMMC continua bloqueando domínios com o nome Tinfoil. Veja `switch/tinfoil/LEIA-ME.txt`.
- **[Xfoil 0.7.13](https://github.com/hadrianrab/Xfoil/releases/tag/v0.7.13)** atualiza o catálogo HTTPS selecionado ao abrir. O aplicativo não calcula hashes dos pacotes nem dos NCAs durante a instalação. Use fontes confiáveis e consulte `switch/xfoil/README.md`.

A integridade do ZIP, a instalação, a atualização e a recuperação após interrupção foram testadas em computador com o código publicado do X Updater. Esta edição ainda não foi testada em um Switch físico.
