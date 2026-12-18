# Novidades do ZIM OS

Aqui a gente explica, em português simples, o que chegou em cada
atualização: o que é novo, o que melhorou e quais problemas foram
arrumados. Antes de atualizar, o ZIM OS mostra esta explicação na tela.
Você só atualiza se quiser, apertando **Atualizar agora**. Se não
quiser, aperta **Depois** e nada muda no seu computador.

> O ZIM OS foi criado com ajuda de inteligência artificial (IA), junto
> com o dono do projeto. Se você achar algum problema, avise a gente
> para arrumarmos.

## Versão 2.2.2 — Correção de verdade da compilação

### Problema arrumado

- **A correção anterior não tinha pegado**: a compilação falhou
  de novo do mesmo jeito, porque o aceite de licença dos dois
  drivers antigos não estava sendo aplicado antes da instalação.
  Agora o aceite é registrado e os dois drivers são instalados
  explicitamente numa etapa própria da receita. **Nenhum driver
  foi removido.**

## Versão 2.2.1 — Correção da compilação (licença de drivers antigos)

### Problema arrumado

- **A compilação da ISO tinha falhado**: dois drivers bem antigos
  (Wi-Fi Intel de 2004 e placa de TV antiga) pedem aceite da
  licença do fabricante durante a instalação, e a compilação
  automática não tem ninguém para apertar "aceito". Agora o aceite
  já vem registrado na receita do sistema, a compilação passa e
  **nenhum driver foi removido**: todos os drivers antigos
  continuam dentro do sistema, como pedido.

## Versão 2.2 — Todos os drivers antigos + telinha para limpar

### O que chegou

- **Todos os drivers antigos dentro do sistema**: vídeo Intel
  antigo e novo, AMD/ATI antigo e novo, NVIDIA, Cirrus, Matrox,
  NeoMagic, 3dfx, vídeo de máquina virtual (VirtualBox/VMware) e
  genéricos; áudio antigo e novo; Wi-Fi e rede Intel, Realtek,
  Atheros, Broadcom, MediaTek/Ralink, Marvell e outros bem antigos;
  Bluetooth; atualizações dos processadores Intel e AMD. A ideia é
  funcionar em qualquer computador, mesmo bem velhinho. A ISO pode
  crescer um pouco por isso; o importante continua sendo o sistema
  instalado rodar leve, com pouca memória e pouco processador.
- **Telinha "Drivers do ZIM OS"**: depois de instalar e configurar,
  a tela de boas-vindas pergunta se você quer ver os drivers. Ela
  mostra quais drivers estão **em uso no seu computador**, quais são
  **essenciais** e quais **não são usados aqui**. Com um botão, você
  desinstala os não usados e deixa só os que estão funcionando,
  liberando espaço. Também dá para abrir depois, quando quiser,
  pelo menu em **Drivers (limpar os antigos)**.
- **Segurança da limpeza**: driver em uso e driver essencial nunca
  entram na lista de remoção. Antes de desinstalar, o sistema
  simula a operação; se alguma coisa a mais fosse sair junto, ele
  cancela e avisa, sem quebrar vídeo, rede nem áudio. Pelo
  pendrive a limpeza não é oferecida, porque lá todos os drivers
  são necessários para funcionar em qualquer PC.

## Versão 2.1 — Correções do teste no pendrive

O dono testou o ZIM OS num computador de verdade, pelo pendrive,
e achou problemas. Esta versão arruma todos eles:

### Problemas arrumados

- **Menu de inicialização**: antes ele era feio, com moldura branca
  e a opção de consertar aparecia **três vezes igual**. Agora o menu
  é escuro com as cores do ZIM OS, em português, com três opções
  uma vez cada: **Iniciar ZIM OS**, **Iniciar modo seguro** e
  **Reparar meu ZIM OS (consertar sem formatar)**.
- **Logo ao ligar**: antes só apareciam pontinhos carregando e a
  logo não aparecia. Agora a logo do ZIM OS aparece grande na tela
  enquanto o sistema carrega, sem linhas de comando.
- **Janelas**: antes não dava para minimizar, maximizar nem fechar
  os programas. Agora toda janela tem os botões **minimizar,
  maximizar e fechar** visíveis no canto, igual ao que você conhece.
