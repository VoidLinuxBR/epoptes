# Epoptes no VoidBR e no Chili Linux

O Epoptes é um programa para administrar e acompanhar um laboratório de informática: o professor vê as telas dos alunos em miniatura, observa ou assume uma tela, transmite a própria tela, manda mensagens, bloqueia telas, executa comandos e liga, reinicia ou desliga as máquinas.

Esta versão é a do Epoptes oficial (epoptes.org) com as mudanças do VoidBR: suporte a Wayland nos clientes, funcionamento com runit (Void) e systemd (Arch/Chili), diagnóstico, selos de estado e outras melhorias descritas abaixo.

No menu Abrir terminal: "Terminal do aluno (na minha tela)" abre na tela do professor um terminal que roda na máquina do aluno, como o usuário logado; "Terminal root do aluno (na minha tela)" é o mesmo, como root; "Terminal root na tela do aluno" abre o terminal de root na própria tela do aluno (para quem está sentado nela). No Epoptes original eram "Usuário, localmente", "Raiz, localmente" e "Raiz, remotamente".

Os terminais abrem com fundo escuro e fonte maior. O Abrir terminal usa o terminal escolhido em Configurações > Aparência: o padrão é o xfce4-terminal e, sem ele, o xterm; também dá para escolher Konsole, GNOME Terminal, kitty, Alacritty ou foot, se estiverem instalados. A fonte acompanha o zoom da interface (A−/A+) na hora de abrir; no xfce4-terminal, Ctrl + e Ctrl − mudam a fonte com ele já aberto. Nos clientes, o terminal de root e o compartilhado usam o xfce4-terminal e, sem ele, o xterm.

A base é o Epoptes oficial do ramo main (23.08 com as correções de 2025: Python 3.13+, portas em sequência para facilitar o firewall, Wake-on-LAN em todas as placas de rede, detecção de CPU e vídeo no Raspberry Pi, entre outras).

## Pacotes

| | Void (VoidBR) | Arch (Chili Linux) |
|---|---|---|
| Servidor (máquina do professor) | voidbr-epoptes | chili-epoptes |
| Cliente (máquinas dos alunos) | voidbr-epoptes-client | chili-epoptes-client |

Repositório: github.com/voidlinuxbr/epoptes (gera os dois pacotes).

## Instalação do servidor

**Void:**

    sudo xbps-install -S voidbr-epoptes
    sudo ln -s /etc/sv/epoptes /var/service/

**Arch/Chili:**

    sudo pacman -S chili-epoptes

No Arch, a instalação já habilita e inicia o serviço e cria o certificado.

**Grupo epoptes:** só quem está no grupo epoptes pode abrir a interface. A instalação, no Void e no Arch, cria o grupo e põe nele o usuário que instalou. Para outro usuário:

    sudo usermod -aG epoptes nome-do-usuario

O grupo só vale depois de sair da sessão e entrar de novo; no GNOME, reinicie a máquina (o systemd --user continua rodando com os grupos antigos). Se abrir o epoptes antes disso, ele mostra um aviso explicando.

**Certificado:** o servidor usa o certificado /etc/epoptes/server.crt, criado na instalação. Se ele for recriado (por exemplo, reinstalando o servidor do zero), cada cliente precisa buscar o novo (veja "Instalação do cliente").

**Porta:** o servidor escuta na porta TCP 789 (PORT= em /etc/default/epoptes). Libere essa porta no firewall do servidor para a rede dos clientes.

## Instalação do cliente

**Void:**

    sudo xbps-install -S voidbr-epoptes-client

**Arch/Chili:**

    sudo pacman -S chili-epoptes-client

Depois, em cada cliente:

1. Indique o servidor em /etc/default/epoptes-client, na linha SERVER= (nome ou IP; um IP do Tailscale também serve). Sem isso, o cliente procura uma máquina chamada "server".
2. Busque o certificado do servidor:

        sudo epoptes-client -c

3. Habilite o serviço do cliente. No Void:

        sudo ln -s /etc/sv/epoptes-client /var/service/

   No Arch a instalação já habilita; se precisar:

        sudo systemctl enable --now epoptes-client

