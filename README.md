# IndicaX

Pacote de homebrew para Nintendo Switch. A versão **1.23.6.0-3** traz [Atmosphère 1.12.3](https://github.com/Atmosphere-NX/Atmosphere/releases/tag/1.12.3), [Hekate 6.5.6 com Nyx 1.9.5](https://github.com/CTCaer/hekate/releases/tag/v6.5.6) e Sphaira 1.1.7 como menu padrão. A base de inicialização oferece suporte ao firmware 23.6.0. O firmware da Nintendo não acompanha o pacote.

[Baixar a versão mais recente](https://github.com/hadrianrab/IndicaX/releases/latest) · [Consultar versões e fontes dos componentes](COMPONENTES.md)

## Como atualizar

Faça uma cópia do microSD. Use o X Updater 1.4.23 ou baixe o ZIP e o arquivo `.sha256` da mesma versão. Na instalação manual, confira a integridade do ZIP antes de extrair o conteúdo na raiz do cartão. Preserve suas configurações pessoais. Os payloads ficam em `bootloader/payloads/`.

A versão instalada está em `indicax.txt`. O texto do menu do Hekate pode continuar mostrando a versão anterior. Atualize o X Updater antes de aplicar o pacote. A extração manual pode sobrescrever aplicativos personalizados.

Na revisão, **A** instala o pacote com a limpeza de aplicativos e overlays órfãos e de módulos obsoletos de origem confirmada. **X** permite ajustar essa seleção. Os caches do Tinfoil e do Xfoil começam desativados. A limpeza preserva módulos personalizados e de origem desconhecida.

## Aplicativos

- **[Tinfoil Installer 23.0 R6](https://tinfoil.io/Download)** substitui o Applet conhecido do pacote anterior. Se já há um ícone funcional no HOME, abra-o diretamente. O X Updater preserva o Installer já existente, preferências e fontes.
- **X Updater 1.4.23** atualiza o DBI junto com a tradução e o Sphaira com o plugin de vídeo. Se detectar uma cópia personalizada, mantém o conjunto correspondente.
- **Atmosphère** permanece na compilação oficial. Atualizar um cartão com CNX substitui essa base. A instalação pelo Tinfoil nesta combinação ainda precisa de teste físico. Mantenha uma cópia do ambiente funcional.
- **[Xfoil 0.7.13](https://github.com/hadrianrab/Xfoil/releases/tag/v0.7.13)** atualiza o catálogo HTTPS selecionado ao abrir. O aplicativo não calcula hashes dos pacotes nem dos NCAs durante a instalação. Use fontes confiáveis e consulte `switch/xfoil/README.md`.

A integridade do ZIP, a instalação, a atualização e a recuperação após interrupção foram testadas em computador com o código local do X Updater. A atualização completa pelo console ainda precisa de validação.
