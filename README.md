<p align="center">
  <img src="assets/logo.svg" alt="ZIM OS Gaming" width="520">
</p>

<h1 align="center">ZIM OS</h1>

<p align="center">
  <strong>Um Linux gamer leve, feito para computador fraco rodar liso.</strong>
</p>

<p align="center">
  <img alt="Base Debian 13" src="https://img.shields.io/badge/base-Debian%2013-A81D33?style=flat-square">
  <img alt="Arquitetura amd64" src="https://img.shields.io/badge/arquitetura-amd64-35d9ff?style=flat-square">
  <img alt="Versão 1.6" src="https://img.shields.io/badge/vers%C3%A3o-1.6-35d9ff?style=flat-square">
  <img alt="Estado em desenvolvimento" src="https://img.shields.io/badge/estado-em%20desenvolvimento-f2c94c?style=flat-square">
</p>

O **ZIM OS** é um sistema operacional Linux próprio, baseado no
**Debian 13 (Trixie)** e pensado para quem tem um computador modesto, mas
quer uma área de trabalho bonita, rápida e preparada para jogar. Ele não é
um tema instalado por cima de outro Linux: a ISO inicia diretamente no
sistema live do ZIM OS, com identidade visual, sessão gráfica e
configurações próprias.

> **Transparência:** o ZIM OS foi criado com ajuda de inteligência
> artificial (IA), junto com o dono do projeto. Se você achar algum
> problema, avise a gente para arrumarmos.

## Nossas metas

| Meta | Objetivo |
|---|---|
| **Memória RAM** | Usar menos de **900 MB** em repouso. É uma meta do projeto, ainda sendo medida e otimizada. |
| **Tamanho da ISO** | Caminhar para cerca de **650 MB**, sem tirar o que o sistema precisa para funcionar bem. |
| **Desempenho** | Interface lisa em computador fraco, com pouco uso de processador e memória. |
| **Jogos** | Drivers de vídeo, GameMode e ferramentas de jogo prontas ou fáceis de instalar. |
| **Facilidade** | Português do Brasil, visual familiar e explicações simples antes de qualquer atualização. |

### Números já medidos

- A primeira ISO tinha **1,17 GB**.
- Depois do primeiro enxugamento, uma ISO medida ficou com **696 MB**.
- Uma compilação posterior, já com logo de inicialização e novos
  recursos, ficou com **761 MB**.

Ou seja: a meta de aproximadamente 650 MB ainda está aberta. A gente não
promete número sem medir.

## O que o ZIM OS já tem

### Área de trabalho

- **Barrinha inferior** com botão Menu, atalhos, janelas abertas,
  internet, bateria e relógio.
- **Ícones na área de trabalho**: Arquivos, Navegador, Terminal e
  Instalar ZIM OS.
- **Menu iniciar** mais bonito, com jogos, saúde do PC e bloqueio de tela.
- **Tema próprio do ZIM OS**, escuro com detalhes ciano.
- **Tela de boas-vindas** em português na primeira entrada.
- **4 papéis de parede leves**, com opção no menu para trocar.
- **Logo do ZIM OS na inicialização**, com carregamento e sem aquele
  monte de linhas de comando na tela.

### Desempenho e jogos

- **Botão Modo Jogo**, para deixar o computador focado no jogo.
- **zram**, para ajudar a memória RAM a “esticar” em computador fraco.
- **Proteção anti-travamento** quando a memória enche de verdade.
- **MangoHud**: aperte `Shift+F12` no jogo para ver o FPS.
- Ajustes prontos para **Proton/Steam**.
- **Steam, Lutris e Heroic com 1 clique** no menu. Eles só são baixados
  se você confirmar, para a ISO continuar leve.
- Opção para ativar suporte a **aplicativos de Windows (Wine)**. Também
  só baixa se você confirmar.

### Segurança, backup e atualização

- **Firewall ligado de fábrica**, sem bloquear jogos nem a rede de casa.
- **Tela de bloqueio com senha** (`Super+L`).
- **Backup com 1 botão**, para copiar arquivos e configurações para uma
  pasta ou pendrive e restaurar depois com confirmação.
- **Saúde do PC num olhar**: processador, memória RAM, disco e
  temperatura, quando o computador mostra essa informação.
- **Aviso de atualização na barrinha**, sem baixar nada sozinho.
- **Atualização sem baixar a ISO de novo**: o ZIM OS baixa só os
  arquivos que mudaram.
- Antes de atualizar, uma janela explica muito bem **o que chegou,
  quais foram as melhorias e quais problemas foram arrumados**. Você
  escolhe **Atualizar agora** ou **Depois**. Sem explicação escrita, o
  sistema não atualiza no escuro.

## Baixar e testar no VirtualBox

O ZIM OS ainda está **em desenvolvimento**. Teste primeiro numa máquina
virtual, sem instalar no seu computador de verdade.