- **Menu iniciar**: antes a tecla Windows abria o menu no meio da
  tela. Agora ele abre no **canto inferior esquerdo**, colado na
  barrinha, igual ao menu iniciar de verdade.
- **Visual**: papéis de parede novos e mais bonitos, barrinha com
  cantos arredondados, janelas e menus com o mesmo tema escuro e
  ciano do ZIM OS, fonte mais bonita.
- **Botão Instalar não abria nada**: clicar em Instalar ZIM OS
  não abria o menu de opções. Arrumado: agora o instalador abre
  de verdade, com as três opções (automático, do lado do Windows
  e manual). Se algo der errado ao abrir, aparece um aviso com o
  motivo, em vez de simplesmente não acontecer nada.
- **Drivers de computador antigo**: entraram drivers de vídeo
  Intel, AMD e NVIDIA antigos, firmware de Wi-Fi, rede e áudio de
  PC antigo e atualizações do processador, para funcionar em mais
  computadores. A ISO pode crescer um pouco por isso e pelo visual novo;
  o importante é o sistema instalado rodar leve, usando pouca
  memória e pouco processador, e isso continua igual.

## Versão 2.0 — Loja ZIM e atalhos iguais aos do Windows

### O que chegou

- **Loja ZIM**, a lojinha de aplicativos do ZIM OS: uma lista
  escolhida a dedo, em português, com botão **Instalar**. Tem abas
  **Recomendados**, **Gamer**, **Conversa**, **Criação**,
  **Emuladores** e **Utilidades**: Steam, Lutris, Heroic, Discord,
  OBS, editores, emuladores e mais.
- A loja é só a lista: **nada vem baixado na ISO**, que continua
  leve. Só baixa o que você escolher, dos repositórios oficiais do
  Debian. Quando o programa não existe no Debian (Discord, Heroic,
  VS Code), ela baixa do **site oficial** dele e avisa isso.
- Antes de baixar, a loja mostra o **tamanho** e pede confirmação.
  A instalação abre num terminal mostrando o progresso, sem
  esconder nada. Programa já instalado ganha botão **Desinstalar**,
  sem apagar suas configurações e arquivos.
- A Loja ZIM fica no menu iniciar, na barrinha de baixo e na área
  de trabalho (atalho: **Super+I**).
- **Atalhos iguais aos do Windows**, para quem vem de lá não
  estranhar: tecla **Windows** abre o menu iniciar, **Alt+Tab**
  troca de janela, **Alt+F4** fecha a janela, **Super+D** mostra a
  área de trabalho, **Super+L** bloqueia a tela, **Super+E** abre
  os arquivos, **Super+R** executa comando, **Ctrl+Shift+Esc** abre
  a Saúde do PC e **Print Screen** salva uma captura de tela em
  Imagens/Capturas.

### Melhorias

- Antes, Super+D abria a lista de aplicativos; agora ele mostra a
  área de trabalho, igual ao Windows. O menu iniciar abre na tecla
  Windows sozinha.
- A tela de boas-vindas agora ensina os atalhos principais.

## Versão 1.9 — Ver o log durante a instalação

### O que chegou

- Durante a instalação, embaixo da barra de progresso, agora tem o
  botão **Ver log de instalação**. Clicando nele, aparece o log ao
  vivo: as linhas reais do que o sistema está fazendo, etapa por
  etapa, com rolagem automática. Clicando de novo, o log esconde.
- Para quem não quer ver nada disso, nada muda: a tela continua
  simples, só com a barra de progresso e a etapa atual. O log
  começa escondido.
- Quando a instalação termina, dá para **salvar o log** num arquivo
  ou **copiar o log** para colar onde quiser, por exemplo para pedir
  ajuda.
- Se algo der errado, o log já abre sozinho na tela, com uma
  explicação simples do que falhou, para a pessoa não ficar no
  escuro.

## Versão 1.8 — Instalar manualmente, do seu jeito

### O que chegou

- O instalador agora tem **três opções**, como nos instaladores
  conhecidos: **Automático** (apaga o disco e instala só o ZIM OS),
  **Do lado do Windows** (mantém o Windows, com o aviso BETA) e
  **Manual (avançado)**, para quem sabe o que está fazendo.
