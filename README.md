# IndicaX

Pacote de homebrew para Nintendo Switch. A versão **1.23.6.0-6** traz [Atmosphère 1.12.3](https://github.com/Atmosphere-NX/Atmosphere/releases/tag/1.12.3), [Hekate 6.5.6 com Nyx 1.9.5](https://github.com/CTCaer/hekate/releases/tag/v6.5.6) e Sphaira 1.1.7 como menu padrão. A base de inicialização oferece suporte ao firmware 23.6.0. O firmware da Nintendo não acompanha o pacote.

[Baixar a versão mais recente](https://github.com/hadrianrab/IndicaX/releases/latest) · [Consultar versões e fontes dos componentes](COMPONENTES.md)

## Base de títulos do Tinfoil

O pacote inclui a base US/en do Installer 23.0 R6. O X Updater 1.4.26 instala a cópia oficial apenas se o arquivo faltar ou estiver vazio. O 1.4.23 ignora a base. A extração manual pode substituir arquivos locais. Preserve uma base que já tenha conteúdo.

Para testar só a base, use o arquivo `switch/tinfoil/db/titles.US.en.json` do ZIP. O pacote não contém um cache de capas e a exibição das imagens ainda depende do aplicativo.

## Como atualizar

Faça uma cópia do microSD. **Atualize e reabra o [X Updater 1.4.26](https://github.com/hadrianrab/XUpdater/releases/tag/v1.4.26) antes de entrar em Atmosphère.** Confira se aparece 1.4.26. O pacote preserva a cópia do atualizador em execução. Para instalar manualmente, baixe o ZIP e o arquivo `.sha256` da mesma versão. Na instalação manual, confira a integridade do ZIP antes de extrair o conteúdo na raiz do cartão. Preserve suas configurações pessoais. Os payloads ficam em `bootloader/payloads/`.

**Após reiniciar, reabra o X Updater** para verificar os arquivos de inicialização e concluir a atualização. Se houver falha, preserve a pasta `switch/x-updater/transaction` e siga as instruções de recuperação. A versão confirmada fica em `indicax.txt`. O texto do menu do Hekate pode continuar mostrando a versão anterior. A extração manual pode sobrescrever aplicativos personalizados.

Na revisão, **A** instala o pacote com a limpeza de aplicativos e overlays órfãos e de módulos obsoletos de origem confirmada. **X** permite ajustar essa seleção. Os caches do Tinfoil e do Xfoil começam desativados. A limpeza preserva módulos personalizados e de origem desconhecida.

## Aplicativos

- **[Tinfoil Installer 23.0 R6](https://tinfoil.io/Download)** substitui o Installer 15.0 e o Applet do IndicaX -2 quando o SHA-256 corresponde ao original. O X Updater preserva NROs personalizados, preferências e fontes. Essa troca afeta o Installer no microSD. O aplicativo no HOME tem versão própria.
- **X Updater 1.4.26** reconhece aplicativos originais de revisões anteriores mesmo quando ficaram fora do inventário. Atualiza o DBI junto com a tradução e o Sphaira com o plugin de vídeo. Se detectar uma cópia personalizada, mantém o conjunto correspondente.
- **Atmosphère** permanece na compilação oficial. Atualizar um cartão com CNX substitui essa base. A instalação pelo Tinfoil nesta combinação ainda precisa de teste físico. Mantenha uma cópia do ambiente funcional.
- **[Xfoil 0.7.14](https://github.com/hadrianrab/Xfoil/releases)** atualiza o catálogo HTTPS selecionado ao abrir. O aplicativo não calcula hashes dos pacotes nem dos NCAs durante a instalação. Use fontes confiáveis e consulte `switch/xfoil/README.md`.

A integridade do ZIP, a instalação, a atualização e a recuperação após interrupção foram testadas em computador com o código local do X Updater. A atualização completa pelo console ainda precisa de validação.