4. Entre na sessão gráfica. A conexão da sessão sobe sozinha no login: pelo autostart (/etc/xdg/autostart/epoptes-client.desktop) em GNOME, KDE e XFCE, ou pelo vigia de sessões nos ambientes sem autostart (veja abaixo).

## Como o cliente se conecta

Cada cliente abre duas conexões com o servidor:

- **Conexão do root**, pelo serviço (runit ou systemd). Existe desde o boot, mesmo sem ninguém logado. É por ela que funcionam desligar, reiniciar e o terminal de root.
- **Conexão da sessão**, aberta no login do usuário. É por ela que funcionam a miniatura, o Monitorar usuário, o Auxiliar usuário, as mensagens e bloquear a tela.

Se só existe a conexão do root, a máquina aparece com o ícone "std" e sem miniatura.

### Vigia de sessões (Umbriel, Sway, Hyprland, river, i3...)

Só alguns ambientes rodam o autostart do XDG (GNOME, KDE, XFCE...). Em compositores como Umbriel, Sway, Hyprland, river, labwc, e em gerenciadores de janela X11 como i3 e dwm, a conexão da sessão não subiria sozinha.

Por isso o serviço do cliente (a conexão do root) roda um vigia: a cada 10 segundos ele procura usuários com sessão gráfica (WAYLAND_DISPLAY ou DISPLAY local, sem contar ssh -X) e sem conexão de sessão. Se a conexão não aparecer em 30 segundos, ele inicia o epoptes-client como aquele usuário, com o ambiente da sessão dele. Onde o autostart existe, a conexão chega antes e o vigia não faz nada.

O vigia é configurado em /etc/default/epoptes-client:

| Opção | Padrão | O que faz |
|---|---|---|
| SESSION_WATCH | true | false desliga o vigia |
| SESSION_WATCH_INTERVAL | 10 | segundos entre as verificações |
| SESSION_WATCH_GRACE | 30 | segundos de espera pelo autostart antes de subir a conexão |

Depois de mudar, reinicie o serviço (sudo sv restart epoptes-client no Void, sudo systemctl restart epoptes-client no Arch). O `epoptes-client --check` como root mostra se o vigia está ativo.

Com o vigia desligado, a alternativa é pôr o epoptes-client no autostart do próprio compositor. Exemplos:

| Ambiente | Arquivo | Linha |
|---|---|---|
| Umbriel | ~/.config/umbriel/config.toml | na tabela [general]: autostart = ["/usr/sbin/epoptes-client"] |
| Hyprland | ~/.config/hypr/hyprland.conf | exec-once = /usr/sbin/epoptes-client |
| Sway / i3 | ~/.config/sway/config, ~/.config/i3/config | exec /usr/sbin/epoptes-client |

## Usando a janela principal

### Clientes e grupos

A coluna "Grupos" tem "Clientes detectados" (todos os conectados) e os grupos que você criar com o botão +. Para pôr uma máquina num grupo, arraste-a para o grupo ou use o item de adicionar ao grupo, no menu Clientes. O menu Etiquetas muda o texto embaixo de cada máquina (nome da máquina, do usuário ou os dois). A barra embaixo, com as lupas, muda o tamanho das miniaturas.

Sem nenhuma máquina selecionada, os comandos valem para todas as do grupo; com uma ou mais selecionadas, só para elas.

### Selos de estado

Embaixo do nome de cada máquina aparece um selo:

| Selo | O que quer dizer |
|---|---|
| Wayland · Hyprland, X11 · XFCE... | tudo certo; tipo de sessão e ambiente |
| Sem usuário logado | só a conexão do root; ninguém entrou na sessão gráfica |
| ⚠ Sessão não conectou (usuário) | alguém entrou, mas a sessão não conectou |
| ⚠ Sessão duplicada ×N | o mesmo usuário com mais de uma conexão de sessão |
| ⚠ Sem conexão do root | o serviço epoptes-client da máquina não está conectado |
| ⚠ Miniatura falhou | a captura da tela falhou no cliente; o motivo aparece na dica |
| ⚠ Cliente desatualizado | os arquivos do pacote do cliente (voidbr-epoptes-client ou chili-epoptes-client) são outros que os que vieram com o servidor (a receita grava um hash deles nos dois pacotes); só mudar a versão do pacote não acende o selo, e cliente de antes do hash não ganha selo |