- No **Manual**, você escolhe: tamanho da partição do sistema,
  tamanho do **swap** (a ajuda da memória RAM), arquivos pessoais
  (/home) separados ou não, e onde fica a inicialização.
- O swap pode ser **partição separada**, **arquivo dentro do
  sistema** ou **nenhum** (só o zram, que já vem ligado). O
  instalador mostra quanto de RAM o PC tem e recomenda um tamanho:
  até 8 GB de RAM, swap do tamanho da RAM; acima disso, 4 GB.
- Dá para usar só o **espaço livre** do disco, sem apagar as
  partições que já existem, ou apagar o disco inteiro e repartir
  do seu jeito. Antes ele mostra os discos e partições que existem.

### Segurança, sendo bem honesto

- O sistema precisa de pelo menos **15 GB**; abaixo disso o
  instalador para e explica. Se os tamanhos não couberem no disco
  ou no espaço livre, ele para também. Nada é forçado.
- Antes de aplicar, aparece um **resumo final** mostrando
  exatamente o que vai acontecer, e você confirma digitando a
  frase pedida. Se houver um Windows no disco que vai ser apagado,
  a confirmação é ainda mais forte: **APAGAR WINDOWS**.
- O modo manual ainda não foi testado numa instalação de verdade.
  Teste primeiro no VirtualBox, com backup feito.

## Versão 1.7 — Instalar do lado do Windows e modo de recuperação

### O que chegou

- **Instalador novo, bonito e com a marca do ZIM OS**, em português
  simples, passo a passo: boas-vindas, modo de instalação, seu
  usuário e senha, resumo e confirmação. Nada de tela genérica.
- **Instalar do lado do Windows**: o ZIM OS entra no espaço livre do
  Windows sem apagar nada dele. Ao ligar o computador, aparece um
  menu bonito do ZIM OS para escolher: ZIM OS ou Windows.
- **Reparar meu ZIM OS**: opção no menu da ISO e na área de
  trabalho para consertar a inicialização, conferir o disco e
  recuperar seus arquivos para um pendrive, sem formatar e sem
  perder nada.

### Segurança, sendo bem honesto

- Instalar do lado do Windows é a parte mais delicada. Por isso o
  instalador confere tudo antes: se o Windows estiver hibernando,
  se não houver espaço livre suficiente ou se o disco for de um
  formato antigo, ele **para e explica**, sem forçar nada.
- Ao clicar em **Instalar do lado do Windows**, aparece um aviso
  claro de que essa opção está em **BETA (fase de teste)**, pode ter
  bugs e o sistema ainda está em teste. Só continua quem apertar
  **Entendi, continuar**; dá para apertar **Voltar** sem mexer em nada.
- Faça backup dos arquivos importantes antes de instalar.
- Teste primeiro numa máquina virtual. No VirtualBox dá para
  simular: crie uma máquina com um disco, instale o Windows nela
  (ou deixe uma partição NTFS grande) e depois instale o ZIM OS
  do lado.
- O modo apagar o disco continua existindo e continua apagando
  tudo do disco escolhido. Ele pede confirmação forte.

## Versão 1.6 — Explicação antes de atualizar

### O que chegou

- Agora, antes de atualizar, aparece uma janela explicando muito bem
  o que chegou na atualização nova: as melhorias e os problemas que
  foram arrumados.
- Nessa janela você escolhe: **Atualizar agora** ou **Depois**.
  Nada é atualizado sem você aceitar.
- Clicar no aviso de atualização da barrinha de baixo abre essa
  explicação. Ele não atualiza direto.
- Se uma atualização nova não tiver explicação escrita, o ZIM OS
  avisa e não atualiza no escuro.

### Problemas arrumados

- Antes, a pessoa podia aceitar uma atualização sem saber direito o
  que estava chegando. Agora ela lê primeiro e decide depois.

## Versão 1.5 — Backup e atualização sem baixar a ISO de novo

### O que chegou

- **Backup com 1 botão**: copia seus arquivos e configurações para
  uma pasta ou pendrive que você escolher, e restaura depois com
  confirmação, sem apagar nada.
- **Atualizar sem baixar a ISO de novo**: o ZIM OS confere a versão
  nova no nosso GitHub, baixa só os arquivos que mudaram (poucos KB),
  mostra a lista e pede confirmação. Seus arquivos nunca são apagados.
