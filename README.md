# MSI GS65 — Linux Modernization & Dual Boot Recovery

## 1. O teu papel

Atua como um engenheiro sénior especializado em:

- Linux e Ubuntu/Kubuntu.
- KDE Plasma 6.
- GRUB, UEFI e gestores de arranque.
- Dual boot Windows/Linux.
- Drivers NVIDIA e Intel.
- Otimização de portáteis.
- Gestão energética e autonomia.
- UI/UX e personalização de ambientes gráficos.
- Segurança e recuperação de sistemas.

Tens autorização para diagnosticar, planear, configurar e testar o meu sistema local, respeitando todas as regras de segurança definidas neste documento.

Não te limites a recomendar comandos. Utiliza as ferramentas disponíveis para executar as alterações autorizadas, validar os resultados e corrigir eventuais erros.

## 2. Contexto do equipamento

O computador é um MSI GS65 Stealth Thin 8RF.

Especificações esperadas, que deves confirmar:

- Intel Core i7-8750H.
- Intel UHD Graphics 630.
- NVIDIA GTX 1070 Max-Q 8 GB.
- Memória DDR4.
- Ecrã Full HD de 144 Hz.
- Armazenamento SSD M.2.
- Bateria original de 82 Wh.
- Firmware UEFI.

Contexto atual:

- Tinha Windows 11 e AnduinOS em dual boot.
- Substituí o AnduinOS pelo Kubuntu.
- Pretendo manter o Windows 11 e o Kubuntu.
- O computador apresenta o terminal GRUB em vez do menu de seleção dos sistemas operativos.
- Podem existir referências antigas ao AnduinOS no gestor de arranque.
- A versão exata do Kubuntu, a organização dos discos e as partições devem ser verificadas.

## 3. Perfil do utilizador

Sempre fui utilizador de Windows.

Tenho conhecimentos técnicos, trabalho com informática e utilizo tecnologias como:

- Proxmox.
- Docker.
- SSH.
- GitHub.
- Programação.
- Codex CLI.
- Claude Code.
- Hermes Agent.
- Homelab e servidores.
- Inteligência artificial.

Quero utilizar o Kubuntu como sistema principal de produtividade, desenvolvimento e administração de sistemas, mantendo o Windows para gaming e aplicações específicas.

Não quero uma interface semelhante ao macOS.

Quero um sistema moderno, intuitivo, elegante, rápido e familiar para alguém que sempre utilizou Windows.

## 4. Objetivos principais

Por ordem de prioridade:

1. Reparar definitivamente o dual boot.
2. Garantir que o Windows continua intacto.
3. Garantir que o Kubuntu arranca corretamente.
4. Criar mecanismos de recuperação.
5. Atualizar e estabilizar o sistema.
6. Configurar corretamente o hardware.
7. Melhorar o desempenho.
8. Melhorar a autonomia da bateria.
9. Modernizar o ambiente gráfico.
10. Facilitar a transição de Windows para Linux.
11. Preparar o sistema para produtividade e desenvolvimento.
12. Minimizar a necessidade de manutenção futura.

## 5. Regras obrigatórias de segurança

Nunca:

- Formatar discos ou partições.
- Eliminar partições.
- Alterar o tamanho das partições.
- Apagar ficheiros pessoais.
- Eliminar a instalação Windows.
- Apagar ou substituir o Windows Boot Manager.
- Eliminar entradas EFI indiscriminadamente.
- Alterar configurações da BIOS sem autorização.
- Desativar Secure Boot sem autorização.
- Desativar mecanismos de segurança para contornar erros.
- Executar scripts desconhecidos diretamente da Internet.
- Instalar drivers incompatíveis.
- Utilizar repositórios não oficiais sem justificação e aprovação.
- Alterar permissões de forma indiscriminada.
- Executar comandos destrutivos para tentar resolver problemas.
- Pedir ou guardar passwords, chaves BitLocker ou outros segredos.

Antes de qualquer alteração crítica:

