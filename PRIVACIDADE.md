<b>Português</b> · <a href="PRIVACY.md">English</a>

# Nota de privacidade do IdleXP

Última atualização: 30/11/2026.

**O IdleXP não tem servidor, não tem conta e não envia nada para nós.** Tudo o
que ele guarda fica no seu computador, e quem ele procura é o próprio Huntera — o
mesmo site que você abriria no navegador. A exceção é escolha sua: com a live da
Twitch no modo eco ligada, ele também abre o player da própria Twitch, e isso tem
uma seção só para ele, mais abaixo.

O IdleXP não tem cadastro, login próprio, telemetria, analytics, anúncio nem
rastreador. Não existe do nosso lado nenhum banco de dados com você dentro,
porque não existe nenhum servidor nosso.

## O que o app guarda, e onde

Tudo o que é seu fica numa pasta só, no seu computador. Onde ela fica depende do
sistema:

| Sistema | A pasta |
| --- | --- |
| Windows | `%APPDATA%\idlexp` |
| macOS | `~/Library/Application Support/idlexp` |
| Linux | `~/.config/idlexp` |

Dentro dela:

| Pasta ou arquivo | O que é |
| --- | --- |
| `Partitions/idlexp-account-{1..4}` | Os quatro logins do jogo — cookies e armazenamento que **o próprio site do Huntera** grava. O IdleXP não lê o seu login do Huntera: ele só mantém os quatro separados, para que uma conta não enxergue a outra. A única coisa que ele olha ali é se a conta tem um login da Twitch, para a live no modo eco (veja a seção dela) |
| `settings.json` | Suas preferências, e só isso: o zoom, quantas telas, o arranjo (grade ou principal), quais contas estão em economia, se o olho dos nomes está ligado, se a HunteraTV no modo eco está ligada (`twitchEco`: ainda não perguntado, sim ou não) onde você deixou a janela da live (`twitchJanela`: posição e tamanho) e onde a janela do Grimório estava quando você a fechou, para reabrir no mesmo lugar (`grimorioVista`: o número da conta, o modo, a aba e a caçada e o monstro selecionados), mais a data da última limpeza do cache (`cacheLimpoEm`: uma vez por semana o app apaga o código do jogo que o navegador guardou compilado, e nada além dele) |
| `logins.json` | Só existe se você escolher salvar um login: e-mail e senha de cada conta, cifrados pelo cofre do sistema |
| `grimorium.json` | Os registros do Grimório, **por personagem, com o nome dele**: a cópia do catálogo de caçadas do jogo, a vocação, os recordes e a soma das suas sessões (tempo, experiência, ganhos, gastos, abates por monstro e a data da última), os abates totais de cada monstro no bestiário, o último personagem visto em cada uma das quatro contas, e as caçadas que você mandou o Bestiário ignorar (uma lista só, para todos os personagens). Fica só no seu computador e nunca sai dele |
| `grimorium-copias/` | Cópias de segurança do `grimorium.json`, com o mesmo conteúdo dele: a de antes de cada atualização (ficam as três mais novas), a de cada dia em que o app gravou (ficam as sete mais novas), e a de um arquivo que o app não conseguiu ler, guardada em vez de apagada. Ficam só no seu computador e nunca saem dele |
| `sprites/` | Cache das imagens que o painel de economia e o Grimório mostram — monstros e itens —, baixadas do próprio Huntera |
| `diagnostico.log` | Registro técnico do que o app fez, para investigar um problema. Veja a seção abaixo |
| `Cache`, `GPUCache`, `Local Storage` e as outras pastas soltas | O que o navegador embutido grava por conta própria para a janela do app: cache de arquivos baixados e de desenho, e as preferências dele. Os logins do jogo não ficam nelas — ficam em `Partitions` |

**Como os logins ficam guardados.** Os cookies em `Partitions` ficam gravados no disco **sem
cifragem**, nos três sistemas. O navegador Chrome cifra os seus com a proteção do sistema; o
navegador embutido no IdleXP vem com essa cifragem desligada, e ela continua desligada de
propósito: ligá-la mudaria o jeito como os quatro logins já salvos estão guardados, e eles não
podem ser mexidos. O que protege a pasta é a sua conta no computador — outra conta sem direito
de administrador não consegue abri-la. Quem usa a sua conta, um administrador, ou um programa
rodando como você consegue. Se o computador é dividido, cada pessoa deve ter a própria conta.

O IdleXP ocupa mais espaço fora dessa pasta, e nada disso guarda nada seu: o
próprio programa, e o lugar onde a atualização deixa o que já baixou.

