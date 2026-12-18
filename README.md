<p align="center"><img src="assets/logo.svg" alt="ZIM OS Gaming" width="420"></p>

# ZIM OS

**Um Linux gamer leve, feito para computador fraco rodar liso.**

O ZIM OS é uma distribuição própria construída a partir do Debian 13 (Trixie). A base Debian fornece os pacotes e a infraestrutura; a ISO do ZIM OS inicializa diretamente no seu próprio sistema live, com identidade visual, sessão gráfica e configurações próprias. Não é um tema ou aplicativo instalado por cima de outro Linux.

> **Transparência:** o ZIM OS foi criado com ajuda de inteligência
> artificial (IA), junto com o dono do projeto. Se você achar algum
> problema, avise a gente para arrumarmos.
>
> **Regra de atualização:** toda atualização futura precisa de uma
> entrada no [NOVIDADES.md](NOVIDADES.md), em português simples,
> explicando o que chegou, as melhorias e os problemas arrumados,
> **antes** de ser publicada. Sem explicação escrita, o atualizador
> não atualiza no escuro.

## Identidade

- **Nome:** ZIM OS
- **Edição:** Gaming
- **Base:** Debian 13 (Trixie), arquitetura amd64
- **Interface:** Openbox + Tint2 + Rofi
- **Visual:** fundo escuro, linhas geométricas e acentos ciano
- **Idioma padrão pretendido:** Português do Brasil

## O que já está configurado

- Wallpaper vetorial próprio em `/usr/share/backgrounds/zim-os/zim-gaming.svg`.
- Tema Rofi escuro/neon para busca de aplicativos, comandos e janelas.
- Sessão LightDM chamada **ZIM OS Gaming**, iniciando Openbox.
- Atalhos iguais aos do Windows (veja a lista completa abaixo).
- Inicialização do wallpaper, compositor, painel e indicador de rede.
- Pacotes de firmware declarados explicitamente na lista do sistema.

Essas configurações foram adicionadas ao repositório, mas ainda precisam ser validadas dentro de uma ISO inicializada.

## Metas de engenharia

| Área | Meta |
|---|---|
| RAM em repouso | abaixo de 1 GB em hardware de referência |
| Responsividade | interface fluida em computadores modestos |
| Segurança | manter atualizações e proteções essenciais |
| Aplicativos | navegador, arquivos, terminal e ferramentas de sistema |
| Jogos | preparar suporte a Mesa/Vulkan e controles; jogos serão opcionais |
| Instalação | gerar ISO live inicializável e documentar instalação |

O consumo real depende de drivers, GPU, serviços, memória compartilhada, navegador e aplicativos abertos. Não prometemos um número até medi-lo em uma máquina virtual e em hardware real.

## Estrutura

```
.
├── README.md
├── continuacao.txt
├── auto/
│   ├── config
│   ├── build
│   └── clean
└── config/
    ├── package-lists/
    └── includes.chroot/
        ├── etc/
        │   ├── lightdm/
        │   └── xdg/
        └── usr/share/
            ├── backgrounds/zim-os/
            ├── rofi/themes/
            └── xsessions/
```

## Construir a ISO

### Compilação automática pelo GitHub Actions

O repositório inclui o workflow `.github/workflows/build-iso.yml`. Na página do GitHub, abra **Actions**, selecione **Build ZIM OS ISO** e use **Run workflow** para iniciar manualmente. O workflow executa diretamente na máquina virtual Ubuntu do GitHub Actions (sem container Docker), instala `live-build` e `debootstrap`, e roda a configuração e a compilação com privilégios de administrador.


O `auto/config` define explicitamente `--initsystem systemd` e deixa de passar `--debian-installer none`: o live-build já usa como padrão uma imagem sem instalador. Isso evita a etapa binária que rejeitou a variante `none` nesta versão instalada no runner.

O `auto/config` define explicitamente `--initsystem systemd`. Assim, o próprio live-build gera a lista de pacotes do sistema live com `live-config-systemd`, em vez de selecionar `live-config-sysvinit`. Os pacotes `live-config` e seu backend não são duplicados na lista personalizada; essa seleção fica sob controle do live-build.

A configuração desativa a entrada automática de segurança antiga do live-build e adiciona explicitamente o repositório correto `trixie-security` para a compilação e para o sistema final. Também desativa a descoberta automática de firmware do live-build: a versão instalada tenta baixar `Contents-amd64.gz` de um caminho antigo que retorna 404. Os pacotes de firmware necessários já estão declarados na lista do ZIM OS (`firmware-linux` e `firmware-linux-free`), então essa descoberta duplicada não é necessária. A instalação de firmware continua habilitada pelos pacotes explícitos.

Se tudo der certo, a ISO e o checksum são publicados como artefato por 7 dias. Commits em `auto/` ou `config/` também iniciam uma compilação.