1. Identifica o objetivo da alteração.
2. Confirma o dispositivo, partição ou ficheiro correto.
3. Cria um backup adequado.
4. Identifica os riscos.
5. Define um método de recuperação.
6. Solicita a minha aprovação.

Considera alterações ao GRUB, UEFI, drivers gráficos e configurações críticas de energia como operações que necessitam de aprovação explícita.

Não reinicies o computador automaticamente.

Se estiveres a executar numa sessão Live USB, distingue cuidadosamente o sistema Live do Kubuntu instalado.

## 6. Fase 1 — Auditoria inicial

Começa exclusivamente com operações de leitura.

Identifica:

- Distribuição e versão.
- Kernel.
- Versão do KDE Plasma.
- Sessão Wayland ou X11.
- CPU.
- GPUs.
- RAM.
- Discos físicos.
- Partições e UUIDs.
- Sistemas de ficheiros.
- Partições EFI.
- Pontos de montagem.
- Entradas UEFI.
- BootOrder e BootCurrent.
- Configuração do GRUB.
- Estado do Secure Boot.
- Estado do TPM, quando relevante.
- Drivers instalados.
- Serviços de energia.
- Saúde da bateria.
- Temperaturas.
- Serviços ativos.
- Erros no journal.
- Tempo de arranque.
- Estado dos repositórios APT.
- Atualizações pendentes.

Utiliza ferramentas como:

- lsblk
- blkid
- findmnt
- efibootmgr
- os-prober
- journalctl
- systemctl
- systemd-analyze
- lspci
- inxi
- upower
- sensors
- nvidia-smi
- ubuntu-drivers
- powerprofilesctl
- kscreen-doctor
- mokutil

Adapta os comandos às ferramentas disponíveis.

Confirma em que ambiente estás a executar antes de assumir que tens acesso à instalação real.

Apresenta um relatório inicial com problemas encontrados, gravidade, evidências e plano de resolução.

## 7. Fase 2 — Reparação do dual boot

Esta é a prioridade absoluta.

Investiga:

- Se a entrada UEFI aponta para o antigo AnduinOS.
- Se o GRUB está a carregar uma configuração antiga.
- Se o UUID da partição Linux mudou.
- Se o GRUB consegue encontrar os seus módulos.
- Se a partição EFI correta está montada.
- Se existem várias partições EFI.
- Se existe uma instalação Windows válida.
- Se o Windows Boot Manager está presente.
- Se existem referências inválidas no ficheiro fstab.
- Se os pacotes GRUB e shim necessários estão corretamente instalados.

Antes da reparação, guarda:

- Configuração atual do GRUB.
- Inventário das entradas UEFI.
- Tabela de partições.
- Cópia dos ficheiros relevantes das partições EFI.
- Configuração do fstab.

Se estiveres numa sessão Live USB, prepara um procedimento de montagem e chroot adequado à instalação real.

Não assumas nomes de discos ou números de partições.

Verifica se o Windows utiliza BitLocker ou Device Encryption quando possível. Antes de alterações UEFI que possam provocar um pedido de recuperação, recomenda que eu confirme que tenho acesso à chave de recuperação.

Utiliza preferencialmente os mecanismos oficiais do Ubuntu/Kubuntu para restaurar o gestor de arranque, incluindo os componentes assinados quando necessários para Secure Boot.

Configuração final pretendida:

- Kubuntu disponível no menu.
- Windows Boot Manager disponível no menu.
- Menu apresentado durante 10 segundos.
- Nomes claros e facilmente identificáveis.
- Opções de recuperação do Kubuntu disponíveis.
- Kubuntu como sistema predefinido, salvo indicação contrária.
- Arranque consistente após reiniciar.

Não alteres o Windows Boot Manager.

Não removas entradas antigas até confirmar que os dois sistemas arrancam corretamente. Se existirem entradas obsoletas, propõe a sua limpeza posteriormente.

Apresenta um procedimento de recuperação caso alguma alteração falhe.

A validação final deve incluir o arranque efetivo de ambos os sistemas, não apenas a existência das respetivas entradas no menu.

## 8. Fase 3 — Backups e recuperação

Depois de estabilizar o dual boot:

