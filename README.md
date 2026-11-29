# AceleraPC

Painel de desempenho para Windows 10/11: limpa o disco, mostra o que ocupa espaço,
desinstala programas sem deixar sobras, otimiza o Windows, deixa o PC pronto para jogos
e controla mouse, teclado e monitores.

## ⬇ Baixar

### **[Clique aqui para baixar o AceleraPC.exe](https://github.com/WillianPaulino/AceleraPC/releases/latest/download/AceleraPC.exe)**

O download começa na hora e é sempre a versão mais nova. É **um arquivo só** (cerca de 72 MB):
não tem instalador e não precisa instalar mais nada (nem .NET).

Se você abrir a página de [Releases](https://github.com/WillianPaulino/AceleraPC/releases/latest),
baixe **só o `AceleraPC.exe`**. Os outros três arquivos não servem para você:

![Qual arquivo baixar](prints/00-qual-arquivo-baixar.png)

| Arquivo | Precisa baixar? |
|---|---|
| `AceleraPC.exe` | **Sim**, é o programa |
| `AceleraPC.exe.sha256` | Não. É a "impressão digital" que o app usa para conferir as atualizações |
| `Source code (zip)` e `Source code (tar.gz)` | Não. O GitHub cria esses dois sozinho em toda versão |

## Passo a passo

**1. Baixe** pelo link lá de cima.
O navegador pode avisar que o arquivo "não é baixado com frequência". Isso acontece com
programas novos que ainda não têm assinatura digital paga.
- **Edge:** passe o mouse sobre o download, clique em **···** → **Manter** → **Mostrar mais** → **Manter assim mesmo**.
- **Chrome:** abra a lista de downloads (seta no canto de cima) e escolha a opção de manter ou baixar mesmo assim.

**2. Crie uma pasta só para ele**, por exemplo `Documentos\AceleraPC`, e mova o `AceleraPC.exe` para lá.
Não coloque em "Arquivos de Programas": o app precisa conseguir se atualizar na própria pasta.

**3. Abra com dois cliques.** Na primeira vez o Windows pode mostrar a tela azul
**"O Windows protegeu o computador"**: clique em **Mais informações** → **Executar assim mesmo**.
Isso só aparece na primeira vez.

**4. (Opcional) Atalho na Área de Trabalho:** clique com o botão direito no `AceleraPC.exe` →
**Mostrar mais opções** → **Enviar para** → **Área de trabalho (criar atalho)**.

**Primeira vez usando?** Siga o **Comece por aqui** no Painel: tire um retrato do PC, veja o diagnóstico,
rode o **TURBO** (ele mostra a lista antes, dá para **Simular** e só então confirmar) e tire outro retrato
para comparar. Assim você vê o que melhorou de verdade.

## Atualizações: não precisa baixar de novo

Quando sai uma versão nova, aparece um aviso no topo do app. Clique em **Atualizar agora**:
ele baixa daqui, confere o arquivo (SHA-256) e reabre já atualizado. Para conferir na hora,
use **verificar atualizações**, no canto de baixo do menu.

![Painel](prints/01-painel.png)

## Visual: vidro líquido em 4 paletas

Fundo vivo com luzes que se movem devagar, menu e cartões de vidro e animações em todo o app. Troque a paleta
(**Gelo**, **Telemetria**, **Grafeno** ou **Corrida**) pelo botão de aparência na barra de título, ao lado do minimizar:
vale na hora e fica salvo. Quem prefere menos movimento liga "Movimento reduzido" no mesmo lugar.

![Paleta Grafeno](prints/14-paleta-grafeno.png)
![Paleta Telemetria](prints/15-paleta-telemetria.png)
![Paleta Corrida](prints/16-paleta-corrida.png)

## Seguro por padrão

- Cada aba **analisa primeiro** e só mostra o que pretende fazer.
- **Simular** percorre tudo sem mudar nada. **Executar** pede confirmação.
- Tudo fica num log, e as otimizações podem ser **desfeitas** na aba Histórico.
- Pastas do sistema e arquivos pessoais (Documentos, Área de Trabalho, OneDrive) nunca são apagados.
- O app abre sem administrador. Quando uma ação precisar, o próprio Windows pede permissão (uma vez só).
- Parado, o app quase não pesa e pausa as animações e as medições quando está minimizado, sem foco ou com um jogo em tela cheia.

## O que tem

| Aba | O que faz |
|---|---|
| Painel | CPU, GPU e RAM ao vivo, nível de otimização e o **Turbo** (tudo o que é seguro, de uma vez) |
| Limpeza | Temporários, caches de navegadores, jogos e apps, downloads do Windows Update |
| Espaço em disco | Pastas e arquivos maiores, por tipo |
| Desinstalar | Desinstalador oficial + limpeza das sobras (pastas, registro, serviços, tarefas) |
| Otimizar | Programas que abrem com o Windows, serviços, energia, visual, privacidade |
| FPS | Monitor na taxa máxima, Modo jogo e **Diagnóstico do PC**: ReBAR, memória, monitores, TPM/Secure Boot e o limite de FPS ideal para cada monitor |
| Laboratório | **Prova se melhorou**: mede antes e depois, no jogo (FPS, 1% low, tempo de quadro) e no PC parado (CPU, RAM, ping, boot), e dá um veredito honesto, inclusive "não fez diferença" |
| Jogos | Perfil por jogo instalado e **Jogar com Turbo** (prepara o PC e desfaz ao sair) |
| Drivers | Drivers da placa de vídeo, rede e áudio; atualizações pelo Windows Update |
| Periféricos | Mouse, teclado e monitores. Reconhece aparelhos de **70 marcas** e abre o programa oficial de cada um. Controle direto do mouse Rapoo VT9 Air e dos teclados magnéticos AULA HE: acionamento **tecla a tecla**, Rapid Trigger, **Snap Tap** e **perfil VALORANT**. Testes de polling e de teclas |

Cada ajuste mostra se tem **ganho real**, se **depende do PC**, se é **conforto** ou se é **placebo**, com o link da fonte.
Os placebos ficam separados e nunca entram no Turbo.

![Laboratório](prints/09-laboratorio.png)
![Gráficos do Laboratório](prints/10-laboratorio-graficos.png)
![Diagnóstico do PC](prints/08-diagnostico.png)
![Limpeza](prints/02-limpeza.png)
![Otimizar](prints/03-otimizar.png)
![FPS](prints/04-fps.png)
![Jogos](prints/05-jogos.png)
![Teclado magnético tecla a tecla](prints/12-perifericos-teclado.png)
![Aparelhos e programas oficiais](prints/13-perifericos-aparelhos.png)
![Periféricos](prints/06-perifericos-mouse.png)
![Drivers](prints/07-drivers.png)
![Retrato do PC](prints/11-provas-pc.png)

## Perguntas rápidas

- **Funciona em qual Windows?** Windows 10 ou 11, 64 bits.
- **Como desinstalar?** Feche o app e apague a pasta onde está o `AceleraPC.exe`. Os logs e o
  histórico ficam em `%LOCALAPPDATA%\AceleraPC` e também podem ser apagados.
- **Meu mouse/teclado é de outra marca. Funciona?** O app reconhece aparelhos de 70 marcas (Logitech, Razer,
  Redragon, Attack Shark, ThundeRobot, VXE, VGN, HyperX, Corsair, Fantech, Machenike e muitas outras) e abre o programa
  oficial instalado, o configurador web ou a página de download certa. As configurações do Windows e os testes valem
  para qualquer aparelho. O controle **direto** (mudar DPI, acionamento etc. de dentro do AceleraPC) por enquanto é só
  do mouse **Rapoo VT9 Air** e dos teclados **AULA HE** (WIN68 HE, WIN60 HE, KP-TE153).
- **Snap Tap é permitido?** No CS2, não (os servidores oficiais expulsam). No VALORANT não há regra oficial da Riot até
  hoje, e campeonatos podem proibir. No AULA, **Fn + Shift** liga e desliga direto no teclado.
- **O Laboratório mexe no jogo?** Não. Ele usa o [PresentMon](https://github.com/GameTechDev/PresentMon) da Intel
  (licença MIT), que lê os quadros de fora, pelos eventos do Windows, sem injetar nada no jogo.
- **Idioma:** a interface é em português.