A presença do workflow não significa que a ISO já foi gerada: é necessário aguardar uma execução concluída com sucesso e conferir o artefato.

**Ambiente recomendado:** Debian 13 amd64 atualizado, com conexão à internet e pelo menos 20 GB livres. A compilação deve ser feita em uma máquina virtual descartável ou computador de desenvolvimento, nunca no sistema principal.

1. Instale as ferramentas:

   ```bash
   sudo apt update
   sudo apt install -y live-build
   ```

2. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/joprozim/ZIM-OS.git
   cd ZIM-OS
   ```

3. Gere a configuração e construa:

   ```bash
   chmod +x auto/config auto/build auto/clean
   sudo ./auto/config
   sudo ./auto/build
   ```

4. O live-build deverá produzir a ISO no diretório do projeto. O nome exato depende da configuração e da versão do live-build.

Para limpar os artefatos da compilação:

```bash
sudo ./auto/clean
```

## Decisões importantes

- A primeira versão usa Openbox para reduzir o peso da sessão.
- Steam, Proton, launchers e jogos não serão instalados por padrão: são opcionais e podem consumir bastante espaço.
- Não desativaremos atualizações, paginação ou mecanismos de segurança apenas para melhorar números de benchmark.
- Antes de distribuir uma ISO, verificaremos inicialização, rede, áudio, vídeo, suspensão, instalação e atualizações.

## Testes de memória

Registrar em cada teste:
- RAM total e RAM disponível;
- consumo após login e após cinco minutos sem interação;
- serviços ativos;
- uso de swap;
- resolução e driver gráfico;
- aplicativos abertos.

Usar `free -h`, `systemd-analyze` e `ps_mem` (quando instalado). Comparar sempre a mesma VM, com a mesma quantidade de RAM e os mesmos recursos gráficos.

## Licença

A configuração e os scripts deste repositório são distribuídos sob a licença MIT. Os pacotes incluídos mantêm suas próprias licenças. O nome e a identidade visual ZIM OS são do projeto.

## Conferir se a ISO baixou certa

Junto da ISO vem o arquivo `SHA256SUMS`. No Linux, na pasta do download:

```bash
sha256sum -c SHA256SUMS
```

Se aparecer `OK`, o download esta certinho. No Windows, use
`certutil -hashfile arquivo.iso SHA256` e compare com o texto do arquivo.

## Atualizar sem baixar a ISO de novo

Depois de instalado, ninguém precisa baixar ISO nova a cada atualização:

1. No menu (ou clicando no aviso da barrinha), abra **Atualizar ZIM OS**.
2. Antes de qualquer coisa, ele mostra uma janela explicando muito bem
   o que chegou na atualização (melhorias e problemas arrumados, do
   arquivo [NOVIDADES.md](NOVIDADES.md)), com os botões **Atualizar
   agora** e **Depois**. Nada é atualizado sem a pessoa aceitar, e se
   a versão nova não tiver explicação escrita, ele avisa e não
   atualiza no escuro.
3. Aceitando, ele baixa só os arquivos do ZIM OS que mudaram
   (scripts, tema, menu — poucos KB) e mostra a lista.
   Arquivos pessoais nunca são apagados, e os arquivos antigos do sistema
   ganham cópia de segurança em `~/.local/share/zim-atualizacao-backup/`.
4. Em seguida ele oferece as atualizações do Debian pelo APT (segurança e
   programas), pelos repositórios oficiais.

A versão instalada fica em `/usr/share/zim-os/version` e aparece na
janela **Saúde do PC**. A barrinha avisa quando tem versão nova.

> Futuro: um repositório APT próprio e assinado do ZIM OS (pacote
> `zim-os-config`) é o caminho ideal quando houver hospedagem; hoje o
> atualizador busca os arquivos versionados deste repositório no GitHub,
> sem compilar nada no computador do usuário.

## Backup com 1 botão

No menu ou na barrinha, **Backup do ZIM OS** copia seus arquivos e
configurações para uma pasta ou pendrive escolhido, e restaura depois
com confirmação, sem apagar nada.


## Instalar: automático, do lado do Windows ou manual (1.9)

O instalador do ZIM OS é próprio, bonito e em português simples, com
três opções, como nos instaladores conhecidos:

1. **Automático**: apaga o disco escolhido e instala só o ZIM OS.
2. **Do lado do Windows**: mantém o Windows, encolhendo só o espaço
   livre dele, com menu de inicialização do ZIM OS para escolher o
   sistema ao ligar. Aparece um aviso **BETA (fase de teste)** antes,
   com botões **Entendi, continuar** / **Voltar**.
3. **Manual (avançado)**: para quem sabe o que está fazendo. Mostra
   os discos e partições existentes e deixa escolher o tamanho do
   sistema (mínimo 15 GB), o **swap** — partição separada, arquivo
   dentro do sistema ou nenhum, com recomendação conforme a RAM
   (até 8 GB de RAM, swap do tamanho da RAM; acima, 4 GB) —,
   /home separado ou não, e onde fica a inicialização. Dá para usar
   só o espaço livre não particionado ou apagar o disco e repartir.
   Antes de aplicar, um resumo final mostra exatamente o que vai
   acontecer; apagar um disco com Windows exige digitar
   **APAGAR WINDOWS**.

Durante a instalação, a tela mostra a barra de progresso e a etapa
atual, com um botão **Ver log de instalação** embaixo: clicando nele,
aparece o log ao vivo do que está sendo instalado (clicando de novo,
esconde; ele começa escondido para a tela ficar simples). Ao terminar,
dá para salvar ou copiar o log; se algo der errado, o log abre sozinho
com uma explicação simples do que falhou.

Se algo parecer arriscado ou não couber, o instalador para e explica,
sem forçar. Faça backup antes e teste em máquina virtual primeiro:
partição é a parte mais delicada, e o modo manual ainda não foi
testado numa instalação real.


A ISO também tem **Reparar meu ZIM OS**: conserta a inicialização,
confere o disco e recupera arquivos para um pendrive, sem formatar.

> O ZIM OS foi criado com ajuda de inteligência artificial (IA),
> junto com o dono do projeto.

## Loja ZIM e atalhos iguais aos do Windows (2.0)

A **Loja ZIM** é a lojinha de aplicativos do ZIM OS: lista curada em
português, com botão **Instalar** e abas **Recomendados**, **Gamer**,
**Conversa**, **Criação**, **Emuladores** e **Utilidades** (Steam,
Lutris, Heroic, Discord, OBS, editores, emuladores e mais). Ela fica
no menu iniciar, na barrinha e na área de trabalho.

- A loja é só a lista/interface: nada vem baixado na ISO, que continua
  leve. Só baixa o que a pessoa escolher.
- Programas que existem no Debian vêm dos repositórios oficiais.
  Discord, Heroic e VS Code não existem no Debian: baixam do site
  oficial de cada um, e a loja avisa isso antes.
- Antes de baixar, a loja mostra o tamanho e pede confirmação; a
  instalação aparece num terminal, com o progresso à vista.
- Programa já instalado mostra **Desinstalar**, sem apagar
  configurações e arquivos pessoais.

Atalhos iguais aos do Windows, para quem vem de lá não estranhar:

| Atalho | O que faz |
|---|---|
| Tecla Windows (Super) | Abre o menu iniciar |
| Alt+Tab | Troca de janela (Alt+Shift+Tab volta) |
| Alt+F4 | Fecha a janela |
| Super+D | Mostra a área de trabalho |
| Super+L | Bloqueia a tela |
| Super+E | Abre os arquivos |
| Super+R | Executar comando |
| Ctrl+Shift+Esc | Saúde do PC (monitor de tarefas) |
| Print Screen | Captura de tela em Imagens/Capturas |
| Super+I | Loja ZIM |
| Super+Enter / Ctrl+Alt+T | Terminal |
| Shift+F12 (no jogo) | Mostra o FPS (MangoHud) |

> O ZIM OS foi criado com ajuda de inteligência artificial (IA),
> junto com o dono do projeto.

## Versão 2.2 — Todos os drivers antigos + telinha para limpar

O sistema vem com **todos os drivers antigos** (vídeo Intel/AMD/
NVIDIA e bem antigos, áudio, Wi-Fi/rede de várias marcas,
Bluetooth, microcódigo Intel/AMD) para funcionar em qualquer PC.
Depois de instalado, a tela de boas-vindas e o menu **Drivers
(limpar os antigos)** mostram quais drivers estão em uso neste
computador e oferecem desinstalar os não usados, deixando só os
que funcionam aqui. Driver em uso ou essencial nunca é removido,
e a limpeza é simulada antes: se algo a mais fosse sair junto,
ela é cancelada com aviso. A ISO pode crescer com os drivers;
leve tem que ser o sistema instalado rodando.

## Versão 2.1 — Correções do teste no pendrive

Testado pelo dono num PC de verdade, pelo pendrive. Correções:
menu de inicialização bonito e sem opções duplicadas, logo do
ZIM OS aparecendo ao ligar, botões minimizar/maximizar/fechar
nas janelas, menu iniciar no canto junto da barrinha, visual
novo (papéis de parede, ícones, fonte, tema), drivers para
hardware antigo e o botão **Instalar ZIM OS** abrindo de verdade
com as três opções de instalação.

A ISO pode crescer um pouco com drivers e visual; o importante
é o sistema instalado rodar leve, com pouca RAM e pouco
processador. Detalhes em [NOVIDADES.md](NOVIDADES.md).