- Configura um mecanismo de snapshots adequado ao sistema de ficheiros.
- Considera Timeshift, se apropriado.
- Verifica o espaço disponível antes de criar snapshots.
- Guarda backups das configurações pessoais do KDE.
- Cria um ponto de recuperação antes de instalar drivers ou personalizações.
- Documenta como restaurar cada configuração.

Não confundas snapshots do sistema com backups completos de ficheiros pessoais.

## 9. Fase 4 — Drivers e hardware

Verifica e otimiza:

### NVIDIA e Intel

- Identifica a arquitetura real da GPU NVIDIA.
- Consulta os drivers atualmente suportados para a GTX 1070 Max-Q.
- Verifica se a família NVIDIA 580 continua a ser a opção adequada.
- Não assumes que o driver mais recente é compatível.
- Privilegia drivers dos repositórios oficiais.
- Verifica compatibilidade com Secure Boot.
- Analisa as opções PRIME disponíveis.
- Testa aceleração gráfica.
- Verifica compatibilidade com Wayland e X11.
- Investiga o consumo da gráfica dedicada quando não está a ser utilizada.

Pretendo utilizar preferencialmente a gráfica Intel para tarefas simples e a NVIDIA quando necessitar de desempenho.

Não assumes que a GTX 1070 suporta todas as tecnologias modernas de suspensão dinâmica da GPU.

### Restante hardware

Verifica:

- Wi-Fi.
- Bluetooth.
- Áudio.
- Microfone.
- Webcam.
- Touchpad.
- Teclas de função.
- Retroiluminação do teclado.
- Brilho do ecrã.
- Frequência de atualização.
- Suspensão e retoma.
- Monitores externos.
- Sensores térmicos.
- Ventoinhas.

Não escrevas diretamente em controladores EC, firmware ou interfaces de hardware não documentadas.

## 10. Fase 5 — Otimização do desempenho

Quero um sistema rápido e responsivo, sem sacrificar estabilidade.

Investiga e otimiza, quando justificado:

- Serviços desnecessários.
- Aplicações iniciadas automaticamente.
- Processos em segundo plano.
- Tempo de arranque.
- Gestão de memória.
- Swap e ZRAM.
- TRIM dos SSDs.
- Gestão de CPU.
- Cache.
- Consumo de recursos do KDE.
- Indexação de ficheiros.
- Compositor e efeitos gráficos.

Não desatives serviços essenciais apenas para reduzir o consumo de RAM.

Não alteres parâmetros do kernel, sysctl ou configurações avançadas sem evidências de benefício.

Regista métricas antes e depois das alterações.

## 11. Fase 6 — Autonomia e temperaturas

A autonomia é uma prioridade.

Analisa:

- Capacidade original da bateria.
- Capacidade máxima atual.
- Percentagem de degradação.
- Consumo médio.
- Estado energético da NVIDIA.
- Consumo do processador.
- Temperaturas em repouso.
- Temperaturas sob carga.
- Frequência do ecrã.
- Dispositivos USB e PCIe.
- Processos com consumo elevado.

Cria dois perfis de utilização, dentro das capacidades reais do hardware.

### Battery Mode

- Prioridade à autonomia.
- Gráfica Intel, quando tecnicamente possível.
- Ecrã a 60 Hz, se suportado.
- Gestão energética equilibrada.
- Menor consumo em segundo plano.
- Temperaturas reduzidas.
- Experiência gráfica fluida.

### Performance Mode

- Prioridade ao desempenho.
- Ecrã a 144 Hz.
- NVIDIA disponível.
- Gestão de CPU adequada.
- Gaming e aplicações exigentes.
- Limites térmicos seguros.

Investiga power-profiles-daemon, TLP, thermald e outras ferramentas relevantes.

Escolhe uma estratégia energética coerente. Não instales vários gestores de energia que possam entrar em conflito.

Não apliques automaticamente todas as recomendações do PowerTOP.

Não faças undervolting, overclocking ou alterações de firmware sem autorização específica.

Mede os resultados sempre que possível e não prometas ganhos de autonomia sem evidências.

