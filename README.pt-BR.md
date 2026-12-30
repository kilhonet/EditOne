# EditOne

**Um editor de texto gratuito para Windows, macOS e Linux, leve e rápido, com edição de arquivos em servidores remotos e suporte a IA.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · Português (Brasil) · [Français](README.fr.md)

> Este documento é uma tradução. Em caso de divergência, prevalece a [versão em coreano](README.ko.md).

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2012%2B%20%7C%20Linux%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=pt)

![Captura de tela do EditOne](images/editone-en.png)

## Visão geral

O EditOne é um editor de texto leve que abre rápido. Mantenha código-fonte, arquivos de configuração, logs e anotações abertos em abas e use, em uma única janela, recursos de edição como realce de sintaxe, dobramento de código, múltiplos cursores, seleção em coluna, divisão da tela e comparação, junto com ferramentas como localizar na pasta, macros, snippets e conversão de codificação.

Navegue pelas pastas do seu PC no painel esquerdo e abra arquivos por ali, ou abra-os direto pelo menu de contexto do Explorador ou pelas associações de arquivo.

Além disso, o EditOne abre arquivos de servidores SSH, SFTP, FTP e FTPS como se fossem arquivos do seu PC e os salva direto com Ctrl+S, e você pode conversar com um agente de IA e pedir que ele edite seus arquivos.

## Recursos

- **Realce de sintaxe** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Escolhido automaticamente pela extensão.
- **Ajudas de edição** — dobramento de código, guias de recuo, realce da mesma palavra, recuo automático, alternar comentário.
- **Múltiplos cursores e seleção em coluna** — Ctrl+clique para digitar em vários lugares ao mesmo tempo, Alt+arrastar para selecionar um retângulo.
- **Divisão da tela** — divida em esquerda/direita ou superior/inferior para ver dois arquivos juntos.
- **Comparação** — compare o que você está editando lado a lado com o arquivo salvo.
- **Localizar/substituir na pasta** — expressões regulares, tipos de arquivo, subpastas, seguir `.gitignore`.
- **Ferramentas de linhas · Conversão** — classificação, remoção de linhas duplicadas, maiúsculas/minúsculas, camelCase · snake_case, escape de Base64, URL, HTML e JSON, tempo Unix, hashes MD5 · SHA.
- **Macros · Histórico da área de transferência · Snippets** — grave teclas e repita, cole algo que você copiou antes, insira textos frequentes com uma abreviação.
- **Visualização do Markdown · Formatar documento · Verificar sintaxe** — formata JSON · XML, verifica a sintaxe de JSON · XML · PHP · JavaScript · CSS · HTML · Python.
- **Codificações** — 21 codificações, incluindo UTF-8, UTF-16, CP949, Shift_JIS, GB18030 e Big5, além da conversão em lote dos arquivos de uma pasta.
- **Recuperação do que não foi salvo** — abas fechadas sem salvar voltam como estavam na próxima vez que você abrir o programa.
- **Edição em servidores remotos** — abra e salve arquivos direto em servidores SSH, SFTP, FTP e FTPS. Antes de salvar, o EditOne verifica se o arquivo mudou no servidor e, a cada salvamento, faz backup do conteúdo anterior.
- **Agentes de IA** — peça pelo chat que um agente edite arquivos, acompanhe o trabalho, veja o que ele alterou e reverta tudo de uma vez.
- **9 temas, 22 idiomas** — Claro · Escuro e também Lavanda · Menta · Sépia · Rosa · Meia-noite · Floresta.

## Download / Instalação