O aviso "Sessão não conectou" costuma ser o grupo epoptes, o autostart (ou o vigia de sessões desligado) ou o certificado, e pode levar até uns 20 segundos para aparecer depois do login. Em ambientes sem autostart, o vigia leva até uns 40 segundos para subir a conexão.

### Dica

Parando o mouse sobre uma máquina aparece uma dica com IP, MAC, versão do cliente (e do pacote dele), estado das duas conexões, usuários logados, se o Monitorar usuário funciona naquela máquina e, quando há problema, o que fazer.

### Menu Clientes

- **Atualizar informações** (F5, também no botão direito sobre a máquina) pergunta de novo a versão, a sessão e os usuários logados das máquinas selecionadas (ou de todas do grupo) e redesenha os selos, sem reabrir o Epoptes. O servidor também faz isso sozinho quando a conexão do root de um cliente volta (depois de atualizar o pacote dele, por exemplo).
- **Diagnosticar cliente...** roda o epoptes-client --check na máquina selecionada e mostra o resultado colorido, com os botões Rodar de novo e Copiar. Precisa do cliente atualizado (com o --check). A janela tem duas abas: "Diagnóstico", com o --check, e "Registros", com as últimas linhas dos registros da máquina: o que o vncviewer da transmissão, o Monitorar/Auxiliar usuário (x11vnc, wayvnc, socat, servidor VNC do GNOME, krfb) e a última miniatura que falhou disseram. É ali que aparece o motivo quando algo não abre no aluno, como "Authorization required" ou "Conexão recusada". Os registros ficam na pasta de estado de cada conexão no cliente ($XDG_RUNTIME_DIR/epoptes-client, ou /tmp/epoptes-client-<uid> para o root) e são refeitos a cada uso. O botão Copiar leva as duas abas juntas.
- **Reconectar sessão** refaz a conexão da sessão da máquina selecionada: ela some da lista por alguns segundos e volta. Numa sessão duplicada, só encerra a conexão escolhida; a dica diz qual é a mais antiga (a que deve ficar).
- **Informações** e **Desempenho da rede** são as do Epoptes original.

### Monitorar usuário e Auxiliar usuário

**Monitorar usuário** só mostra a tela do aluno; **Auxiliar usuário** deixa usar o mouse e o teclado dele. O duplo clique numa máquina é o Auxiliar usuário. Funciona em X11 (x11vnc), em Hyprland, Sway e outros compositores wlroots (wayvnc) , no GNOME com Wayland (servidor VNC do próprio GNOME) e no KDE Plasma com Wayland (krfb); veja abaixo. Antes de abrir, o epoptes avisa as máquinas que não têm como atender e por quê, e as deixa de fora.

### Barra de ferramentas

Os botões ficam em grupos, com o nome em cima: Ver o aluno (Monitorar usuário, Auxiliar usuário), Transmitir (Transmitir tela, Parar), Comunicar (Mensagem, Executar, Terminal: o clique abre o Terminal root do aluno na tela do professor, e a setinha tem as três opções de terminal), Restringir (Bloquear, Desbloquear), Cliente (Informações, Diagnosticar, Reconectar sessão), Energia (Ligar, Encerrar sessão, Reiniciar, Desligar) e Epoptes (Configurações). Diagnosticar só fica ativo com uma máquina selecionada; Reconectar sessão, só se ela tiver conexão de sessão.

A seta ao lado do botão de parar tem duas opções: **Parar em todos os alunos** (o mesmo que clicar no botão) e **Parar só nos selecionados**, em que a transmissão continua nos outros. Quando o último aluno para de receber, o servidor da transmissão desliga sozinho.

### Zoom

Os botões A−, 100% e A+ da barra (no grupo Epoptes, ao lado de Configurações; o do meio mostra o tamanho atual e volta ao normal), os itens Aumentar fonte, Diminuir fonte e Tamanho normal, no menu Configurações, e os atalhos Ctrl +, Ctrl − e Ctrl 0 aumentam e diminuem a fonte e os ícones de todas as janelas do epoptes, de 70% a 200%. O tamanho escolhido fica salvo (font_scale em ~/.config/epoptes/settings).

### Configurações

O menu **Configurações > Configurações do Epoptes...** reúne os ajustes da interface. Tudo vale na hora e fica guardado na seção [GUI] do ~/.config/epoptes/settings de cada professor. O botão **Restaurar padrões** volta tudo ao padrão (menos o título das mensagens).