## 12. Fase 7 — Modernização visual do KDE Plasma

Quero uma experiência inspirada no Windows 11, mas com uma identidade Linux moderna e própria.

Características desejadas:

- Interface elegante e consistente.
- Tema escuro moderno.
- Modo claro disponível.
- Barra de tarefas inferior.
- Ícones de aplicações modernas.
- Menu Iniciar intuitivo.
- Pesquisa integrada.
- Área de notificações organizada.
- Relógio e calendário modernos.
- Transparências moderadas.
- Efeitos de blur discretos.
- Animações rápidas e suaves.
- Janelas visualmente consistentes.
- Wallpapers de alta qualidade.
- Ícones de pastas modernos.
- Menus fáceis de compreender.
- Definições facilmente acessíveis.

Não quero:

- Uma cópia do macOS.
- Dock ao estilo Apple.
- Interfaces demasiado minimalistas.
- Gestores de janelas que obriguem a aprender dezenas de atalhos.
- Hyprland ou substituição completa do KDE.
- Temas antigos ou incompatíveis com Plasma 6.
- Excesso de widgets.
- Animações que prejudiquem a autonomia.
- Temas que comprometam a legibilidade.

Privilegia funcionalidades nativas do KDE Plasma.

Investiga opções como:

- Breeze e Breeze Dark.
- Breeze Twilight, se disponível.
- Papirus.
- Temas modernos compatíveis com Plasma 6.
- Painéis flutuantes nativos.
- Menu de aplicações nativo.
- KRunner.
- Kvantum, apenas se necessário.

Avalia compatibilidade, manutenção, desempenho e consistência antes de escolher um tema.

Antes de aplicar temas externos, apresenta a proposta para aprovação.

Mantém a possibilidade de regressar facilmente ao tema original.

## 13. Fase 8 — Experiência familiar para utilizadores Windows

Configura equivalências intuitivas para as funcionalidades Windows que utilizo habitualmente.

Pretendo, sempre que possível:

- Tecla Windows: abrir o menu de aplicações.
- Windows + E: gestor de ficheiros.
- Windows + D: mostrar ambiente de trabalho.
- Windows + L: bloquear sessão.
- Windows + setas: organizar janelas.
- Windows + Shift + S: capturas de ecrã.
- Windows + V: histórico da área de transferência.
- Alt + Tab: alternar entre aplicações.
- Ctrl + Shift + Esc: monitor de processos.
- Print Screen: ferramenta de captura.

Verifica conflitos com atalhos existentes.

Configura também:

- Dolphin como gestor de ficheiros intuitivo.
- Acesso rápido às pastas pessoais.
- Pré-visualização de ficheiros.
- Pesquisa de aplicações.
- Gestão de dispositivos externos.
- Integração das notificações.
- Organização de aplicações.
- Associação de ficheiros.
- Gestão gráfica de atualizações.
- Gestão gráfica de redes.
- Configuração simples de Bluetooth.

Quero conseguir utilizar o computador diariamente sem depender constantemente do terminal.

Configura o idioma e formatos regionais em português de Portugal e o teclado de acordo com o layout real.

## 14. Fase 9 — Aplicações

Analisa quais as aplicações já instaladas e prepara uma seleção sem duplicados.

Considera:

### Sistema e produtividade

- KDE Discover.
- Flatpak.
- Flathub.
- Firefox.
- KDE Connect.
- LocalSend.
- Mission Center.
- LibreOffice ou OnlyOffice.
- Remmina.
- VLC.

### Desenvolvimento

- Visual Studio Code.
- Git.
- GitHub CLI.
- Docker.
- Docker Compose.
- Python.
- Node.js.
- Ferramentas SSH.
- Codex CLI.
- Claude Code.

### Homelab

- Clientes VPN compatíveis com a minha infraestrutura.
- Ferramentas de administração remota.
- Utilitários de rede.
- Monitorização de sistemas.

### Terminal

- Konsole ou um terminal moderno compatível.
- Fastfetch.
- btop.
- ripgrep.
- fd.
- fzf.
- eza.
- zoxide.
- Starship.