| Pacote | Link |
|---|---|
| Instalador para Windows | [Baixar](https://down.kilho.net/editone?lang=pt) |
| Portátil para Windows (ZIP) | [Baixar](https://down.kilho.net/editone?lang=pt&nosetup) |
| macOS (dmg) | [Baixar](https://down.kilho.net/editone?lang=pt&mac) |
| Linux (AppImage, x86_64) | [Baixar](https://down.kilho.net/editone?lang=pt&linux) |

Na versão portátil, descompacte o ZIP em qualquer lugar e execute `EditOne.exe`. As configurações e a lista de servidores ficam ao lado do executável, então acompanham você em um pen drive. O menu de contexto do Explorador e as associações de arquivo são usados na versão instalada.

No macOS, abra o dmg e arraste o EditOne para a pasta Aplicativos. As telas e os menus deste documento se baseiam na versão para Windows.

No Linux, dê permissão de execução ao AppImage baixado e abra-o. Não há nada para instalar.

## Como usar

### Primeiros passos

1. Abra o EditOne.
2. Arraste um arquivo para a janela, use **Arquivo > Abrir** (Ctrl+O) ou dê um clique duplo em um arquivo de uma pasta no painel esquerdo. Para começar algo novo, pressione Ctrl+N ou cole o texto copiado direto na tela vazia.
3. Edite e use **Salvar** (Ctrl+S).

### A janela

| Área | O que faz |
|---|---|
| **Menu** | Arquivo · Editar · Pesquisar · Exibir · Documento · Ferramentas. Fica dentro da barra de título |
| **Painel esquerdo** | Escolha uma unidade, pasta ou servidor na caixa de combinação de cima e abra arquivos pela árvore de pastas e pela lista de arquivos. A caixa de baixo filtra por tipo de arquivo |
| **Abas** | Uma por arquivo aberto. Arraste para reordenar, clique com o botão do meio para fechar e use o botão direito para Fechar outras e mais |
| **Editor** | Números de linha · margem de dobramento · texto |
| **IA** | Clique no ícone de um agente no canto superior direito para abrir uma aba de conversa |
| **Barra de status** | Caminho · linha e coluna · sintaxe · codificação · quebras de linha. Clique na linha/coluna para ir a uma linha |

Ative e desative o painel esquerdo em **Exibir > Explorador** (Ctrl+Shift+E) e arraste as bordas para mudar a largura e a altura da árvore. Com o mouse sobre a caixa de combinação de cima, gire a roda para passar pelas unidades, pastas e servidores.

### Como…

**Editar direto do Explorador**
Na versão instalada, clique com o botão direito em um arquivo para **Editar com EditOne**, ou em uma pasta para **Abrir no EditOne**. Ao abrir uma pasta, o painel esquerdo mostra essa pasta. Se as opções não aparecerem, ative **Usar menu de contexto** em **Configurações > Geral**. No Windows 11 elas aparecem no menu principal.

**Abrir arquivos de texto no EditOne com clique duplo**
Marque as extensões em **Configurações > Associações** (txt · log · md · ini · json · xml · yaml · html · css · php · py · c · cpp · java · go · rs · sh e outras). Se outro programa já usa uma extensão, aparece **[Não aplicado]**; clique nele para abrir o seletor de aplicativos padrão do Windows e mudar para o EditOne.

**Alterar vários lugares de uma vez**
- Use **Ctrl+clique** para colocar vários cursores; o que você digitar entra em todos eles.
- Selecione uma palavra e pressione **Ctrl+Shift+D** para selecionar mais uma ocorrência a cada vez; **Alt+F3** seleciona todas as ocorrências do documento.
- Use **Alt+arrastar**, ou ative **Editar > Modo de seleção em coluna** (Alt+C) e arraste, para selecionar um retângulo. Útil para excluir ou copiar só uma coluna de texto alinhado como uma tabela.

**Mover, duplicar e organizar linhas**
**Alt+seta para cima ou para baixo** move linhas, **Ctrl+D** duplica e **Ctrl+Shift+L** exclui a linha. **Editar > Ferramentas de linhas** tem Classificar linhas · Classificar linhas em ordem decrescente · Remover linhas duplicadas · Remover espaços no final das linhas · Adicionar prefixo/sufixo às linhas. Prático para colocar aspas ou vírgulas em cada linha e montar uma lista.

**Converter texto · codificar · hash**
Selecione o texto e escolha em **Editar > Converter**: MAIÚSCULAS (Ctrl+Shift+U) · minúsculas (Ctrl+U) · camelCase · snake_case · kebab-case, escape e remoção de escape de Base64 · URL · HTML · Unicode · JSON, conversão entre tempo Unix e data, hashes MD5 · SHA-1 · SHA-256 · SHA-512.

**Localizar e substituir em todo o projeto**
Em **Pesquisar > Localizar/substituir na pasta** (Ctrl+Shift+F), digite o texto, a pasta e os tipos de arquivo (como `*.php;*.js`). Você pode escolher Diferenciar maiúsculas/minúsculas · Palavra inteira · Expressão regular · Incluir subpastas · Seguir .gitignore. Clique em uma linha do resultado para ir até ela. **[Substituir tudo]** mostra primeiro quantas ocorrências serão alteradas e pergunta. Arquivos abertos em abas são alterados dentro da aba e não são salvos, então você pode conferir antes de salvar. Também dá para começar direto clicando com o botão direito em uma pasta no painel esquerdo > **Localizar nesta pasta**.

**Localizar em todas as abas abertas**
Ative **[Todas as abas]** na barra de localizar (Ctrl+F) para localizar e substituir em todas as abas abertas.

**Ver dois arquivos lado a lado**
**Exibir > Dividir esquerda/direita** (Ctrl+\\) ou **Dividir superior/inferior**. Cada painel tem sua própria fileira de abas, e **F6** vai para o outro painel. **Mover guia para o outro painel** envia a aba atual para o outro lado.

**Ver o que você alterou**
**Ferramentas > Comparar com arquivo salvo** mostra o conteúdo atual e o arquivo salvo lado a lado, com as linhas diferentes marcadas. **F8 / Shift+F8** vai para a próxima / anterior diferença.

**Recolher código longo**
Passe o mouse na margem de dobramento, à direita dos números de linha, para ver os marcadores. Clique em um para recolher aquele bloco; **Ctrl+Shift+[** recolhe tudo e **Ctrl+Shift+]** expande tudo. **Ctrl+/** alterna o comentário das linhas selecionadas.

**Repetir a mesma tarefa várias vezes**
Clique em **Ferramentas > Macro > Gravar macro** (Ctrl+Shift+R), faça a tarefa uma vez pelo teclado e clique de novo para encerrar a gravação. **Executar macro** (Ctrl+Shift+P) a repete, e **Executar macro várias vezes** a executa de uma vez o número de vezes que você definir.

**Colar de novo algo que você copiou antes**
**Editar > Colar do histórico da área de transferência** (Ctrl+Alt+V) lista o que você copiou recentemente. Escolha pelo número ou com um clique.

**Inserir textos frequentes rapidamente (snippets)**
Em **Ferramentas > Editar snippets**, escreva uma abreviação e o texto a inserir. No editor, digite a abreviação e pressione **Tab**, ou escolha na lista com **Ctrl+J**. Você pode ter snippets diferentes para cada sintaxe.

**Escrever um README vendo o resultado**
Em um arquivo Markdown, ative **Exibir > Visualização do Markdown** (Ctrl+Shift+V) para ver ao lado uma visualização que muda conforme você digita.

**Deixar legível um JSON de uma linha só**
**Ferramentas > Formatar documento** (Alt+Shift+F) recua e organiza JSON · XML. **Ferramentas > Verificar sintaxe** encontra erros de sintaxe em JSON · XML · PHP · JavaScript · CSS · HTML · Python e informa a linha e a coluna.

**Quando o texto aparece com caracteres estranhos**
Em **Documento > Reabrir com codificação**, escolha CP949 · Shift_JIS · GB18030 · Big5 · Windows-1252 e outras para ler o arquivo de novo nessa codificação. A codificação e as quebras de linha (CRLF · LF) usadas ao salvar são alteradas em **Documento > Codificação ao salvar** e **Quebras de linha**. A barra de status mostra os valores atuais.

**Converter de uma vez a codificação dos arquivos de uma pasta**
Em **Ferramentas > Converter codificação na pasta**, escolha a pasta, os tipos de arquivo, a codificação de destino e as quebras de linha e clique em **[Visualizar]** para ver os arquivos que serão convertidos e os que já correspondem. Para ter segurança, deixe **Manter os originais como .bak** ativado e clique em **[Aplicar]**.

**Fechei uma aba sem querer**
**Arquivo > Reabrir aba fechada** (Ctrl+Shift+T). Abas que ficaram sem salvar quando você fechou o EditOne voltam com o conteúdo na próxima vez que você abrir o programa. Para não reabrir as abas anteriores ao iniciar, desative **Continuar a última sessão ao iniciar** em **Configurações > Geral**.

**Abrir um arquivo de log muito grande**
Para arquivos com mais de 50 MB, você pode escolher entre **Ler o início** e **Ler tudo**. Ler só o início abre rápido, em uma aba somente leitura.

**Abrir mais uma janela**
Execute o EditOne de novo sem arquivo para abrir uma nova janela. Arquivos abertos pelo Explorador entram como aba na janela que já está aberta.

**Editar arquivos direto no servidor**
1. Em **Arquivo > Servidores**, clique em **[Adicionar]**, preencha nome · protocolo (SSH · SFTP · FTP · FTPS) · host · porta · usuário · autenticação (senha · chave privada · interativo por teclado) · pasta inicial e clique em **[OK]**. Se deixar o nome em branco, o host será usado como nome; se deixar a senha em branco, ela será pedida ao conectar. Se tiver muitos servidores, você pode separá-los em grupos.
2. Escolha esse servidor na caixa de combinação no topo do painel esquerdo; o EditOne conecta na hora e mostra a árvore de pastas.
3. Dê um clique duplo em um arquivo para abri-lo, edite e pressione **Ctrl+S** para salvar direto no servidor. Não é preciso baixar nem enviar nada separadamente.

Se você souber o caminho, use **Arquivo > Abertura rápida remota** (Ctrl+Shift+O) e digite `servidor:caminho` (ex.: `web:/var/www/index.php`) para abrir direto.

**Quando outra pessoa alterou o mesmo arquivo no servidor**
Antes de salvar, o EditOne verifica se o arquivo no servidor mudou depois que você o abriu. Se mudou, você escolhe entre **[Substituir]** e **[Comparar com servidor]**, o que evita sobrescrever sem saber as alterações de outra pessoa. Se o arquivo no servidor mudou enquanto você estava em outra janela, ao voltar aparece **[Recarregar]** na barra de aviso.

**Salvar arquivos do servidor com tranquilidade**
A cada salvamento, o conteúdo anterior do servidor é guardado como backup no seu PC (os últimos 5 de cada arquivo). Se a conexão cair, suas alterações continuam na aba, e o conteúdo não salvo volta mesmo depois de fechar e abrir o EditOne.

**Editar arquivos de uma conta do servidor web**
Digite o nome de uma conta (ex.: `www`) em **Editar como outro usuário (sudo)** na lista de servidores para abrir e salvar com as permissões dessa conta. O dono e as permissões do arquivo são mantidos.

**Trocar arquivos entre o servidor e o PC**
Arraste pastas ou arquivos do servidor do painel esquerdo para o Explorador do Windows para baixá-los, e solte arquivos ou pastas do Explorador em uma pasta do servidor para enviá-los. Se já existir um item com o mesmo nome, você escolhe entre **[Substituir]** e **[Ignorar]**. Clicando com o botão direito em um arquivo do servidor você também pode usar Novo arquivo · Nova pasta · Renomear · Excluir.

**Pedir à IA que edite arquivos**
1. Em **Configurações > Extensões**, clique em **[Usar]** no agente de IA que quiser usar, e ele será instalado.
2. Com um arquivo aberto, clique no ícone do agente no canto superior direito para abrir uma aba de conversa. Na primeira vez, entre com a sua conta desse serviço.
3. Peça algo como "adicione comentários a esta função", e a IA lê e edita o arquivo. Ela sabe qual arquivo está aberto e qual texto você selecionou, então basta dizer "este arquivo" ou "a parte selecionada". Arquivos abertos de um servidor funcionam do mesmo jeito.
4. Abaixo da resposta aparece a lista de arquivos alterados. Clique na linha de um arquivo para ver no editor as linhas adicionadas em verde e as removidas em vermelho (clique de novo na mesma linha para tirar as marcas), e **[Reverter]** desfaz de uma vez tudo o que aquela conversa alterou.

Com **[+]** você pode anexar arquivos ou imagens, e nas conversas recentes, no topo, pode abrir uma conversa anterior e continuá-la. Uma mensagem enviada enquanto o agente está trabalhando é enviada depois que a resposta atual terminar.

**Ver o que a IA está fazendo**
Os comandos que o agente executa e seus resultados, as alterações que ele faz (linhas adicionadas em verde, removidas em vermelho) e as imagens aparecem na conversa junto com as respostas, na ordem em que acontecem. De um conteúdo longo aparecem só algumas linhas; clique em **… mais n linhas** para abrir tudo. Ao reabrir uma conversa anterior, o trabalho feito também aparece. O uso do contexto (%) mostra o quanto a conversa cresceu; passe o mouse por cima para ver a quantidade exata.

**Imprimir**
**Arquivo > Imprimir** (Ctrl+P). Também é possível imprimir só a parte selecionada.

**Modo escuro e idioma**
Por padrão, o EditOne segue as configurações do Windows. Em **Configurações > Geral** você pode escolher o tema (Sistema · Claro · Escuro · Lavanda · Menta · Sépia · Rosa · Meia-noite · Floresta) e o idioma. A opção **Sistema** do idioma segue o formato regional do Windows.

**Usar no macOS**
Nos atalhos, pressione `⌘` no lugar de Ctrl e `⌥` no lugar de Alt: salvar é `⌘S`, e localizar e substituir em uma pasta é `⇧⌘F`. A edição de arquivos em servidores e os agentes de IA funcionam do mesmo jeito.

**Usar no Linux**
Os atalhos são os mesmos do Windows. Abra um único arquivo AppImage e edite arquivos de servidores SSH · SFTP · FTP · FTPS como se fossem locais.

### Atalhos de teclado

| Tecla | Ação | Tecla | Ação |
|---|---|---|---|
| Ctrl+N / Ctrl+O | Novo / Abrir | Ctrl+Shift+O | Abertura rápida remota |
| Ctrl+S / Ctrl+Shift+S | Salvar / Salvar como | Ctrl+W | Fechar |
| Ctrl+Shift+T | Reabrir aba fechada | Ctrl+Tab | Próxima aba |
| Ctrl+F / Ctrl+H | Localizar / Substituir | Ctrl+Shift+F | Localizar/substituir na pasta |
| F3 / Shift+F3 | Localizar próxima / anterior | Ctrl+G | Ir para a linha |
| Ctrl+D | Duplicar seleção | Ctrl+Shift+L | Excluir linha |
| Alt+seta para cima ou para baixo | Mover linha | Alt+C | Modo de seleção em coluna |
| Ctrl+Shift+D | Adicionar próxima ocorrência | Alt+F3 | Selecionar todas as ocorrências |
| Ctrl+/ | Alternar comentário | Alt+Shift+F | Formatar documento |
| Ctrl+Shift+[ / ] | Recolher tudo / Expandir tudo | Ctrl+\\ | Dividir esquerda/direita |
| Ctrl+Alt+V | Histórico da área de transferência | Ctrl+J | Inserir snippet |
| Ctrl+Shift+R / P | Gravar / Executar macro | Ctrl+Shift+V | Visualização do Markdown |
| Ctrl+Shift+E | Painel do Explorador | Ctrl++ / Ctrl+- / Ctrl+0 | Ampliar / Reduzir / Restaurar zoom |

## Configuração

Tudo é alterado em **Configurações** (**Ferramentas > Configurações**) e aplicado na hora. **[Redefinir]** restaura os padrões.

| Categoria | Item | Padrão |
|---|---|---|
| Geral | Tema (Sistema · Claro · Escuro · Lavanda · Menta · Sépia · Rosa · Meia-noite · Floresta) | Sistema |
| Geral | Idioma (Sistema + 22 idiomas) | Sistema |
| Geral | Fonte · Tamanho da fonte | Consolas · 10 |
| Geral | Largura da tabulação · Inserir caracteres de tabulação | 4 · Ligado |
| Geral | Recuo automático | Ligado |
| Geral | Continuar a última sessão ao iniciar | Ligado |
| Geral | Usar menu de contexto | Ativado pelo instalador |
| Extensões | Usar · remover agentes de IA | Nenhum |
| Associações | Extensões abertas no EditOne com clique duplo | Nenhuma |

Números de linha · Mostrar espaços em branco · Quebra automática de linha · Guias de recuo · Realçar palavra igual · Dobramento de código são ativados e desativados no menu **Exibir**. O tamanho da janela, a largura do painel esquerdo e a divisão da tela são restaurados na próxima vez que você abrir o programa. **Sobre** mostra a versão e as licenças de código aberto.

## Requisitos

- Windows 10 ou Windows 11, **64 bits**
- macOS 12 ou posterior (Apple silicon · Intel)
- Linux de **64 bits** (x86_64): Ubuntu 22.04, Debian 12 ou posterior
- Nenhum runtime ou componente adicional é necessário.
- Os agentes de IA são baixados no primeiro uso e precisam de conexão com a internet e de uma conta no serviço.

## Atualizações

O EditOne **não** se atualiza sozinho. Ao iniciar, ele verifica se há uma nova versão e apenas avisa; novas versões são publicadas manualmente após verificação interna e anunciadas na [página do EditOne](https://kilho.net/editone). Veja o [aviso sobre a política de atualizações](https://en.kilho.net/archives/notice/2940).

## Licença

O EditOne é **Freeware**. Use-o em qualquer lugar — em casa, no trabalho, em escolas e em órgãos públicos — sem restrições e de graça, e redistribua-o livremente em sua forma não modificada. As licenças dos componentes de código aberto usados por ele podem ser vistas em **Configurações > Sobre**.

## Links

- Site: <https://kilho.net/editone>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
