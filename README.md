# AceleraPC

Painel de desempenho para Windows 10/11: limpa o disco, mostra o que ocupa espaço,
desinstala programas sem deixar sobras, otimiza o Windows, deixa o PC pronto para jogos
e controla mouse, teclado e monitores.

## ⬇ Baixar

### **[Clique aqui para baixar o AceleraPC.exe](https://github.com/WillianPaulino/AceleraPC/releases/latest/download/AceleraPC.exe)**

O download começa na hora e é sempre a versão mais nova. É **um arquivo só** (cerca de 71 MB):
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

**Primeira vez usando?** Vá no **Painel** e clique em **TURBO**. Ele analisa tudo e mostra uma lista
só com o que é seguro. Você confere, pode clicar em **Simular** para ver o efeito sem mudar nada,
e só então confirma.

## Atualizações: não precisa baixar de novo

Quando sai uma versão nova, aparece um aviso no topo do app. Clique em **Atualizar agora**:
ele baixa daqui, confere o arquivo (SHA-256) e reabre já atualizado. Para conferir na hora,
use **verificar atualizações**, no canto de baixo do menu.

![Painel](prints/01-painel.png)

## Seguro por padrão

- Cada aba **analisa primeiro** e só mostra o que pretende fazer.
- **Simular** percorre tudo sem mudar nada. **Executar** pede confirmação.
- Tudo fica num log, e as otimizações podem ser **desfeitas** na aba Histórico.
- Pastas do sistema e arquivos pessoais (Documentos, Área de Trabalho, OneDrive) nunca são apagados.
- O app abre sem administrador. Quando uma ação precisar, o próprio Windows pede permissão (uma vez só).

## O que tem

| Aba | O que faz |
|---|---|
| Painel | CPU, GPU e RAM ao vivo, nível de otimização e o **Turbo** (tudo o que é seguro, de uma vez) |
| Limpeza | Temporários, caches de navegadores, jogos e apps, downloads do Windows Update |
| Espaço em disco | Pastas e arquivos maiores, por tipo |
| Desinstalar | Desinstalador oficial + limpeza das sobras (pastas, registro, serviços, tarefas) |
| Otimizar | Programas que abrem com o Windows, serviços, energia, visual, privacidade |
| FPS | Monitor na taxa máxima, prioridade de GPU/CPU para jogos, rede, Modo jogo |
| Jogos | Perfil por jogo instalado e **Jogar com Turbo** (prepara o PC e desfaz ao sair) |
| Drivers | Drivers da placa de vídeo, rede e áudio; atualizações pelo Windows Update |
| Periféricos | Mouse, teclado e monitores; testes de polling e de teclas |

![Limpeza](prints/02-limpeza.png)
![Otimizar](prints/03-otimizar.png)
![FPS](prints/04-fps.png)
![Jogos](prints/05-jogos.png)
![Periféricos](prints/06-perifericos-mouse.png)
![Drivers](prints/07-drivers.png)

## Perguntas rápidas

- **Funciona em qual Windows?** Windows 10 ou 11, 64 bits.
- **Como desinstalar?** Feche o app e apague a pasta onde está o `AceleraPC.exe`. Os logs e o
  histórico ficam em `%LOCALAPPDATA%\AceleraPC` e também podem ser apagados.
- **O controle de DPI, polling e LOD do mouse funciona com qualquer mouse?** Por enquanto só com o
  **Rapoo VT9Air**. Os outros usam as configurações do Windows e o app do fabricante.
- **Idioma:** a interface é em português.
