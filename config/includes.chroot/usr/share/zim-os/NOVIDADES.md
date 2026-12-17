# Novidades do ZIM OS

Aqui a gente explica, em português simples, o que chegou em cada
atualização: o que é novo, o que melhorou e quais problemas foram
arrumados. Antes de atualizar, o ZIM OS mostra esta explicação na tela.
Você só atualiza se quiser, apertando **Atualizar agora**. Se não
quiser, aperta **Depois** e nada muda no seu computador.

> O ZIM OS foi criado com ajuda de inteligência artificial (IA), junto
> com o dono do projeto. Se você achar algum problema, avise a gente
> para arrumarmos.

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
