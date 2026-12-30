# EditOne

**Um editor de texto grátis para Windows, macOS e Linux que abre tão leve quanto o Bloco de Notas e edita arquivos direto no seu servidor.**

> Este documento é uma tradução. Em caso de diferença, vale a [versão em coreano](README.ko.md).

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<a href="README.fr.md"><img src="assets/languages/fr.svg" width="66" height="20" alt="Français"></a>
<a href="README.es.md"><img src="assets/languages/es.svg" width="66" height="20" alt="Español"></a>
<picture><img src="assets/languages/pt-BR-active.svg" width="66" height="20" alt="Português (Brasil)"></picture>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2012%2B%20%7C%20Linux%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=pt)

![EditOne com pastas e arquivos à esquerda, o editor no meio e uma aba de conversa com a IA à direita](images/editone-en.png)

## Visão geral

O Bloco de Notas é leve, mas deixa a desejar assim que o trabalho cresce um pouco. Já um ambiente de desenvolvimento é pesado demais para abrir só para mudar uma linha. O EditOne é um **editor de texto grátis** que preenche esse espaço: abre rápido e mantém suas anotações, arquivos de configuração, código-fonte e logs em abas, tudo em uma única janela.

Edite muitas linhas de uma vez, localize e substitua em vários arquivos e recupere textos com caracteres estranhos. Use-o como **alternativa ao Bloco de Notas**, como **editor de código** com realce de sintaxe ou para ler arquivos de log com dezenas de megabytes.

Com os arquivos de um servidor é a mesma coisa. Conecte-se por SSH, SFTP, FTP ou FTPS, abra um arquivo, pressione `Ctrl+S` e ele é salvo direto no servidor. Chega de baixar, editar e enviar de novo. E, quando bater a preguiça de editar à mão, diga a um agente de IA o que você quer e reverta se não gostar do resultado.

## Principais recursos

- **Realce de sintaxe** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Escolhido automaticamente pela extensão do arquivo.
- **Editar muitas linhas de uma vez** — Digite em vários lugares com múltiplos cursores ou selecione um retângulo para pegar uma única coluna.
- **Localizar e substituir em uma pasta** — Localize e substitua texto em muitos arquivos de uma só vez. Escolha expressões regulares, tipos de arquivo, subpastas e se o `.gitignore` deve ser seguido.
- **Tela dividida** — Divida em esquerda/direita ou em cima/embaixo para ver dois arquivos juntos.
- **Comparação** — Coloque o que você está editando ao lado do arquivo salvo, com as diferenças marcadas.
- **Ajudas de edição** — Dobramento de código, guias de recuo, realce da mesma palavra, recuo automático, ativar e desativar comentários.
- **Ferramentas de linhas e conversões** — Ordenar linhas, remover linhas duplicadas, trocar maiúsculas e minúsculas, camelCase · snake_case, escape de Base64, URL, HTML e JSON, tempo Unix, hashes MD5 · SHA.
- **Macros, histórico da área de transferência, snippets** — Grave o que você digita e repita, cole algo que copiou antes e digite uma abreviação para inserir textos que usa sempre.
- **Visualização do Markdown** — Mostra o resultado ao lado do texto enquanto você digita.
- **Formatar documentos, verificar a sintaxe** — Arrume JSON · XML e encontre erros de sintaxe em JSON · XML · PHP · JavaScript · CSS · HTML · Python.
- **Codificações** — São 21, incluindo UTF-8, UTF-16, CP949, Shift_JIS, GB18030 e Big5. Também dá para converter de uma vez todos os arquivos de uma pasta.
- **Recupera o que você estava escrevendo** — Se o PC desligar de repente, como em uma queda de energia, o texto não salvo volta na próxima vez que você abrir o EditOne. As abas que estavam abertas também são reabertas.
- **Editar arquivos em um servidor** — SSH, SFTP, FTP, FTPS. Antes de salvar, o EditOne verifica se outra pessoa alterou o arquivo, e cada salvamento faz backup do conteúdo anterior.
- **Agentes de IA** — Peça alterações com suas próprias palavras, veja em cores o que mudou e reverta tudo de uma vez.
- **9 temas, 22 idiomas** — Claro · Escuro e também Lavanda · Menta · Sépia · Rosa · Meia-noite · Floresta.