| Sistema | O programa | A atualização |
| --- | --- | --- |
| Windows | `%LOCALAPPDATA%\Programs\IdleXP` | `%LOCALAPPDATA%\idlexp-updater`, com uma cópia do instalador que serve para baixar só o que mudou da próxima vez |
| macOS | o `IdleXP.app` que você arrastou para Aplicativos | `~/Library/Caches/idlexp-updater`, com uma cópia do pacote baixado, e `~/Library/Caches/com.idlexp.app.ShipIt`, usado enquanto o app se troca |
| Linux | o arquivo `IdleXP.AppImage`, onde você o deixou | `~/.cache/idlexp-updater`, usado enquanto a atualização baixa |

Não guardamos forma de pagamento nem nada parecido. Sua senha do jogo você digita na
página do Huntera dentro do app, exatamente como faria no navegador, e ela vai para o
Huntera. **A única exceção é escolha sua:** depois de um login que deu certo, o app
pergunta se quer salvar o e-mail e a senha daquela conta. Se você responder "Salvar",
os dois ficam em `logins.json`, cifrados pelo cofre do próprio sistema, nunca saem da
sua máquina e só voltam para preencher a página de login daquela conta. Sem o seu sim,
nada é guardado.

## Com quem o app conversa

- **`huntera.com.br`** — a página do jogo, a conexão de leitura que acompanha
  o personagem em modo economia, e as imagens que o painel e o Grimório mostram.
- **O provedor de login que o próprio Huntera usar**, se o jogo mandar você a
  um serviço externo para entrar. Quem escolhe esse serviço é o jogo, não nós.
- **A Twitch, só se você ligar a live no modo eco** ou clicar em "Assistir
  agora" na janela da HunteraTV. Veja a seção seguinte.
- **O GitHub, para perguntar se existe versão nova.** Acontece toda vez que o
  app abre, e só nessa hora. Esse pedido carrega o que qualquer download
  carrega — o endereço IP do seu acesso e qual versão foi pedida — e, quando há
  versão nova, também qual versão você tem instalada, para baixar só o que
  mudou. Quem eventualmente registra isso é o GitHub, nos termos dele. Nada
  disso chega até nós, e o app não manda junto nenhuma informação sua, do seu
  PC ou das suas contas — nem um número que identifique a sua instalação.

Nenhum outro endereço. A interface do app não busca fonte, ícone, script nem
propaganda de lugar nenhum: ela inteira é empacotada dentro do executável. O que
roda dentro do player da Twitch é da Twitch, e está descrito abaixo.

**Há uma coisa que o app pede ao SEU navegador para abrir, e só no seu clique:**
a janela de apoio tem um botão que entrega `ko-fi.com/idlexp` ao navegador do
sistema, e para aí. O IdleXP não conversa com o Ko-fi e não manda nada para ele —
dali em diante quem está na conversa é você e o Ko-fi, nos termos dele. O
endereço fica escrito na tela antes do clique, e sem o clique nada acontece.

## A HunteraTV no modo eco

O Huntera dá um bônus de stamina enquanto a live oficial dele toca dentro do
jogo. O modo economia fecha a página do jogo, e o bônus ia embora junto. Para
isso existe, na janela da **HunteraTV** (o botão da HunteraTV no menu, com o
desenho da Twitch), o interruptor **HunteraTV no modo eco**. O app pergunta uma
vez, quando a primeira conta entra em economia. Desligado, nada disso acontece —
a não ser que você clique em "Assistir agora" nessa mesma janela, que mostra o
mesmo player.

Ligado, e com pelo menos uma conta em economia, o app toca o player da própria
Twitch, no canal oficial do Huntera, numa janela escondida, sem som e na menor
qualidade. Enquanto o vídeo está tocando de verdade, as contas em economia
avisam o Huntera disso, uma vez por minuto — o mesmo aviso que o jogo manda
quando a live toca nele. É a única mensagem que o app manda ao jogo além das que
servem para se conectar. Não é uma jogada, e o Huntera autorizou.

**O player assiste com a sua conta da Twitch.** Para vincular a Twitch ao jogo,
você entrou nela dentro do Huntera, e esse login ficou guardado na conta do
IdleXP onde você fez isso. O app olha, nas quatro contas, se existe um login da
Twitch e de qual usuário ele é — a cada 15 segundos, mesmo com o interruptor
desligado, para a janela da HunteraTV saber se pode abrir a live; essa olhada fica
no seu computador — e copia o login de uma delas para o player. A
cópia fica só na memória, numa sessão separada das quatro contas, e some quando
o app fecha: o player não grava nada da Twitch no disco. Sem login da Twitch em
nenhuma conta, nada toca.

