# AceleraPC

Painel de desempenho para Windows 10/11: limpa o disco, mostra o que ocupa espaço,
desinstala programas sem deixar sobras, otimiza o Windows, deixa o PC pronto para jogos
e controla mouse, teclado e monitores.

**[⬇ Baixar a versão mais nova](https://github.com/WillianPaulino/AceleraPC/releases/latest)** — arquivo único `AceleraPC.exe`, não precisa instalar nada.

![Painel](prints/01-painel.png)

## Como abrir

1. Baixe o `AceleraPC.exe` em [Releases](https://github.com/WillianPaulino/AceleraPC/releases/latest) e coloque numa pasta sua (Documentos, por exemplo).
2. Dê dois cliques. Como o app ainda não tem assinatura digital, o Windows pode mostrar
   "O Windows protegeu o computador": clique em **Mais informações → Executar assim mesmo**.
3. O app abre sem administrador. Quando uma ação precisar, o próprio Windows pede permissão.

O app se atualiza sozinho: quando sai uma versão nova, aparece um aviso no topo;
ele baixa daqui, confere o arquivo (SHA-256) e reabre já atualizado.

## Seguro por padrão

- Cada aba **analisa primeiro** e só mostra o que pretende fazer.
- **Simular** percorre tudo sem mudar nada. **Executar** pede confirmação.
- Tudo fica num log, e as otimizações podem ser **desfeitas** na aba Histórico.
- Pastas do sistema e arquivos pessoais (Documentos, Área de Trabalho, OneDrive) nunca são apagados.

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

## Observações

- O controle direto de DPI, polling e LOD funciona com o mouse **Rapoo VT9Air**; outros mouses usam as configurações do Windows e o app do fabricante.
- Interface em português. Requer Windows 10 ou 11, 64 bits.
