# BoraVer: transmitir a tela para os amigos sem as vozes do Discord

**BoraVer** é um programa gratuito para Windows que **transmite a sua tela e o som do PC para os amigos sem levar junto as vozes da chamada do Discord**. Você continua conversando com a galera no Discord, e quem assiste ouve só o jogo, o filme, o vídeo ou a música, **sem eco e sem ouvir a própria voz de volta**.

É a solução para o problema mais comum do compartilhamento de tela no Discord: quando você transmite o som do computador, as vozes da chamada vão junto e todo mundo se ouve duas vezes. O BoraVer captura o áudio de todos os programas, **menos o Discord**.

**[⬇ Baixar o BoraVer para Windows](https://github.com/SDD-Projects/BoraVer/releases/latest/download/BoraVer-Atualizador.exe)**

- Até 10 amigos assistindo ao mesmo tempo, cada um com só um código de 6 letras.
- Imagem em até 1080p a 30 quadros por segundo, com som estéreo.
- A imagem e o som vão direto do seu computador para o de cada amigo, sem passar por um servidor do BoraVer.
- Não precisa de conta, de cadastro nem de senha de administrador.
- Atualiza sozinho, sem nunca interromper uma transmissão.

Este repositório guarda só as versões publicadas, para baixar. O código não fica aqui.

## Do que você precisa

- Windows 10 ou 11, de 64 bits.
- **Para transmitir sem as vozes do Discord: Windows 11.** No Windows 10 você assiste normalmente, mas não consegue transmitir deixando o Discord de fora.
- O WebView2 Runtime da Microsoft, que já vem no Windows 11. Se faltar, o instalador avisa e mostra onde baixar.
- Internet, ou a Radmin VPN com os amigos na mesma rede.

## Instalar ou atualizar

Baixe e abra o **BoraVer-Atualizador**. Ele instala o BoraVer, ou atualiza para a versão mais recente:

**https://github.com/SDD-Projects/BoraVer/releases/latest/download/BoraVer-Atualizador.exe**

1. Se o navegador disser que o arquivo não é baixado com frequência, escolha **Manter**. No Edge: os três pontinhos (**...**) do download, **Manter** e depois **Manter mesmo assim**.
2. Se aparecer a tela azul **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**. Ela aparece porque o programa não tem assinatura paga.
3. Se essa tela não tiver o botão "Executar assim mesmo", não mexa em nada do Windows: avise quem mandou o link.
4. No fim, abra o BoraVer pelo atalho da área de trabalho ou do menu Iniciar.

## Transmitir

1. Abra o BoraVer e clique em **Transmitir**.
2. Escolha a tela inteira ou a janela do jogo.
3. Passe o código de 6 letras para os amigos. O botão **Copiar** facilita colar no Discord.

Durante a transmissão:
- **Trocar tela ou janela** muda o que você compartilha sem derrubar ninguém: quem assiste continua na mesma sala, com o mesmo código.
- A lista mostra cada amigo conectado e o caminho de cada um: Radmin, rede local ou internet.
- **Remover** desconecta um amigo. Com o código ele pode voltar; para trocar o código, pare e transmita de novo.
- **Parar a transmissão** encerra tudo, e a próxima transmissão ganha um código novo.

Jogo em tela cheia? Use o modo **janela sem bordas** nas opções do jogo ou do emulador. A tela cheia exclusiva congela a imagem para quem assiste.

## Assistir

1. Abra o BoraVer e clique em **Assistir**.
2. Digite o código que seu amigo passar e clique em **Entrar**.

Você pode ajustar o volume e pôr a transmissão em tela cheia.

## Atualizações

Ao abrir, o BoraVer procura a versão mais recente e baixa em segundo plano. Quando ela estiver pronta, aparece no topo **"Versão X.Y.Z pronta para instalar"**:
- **Atualizar agora** fecha o BoraVer, instala a versão nova e abre o BoraVer de novo, com tudo como estava.
- **Depois** esconde o aviso até a próxima vez que você abrir o BoraVer.

Enquanto você transmite ou assiste, o download pausa e o botão "Atualizar agora" espera você terminar.

Depois de cada atualização, a tela **Novidades** mostra o que mudou. Ela também fica no canto inferior esquerdo da tela inicial.

## Se algo não der certo

- **As vozes do Discord apareceram na transmissão:** veja se há mais de um Discord aberto, como o normal e o PTB ao mesmo tempo. O BoraVer avisa quando isso acontece; feche um deles.
- **O amigo não consegue conectar pela internet:** algumas redes bloqueiam a conexão direta. Entrem os dois na mesma rede da Radmin VPN e tentem de novo: o BoraVer usa a Radmin sozinho quando ela está disponível.
- **A imagem parou para quem assiste:** o jogo provavelmente está em tela cheia exclusiva. Troque para janela sem bordas.
- **Para investigar:** o link **Diagnóstico**, no canto inferior direito da tela inicial, mostra o estado do som, do Discord e da Radmin.

## Privacidade

- A imagem e o som vão direto do seu computador para o de cada amigo.
- Para os computadores se encontrarem, o BoraVer troca mensagens criptografadas por um serviço público, com uma chave que só quem tem o código consegue usar. Essas mensagens não ficam guardadas.
- Para se atualizar, o BoraVer consulta só este repositório no GitHub, informando apenas a versão do app.

## Perguntas frequentes

**Como compartilhar a tela no Discord sem o som da chamada ir junto?**
O compartilhamento do próprio Discord leva o som do computador inteiro, com as vozes da chamada. Com o BoraVer, você transmite a tela por fora do Discord e continua na chamada só para conversar: o som da transmissão sai sem as vozes.

**Como acabar com o eco ao transmitir o som do PC?**
O eco acontece quando as vozes da chamada voltam pela transmissão. O BoraVer deixa todos os processos do Discord fora da captura de áudio (versões normal, PTB e Canary), então ninguém se ouve de volta.

**Dá para assistir filme ou série junto com os amigos?**
Sim. Transmita a janela do player ou do navegador, e cada amigo assiste com o próprio controle de volume, inclusive em tela cheia. Serviços com proteção contra cópia, como alguns streamings pagos, podem aparecer em preto em qualquer captura de tela, inclusive no BoraVer.

**Serve para transmitir jogos?**
Sim, em até 1080p a 30 quadros por segundo. Use o jogo em modo janela sem bordas, porque a tela cheia exclusiva congela a imagem.

**Funciona com a Radmin VPN?**
Sim. Com os amigos na mesma rede da Radmin, o BoraVer conecta por ela sozinho, o que ajuda quando a internet de alguém bloqueia a conexão direta.

**É grátis? Precisa de conta?**
É gratuito, não tem anúncios e não precisa de conta, cadastro nem senha de administrador.

**Funciona no Windows 10?**
No Windows 10 você assiste normalmente. Para transmitir deixando as vozes do Discord de fora, é preciso o Windows 11, que tem a captura de áudio por programa.

**Funciona no celular, no Mac ou no Linux?**
Não. Por enquanto, o BoraVer é só para Windows, tanto para transmitir quanto para assistir.

## Desinstalar

Em **Configurações > Aplicativos > Aplicativos instalados > BoraVer**. O desinstalador pergunta se também deve apagar as configurações e os registros, e a resposta padrão é não.