| Aba | Configuração | Padrão |
|---|---|---|
| Miniaturas | intervalo nos clientes GNOME com Wayland | 60 s |
| Miniaturas | intervalo nos demais clientes | 5 s (THUMBSHOT_MS do sistema) |
| Auxiliar e mensagens | prender teclado e mouse do aluno | desligado |
| Auxiliar e mensagens | título e formatação das mensagens | o da última |
| Aparência | tamanho da fonte e dos ícones | 100% |
| Aparência | nome real dos usuários nas etiquetas | desligado |
| Aparência | terminal do Abrir terminal | automático (xfce4-terminal; sem ele, xterm) |
| Aparência | tema: o do sistema, escuro, ou escuro com alto contraste (fundo preto, texto branco, seleção amarela) | o do sistema |
| Avançado | conferir os usuários logados a cada | 20 s |

No GNOME, cada miniatura pisca a tela e toca o som de câmera no aluno; por isso lá o intervalo é maior. O intervalo dos demais clientes que vale para todos os professores fica em /etc/default/epoptes (THUMBSHOT_MS, em milissegundos); o da janela vale só para o professor que o ajustou.

### Diagnosticar servidor

O menu **Configurações > Diagnosticar servidor...** confere o lado do professor, na mesma janela do Diagnosticar cliente: 1. instalação (twistd, socat, x11vnc, vncviewer, openssl), 2. serviço epoptes (habilitado no boot, rodando, escutando na 789 e o socket da interface), 3. certificado (existe e não venceu), 4. o professor no grupo epoptes, 5. o que a transmissão de tela precisa nesta sessão (x11vnc no X11; no Wayland, o servidor VNC do GNOME, o krfb com o patch do VoidBR no Plasma ou o wayvnc nos wlroots) 6. firewall (se há algum ativo e que portas liberar: 789, 5500–5599 e 5900–5999) e 7. a última transmissão no Wayland, com a hora de cada etapa (início, captura pronta, transmitindo e a primeira imagem saindo do x11vnc, medida pelo `vnc-primeira-imagem`, que se conecta como mais um aluno), para ver onde está a demora. No aluno, a aba Registros do Diagnosticar cliente mostra cada linha do visualizador com a hora (com milésimos): quando abriu, conectou e recebeu a primeira imagem. As regras do firewall só são conferidas rodando com sudo: `sudo sh /usr/share/epoptes/server-check` (com sudo, o grupo e o registro conferidos são os de quem chamou o sudo; a parte da sessão só aparece sem sudo). Só a entrada é conferida (a cadeia INPUT do iptables e as cadeias "hook input" do nftables). Firewall ativo que não bloqueia nada na entrada conta como OK, e também quando os alunos conectados chegam por interfaces liberadas inteiras (como `-A INPUT -i br0 -j ACCEPT` ou a do Tailscale).

### Ajuda

Ajuda > Manual do VoidBR (ou F1) mostra este texto. Ajuda > Sobre mostra os créditos.

## Suporte a Wayland nos clientes

| Ambiente do aluno | Miniatura | Monitorar/Auxiliar usuário |
|---|---|---|
| X11 (qualquer ambiente) | sim | sim (x11vnc) |
| Hyprland, Sway, river, labwc | sim (grim) | sim (wayvnc) |
| GNOME com Wayland | a cada 60 s (portal) | sim (VNC do GNOME) |
| KDE Plasma com Wayland | sim (spectacle) | sim (krfb com o patch do VoidBR) |

As outras funções (mensagem, bloquear tela, terminal) seguem o Epoptes original e não foram testadas no Wayland.

## Transmitir tela com o professor no Wayland

No X11, o Epoptes transmite a tela do professor com o x11vnc, que lê a tela do X. No Wayland não há tela do X para ler, então o servidor faz assim:

1. sobe um servidor VNC local, só de visualização, que lê a tela Wayland:
   - **GNOME**: o servidor VNC do próprio GNOME (gnome-remote-desktop), com uma senha descartável guardada na coleção "session" do chaveiro;
   - **KDE Plasma**: o krfb do VoidBR (com o patch do portal), com uma configuração própria e uma senha descartável, sem mexer no ~/.config/krfbrc nem na carteira do professor;
   - **Hyprland, Sway e outros wlroots**: o wayvnc, escutando só em 127.0.0.1;