1. Abra a aba **[Actions](https://github.com/joprozim/ZIM-OS/actions)**
   deste repositório.
2. Abra a compilação mais recente que passou.
3. Baixe o artefato **`zim-os-gaming-amd64-iso`**. Ele fica disponível
   por tempo limitado no GitHub.
4. Descompacte o arquivo baixado e confira se a ISO veio certinha com o
   `SHA256SUMS`.
5. No VirtualBox, crie uma máquina **Linux / Debian (64-bit)**.
6. Para um primeiro teste, use cerca de **1 núcleo** e **1,5 a 2 GB de
   RAM** na máquina virtual, sem tirar toda a memória do computador real.
7. Coloque a ISO no drive de CD virtual e ligue a máquina.
8. O modo live deve entrar direto na área de trabalho. Se um dia pedir
   usuário e senha, use usuário **`zim`** e senha **`live`**.

### Conferir se a ISO baixou certa

No Linux, dentro da pasta do download:

```bash
sha256sum -c SHA256SUMS
```

Se aparecer `OK`, o download está certinho. No Windows, use
`certutil -hashfile arquivo.iso SHA256` e compare o resultado com o texto
do arquivo `SHA256SUMS`.

## Instalar no computador

Na área de trabalho existe o ícone **Instalar ZIM OS**.

> **Atenção:** o instalador apaga o disco escolhido inteiro. Faça backup
> dos seus arquivos e teste antes no VirtualBox. Não instale no
> computador de verdade enquanto você não tiver certeza do disco escolhido.

Depois da instalação, a pós-instalação automática faz os ajustes leves do
primeiro login. O sistema instalado continua recebendo atualizações sem
precisar baixar uma ISO nova.

## Como funcionam as atualizações

Depois de instalado, ninguém precisa reinstalar o ZIM OS a cada novidade:

1. No menu, ou clicando no aviso da barrinha, abra **Atualizar ZIM OS**.
2. Ele confere a versão nova neste repositório do GitHub.
3. Antes de baixar qualquer coisa, mostra as novidades do arquivo
   **[NOVIDADES.md](NOVIDADES.md)**, em português simples.
4. Se você apertar **Atualizar agora**, ele baixa só os arquivos do ZIM
   OS que mudaram — scripts, tema e menu, geralmente poucos KB.
5. Seus arquivos pessoais nunca são apagados. Os arquivos antigos do
   sistema ganham cópia de segurança em
   `~/.local/share/zim-atualizacao-backup/`.
6. Depois, ele oferece as atualizações do Debian pelo sistema oficial de
   pacotes, para segurança e programas.

Toda atualização futura precisa ter uma entrada no
**[NOVIDADES.md](NOVIDADES.md)** antes de ser publicada, explicando o que
chegou, as melhorias e os problemas arrumados.

No futuro, o caminho ideal é um repositório próprio e assinado do ZIM OS.
Hoje, o atualizador busca os arquivos versionados deste GitHub, sem
compilar nada no computador do usuário.

## Requisitos para testar

Estes são valores recomendados para o primeiro teste em máquina virtual,
não uma promessa de mínimo absoluto:

- Computador ou máquina virtual **64-bit (amd64)**.
- Cerca de **1,5 a 2 GB de RAM** reservados para a máquina virtual.
- **1 núcleo** de processador para começar.
- Espaço livre para baixar e descompactar a ISO.
- Para instalar de verdade, um disco que possa ser apagado e backup dos
  arquivos importantes.

O consumo real de RAM e processador depende do hardware, dos drivers, da
resolução, do navegador e dos programas abertos. Por isso, a meta de
menos de 900 MB continua sendo medida e otimizada.

## Por dentro do ZIM OS

- **Base:** Debian 13 (Trixie), arquitetura amd64.
- **Interface:** Openbox + Tint2 + Rofi.
- **Entrada:** LightDM, com sessão própria **ZIM OS Gaming**.
- **Visual:** fundo escuro, linhas geométricas e acentos ciano.
- **Idioma:** português do Brasil.
- **Compilação da ISO:** Debian live-build pelo GitHub Actions.
- **Jogos pesados são opcionais:** Steam, Lutris, Heroic e Wine não vêm
  instalados por padrão, para não deixar a ISO gigante.

### Atalhos principais

| Atalho | O que faz |
|---|---|
| `Super+D` | Abrir aplicativos |
| `Super+R` | Abrir comandos |
| `Super+E` | Abrir arquivos |
| `Super+Enter` | Abrir terminal |
| `Super+L` | Bloquear a tela |
| `Shift+F12` | Mostrar ou esconder o FPS do MangoHud no jogo |

## Estado atual

O ZIM OS está em desenvolvimento ativo. A versão atual registrada é a
**1.6**. Já existem ISO inicializável, área de trabalho, instalador,
atualizador, backup e os recursos listados acima, mas ainda estamos
testando, medindo memória e cortando peso.

Antes de liberar para todo mundo baixar e instalar no computador de
verdade, ainda queremos validar melhor inicialização, rede, áudio, vídeo,
suspensão, instalação, atualização e desempenho em hardware real.

## Acompanhar o projeto

- **[NOVIDADES.md](NOVIDADES.md)** — o que chegou em cada atualização,
  em português simples.
- **[continuacao.txt](continuacao.txt)** — estado detalhado do
  desenvolvimento e próximas etapas.
- **[Actions](https://github.com/joprozim/ZIM-OS/actions)** — compilações
  da ISO e artefatos para baixar.

## Licença

A configuração e os scripts deste repositório são distribuídos sob a
licença MIT. Os pacotes incluídos mantêm suas próprias licenças. O nome e
a identidade visual **ZIM OS** são do projeto.
