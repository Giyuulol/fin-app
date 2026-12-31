# Fin

App para Mac que controla o mouse **Attack Shark V8**, feito para jogar. Ele fica na barra de menus, ajusta o mouse e mostra o que pode melhorar antes da partida. Uma versão para Windows está em teste.

![Janela do Fin com dados de exemplo: DPI em uso, verificações e a última partida](imagens/fin.png)

## Baixar

| Sistema | Arquivo |
|---|---|
| Mac com chip da Apple (M1 ou mais novo), macOS 14 ou mais novo | [**Fin-Mac.dmg**](https://github.com/Giyuulol/fin-app/releases/latest/download/Fin-Mac.dmg) |
| Windows 10 ou 11, processador comum (não ARM) | [**Fin-Windows.zip**](https://github.com/Giyuulol/fin-app/releases/download/v0.3.0-windows-teste/Fin-Windows.zip), **versão de teste**. Ninguém usou ainda num PC com um V8 de verdade: [leia antes](#testar-no-windows). |

O Fin funciona só com o Attack Shark V8, no cabo ou no dongle. Até agora foi usado de verdade no macOS 27. Não roda em Mac com processador Intel.

O que mudou em cada versão está em [Novidades](CHANGELOG.md).

## Instalar no Mac

1. Abra o `Fin-Mac.dmg` e arraste o **Fin** para a pasta **Applications** (Aplicativos).
2. Abra o Fin pela pasta Aplicativos. O macOS vai avisar que não conseguiu verificar o app. Feche o aviso sem mover o Fin para o Lixo.
3. Abra **Ajustes do Sistema › Privacidade e Segurança**, desça até **Segurança** e clique em **Abrir Mesmo Assim**, ao lado do nome do Fin. Esse botão some algum tempo depois da tentativa. Se não aparecer, tente abrir o Fin de novo.
4. O Fin aparece na barra de menus, no alto da tela. Ele não fica no Dock.

O aviso aparece porque o Fin não tem o certificado pago da Apple. Baixe o app só desta página. Para ter certeza de que o arquivo é o mesmo, compare o código SHA-256 que está na [página da versão](https://github.com/Giyuulol/fin-app/releases/latest) com o que o Terminal mostra:

```sh
shasum -a 256 ~/Downloads/Fin-Mac.dmg
```

Não é preciso desligar nenhuma proteção do Mac.

### Permissões

O Fin pede até duas permissões, em **Ajustes do Sistema › Privacidade e Segurança**:

| Permissão | Para que serve | Precisa? |
|---|---|---|
| **Monitoramento de Entrada** | Falar com o mouse | Sim |
| **Acessibilidade** (no macOS 27.3 ou mais novo, **Ignorar Proteção do Sistema e dos Apps**) | Mudar a rolagem do V8 e dar ações do Mac aos botões | Só para essas duas funções |

> **Atenção:** antes de tirar a segunda permissão, feche o Fin pela barra de menus. Com ele aberto, o mouse e o teclado podem travar.

### Atualizar

1. Feche o Fin: clique no ícone dele na barra de menus e em **Sair**.
2. Apague as permissões da versão antiga. Abra o app Terminal e rode:

   ```sh
   tccutil reset ListenEvent app.fin
   tccutil reset Accessibility app.fin
   ```

3. Baixe a versão nova, arraste para **Applications**, escolha substituir e siga de novo os passos da instalação.

Seus ajustes, perfis e partidas continuam guardados.

### Desinstalar

1. Se você ligou **Abrir no login**, desligue em **Ajustes**, dentro do Fin.
2. Feche o Fin pela barra de menus. Ao fechar, ele devolve a aceleração do ponteiro ao macOS.
3. Rode os dois comandos `tccutil` acima e jogue o Fin no Lixo.
4. Para apagar também os dados, jogue no Lixo as pastas `~/Library/Application Support/Fin` e `~/Library/Logs/Fin`. Os backups do mouse ficam na primeira.

## Testar no Windows

O Fin para Windows é uma **versão de teste**. O instalador foi testado num Windows sem mouse, e o app com um mouse simulado. Ninguém usou ainda num PC com um V8 de verdade. Se você tem os dois, o seu teste ajuda muito.

1. Baixe o [Fin-Windows.zip](https://github.com/Giyuulol/fin-app/releases/download/v0.3.0-windows-teste/Fin-Windows.zip) e extraia na pasta Downloads.
2. Abra o `Como-testar.html` antes do instalador. É o [guia de teste](guia-de-teste-no-windows.md): explica como conferir o arquivo, instalar, testar e desfazer.
3. Conte como foi em [Issues](https://github.com/Giyuulol/fin-app/issues), mesmo que dê tudo certo.

O Windows avisa que não conhece quem fez o app, porque o Fin não tem assinatura paga. Em alguns PCs, ele pode bloquear de vez. Não desligue nenhuma proteção por causa do Fin.

Tem as páginas Jogar, Mouse e Ajustes. Ainda não tem os testes do mouse, o modo jogo, o resumo da partida nem os perfis por app.

## O que ele faz

Esta lista é do Mac. No Windows, veja [o que já tem](#testar-no-windows).


- **Mouse:** DPI, frequência de relatório até 8000 Hz, distância de levantamento, filtro de clique duplo, sensor, botões, energia e os quatro perfis.
- **Jogar:** confere tudo o que atrapalha na hora do jogo e corrige com um clique, sempre depois de mostrar o que vai mudar.
- **Modo jogo:** desliga a aceleração do V8 e a rolagem suave enquanto um jogo está na frente.
- **Mac:** aceleração, velocidade e rolagem só para o V8, sem mexer no trackpad, e um perfil para cada app.
- **Testes:** DPI real, ângulo da pegada, rastreio, levantamento, cliques duplos, ritmo dos envios e um mapa das regiões do mousepad em que o sensor falha.
- **Depois da partida:** um resumo com as saídas do jogo, o calor do Mac e o comportamento do mouse.

## Segurança e privacidade

- Antes da primeira gravação de cada sessão, o Fin guarda um backup das configurações do mouse. Toda gravação é conferida.
- O Fin não muda o firmware. Sozinho, ele só troca o perfil em uso, e só nos apps para os quais você criou uma regra.
- Ele não lê nem altera o jogo.
- Nada sai do seu Mac. O Fin não registra o que você digita.

## Algo deu errado?

- **O Fin não acha o mouse:** confira a permissão de Monitoramento de Entrada. Se ela já está ligada, feche o Fin e abra de novo.
- **O Fin diz que encontrou outro mouse:** ele só funciona com o V8 e não mexe em outros modelos.
- **Para relatar um problema:** abra um relato em [Issues](https://github.com/Giyuulol/fin-app/issues). Ele é público. Diga o que você estava fazendo e cole o texto de **Ajustes › Registros › Copiar diagnóstico**, que existe desde a versão 0.3.0. Ele leva a versão e os últimos problemas, sem o número de série do mouse nem o nome da sua conta, e você o vê antes de copiar. Não mande os arquivos da pasta `backups`: eles levam o número de série do seu mouse.

## Licenças

O Fin usa bibliotecas de outras pessoas. Os avisos delas vão dentro do app: no Finder, clique no Fin com a tecla Control, escolha **Mostrar Conteúdo do Pacote** e abra `Contents/Resources/licences`.

O Fin não é um produto oficial e não tem ligação com a Attack Shark.
