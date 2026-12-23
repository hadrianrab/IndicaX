# IndicaX

Pacote de homebrew para Nintendo Switch. A versão **1.23.6.0-2** traz [Atmosphère 1.12.3](https://github.com/Atmosphere-NX/Atmosphere/releases/tag/1.12.3), [Hekate 6.5.6 com Nyx 1.9.5](https://github.com/CTCaer/hekate/releases/tag/v6.5.6) e Sphaira 1.1.5 como menu padrão. A base de inicialização oferece suporte ao firmware 23.6.0. O firmware da Nintendo não acompanha o pacote.

[Baixar a versão mais recente](https://github.com/hadrianrab/IndicaX/releases/latest) · [Consultar versões e fontes dos componentes](COMPONENTES.md)

## Como atualizar

Faça uma cópia do microSD. Use o [X Updater 1.4.21](https://github.com/hadrianrab/XUpdater/releases/tag/v1.4.21) ou baixe o ZIP e o arquivo `.sha256` da mesma versão. Na instalação manual, confira a integridade do ZIP antes de extrair o conteúdo na raiz do cartão. Preserve suas configurações pessoais. Os payloads ficam em `bootloader/payloads/`.

A versão instalada está em `indicax.txt`. O texto do menu do Hekate pode continuar mostrando a versão anterior. Para migrar o perfil do Tinfoil, atualize o próprio X Updater antes de instalar o pacote.

O módulo opcional NSParentalControl foi removido. Para retirar uma cópia antiga, com o console desligado, mova a pasta `atmosphere/contents/4200000000003103/` e o arquivo `switch/.overlays/parental_control.ovl` para o backup fora do microSD. O X Updater não apaga esses itens. A mudança não afeta o controle parental da Nintendo.

## Aplicativos

- **[Tinfoil 20.0 v2](https://tinfoil.io/Download)** usa o Applet oficial no caminho do antigo instalador. Segure R ao abrir um jogo e escolha Tinfoil no Sphaira. A abertura com Wi-Fi funcionou em um Switch após reiniciar. **Ainda há falhas ao iniciar downloads pela loja Xfoil.** Leia as [notas da versão](https://github.com/hadrianrab/IndicaX/releases/tag/v1.23.6.0-2).
- **X Updater 1.4.21** salva o perfil compatível do Tinfoil em `switch/tinfoil/options.json.indicax-v1.bak` antes de pausar a atualização automática e o download de ícones. O ajuste preserva as fontes cadastradas e as escolhas posteriores enquanto houver backup. A extração manual não faz essa migração.
- **[Xfoil 0.7.13](https://github.com/hadrianrab/Xfoil/releases/tag/v0.7.13)** atualiza o catálogo HTTPS selecionado ao abrir. O aplicativo não calcula hashes dos pacotes nem dos NCAs durante a instalação. Use fontes confiáveis e consulte `switch/xfoil/README.md`.

A integridade do ZIP, a instalação, a atualização e a recuperação após interrupção foram testadas em computador com o código publicado do X Updater. A atualização completa pelo console ainda precisa de validação.