- Depois ele oferece as atualizações do Debian pelo sistema oficial
  de pacotes, para segurança e programas.
- A barrinha de baixo avisa quando tem versão nova, e a versão do
  sistema aparece na janela **Saúde do PC**.

## Etapa 4 — Jogos, visual e boas-vindas

### O que chegou

- **MangoHud**: apertando Shift+F12 dentro do jogo, você vê o FPS
  (quantas imagens por segundo o jogo está mostrando).
- Ajustes prontos para **Proton/Steam**, para jogos rodarem melhor.
- **Steam, Lutris e Heroic com 1 clique** no menu. Eles só são
  baixados se você confirmar, para o sistema continuar leve.
- **Tela de boas-vindas** na primeira entrada, em português,
  explicando os atalhos principais.
- **Tema próprio do ZIM OS** (escuro com detalhes ciano) e menu
  mais bonito, com jogos, saúde do PC e bloquear tela.
- **Pós-instalação automática** leve no primeiro login do sistema
  já instalado no disco.
- **Aviso de atualização na barrinha**, sem baixar nada sozinho.
- **Tela de bloqueio com senha** (Super+L).
- **Saúde do PC num olhar**: processador, memória RAM, disco e
  temperatura, se o computador mostrar.

## Etapa 3 — Mais leve, logo na inicialização e Modo Jogo

### O que chegou

- **Logo do ZIM OS na inicialização**, com pontinhos de carregamento,
  sem aquele monte de linhas de comando aparecendo na tela.
- **zram**: uma ajuda para a memória RAM "esticar" em computador
  fraco, sem travar tão fácil.
- **Botão Modo Jogo** na barrinha e no menu: deixa o computador
  focado no jogo. Clicando de novo, desliga.
- **Proteção anti-travamento**: se a memória encher de verdade, o
  sistema age antes de travar tudo.
- **Firewall ligado de fábrica**, para proteger a rede, sem bloquear
  jogos nem a rede de casa.
- **Aplicativos de Windows (Wine)** só como opção no menu: não vem
  instalado, só baixa se você confirmar.
- Conferência da ISO com **SHA256**, para saber se o download veio
  certinho.

### Melhorias

- Saíram idiomas, manuais e documentos que quase ninguém usa
  (ficaram português e inglês).
- Firmware só do necessário, fontes enxutas, papéis de parede
  otimizados e limpeza final da compilação, para o sistema ficar
  mais leve.

## Correção do login automático

### Problemas arrumados

- A tela pedia usuário e senha no modo de teste, e nenhuma senha
  funcionava. Faltava a parte que cria o usuário **zim** e faz a
  entrada automática.
- Depois disso, ainda faltava colocar o usuário no grupo que autoriza
  entrar sem senha. Corrigido: agora entra direto na área de
  trabalho, sem pedir nada. Se um dia pedir, o usuário é **zim** e a
  senha é **live**.

## Etapa 2 — Barrinha, ícones, instalador e ISO bem menor

### O que chegou

- **Barrinha embaixo de verdade**: botão Menu que abre os
  aplicativos (tipo o iniciar), atalhos, janelas abertas, ícone de
  internet, bateria e relógio com data.
- **Ícones na área de trabalho**: Arquivos, Navegador, Terminal e
  Instalar ZIM OS.
- **Botão de instalar** próprio e leve. Atenção: ele apaga o disco
  escolhido inteiro, então teste primeiro numa máquina virtual.
- **4 papéis de parede** novos e leves, com opção no menu para
  trocar.

### Melhorias

- A ISO caiu de **1,17 GB para 696 MB**: abaixo da meta de 900 MB e
  pertinho da meta de 650 MB.

## Versão 1.0 — A primeira ISO do ZIM OS

### O que chegou

- Primeira versão do ZIM OS que gerou uma ISO de verdade, depois de
  corrigir os erros de compilação um por um.
- Sistema Linux gamer leve, baseado no Debian 13, com área de
  trabalho leve, navegador, drivers de vídeo e GameMode.
- Meta do projeto: usar menos de 900 MB de memória RAM e rodar bem
  liso em computador fraco.