**O que a Twitch recebe** enquanto o player está aberto é o que ela receberia de
você assistindo à live no navegador, logado:

- o endereço IP da sua conexão;
- a identificação do navegador embutido, que traz o nome e a versão do IdleXP;
- o seu login da Twitch (os cookies copiados acima);
- o que os scripts da própria Twitch medem dentro do player dela, inclusive os
  de medição de audiência e de anúncio. Eles são da Twitch, rodam só dentro
  daquela janela, e o app não os escolhe.

Nada disso passa por nós. Nenhum valor desse login vai para o `diagnostico.log`,
para uma página do app ou para fora do seu computador, a não ser para a própria
Twitch. O que a Twitch faz com o que recebe é entre você e ela, nos termos dela.

**Quanto de internet gasta:** uns 4 MB quando o player abre, e depois cerca de
0,3 Mbit/s — uns 140 MB por hora, enquanto houver conta em economia. Medido em
29/11/2026.

**Para desligar:** HunteraTV (o botão no menu) › HunteraTV no modo eco. O player escondido
fecha na hora.

## Sobre o `diagnostico.log`

É o arquivo que a gente pede quando você relata um problema, e ele merece ser
descrito por inteiro:

- É escrito **sempre**, não só quando algo dá errado.
- Tem teto de 2 MB. Passou disso, o antigo vira `diagnostico.log.1` e o app
  recomeça — ele não cresce sem parar.
- Guarda o que o app fez: contas abrindo, entrando e saindo de economia, erros
  de conexão e mensagens de erro que o Huntera devolveu.
- **Não guarda** o corpo das respostas do jogo, nem senha, nem cookie, nem
  nada que sirva para entrar na sua conta.
- **Guarda o nome dos seus personagens.** Isso é de propósito: sem saber de
  qual conta é a linha, o arquivo não serve para investigar nada. Repare que o
  olho que esconde os nomes cobre a tela e o jogo, mas **não** cobre este
  arquivo — ele é para o suporte, não para a transmissão.
- **Ele nunca é enviado a lugar nenhum.** Fica no seu PC. Se você quiser que a
  gente veja, é você que anexa.

## O nome do personagem

O nome que aparece em cada cartão é lido do jogo, ao vivo. Ele não é escolhido
por você e some da tela junto com a sessão — é assim que o app sabe quais contas
estão no ar. Em arquivo, ele fica em dois lugares: no `diagnostico.log` (veja
acima) e no `grimorium.json`, onde o Grimório guarda os recordes de cada
personagem sob o nome dele, de propósito, para que o histórico dure mais que a
sessão. Esse arquivo também fica só no seu computador. O olho na barra tarja esse nome nos
quatro cartões, nos painéis de economia e também dentro da página do jogo, para
quem vai printar ou transmitir.

## Como apagar tudo

Feche o IdleXP e apague a pasta de dados da tabela lá de cima — `%APPDATA%\idlexp`
no Windows, `~/Library/Application Support/idlexp` no macOS ou `~/.config/idlexp`
no Linux. Isso remove os logins, as preferências, o cache, o log e os registros do Grimório de uma vez — **e
desloga as quatro contas.** Tirar o app não apaga essa pasta, de propósito: quem
desinstala para reinstalar não deveria ter que logar quatro vezes de novo.

Tirar o app é diferente em cada sistema: no Windows, desinstalar em Configurações
› Aplicativos; no macOS, arrastar o `IdleXP.app` para o Lixo; no Linux, apagar o
arquivo `IdleXP.AppImage`. A pasta da atualização, onde existir, pode ser apagada
à mão a qualquer momento — na vez seguinte o app baixa o arquivo inteiro.

## LGPD

Não fazemos tratamento de dados pessoais seus, porque nada sai do seu
computador em direção a nós. O que o Huntera coleta enquanto você joga é
assunto entre você e o Huntera, e vale a política de privacidade deles. Com a
HunteraTV ligada, o mesmo vale para a Twitch e a política dela.

O IdleXP não é afiliado ao Huntera — veja a [licença](LICENSE).

## Se esta nota mudar

Uma versão futura do app pode vir com uma nota diferente. A data no topo diz
qual é a atual, e a versão publicada junto de cada release é a que vale para
ela.

## Contato

Dúvidas sobre esta nota vão para as issues do repositório oficial do IdleXP:
https://github.com/idlexp-app/idlexp-releases/issues. Elas são públicas: não
escreva ali senha, e-mail nem o nome dos seus personagens. Um problema de
segurança se relata em particular, pela aba Security do mesmo repositório.
