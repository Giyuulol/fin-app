# Testar o Fin no Windows

**Leia antes.** Ninguém usou ainda o Fin num PC com um Attack Shark V8 de verdade. Ele abre e passa nos testes num Windows com um mouse simulado, e é só isso que se sabe. O que ele grava no mouse pode ser desfeito: antes da primeira gravação, ele guarda um backup.

Você precisa de um V8 e de um PC com Windows 10 ou 11 e processador comum (Intel ou AMD, não ARM).

## Instalar

1. **Confira o arquivo.** Extraia o zip na pasta Downloads. Abra o PowerShell, rode o comando abaixo e compare a linha `Hash` com o código da [página do download](https://github.com/Giyuulol/fin-app/releases/tag/v0.3.0-windows-teste). Maiúsculas e minúsculas não importam. Se for diferente, não abra o arquivo.

   ```powershell
   Get-ChildItem "$HOME\Downloads" -Recurse -Filter Fin-Windows.exe | Get-FileHash | Format-List
   ```

2. **Abra o arquivo.** O Windows deve avisar que não conhece quem fez o app, porque o Fin não tem assinatura paga. Só com o código conferido, clique em **Mais informações** e em **Executar assim mesmo**.
3. **Se o Controle Inteligente de Aplicativos bloquear, o teste termina aqui.** Não desligue nenhuma proteção do Windows. Saber que ele bloqueou já ajuda.

Deixe a internet ligada: se faltar no PC o WebView2, que desenha a janela do Fin, o instalador baixa da Microsoft.

O Fin se instala só na sua conta e não pede administrador. O ícone dele fica perto do relógio, às vezes escondido atrás da setinha.

## O que testar

Anote sim ou não, e o que apareceu de diferente. Se der tudo certo, conte também: ninguém fez este teste ainda.

| | Teste | Funcionou? |
|---|---|---|
| 1 | Com o cabo, o Fin mostra o V8 e a bateria | |
| 2 | Com o dongle, também | |
| 3 | Em “Mouse”, mude o DPI. O ponteiro fica mais rápido ou mais lento na hora | |
| 4 | Mude a “Frequência de relatório”. O Fin mostra a nova, e o ponteiro continua andando bem | |
| 5 | Mude a ação de um botão. O botão faz a ação nova | |
| 6 | Desligue e ligue o mouse. As mudanças continuam | |
| 7 | Troque de perfil no alto da janela. O mouse acompanha | |
| 8 | Se você já tem o programa da Attack Shark, abra junto com o Fin. Os dois funcionam, ou o Fin avisa que outro programa está com o mouse | |
| 9 | Suspenda o PC e volte. O Fin acha o mouse de novo | |
| 10 | Ligue “Abrir com o Windows” e reinicie o PC. O ícone volta sozinho, sem abrir a janela | |
| 11 | Passe o ponteiro no ícone perto do relógio. Aparece a bateria | |

Durante o teste, não aceite nenhuma atualização de firmware do mouse no programa da Attack Shark: ninguém testou o Fin com um firmware novo.

## Jogos com anticheat

Ninguém verificou se algum anticheat reclama do Fin. Ele não lê nem altera o jogo, mas isso não é garantia. Se não quiser arriscar, feche o Fin antes de jogar: clique no ícone dele perto do relógio e em “Sair”. O que você ajustou fica gravado no mouse.

## Como desfazer

Em “Ajustes”, na parte “Backups”, escolha o backup mais antigo e clique em “Restaurar…”. O mouse volta a ser como era antes do primeiro ajuste.

## Deu errado?

Em “Ajustes”, na parte “Registros”, clique em “Copiar diagnóstico”. Leia o texto e copie. Depois abra um relato em [Issues](https://github.com/Giyuulol/fin-app/issues), que é público, com o texto e o número do teste que falhou. Não mande a pasta de backups: ela tem o número de série do seu mouse.

## Desinstalar

Em **Configurações › Aplicativos**, procure o Fin e clique em **Desinstalar**. Saem o app, os registros dele e o “Abrir com o Windows”.

Seus ajustes no Fin e os backups do mouse ficam em `%APPDATA%\Fin`. Marque a caixa que aparece ao desinstalar para apagar também os ajustes. Os backups ficam sempre: se não quiser mais, apague essa pasta.