2. sobe o x11vnc no modo repetidor (-reflect), que é o único visualizador desse servidor local e repassa a tela a todos os alunos, com a porta e a senha de sempre do Epoptes.

Os alunos não mudam nada: recebem a transmissão do mesmo jeito que de um professor no X11. O servidor VNC do GNOME só aceita um visualizador por vez; por isso o repetidor é necessário.

| Sessão do professor | Pacotes no servidor |
|---|---|
| X11 | x11vnc |
| GNOME com Wayland | x11vnc, gnome-remote-desktop, libsecret (secret-tool) |
| Hyprland, Sway e outros wlroots | x11vnc, wayvnc |
| KDE Plasma com Wayland | x11vnc, krfb (o do VoidBR) |

- No GNOME, enquanto transmite, aparece no canto superior direito do professor o indicador de tela compartilhada. Clicar nele para parar encerra a transmissão.
- Se o compartilhamento de tela do GNOME já estiver ligado (Configurações > Sistema > Área de trabalho remota), a transmissão não abre; desligue-o antes.
- Se faltar algum pacote ou o servidor VNC local não subir, o Epoptes mostra o motivo numa janela; o registro completo fica em ~/.config/epoptes/broadcast-wayland.log.
- Parar transmissões (ou fechar o Epoptes) desfaz tudo: devolve a configuração do compartilhamento de tela do GNOME e apaga a senha do chaveiro.

### Nos alunos

No aluno, quem abre a transmissão é a conexão da sessão gráfica (a do usuário logado); a conexão do root só é usada quando não há ninguém logado. No Epoptes original é o contrário, mas o root não consegue abrir janela no Xwayland de vários compositores Wayland (no Umbriel o vncviewer do root morria com "Authorization required" e nada aparecia). O vncviewer (TigerVNC) é um programa X11: nas sessões Wayland ele roda pelo Xwayland, que é dependência do cliente.

Se o servidor tiver firewall, além da 789 libere para a rede dos alunos as portas 5500 a 5599 (o visualizador do Monitorar/Auxiliar usuário, a partir da 5500) e 5900 a 5999 (a transmissão, a partir da 5900); senão o vncviewer do aluno recebe "Conexão recusada" e nada aparece.

## GNOME com Wayland

O GNOME não deixa programas de fora capturarem a tela. O x11vnc e o wayvnc não funcionam nele, e desde o GNOME 41 a captura interna do GNOME Shell é recusada a outros programas ("Screenshot is not allowed"). Por isso, no GNOME, o Epoptes usa dois serviços do próprio GNOME: o portal de captura, para a miniatura, e o servidor VNC do GNOME (gnome-remote-desktop), para Monitorar usuário e Auxiliar usuário.

### Pacotes no cliente

| Pacote | Para quê |
|---|---|
| xdg-desktop-portal-gnome | miniatura (portal de captura) |
| gnome-remote-desktop | Monitorar usuário e Auxiliar usuário |
| libsecret (secret-tool) | guardar a senha do Monitorar/Auxiliar usuário no chaveiro |

No Void, instale com:

    sudo xbps-install -S xdg-desktop-portal-gnome gnome-remote-desktop libsecret

No Arch/Chili eles aparecem como dependências opcionais do chili-epoptes-client:

    sudo pacman -S --asdeps xdg-desktop-portal-gnome gnome-remote-desktop libsecret

Eles não são dependência obrigatória do pacote do cliente, porque só servem em clientes com GNOME e trazem bastante coisa junto. Sem eles, o servidor avisa: o selo "Miniatura falhou" e a dica mostram o pacote que falta, e o Monitorar usuário avisa antes de abrir.

### Miniatura: o portal de captura