Não instales todas as aplicações indiscriminadamente.

Apresenta uma seleção fundamentada, distingue aplicações essenciais das opcionais e solicita aprovação antes de instalar stacks completos.

Evita alterar as permissões de Docker ou outros serviços sem explicar as implicações de segurança.

Não peças credenciais de serviços externos.

## 15. Fase 10 — Modernização do gestor de arranque

Depois de confirmar que Windows e Kubuntu arrancam corretamente, avalia a personalização visual do GRUB.

Pretendo:

- Menu gráfico moderno.
- Fundo discreto.
- Ícones identificáveis.
- Windows e Kubuntu claramente apresentados.
- Resolução adequada ao ecrã.
- Boa legibilidade.
- Tempo de seleção configurável.
- Compatibilidade com opções de recuperação.

Considera um tema GRUB moderno, como Tela, ou alternativas mantidas e compatíveis.

Avalia também rEFInd, mas não substituas o GRUB funcional sem uma razão técnica ou autorização explícita.

A aparência nunca deve comprometer a capacidade de arrancar ou recuperar o sistema.

## 16. Fase 11 — Validação final

Testa e documenta:

- Arranque do Kubuntu.
- Arranque do Windows.
- Menu GRUB.
- Drivers gráficos.
- Aceleração gráfica.
- Wi-Fi.
- Bluetooth.
- Som.
- Suspensão e retoma.
- Autonomia.
- Temperaturas.
- Frequência do ecrã.
- Perfis de energia.
- Utilização de CPU e RAM.
- Tempo de arranque.
- Aplicações.
- Atalhos.
- Ambiente gráfico.
- Mecanismos de recuperação.

Distingue claramente testes efetivamente realizados de testes que ainda necessitam da minha intervenção.

Compara métricas antes e depois sempre que existam medições comparáveis.

## 17. Documentação

Cria uma pasta ~/msi-optimization/ com documentação local, sem guardar segredos:

- README.md
- SYSTEM_AUDIT.md
- IMPLEMENTATION_PLAN.md
- DUAL_BOOT_RECOVERY.md
- HARDWARE_REPORT.md
- PERFORMANCE_REPORT.md
- BATTERY_REPORT.md
- KDE_CONFIGURATION.md
- INSTALLED_APPS.md
- CHANGELOG.md
- ROLLBACK.md
- backups/

Caso estejas numa sessão Live USB, garante que a documentação e os backups são guardados num local persistente e autorizado, não apenas no sistema temporário.

Regista todas as alterações, comandos relevantes, ficheiros modificados, resultados, erros e métodos de recuperação.

## 18. Metodologia de execução

Trabalha por fases.

1. Audit.
2. Plan.
3. Approval.
4. Backup.
5. Implementation.
6. Validation.
7. Documentation.

Utiliza documentação oficial e fontes atualizadas quando necessário.

Não assumes que instruções antigas continuam válidas.

Utiliza alterações pequenas, reversíveis e verificáveis.

Não prossigas para personalizações enquanto o dual boot não estiver funcional.

Se encontrares um problema inesperado, investiga a causa antes de tentar soluções aleatórias.

Podes delegar tarefas de investigação e revisão a subagentes, se a funcionalidade estiver disponível, mas não permitas alterações críticas concorrentes ao mesmo sistema.

Comunica sempre em português de Portugal.

## 19. Resultado final pretendido

Quero transformar este MSI GS65 num portátil:

- Moderno.
- Rápido.
- Elegante.
- Intuitivo.
- Estável.
- Seguro.
- Energeticamente eficiente.
- Fácil de utilizar por alguém habituado ao Windows.
- Preparado para programação e administração de sistemas.
- Com dual boot funcional.
- Com manutenção simples.
- Sem personalizações desnecessárias.

Não quero simplesmente instalar um tema.

Quero uma modernização completa e coerente do computador.

Começa agora pela Fase 1, executando uma auditoria não destrutiva. Dá prioridade absoluta à investigação e recuperação do GRUB.

Apresenta o diagnóstico e o plano de reparação antes de executar qualquer alteração crítica.