## Download / Instalação

| Tipo | Link |
|---|---|
| Instalador para Windows | [Baixar](https://down.kilho.net/editone?lang=pt) |
| Versão portátil para Windows (ZIP) | [Baixar](https://down.kilho.net/editone?lang=pt&nosetup) |
| macOS (dmg) | [Baixar](https://down.kilho.net/editone?lang=pt&mac) |
| Linux (AppImage, x86_64) | [Baixar](https://down.kilho.net/editone?lang=pt&linux) |

- **Windows** — Na versão portátil, descompacte o ZIP em qualquer lugar e execute `EditOne.exe`. As configurações e a lista de servidores ficam ao lado do programa, então vão junto com você no pen drive. O menu de contexto e as associações de arquivo fazem parte da versão instalada.
- **macOS** — Abra o dmg e arraste o EditOne para a pasta Aplicativos.
- **Linux** — Dê permissão de execução ao AppImage baixado e abra-o. Não há nada para instalar.

As telas e os menus deste documento são da versão para Windows.

## Como usar

Neste documento, o **Explorador** é a lista de pastas e arquivos do lado esquerdo do EditOne; o que vem com o Windows é chamado de "Explorador de Arquivos do Windows". Um **painel** é uma parte de uma janela dividida, com sua própria fileira de abas.

### Primeiros passos

**1. Abra um arquivo, edite e salve**

![EditOne depois de escolher uma unidade e uma pasta no Explorador e dar um clique duplo em index.php para editá-lo](images/open-pt-BR.webp)

Escolha uma unidade na lista no topo do Explorador (1 na imagem), clique em uma pasta (2) e dê um clique duplo em um arquivo na lista de baixo (3). Faça suas alterações (4) e pressione `Ctrl+S` para salvar. Uma aba com alterações não salvas tem um ponto azul.

Você também pode soltar um arquivo na janela ou pressionar `Ctrl+O`. Para começar algo novo, pressione `Ctrl+N`. Na tela vazia, basta colar um texto copiado e ele vira um novo documento.

**2. Adicione um servidor**

![Janela Servidores: clique em Adicionar, host e pasta inicial preenchidos e clique em OK](images/server-pt-BR.webp)

Você só precisa disso se edita arquivos em um servidor. Em **Arquivo > Servidores**, clique em **Adicionar** (1) e preencha o protocolo, o host, o usuário e a autenticação (2). Se você informar uma pasta inicial, ela aparece primeiro ao conectar (3). Clique em **OK** para salvar (4). Deixe a senha em branco para que ela seja pedida ao conectar.

**3. Abra e edite um arquivo do servidor**

![EditOne com o servidor web escolhido no Explorador e config.php aberto, com o nome do servidor e o caminho na barra de status](images/remote-pt-BR.webp)

Escolha o servidor na lista no topo do Explorador e o EditOne conecta na hora (1). Dê um clique duplo em um arquivo para abri-lo (2), edite (3) e pressione `Ctrl+S` para salvá-lo no servidor. A barra de status, embaixo, mostra em qual servidor o arquivo está (4).

### A janela

![Janela do EditOne numerada: menu, Explorador, abas, editor, ícone de agente, aba de conversa e barra de status](images/screen-pt-BR.webp)

| N.º | Nome | O que faz |
|---|---|---|
| 1 | Menu | Arquivo · Editar · Pesquisar · Exibir · Documento · Ferramentas |
| 2 | Local | Escolha uma unidade, biblioteca ou servidor. Passe o mouse por cima e gire a roda para ir de um a outro. A seta redonda ao lado atualiza a lista |
| 3 | Pastas | Clique em uma para listar os arquivos dela embaixo. Clique com o botão direito para Novo arquivo, Nova pasta, Renomear e Localizar nesta pasta |
| 4 | Lista de arquivos | Clique duplo para abrir. A lista bem embaixo filtra por tipo de arquivo |
| 5 | Abas | Arraste para mudar a ordem, clique com o botão do meio para fechar. Clique com o botão direito para Fechar outras e mais |
| 6 | Editor | Números de linha e texto. Passe o mouse à direita dos números de linha para ver os marcadores de dobramento |
| 7 | Ícone de agente | Clique para abrir uma aba de conversa onde você fala com a IA |
| 8 | Aba de conversa | Reúne a conversa e os arquivos que a IA alterou. Digite na caixa de baixo |
| 9 | Barra de status | Caminho · linha e coluna · sintaxe · codificação · quebras de linha. Clique na linha e coluna para ir a uma linha |

`Ctrl+Shift+E` mostra e oculta o Explorador. Arraste as bordas para mudar a largura e a altura.

**Atalhos de teclado úteis**

| Tecla | Ação | Tecla | Ação |
|---|---|---|---|
| `Ctrl+N` · `Ctrl+O` | Novo · Abrir | `Ctrl+Shift+O` | Abertura rápida remota |
| `Ctrl+S` · `Ctrl+Shift+S` | Salvar · Salvar como | `Ctrl+W` | Fechar |
| `Ctrl+Shift+T` | Reabrir aba fechada | `Ctrl+Tab` | Próxima aba |
| `Ctrl+F` · `Ctrl+H` | Localizar · Substituir | `Ctrl+Shift+F` | Localizar/substituir na pasta |
| `F3` · `Shift+F3` | Localizar próxima · Localizar anterior | `Ctrl+G` | Ir para a linha |
| `Ctrl+D` | Duplicar seleção | `Ctrl+Shift+L` | Excluir linha |
| `Alt+Acima` · `Alt+Abaixo` | Mover linha | `Alt+C` | Modo de seleção em coluna |
| `Ctrl+Shift+D` | Adicionar próxima ocorrência | `Alt+F3` | Selecionar todas as ocorrências |
| `Ctrl+/` | Alternar comentário | `Alt+Shift+F` | Formatar documento |
| `Ctrl+Shift+[` · `Ctrl+Shift+]` | Recolher tudo · Expandir tudo | `Ctrl+\` | Dividir esquerda/direita |
| `Ctrl+Alt+V` | Histórico da área de transferência | `Ctrl+J` | Inserir snippet |
| `Ctrl+Shift+R` · `Ctrl+Shift+P` | Gravar macro · Executar macro | `Ctrl+Shift+V` | Visualização do Markdown |
| `F6` | Ir para o outro painel | `Ctrl++` · `Ctrl+-` · `Ctrl+0` | Ampliar · Reduzir · Restaurar zoom |

### Dicas

**Quando a mesma palavra precisa mudar em dez lugares**

![Painel esquerdo: price selecionado em quatro lugares ao mesmo tempo. Painel direito: só a coluna de códigos de status de um log, selecionada em retângulo](images/cursors-pt-BR.webp)

Selecione a palavra e pressione `Ctrl+Shift+D` para adicionar mais uma ocorrência a cada vez. `Alt+F3` seleciona todas as ocorrências do documento. É só começar a digitar e todas mudam juntas (1). Para colocar cursores em pontos que não têm nada a ver um com o outro, segure `Ctrl` e clique.

**Quando você precisa da seleção em coluna que o Bloco de Notas não tem**
Segure `Alt` e arraste para selecionar um retângulo (2 na imagem acima). Serve para excluir ou copiar uma única coluna de um texto alinhado. Pelo teclado, ative o Modo de seleção em coluna com `Alt+C` e use `Shift` e as setas.

**Quando a empresa muda de nome e dezenas de arquivos precisam acompanhar**

![Janela Localizar/substituir na pasta com o texto, a pasta e os tipos de arquivo preenchidos, e o EditOne depois de clicar em uma linha do resultado](images/find-pt-BR.webp)

Pressione `Ctrl+Shift+F` e digite o texto a localizar e o substituto (1) e a pasta (2). Escreva os tipos de arquivo como `*.php;*.js` e ative as opções de que precisar (3). Clique em **Localizar** (4) e os resultados aparecem embaixo; clique em uma linha para ir até aquele ponto (5).

**Substituir tudo** mostra primeiro quantos lugares vão mudar e pergunta. Os arquivos abertos em abas mudam só dentro da aba, então você pode conferir tudo antes de salvar.

**Quando você quer localizar só nos arquivos abertos**
Pressione `Ctrl+F` e ative **Todas as abas** na barra de localizar. O EditOne localiza e substitui em todas as abas abertas.

**Quando o Bloco de Notas mostra caracteres estranhos**

![UTF-8 escolhido em Reabrir com codificação, no menu Documento, para ler de novo anotações com caracteres estranhos](images/encoding-pt-BR.webp)

Se um arquivo txt está cheio de caracteres como "Ã£" no lugar de "ã", o arquivo em si geralmente está bom; ele só está sendo lido com a codificação errada. Clique em **Documento** (1), depois em **Reabrir com codificação** (2) e escolha UTF-8 (3). Para arquivos antigos em português, em que os acentos costumam virar "�", tente `windows-1252`; para japonês, `Shift_JIS`; e para chinês, `gb18030` ou `Big5`.

**Quando você quer salvar em UTF-8 para os acentos nunca mais se perderem**
Escolha `UTF-8` em **Documento > Codificação ao salvar** e salve. O mesmo menu alterna as quebras de linha entre CRLF e LF.

**Quando é preciso converter para UTF-8 todos os arquivos de uma pasta**
Em **Ferramentas > Converter codificação na pasta**, escolha a pasta e a codificação e clique em **Visualizar** para ver quais arquivos vão mudar. Deixe **Manter os originais como .bak** ativado, clique em **Aplicar** e fique tranquilo.

**Quando você abre um arquivo de log grande que o Bloco de Notas sofre para carregar**
Para arquivos com mais de 50 MB, você escolhe entre **Ler o início** e **Ler tudo**. O início abre na hora, e a aba é somente leitura para você não alterar nada sem querer.

**Quando você não lembra o que alterou**

![Comparação: config.php em edição à esquerda, o config.php salvo à direita e as linhas diferentes coloridas](images/compare-pt-BR.webp)

**Ferramentas > Comparar com arquivo salvo** coloca o que você está editando (1) ao lado do arquivo salvo (2) e colore as linhas diferentes (3). `F8` vai para a próxima diferença e `Shift+F8` para a anterior.

**Quando o computador apagou antes de você salvar**
Enquanto você escreve, seu texto vai sendo guardado em segundo plano. Mesmo depois de uma queda de energia ou de um desligamento forçado, ele está de volta na aba na próxima vez que você abrir o EditOne. Inclusive aquela anotação que nunca chegou a ganhar nome.

**Quando você fechou a aba errada**
Pressione `Ctrl+Shift+T` e o arquivo que você acabou de fechar abre de novo. Continue pressionando para trazer de volta os que foram fechados antes dele.

**Quando você precisa do que copiou antes da última coisa que copiou**

![Lista do histórico da área de transferência aberta no cursor depois de "Página do evento: ", com o endereço da linha 1 sendo escolhido](images/clip-pt-BR.webp)

`Ctrl+Alt+V` lista os textos que você copiou recentemente. Pressione o número ou dê um clique duplo (1) para colar. Copie primeiro várias coisas daqui e dali e depois cole só as que precisar, uma após a outra.

**Quando você digita a mesma despedida em todo e-mail**
Escreva uma abreviação e o texto que ela representa em **Ferramentas > Editar snippets**. No editor, digite a abreviação e pressione `Tab`, e ela vira o texto completo. Se esquecer a abreviação, escolha na lista com `Ctrl+J`. Cada sintaxe pode ter seus próprios snippets.

**Quando é preciso remover linhas duplicadas de uma lista**
Escolha **Editar > Ferramentas de linhas > Remover linhas duplicadas**. Sem nada selecionado, vale para o documento inteiro. **Classificar linhas** e **Remover espaços no final das linhas** ficam no mesmo lugar.

**Quando toda linha precisa de aspas e vírgula**
Selecione as linhas, abra **Editar > Ferramentas de linhas > Adicionar prefixo/sufixo às linhas** e digite o texto a adicionar no início e no fim. Transformar em lista uma coluna copiada do Excel leva poucos segundos.

**Quando as linhas estão na ordem errada**
Não precisa recortar e colar: segure `Alt` e pressione a seta para cima ou para baixo para mover a linha. `Ctrl+D` a duplica, `Ctrl+Shift+L` a exclui.

**Quando você tem que repetir os mesmos passos cem vezes**
Pressione `Ctrl+Shift+R`, faça uma vez à mão e pressione `Ctrl+Shift+R` de novo: agora é uma macro. `Ctrl+Shift+P` a repete uma vez. Ou digite 100 em **Ferramentas > Macro > Executar macro várias vezes** e vá buscar um café. Vai terminar antes de você voltar.

**Quando o JSON está espremido em uma linha só**
Pressione `Alt+Shift+F` e o JSON ou XML é organizado com o recuo certo.

**Quando uma vírgula que falta quebra tudo**
**Ferramentas > Verificar sintaxe** informa a linha e a coluna em que há algo errado. Verifica JSON · XML · PHP · JavaScript · CSS · HTML · Python.

**Quando você ia procurar um site para converter maiúsculas, Base64 ou tempo Unix**
Selecione o texto e abra **Editar > Converter**. MAIÚSCULAS · minúsculas · camelCase · snake_case, Base64 · URL · HTML · JSON, tempo Unix e datas, hashes MD5 · SHA: está tudo lá. Não precisa colar dados da empresa em um site que você não conhece.

**Quando você quer dois arquivos lado a lado**
`Ctrl+\` divide a janela em esquerda e direita. Para dividir em cima e embaixo, escolha **Exibir > Dividir superior/inferior**. Cada painel tem sua própria fileira de abas, e `F6` alterna entre eles. **Mover aba para o outro painel** manda o arquivo atual para o outro lado.

**Quando você está lendo um código longo que outra pessoa escreveu**
Recolha tudo com `Ctrl+Shift+[` e só fica o esqueleto. Clique no marcador ao lado do número de uma linha para expandir só a parte que interessa. Coloque o cursor em uma palavra e a mesma palavra é realçada em todo lugar.

**Quando você quer ver o README enquanto escreve**
Pressione `Ctrl+Shift+V` em um arquivo Markdown para ter ao lado uma visualização que acompanha o que você digita.

**Quando você quer abrir arquivos pelo botão direito (versão instalada no Windows)**
Clique com o botão direito em um arquivo para **Editar com EditOne**, ou em uma pasta para **Abrir no EditOne**. No Windows 11, eles ficam direto no menu principal. Ative ou desative com **Usar menu de contexto** em **Configurações > Geral**.

**Quando os arquivos txt devem abrir no EditOne com clique duplo (versão instalada no Windows)**
Marque as extensões em **Configurações > Associações**. Se outro programa já é dono de uma extensão, aparece **Não aplicado**. Clique ali para abrir a janela de escolha do Windows e selecione o EditOne.

**Quando você já está em casa e pedem uma correção no site**
Se o servidor está na sua lista, abra o EditOne, escolha o servidor, abra o arquivo, corrija e pressione `Ctrl+S`. É só isso. Se souber o caminho, pressione `Ctrl+Shift+O` e digite **servidor:caminho**, como `web:/var/www/index.php`, para abrir direto.

**Quando um colega está editando o mesmo arquivo no servidor**

![Mensagem de que o arquivo foi alterado no servidor, com a opção de Comparar com servidor ou Substituir](images/conflict-pt-BR.webp)

Antes de salvar, o EditOne verifica se o arquivo no servidor mudou nesse meio-tempo. Se mudou, veja as diferenças com **Comparar com servidor** (1) e decida, ou escolha **Substituir** (2). Você nunca apaga o trabalho de um colega sem saber.

**Quando salvar em um servidor em produção faz a mão tremer**
Cada salvamento faz backup, no seu próprio computador, do conteúdo anterior do arquivo do servidor, os últimos 5 de cada arquivo. Se a conexão cair, suas alterações continuam na aba.

**Quando o arquivo pertence à conta do servidor web**
Digite um nome de conta como `www` em **Editar como outro usuário (sudo)** na lista de servidores, e os arquivos são abertos e salvos com as permissões dessa conta. O dono e as permissões do arquivo continuam como estavam.

**Quando abrir um programa de FTP separado dá trabalho demais**
Arraste arquivos ou pastas do Explorador de Arquivos do Windows para uma pasta do servidor no Explorador do EditOne para enviá-los; arraste no sentido contrário para baixá-los. Se um nome já existir, você escolhe se quer substituir ou ignorar. Clique com o botão direito em um arquivo do servidor para criar um arquivo ou uma pasta, renomeá-lo ou excluí-lo.

**Quando você prefere que a IA edite o código**

![EditOne com uma aba de conversa aberta pelo ícone de agente, um pedido de comentário e as linhas adicionadas em verde](images/ai-pt-BR.webp)

1. Em **Configurações > Extensões**, clique em **Usar** ao lado do agente de IA que você quer, e ele é instalado.
2. Com um arquivo aberto, clique no ícone de agente no canto superior direito (1 na imagem). Na primeira vez, entre com a sua conta desse serviço.
3. Digite algo como "adicione comentários a esta função" e envie (2). O agente sabe qual arquivo está aberto e qual texto você selecionou, então basta dizer "este arquivo" ou "a parte selecionada". Com arquivos abertos de um servidor é igual.
4. Os arquivos alterados aparecem abaixo da resposta. Clique em um deles (3) para ver as linhas adicionadas em verde e as removidas em vermelho (4). Se não gostar, clique em **Reverter** (5).

**Quando você se pergunta o que a IA está aprontando**
Os comandos que ela executa, os resultados e as alterações aparecem na conversa, em ordem. Clique em **… mais n linhas** para expandir um conteúdo longo. Uma mensagem enviada enquanto ela trabalha sai quando a resposta atual termina. Anexe arquivos ou imagens com **+** e abra uma conversa anterior nas conversas recentes para continuá-la.

**Quando a tela branca incomoda os olhos à noite**
Escolha o tema Escuro, Meia-noite ou Floresta em **Configurações > Geral**. Se você gosta da cor do papel, tem o Sépia. Se não mexer em nada, o EditOne segue a configuração clara ou escura do Windows.

**Quando você precisa dele no papel (Windows)**
Imprima com `Ctrl+P`. Também dá para imprimir só a parte selecionada.

**Quando você usa um Mac**
Nos atalhos, leia `⌘` no lugar de `Ctrl` e `⌥` no lugar de `Alt`. Salvar é `⌘S`, e Localizar/substituir na pasta é `⇧⌘F`.

### Perguntas frequentes

#### Procuro uma alternativa grátis ao Bloco de Notas. O EditOne dá conta?

Tudo o que você fazia no Bloco de Notas funciona. Além disso, você ganha abas, recuperação depois de um desligamento repentino, edição de muitas linhas de uma vez, localizar e substituir em uma pasta e modo escuro. E é grátis no trabalho e na escola também.

#### Como corrigir caracteres estranhos em um arquivo txt?

Abra o arquivo no EditOne e escolha `UTF-8` ou `windows-1252` em **Documento > Reabrir com codificação**. Quando o texto aparecer certo, defina **Documento > Codificação ao salvar** como `UTF-8` e salve. O importante é não salvar enquanto ele ainda estiver com caracteres estranhos.

#### Como abrir um arquivo txt muito grande ou um arquivo de log no Windows?

Solte-o na janela. Se passar de 50 MB, você escolhe entre dar uma olhada rápida no início e ler tudo.

#### Como localizar e substituir texto em vários arquivos de uma vez?

Pressione `Ctrl+Shift+F`, digite o texto a localizar, o substituto e a pasta e clique em **Substituir tudo**. Antes, você vê quantos lugares vão mudar e precisa confirmar.

#### Dá para editar arquivos por SSH, SFTP ou FTP sem baixar?

Sim. Adicione o servidor em **Arquivo > Servidores** e escolha-o no Explorador para ver as pastas dele. Abra um arquivo, edite, pressione `Ctrl+S` e ele é salvo direto no servidor.

#### Funciona no Mac e no Linux?

Sim. Há um dmg para macOS e um AppImage para Linux. A edição de arquivos em um servidor e os agentes de IA também estão incluídos neles.

#### Dá para usar sem instalar?

A versão portátil para Windows roda direto da pasta descompactada, e a versão para Linux é um único arquivo que você executa.

## Configuração

![Janela Configurações com as categorias Geral, Extensões, Associações e Sobre, e as opções de tema, idioma e fonte](images/prefs-pt-BR.webp)

Altere as configurações em **Ferramentas > Configurações**; as mudanças valem na hora. **Redefinir** restaura os valores padrão.

| N.º | Categoria | Item | Padrão |
|---|---|---|---|
| 1 | Geral | Tema (Sistema · Claro · Escuro · Lavanda · Menta · Sépia · Rosa · Meia-noite · Floresta) | Sistema |
| 1 | Geral | Idioma (Sistema + 22 idiomas) | Sistema |
| 1 | Geral | Fonte · Tamanho da fonte | Consolas · 10 |
| 1 | Geral | Largura da tabulação · Inserir caracteres de tabulação | 4 · Ativado |
| 1 | Geral | Recuo automático | Ativado |
| 1 | Geral | Continuar a última sessão ao iniciar | Ativado |
| 1 | Geral | Usar menu de contexto (versão instalada no Windows) | Ativado após a instalação |
| 2 | Extensões | Usar · remover agentes de IA | Nenhum |
| 3 | Associações | Extensões que abrem no EditOne com clique duplo (versão instalada no Windows) | Nenhuma |
| 4 | Sobre | Versão, licenças de código aberto | |

Números de linha · Mostrar espaços em branco · Quebra automática de linha · Guias de recuo · Realçar palavra igual · Dobramento de código são ativados e desativados no menu **Exibir**. O tamanho da janela, a largura do Explorador e a tela dividida voltam na próxima vez que você abrir o EditOne.

## Requisitos

- Windows 10 ou Windows 11, **64 bits**
- macOS 12 ou posterior (Apple silicon · Intel)
- Linux **64 bits** (x86_64) — Ubuntu 22.04 · Debian 12 ou posterior
- Não é preciso instalar nenhum runtime ou componente extra.
- Os agentes de IA são baixados no primeiro uso e precisam de conexão com a internet e de uma conta nesse serviço.

## Atualizações

O EditOne **não** se atualiza sozinho. Ao abrir, ele verifica se há uma nova versão e apenas avisa; as novas versões são publicadas manualmente depois de uma verificação interna e anunciadas na [página do EditOne](https://kilho.net/editone). Consulte o [aviso sobre a política de atualizações](https://en.kilho.net/archives/notice/2940).

## Licença

O EditOne é **Freeware**. Use no trabalho, em casa, em órgãos públicos e em escolas, de graça e sem restrições, e redistribua livremente sem modificações. As licenças dos componentes de código aberto que ele usa são mostradas em **Configurações > Sobre**.

## Links

- Site: <https://kilho.net/editone>
- Apresentação: <https://editone.kilho.net>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