- Na primeira miniatura, o GNOME pergunta ao aluno "Permitir que aplicativos façam capturas de tela?". Clique em **Permitir**. A escolha fica gravada e não é perguntada de novo; ela pode ser mudada depois em Configurações > Privacidade.
- Cada captura faz o GNOME **piscar a tela e tocar o som de câmera** no aluno. É o aviso de captura do próprio GNOME e não dá para desligar pelo portal. Por isso, nos clientes GNOME, a miniatura se atualiza só **a cada 60 segundos** (nos outros, a cada 5). Para mudar, use Configurações > Configurações do Epoptes..., aba Miniaturas, no servidor (mínimo de 5 s).
- O arquivo que o portal gera é apagado logo em seguida, então nada se acumula em Imagens.
- O portal só oferece a captura se a configuração dele mandar o GNOME para o backend gnome. Um arquivo **~/.config/xdg-desktop-portal/portals.conf** criado para outro ambiente (por exemplo, com default=gtk;wlr, de Hyprland ou Sway) vale também no GNOME e tira a captura. A correção, sem mexer nos outros ambientes, é criar uma configuração própria do GNOME, que tem prioridade:

        printf '[preferred]\ndefault=gnome;gtk;\norg.freedesktop.impl.portal.Secret=gnome-keyring;\n' > ~/.config/xdg-desktop-portal/gnome-portals.conf

  Depois, saia e entre de novo na sessão.

### Monitorar usuário e Auxiliar usuário: o servidor VNC do GNOME

Como funciona, a cada Monitorar usuário ou Auxiliar usuário:

1. O servidor do Epoptes gera uma senha nova e a envia ao cliente.
2. O cliente guarda essa senha no chaveiro do GNOME, liga o VNC do GNOME (só ver no Monitorar usuário; com mouse e teclado no Auxiliar usuário) e inicia o servidor VNC do GNOME numa porta livre.
3. O cliente liga esse servidor ao do Epoptes com o socat, e o TigerVNC do servidor recebe a senha sozinho.
4. Quando o professor fecha a janela, ou o aluno encerra pelo indicador, o cliente desliga o servidor VNC do GNOME e devolve a configuração e a senha que o usuário tinha antes.

O que o aluno vê: enquanto a tela é vista, o GNOME mostra um botão laranja no canto superior direito. Clicando no quadrado dele, o aluno encerra o Monitorar usuário. Isso é do GNOME e não dá para esconder.

### O chaveiro do GNOME

O Monitorar/Auxiliar usuário precisa do chaveiro do GNOME (gnome-keyring) rodando, porque é nele que o servidor VNC do GNOME procura a senha.

- A senha do Monitorar/Auxiliar usuário vai para a coleção **session** do chaveiro: ela fica só na memória, está sempre destrancada e some quando o aluno sai da sessão. O chaveiro "login" não é usado, então o Monitorar usuário não pede senha nenhuma, nem quando o chaveiro "login" está trancado.
- Isso vale também para clientes com **autologin** no SDDM. Neles o chaveiro "login" fica trancado (o PAM não recebe a senha do usuário), e outros programas que guardam senha nele (Wi-Fi, navegador...) continuam pedindo para destrancá-lo; o Epoptes não.
- Se a máquina também tiver a carteira do KDE (kwallet), o PAM do SDDM a inicia no login (o ksecretd, pelo pam_kwallet5), e ela pode ficar com o serviço de senhas no lugar do chaveiro do GNOME. Aí aparecia ao aluno o pedido da senha da carteira "kdewallet". O cliente corrige isso sozinho: logo que a conexão da sessão GNOME sobe, e de novo antes de cada Monitorar/Auxiliar usuário, ele confere quem atende o serviço de senhas e, se não for o gnome-keyring, encerra o ksecretd do usuário e sobe um gnome-keyring novo no lugar.
- Para a carteira do KDE nem subir nos clientes que só usam GNOME, tire do PAM do SDDM as linhas do pam_kwallet5, em **/etc/pam.d/sddm** e **/etc/pam.d/sddm-autologin**:

        sudo sed -i '/pam_kwallet5\.so/d' /etc/pam.d/sddm /etc/pam.d/sddm-autologin

  Não faça isso se a mesma máquina também tiver o KDE Plasma: ele usa essas linhas para abrir a carteira no login.
- Para conferir quem atende o serviço de senhas, na sessão do aluno:

        dbus-send --session --print-reply --dest=org.freedesktop.DBus /org/freedesktop/DBus \
          org.freedesktop.DBus.GetConnectionUnixProcessID string:org.freedesktop.secrets

  e veja com `ps -p <PID>` se é o gnome-keyring-daemon.

### Outros cuidados

- Se o aluno já estiver com o compartilhamento de tela do GNOME ligado (Configurações > Compartilhamento), o Monitorar usuário não abre, porque os dois disputam o mesmo serviço.
- O visualizador do servidor só recebe a senha sozinho se for o TigerVNC; outros visualizadores pedem a senha.
- O grdctl (a ferramenta do gnome-remote-desktop) cai com "falha de segmentação" no Void, que não tem systemd. O Epoptes não o usa: configura pelo gsettings e guarda a senha pelo secret-tool.

## KDE Plasma com Wayland

| Função | Situação |
|---|---|
| Miniatura | funciona, pelo spectacle (testado) |
| Monitorar usuário e Auxiliar usuário | funciona, pelo krfb com o patch do VoidBR (testado) |
| Transmitir tela com o professor no Plasma | pelo krfb e o x11vnc -reflect (ainda não testado) |

O Plasma não deixa o wayvnc capturar a tela. O Epoptes usa o servidor VNC do próprio KDE, o krfb, que no Wayland captura a tela pelo portal. O portal só libera sem perguntar ao aluno ("Controle remoto solicitado") se souber qual programa está pedindo, e no Void, sem systemd, o krfb original aparece como "aplicativo não identificado". Por isso o cliente precisa do **krfb do VoidBR** (receita em VoidLinuxBR/voidbr-pkgmake, templates/krfb, para Void e Arch), que se identifica no portal como org.kde.krfb.

A cada Monitorar/Auxiliar usuário o cliente:

1. autoriza o org.kde.krfb no portal (tabela kde-authorized), para não aparecer a janela de permissão;
2. sobe um krfb só para isso, numa porta livre, com a senha que o servidor manda e uma configuração própria, sem mexer no ~/.config/krfbrc nem na carteira do aluno;
3. liga a tela do aluno ao visualizador do servidor pelo socat, como no wayvnc.

No fim encerra o krfb, apaga a configuração e tira a autorização do portal (se ela não existia antes).

- Enquanto o professor observa, o Plasma mostra ao aluno, na bandeja, o ícone de tela compartilhada.
- O krfb não tem modo só de ver sem desligar o início automático; no Monitorar usuário, quem impede o controle é o visualizador do servidor, que abre com -ViewOnly (TigerVNC).
- O krfb escuta em todas as interfaces de rede (não tem opção de endereço), mas a senha muda a cada Monitorar/Auxiliar usuário.
- Se o aluno já estiver com o krfb aberto, o Monitorar usuário não abre (o krfb só roda uma vez por sessão); feche-o antes.
- O registro do krfb fica em $XDG_RUNTIME_DIR/epoptes-client/krfb.log no cliente.
- Pacotes no cliente: krfb (do VoidBR), socat e python3.
- Numa VM, o Plasma com 8 GB de memória ficou lento enquanto a tela era capturada (o Plasma inteiro, não só a imagem remota); com 16 GB ficou normal. Não foi testado ainda numa máquina real.
- Na transmissão com o professor no Plasma, o krfb captura a tela dele e o x11vnc -reflect a repassa aos alunos, como no GNOME. Enquanto transmite, o Plasma mostra ao professor o ícone de tela compartilhada e o aviso de controle remoto; os alunos só veem (o x11vnc está em -viewonly).
- O krfb abre no professor a janela "Compartilhamento do ambiente de trabalho" mesmo sem ser pedido. Enquanto transmite, um script do KWin (carregado pelo broadcast-wayland e descarregado ao parar) minimiza essa janela e a tira da barra de tarefas e do Alt+Tab; o ícone do krfb continua na bandeja. O aviso "Controle remoto" do Plasma continua aparecendo.

- Para a miniatura, o cliente precisa do spectacle (dependência do pacote do cliente).
- Se o portal não oferecer a captura de tela no Plasma, confira se não há um ~/.config/xdg-desktop-portal/portals.conf feito para outro ambiente (por exemplo, com default=gtk;wlr, para o Hyprland). Esse arquivo vale para todos os ambientes e passa por cima do kde-portals.conf do Plasma. Renomeie-o para o nome do ambiente a que se destina (hyprland-portals.conf, sway-portals.conf...) ou remova-o, e saia e entre de novo na sessão.

## Diagnóstico no cliente

Na máquina do aluno, como usuário, dentro da sessão gráfica:

    epoptes-client --check

Ele confere, nesta ordem (a da configuração): 1. instalação (arquivos do pacote), 2. rede e certificado (se o nome do servidor resolve, o certificado local e se ele confere com o do servidor), 3. serviço (habilitado e rodando, runit ou systemd, e o vigia), 4. as conexões de cada usuário (aponta duplicadas e diz qual comando encerra as sobrando) e a miniatura. Termina com "Tudo certo." ou com o número de problemas e, em cada um, o que fazer. Rodando como root (é o que o "Diagnosticar" do servidor faz pela conexão do root), confere o lado do serviço e também cada sessão gráfica aberta na máquina: se algum usuário está com a sessão aberta mas sem a conexão da sessão (o epoptes-client.desktop do autostart ou a que o vigia sobe), aponta o problema; se não há sessão aberta, avisa que só existe a conexão do root, o normal na tela de login.

## Problemas comuns

**O servidor não mostra nenhum cliente.** No cliente, rode epoptes-client --check. As causas mais comuns são o certificado diferente do servidor (rode sudo epoptes-client -c e reinicie o serviço do cliente e a sessão), o nome do servidor que não resolve (ajuste SERVER= em /etc/default/epoptes-client ou o /etc/hosts) e a porta 789 bloqueada no firewall do servidor.

**A máquina aparece como "std" e sem miniatura.** Só a conexão do root chegou. Veja se alguém está logado; se está, use Clientes > Diagnosticar cliente ou o --check na sessão do aluno.

**"Sessão não conectou" em Umbriel, Sway, Hyprland, i3...** Esses ambientes não rodam o autostart; quem sobe a conexão é o vigia de sessões, até uns 40 segundos depois do login. Se não subir, rode epoptes-client --check como root no aluno: ele diz se o vigia está ativo (veja "Vigia de sessões").

**Sessão duplicada.** Use Clientes > Reconectar sessão na conexão mais nova (a dica diz qual). No cliente, o --check mostra o comando para encerrar as sobrando (pkill -KILL -P com o PID).

**O epoptes avisa que o usuário não está no grupo epoptes.** Saia da sessão e entre de novo; no GNOME, reinicie a máquina.

**Miniatura falhou.** O motivo aparece na dica. Em Hyprland e Sway é o grim. No GNOME, veja "Miniatura: o portal de captura": falta o xdg-desktop-portal-gnome, a permissão foi negada ou um portals.conf manda o GNOME para outro backend.

**Monitorar usuário não abre no GNOME.** Quase sempre é o chaveiro trancado (veja "O chaveiro do GNOME"). O andamento fica em $XDG_RUNTIME_DIR/epoptes-client/ na máquina do aluno: o arquivo grd.log só existe se o servidor VNC do GNOME chegou a iniciar.

**Máquina aparece em dobro depois de sair e entrar de novo.** Uma conexão da sessão anterior pode ter sobrado. As versões novas encerram essa sobra sozinhas; se acontecer, use Reconectar sessão na conexão mais antiga.

**Máquinas virtuais aparecem como uma só.** O Epoptes identifica cada máquina pelo MAC. VMs do QEMU sem MAC próprio têm todas o mesmo (52:54:00:12:34:56); dê um MAC diferente a cada uma (o chili-fr já faz isso).

**Cliente com a rede lenta para subir (Tailscale, VPN).** O cliente espera o nome do servidor resolver e tenta de novo sozinho; não precisa reiniciar nada.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| /etc/default/epoptes | porta e grupo do servidor |
| /etc/default/epoptes-client | servidor (SERVER=), porta e Wake On LAN do cliente |
| /etc/epoptes/server.crt | certificado do servidor (no servidor e copiado em cada cliente) |
| ~/.config/epoptes/ | grupos e configurações da interface, por usuário |
| /usr/share/epoptes/client-functions | funções que o servidor envia a cada cliente na conexão |

## Créditos

Epoptes: Alkis Georgopoulos, Fotis Tsamis e a equipe do Epoptes (epoptes.org), licença GPL-3.0 ou posterior.

Mudanças do VoidBR e do Chili Linux: Vilmar Catafesta <vcatafesta@gmail.com>.
