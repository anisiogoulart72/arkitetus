# ARKITETUS — Manual

Você desenha a planta com o mouse; os cortes, as fachadas, o 3D, os quantitativos e as pranchas saem do mesmo desenho.

## Primeiros passos

Abrir o programa, conhecer a tela e fazer o primeiro projeto do começo ao fim.

### Abrir o programa

O ARKITETUS se usa de dois jeitos, com a mesma conta e os mesmos arquivos de projeto:

- **No navegador, sem instalar nada:** abra **www.arkitetus.com.br/app** no Edge, no Chrome, no Firefox ou no Safari (veja *No site*).
- **Instalado no computador** (Windows, Mac e Linux): baixe o instalador em **www.arkitetus.com.br**, instale e abra pelo ícone do
  ARKITETUS (na Área de Trabalho, no menu Iniciar ou em Aplicativos). Veja *Instalar no computador*.

Na primeira vez, o programa pede a sua conta (o cadastro é gratuito: veja *A conta*). Depois, o **duplo clique num projeto `.ark`**
também abre o ARKITETUS com ele (veja *O arquivo do projeto (.ark) e o duplo clique*).

> **O desenho guardado sozinho é de cada navegador.** O Chrome não enxerga o que ficou guardado no Edge,
> e vice-versa. Trocou de navegador? Abra o seu **arquivo `.ark`** (Abrir): ele é o mesmo para todos.

### A conta (cadastro gratuito)

No site e na versão instalada, o ARKITETUS pede uma conta. Ela é gratuita e serve só para o acesso: os projetos continuam
no seu computador.

**Criar a conta**
1. Na tela de entrada, clique em **Criar conta**.
2. Digite o **Nome**, o **E-mail** e a **Senha** (pelo menos 8 caracteres), repita a senha e marque **Li e aceito os termos de uso**.
3. Clique em **Criar conta**. Chega um e-mail de confirmação: clique no link dele.
4. Volte ao programa, digite a senha e clique em **Entrar**.

**Entrar e a licença sem internet**
- Depois de entrar, o programa guarda uma **licença**: por até 7 dias ele abre direto, mesmo sem internet (a data está
  em **Ajuda ▸ Minha conta…**). Com internet, a licença se renova sozinha.
- Passou o prazo sem internet? A tela de entrada volta: ligue a internet e entre de novo.

**Uma conta, um lugar de cada vez**
- A conta só pode estar em uso **num lugar de cada vez**: um computador com o programa instalado ou um navegador.
- Entrando em outro lugar com a conta aberta, o programa avisa **"A sua conta está aberta em outro lugar"** e mostra onde.
  Clique em **Usar aqui (encerra no outro lugar)** para continuar.
- O lugar encerrado recebe o aviso **"A sua conta foi aberta em outro lugar"** em poucos minutos. Antes de entrar de novo,
  clique em **Salvar o projeto antes de sair**: o desenho continua aberto até ser salvo.
- Saindo por **Ajuda ▸ Minha conta… ▸ Sair da conta**, a conta fica livre na hora para o outro lugar.
- A licença guardada num computador não vale se for copiada para outro.

**Esqueci a senha:** digite o e-mail na tela de entrada e clique em **Esqueci a senha**. Chega um e-mail com o link para criar
uma senha nova.

**Minha conta:** em **Ajuda ▸ Minha conta…** ficam o nome, o e-mail e até quando a licença vale. **Sair da conta** apaga o que
ficou guardado neste computador (use num computador emprestado).

### No site (www.arkitetus.com.br)

**O aviso "Atualize o seu navegador":** aparece quando a versão do navegador é antiga demais para o ARKITETUS. Atualize o Edge, o Chrome, o Firefox ou o Safari e abra a página de novo, ou clique em **Instalar o ARKITETUS**: o programa instalado não depende do navegador. **Continuar assim mesmo** fecha o aviso, mas algumas partes podem não funcionar.

O ARKITETUS também abre direto no navegador, pelo site, sem instalar nada. É o mesmo programa, com estas diferenças,
porque no site não há o programa rodando no seu computador por trás da página:

1. **Pasta de texturas e pasta TEMPLATES:** não existem. Para uma imagem, use **Do computador…** (Opções ▸ Acabamentos e
   Tramas de imagem…); para um template, **Novo ▸ Escolher um arquivo de template…** (o **Salvar como ▸ Template** baixa o arquivo).
2. **Conjunto Publicador:** os arquivos vão sempre para a **pasta de downloads** do navegador (o Percurso vale na versão instalada).
3. **Cópia de segurança na pasta temporária:** não existe; continua a cópia guardada no navegador, que oferece recuperar o projeto.
4. **Render com IA:** funciona, com a sua conta do fal.ai. A chave fica guardada só no seu navegador (ver *Render com IA: a sua conta no fal.ai*).

O DWG, o DXF, o PDF, o IFC e todo o resto funcionam igual.

### Instalar no computador (Windows, Mac e Linux)

O ARKITETUS também se instala, numa janela própria, sem o navegador. É o mesmo programa do site, com a conta, e com o que o
site não tem: as pastas de texturas e de templates (em **Documentos\ARKITETUS**), o Percurso do Conjunto Publicador, a cópia
de segurança na pasta temporária e o Render com IA com a sua chave.

**Windows (10 e 11, 64 bits)**
1. Baixe o `ARKITETUS-Setup-….exe` em www.arkitetus.com.br (ou nos Releases do GitHub).
2. Dê dois cliques nele. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em **Mais informações ▸ Executar assim
   mesmo** (o instalador ainda não tem assinatura digital).
3. Aceite os termos, escolha a pasta (ou deixe a sugerida) e clique em **Instalar**. O atalho fica na Área de Trabalho e no menu Iniciar.

**Mac (macOS 11 ou mais novo, Apple M1 a M4 ou Intel)**
1. Baixe o `ARKITETUS-…-mac.dmg` e dê dois cliques nele.
2. Arraste o ícone do ARKITETUS para a pasta **Aplicativos**.
3. Abra o ARKITETUS. Na 1ª vez o Mac avisa que não pode verificar o desenvolvedor: clique em **OK**, abra **Ajustes do Sistema ▸
   Privacidade e Segurança** e clique em **Abrir Mesmo Assim** (o ARKITETUS ainda não tem a assinatura paga da Apple).
4. Se o Mac disser que o arquivo "está danificado", no Terminal: `xattr -cr /Applications/ARKITETUS.app`, e abra de novo.

**Linux (64 bits)**
- **.deb** (Ubuntu, Mint, Debian; o mais fácil): baixe o `arkitetus_…_amd64.deb`, dê dois cliques nele e clique em **Instalar**
  (ou, no Terminal, `sudo apt install ./arkitetus_*_amd64.deb`). 
  1. O Ubuntu mostra um quadro amarelo, **"Potencialmente inseguro: esse pacote é fornecido por terceiros"**. É o aviso normal dele
     para todo programa que não vem da loja: baixado de www.arkitetus.com.br, pode continuar.
  2. Para abrir: na barra de ícones da esquerda, clique no último, lá embaixo (**Mostrar aplicativos**), digite **arkitetus** e clique
     no ícone azul com o A.
  3. **Não procure na Central de Aplicativos**: ela é a loja e não mostra o que foi instalado por fora. Pelo Terminal, o comando
     `arkitetus` também abre o programa.
- **AppImage** (qualquer distribuição, sem instalar): baixe o `ARKITETUS-….AppImage`, clique com o botão direito ▸ Propriedades,
  ligue **Permitir executar como programa** e dê dois cliques (no Terminal: `chmod +x ARKITETUS-*.AppImage`). Se não abrir no
  Ubuntu 22.04 ou mais novo, falta o FUSE: `sudo apt install libfuse2t64` (24.04) ou `sudo apt install libfuse2` (22.04, Mint 21).
- **Qual arquivo usar:** o `.deb` no Ubuntu, no Debian e no Linux Mint; o **AppImage** no Fedora, no openSUSE, no Arch e nas
  outras distribuições (elas não instalam o `.deb`).
- **Se o ícone aparecer na barra e a janela não abrir:** o ARKITETUS usa o modo de tela X11. Nos sistemas com o Wayland (o Ubuntu,
  o Debian e o Fedora mais novos), quem roda o X11 é o **XWayland**, que já vem instalado nesses sistemas. Numa instalação enxuta,
  montada à mão, ele pode faltar: instale o pacote `xwayland` (`sudo apt install xwayland` no Ubuntu e no Debian,
  `sudo dnf install xorg-x11-server-Xwayland` no Fedora), saia da conta do computador e entre de novo.

O passo a passo com imagens de cada sistema fica em **www.arkitetus.com.br/instalar.html**.

Na primeira vez, entre com a sua conta (veja *A conta*). Fechar a janela com mudanças não salvas pergunta antes.

### O arquivo do projeto (.ark) e o duplo clique

O projeto do ARKITETUS é um arquivo **`.ark`** (a cópia de segurança, ao lado dele, é o `.arkbak`; o template, o `.arkt`).
Os projetos antigos, em `.json`, continuam abrindo: o Salvar como já sugere o nome com `.ark`.

**Com o programa instalado (Windows, Mac e Linux .deb):** **dê dois cliques no arquivo `.ark`**. O ARKITETUS abre com o projeto,
e o **Salvar** grava no mesmo arquivo, com a cópia `.arkbak` na mesma pasta. Com o programa já aberto, o projeto vai para a mesma
janela; se o projeto aberto tem mudanças não salvas, o programa pergunta antes. Se o duplo clique ainda abrir outro programa (um
`.ark` de antes da instalação), clique com o botão direito no arquivo ▸ **Abrir com** ▸ **ARKITETUS** e marque **Sempre usar**.

**Só no navegador (Edge ou Chrome):** um site não pode ser chamado pelo duplo clique num arquivo do computador. Para isso, instale o
ARKITETUS pelo navegador como aplicativo (não é o instalador):
1. Abra www.arkitetus.com.br/app no **Edge** ou no **Chrome**.
2. Clique no ícone **Instalar** na barra de endereço (o monitor com a seta) e em **Instalar**. O ARKITETUS ganha um ícone e uma
   janela própria, com a mesma conta.
3. A partir daí, o **duplo clique no `.ark`** abre o projeto nele (na 1ª vez, o Windows pode perguntar com qual programa abrir:
   escolha o ARKITETUS). Se a conta já estiver entrada, o projeto abre direto; senão, a tela de entrada aparece antes.

No Firefox e no Safari não há o aplicativo: use **Arquivo ▸ Abrir** ou **arraste o `.ark` para a janela** (vale em todos os navegadores).

### No Mac

No Mac, use o ARKITETUS **instalado** (o `.dmg`, veja *Instalar no computador*) ou **no navegador** (www.arkitetus.com.br/app, no
Safari, no Chrome, no Edge ou no Firefox).

**As teclas no Mac.** Todo atalho com **Ctrl** funciona também com **Cmd (⌘)**: Cmd+Z desfaz,
Cmd+Shift+Z ou Cmd+Y refaz, Cmd+C e Cmd+V copiam entre vistas, Cmd+A seleciona tudo do tipo, Cmd+S
salva. Para **travar o grip** na direção da parede ou **copiar uma linha-guia** arrastando, use **Cmd**.
A tecla **delete** do teclado do Mac apaga a seleção.

**O botão direito no Mac.** O **Ctrl+clique** faz o papel do botão direito, como em qualquer programa do
Mac: termina a parede, termina a cota por pontos, volta um passo. (Ele não põe um ponto a mais antes —
o navegador do Mac manda os dois eventos juntos, e o programa descarta o clique esquerdo.) Com um grip
quente, o Ctrl+clique continua soltando o grip travado.

**Zoom no trackpad.** Deslizar dois dedos para cima e para baixo aproxima e afasta, na mesma medida da
roda do mouse; a **pinça** também aproxima. Arrastar a tela é com o botão do meio ou com a **barra de
espaço** apertada.

**Salvar no Safari e no Firefox.** Esses dois navegadores não deixam uma página gravar em cima de um
arquivo do disco. Neles, **Salvar baixa uma cópia** do projeto na pasta de Downloads (a cada vez, uma
nova: `projeto.ark`, `projeto (1).ark`...) e o programa avisa isso na tela. Para gravar sempre
no mesmo arquivo, use o **Chrome** ou o **Edge** — também existem no Mac.

### Versão nova do programa

Quando o ARKITETUS é atualizado enquanto a sua aba está aberta, ela **se recarrega sozinha** e passa a
usar a versão nova — não precisa limpar cache do navegador nem fechar nada. Se houver desenho **não
salvo**, ele não recarrega por cima: aparece o aviso *"Saiu uma versão nova — salve o projeto e recarregue
(Ctrl+R)"*, e você escolhe a hora.

Só o ARKITETUS é afetado: o cache dos outros sites que você usa fica intacto.

### Seu primeiro projeto em 10 minutos

Um roteiro do começo ao fim — da primeira parede ao PDF da prancha. Cada passo diz a **tecla** e o que
fazer; os detalhes de cada comando estão nos capítulos seguintes.

> [!DICA]
> Em qualquer comando, a **faixa no alto do desenho** diz o próximo passo, e **Esc** sai do comando.
> Errou? [[Ctrl+Z]] desfaz.

1. **Comece um projeto.** Clique em **Novo** na barra do topo. A unidade de trabalho (cm, m ou mm) fica ao
   lado dos botões de desfazer.
2. **Desenhe as paredes** — tecla [[P]]. Clique o primeiro canto, leve o mouse na direção da parede e
   **digite a medida** (por exemplo `400`) e [[Enter]]. Continue de canto em canto; clicar no primeiro
   ponto fecha o contorno. Com o **Ortogonal** ligado ([[F8]]) as paredes saem retas.
3. **Ponha as portas e janelas** — tecla [[E]]. Escolha o tipo no painel da direita e clique sobre a parede.
   A medida azul até o canto pode ser digitada ([[Tab]] sobre ela).
4. **Feche com a laje** — tecla [[J]]. Leve o mouse para dentro da casa e aperte [[espaço]]: a laje pega o
   contorno das paredes.
5. **Dê nome aos cômodos** — tecla [[Z]]. Clique dentro de cada cômodo: aparece a zona com o nome e a área.
   Selecione a zona e digite o nome no painel ("Sala", "Cozinha").
6. **Cote** — tecla [[D]]. Clique numa parede e depois onde fica a linha da cota.
7. **Corte a casa** — tecla [[C]]. Dois cliques atravessando a planta e um terceiro para o lado em que o
   corte olha. O corte aparece como uma aba no alto, ao lado das fachadas.
8. **Veja em 3D** — aba **3D**. Arraste para orbitar, a roda aproxima.
9. **Monte a prancha** — aba **+ Prancha**. Escolha o formato, insira as vistas (planta, corte, fachadas)
   e o carimbo; depois **PDF** no painel da prancha.
10. **Salve** — [[Ctrl+S]]. O projeto é um arquivo `.ark` que você guarda onde quiser.

> [!EXEMPLO]
> Uma sala de 4 × 5 m: [[P]], clique no canto, mouse para a direita, `400` [[Enter]], mouse para cima,
> `500` [[Enter]], mouse para a esquerda, `400` [[Enter]] e clique no primeiro ponto. Depois [[Z]] e um
> clique dentro: **20,00 m²** menos as paredes.

### O projeto de exemplo

Uma casa completa para conhecer o programa: plantas, cortes, fachadas, detalhe, 3D, perspectivas, quantitativos e seis pranchas prontas.

1. **Arquivo ▸ Abrir projeto de exemplo**. No primeiro uso, o convite na tela faz o mesmo.
2. No **Navegador**, à direita, dê dois cliques nos pavimentos, nos cortes e nas pranchas do *Livro de Leiautes*.
3. Clique em **3D** para ver a casa pronta e em **Documentação ▸ Quantitativos…** para ver as quantidades.

Ele abre como uma cópia: mude o que quiser. O **Salvar** pergunta onde guardar, e o exemplo continua o mesmo. Os nomes, o CPF e o CREA
das pranchas são inventados. O arquivo (`PROJETO_EXEMPLO.ark`) também se baixa em www.arkitetus.com.br, para abrir com **Arquivo ▸ Abrir…** ou com o duplo clique.

### A tela

![A tela do ARKITETUS: as ferramentas à esquerda, as vistas no alto, o desenho no meio e o painel de propriedades à direita.](manual/tela.jpg?v=6da8abb4)

![A planta no estilo Apresentação: os pisos pelo ambiente, as sombras e os móveis coloridos.](manual/planta-apresentacao.jpg?v=736e72d8)

- **No alto, os menus** — como no Archicad: **Arquivo**, **Edição**, **Visualização**, **Modelagem**,
  **Documentação**, **Opções**, **Janelas** e **Ajuda** (veja *Os menus*, logo abaixo). Logo embaixo, a **barra do
  topo** (os ícones de Novo, Abrir, Salvar e Salvar como, o desfazer, a unidade, o pavimento, as layers, o ortogonal,
  o polar, as guias e os menus Osnap, ▦ e ◐) e a **barra de edição**: Mover, Copiar, Rotacionar, Espelhar, Fillet,
  Trim, Extend, Dividir, Offset e Stretch, cada uma com o ícone e a tecla.
- **À esquerda, a caixa de ferramentas**, em quatro grupos: **Modelagem** (parede, esquadria, laje,
  telhado, pilar, viga, escada, rampa, guarda-corpo, zona), **Ponto de Vista** (corte, elevação, detalhe, perspectiva),
  **Desenho 2D** (linha, polilinha, retângulo, círculo, elipse, arco, trama, imagem, bloco) e **Documentação** (cota,
  nível, texto, rótulo, medir). **Clique no título** de um grupo
  para fechá-lo ou abri-lo (a setinha ▾ gira); o programa lembra. A **setinha ‹** no alto da caixa a **recolhe**: ficam
  só os **ícones** (passe o mouse para ver o nome e a tecla) e o desenho ganha espaço; a **›** abre de novo.
- **Logo abaixo da barra de edição, a Infobox** — como no Archicad: os ajustes principais do que está selecionado (ou
  da ferramenta ativa) numa linha só, e o botão **⚙ Definições…**. Veja *A Infobox e as Definições*.
- **À direita, em cima, o Navegador** — como no Archicad: o **Mapa de Projeto** (pavimentos, cortes, fachadas,
  detalhes, folhas de trabalho, 3D, SKETCH, listas) e o **Livro de Leiautes** (as pranchas). Veja *O Navegador*, logo
  abaixo.
- **À direita, o painel**, que muda conforme o que você faz:
  - **Selecionado** — aparece quando há algo selecionado: as propriedades daquilo (espessura e trama
    da parede, tipo da esquadria, estilo da cota, padrão da trama...). Mudou, vale na hora. Com algo
    selecionado e nenhum comando ativo, o painel mostra **só** o selecionado: as opções da ferramenta
    saem da frente e voltam quando a seleção é limpa.
  - **Ferramenta** — os ajustes da ferramenta ativa, que valem para o **próximo** objeto: espessura e
    trama das paredes novas, esquadria a inserir, traço das linhas, estilo das cotas, trama a aplicar.
  - **Projeto** (clique para abrir) — o Manual, as Informações do Projeto, os Acabamentos e os
    Quantitativos. (A **altura do pavimento** fica na janela **Pavimentos**, e a **escala** na **barra de
    baixo**.) Ele só aparece com **nada selecionado**: selecionou um elemento,
    o painel fica só com ele.
- **No topo**: arquivo, desfazer, unidade, o **pavimento** em que se desenha e o botão **Pavimentos**,
  **Layers** e a combinação de layers, ortogonal, polar, guias, o menu **Osnap**, o menu **▦ (Grade)** e
  o menu **◐ (Idioma e tema)**.
- **Não há botão Selecionar**, como no AutoCAD e no Archicad: sem nenhum comando ativo (aperte **Esc**),
  clicar num elemento já o seleciona.

Os dois menus da tela guardam escolhas **do seu computador** (valem para qualquer projeto).

**O menu ◐ (Idioma e tema):**
- **Idioma · Language**: *Português*, *English* ou *Español*. A interface inteira troca na hora, sem
  recarregar — botões, painéis, avisos, a barra de instruções e os nomes das vistas. O que **você** escreveu (nomes de pavimentos, zonas, textos, acabamentos) fica como está. Na
  primeira vez, o programa abre na língua do navegador. O manual também existe nas três línguas:
  `README.md` (português), `README.en.md` (inglês) e `README.es.md` (espanhol) — e o botão **Manual**, no
  painel Projeto, abre o da língua escolhida.
- **Tema** — vale para os **botões, painéis, rodapé e menus**: *Igual ao do sistema* (o padrão: segue o
  Windows ou o Mac), *Claro* ou *Escuro*. A área de desenho não muda com o tema.
- **Fundo da área de desenho** — a cor da **planta, dos cortes e das vistas**, separada do tema: os
  quadradinhos (branco, cinza claro, grafite, azul-escuro como o do AutoCAD, preto) ou **qualquer cor** no
  último, o seletor de cor. O traço, a grade e a cruz do cursor se ajustam sozinhos: claros sobre o fundo
  escuro, escuros sobre o claro. No fundo escuro, **toda cor escura dos elementos** (o preto, os cinzas escuros, as
  tramas, as linhas dos cortes e das fachadas, as cores bem fechadas) sai **clara**, com o mesmo tom, como a cor 7 do
  AutoCAD; as cores claras e as fortes (o vermelho das cotas), as imagens e as texturas ficam como são. A prancha
  continua papel branco, e o PDF, o SVG e o DXF não mudam.

**O menu ▦ (Grade):**
- **Linhas de grade (1 m)**: liga e desliga a grade quadriculada do fundo.
- **Marca da origem (0,0)**: as duas setas curtas no 0,0 do projeto, **X** em vermelho e **Y** em verde, para
  se orientar. Aparece na tela da planta e da **folha de trabalho** (no mesmo ponto: a folha usa as coordenadas da planta); não vai para a prancha, o SVG nem o PDF.
- **Câmeras na planta** (menu **Visualização**, desde 04/12/2026): liga e desliga o desenho das perspectivas salvas na planta (o leque roxo,
  a linha até o alvo e o nome), que poluem o desenho. Clique uma vez para esconder (some o ✓) e outra para mostrar. As câmeras continuam
  no projeto, no Navegador e no 3D; a que está sendo desenhada com a ferramenta Perspectiva sempre aparece. Fica guardado neste computador,
  como a grade, e nunca vai para a prancha, o SVG nem o PDF.

Nos campos do painel, **Enter** ou **Tab** confirma o valor.

### Os menus (como no Archicad)

A faixa do alto tem os menus do Archicad. Eles não trazem comando novo: cada item chama o **mesmo comando** do botão
ou da tecla — e a tecla aparece ao lado do nome, para você ir decorando.

**Passo a passo:**
1. Clique em **Modelagem**: a lista abre embaixo, com as ferramentas e as teclas (Parede **P**, Esquadria **E**...).
2. Com a lista aberta, **passe o mouse** sobre **Documentação**, **Visualização**...: a lista troca, sem clicar de novo.
3. Um item com **▸** abre um **submenu** ao lado (por exemplo *Documentação ▸ Desenho 2D ▸ Círculo*).
4. Clique no item: o comando começa e o menu fecha. **Esc** ou um clique fora fecham sem fazer nada.
5. O **✓** à esquerda mostra o que está ligado (a ferramenta ativa, o ortogonal, a grade, a vista aberta, a unidade).

| Menu | O que tem |
|---|---|
| **Arquivo** | Novo, Abrir, Salvar (Ctrl+S), Salvar como (Ctrl+Shift+S); **Importar…** (DXF, DWG, PDF, SketchUp, OBJ, STL, GLB: o arquivo pergunta o destino); **Bibliotecas e Objetos ▸** Gestor da Biblioteca, Mostrar no Gestor da Biblioteca, Salvar Seleção como ▸ Objeto, Porta, Janela, Importar Blocos a partir de DXF/DWG; **Exportar ▸** a vista em SVG e o modelo 3D em OBJ, STL ou GLB; Informações do Projeto, Unidades, Cópia de segurança ▸, **Sair** |
| **Edição** | Desfazer, Refazer, Copiar e Colar (Ctrl+C / Ctrl+V), Selecionar todos do tipo (Ctrl+A), Pesquisar & Selecionar (Ctrl+F) e as ferramentas de edição: Mover, Copiar, Rotacionar, Espelhar, Fillet, Trim, Extend, Dividir, Offset, Stretch |
| **Visualização** | **Enquadrar** (põe o desenho inteiro na tela — na planta, no corte, na prancha, no 3D e no SKETCH; no 3D e no SKETCH também a tecla **F**); **Zoom ▸** Ampliar, Reduzir, Zoom por Janela, Ajustar na Janela, Zoom Anterior, Zoom Seguinte; Planta baixa, 3D, SKETCH; Linhas de grade, Marca da origem, Câmeras na planta; Ortogonal (F8), Polar (F10), Ângulo do polar ▸, Guias, Osnap ▸; Rastreamento e Referência, Sobreposição Gráfica |
| **Modelagem** | Parede, Esquadria, Laje, Telhado, Pilar, Viga, Escada, Rampa, Guarda-corpo, Zona; Editor de Portas e Janelas; Conectar ▸ Cortar Elementos pela Cobertura; Pavimentos; o SKETCH |
| **Documentação** | Corte, Detalhe, Perspectiva; Cota, Cota de nível, Texto, Rótulo, Trama, Imagem, Medir; **Visualização do Modelo ▸** (Opções de Visualização do Modelo…, as combinações); **Desenho 2D ▸** (Linha, Polilinha, Retângulo, Círculo, Elipse, Arco, Bloco); Quantitativos; Nova prancha, Nova folha de trabalho |
| **Opções** | Layers, Combinação de layers ▸, Sobreposição Gráfica, **Acabamentos e Tramas de imagem…**, Compostos…; Unidades do projeto, Unidade de trabalho ▸; Idioma ▸, Tema ▸ |
| **Janelas** | mostrar ou esconder: o **Navegador**, a caixa de ferramentas recolhida, a **barra de edição** e o **painel da direita** (o desenho ganha a largura; o programa lembra) |
| **Ajuda** | o Manual e o Sobre |

O botão **Ajustar** fica na barra de baixo, com os outros controles de zoom (veja *Zoom: ver o desenho inteiro ou só um pedaço*).

### O Navegador (Mapa de Projeto e Livro de Leiautes)

No alto da coluna da direita, em cima do painel, fica o **Navegador**, como a paleta do Archicad. Ele mostra o projeto
inteiro em árvore, e de lá se abre qualquer vista. Os botões no título trocam o que ele mostra (o Mapa de Vistas e o Conjunto Publicador estão logo abaixo):

- **Mapa de Projeto** (o ícone da casa): **Pavimentos** (de cima para baixo, numerados como no Archicad — *0* é o
  térreo, *1* o de cima, *-1* o subsolo), **Cortes**, **Elevações**, **Folhas de trabalho**, **Detalhes**, **3D** (a
  vista 3D genérica e as **perspectivas** salvas), o **SKETCH** e as **Listas** (os Quantitativos).
- **Livro de Leiautes** (o ícone do livro): cada **prancha** e, dentro dela, as **vistas** postas nela.

**Passo a passo:**
1. **Clique** num item para selecioná-lo (fica azul).
2. **Duplo clique** (ou **Enter**) **abre**: o pavimento abre a planta dele; o corte, a
   fachada, o detalhe e a folha abrem a vista; a perspectiva leva o 3D para a câmera dela; a prancha abre a folha; a
   vista de uma prancha abre a prancha já com aquela vista **selecionada**.
3. A **setinha ▾** ao lado de uma pasta a fecha e abre (as **setas ← →** do teclado também). O programa lembra quais
   pastas você fechou.
4. As **setas ↑ ↓** do teclado andam pela lista.
5. O item **aberto** aparece em **negrito azul** — você sabe sempre onde está.
6. **Criar:** o **＋** ao lado de **Folhas de trabalho** (no Mapa de Projeto) cria uma folha de trabalho; o **＋** ao
   lado do nome do projeto, no Livro de Leiautes, cria uma prancha (o **＋ Prancha** embaixo do Livro faz o mesmo).
   Prancha só se cria no Livro de Leiautes. Não há botão Abrir: tudo se abre com o **duplo clique** no nome.
7. **Botão direito** (como no Archicad): todo item tem o menu dele.
   - Em **Pavimentos**: **Definições de Pisos…** (a janela dos pavimentos; veja *Pavimentos*).
   - Num **pavimento**: **Renomear** muda o nome ali mesmo, na árvore (digite e **Enter**; **Esc** desiste), sem abrir as
     Definições de Pisos, que continuam com o nome também.
   - Num **pavimento**, **corte**, **elevação**, **folha de trabalho**, **detalhe** ou no **3D**: **Abrir**, **Salvar Vista
     Atual…** (veja *O Mapa de Vistas*), **Pôr na prancha aberta**; no pavimento, **Definições de Pisos…**; no corte e na
     elevação, **Definições do Corte…** / **da Elevação…** (o marcador selecionado na planta e a janela Definições).
   - No **nome do projeto**: **Informações do Projeto…** e **Definições de Pisos…**.
   - No Livro de Leiautes: **Abrir**, **Definições de Leiaute…**, **Renomear**, **Apagar**; no Conjunto Publicador, as
     **Propriedades a Publicar**.
8. **Pesquisar:** o campo **Pesquisar Mapa de Projeto** (em cada aba, o nome dela) mostra só os itens que têm o texto
   digitado, em qualquer parte do nome, sem diferença de acento ou maiúscula, com as pastas de cima abertas. **Esc** limpa.
9. **Documento novo** (ao abrir o programa ou em **Novo ▸ Projeto em branco**): o Navegador abre no **Mapa de Projeto**, com a
   pasta Pavimentos aberta e o **0. Pav. Térreo** ativo (em negrito azul: é o pavimento aberto na planta).
10. **Propriedades** (embaixo da árvore): o ponto de vista selecionado mostra a **ID** e o **nome**, com **Salvar Vista
   Atual…** e as **Definições**; a pasta Pavimentos, o número de pisos e **Definições de Pisos…**.

**Tamanho:** arraste a **borda de baixo** do Navegador para deixá-lo mais alto ou mais baixo, e a **borda da
esquerda** para deixá-lo mais largo ou mais estreito (o painel embaixo acompanha); a **setinha ▾** do título
o **recolhe** (fica só a faixa do título, e o painel ganha a altura). Para tirá-lo da tela, **Janelas ▸ Navegador**.
O programa lembra tudo isso.

As **abas** em cima do desenho mostram só a **Planta baixa**, o **3D**, o **SKETCH** e a **vista aberta** (o corte, a
fachada, a prancha, a folha...): o resto se abre pelo Navegador, com duplo clique.

### O Mapa de Vistas e o Conjunto Publicador (como no Archicad)

![O Mapa de Vistas do projeto de exemplo: plantas, cortes, fachada, detalhe e as perspectivas, cada um com a escala e as layers dele.](manual/mapa-de-vistas.jpg?v=527ceaec)

Além do **Mapa de Projeto** e do **Livro de Leiautes**, o Navegador tem mais dois botões no título.

**Mapa de Vistas** (o ícone do olho) — as **vistas salvas**, como no Archicad. A **vista** é um ponto de vista do Mapa
de Projeto (a planta de um pavimento, um corte, uma fachada, um detalhe, uma folha de trabalho ou a **câmera** do 3D)
guardado com as **Definições de Vista**: a **ID** e o **nome**, a **combinação de layers**, a **escala**, a
**sobreposição gráfica** e o **zoom**. É o jeito de ter, por exemplo, *0. PLANTA BAIXA* na 1:100 para a prefeitura e
*75 PLANTA BAIXA* na 1:75 com outras layers, cada uma pronta para ir à prancha. No Navegador, as vistas aparecem com o
**ícone azul**; os pontos de vista do Mapa de Projeto, com o ícone preto.

**A ordem das vistas** (08/12/2026): arraste uma vista salva com o mouse para cima ou para baixo de outra. Uma linha azul mostra onde
ela entra (na metade de cima da linha, antes; na de baixo, depois); soltando em cima de uma vista de outra pasta, ela entra nessa
pasta, naquele lugar. Soltando no nome de uma pasta, entra na pasta, como antes. O **Ctrl+Z** volta.

A vista posta na prancha a partir de uma vista salva tem a **Escala Original**, como no Archicad: mudou a escala, a combinação de layers ou a sobreposição nas **Definições de Vista**, muda também o desenho nas pranchas. Se a vista que você editou é a que está aberta, o **OK** já vale na janela (a combinação "SEM MOBILIÁRIO" escolhida tira o mobiliário do corte na hora), sem mexer no zoom. Se você escolheu outra escala para ele na prancha (o painel da folha, em **Vistas nesta folha**), essa escala fica. Mudou o projeto, a prancha se atualiza **na hora**: o corte e a fachada mudados aparecem com o desenho de antes enquanto o novo é calculado por trás, e o novo entra sozinho logo depois (em geral, em menos de 1 a 2 segundos), sem travar a prancha. Só a vista que nunca foi desenhada antes (recém-posta na prancha, ou logo ao abrir o projeto) aparece por um instante com "Calculando…". O PDF, o DXF, o SVG e a impressão sempre esperam o desenho completo e atualizado.

**O nome da vista na prancha acompanha a vista salva** (o *Nome do Desenho: Por Vista* do Archicad): renomeou a vista no
**Mapa de Vistas** (por exemplo, de "FUNDAÇÃO" para "PLANTA FUNDAÇÃO"), o nome muda também em *Vistas nesta folha*, no
Livro de Leiautes e no título da vista em todas as pranchas. Se você **escrever outro nome** para ela na lista da
prancha, esse nome fica (o *Personalizado* do Archicad); **apagando** o que você escreveu, ela volta a acompanhar a
vista salva. Os projetos de antes, em que o nome ficou copiado na prancha, passam a mostrar o nome da vista salva.

**Passo a passo — salvar uma vista (como no Archicad):**
1. No **Mapa de Projeto**, clique com o **botão direito** no ponto de vista (ex.: *0. Pav. Térreo*) e escolha **Salvar
   Vista Atual…**. Não é preciso abrir o pavimento antes. (Com a vista aberta, o **＋ Salvar vista** do Mapa de Vistas, o
   botão **Salvar Vista Atual…** da Propriedades e **Documentação ▸ Salvar Vista Atual…** fazem o mesmo.)
2. Abre a janela **Salvar Vista** (as Definições de Vista), com as definições da tela:
   - **Identificação**: **ID** e **Nome** — **Por Mapa de Projeto** (acompanham o ponto de vista: *0.* e *Pav. Térreo*),
     **Pessoal** (digite) ou, na ID, **Nenhum**. A **Fonte** mostra de onde a vista sai.
   - **Geral**: **Combinação de Layers** (as layers que a vista mostra), **Escala**, **Sobreposição Gráfica** e **Opções Visualiz. Modelo** (a combinação das Opções de Visualização do Modelo da vista).
   - **Documentos 2D/3D**: **A ampliar** — **Área ampliada** (o zoom da tela, se o ponto de vista está aberto) ou
     **Centralizar na tela** — e **Ignorar zoom quando abrir esta vista**. Na planta, o botão **Definições de Plano de
     Corte em Planta…** (veja *Plano de Corte em Planta*, abaixo): a vista guarda o plano de corte dela.
   - **Apenas 3D** (na vista do 3D): a câmera e os Cortes 3D guardados.
   - **Obter Definições da Janela Atual** pega de novo as da tela (com o ponto de vista aberto).
3. **Criar**: a vista entra no **Mapa de Vistas** (o ícone do olho), com o ícone azul.

**Passo a passo — usar e mudar a vista:**
1. **Duplo clique** abre a vista **com as definições dela**: o pavimento (ou o corte, a câmera do 3D), as layers, a
   escala, a sobreposição e o zoom.
2. **Clique** na vista: embaixo, a **Propriedades** mostra a **ID**, o **nome** (os dois se digitam ali mesmo; digitando,
   passam a ser pessoais), as **layers**, a **escala** e a **sobreposição**, e o botão **Definições…**.
3. **Definições…** (ou o **⚙** do rodapé, ou o botão direito ▸ **Definições de Vista…**) abre a mesma janela; **OK**
   guarda, **Cancelar** desiste. **Ctrl+Z** desfaz.
4. **Pastas**: **＋ Pasta** (ou o botão direito ▸ **Nova Pasta**) cria uma pasta; **arraste** as vistas para dentro dela
   (e para fora, no nome do projeto). Apagar a pasta não apaga as vistas: elas voltam para a raiz.
5. **Pôr na prancha** (como no Archicad): abra a prancha (Livro de Leiautes, duplo clique), volte ao Mapa de Vistas e
   **arraste a vista para a folha**: ela entra **onde o mouse soltou**, com o nome, a escala, as layers e a sobreposição
   da vista. O botão **Pôr na prancha** (e o botão direito ▸ **Pôr na prancha aberta**) põe num lugar livre da folha. Dá
   para arrastar também um ponto de vista do **Mapa de Projeto** direto para a folha (com a escala e as layers da tela).
6. **Renomear** (**F2**) e **Apagar** (**✕** ou **Del**), pelo rodapé ou pelo botão direito.

**Plano de Corte em Planta** (01/12/2026, como no Archicad) — a planta é o prédio **cortado por um plano horizontal**: o
que ele atravessa sai cortado. A altura dele, medida do piso de cada pavimento, é de **1,20 m** de fábrica e vale em
todos os pavimentos. Ela decide: a **parede de um pavimento de baixo** que sobe além do plano de corte do pavimento de cima
(a ligada a Original + 2, a de altura própria alta) aparece cortada na planta de cima; a **porta e a janela** mostram a parte
que o plano atravessa (a folha, a bandeira); o **modelo IFC** de fora, na planta, vai do piso até o plano de corte.

**A parede diante do plano de corte** (01/12/2026, como no Archicad): só a parede que o plano **atravessa** sai **cortada**,
com a trama de corte (Trama — planta e corte) e a linha grossa. A que fica **toda abaixo** dele (a mureta de 1,00 m com o
corte a 1,20 m) sai **em vista**: só o contorno, em **linha fina**, sem a trama de corte; a composta, sem as camadas. A que
fica **toda acima** (a base levantada além do corte) sai **tracejada**. No encontro, a cortada fica com o canto e a que
está em vista encosta nela. Baixe o plano de corte (ex.: 0,80 m) e a mureta passa a sair cortada.

**Passo a passo — a trama da parede sem corte:**
1. Selecione a parede e abra **Definições…**.
2. Na seção **Trama — planta, sem corte**, escolha **Trama própria** (de fábrica: **Nenhuma (só o contorno)**).
3. Escolha o padrão e a cor, como na trama de corte, e clique em **OK**. Ela só aparece quando a parede está abaixo do
   plano de corte; cortada, vale a Trama — planta e corte.

**Passo a passo — mudar o plano de corte:**
1. **Documentação ▸ Plano de Corte em Planta…** abre a janela **Definições de Plano de Corte em Planta**. O desenho da
   esquerda mostra o plano (em azul) e os limites.
2. **Altura de Plano de Corte relativa ao Piso Atual**: digite na unidade do projeto (ex.: *150* cm).
3. **Zona Relativa da Planta**: **Mostrar até** — **Piso atual** ou **Piso(s) acima** (com o número de pisos) — e **Mostrar
   abaixo de** — **Piso atual** ou **Piso(s) abaixo** —, cada um com o **Afastamento**. De fábrica: até 1 piso acima,
   abaixo do piso atual. Se a altura do corte cair fora da zona (um pavimento baixo, como a Fundação), o plano vai ao
   limite dela, como no Archicad; a última linha da janela mostra a cota do corte no pavimento ativo.
4. **Limite de Visualização Absoluto**: **Mostrar abaixo de** — **Cota Zero** ou um pavimento — e o **Afastamento**.
5. **OK** grava no projeto (**Ctrl+Z** desfaz); **Cancelar** desiste.

**A vista salva** guarda o plano de corte dela: ao salvar a planta (Salvar Vista Atual…), vai o da tela; nas
**Definições de Vista**, o botão **Definições de Plano de Corte em Planta…** muda só o da vista. **Abrir a vista** põe o
plano de corte dela na tela, e **na prancha** a vista sai com o dela.

No Archicad, a Zona Relativa e o Limite Absoluto valem para o elemento com **Mostrar Projeção** limitada (nas definições
dele); o ARKITETUS ainda não tem essa opção nos elementos: eles ficam guardados e só a zona já age, levando o plano de corte
para dentro dela. A escada mantém a linha de quebra a 1,50 m (NBR 6492).

A vista do 3D se salva (a câmera) e se abre, mas ainda não entra na prancha. O Archicad tem ainda, nas Definições de
Vista, o Conjunto de Canetas, as Opções de Visualização do Modelo, a Visualização da Estrutura, o Filtro de Renovação e
as Opções de Projeto: o ARKITETUS não tem esses recursos, e eles não aparecem.

**Conjunto Publicador** (o ícone da impressora) — os **conjuntos de publicação**: cada um é uma lista de pranchas e um
**formato**. **Publicar** gera todos os arquivos de uma vez, sem abrir prancha por prancha.

**Passo a passo — publicar o jogo de pranchas:**
1. No Navegador, clique na **impressora** (Conjunto Publicador) e depois em **＋ Conjunto**. O conjunto nasce com a pasta **PDF**,
   com **todas** as pranchas marcadas **☑**. (Ou use **Arquivo ▸ Publicar…**.)
2. Para ter as mesmas pranchas em outro formato, clique com o **botão direito** no conjunto e escolha **Nova Pasta**. Depois da PDF vem a **DWG**, já em DWG; digite outro nome, se quiser, e aperte **Enter**.
3. Clique na marca **☑** de uma prancha para tirá-la daquela pasta (**☐**); clique de novo para pôr.
4. O **formato** é de cada pasta: selecione a pasta e escolha na lista do rodapé (a pasta chamada PDF, DWG, DXF ou SVG troca de nome junto; o nome que você der fica): **PDF (um arquivo)**, **PDF (um por prancha)**,
   **DXF**, **DWG** ou **SVG** (um arquivo por prancha).
5. Selecione o conjunto (ou qualquer pasta ou prancha dele) e clique em **Publicar**: o conjunto inteiro sai de uma vez, todas as pastas. Sem Percurso, os arquivos vão para a **pasta de downloads**, com o nome da pasta na frente (ex.: *PDF - 01 Plantas.pdf*). O Publicar espera as imagens do projeto (o logotipo do mestre, as tramas de imagem das fachadas) e as vistas que ainda estão sendo refeitas: o arquivo sai sempre completo, mesmo publicado logo depois de abrir ou mudar o projeto.

**Publicar numa pasta do computador** (como no Archicad):

1. Clique com o **botão direito** no conjunto e escolha **Propriedades a Publicar** (ou selecione o conjunto e clique em **⚙**, no rodapé).
2. Escolha como gravar: **Criar uma estrutura de pastas real** (cada pasta do conjunto vira uma pasta no disco, com as pranchas dentro), **Criar uma estrutura de arquivos plana** (tudo direto no Percurso) ou **Criar um arquivo único (PDF)** (todas as pranchas num PDF só, com o nome do conjunto).
3. Em **Percurso**, clique em **Listar…** e escolha a pasta, ou digite o caminho inteiro (ex.: `D:\ENTREGAS`). Embaixo, a janela mostra as pastas que vão ser criadas.
4. Clique em **OK** e depois em **Publicar**. O aviso diz quantos arquivos foram gravados e onde.

Exemplo do Archicad: o conjunto **1 - Leiautes**, com as pastas **PDF** e **DWG** e as mesmas pranchas nas duas, Percurso `D:\ENTREGAS` e estrutura de pastas real. Um clique em **Publicar** grava `D:\ENTREGAS\PDF\00 PREFEITURA.pdf`, `D:\ENTREGAS\DWG\00 PREFEITURA.dwg` e as outras. Cada arquivo tem a ID e o nome da prancha; publicar de novo substitui o arquivo de mesmo nome.

O botão direito numa pasta tem **Renomear Pasta…** e **Apagar**. O conjunto de um projeto antigo aparece como uma pasta só, com o nome dele, e sai com os mesmos nomes de antes.

> [!NOTA]
> Só o próprio programa grava na pasta: outro site aberto no navegador não consegue. A janela de pastas é a do sistema (no Linux, a do zenity). Diferenças do Archicad: o formato é da pasta, não de cada prancha; não há pasta dentro de pasta; e só existe o método **Salvar arquivos** (o Archicad também publica no BIMcloud e imprime).

Dá para ter vários conjuntos (ex.: *Prefeitura* em PDF único e *Obra* em DWG). Duplo clique numa prancha do conjunto abre a prancha.

### A Infobox e as Definições (como no Archicad)

A **Infobox** é a faixa logo abaixo da barra de edição. Ela mostra, numa linha só, os ajustes **principais** de quem
está em foco, e você muda ali mesmo, sem ir ao painel:

- **Com algo selecionado:** o ícone e o nome (ex.: *Parede*, *Paredes (3)*) e os campos dele — na parede, espessura,
  linha de referência, altura e base; na esquadria, tipo, largura, altura e peitoril; na laje, espessura e posição; no
  pilar e na viga, a seção; e a **layer**.
- **Sem seleção:** os ajustes da **ferramenta ativa** — o que vale para o **próximo** elemento (a espessura das paredes
  novas, a esquadria a inserir, a espessura da laje, a inclinação do telhado...).

Os campos da Infobox são **os mesmos** do painel da direita: mudou num, muda no outro, com as mesmas regras e o mesmo
**Desfazer** (Ctrl+Z).

**O selecionado não ocupa mais o painel da direita:** com algo selecionado, todos os ajustes dele ficam na Infobox
e no **⚙ Definições…** (a janela traz os mesmos campos que este manual chama de "painel da direita").
**A exceção são os comandos que usam o desenho** — enquanto a janela Definições está aberta, o desenho fica travado,
então eles ficam no **painel da direita, embaixo do Navegador**, logo que você seleciona o elemento: **Furar com um
desenho 2D desta vista…** e **Tirar o último furo** (parede, no corte ou na fachada), os **Furos** da laje e da
cobertura, **Editar um degrau** (escada), **Lados com beiral / Águas e oitões** (telhado) e **Passar para outras
janelas/portas** (a seringa já com a esquadria). A janela Definições avisa embaixo quando o elemento tem algum deles.

**Passo a passo — mudar pela Infobox:**
1. Selecione a parede (ou escolha a ferramenta).
2. Na Infobox, digite o valor (ex.: espessura **20**) e aperte **Enter** — ou escolha na lista.
3. Pronto: a parede muda. **Esc** no campo desiste do que foi digitado.

**As Definições (a janela completa):** o botão **⚙ Definições…**, logo depois dos campos da Infobox, abre a janela
**Definições da Parede Selecionada** (ou *do Pilar Selecionado*, *da Seleção — Paredes (3)*...), com **todos** os
ajustes do painel numa janela maior. Enquanto ela está aberta, o desenho atrás fica parado.

1. Mude o que quiser dentro da janela.
2. **OK** (ou **Enter** num campo) guarda tudo.
3. **Cancelar** (ou **Esc**, ou o **✕**) **desfaz tudo** o que foi mudado na janela — o elemento volta como era e
   continua selecionado.

**As seções da janela (como no Archicad):** quando as definições não cabem na janela, cada grupo vira uma **faixa
cinza com a setinha ▾** — o do elemento (ex.: *Parede*) primeiro e aberto; *Trama — planta e corte*, *Mostrar nos
pavimentos* e os outros, fechados; a *Layer* e o *ID* em **Classificação e layer**, no fim. **Clique na faixa** para
abrir ou fechar a seção; o programa lembra quais você deixou abertas. Com várias seções abertas, a **barra de rolagem**
da janela desce até o fim — o **OK** e o **Cancelar** ficam sempre à vista. Quando tudo cabe, a janela mostra tudo de
uma vez, sem faixas.

**As Definições Padrão da ferramenta:** dê **duplo clique no ícone** da ferramenta na caixa da esquerda (ex.: na
**Laje**). Abre a janela **Definições Padrão da Laje**, com os ajustes dos **próximos** elementos. Ela só tem **OK**:
esses ajustes não mexem no desenho. Os mesmos dois comandos estão no menu **Edição** (*Definições do selecionado…* e
*Definições padrão da ferramenta…*).

Para tirar a Infobox da tela: **Janelas ▸ Infobox**. O programa lembra.

### Atalhos do teclado

| | |
|---|---|
| **P** | Parede — clique para começar, clique para encadear, **Esc** ou duplo clique encerra |
| **E** | Esquadria — escolha o tipo no painel da direita e clique sobre uma parede. Porta de giro e porta de correr de 1 folha pedem um segundo clique, para o lado de abertura |
| **C** | Corte — dois cliques definem a linha; depois escolha **para onde ele olha**. (Com um contorno em construção, C fecha o contorno — veja abaixo) |
| **J** | Laje — clique os cantos, ou use o contorno das paredes; piso ou forro |
| **K** | Telhado — perímetro, lados com beiral (botão direito), beiral, número de águas, caimento; nas Definições, o Ângulo de Aresta (vertical ou perpendicular) |
| **⇧I** | Pilar — clique onde ele vai; a seção e a altura estão no painel |
| **⇧V** | Viga — duas pontas; a seção, a altura e o traço em planta estão no painel |
| **M** | Mover — clique nos objetos, **botão direito** termina a seleção, depois o ponto base e o destino |
| **Shift** segurado (movendo, copiando, puxando um grip, desenhando) | **Alinhar**: trava a direção em que o mouse vai; o mouse num ponto de outro elemento alinha com ele |
| **F** | Fillet — clique as duas paredes, no trecho que deve ficar: elas se estendem ou aparam até formar o canto |
| **T** | Trim — clique o trecho de parede **ou de linha** que deve sair: corta até o que o atravessa |
| **X** | Extend — clique perto da ponta que deve crescer: vai até o que estiver na frente |
| **V** | Copiar — seleção, ponto base, destino; cada clique deixa mais uma cópia |
| **R** | Rotacionar — seleção, centro do giro, braço de referência, destino (ou o ângulo digitado) |
| **L** | Espelhar — seleção e os dois pontos do eixo |
| **Esc** | Sai do comando. Sem comando, **clique num objeto** para selecioná-lo, ou arraste uma **janela**; **Shift** soma; **Del** apaga |
| **Espaço** (um toque) | o mesmo que o **Enter**: termina o comando em curso (a polilinha, a cadeia de linhas, o contorno da laje, da zona e do telhado, os pontos da cota, o guarda-corpo), como no AutoCAD. **Segurar** o Espaço e arrastar continua movendo a vista, e **Espaço + clique** continua invertendo a Seleção Rápida |
| **D** | Cota — clique numa parede (a parede inteira) ou nos cantos; depois, onde fica a linha |
| **⇧F** | **Elevação**: dois cliques definem a linha; depois clique do lado para onde ela olha (o cursor Olho). Veja *Elevações (fachadas), como no Archicad* |
| **⇧Y** | **Malha**: clique os cantos do contorno. Selecionada, clique num ponto e use **Elevar**. Veja *A Ferramenta Malha* |
| **⇧E** | **Grelha**: dois cliques definem a linha, com uma bola em cada ponta. Veja *A Ferramenta Grelha* |
| **⇧W** | **Detalhe**: dois cantos da região e o lugar do marcador — a região ampliada (1:10, 1:5...) ganha aba própria |
| **H** | Trama — clique dentro de um retângulo, polilinha fechada, círculo, elipse, cômodo ou contorno feito de linhas soltas |
| **Alt** + clique | **Captar Parâmetros**: o conta-gotas reconhece o elemento, pega as propriedades e aciona o comando dele. **Ctrl + Alt** + clique aplica em outro |
| **I** | Parede pela face: inverte o lado em que a parede cresce |
| **O** ou **F8** | Liga/desliga o ortogonal |
| **F10** | Liga/desliga o polar |
| **G** | Liga/desliga as linhas guia |
| **⇧L ⇧P ⇧R ⇧C ⇧E ⇧A** | Desenho 2D: **L**inha, **P**olilinha, **R**etângulo, **C**írculo, **E**lipse, **A**rco |
| **⇧B** | **Objeto**: coloca um item da biblioteca (2D ou 3D) |
| **⇧X** | **Retângulo de Seleção**: marca a área que o F5 mostra em 3D |
| **F5** | Mostra em 3D a seleção ou o Retângulo de Seleção (para recarregar a página: Ctrl+R) |
| **⇧D** | **D**ividir: parte a parede, a laje ou a linha 2D em dois pedaços por uma linha-guia ou uma linha 2D que a atravessa (também na prancha e no leiaute mestre) |
| **⇧T** | Texto — clique onde começa e digite; **Enter** confirma, **Shift+Enter** muda de linha |
| **Z** | Zona — clique dentro de um cômodo ou de um contorno 2D fechado; ou desenhe por retângulo/polígono |
| **espaço** | Na Zona, na Laje e no Telhado: pega o contorno fechado sob o cursor (a varinha do Archicad) |
| **PageUp / PageDown** | Vai para o pavimento de cima / de baixo |
| **Tab** / Shift+Tab | Com o mouse parado sobre vários objetos: destaca o próximo que está embaixo; o clique seleciona. Sobre a **medida azul** de uma porta ou janela, abre o valor para digitar |
| **C** | **Close** — **durante** um desenho, fecha o contorno (linha, polilinha, laje, zona, trama). Sem desenho em curso, C continua sendo o **Corte** |
| Ctrl+C / Ctrl+V | Copia o desenho 2D, o texto, a trama e a **imagem** selecionados e **cola em outra vista** (planta → corte, corte → prancha…) |
| **Ctrl+F** | **Pesquisar & Selecionar**: a paleta que seleciona pelos critérios |
| **Ctrl+A** | **Filtro de seleção**: pega tudo do tipo da ferramenta ativa — ou os **semelhantes** ao que já está selecionado |
| **⇧O** | **Offset**: paralela a uma distância, em parede e em desenho 2D (também na prancha e no leiaute mestre) |
| **⇧S** | **Stretch**: estica por janela — a grossa pega **todos os pavimentos**; na prancha e no leiaute mestre, só as linhas da folha |
| roda | Zoom · **espaço** ou botão do meio arrasta a tela |
| Ctrl+Z / Ctrl+Shift+Z | Desfazer / refazer |
| Ctrl+S / Ctrl+Shift+S | Salvar (por cima do mesmo arquivo) / Salvar como |

Uma faixa no alto da área de desenho diz sempre qual é o próximo passo.

### Todos os comandos, um por um

**A barra do topo**, da esquerda para a direita:

| Botão | O que faz | Onde se explica |
|---|---|---|
| **Novo** | começa um projeto em branco ou a partir de um **template** | *Abrir*, *Templates* |
| **Abrir** | abre um arquivo `.ark` (ou o `.json` de antes) — ou um desenho do AutoCAD/ZWCAD (`.dxf`, `.dwg`) como projeto novo | *Abrir*, *Abrir um desenho do AutoCAD* |
| **Salvar** (Ctrl+S) | grava no arquivo do projeto | *Abrir* |
| **Salvar como** (Ctrl+Shift+S) | grava num arquivo novo — ou como **template**, na pasta TEMPLATES ou na pasta que você escolher (**Salvar o template em…**) | *Abrir*, *Templates* |
| **↶** e **↷** | desfazer e refazer (Ctrl+Z e Ctrl+Shift+Z) | — |
| **cm / m / mm** | a unidade do que se digita e se mostra | *Unidade* |
| **Térreo (0,00)** (a lista) | o pavimento em que se desenha | *Pavimentos* |
| **Pavimentos** | as **Definições de Pisos** (também: Navegador, botão direito em Pavimentos): Inserir Acima/Abaixo, nome, elevação, altura, Apagar Piso | *Pavimentos* |
| **Layers** e a lista **Completa** | a janela das layers e a combinação da tela | *Layers* |
| **Ortogonal** (O ou F8) | só horizontal e vertical | *Ortogonal e polar* |
| **Polar** (F10) e o passo (5° a 90°) | o cursor gruda nos múltiplos do ângulo | *Ortogonal e polar* |
| **Guias** (G) | os alinhamentos automáticos a partir das pontas | *Linhas guia* |
| **Osnap ▾** | quais pontos atraem o cursor | *Osnap*, logo abaixo |
| **▦ ▾** | as linhas de grade e a marca da origem | *A tela* |
| **◐ ▾** | o idioma e o tema de cores | *A tela* |
| **Os menus** (a faixa do alto) | Arquivo, Edição, Visualização, Modelagem, Documentação, Opções, Janelas e Ajuda; **Visualização ▸ Enquadrar** põe o desenho inteiro na tela (o antigo Ajustar) | *Os menus* |
| **O Navegador** (no alto, à direita) | Mapa de Projeto, Mapa de Vistas, Livro de Leiautes e Conjunto Publicador: duplo clique abre; **botão direito** dá os comandos do item (Salvar Vista Atual…, Definições de Pisos…); a **pesquisa**; arrastar a vista para a folha | *O Navegador*, *O Mapa de Vistas* |
| **Plano de Corte em Planta…** (Documentação; e nas Definições de Vista da planta) | a altura do corte relativa ao piso, a Zona Relativa da Planta e o Limite de Visualização Absoluto; OK grava, Cancelar desiste | *Plano de Corte em Planta* |
| **Elementos não Cortados** (Definições do corte ou da elevação ▸ Aparência do Modelo) | Trama da Textura (apresentação, com as imagens), Cor (sem as imagens) ou Nada (técnico); e o Primeiro Plano da Trama em Vista | *Elementos não Cortados* |
| **Livro de Leiautes** (Navegador, ou Documentação ▸ Livro de Leiautes) | ＋ Prancha, ＋ Mestre, ＋ Pasta, Definições… e ✕; a pasta Mestres; arrastar organiza e atribui o mestre | *Livro de Leiautes* |
| **Tipo de Giro** (clique no patamar da escada selecionada) | o patamar plano ou com degraus; de que lance saem os degraus | *Escada: Tipo de Giro e helicoidal* |
| **Escada de três lances** (Forma ▸ Três lances) | três lances e duas voltas de 90° ou 180°, cada uma com o lado e o giro dela | *Escada: Tipo de Giro e helicoidal* |
| **Escada helicoidal** (Forma ▸ Helicoidal) | os degraus em volta de um centro, com a Volta e o Raio interno | *Escada: Tipo de Giro e helicoidal* |
| **Nicho** (Furos ▸ Nicho, na parede, laje e cobertura) | o furo com profundidade, de cima ou de baixo | *Nicho: o furo com profundidade* |
| **Editar o nicho** (Furos ▸ a lista, com o elemento selecionado) | Vazado ou Nicho, profundidade e face de cada furo; o ✕ tira só aquele | *Nicho: o furo com profundidade* |
| **Janela de seleção no SKETCH** (arrastar com o Selecionar) | para a direita, o que fica inteiro dentro; para a esquerda, o que tocar | *SKETCH: janela de seleção* |
| **Arrastar um DWG ou DXF** para a tela | entra onde foi solto, na unidade certa; na prancha, a janela do selo | *Arrastar um DWG para dentro* |
| **Arquivo ▸ Imprimir a prancha aberta** | manda a folha para a impressora | *Por que não usar "Imprimir" para fazer o PDF* |
| **Mapa de Vistas** (Navegador, o olho) | as vistas salvas com nome, escala e layers; ＋ Salvar vista, duplo clique abre, Pôr na prancha, Renomear (F2), ✕ | *O Mapa de Vistas e o Conjunto Publicador* |
| **Propriedades a Publicar** (botão direito no conjunto, ou ⚙) | a pasta (Percurso) e a estrutura: pastas real, plana ou arquivo único | *O Navegador* |
| **Nova Pasta** (botão direito no conjunto) | uma pasta no conjunto (PDF, DWG...), com o formato dela; o Publicar grava todas de uma vez | *O Navegador* |
| **Conjunto Publicador** (Navegador, a impressora) | conjuntos de pranchas com o formato (PDF único, PDF por prancha, DXF, DWG, SVG); ☑ escolhe as pranchas; Publicar gera tudo | *O Mapa de Vistas e o Conjunto Publicador* |
| **Paredes compostas** (Opções ▸ Compostos…) | paredes em camadas (reboco, tijolo, reboco...) com a trama de cada camada na planta e no corte; Estrutura no painel e nas paredes novas; ⇄ Inverter as camadas | *Paredes compostas* |
| **Lajes e coberturas compostas** (Estrutura) | a laje e o telhado em camadas, paralelas à face de cima no corte; Usar em: paredes, lajes, coberturas na janela Compostos | *Lajes e coberturas compostas* |
| **Largura do Navegador** | arraste a borda esquerda do Navegador | *O Navegador* |
| **Altura do Navegador** | arraste a linha logo abaixo da lista (acima dos botões e da Propriedades), em qualquer aba; a altura fica guardada | *O Navegador* |
| **Tipos de Linha** (Opções ▸ Atributos do Elemento ▸ Linhas…) | contínua, tracejada ou símbolo; a lista com amostras na Infobox; criar, duplicar, editar pelas bandeiras, Colar no Padrão; Tamanho Modelo ou Papel; ficam no projeto | *Tipos de Linha* |
| **Hachuras .pat** (Opções ▸ Hachuras do AutoCAD) | importa os padrões de hachura do AutoCAD (mm ou polegadas) para as tramas; ficam no projeto | *Hachuras do AutoCAD (.pat)* |
| **Tramas vetoriais** (Opções ▸ Atributos do Elemento ▸ Tramas…) | criar e editar as tramas: a unidade desenhada na grade, o tamanho, a rotação, Colar no Padrão do desenho, Repor de Fábrica; ficam no projeto | *Tramas vetoriais: criar e editar* |
| **Ordem de Visualização** (Edição ▸ Ordem de Visualização) | Passar para a Frente, Passar um para a Frente, Passar um para Trás, Passar para Trás, Ordem por Padrão: o que fica na frente entre linhas, objetos, tramas, zonas, imagens, cotas e textos | *Ordem de Visualização* |
| **Marcador da cota** (Definições da cota ▸ Marcador) | tique, bolinha cheia ou vazada, seta cheia ou aberta, com o tamanho de cada um; no PDF e no DXF também | *Marcador da cota* |
| **Função Estrutural** (Definições ▸ Classificação e Propriedades) | Automática, Elemento Estrutural ou Elemento Não-Estrutural; na parede e no telhado, Contar o peso no cálculo estrutural; no telhado, Peso da cobertura (kN/m²) | *O que é a Função Estrutural* |
| **Para VigaWeb Pro** (Arquivo ▸ Exportar ▸ Para VigaWeb Pro…) | o arquivo .vigaweb do cálculo estrutural, com a conferência antes de salvar | *Exportar para o VigaWeb Pro* |
| **Só a estrutura e as cargas** (Arquivo ▸ Exportar ▸ O modelo em IFC…, Elementos) | o IFC para o cálculo: o mesmo que o Para VigaWeb Pro leva | *Exportar em IFC para o cálculo* |
| **Fonte dos textos** (Opções ▸ Fonte dos textos…; Fonte nas Definições do texto, zona, rótulo e estilo de cota; Fonte do nome e da escala no Título da vista da prancha) | qualquer fonte instalada no computador (o ⌕ traz a lista); a do projeto e a de cada elemento | *Fonte dos textos* |
| **Painel** (Quantitativos) | os números grandes, as barras e os itens por etapa de obra; o clique na linha seleciona os elementos na planta | *O painel dos quantitativos* |
| **Planilha Excel** (Quantitativos) | a planilha formatada: a capa, o resumo, os gráficos e uma aba por tabela, com filtro e totais | *A planilha do Excel, a planilha orçamentária e o relatório em PDF* |
| **Planilha orçamentária** (Quantitativos) | outra planilha, com as colunas das que usam o SINAPI; você preenche o código, o valor e o BDI | *A planilha do Excel, a planilha orçamentária e o relatório em PDF* |
| **Relatório PDF** (Quantitativos) | o painel e as tabelas em folhas A4; com os preços dados, sai com o custo dos insumos | *A planilha do Excel, a planilha orçamentária e o relatório em PDF* |
| **Insumos e Preços…** (Opções, ou o botão no painel dos Quantitativos) | os preços do cimento, da cal, das areias, da brita, do aço por bitola, dos tijolos, da telha, das calhas e rufos...; os traços, o concreto por fck e as perdas; dá o custo dos insumos no painel, nas planilhas e no PDF | *Insumos e preços: o custo da obra* |
| **fck** (Definições da viga, pilar, baldrame, bloco, broca, laje e verga) | a resistência do concreto (15 a 40 MPa; de fábrica, 20 MPa): muda o traço e o custo | *Insumos e preços: o custo da obra* |
| **Valor unitário** (Definições da porta, janela e portão) | o preço de uma unidade, já com o que ela leva para montar; Todas deste tipo | *Insumos e preços: o custo da obra* |
| **Peitoril** e **Soleira** (Definições ▸ Orçamento da janela e da porta) | desmarcados, a peça sai dos quantitativos e do orçamento | *Insumos e preços: o custo da obra* |
| **Preço por m²** (janela Acabamentos) | o preço do acabamento, para o custo dos quantitativos | *Insumos e preços: o custo da obra* |
| **Logotipo…** (Quantitativos) | a imagem da capa da planilha e do relatório | *A planilha do Excel, a planilha orçamentária e o relatório em PDF* |
| **IFC** (Arquivo ▸ IFC (BIM) ▸ Salvar como IFC…) | o modelo BIM no tradutor escolhido: IFC4 para o Archicad e o Revit (paredes, lajes, pilares e vigas editáveis, portas e janelas nas aberturas), IFC2x3 ou Reference View; Mapeamento de Tipo por Classificação | *Exportar o modelo em IFC (BIM)* |
| **Importar Modelo IFC…** (Arquivo ▸ IFC (BIM)) | o modelo de fora (estrutura, hidráulica, elétrica) como referência, com o filtro por disciplina, classe e pavimento; cores das disciplinas no 3D e na planta | *Importar modelos IFC de fora* |
| **Modelos IFC no Projeto…** (Arquivo ▸ IFC (BIM)) | mostrar, opacidade, cores, posição, disciplinas, classes, pavimentos, layers, recarregar, apagar; o cartão do elemento no clique do 3D | *Importar modelos IFC de fora* |
| **Gestor de Classificação…** (Opções) | os sistemas de classificação e o tipo de IFC de cada classificação; atribuir em Classificação e Propriedades do elemento | *Classificação dos elementos* |
| **A Infobox** (abaixo da barra de edição) | os ajustes principais do selecionado ou da ferramenta numa linha; **⚙ Definições…** abre a janela completa (OK / Cancelar); duplo clique no ícone da ferramenta: as Definições Padrão | *A Infobox e as Definições* |
| **A barra de edição** (abaixo do topo) | Mover, Copiar, Rotacionar, Espelhar, Fillet, Trim, Extend, Dividir, Offset, Stretch | *Editar* |
| **Rastreamento** (barra de baixo) | outro pavimento tingido por baixo do ativo, para desenhar em cima | *Rastreamento e Referência* |

**As ferramentas** (a caixa da esquerda, nos grupos do Archicad; as de edição na barra de edição, no alto):

| Grupo | Ferramenta (tecla) | O que faz | Onde se explica |
|---|---|---|---|
| Modelagem | **Parede** (P) | paredes encadeadas, pelo eixo ou pela face | *Desenhar*, *Parede pela face* |
| Definições da parede | **Topo da parede** (Original + 1, + 2..., Não ligado) e **Afastamento do topo** | a parede sobe pelos pavimentos de cima e aparece cortada na planta deles | *Altura e base da parede* |
| Definições e Infobox da parede, laje, cobertura, pilar e viga | **Piso de Origem** | mostra o pavimento do elemento; trocado, leva o elemento para outro pavimento | *Altura e base da parede* |
| Definições e Infobox do pilar | **Topo** (Original + 1, + 2..., Não ligado) | o pilar sobe pelos pavimentos de cima e aparece cortado na planta deles | *Pilares e vigas* |
| Definições da parede | **Acabamento nas pontas** (Nenhuma, No começo, No fim, Nas duas pontas) | o reboco (a camada de fora da composta) dá a volta na ponta solta da parede: planta e quantitativos | *Altura e base da parede* |
| Definições da parede | **Rodapé** (Tipo, Altura, Espessura, Embutido, Lado, Material) | o rodapé na face, parando nas portas: 3D, corte, fachada e quantitativos (metros) | *Altura e base da parede* |
| Definições da parede | **Rufo no topo (muro, platibanda)** | a chapa de 1 cm com 1 cm de pingadeira de cada lado: 3D, corte, fachada e quantitativos (metros) | *Altura e base da parede* |
| Definições da parede | **Tijolo ou bloco**, **Assentamento** (em pé, deitado), **Argamassa de assentamento** (1,5 ou 2 cm) | a tabela Tijolos e blocos nos quantitativos, pela área de alvenaria sem vãos, estrutura e vergas | *Altura e base da parede* |
| Modelagem | **Esquadria** (E) | portas, janelas, portão, vão | *Esquadrias* |
| Ponto de Vista | **Corte** (C) | a linha de corte e o lado para onde olha | *Cortes* |
| Modelagem | **Laje** (J) | laje de piso ou de forro, com furos e recortes | *Lajes* |
| Definições da laje | **Sistema** (Maciça de concreto, Pré-moldada H8 a H25 com cerâmica ou EPS; no térreo, Contrapiso) | a tabela Lajes: concreto ou capa, regularização de 2 cm, área a revestir, reboco de 2 cm e pintura por baixo | *Lajes* |
| Modelagem | **Telhado** (K) | perímetro, beirais, águas, calhas | *Telhados* |
| Modelagem | **Pilar** (⇧I) e **Viga** (⇧V) | a estrutura de concreto | *Pilares e vigas* |
| Modelagem | **Escada** (U) | escada reta, em L, em U, de três lances ou helicoidal, pela fórmula de Blondel | *Escadas* |
| Modelagem | **Guarda-corpo** (no painel da escada) | guarda-corpo / corrimão num lado da escada, 6 modelos; acompanha a escada | *Escadas* |
| Modelagem | **Rampa** (⇧U) | rampa reta, em L, em U ou de três lances, pela inclinação (NBR 9050: até 8,33 %); curva, desvio, patamares e guarda-corpo como a escada | *Rampas* |
| Modelagem | **Guarda-corpo** (⇧H) | guarda-corpo livre: desenhado ponto a ponto (curvar, criar vértice) ou no contorno da laje; espessuras das peças; deslocamento do eixo para a esquerda ou a direita | *Guarda-corpo livre e as espessuras* |
| Barra de edição | **Mover** (M) | leva a seleção de um ponto a outro | *Mover* |
| Barra de edição | **Mover pelo grip** (paletinha; Ctrl copia) | move ou copia o elemento pegando qualquer grip dele | *Mover e copiar por qualquer grip* |
| Barra de edição | **Alinhar com o Shift** (segurado) | movendo, copiando, puxando um grip ou desenhando: trava a direção e alinha com o ponto de outro elemento | *Alinhar com o Shift* |
| Barra de edição | **Copiar** (V), **Rotacionar** (R), **Espelhar** (L) | cópias, giro e espelho | *Copiar, rotacionar e espelhar* |
| Barra de edição | **Fillet** (F), **Trim** (T), **Extend** (X) | fecha cantos, apaga trechos, estende pontas | *Fillet, Trim e Extend* |
| Barra de edição | **Dividir** (⇧D) | parte a parede, a laje ou a linha 2D em dois pela linha que a atravessa; também na prancha | *Dividir* |
| Barra de edição | **Offset** (⇧O) | a paralela a uma distância; também na prancha | *Offset* |
| Barra de edição | **Stretch** (⇧S) | estica por janela, inclusive em todos os pavimentos; na prancha, as linhas da folha | *Stretch* |
| Documentação (Desenho 2D) | **Linha** (⇧L), **Polilinha** (⇧P), **Retângulo** (⇧R), **Círculo** (⇧C), **Elipse** (⇧E), **Arco** (⇧A) | o desenho 2D | *Desenho 2D* |
| Modelagem | **Objeto** (⇧B) | coloca um item da biblioteca (2D ou 3D) | *Bibliotecas e Objetos* |
| Caixa de ferramentas | **Retângulo de Seleção** (⇧X), com **F5** | marca uma área; o F5 mostra só ela em 3D | *Retângulo de Seleção e F5* |
| Barra de cima | **Cortes 3D** | planos que recortam o modelo na vista 3D | *Cortes 3D* |
| Arquivo | **Sair** | encerra o programa; com mudanças não salvas, pergunta antes | *Sair do programa* |
| Ajuda | **Minha conta…** | (no site e na versão instalada) o nome, o e-mail, a validade da licença e Sair da conta | *A conta (cadastro gratuito)* |
| Ajuda | **Sobre o ARKITETUS** | a versão, a data de criação, os créditos, o contato (contato@arkitetus.com.br) e o botão **Apoiar o ARKITETUS** (doação, na página www.arkitetus.com.br/doar) | *Sair do programa* |
| Ponto quente do canto | **arrastar sobre o canto vizinho** | apaga o canto (laje, cobertura, malha, zona, trama, lote, polilinha), como no Archicad | *Apagar um canto* |
| Arquivo | **Abrir projeto de exemplo** | abre uma cópia da casa de exemplo, com as plantas, os cortes, o 3D e as pranchas | *O projeto de exemplo* |
| Arquivo | **Abrir pelo duplo clique** | o `.ark` abre no programa instalado (e no aplicativo do Edge ou do Chrome) com o projeto | *O arquivo do projeto (.ark) e o duplo clique* |
| Arquivo | **Salvar** (Ctrl+S) | grava o projeto e a **cópia de segurança .arkbak** na mesma pasta; abrir o `.ark` danificado oferece a cópia | *A cópia de segurança (.arkbak)* |
| Definições da laje | **Localização do Plano de Referência** | Topo, Base, Topo e Base do Núcleo: o plano do deslocamento; no 3D, a linha azul grossa | *Lajes* |
| Opções ▸ Acabamentos e Tramas de imagem… | **OK** / **Cancelar** | OK guarda o que foi feito na janela; Cancelar sai sem guardar nada | *Uma janela só: Acabamentos e tramas de imagem* |
| Edição | **Pesquisar & Selecionar…** (Ctrl+F, ou a lupa na barra de cima) | seleciona pelos critérios (tipo, layer, pavimento, espessura, altura, nome, ID, Retângulo de Seleção), com **e**/**ou**, Copiar Definições, Seleção **+** e **−** e os conjuntos guardados no projeto | *Pesquisar & Selecionar* |
| Infobox da Seta | **Seleção Rápida** (ou **Edição ▸ Seleção Rápida**) | ligada: o clique em qualquer parte seleciona; desligada: só o contorno; **Espaço** + clique inverte | *Seleção Rápida* |
| Arquivo | **Importar…** | DXF, DWG, PDF, OBJ, STL, GLB, glTF e SKP num lugar só | *Importar* |
| Arquivo | **Importar…** (um PDF) | a página do PDF vira desenho 2D editável (linhas, arcos, hachuras, textos e as layers), na escala escolhida | *Importar um PDF como desenho 2D* |
| Arquivo | **Importar…** (o croqui, destino Croqui → planta) | o croqui do AutoCAD/ZWCAD vira a planta: paredes, portas, janelas, pisos, zonas com os nomes e o lote | *O croqui do AutoCAD vira a planta* |
| Arquivo | **Bibliotecas e Objetos ▸ Salvar Seleção como ▸ Objeto, Porta, Janela** | guarda a seleção na biblioteca | *Bibliotecas e Objetos* |
| Infobox | **Superfície ▾** | o material de cada face do elemento | *Sobreposição de Superfícies* |
| Vista 3D | **Renderizar com IA…** (também em Visualização) | imagem realista por IA, presa à geometria: hora do dia, **luzes acesas** por lugar, descrição automática, câmera e volumetria sempre presas (com o aviso quando a IA muda), **referência de qualidade** (a foto aprovada vale para toda imagem nova), variações, qualidade (1K, 2K, 4K), galeria; **Retocar** com marcas coloridas (uma cor e um pedido por elemento); **Ampliar (UpScale)** 2× ou 4K; **Modelo** (Nano Banana Pro ou 2.1); **Vídeo** de 5 a 15 s (Kling O3 Pro ou Seedance 2.0, movimento, imagem final, custo previsto) | *Renderizar com IA* |
| Visualização | **Planta humanizada com IA…** | a planta baixa (do pavimento ou de uma imagem) vira a planta de apresentação colorida, vista de cima: pisos por ambiente, mobiliário, jardim e sombras; o traço original por cima (paredes, textos e cotas exatos); a planta inteira, sem cortar | *Planta humanizada* |
| Planta (objeto selecionado) | **Pontos quentes de esticar** do móvel; **Tab** gira o móvel antes de colocar | muda a largura e o fundo pela planta (a lista de móveis no tutorial); 90° a cada Tab | *Mobiliário paramétrico* |
| Render com IA | **⛶ Tela cheia** (ou duplo clique na barra) | a janela ocupa o navegador inteiro; o canto redimensiona | *Renderizar com IA* |
| Gestor da Biblioteca | **Paisagismo** (Bibliotecas no Projeto) | árvores, palmeiras, arbustos e cerca viva, só 2D; desenho à mão ou geométrico, colorido ou preto e branco; planta, fachada e corte | *Paisagismo* |
| Barra de baixo | **Sobreposição Gráfica ▸ Apresentação colorida** (ou o **Estilo Apresentação** numa combinação) | a planta de apresentação sem IA: piso por zona, sombra das paredes e mobiliário colorido; vetorial, na prancha e no PDF | *Sobreposição Gráfica* |
| Vista 3D | **Pintor de Superfície**, **Visualização da Superfície em Corte**, **M** (Mover) e os pontos quentes | pinta uma face (também do objeto; Shift: o material inteiro dele); a cor do corte; edita direto no 3D | *Editar direto no 3D* |
| Layers | **Arame** | no 3D, só as arestas do que está na layer | *Layers* |
| Modelagem | **Malha** (⇧Y) | a superfície pelas cotas dos pontos: o terreno, a calçada, a rua; Elevar na planta e no 3D, novos pontos, buraco (também Furar com um contorno 2D, no painel), materiais e favoritos | *A Ferramenta Malha* |
| Documentação | **Grelha** (⇧E) | a linha de eixo com uma bola em cada ponta; os pontos quentes alongam e escalonam | *A Ferramenta Grelha* |
| Edição | **Captar Parâmetros** (Alt + clique), **Aplicar Parâmetros** (Ctrl + Alt + clique) | o conta-gotas e a seringa, em qualquer comando | *Captar e Aplicar Parâmetros* |
| Modelagem | **Conectar ▸ Operações de Elementos Sólidos…** | Subtração, com extrusão, Interseção e Adição entre elementos | *Operações de Elementos Sólidos* |
| Visualização | **Zoom** (**−**, **+**, **Janela**, **Ajustar**, **‹**, **›**, na barra de baixo) | afasta, aproxima, amplia um retângulo, põe o desenho inteiro na tela e volta aos zooms anteriores | *Zoom* |
| Visualização | **Vistas Padrão**, **Projeção Paralela**, **Estilos da Vista 3D** | a câmera e o estilo da vista 3D | *Navegar no 3D* |
| Modelagem | **Editor de Portas e Janelas…** | tipo de porta ou janela pelas medidas; clique na folha para dividir | *Editor de Portas e Janelas* |
| Modelagem | **Esquadria ▸ Tipo** (Portas, Portões, Janelas) | pivotante, camarão, vai e vem, embutida, com bandeira; portões basculante, seccional, de enrolar, de correr, de abrir e pivotante; janelas guilhotina, de abrir, oscilobatente, projetante, veneziana | *Tipos de portas, janelas e portões* |
| Opções | **Perfis Complexos ▸ Gestor de Perfil…** / **Capturar Perfil da Seleção** | a seção (as tramas) para a parede, a viga, o pilar e a sanca: a lista, Usar com e o **Editar…**, que abre o **Editor de Perfil** na tela do desenho, com todas as ferramentas 2D; o Capturar também do desenho 2D | *Perfis complexos e sancas* |
| Modelagem | **Brises e painéis** | ripados, brises de lâminas em pé ou deitadas e painéis, pela linha de dois cliques; modelos prontos, a lâmina por um perfil complexo; em metros nos quantitativos | *Brises e painéis* |
| Modelagem | **Janela de Canto** | a mesma janela nas duas paredes de um canto, cada uma até a ponta, com o canto aberto | *Janela de Canto* |
| Modelagem | **Sanca e moldura do forro** | a sanca pelo ambiente (o clique dentro) ou livre (os cantos), na altura do forro, em metros nos quantitativos | *Perfis complexos e sancas* |
| Modelagem | **Vigas de Respaldo…** | as vigas no topo das paredes do pavimento aberto (a largura da parede menos o reboco, 30 cm de altura), iguais às da ferramenta Viga | *Vigas de respaldo* |
| Modelagem | **Vigas Baldrame…** | as vigas baldrame no pavimento Fundação, sob as paredes ou uma a uma, com a armadura | *Armadura e vigas baldrame* |
| Modelagem | **Bloco sobre Estacas** | o bloco de 1, 2, 3 ou 4 estacas pelo eixo do pilar sob o cursor, na Fundação; divisa | *Blocos, brocas e a verga de cada esquadria* |
| Modelagem | **Lote (Limite do Terreno)**, **Converter Polilinha em Lote**, **Rever as Divisas dos Blocos** | o limite do terreno, por perímetro ou retângulo, tracejado só na tela; o tipo de cada lado; a Área do Terreno; o bloco de divisa sozinho | *Blocos, brocas e a verga de cada esquadria* (O Lote) |
| Modelagem | **Broca** | a broca pelo eixo do pilar, com o topo na base da viga baldrame | *Blocos, brocas e a verga de cada esquadria* |
| Definições da esquadria | **Verga/Contraverga** | ligar e desligar; transpasse ou até o pilar; largura; convencional, treliça ou junta armada | *Blocos, brocas e a verga de cada esquadria* |
| 3D + Layers | **Arame** na layer das paredes | as vergas, contravergas e a junta armada aparecem dentro da parede, e acompanham cada mudança | *Blocos, brocas e a verga de cada esquadria* |
| Definições do pilar e da viga | **Armadura (para os quantitativos)** | barras longitudinais (CA-50), estribos (CA-60), cobrimento e espaçamento; concreto, barras de 12 m e peso do aço | *Armadura e vigas baldrame* |
| Modelagem | **Conectar ▸ Cortar Elementos pela Cobertura…**, **Remover Corte pela Cobertura** | a parede vai até o telhado, de qualquer piso | *Telhados: em que piso ele fica* |
| Arquivo | **Bibliotecas e Objetos ▸ Gestor da Biblioteca** | abas, pastas, busca, ícones ou lista, pré-visualização 3D, duplicar, exportar, apagar | *Bibliotecas e Objetos* |
| Arquivo | **Gestor da Biblioteca ▸ Refazer a planta e as arestas** | o modelo importado com a planta pela vista de cima e só as arestas de verdade | *Modelos do 3D Warehouse sem pesar o projeto* |
| Definições do objeto | **Arestas no 3D** | liga ou desliga as linhas do objeto no 3D | *Modelos do 3D Warehouse sem pesar o projeto* |
| Arquivo | **Gestor da Biblioteca ▸ Mobiliário** | camas, sofás, poltrona, cadeira, mesas, banheiro e cozinha paramétricos (Definições Personalizadas) | *Mobiliário paramétrico* |
| Documentação | **Cota** (D) | cotas da parede, por pontos ou por linha livre; de **raio** e de **diâmetro** | *Cotas*, *Cota de raio e de diâmetro* |
| Documentação | **Ctrl + clique** na cota selecionada | acrescenta um ponto à cadeia (num canto, ponta, batente) ou tira um ponto (na linha de chamada) | *Cotas* |
| Documentação | **Trama** (H) | hachura dentro de um contorno | *Trama* |
| Documentação | **Texto** (⇧T) | textos de uma ou várias linhas; à esquerda, centro, à direita ou justificado; bloco fixo (Largura do bloco) ou flexível | *Textos* |
| Modelagem | **Zona** (Z) | o nome e a área de cada ambiente | *Zonas* |
| Ponto de Vista | **Elevação** (⇧F) | um ponto de vista novo: a linha, o lado (o cursor Olho) e o limite horizontal, infinito ou limitado; os pontos quentes movem a linha, o limite, o marcador com o texto ou só o texto | *Elevações (fachadas), como no Archicad* |
| Ponto de Vista | **Detalhe** (⇧W) | a região de uma planta, corte ou fachada ampliada numa escala própria, com aba para cotar e documentar; acompanha o projeto | *Detalhes* |
| Navegador | **＋** em Folhas de trabalho | uma tela de desenho independente para o croqui (DXF, DWG, imagem); "Mostrar como Rastreamento e Referência" a põe por baixo da planta | *Folhas de trabalho* |
| Documentação | **Legenda de acabamentos** (painel da zona) | piso, parede, forro, rodapé e soleira do ambiente: os símbolos com o código no carimbo e as tabelas nos quantitativos | *Legenda de acabamentos da zona* |
| Documentação | **Rótulo** (⇧N) | o ID do elemento com uma seta | *Rótulo e ID do elemento* |
| Barra de baixo | **Visualização** (Documentação ▸ Visualização do Modelo) | as Opções de Visualização do Modelo: a porta e a janela inteiras, com ou sem o selo, só o vão ou escondidas, o selo da zona e o marcador do Detalhe, em combinações; cada vista salva com a sua | *Opções de Visualização do Modelo* |
| Documentação | **Maçaneta e puxador** (Definições da porta) | a maçaneta ou o puxador da porta (alavanca, bola, tubular, alça, concha, antipânico) e o acabamento, no 3D e nas vistas | *Esquadrias* |
| Documentação | **Nível** (⇧Q) | cota de nível: na planta (o marcador redondo) e no corte/fachada (o triângulo) | *Cota de nível* |
| Documentação | **Imagem** (⇧G) | a imagem (JPG, PNG, WEBP...) na planta, no corte, na fachada e na prancha: recortar, escalar, girar | *Imagens, tramas de imagem e texturas 3D* |
| Projeto | **Tramas de imagem…** | a biblioteca das imagens que se repetem: tramas e texturas 3D, a pasta TEXTURAS | *Imagens, tramas de imagem e texturas 3D* |
| Acabamentos e tramas de imagem | aba **Tramas de imagem**: **Nova**, **Do computador…**, **Renomear**, **Apagar** | uma janela só com as duas abas; renomeia qualquer trama, também as do programa | *Imagens, tramas de imagem e texturas 3D* |
| Ponto de Vista | **Perspectiva** (⇧K) | põe a câmera do 3D pela planta | *Vista 3D* |
| Painel do 3D | **Olho azul** da perspectiva / **também no Mapa de Vistas** | salva a perspectiva no Mapa de Vistas, com as Definições de Vista (layers, sobreposição, Estilo 3D) | *A perspectiva no Mapa de Vistas* |
| 3D | **Caminhar** (painel do 3D) | entra na casa: duplo clique no piso, arrastar olha em volta, W/S anda | *Vista 3D* |
| Documentação | **Medir** (⇧M) | a distância entre dois pontos | *Medir distância* |
| SKETCH | **Selecionar** (Espaço), **Linha** (L), **Retângulo** (R), **Círculo** (C), **Push/Pull** (P), **Borracha** (E), **Mover** (M), **Rotacionar** (Q), **Balde** (B), **Fita métrica** (T), **Chanfro** (J), **Filete** (K), **Siga-me** (S), **Componente** (G), **Grupo** (Ctrl+G), **Órbita** (O), **Mão** (H), **Enquadrar** (F) | a modelagem livre do mobiliário, na aba SKETCH | *SKETCH* |

**Em cima do desenho, à direita:** **┄ Linha-guia** (põe uma guia), **👁** (mostra e esconde as guias) e
**✕** (apaga as guias da vista) — veja *Linhas-guia*.

**As abas, acima do desenho:** **Planta baixa**, **3D**, **SKETCH**e a **vista aberta** (o corte, a fachada, a
prancha...) — as outras se abrem pelo **Navegador**. Na planta, a lista **Vista automática / Planta baixa / Cobertura** escolhe como o
pavimento com telhado é visto (veja *Telhados*).

**A barra de baixo:** à esquerda, o estado (paredes, esquadrias, cortes, o osnap da vez e a posição do
cursor); logo depois da posição do cursor, as ferramentas da tela — a **Sobreposição** (veja *Sobreposição
Gráfica*), o **Rastreamento** (veja *Rastreamento e Referência*) e a **Escala**.

**A escala (na barra de baixo):** um seletor só, que vale para a vista aberta — na **planta** ele mostra e
muda a **escala da planta**; num **corte** ou numa **fachada** (e na documentação deles), a **escala dos cortes
e fachadas**. O nome ao lado diz qual é. Na **prancha** e no **3D** ele some: na folha, cada vista tem a sua
escala (na tabela *Vistas nesta folha*). Tramas "no papel" e os textos e tiques das cotas saem do mesmo
tamanho impresso em qualquer escala.

**O painel da direita:** *Selecionado* (só com a Infobox escondida — com ela à mostra, o selecionado se edita na
Infobox e no **⚙ Definições…**), *Ferramenta* (as opções da ferramenta ativa)
e *Projeto* — com **Manual**, **Informações do Projeto…**, **Acabamentos…**, **Tramas de imagem…**, **Quantitativos…**, a altura do
pavimento e as escalas. Cada um tem a sua seção neste manual.

### Templates: começar um projeto pelo seu padrão

O **template** é o seu ponto de partida — como o *.tpl* do Archicad: os pavimentos, as layers e combinações, os
estilos de cota, os acabamentos, as tramas de imagem, os blocos, as **Informações do Projeto**, as escalas, as
pranchas com o carimbo e as folhas de trabalho, prontos para cada projeto novo.

**Criar um template:**

1. Monte (ou abra) um projeto com tudo do jeito que você quer começar.
2. **Salvar como** → na janela, em **Template**, dê o **nome** (por exemplo *Residencial padrão*).
3. Marque **Levar o desenho junto** só se o template deve trazer paredes, lajes e cortes (por exemplo, um
   lote com o muro já desenhado). Desmarcado, vão só as configurações.
4. **Salvar como template**: o arquivo vai para a pasta **Documentos\ARKITETUS\TEMPLATES** (no programa instalado). O projeto
   aberto continua o mesmo.
5. Ou **📁 Salvar o template em…**: a janela de salvar do Windows abre e você escolhe a **pasta** e o **nome**
   do arquivo (um pen drive, a pasta do escritório na rede, o OneDrive...). Para começar um projeto por ele:
   **Novo** → **Escolher um arquivo de template…**.

**Começar por um template:**

1. **Novo** → a janela mostra **Projeto em branco** e os templates da pasta.
2. Clique no template. O projeto novo nasce como uma **cópia** dele — o template não muda.
3. O projeto ainda não tem arquivo: o **Salvar** pergunta onde gravar.

> [!DICA]
> **Escolher um arquivo de template…** abre um template guardado em qualquer pasta (um `.arkt`
> recebido de um colega, por exemplo). **Abrir a pasta TEMPLATES** mostra a pasta no Windows, para copiar,
> renomear ou apagar templates.

## Desenhar com precisão

Osnap, medidas digitadas, ortogonal, polar e linhas-guia: o cursor vai exatamente onde você quer.

### Osnap (os pontos que atraem o cursor)

O menu **Osnap ▾**, no topo, liga e desliga cada tipo de ponto:

| Ponto | O que atrai |
|---|---|
| **Endpoint** | as pontas e os cantos: das paredes (o eixo e os **cantos das faces**: a quina, o canto de dentro, o encontro em L e em T, a ponta solta, o batente), linhas, polilinhas, lajes, coberturas, pilares, vigas (o eixo e os cantos), escadas, guarda-corpos, grelhas, zonas desenhadas, tramas, objetos da biblioteca peça por peça, imagens, o ponto do texto e o desenho gerado no corte |
| **Midpoint** | o meio de cada trecho |
| **Centro** | o centro do círculo, da elipse, do arco e da parede curva |
| **Perpendicular** | o pé da perpendicular a partir do ponto anterior |
| **Nearest** | qualquer ponto em cima de uma linha ou de uma face |
| **Interseção** | o cruzamento de duas linhas perto do cursor: face com face, linha com linha, os eixos da grelha, a face da viga, o lado da laje, o desenho da vista na prancha |

Perto de um desses pontos aparece a marca dele, e a faixa de baixo mostra o nome (*snap endpoint*, por
exemplo). A escolha fica guardada no computador. O osnap vale em **todos** os comandos que pedem pontos — medir, cotar,
desenhar, mover, copiar, rotacionar, espelhar, parede, escada, corte, texto — na planta, nos cortes, nas fachadas e nas
pranchas, sempre que o tipo de ponto estiver ligado no menu. Os **cantos das faces das paredes** atraem em todos eles
(desde 30/11/2026). Desenhando a **Parede pelo eixo** (ou esticando a ponta dela), a ponta do **eixo** de outra parede, quando
está ao alcance, ganha do canto da face: é ela que emenda as duas paredes. O **desenho 2D**, a **laje**, a **zona**, a
**trama** e a **cota** pegam também o meio e qualquer ponto da face. No **3D**, o **Medir** e as edições pegam a ponta e o
meio das arestas visíveis (paredes, lajes, objetos da biblioteca, mobiliário). No **Medir**, segurar **Alt** desliga o osnap
naquele clique.

**O que atrai** (desde 09/12/2026, pedido dele: "o osnap deve pegar em toda e qualquer situação"): além das paredes, lajes, coberturas, pilares, vigas, blocos e brocas, escadas, guarda-corpos, malhas, zonas, tramas, imagens, textos, grelhas, o lote e o desenho 2D, também **o pilar e a parede de outro pavimento que aparecem cortados na planta** (o pilar do Térreo com a Base em −30 cm na planta da Fundação, a parede que sobe), **as cotas** (a linha de cota e as chamadas; com a ferramenta Cota, elas ficam com o alinhamento de sempre), **os rótulos** (a ponta, o joelho e a seta), **a cota de nível** e **o mobiliário do SKETCH** na planta. Com o **Rastreamento e Referência**, o pavimento de referência atrai também.

**Em cima de um ponto, vale ele:** dentro do raio, a ponta ganha do meio e do centro (a prioridade de sempre); mas com o mouse **em cima** de outro ponto (o meio do lado do pilar, o centro) e a ponta escolhida bem mais longe, vale o que está sob o mouse, como no AutoCAD. A ponta do eixo da parede continua ganhando do canto da face, para as paredes se emendarem.

### Selecionar o que está embaixo (Tab)

Quando um objeto está debaixo de outro — a laje de forro debaixo do telhado, uma parede debaixo de uma
cota —, o clique pega o de cima. Para chegar ao de baixo, como no Archicad:

1. Pare o mouse sobre o lugar.
2. Aperte **Tab**. O próximo objeto embaixo do cursor fica **destacado em rosa**, e a faixa do alto diz
   o que é ("Laje de forro (2 de 3)").
3. **Tab** de novo passa para o seguinte; **Shift+Tab** volta.
4. **Clique** para selecionar o destacado (com Shift, soma à seleção).

Mexer o mouse ou apertar Esc desiste. Funciona também enquanto se escolhem os objetos no Mover, Copiar,
Rotacionar e Espelhar.

**Com o mouse sobre a medida azul de uma porta ou janela**, o Tab faz outra coisa: abre aquele número
para você **digitar a distância** até a parede, sem precisar acertar o clique no texto. Só quando não há
medida nem cota sob o cursor é que ele passa a trocar de elemento.

### Pesquisar & Selecionar (Ctrl+F)

A paleta **Pesquisar & Selecionar** do Archicad: seleciona os elementos pelos **critérios** (o tipo, a layer, o pavimento, a
espessura, a altura, o nome, a ID, o Retângulo de Seleção), em vez de clicar um por um. Ela fica aberta por cima do desenho
enquanto você trabalha.

1. Abra por **Edição ▸ Pesquisar & Selecionar…**, pelo **Ctrl+F** ou pelo botão da lupa na barra de cima (ao lado do Refazer).
2. Em **Nome de Conjunto de Critérios**, escolha um pronto: **Todos os Elementos**, **Todos os Elementos 2D** (linhas, textos,
   cotas, tramas, imagens, rótulos, grelhas, cortes, elevações) ou **Todos os Elementos 3D** (paredes, portas e janelas, lajes,
   coberturas, pilares, vigas, escadas, guarda-corpos, zonas, malhas, objetos).
3. Ou monte a lista: a primeira linha é sempre o **Tipo de Elemento** (é / não é). Em **Adicionar…**, escolha mais um critério
   (Layer, Pavimento, ID do elemento, Nome, Espessura, Altura e, se houver o Retângulo de Seleção na planta, Retângulo de
   Seleção dentro/fora). Cada linha tem o operador (é, não é, contém, =, ≠, >, <) e o valor, na unidade do projeto.
4. Entre as linhas, **e** ou **ou**. O **e** junta mais forte, como na conta: *Parede e Térreo ou Laje* pega as paredes do
   Térreo e todas as lajes. **Remover** tira a linha escolhida (clique nela antes; a primeira fica).
5. **Copiar Definições**: selecione um elemento no desenho e clique — os valores das linhas passam a ser os dele (o tipo, a
   layer, a espessura...). Para achar *todas as paredes iguais a esta*: Adicionar ▸ Espessura, selecionar a parede, Copiar
   Definições.
6. Clique em **+** (Seleção) para **somar** à seleção o que atende aos critérios, ou em **−** para **tirar** da seleção. Embaixo,
   **Selecionados** (quantos estão selecionados) e **Editáveis** (quantos deles estão na vista aberta, em layer visível e
   desbloqueada).
7. **Guardar como…** guarda a lista com um nome, **no projeto** (vai junto no arquivo); **Renomear…** e **✕** mudam o nome ou
   apagam o conjunto guardado. Os três prontos não se mudam.

Como no Archicad, a pesquisa olha só a **vista aberta** (o pavimento da planta, a folha, o corte): o que está em **layer
oculta ou bloqueada** fica de fora. Depois da seleção vale tudo o que já valia: Mover, Copiar, Del, a janela Definições, trocar
a layer.

### Selecionar tudo de uma vez (Ctrl+A)

O **filtro de seleção** do Archicad: o **Ctrl+A** não pega tudo cegamente — pega o que faz sentido no
momento.

| Situação | O que o Ctrl+A pega |
|---|---|
| **Uma ferramenta ativa** | tudo do tipo dela: com **Parede**, todas as paredes; com **Esquadria**, todas as portas e janelas; com **Laje**, **Telhado**, **Zona**, **Cota**, **Texto**, **Trama** ou **Corte**, idem; com qualquer ferramenta de **Desenho 2D** (Linha, Polilinha, Retângulo, Círculo, Elipse, Arco), todo o desenho 2D |
| **Algo já selecionado** | os **semelhantes**: uma parede selecionada puxa todas as paredes; um círculo puxa todo o desenho 2D; parede + texto puxam os dois tipos |
| **Sem comando e sem seleção** | tudo o que dá para selecionar no pavimento |

O que está em **layer bloqueada ou oculta fica de fora** — é assim que se usa a layer para proteger o
que não se quer mexer. Na **prancha**, o Ctrl+A pega o desenho da folha (linhas, textos, tramas e
cotas), não as vistas.

Depois disso vale tudo o que já valia para uma seleção: **Mover**, **Copiar**, **Rotacionar**,
**Espelhar**, **Del**, trocar a layer, mudar a trama, a seringa.

### Janela de seleção

Sem comando (ou no Mover, Copiar, Rotacionar e Espelhar, enquanto escolhe os objetos), clique no vazio
e arraste:

- **para a direita** — janela **azul**, contorno contínuo: pega só o que estiver **inteiro dentro**
- **para a esquerda** — janela **verde**, tracejada: pega **tudo que ela tocar**

Com **Shift** a janela soma à seleção. Clicar no vazio sem arrastar limpa a seleção.

A janela vale igual **na prancha**: é assim que se pega de uma vez um selo importado de DXF, que entra
explodido em centenas de peças. (Até 18/09 ela não funcionava na folha — o programa montava o retângulo
supondo o Y da planta, que sobe, e no papel ele desce.)

### Cursor

Sobre a área de desenho o cursor é a cruz do AutoCAD: uma linha horizontal e uma vertical
atravessando a tela, com o quadradinho no centro.

- Nos comandos que **escolhem objetos** — Fillet, Trim, Extend, e Mover, Copiar, Rotacionar e
  Espelhar enquanto você seleciona — a cruz some e fica **só o quadradinho**: é o sinal de que há um
  comando esperando você clicar num objeto. Quando o comando passa a pedir pontos, a cruz volta.
- **Ímã nos grips**: ao chegar perto de um grip (os quadradinhos azuis do que está selecionado), o
  cursor **pula para o centro dele** e fica preso ali até você afastar o mouse. Clicando nesse momento,
  você pega o grip.

### Digitar medidas

Enquanto desenha uma parede ou move alguma coisa, **comece a digitar um número**: abre
uma caixa junto ao cursor. A **direção é a do mouse** (com o ortogonal ligado, só
direita, esquerda, cima ou baixo) e **Enter** confirma. Esc fecha a caixa sem aplicar.

A caixa tem também um campo de **ângulo**. Chegue a ele com **Tab**, ou digite direto no
formato do AutoCAD: `300<45` é 300 na unidade atual a 45°. Se você digitar só o ângulo, a
direção fica travada e o comprimento vem do mouse. O ângulo é **absoluto**: 0° aponta para
a direita e cresce no sentido anti-horário (90° é para cima, 180° para a esquerda).
A tecla **<** abre a caixa já no campo de ângulo.

### Ortogonal e polar

O programa **sempre abre** com o **ortogonal desligado** e o **polar ligado** (o que ficou da última vez não conta).

Com o **ortogonal** ligado, só direita, esquerda, cima e baixo. Desligado, entra o
**polar**: quando o mouse passa perto de um múltiplo do passo escolhido no topo (5°, 10°,
15°, 30°, 45° ou 90°), a linha gruda nesse ângulo e aparece um raio pontilhado verde com o
valor. Com os dois ligados, o ortogonal manda e o botão Polar fica apagado.

### Linhas guia

É a *linha guia* do Archicad. De cada ponta de parede saem três alinhamentos invisíveis: a
horizontal, a vertical e o prolongamento da própria parede. Quando o cursor chega perto de
um deles o ponto gruda ali e aparece uma **linha tracejada azul**, saindo de um anel na
ponta que serviu de referência. A faixa de baixo mostra `snap alinhamento`.

O caso que mais ajuda: você subiu pela esquerda, atravessou por cima e agora desce pela
direita. O ortogonal já prende a direção na vertical; a guia horizontal sai da ponta onde
a parede começou. O que gruda é o **cruzamento dos dois** — então a parede termina no
alinhamento exato e, ao virar para a esquerda, o encontro fecha perfeito.

Sem direção travada (ortogonal desligado, ou no primeiro ponto de uma parede), o ponto é
projetado na guia mais próxima; se duas guias transversais estiverem por perto, vale o
**cruzamento das duas** — é o jeito de acertar de primeira um canto que ainda não existe.
As guias também funcionam ao esticar uma ponta por **grip**.

O **osnap continua na frente**: perto de uma ponta de verdade, quem manda é o endpoint.
O botão **Guias** no topo (tecla **G**) desliga tudo isso, e a escolha fica guardada.

### Linhas-guia (as que você põe e ficam)

São as *linhas-guia* do Archicad: retas infinitas, **laranja e tracejadas**, que você coloca onde quiser e
que **atraem o cursor** enquanto desenha. Não confunda com as *Guias* acima (tecla G), que aparecem e somem
sozinhas. Funcionam na **planta** e nas **pranchas**.

**Criar:**

- Clique **┄ Linha-guia** na barra do canto de cima, à direita, do desenho. Passe o mouse sobre a **face**
  de uma parede, o **eixo** dela, o **lado** de uma linha, retângulo, laje, telhado ou zona — a prévia da guia
  aparece **alinhada a ele**, na direção dele (horizontal, vertical ou inclinada) — e clique. Longe de tudo,
  a guia sai **horizontal** passando pelo ponto (ou por uma ponta/meio do osnap); com **Shift**, **vertical**.
- Ou, como no Archicad, **arraste das abas laranja nas bordas do desenho**: a da esquerda traz uma guia
  vertical, a de cima uma horizontal. Soltando perto de uma face ou lado, ela se alinha a ele; soltando fora
  do desenho, desiste.
- Na **planta** e na **folha de trabalho**, a guia também trava nos **eixos da origem** (as setas X e Y do 0,0): perto do eixo X ela
  nasce horizontal exatamente em y = 0; perto do eixo Y, vertical em x = 0 — clicando com a ferramenta ou
  arrastando da aba. O ponto **0,0** também atrai o cursor, como uma ponta.
- **Na prancha**, a guia se alinha às **quatro bordas do papel**, à **moldura** (quando
  ligada), aos desenhos da folha, à **moldura das vistas** e às **faces das paredes dentro das
  vistas** — é o jeito de alinhar duas plantas lado a lado e de desenhar em cima da borda da folha.

**Usar:** com qualquer ferramenta (parede, linha, cota, laje…), o cursor gruda na guia, no **cruzamento de
duas guias** e no cruzamento de uma guia com uma face ou lado (marca de cruzamento no ponto).

**Mover e copiar pela alça** (como no Archicad, e **sem precisar de comando nenhum**):

1. **Passe o cursor sobre a guia.** Em cima dela aparece uma **alça redonda com a cruz de mover**, e o
   cursor do mouse vira a cruz de arrastar. É o sinal de que ela está na mão.
2. **Aperte na alça e arraste.** A guia acompanha o mouse, sempre na direção dela, grudando nas faces
   e nos cantos pelo osnap. Sai uma linha com a **distância** andada, e a posição antiga fica marcada
   em laranja claro. Solte onde quiser.
3. Para a **medida exata**, aperte **Tab** no meio do arrasto: a caixa abre já com a distância andada,
   selecionada — **Enter** confirma, ou digite outro valor e **Enter**.
4. Para **copiar** em vez de mover, dê **um toque no Ctrl** durante o arrasto (a faixa do alto passa a
   dizer *Copiando* e a medida fica verde). Depois do Ctrl, o **Tab** digita a distância da cópia:
   a guia original fica onde estava e a paralela nasce à distância pedida.
5. **Esc** no meio do arrasto devolve a guia para onde ela estava. Soltar parado, sem arrastar, não faz
   nada.

A alça só aparece quando não há comando ligado e quando o cursor não está em cima de um **grip** ou de
uma **medida azul** — quem está selecionado continua tendo a preferência.

**Copiar por uma distância, sem arrastar:** pare o mouse sobre uma guia e **comece a digitar o número**.
A caixa de distância abre sozinha:

- **Enter** cria uma **paralela** àquela distância, **do lado em que o mouse está** — passe o mouse do
  outro lado da guia antes de digitar e a paralela sai para lá;
- **Shift+Enter** **move a própria guia** aquela distância, em vez de copiar;
- **Esc** desiste.

Com a ferramenta **┄ Linha-guia** ligada vale o mesmo, com uma diferença: ali o **clique** em cima de
uma guia **apaga** ela (é o jeito de limpar), e o arrasto continua movendo.

É assim que se marcam os eixos de um alinhamento: ponha a primeira guia numa face, digite `300` e
Enter, e a paralela nasce a 30 cm. A distância segue a **unidade** do topo (cm, m ou mm).

**Mostrar, esconder e apagar:**

- **👁** mostra ou esconde as guias. Escondidas, elas **não atraem** o cursor. A escolha fica guardada.
- Com a ferramenta **┄ Linha-guia** ligada, passe o mouse sobre uma guia (ela fica vermelha) e **clique para
  apagá-la**.
- **✕** apaga **todas** as guias da vista. **Ctrl+Z** desfaz qualquer um desses.

Cada pavimento tem as suas guias e cada prancha as dela; elas são salvas com o projeto e **não saem** na
impressão, no PDF nem no SVG.

### Unidade

A unidade é escolhida no topo (**cm**, **m** ou **mm**) e vale para tudo que se digita e
tudo que se mostra. Vírgula decimal funciona: `2,5` em metros vira 2500 mm. Por dentro o
programa guarda sempre milímetro.

### Unidades do projeto (trabalho e cotas)

Como as *Unidades de Trabalho* e as *Unidades das Cotas* do Archicad. No painel **Projeto**, clique **Unidades…**:

- **Unidades de trabalho** — para desenhar e digitar (a régua, o cursor, os campos do painel e a medida ao
  vivo): a **unidade** (m, cm ou mm — é o mesmo seletor do topo) e as **casas decimais** (0 a 4; *automático*
  é o de antes: mm sem casas, cm com 1, m com 3, sem os zeros do fim). Com um número escolhido, os valores
  saem sempre com aquelas casas (285,350).
- **Unidades das cotas** — o valor escrito nas cotas da planta, dos cortes e das fachadas, na tela, na
  prancha, no PDF e no **DXF** (a cota do AutoCAD mede na mesma unidade, com as mesmas casas): a **unidade**
  (m, cm ou mm) e as **casas decimais** (0 a 4). O padrão é **metro com 2 casas** (2,85).

**Passo a passo — cotas em centímetros com uma casa:** Projeto → **Unidades…** → em *Unidades das cotas*,
Unidade **centímetro** e Casas decimais **1**. A cota de 2,8535 m passa a **285,4**. **Voltar ao padrão**
desfaz; **Ctrl+Z** também. A escolha fica **no projeto** (vai junto no arquivo).

### Medir distância

**⇧M** (ou o botão **Medir**, em Documentação) mede a distância entre dois pontos — sem deixar nada no
projeto.
1. Clique o **primeiro ponto** e o **segundo**. O **osnap** atrai para cantos, meios e bordas de paredes,
   lajes, linhas, o desenho do corte... Com **Alt** apertado, o ponto é onde o mouse está (sem osnap). O
   ortogonal não prende a régua.
2. A régua fica na tela, com a **distância**, o **ΔX** e o **ΔY** (na vista, o **ΔZ**, a diferença de
   altura) e o **ângulo**. O aviso embaixo repete os números.
3. O próximo clique começa uma medida nova. **Esc** apaga a régua.

Vale na planta, no corte, na fachada e na prancha. Na **vista 3D**, é o botão **Medir distância** do painel
(veja em Vista 3D).

## Editar

Mover, copiar, girar, espelhar, esticar e aparar — pelos grips e com o alinhamento do Shift.

### Mover

- **Parede**: as paredes que encostam nela acompanham — a sala aumenta ou diminui em vez de a parede se soltar.
  Para deslocar **só** a parede, use o **Mover (✥)** da paletinha do grip dela (abaixo).
- **Porta e janela**: deslizam ao longo da parede. Arrastadas com o mouse para cima de
  outra parede, **mudam de parede**. Com distância digitada, só deslizam.
- **Corte**: a linha inteira se desloca.
- **Imagem**: anda inteira, na planta e na prancha (o logotipo do selo também); a **cota de nível**, o **guarda-corpo livre** e o **lote**, idem.

### Alinhar com o Shift (como no Archicad)

Para deixar uma coisa **alinhada** com outra sem medir: segure o **Shift** enquanto move, copia, puxa um grip
ou desenha — vale para qualquer elemento, 2D ou 3D.

1. Comece o movimento normalmente: **M** (ou Copiar, ou pegue um **grip**), clique o **ponto base** e leve o
   mouse na **direção** em que o objeto deve andar (para a direita, por exemplo).
2. **Segure o Shift.** A direção trava — aparece uma **linha laranja tracejada** passando pela origem —, e o
   objeto só anda nessa linha (como um *ortho* na direção escolhida; ela gruda no ângulo do polar mais perto,
   ou na direção da parede, no grip).
3. Com o Shift segurado, **leve o mouse até um ponto de outro elemento** — a ponta de uma parede, o canto de
   uma laje, o meio de uma linha (o osnap marca). O destino é a **projeção desse ponto na linha travada**: uma
   linha pontilhada liga o ponto ao destino. O objeto fica **alinhado** com ele.
4. **Clique** (ainda com o Shift) para confirmar. Soltou o Shift antes, a trava sai e tudo volta ao normal.

Exemplo: mover uma parede para a direita até ficar alinhada com a ponta de outra parede lá em cima — M, ponto
base, mouse para a direita, Shift, mouse na ponta da outra parede, clique. A barra de baixo mostra
*alinhado (Shift)* enquanto a trava está valendo.

### Grips

![Uma parede selecionada: os grips azuis no desenho e as propriedades dela no painel da direita.](manual/parede-selecionada.jpg?v=590f8240)

Selecione uma parede e aparecem três quadradinhos azuis: as duas **pontas** e o **meio** — na **linha de referência** dela (o eixo, ou a face pela qual ela foi desenhada; veja *Parede pela face*).
Passando o mouse sobre um deles ele fica rosa; pegando, fica vermelho.

- **Grip da ponta** — estica a parede. Arraste e solte, ou clique, solte e clique o destino.
  Osnap, ortogonal e polar funcionam a partir da ponta que fica parada.
  - Perto da **direção em que a parede foi desenhada**, a ponta gruda nela (aparece o raio
    "direção da parede"). Isso vale **mesmo com o ortogonal ligado**, para não entortar
    uma parede inclinada.
  - Segurando **Ctrl**, a ponta fica travada nessa direção, esteja o mouse onde estiver.
  - **Digitar** um número dá o **novo comprimento** da parede. Com **+50** ou **-50**, soma ou
    subtrai do comprimento atual, mantendo a direção.
- **Grip do meio** — move a parede inteira (e as outras que estiverem selecionadas).

A parede que divide a ponta arrastada vai junto e o canto continua fechado — o que pode inclinar essa outra parede.
Portas e janelas ficam à mesma distância da ponta que não se move.

**Na paletinha do grip do meio da parede:** **Deslocar aresta** leva junto as paredes ligadas (o canto continua fechado); o
**Mover (✥)** leva só a parede (e o que estiver selecionado), e as ligadas ficam onde estavam. Por isso a antiga caixa *Ao mover ou
esticar uma parede, levar junto as paredes ligadas a ela* saiu do painel (11/11): a escolha está na paletinha.

### Mover e copiar por qualquer grip — como no Archicad

Todo elemento selecionado (parede, laje, cobertura, viga, escada, corte, cota, texto, linha, círculo...)
pode ser **movido** — e **copiado** — pelo grip, sem trocar de ferramenta.

**Passo a passo:**
1. Selecione o elemento (ou vários) e clique num **grip** dele: abre a **paletinha** ao lado do grip.
2. Clique no botão **Mover** (as quatro setas). Nos grips que antes não tinham paletinha (a ponta da
   parede, o canto da linha, o centro do círculo, o texto, a cota...), o primeiro botão, **Editar**, é o
   de sempre (esticar a ponta, mover o canto...) e já vem marcado.
3. Leve o cursor: o elemento inteiro (a seleção toda) anda junto, com o osnap, o ortogonal e as guias.
4. Para **copiar**, dê **um toque no Ctrl**: aparece um **+** ao lado do cursor. Outro toque no Ctrl (ou o
   **Esc**) desliga a cópia e volta a mover.
5. Clique no lugar: move (ou deixa a cópia ali, com o original no lugar). Um segundo **Esc** desiste de tudo;
   **Ctrl+Z** desfaz.

Na **escada**, o botão Mover que ela já tinha faz o mesmo (e a cópia leva os guarda-corpos dela).

### Apagar um canto (laje, cobertura, malha, zona, trama, lote, polilinha)

Como no Archicad, não há botão de apagar canto: **arraste o canto para cima do canto vizinho**.

1. Selecione a laje (ou a cobertura, a malha, a zona desenhada, a trama, o lote, a polilinha).
2. Pegue o **ponto quente do canto** que vai sair (clique nele, ou segure e arraste).
3. Leve-o até o **canto ao lado** (o de antes ou o de depois no contorno): o osnap gruda nele, mesmo com o
   Ortogonal ou o Polar ligados, e a prévia já mostra o contorno sem o canto.
4. Clique (ou solte): o canto arrastado **some**, e as duas arestas dele viram uma só.

O lado que fica guarda as definições dele (na cobertura: o beiral e o oitão). Um contorno com **3 cantos**
não perde canto (ficaria sem área), e a polilinha aberta fica com 2 pontos no mínimo. Solto em qualquer outro
lugar, o canto só muda de lugar, como antes. **Ctrl+Z** traz o canto de volta.

**O menor contorno** (17/12/2026): a laje, a trama, a zona, a cobertura e os outros contornos aceitam até **0,01 m²** (10 × 10 cm) ao puxar
os cantos ou ao fechar o desenho; abaixo disso aparece *O contorno ficaria sem área.* (antes o limite era 0,1 m²).

### A paleta da aresta (criar vértice, curvar) — como no Archicad

Na **laje** e na **cobertura**, a paletinha abre também no grip de **canto**, com o botão do **furo** (veja
Lajes e Telhados).


Pegue o **grip do meio de um lado** — de uma linha, de uma polilinha, de uma parede, de uma laje, de
uma cobertura ou de uma zona — e aparece ao lado dele uma **paletinha com três botões**:

| Botão | O que faz |
|---|---|
| **↑ Mover a aresta** | o de sempre: o lado anda inteiro, levando os dois cantos (na parede, move a parede) |
| **∧ Inserir vértice** | a aresta vira **duas**: o vértice novo vai para onde você clicar. A linha vira polilinha; a **parede vira duas paredes**, juntas no ponto |
| **⌒ Curvar a aresta** | a aresta vira um **arco** que passa pelas duas pontas e pelo ponto que você clicar |

O modo começa em **Mover** — quem não abrir a paleta continua desenhando como antes — e o **último
escolhido fica guardado** para a próxima vez, como no Archicad. A prévia mostra o V ou o arco enquanto
você move o mouse; **Esc** desiste.

**Na parede, inserir vértice parte a parede em duas.** A parede nova herda espessura, altura, trama,
prioridade e acabamentos, e cada **porta ou janela** fica no pedaço em que o **centro** dela caiu (as
que não couberem mais são removidas, com aviso). Se a parede era **curva** e você soltar o vértice
**em cima do arco**, os dois pedaços continuam curvos; tirando o vértice do arco, os dois saem retos.

**Curvar vale na laje e na zona também.** A laje com uma aresta curva sai curva na planta, no corte e
na fachada, e a **área** do painel já conta a barriga do arco. Na **cobertura** o botão fica desligado:
o beiral, o oitão e o caimento de cada água são medidos lado a lado, no polígono reto.

**A trama e a zona seguem o arco.** Aplicando uma trama ou uma zona dentro de um retângulo (ou de uma
polilinha, ou de uma laje) que tenha uma **aresta curva**, o preenchimento e a área vão **até o arco** —
não param na corda.

### Copiar, rotacionar e espelhar

Valem para **qualquer coisa**: parede, porta, janela, linha de corte e objeto 2D, juntos na mesma
seleção. Há dois jeitos de escolher o que vai ser transformado:

- **Selecione antes** e chame o comando: ele vai direto para os pontos.
- **Chame o comando sem nada selecionado** (vale também para o **Mover**): clique nos objetos, um por
  um — cada clique **soma** à seleção, **Shift**+clique tira, e a janela também soma. Quando terminar,
  clique com o **botão direito** (ou aperte **Enter**). Botão direito sem nada selecionado encerra o
  comando; **Esc** desiste.

Depois:

- **Copiar** (V) — clique o **ponto base** e o **destino**. O comando **continua ativo**: cada
  clique novo deixa mais uma cópia, como no AutoCAD. A distância pode ser digitada. **Esc** encerra.
- **Rotacionar** (R) — como no Archicad, em **três pontos**: o **centro do giro** (1), o **braço de
  referência** (2) e **para onde o braço vai** (3). No centro aparece o **transferidor**; o braço de
  referência fica cheio, o novo tracejado, e o **ângulo** aparece ao lado do cursor.

  **Passo a passo — girar 30°:**
  1. Selecione o que vai girar (ou aperte **R**, clique nos objetos e **Enter**).
  2. Clique o **centro** (1) — um canto do objeto, por exemplo (o osnap pega).
  3. Clique o **segundo ponto** (2) — o canto oposto, a ponta de uma linha, qualquer ponto: ele é o braço.
  4. Digite **30** e **Enter** — o giro é a partir do braço (positivo = anti-horário). Ou clique o destino (3).

  **Passo a passo — alinhar um lado com uma linha (ou com a aresta de uma laje, a face de uma parede):**
  1. Leve um canto do objeto até a ponta da linha (Mover).
  2. **Rotacionar**: clique esse canto (1), depois o **outro canto do mesmo lado** (2).
  3. Clique **qualquer ponto da linha** (3) — a ponta dela ou o meio, o osnap pega: o lado fica alinhado.

  **Esc** volta um passo (do destino para o braço). Com o **ortogonal** ligado, o destino anda de 90 em
  90°; desligue (**O**) para alinhar com uma linha inclinada.
- **Espelhar** (L) — clique os **dois pontos do eixo**. O eixo aparece tracejado atravessando a tela,
  e o ortogonal e as linhas guia ajudam a deixá-lo exatamente na vertical ou na horizontal.
  Por padrão o original **fica no lugar** e nasce a imagem espelhada; a caixa *Ao espelhar, manter o
  original no lugar* desliga isso.

Copiar uma **parede leva junto as portas e janelas dela**, na mesma posição. Espelhar **inverte o
lado de abertura** das portas e o lado para onde o corte olha — sem isso a porta espelhada abriria
para o lado errado. Uma esquadria selecionada **sem** a parede procura uma parede nova embaixo do
destino; se não achar nenhuma, o programa avisa.

### Copiar da planta para o corte (Ctrl+C e Ctrl+V)

O **desenho 2D**, o **texto**, a **trama** e a **imagem** são os mesmos em qualquer tela do programa, então podem
viajar entre elas: da planta para um corte, de um corte para o outro, da planta para a prancha, de uma prancha
para outra.

1. Selecione o que quer levar (na planta, no corte ou na folha) e aperte **Ctrl+C**. A faixa confirma
   quantos desenhos foram copiados e de onde.
2. Abra a outra vista — a aba do corte, da fachada ou da prancha.
3. **Ctrl+V**. O desenho entra **já selecionado**: use **Mover (M)** para levar ao lugar exato.

A cópia fica guardada enquanto o programa estiver aberto, e pode ser colada **quantas vezes** você
quiser, em quantas vistas quiser. Ao atravessar entre o modelo (planta e cortes) e a **folha da
prancha**, o desenho é **virado automaticamente**, porque a folha mede de cima para baixo e o modelo de
baixo para cima — assim ele chega na folha do mesmo jeito que estava na planta (o texto continua no mesmo
ângulo; a imagem, de cabeça para cima, com o mesmo recorte). A faixa avisa quando isso acontece.

**Parede, esquadria e cota não viajam**: elas pertencem ao modelo do prédio (têm altura, pavimento, uma
parede hospedeira) e não fazem sentido soltas dentro de um corte. Para essas, use **Mover** e
**Copiar** normais, dentro da mesma vista, ou *levar para outro pavimento*.

### Fillet, Trim e Extend

Funcionam como no AutoCAD, sobre o **eixo** das paredes, e **valem também para as linhas e
polilinhas 2D** — no Trim e no Extend, o que corta (ou o que barra) é qualquer coisa do desenho:
outra linha, um círculo, um arco ou o eixo de uma parede.

- **Fillet** fecha um canto aberto ou limpa um cruzamento. Em cada parede fica o trecho
  onde você clicou; a outra ponta vai até o encontro dos eixos. As duas passam a dividir
  a mesma ponta e o canto sai em L com acabamento. Paredes paralelas são recusadas.
  Com **raio**, o canto vira **curva** (veja *Fillet com raio: boleado e chanfro*, logo abaixo).
  - **Duas vigas** (02/12/2026): **F**, clique numa viga e depois na outra (ou selecione as duas antes e tecle **F**: o canto sai na hora, sem a janela do raio): os
    eixos vão até o cruzamento, fica o trecho clicado de cada uma e o **canto fica cheio** (cada viga avança meia largura da
    outra, como quando as duas são desenhadas no mesmo canto). Na viga o canto é sempre vivo. Sobre uma parede, o clique
    pega a parede; a viga ganha quando o primeiro clique já foi numa viga, quando ela está selecionada ou fora da parede.
  - **No 3D**, o ponto quente da viga selecionada fica na altura marcada no **Preso ao cursor** (topo, meio ou base).
- **Extend** estende a ponta mais próxima do clique, na própria direção da parede, até a
  primeira parede da frente, formando um T — **ou até a primeira linha do desenho 2D** que estiver no
  caminho (o limite do terreno, um eixo, o alinhamento da fachada): a parede para exatamente em cima
  dela. Se a outra parede tem a **mesma trama**, a ponta vai
  até o eixo dela e as duas se fundem; se tem **trama diferente** (um muro chegando na
  alvenaria), a ponta **para na face** da outra. **A parede mais larga que o resto da outra** (desde 04/12/2026: a ponta passaria da ponta da outra, como a parede de 70 cm encostada perto de um canto) **para na face**, mesmo com a mesma trama: no eixo, ela entraria no canto da vizinha. A parede que termina na face de outra também não é mais esticada até o eixo nesse caso, na planta e no 3D. Se a ponta já encosta numa parede, a extensão
  passa dela e vai até a próxima. A prévia aparece tracejada em verde.
- **Trim** remove o trecho clicado até o cruzamento mais próximo de cada lado. Se o trecho estiver
  no **meio**, a parede (ou a linha) vira duas. Num **contorno fechado** o corte abre o contorno:
  ele vira um caminho que dá a volta pelo outro lado. Passando o mouse, o trecho que vai sair
  aparece tracejado em vermelho antes do clique.

Esquadrias que ficariam fora da parede são removidas, e o programa avisa quantas.

**Trim com a linha-guia (cortar a parede como no Archicad)**: as **linhas-guia** também cortam paredes.
1. Ponha uma linha-guia onde a parede deve terminar (botão **Linha-guia**, ou arrastando da aba da borda).
2. **T** (Trim) e clique no trecho da parede que deve **sair**: ele sai até a guia (ou até a outra parede
   que atravessa, o que estiver mais perto).
3. **Shift+clique** não tira nada: **divide** a parede em duas exatamente na guia (ou na parede) mais perto
   do clique — cada pedaço fica com as esquadrias que estão nele.

### Dividir (⇧D): partir uma parede, uma laje ou uma linha 2D em dois pedaços

**Para que serve.** Uma parede, uma laje ou uma linha de desenho que precisa virar **duas**, sem perder nada. Por exemplo:
- uma laje que vai ter dois acabamentos de piso;
- a parte de uma laje em balanço que vai ter outra espessura;
- uma parede que muda de altura ou de trama no meio;
- uma parede da qual se vai apagar só um lado.

É o comando *Dividir* do Archicad.

**Onde está.** Botão **Dividir**, no grupo **Edição** (na coluna da esquerda), ou a tecla **⇧D** (Shift + D).
Funciona na **planta** e também na **prancha** e no **leiaute mestre** (aí, nas linhas 2D da folha: veja
*Dividir, Offset e Stretch na prancha*).

**A linha 2D também se divide** (linha, polilinha e retângulo): clique nela e depois na linha que a atravessa.
Ela vira dois pedaços no ponto do cruzamento (a polilinha fechada e o retângulo viram duas polilinhas abertas).
O arco e o trecho curvo da polilinha ainda não se partem.

**O que corta.** Uma **linha que atravesse o elemento**:
- uma **linha-guia** — a laranja tracejada, do botão *┄ Linha-guia* (veja *Linhas-guia*); ou
- uma **linha 2D** — linha, polilinha ou um lado de retângulo (arco e círculo não servem).

A linha vale pela **reta inteira**: basta ela estar na posição e na direção certas; não precisa atravessar a
laje de borda a borda.

**Passo a passo — dividir uma laje em duas:**
1. Desenhe a linha onde a laje vai se partir: **⇧L**, dois cliques (com o osnap, por exemplo nos meios de
   duas bordas) e **Esc**. Ou ponha uma linha-guia ali.
2. Aperte **⇧D**. A faixa do alto diz: *Dividir: clique na parede ou na laje que vai ser partida*.
3. Clique **dentro da laje** (numa parede, no corpo dela). Ela fica azul, e a faixa passa a dizer:
   *clique na linha-guia ou na linha 2D que atravessa o elemento*.
4. Leve o mouse até a linha: ela aparece **tracejada em laranja**, de ponta a ponta da tela — é por ali que
   o elemento vai se partir.
5. **Clique na linha.** O aviso confirma: *Dividido em dois pela linha.* Agora são duas lajes.
6. O comando continua ligado, pronto para a próxima; **Esc** sai.

Para conferir, aperte **Esc** e clique em cada lado: cada pedaço se seleciona sozinho, com o painel dele.

**Várias de uma vez.** Selecione antes (Shift+clique, ou a janela de seleção) todas as paredes e lajes que a
mesma linha atravessa e aperte **⇧D**. O comando pula o passo 3, a faixa diz *os N elementos*, e um clique
na linha parte todos.

**O que acontece com cada coisa:**

| Elemento | Depois de dividir |
|---|---|
| Parede | vira duas, exatamente onde a linha cruza o **eixo** dela; as duas continuam ligadas no ponto. Espessura, altura, trama, layer, acabamentos e prioridade iguais nas duas |
| Portas e janelas | ficam no pedaço em que estão |
| Furos da parede | cada um vai para o pedaço em que está |
| Laje | vira dois pedaços (ou mais, se a linha cruzar uma laje em L ou em U mais de uma vez), com a mesma espessura, posição, trama, acabamentos e trama de superfície |
| Arestas vivas e bordas da laje | ficam nos lados que já as tinham; o lado novo (o do corte) nasce tracejado — clique na bolinha dele para deixá-lo vivo |
| Furos e recortes da laje | cada um vai para o pedaço que ele toca |
| Cotas e zonas | as presas às paredes se refazem sozinhas |

**Desfazer.** Um **Ctrl+Z** desfaz a divisão inteira (todos os elementos de uma vez).

**Quando não funciona — e o que fazer:**
- *"Esta linha não atravessa o elemento escolhido."* — a reta da linha não cruza aquela parede ou laje. Na
  parede, a linha precisa **cruzar o eixo** dela, não correr ao lado.
- *"Clique numa linha-guia ou numa linha 2D que atravesse o elemento."* — o clique não pegou nenhuma linha:
  aproxime o mouse até a linha ficar laranja e clique.
- A linha-guia não é pega? Ela precisa estar **visível** (o botão 👁 ligado).
- **Parede curva** e **telhado** ainda não se dividem.

**Dividir × Trim.** O **Trim** (T) **apaga** o trecho clicado até o que o corta; o **Dividir** não apaga
nada. Para partir uma **parede** no cruzamento com outra parede ou com uma linha-guia, também dá para usar o
**Shift+clique no Trim** (acima). O Dividir faz isso e mais: com **linha 2D** também, e também na **laje**.

### Stretch: esticar por janela (e subir uma fachada inteira)

Tecla **⇧S** (ou o botão **Stretch**, em Edição). É o *stretch* do AutoCAD: uma **janela** diz quais
**pontas** andam. O que fica fora da janela não se mexe — e é por isso que a parede **estica** em vez
de andar inteira.

1. No painel, escolha o **alcance da janela**: *fina* (só este pavimento) ou *grossa* (**todos os
   pavimentos**, os de baixo e os de cima). A janela grossa aparece na tela com o **traço dobrado**,
   para você ver o alcance.
2. Clique os **dois cantos da janela**, em volta das pontas que devem andar. A faixa do alto diz
   quantos elementos ela pegou.
3. Clique o **ponto base** — normalmente o canto que você está empurrando.
4. Clique **para onde** ele vai, ou **digite a distância** (o ortogonal e o osnap valem aqui). Enquanto
   você move o mouse, o desenho já aparece esticado.

**Esc** volta uma etapa por vez (do destino para o ponto base, do ponto base para a janela); **Ctrl+Z**
desfaz tudo de uma vez, inclusive nos pavimentos de cima.

**O que estica:**

| Elemento | Como |
|---|---|
| **Parede** | cada ponta dentro da janela anda; com as duas dentro, ela anda inteira. **Portas e janelas ficam no lugar** (a medida delas é remedida sozinha); se a parede ficar curta demais, a esquadria sai e o programa avisa |
| **Paredes ligadas** | o canto que as une é um ponto só: as duas vão juntas. A vizinha que tem **uma** ponta dentro **inclina** — é o que o AutoCAD faz |
| **Desenho 2D** | vértice a vértice na linha, na polilinha e no retângulo; **círculo, elipse, arco e bloco** andam inteiros quando o **centro** está dentro |
| **Laje, telhado e zona desenhada** | os vértices de dentro (o telhado se refaz do perímetro novo) |
| **Linha de corte, texto e carimbo da zona** | o ponto, quando está dentro |
| **Cotas** | as presas a paredes e esquadrias se refazem sozinhas; o ponto solto anda se estiver dentro |
| **Imagem** | anda inteira quando está **toda dentro** da janela (o logotipo do selo, na prancha e no leiaute mestre) |
| **Trama** | a desenhada: vértice a vértice (o contorno e os furos), como a laje; toda dentro, anda inteira com o padrão. A trama de ambiente e a presa a um contorno se refazem pelo que esticou |
| **Furos da laje e da cobertura, cota de nível, guarda-corpo livre e lote** | os vértices (ou o ponto) de dentro |
| **Vista na prancha** | anda inteira quando a moldura está **toda dentro** da janela |

**Para que serve a janela grossa:** você desenhou um prédio de três pavimentos e precisa puxar a
fachada dos fundos 40 cm para trás. Ponha a janela grossa em volta daquela parede, empurre 40 cm — e os
três pavimentos vão juntos, num comando só. **Não importa em qual pavimento você está**: a janela
grossa alcança os de baixo e os de cima, porque a prumada é a mesma parede. Com a janela fina, só o
pavimento em que você está se mexe.

### Offset: a paralela a uma distância

Tecla **⇧O** (ou o botão **Offset**, em Edição). É o *offset* do AutoCAD e o *deslocamento* do
Archicad: cria uma **paralela** a uma distância exata.

1. No painel da direita, digite a **Distância** (ela fica guardada para a próxima vez).
2. **Clique no elemento** que vai ganhar a paralela — uma parede ou qualquer desenho 2D.
3. **Clique do lado** para onde ela vai. Não precisa ser perto: o que importa é o lado. Enquanto você
   move o mouse, a paralela aparece em **verde tracejado**, com a medida ao lado.

O comando continua ativo para o próximo elemento; **Esc** solta o que foi escolhido e outro **Esc**
sai. Para **trocar a distância sem sair do comando**, é só **digitar o número** e dar Enter.

**O que sai de cada coisa:**

| Elemento | A paralela |
|---|---|
| **Parede** | outra parede, com a **mesma espessura, altura e trama** — sem as portas e janelas, que pertencem à original |
| **Linha e polilinha** | o mesmo caminho deslocado; os cantos se encontram no prolongamento dos lados, como no AutoCAD |
| **Retângulo e polilinha fechada** | **todos os lados juntos**: para dentro ela encolhe, para fora ela cresce |
| **Círculo e arco** | o mesmo centro, com o raio maior (por fora) ou menor (por dentro); o arco mantém os ângulos |
| **Elipse** | os dois semi-eixos crescem ou diminuem |
| **Trecho com canto boleado** | sai **concêntrico**: o arco mantém o centro e muda o raio |

A caixa **Deixar o original no lugar (copiar)** vem marcada, como no AutoCAD. Desmarcada, o comando
**move** o elemento em vez de copiar.

Se a distância for tão grande que a paralela se fecharia sobre si mesma — um retângulo de 3,00 m
encolhido 3,00 m, por exemplo —, o programa **avisa e não faz nada**, em vez de deixar um desenho
torto. **Ctrl+Z** desfaz qualquer paralela.

### Dividir, Offset e Stretch na prancha (e no leiaute mestre)

Na prancha e no leiaute mestre, **Dividir**, **Offset** e **Stretch** trabalham nas **linhas de desenho da
folha** (a moldura, o selo, as linhas que você desenhou nela). Antes, escolher um deles levava de volta para a
Planta baixa. A folha não tem pavimentos: o Stretch mexe só no desenho da folha (a janela grossa não vale aqui),
e nenhuma parede ou laje do projeto é tocada.

**Passo a passo — alongar uma linha do selo no leiaute mestre:**

1. No Navegador, aba **Livro de Leiautes**, dê **duplo clique** no leiaute mestre.
2. Escolha **Edição ▸ Stretch** (ou **⇧S**).
3. Clique os **dois cantos da janela** em volta da **ponta** da linha que vai andar (a outra ponta fica de fora).
4. Clique o **ponto base** (a ponta) e **para onde** ela vai, ou digite a distância. A linha estica; as pontas
   fora da janela ficam.

**Dividir uma linha da folha:** **Edição ▸ Dividir** (⇧D), clique na linha e depois na linha que a atravessa.
**Paralela a uma linha da folha:** **Edição ▸ Offset** (⇧O), digite a distância (em milímetros de papel, já
que a folha é o papel), clique na linha e do lado para onde vai. **Ctrl+Z** desfaz cada um.

### Fillet com raio: boleado e chanfro

Como o **Bolear/Chanfrar** do Archicad, vale para **paredes** e para **linhas 2D**.

**Pela ferramenta (F)**

1. Aperte **F** (ou o botão *Fillet*). No painel da direita escolha **Boleado (curva)** ou **Chanfro
   (reta)** e digite o **raio** (ou a **distância** do chanfro), por exemplo `300` para 3 m.
   **Raio 0** fecha o canto vivo, como sempre foi.
2. Clique a **primeira** parede e depois a **segunda**, cada uma **no trecho que deve ficar**. Com o
   mouse sobre a segunda, a prévia já mostra o resultado.

**Pela seleção (como no Archicad)**

1. Selecione as **duas paredes** do canto (clique e **Shift**+clique).
2. Aperte **F**: abre a janela **Bolear / Chanfrar**. Escolha *Boleado* ou *Chanfro*, digite o raio e
   **OK** (ou Enter). **Esc** ou *Cancelar* fecham sem mexer. Em cada parede fica o trecho mais comprido
   a partir do canto.

**O que acontece com as paredes**: as duas são aparadas nos pontos de tangência e entre elas nasce uma
**parede nova** com as propriedades da primeira (espessura, altura, trama, layer) — **curva** no boleado,
reta no chanfro. O raio é medido no **eixo** da parede: com 15 cm de espessura e raio de 3 m, a face de
dentro fica com 2,925 m e a de fora com 3,075 m. A sala continua fechada, então a zona, a trama do
ambiente e a laje pelo contorno acompanham a curva. Se o raio não couber (a curva passaria da ponta de
uma das paredes), o aviso diz o **maior raio que cabe** ali. Portas e janelas no trecho aparado saem,
com aviso.

**Linhas 2D**

- **Duas linhas** que se encontram: as pontas vão até a tangência e entra um **arco** (ou uma linha,
  no chanfro) — como o FILLET do AutoCAD. Vale também para a ponta de uma polilinha aberta.
- **Canto de polilinha ou retângulo**: clique os **dois lados do canto**. O retângulo continua **um
  objeto fechado**, agora com o canto curvo dentro dele (trama e zona por contorno continuam valendo).
- **Todos os cantos de uma vez**: marque *Polilinha e retângulo: todos os cantos num clique* e clique
  uma vez na polilinha. Pela seleção: selecione a polilinha e aperte **F** — a janela arredonda todos
  os cantos. Canto em que o raio não couber fica como estava, e o aviso conta quantos.
- O **grip do meio** de um trecho curvo muda a curvatura; o espelho mantém as curvas para o lado certo.

### O conta-gotas e a seringa substituem o Pincel

O Pincel saiu do programa. O conta-gotas e a seringa fazem o papel dele: veja *Captar e Aplicar Parâmetros*.

## Paredes e esquadrias

Paredes retas e curvas, encontros, altura e base; portas e janelas.

### Paredes compostas (camadas, como os Compostos do Archicad)

A parede **composta** é feita de **camadas** — por exemplo *reboco 3 cm + tijolo 9 cm + reboco 3 cm*. Na **planta**
e no **corte**, cada camada sai com a **trama** dela e a **linha** entre uma e outra; a espessura da parede é a
**soma** das camadas. A parede **básica** (a de sempre) tem uma trama só.

O programa já vem com quatro compostos: **Alvenaria 15** (reboco, tijolo 9 cm, reboco), **Alvenaria 20** (reboco,
bloco 14 cm, reboco), **Concreto 15** (reboco, concreto 10 cm, reboco) e **Drywall 10** (gesso, montante 75 mm,
gesso).

**Passo a passo — desenhar paredes compostas:**
1. Escolha a ferramenta **Parede** (P).
2. No painel (ou na **Infobox**), em **Estrutura das paredes novas**, escolha o composto. A **espessura** fica travada
   na soma das camadas.
3. Desenhe as paredes normalmente. A **linha de referência** (eixo, face externa, face interna) vale como sempre, e a
   **primeira camada** fica na **face de fora**.
4. Para voltar às paredes simples, escolha **Básica (uma trama)**.

**Passo a passo — mudar uma parede que já existe:**
1. Selecione a parede (ou várias).
2. No painel, em **Estrutura**, escolha o composto (ou **Básica**). A espessura muda para a soma das camadas,
   respeitando a linha de referência da parede.
3. **⇄ Inverter as camadas** passa a primeira camada para a outra face (o reboco externo diferente do interno, por
   exemplo).

**A janela Compostos** (**Opções ▸ Compostos…**, ou o botão **Compostos…** no painel da parede):
1. À esquerda, **Compostos do projeto**: os botões **Todos / Paredes / Lajes / Coberturas** filtram a lista. Cada item
   mostra a **tirinha** com as cores das camadas, o **nome** em negrito, a descrição embaixo e a linha *3 camadas · 15 cm
   · Paredes*. Clique num item para editá-lo; **＋ Novo** (já no uso do filtro), **Duplicar** e **Apagar** ficam embaixo.
2. À direita, o quadro **1 Composto**: o **nome**, **Usar em** (Paredes, Lajes, Coberturas — em que lista de Estrutura
   ele aparece) e **onde ele é usado** no projeto (ex.: *4 paredes, 1 laje*).
3. O quadro **2 Camadas**: o **corte do composto** desenhado com a **trama de verdade** de cada camada, na proporção
   (lado a lado na parede, com a *face de fora* à esquerda; empilhado na laje e na cobertura, com a de *cima* no
   alto), a **espessura total** e a **tabela**: o número, o nome da camada, a **espessura**, a **trama** (com a
   amostra) e a **cor**. **↑ ↓** mudam a ordem, **✕** tira a camada, **＋ Camada** põe mais uma. *Como funciona*
   explica as regras.
4. **OK** grava — e **todas as paredes** com aquele composto, em todos os pavimentos, mudam juntas (a espessura
   também). **Cancelar** (ou **Esc**) esquece o que foi mexido. Apagar um composto volta as paredes dele a básicas.

Os compostos ficam guardados no arquivo do projeto. A **seringa** (Ctrl + Alt + clique) passa o composto de uma parede para outra junto
com a espessura. Camadas da mesma trama se juntam no encontro de duas paredes; tramas diferentes ficam separadas
pela linha.

### O encontro das paredes compostas (como no Archicad)

Quando uma parede composta encontra outra (o **T** — a parede interna chegando na externa), o programa resolve o
encontro **camada por camada**, pela **prioridade** de cada uma — a mesma ideia da *prioridade de interseção* dos
materiais do Archicad:
- o **núcleo** (o tijolo, o bloco, o concreto) da parede que chega **atravessa o reboco** da outra e **encosta no núcleo**
  dela; tijolo com tijolo vira uma peça só, **sem linha** no encontro;
- o **reboco** (o acabamento) da parede que chega **para no reboco** da outra e se junta a ele;
- no **drywall**, o montante atravessa o reboco e para no tijolo; o gesso para no reboco;
- com **prioridades iguais** e materiais diferentes, quem perde é a parede que **termina dentro** da outra.

**A prioridade de cada camada** está na janela **Compostos**, na coluna **Prioridade**: *Automática* (a camada mais
grossa é o núcleo — alvenaria, ou concreto estrutural se a trama for de concreto; as outras são acabamento) ou uma das
escalas: **Concreto estrutural (800)**, **Alvenaria (400)**, **Madeira e telha (300)**, **Acabamento (100)**. Quanto
maior, mais a camada "passa" no encontro.

O encontro entre duas paredes **básicas** continua como sempre. Vale na tela, na prancha, no PDF e no DXF.

### Lajes e coberturas compostas

A **laje** e a **cobertura** também podem ser **compostas**, como a parede: a laje com *piso + contrapiso + concreto +
reboco*, a cobertura com *telha + madeiramento* ou a *telha sanduíche*. No **corte**, cada camada sai com a **trama**
dela e a **linha** entre uma e outra, **paralela à face de cima** (na água inclinada, as camadas acompanham a
inclinação). A **primeira** camada é a de **cima**. A espessura é a **soma** das camadas.

Já vêm prontos: **Laje 12** (piso, contrapiso, concreto 8 cm, reboco), **Laje 15** (contrapiso, concreto 12 cm,
reboco), **Cobertura — telha cerâmica e madeiramento** e **Cobertura — telha sanduíche 50 mm**.

**Passo a passo — uma laje (ou cobertura) que já existe:**
1. Selecione a laje (ou o telhado).
2. Na **Infobox** ou em **⚙ Definições…**, em **Estrutura**, escolha o composto. A **espessura** fica travada na soma
   das camadas; **Básica (uma trama)** volta ao de sempre.
3. Abra um **corte** que passe por ela: as camadas aparecem, a primeira em cima.

**Passo a passo — as lajes e coberturas novas:** escolha a ferramenta **Laje** (J) ou **Telhado** (K) e, nas
definições da ferramenta (Infobox ou duplo clique no ícone), escolha a **Estrutura**. Tudo o que for desenhado sai
composto.

**A janela Compostos** é a mesma das paredes. Cada composto tem **Usar em**: **Paredes**, **Lajes** e/ou
**Coberturas** — a lista da Estrutura de cada elemento mostra só os compostos daquele uso. Ao dar **OK**, as lajes e
coberturas de **todos os pavimentos** com aquele composto mudam juntas.

### Parede curva

A parede curva nasce do **boleado** e é **uma parede só**: um clique seleciona a curva inteira.

- **Painel**: *Raio no eixo* (digite outro raio; as pontas ficam onde estão) e o botão **Endireitar**,
  que tira a curva. O comprimento mostrado é o do arco.
- **Grip do meio**: fica na barriga do arco. Clique nele e clique outro ponto — o arco passa a ir de uma
  ponta à outra **passando por ali**. Para mover a parede inteira, use **Mover (M)**. Os grips das
  pontas esticam, como na parede reta, e levam junto as paredes ligadas.
- **Osnap**: ponta, **meio do arco**, perpendicular e nearest seguem a curva; desenhando por cima
  (2D, laje, zona), o meio das **faces** curvas também atrai. E o **centro do arco** — o ponto de onde
  o raio sai, **fora da parede** — entra no osnap como *Centro*: é por ele que se começa uma parede ou
  uma linha **radial**, apontando para o meio da curva, e é onde se apoia a linha de eixo de um terraço
  curvo. Como esse ponto fica longe do desenho, **passe o mouse pela curva**: aparecem uma **cruz
  laranja no centro** e o raio tracejado até ela, mostrando onde ele está. Daí é só levar o cursor até
  lá — o centro atrai de mais longe que os outros pontos — e clicar.
- **Corte e fachada**: a parede curva sai cortada e vista sem linhas verticais riscando a superfície
  — só o contorno de verdade aparece.
- **Esquadrias**: portas e janelas entram na parede curva como na reta (veja *Esquadrias*).
- Trim e Extend **não** mexem em parede curva: ajuste as pontas pelos grips.

### Encontros de parede

O acabamento é automático em qualquer situação:

- **canto** (duas paredes pela ponta) — miter
- **T em qualquer ângulo** — a parede entra na outra e o contorno segue a face dela
- **cruzamento** (uma atravessa a outra) — o contorno vira a cruz, sem linha por dentro
- **nó com três ou mais paredes** — o mesmo tratamento do cruzamento

Por dentro, as paredes passam a se **sobrepor** no encontro, e o contorno desenhado é a
**união** delas. Isso vale também para cortes: um plano que passa por um cruzamento
mostra um único bloco seccionado.

**Entre materiais diferentes** a regra muda, como no Archicad. Duas paredes com a **mesma trama**
são o mesmo material e se fundem, sem linha. Com **tramas diferentes** — o muro de cor cinza
encostando na parede hachurada, por exemplo — a parede que chega **para na face** da outra, as
tramas não se misturam e fica **a linha entre elas**, na planta e no corte. Vale tanto para a
parede que foi desenhada até a face quanto para a que foi até o eixo. Por enquanto, a regra vale
no encontro em T; no canto em L e no cruzamento de materiais diferentes, fica só a linha.

### Parede pela face — linha de referência

Com a ferramenta **Parede**, o painel da direita tem a **linha de referência**: a linha que você
clica pode ser o **eixo** da parede (como sempre), a **face externa** ou a **face interna**.

- **Face externa**: clique os cantos de fora da casa, no sentido **horário**, e a parede cresce para
  **dentro** — as faces de fora caem exatamente onde você clicou.
- **Face interna**: a linha clicada é a face de dentro; no sentido horário, a parede cresce para fora.
- Desenhando no sentido anti-horário, aperte **I** (ou **⇄ Inverter lado**) para trocar o lado.

Enquanto desenha, uma faixa azul mostra de que lado a parede vai ficar. As quinas fecham sozinhas,
inclusive a última, ao clicar de volta no primeiro ponto. No modo pela face, o osnap pega os cantos
e as faces das paredes existentes. Depois de pronta, a parede continua sendo guardada pelo eixo —
mudar a espessura dela no painel move as duas faces.

**A espessura cresce para o lado de lá.** Ao mudar a **Espessura** no painel, a parede desenhada pela
**face** mantém a face de referência (a dos grips) parada e cresce para o **lado contrário**; a desenhada
pelo **eixo** cresce para os **dois lados**. As paredes ligadas pela ponta acompanham, e o canto continua
fechado.

**Os grips ficam na linha de referência — como no Archicad.** A parede lembra por onde foi desenhada:
- desenhada pela **face externa** (ou **interna**), os três grips — as duas pontas e o meio — ficam **na face
  que você clicou**. Esticar pela ponta leva **aquela face** exatamente até o ponto clicado (com o osnap, até
  a quina ou a face de outra parede), e a outra ponta do eixo fica parada: o encontro com a parede vizinha
  continua fechado;
- desenhada pelo **eixo**, os grips ficam no meio da espessura, como sempre.

**Trocar a referência depois:** selecione a parede (ou várias) e, no painel, **Linha de referência**: *Eixo*,
*Face externa* ou *Face interna*. A parede **não sai do lugar** — só os grips mudam de linha. A face externa é
a que dá para fora da casa (pelo contorno das paredes, ou pela face com que ela foi desenhada). **Ctrl+Z**
desfaz. Na parede curva os grips ficam sempre no eixo. O **⇄ Inverter lado** (tecla **I**) continua valendo
enquanto se desenha.

### Altura e base da parede

Selecione a parede: o painel da direita traz, além da espessura,

- **Topo da parede** (como no Archicad):
  - **Original + 1** — o normal: a parede vai do piso ao teto do pavimento dela;
  - **Original + 2**, **+ 3**... — ela sobe e atravessa os pavimentos de cima (a escada, o pé-direito duplo, a parede da caixa d'água).
    Ao lado de cada opção aparece o nome do pavimento em que ela termina;
  - **Não ligado (altura própria)** — você digita quanto ela mede.
  - Ligada a um piso, ela **acompanha** se a altura dos pavimentos mudar.
  - **Afastamento do topo** (só na ligada): sobe (positivo) ou desce (negativo) o topo em relação ao piso ligado.
  - A parede que sobe aparece **cortada na planta dos pavimentos de cima** que ela atravessa (1,20 m acima do piso deles), emendada com as paredes de lá,
    com a porta e a janela que o plano de corte pega. Para editá-la, selecione-a no pavimento dela. O 3D, o corte, a elevação e os quantitativos usam a altura inteira.
    Onde, lá embaixo, ela fazia o canto com uma parede que não sobe, na planta de cima a ponta dela vai até a **face de fora** daquela parede
    (como no 3D, em que ela termina reta acima da outra).
  - Passo a passo: selecione a parede, **Definições…**, seção **Parede**, **Topo da parede** ▸ **Original + 2**, **OK**. Vá ao pavimento de cima pelo Navegador: ela está lá.
- **Piso de Origem** (02/12/2026, os *Pisos Vinculados* do Archicad) — logo abaixo do Topo da parede, o campo diz **a que pavimento a parede
  pertence**, numerado como no Navegador (**0. Pav. Térreo**, **1. ...**). Ele também aparece na **Infobox**, ao lado do Topo, ao clicar no
  elemento na planta ou no 3D. Vale igual para a **laje** (de piso ou de teto), a **cobertura**, o **pilar** e a **viga**.
  - **Trocar o Piso de Origem leva o elemento** para o outro pavimento, como no Archicad: as alturas dele são medidas do piso, e por isso ele sobe
    ou desce junto (a porta e a janela vão com a parede; o Topo continua sendo *Original + N* a partir do piso novo).
  - Na **planta**, o elemento sai do pavimento aberto (o aviso diz para onde ele foi). No **3D**, ele continua selecionado e o pavimento de
    trabalho passa a ser o dele. **Ctrl+Z** volta.
  - Passo a passo: clique na laje (na planta ou no 3D); na Infobox, **Piso de Origem** ▸ **1. Pav. Superior**. Ela sobe para o piso de lá.
  - Na tela estreita, a Infobox se **compacta** (rótulos e listas mais curtos; o nome inteiro aparece ao parar o mouse em cima) para todos os
    campos continuarem nela, a Layer inclusive.
- **Canto de paredes com alturas diferentes** (01/12/2026, como no Archicad) — no canto em L, a planta mostra a meia-esquadria; no 3D, no corte e
  na fachada, acima do topo da parede mais baixa a mais alta termina **reta** (a ponta dela cobre o canto). É automático: basta dar
  alturas diferentes às duas paredes. O programa entende o encontro pelo desenho, como no Archicad:
  - **Fillet (as pontas das duas no mesmo ponto, meia-esquadria na planta):** acima da baixa, a alta termina **reta**, cobrindo o canto.
  - **A alta levada até a face da baixa** (com o **Extend** ou o ponto quente, e a baixa passando): a alta **para na face** da baixa.
    Na planta a junção fica cheia; no 3D, acima da baixa, a alta não entra nela. O mesmo no T e com a ponta da alta no eixo da baixa.
  - **A ponta da alta na face de fora da baixa:** acima da baixa, a alta passa por cima até a ponta dela.
  - **A parede mais baixa cortada pela cobertura** (Cortar Elementos pela Cobertura, com o topo no plano do telhado): vale o mesmo. A parede
    mais alta do canto (de topo plano, como a platibanda com o rufo) termina **reta** acima do telhado, até a face de fora da cortada, sem a
    meia-esquadria à mostra; abaixo do topo da cortada, o canto continua dela. Se a cortada fica mais alta que a outra no canto, nada muda.
  - **Um muro chegando no canto de duas paredes altas:** o canto delas fica inteiro; o muro só encosta.
  - **A baixa encostando na alta:** a alta já é inteira, nada muda. No cruzamento e no encontro de três ou mais paredes, também não.
  - **Na planta, todo canto em L sai como o fillet**, como quer que as pontas tenham sido encostadas (uma na face de dentro e a outra na de
    fora, as duas no eixo, as duas na face de fora): a meia-esquadria e, nas paredes compostas, cada camada um L, com o revestimento de fora
    contornando o canto. O 3D segue o desenho, como acima. No T de verdade (a outra parede passa além do canto), o núcleo da que chega
    encosta no núcleo da que passa e o reboco para no núcleo. Nenhuma camada fica por cima de outra.
  - **Duas paredes básicas de materiais diferentes** (a parede de trama preta e a platibanda branca): o canto é de uma só, como no Archicad.
    Fica com a de **prioridade** maior; no empate, com a **mais alta**, que vai reta até a face de fora da outra, e a outra só encosta nela.
    Com a mesma altura e a mesma prioridade, a meia-esquadria.
- **Rufo no topo (muro, platibanda)** (13/11/2026) — a chapa sobre o topo da parede: 1 cm de altura e **1 cm de pingadeira para
  cada lado** (nos cantos, os rufos das duas paredes se encontram na linha da meia-esquadria, sem sobra nem vão; na ponta em que a outra parede é
  mais baixa, o rufo termina reto, onde a parede termina lá em cima) da face (na parede de 15 cm, a chapa tem 17 cm; aberta, com as duas abas, 19 cm). Passo a passo:
  1. Selecione o muro ou a platibanda (pode ser mais de um) e abra **Definições…**.
  2. Na seção **Parede**, marque **Rufo no topo (muro, platibanda)** e clique em **OK**.
  3. O rufo aparece no **3D**, no **corte** (com a trama de chapa, a mesma da calha) e na **fachada**, por todo o comprimento, também
     na parede curva. Na platibanda, ele vai no topo dela, acima do telhado. A **porta**, o **portão** ou a **janela** que chega ao topo
     da parede, ou passa dele (o portão de 2,40 m no muro de 1,80 m), **interrompe o rufo**: ali não há alvenaria em cima, e a chapa para
     na beira do vão, no 3D e nos quantitativos.
  4. Nos **quantitativos**, ele entra em metros, por largura de chapa: *Rufo no topo de muro e platibanda (chapa de 17,0 cm,
     desenvolvimento 19,0 cm)*.
  - A parede que fica debaixo de uma água (o oitão) não recebe rufo: o topo dela não é reto. Desmarque a caixa para tirar.
- **Acabamento nas pontas** (17/12/2026) — na parede **composta** com a ponta solta (sem outra parede encostada), o reboco de fora dá a
  volta e fecha a ponta, como na obra. Passo a passo:
  1. Selecione a parede (ou várias) e abra **Definições…**; na seção **Parede**, em **Acabamento nas pontas**, escolha **No começo**,
     **No fim** ou **Nas duas pontas** (o começo e o fim são os do desenho da parede). Clique em **OK**.
  2. Na planta, as camadas de dentro (o tijolo) param antes da ponta e a camada de fora a fecha, com a espessura dela.
  - A ponta que encosta em outra parede não ganha o acabamento (ali não há o que rebocar). Na parede simples, a ponta leva 2 cm de reboco.
  - Nos **quantitativos**, a área das pontas entra em **Chapisco e reboco** (*Pontas das paredes*), com o volume do reboco.
- **Rodapé** (12/12/2026) — a faixa do rodapé colada na face da parede, do piso até a altura dele. Passo a passo:
  1. Selecione a parede (ou várias) e abra **Definições…**; na seção **Parede**, marque **Rodapé**.
  2. **Tipo do rodapé**: Poliestireno (branco), MDF branco, Madeira maciça, Cerâmico (do piso), Porcelanato ou Granito ou mármore. Cada
     tipo traz as medidas de mercado (por exemplo, o poliestireno 10 cm × 1,3 cm; o granito 7 cm × 2 cm); mude a **Altura** e a
     **Espessura** se precisar (trocar o tipo volta as medidas dele).
  3. **Embutido no reboco**: rente à parede (a face do rodapé no plano do reboco); desmarcado, ele fica saliente, com a espessura para fora.
  4. **Lado do rodapé**: Nos dois lados, Face do lado esquerdo ou Face do lado direito (os mesmos lados da Sobreposição de Superfícies:
     de quem anda do início ao fim da parede).
  5. **Material do rodapé**: um acabamento, um do programa ou uma trama de imagem (vazio: a cor do tipo). Clique em **OK**.
  - Ele **para sozinho** nas portas, portões e vãos que chegam ao piso (a janela, com peitoril acima do rodapé, não corta). Nos cantos,
    os rodapés de duas paredes se encontram na linha da meia-esquadria.
  - Aparece no **3D**, no **corte** e na **fachada**. Nos **quantitativos**, em metros, por tipo, altura e material: *Rodapé: MDF branco —
    Rodapé Santa Luzia (10,0 cm de altura)*; a conta é o comprimento da parede menos as aberturas que chegam ao piso, em cada lado.
- **Tijolo ou bloco** (25/11/2026) — para os **quantitativos** contarem os tijolos da parede. Passo a passo:
  1. Selecione a parede (ou várias) e abra **Definições…**; na seção **Parede**, escolha o **Tijolo ou bloco** na lista: tijolo maciço
     5 × 10 × 20; cerâmico de 6 furos 9 × 14 × 19 e 9 × 14 × 24; de 8 furos 9 × 19 × 19, 9 × 19 × 24 e 9 × 19 × 29; bloco cerâmico
     14 × 19 × 29 e 14 × 19 × 39; bloco de concreto 9, 14 e 19 × 19 × 39 cm (largura × altura × comprimento). **Não calcular** é o padrão.
  2. **Assentamento**: **Em pé** (a largura do tijolo na espessura da parede, o de sempre) ou **Deitado** (a altura na espessura: a parede
     fica mais grossa). **Argamassa de assentamento**: **1,5 cm** (padrão) ou **2 cm**.
  3. Embaixo aparecem as unidades por m² e a espessura que o tijolo assentado dá (e a da parede, se for diferente). Clique em **OK**.
  4. Em **Quantitativos…**, a tabela **Tijolos e blocos**: a área de alvenaria, as unidades por m² e o total de unidades (sem perdas).
  - A conta: unidades por m² = 1 ÷ ((comprimento + junta) × (altura + junta)); o 9 × 14 × 19 em pé com 1,5 cm dá 31,47 por m².
  - A área é a da alvenaria **sem os vãos, os pilares, as vigas, as lajes, as vergas e as contravergas**. Desde 25/11/2026 a verga e a
    contraverga de concreto também saem do **volume da alvenaria** e entram na coluna "Estrutura descontada".
  - O Conta-gotas (Alt + clique) leva o tijolo de uma parede para outra. A areia, o cimento e a cal da argamassa entram depois, com os traços.
- **Elevação da base** — quanto a base sobe ou desce em relação ao piso do pavimento. **Negativa** desce
  (o baldrame que arranca abaixo do piso, como no seu corte); **positiva** levanta (mureta, peitoril de
  varanda, parede que nasce sobre a laje de um mezanino).

O painel mostra o resultado em cotas absolutas — *base na cota -0,40 m, topo em +2,80 m* — para conferir
antes de gerar o corte. Com altura **própria**, ela é medida **a partir da base**: base 0,90 e altura 1,10
dão uma mureta de 0,90 a 2,00.

Portas e janelas continuam medidas **do piso do pavimento**: rebaixar a base não move a janela, só faz a
alvenaria embaixo dela descer mais.

### Esquadrias

**Na parede curva** tudo funciona igual: a posição é medida **ao longo do arco** e a esquadria abre o
vão na curva — no corte aparecem o peitoril e a verga cortados. A folha da porta e as linhas da janela
são desenhadas retas, entre os batentes. Mover (M) leva a esquadria **pela curva**. A diferença: as
medidas azuis até a parede não aparecem — digite a distância nos campos *À esquerda* / *À direita*.

Ao inserir uma **porta de giro** (70, 80 ou 90), o primeiro clique pousa a porta na parede e o segundo
confirma **para que lado ela abre**: mova o mouse antes de clicar e a prévia acompanha. O lado da parede
em que o mouse está define para onde a folha gira, e a metade do vão define onde fica a dobradiça — as
quatro combinações saem do mesmo movimento. **Esc** cancela a inserção. Janelas e porta de correr entram
com um clique só.

**Por onde o cursor segura a esquadria** — no painel da ferramenta Esquadria: pelo **centro** (como
sempre), pelo **canto esquerdo** ou pelo **canto direito**. Esquerdo e direito são os da parede como
ela aparece na tela (numa parede em pé, de baixo e de cima), qualquer que tenha sido o sentido em que
ela foi desenhada. Antes do clique, a esquadria já aparece pousada sob o cursor; com o osnap, dá para
encostar o canto dela exatamente numa quina.

Selecione uma porta ou janela e troque o **tipo** no painel de propriedades — o centro
fica onde estava e as medidas passam para as do novo tipo. Portas de giro têm ainda
**inverter lado** e **inverter dobradiça**. Cada tipo tem símbolo próprio na planta:
folha e arco (giro), duas folhas sobrepostas (correr), uma folha correndo por fora do vão
(**porta de correr de 1 folha, 90**), vidro único (fixa).

Na **fachada** e no **corte** elas também aparecem desenhadas, com batente, folhas e vidro — e podem ser
selecionadas e editadas ali mesmo. Veja *Portas e janelas na fachada e no corte*.

**Porta de correr de 1 folha**: a folha corre **por fora da parede**, encostada numa das faces. Como na
porta de giro, o primeiro clique pousa a porta e o segundo confirma: o **lado da parede** em que o mouse
está é a face em que a folha corre, e a **metade do vão** em que ele está é para onde ela abre. Na
planta aparecem a folha fechada, a folha aberta tracejada e uma seta do sentido. Depois, no painel,
**Trocar a face** e **Inverter o sentido**.

**Medida até a parede mais próxima**: com uma porta ou janela selecionada aparecem duas medidas azuis,
da parede mais próxima de cada lado até o batente — a face da parede que chega ali, ou a ponta da
parede; outras portas e janelas no caminho não contam. As medidas têm o mesmo tamanho em qualquer zoom.
Para ajustar, **clique no número** e digite a nova distância (Enter); se o número for pequeno demais
para acertar o clique, pare o mouse em cima dele e aperte **Tab** — dá no mesmo. Ou digite nos campos
*À esquerda* e *À direita* do painel. Se a esquadria não couber, ela encosta na ponta da parede e um aviso explica.

**Selo**: marque *Mostrar o selo* no painel da esquadria e aparecem duas linhas alinhadas com a parede,
do lado de fora da folha — o **nome** em cima e **largura x altura** embaixo (`J1` / `1,50 x 1,20`),
como no Archicad. O nome automático é P1, P2... para portas e J1, J2... para janelas; digite outro em
*Nome no selo*. O texto tem a altura do estilo de cota Padrão e sai no papel como as cotas. Clicar no
selo seleciona a esquadria. Para as esquadrias novas já entrarem com selo, marque a mesma opção no
painel da ferramenta Esquadria.

**O tamanho e a cor do texto do selo** (desde 04/12/2026, como o Marcador da esquadria do Archicad):

1. Selecione a esquadria (ou várias: Shift + clique, ou o Pesquisar & Selecionar) e abra as **Definições** (Ctrl+T).
2. Na seção **Selo**, com *Mostrar o selo* marcado: **Tamanho do texto (mm no papel)** (vazio = o das cotas) e **Cor do texto**.
3. **Como a esquadria** volta à cor da esquadria. **OK**. Vale na tela, na prancha, no PDF, no SVG e no DXF; selecionada, a esquadria continua azul.

Para as próximas saírem iguais, capte uma com o conta-gotas (Alt + clique).

**Maçaneta e puxador** (09/12/2026): selecione a porta (ou várias), abra as **Definições** (Ctrl+T) e, na seção **Maçaneta e puxador**, escolha o **Tipo** (maçaneta de alavanca, de bola, puxador tubular de 60 cm, puxador alça de 30 cm, puxador concha embutido, barra antipânico por dentro, ou nenhum) e o **Acabamento** (cromado, inox escovado, preto fosco, dourado). A peça fica do lado contrário à dobradiça (na de correr, na ponta que se puxa), a 1,00 m do piso, dos dois lados da folha, e aparece no **3D**, nas **fachadas** e nos **cortes**. Vale para as portas do Editor e para as de antes (de giro e de correr).

**Porta de madeira na planta**: a porta de giro (as de madeira 60, 70, 80, 90 e a de duas folhas) mostra
os dois **batentes** no vão e a **folha aberta com a espessura dela**, encostada no batente da dobradiça,
com o arco tracejado até o batente oposto. No painel da porta:
- **Batente**: a largura do batente (a mesma da fachada).
- **Espessura da folha** (padrão 3,5 cm).
- **Na planta: batentes e a espessura da folha**: desmarque para voltar ao símbolo simples (uma linha).

**Portão basculante** (Portas > *Portão basculante 3,00 x 2,40*): na planta, a linha do portão fechado e a
**projeção tracejada** da folha aberta para dentro (metade da altura); na fachada, as réguas da chapa com
o V apontando para cima; no 3D, a chapa. *Inverter o lado para onde bascula* troca o lado.

**Peitoril negativo (portas e portões):** a porta e o portão aceitam **peitoril negativo** — digite, por
exemplo, **-0,30** no *Peitoril*: a esquadria desce 30 cm abaixo do piso do pavimento, até o chão de um muro
rebaixado ou de uma rampa. A janela continua com peitoril de zero para cima.

**Vão livre** (Portas > *Vão livre de passagem* e Janelas > *Vão livre de janela*): a abertura na parede
**sem caixilho, folha nem vidro**. Na fachada e no corte aparece só o buraco; no 3D, o vão vazio.

**Passar as propriedades de uma janela para outra (e de uma porta para outra)**: com a janela selecionada,
**Passar para outras janelas ⟶** liga a **seringa** já com as propriedades dela. Clique nas outras janelas:
cada uma recebe o tipo, as medidas, as folhas, o material, o batente, a moldura, os acabamentos e o selo
— e fica no lugar dela. Porta passa só para porta, janela só para janela. **Esc** termina.

**O selo** da esquadria selecionada tem dois **grips**: o do **meio** move o texto (ele continua preso à
esquadria e anda com ela) e o da **ponta** gira. No painel: **Ângulo do selo (°)** e **Selo de volta ao
lugar**.

### Prioridade de materiais (quem passa por dentro de quem)

No encontro de dois elementos cortados — a laje de concreto com a alvenaria, por exemplo — **quem
tem a prioridade maior passa inteiro e recorta o outro**, como no Archicad. Por isso a faixa da laje
atravessa o corte sem falha, e a parede é que para na face dela.

Os valores que já vêm prontos:

| Elemento | Material | Prioridade |
| --- | --- | --- |
| Laje | Concreto estrutural | 800 |
| Parede | Alvenaria | 400 |
| Telhado | Madeira e telha | 300 |

Para mudar num elemento: selecione, e no painel da direita use **Prioridade na interseção**. Serve
para o caso contrário também — uma parede de concreto que deve passar por dentro da laje é só dar
800 a ela e 400 à laje.

Vale tanto para a laje de piso (deslocamento 0, que fica dentro das paredes de baixo) quanto para a
de forro deslocada (que ficaria dentro das paredes do pavimento de cima): nos dois casos a laje
manda no encontro.

### Portas e janelas na fachada e no corte

Antes, porta e janela eram só um **buraco** na alvenaria. Agora elas saem desenhadas:

- **Na fachada**: o **batente** em volta do vão, cada **folha** com a **moldura** dela e o **vidro** (ou
  a almofada, na porta de madeira) dentro. Na esquadria de **giro**, um **V tracejado** com a ponta na
  **dobradiça** — é como a prancha diz por onde ela abre. Na **maxim-ar**, o V aponta para cima, porque
  ela é presa em cima. Uma esquadria que está na fachada dos fundos não aparece na da frente: o que está
  na frente esconde o que está atrás.
- **No corte**: a esquadria atravessada pelo plano aparece como a **folha de topo** — a linha do vidro
  vista de perfil, do peitoril à verga.

**Para mudar o desenho**, selecione a esquadria (na planta, na fachada ou no corte) e use *Folhas e
molduras*, no painel:

| Campo | O que faz |
|---|---|
| **Folhas** | de 1 a 6. A janela de correr nasce com 2, a porta-balcão com 4. Vale **na planta também**: quatro folhas de correr saem em quatro traços, e a porta de duas folhas abre pelos dois batentes, com um arco de meia largura cada |
| **Batente** | a espessura do marco em volta do vão (padrão 5 cm) |
| **Moldura da folha** | a espessura do caixilho de cada folha, em volta do vidro (padrão 4 cm) |

**O vidro não é transparente.** Na fachada e no corte, o vão da esquadria **tapa** o que está atrás —
sem isso dava para ver a casa inteira através da janela e o desenho saía poluído. Se você quiser
enxergar através de uma delas (uma porta-balcão que mostra o fundo do lote, por exemplo), marque
**Vidro transparente** no painel *daquela* esquadria. É por esquadria, e não por corte como no
Archicad: dá para deixar uma transparente e as outras não.

**A biblioteca** tem 13 esquadrias: portas de 60, 70, 80 e 90, porta de duas folhas de 1,60,
porta de correr de vidro, porta de correr de 1 folha, porta-balcão de 4 folhas, janela de banheiro
fixa, maxim-ar 0,80 x 0,60, janela de correr de 2 e de 4 folhas e janela fixa de 2,00 x 1,20.

**O material do batente e o das folhas** se escolhem no **Editor de Porta/Janela** (desde 13/11/2026, para portas, janelas e
portões):
1. Selecione a esquadria e abra **Definições…**.
2. Clique na aba **Editor de Porta/Janela** e na página **Batente e Caixilho**.
3. Em **Material do Batente**, escolha uma das **Madeiras** (Madeira, Ipê, Cumaru, Jatobá, Angelim-pedra, Itaúba, Cedro, Freijó, Tauari,
   Imbuia, Mogno, Peroba-rosa, Carvalho, Nogueira, Pinus, Eucalipto e a madeira pintada de branco ou de preto) ou alumínio, ferro ou PVC
   (o batente nunca é de vidro): **só o batente** muda de cor
   na vista e na perspectiva do Editor. Cada madeira tem o **seu veio** (anéis, poros e manchas próprios; o Angelim-pedra de faixas largas e contrastadas, o Freijó de riscos finos e retos...), e no 3D o veio **corre no comprimento de cada peça**: sobe pelos montantes e pela folha da porta e deita nas travessas (desde 17/11/2026).
4. Para a folha, clique na página **Tipo de Caixilho** e numa folha no desenho do Editor. Em **Material**, escolha madeira,
   alumínio, ferro, PVC ou **Vidro** (a folha de vidro, como a porta de vidro temperado). O caixilho em volta da folha acompanha o
   material dela; na folha de vidro, fica no material da esquadria. Na parte com o Preenchimento Vidro, o Material é o do
   caixilho em volta do vidro.
5. **OK**: a esquadria (ou todas do tipo, se você não marcar *Só esta*) fica com esses materiais no 3D, no corte, na fachada e no
   quantitativo (a folha de vidro conta como vidro).

Nas Definições da esquadria não há mais **Material / Do caixilho** (ele só mudava o montante, e tinha Vidro na lista) nem
**Acabamentos** (porcelanato, pintura, trama nos cortes e vistas): acabamento e trama são de parede, laje, viga, pilar e
cobertura. Só a esquadria que o Editor não desenha guarda o **Material** ali.

## Pavimentos e estrutura

Pavimentos, lajes, pilares, vigas, escadas, rampas, guarda-corpos e telhados.

### Pavimentos

Um **projeto novo** já vem com dois pisos, **Pav. Térreo** e **Planta Cobertura**, cada um com pé-direito de 3,15 m, e, abaixo deles, a **Fundação** (de −0,30 m até o Térreo), onde ficam as vigas baldrame. Para mudar, use o botão **Pavimentos**. Um arquivo aberto ou um template traz os pisos dele.

O projeto pode ter **vários pavimentos** — térreo, pavimentos de cima, subsolos — até 20. Você desenha
sempre em **um pavimento por vez**, o que aparece na lista do topo (ao lado da unidade).

**Trocar de pavimento:** escolha na lista do topo, ou use **PageUp** (sobe) e **PageDown** (desce). A
seleção é limpa e o comando em andamento é cancelado.

**Criar um pavimento** — passo a passo, para um sobrado:

1. Abra a janela **Definições de Pisos** (como no Archicad): no Navegador, clique com o **botão direito** em **Pavimentos**
   ▸ **Definições de Pisos…** — ou o botão **Pavimentos**, no topo. A lista vem com o mais alto em cima (como no prédio):
   **Nº** (0 o térreo), **Nome**, **Elevação** (a cota), **Altura até o seguinte**, **Corte** e **Itens**.
2. Clique no **número** do piso de referência (ex.: o térreo) e em **Inserir Acima**. O piso novo entra **logo acima**
   dele, com a mesma altura, e os de cima **sobem** essa altura (com tudo o que está neles); você **já passa a desenhar
   nele**. **Inserir Abaixo** põe o piso novo logo abaixo do escolhido (ele e os de cima sobem; abaixo do mais baixo,
   ninguém sobe).
3. **OK** (ou o **✕**) fecha a janela guardando as mudanças. **Cancelar** desfaz **tudo** o que foi mudado nela.
4. O térreo aparece **em cinza** por baixo, só de referência: não dá para selecioná-lo nem mexer nele
   daqui. As pontas e os cantos das paredes de baixo **atraem o osnap** — use-os para desenhar as
   paredes de cima exatamente sobre as de baixo.
5. Desenhe as paredes do pavimento normalmente. Elas não "emendam" com as do térreo, mesmo passando
   no mesmo lugar.

Para **aproveitar paredes do térreo**, em vez de redesenhar: no térreo, selecione as paredes (e o que
mais quiser: linhas, cotas, textos), e no painel da direita, em **Outro pavimento**, escolha o destino e
clique **Copiar** (deixa aqui e põe uma cópia lá, no mesmo lugar) ou **Levar** (tira daqui e põe lá).
Portas e janelas vão junto com a parede.

**Na janela Definições de Pisos:**

- **Nome** — clique e digite (por exemplo "Superior", "Cobertura técnica").
- **Elevação** (a cota do piso) e **Altura até o seguinte** (de piso a piso) — as duas na **unidade do projeto** (em cm, se o projeto está em cm), e as duas se digitam
  em **qualquer pavimento**, como na janela Definições de Pisos do Archicad:
  - mudar a **altura** sobe ou desce **todos os pavimentos de cima** (o prédio inteiro cresce ou encolhe);
  - mudar a **cota** move **só aquele pavimento**: a altura do de baixo e a dele mudam, e os outros ficam onde estão. No mais baixo, só a altura
    dele muda.
  - Exemplo: Planta Cobertura em 315 e uma Planta Sala 1,20 m acima. Digite **435** na cota da Planta Sala (ou **120** na altura da Planta
    Cobertura): a Sala vai para +4,35.
  - A cota fica sempre entre a do pavimento de baixo e a do de cima; a altura mínima é 1 cm.
- **Apagar Piso** apaga o piso escolhido (clique no número dele) **e tudo o que está nele** (pede
  confirmação; dá para desfazer com Ctrl+Z); os de cima descem. Para ir a um pavimento, use o Navegador (duplo clique) ou a lista do topo.
- **Inserir Abaixo** no mais baixo cria um subsolo.
- *Mostrar o pavimento de baixo em cinza* — desmarque para desenhar sem a referência. As **portas e
  janelas** do pavimento de baixo aparecem em cinza junto com as paredes.

As **lajes** e os **telhados** são desenhados com as ferramentas próprias (veja abaixo), cada um no seu
pavimento. Os **cortes e as fachadas** mostram o prédio inteiro, com todos os pavimentos empilhados. A
linha de corte, marcada em qualquer pavimento, vale para todos.

A altura de cada pavimento se muda **só aqui**, na janela **Definições de Pisos** (coluna *Altura até o seguinte*) — o campo que
ficava no painel Projeto saiu (08/10).

### Mostrar nos pavimentos (o elemento em outras plantas)

Como o *Mostrar nos Pisos* do Archicad. Cada **parede**, **laje**, **cobertura**, **pilar** e **viga** escolhe
em que **plantas** aparece além da do pavimento dele, e **como** aparece nas outras. É o que põe os muros e
as calçadas do térreo na **planta de cobertura**, em cinza claro, ou mostra tracejada a laje do pavimento
de cima.

O que vem de outro pavimento **atrai o osnap** (os cantos, o meio e o lado — e a perpendicular) e a **linha-guia**
encosta nos lados dele, como se estivesse aqui: dá para alinhar a parede do térreo com a borda da laje do
superior projetada.

**Passo a passo — os muros do térreo na planta de cobertura:**
1. No **térreo**, selecione os muros e as calçadas (clique e **Shift**+clique, ou a janela de seleção).
2. No painel, em **Mostrar nos pavimentos**, escolha **Aparece na planta: No próprio e no de cima**.
3. Em **Nos outros pavimentos**, escolha como eles aparecem lá: **Cinza claro** (só as arestas em cinza
   claro, sem trama nem preenchimento), **Tracejado** ou **Só o contorno (linha cheia)**.
4. Vá para a **planta de cobertura** (ou abra a prancha): eles estão lá, no estilo escolhido.

As escolhas de **Aparece na planta**:

| Opção | Em que plantas aparece |
|---|---|
| Só no próprio pavimento (o padrão) | só na planta do pavimento dele |
| No próprio e no de cima | também na planta do pavimento logo acima |
| No próprio e no de baixo | também na planta do pavimento logo abaixo |
| No próprio, no de cima e no de baixo | nas duas vizinhas |
| No próprio e em todos os de cima | em todas as plantas acima dele (a planta de cobertura de um sobrado, por exemplo) |
| Em todos os pavimentos | em todas as plantas |

Detalhes:
- Nos outros pavimentos o elemento **só aparece**: não se seleciona, não se edita e não atrai o osnap ali.
  Para mexer nele, vá ao pavimento dele.
- Vale na **tela**, na **prancha** e no **PDF/SVG/DXF** — e o quadro da planta na prancha cresce para caber
  o que veio de outro pavimento.
- A **porta, o portão e a janela** da parede vão junto, no mesmo estilo (o portão do muro aparece na planta
  de cobertura, em cinza como o muro).
- A **layer** continua mandando: em layer oculta, ele não aparece em lugar nenhum.
- Com vários elementos selecionados, a escolha vai para todos. **Ctrl+Z** desfaz.
- Isto é diferente de *Mostrar o pavimento de baixo em cinza* (janela **Pavimentos**), que põe **todo** o
  pavimento de baixo em cinza, **só na tela**, como referência para desenhar.

### Rastreamento e Referência (outro pavimento tingido por baixo)

Como o *Rastreamento e Referência* do Archicad: um **outro pavimento** aparece **por baixo** do que você
está desenhando, **tingido numa cor** (laranja de início), para você desenhar um pavimento em cima do outro
— a planta de cobertura sobre o térreo, o superior sobre o térreo, o subsolo sob o térreo.

**Passo a passo — desenhar a cobertura sobre o térreo:**
1. Vá para a **planta de cobertura** (lista do topo, ou **PageUp**).
2. Clique em **Rastreamento**, na **barra de baixo**. Abre a janela *Rastreamento e Referência*.
3. Marque **Mostrar a referência**. O pavimento de baixo (o térreo) aparece inteiro — paredes, portas,
   janelas, zonas, tramas, cotas — **em laranja**, por baixo do desenho da cobertura.
4. Em **Referência**, escolha **qual** pavimento serve de referência (qualquer um, de cima ou de baixo).
5. Em **Cor da referência**, clique num quadradinho (laranja, azul, verde, magenta, cinza) ou escolha
   **qualquer cor** no último, o seletor de cor.
6. **Intensidade da referência** — arraste: mais forte ou mais apagada (10% a 100%).
7. **Intensidade do pavimento ativo** — arraste para **apagar um pouco o pavimento em que você está** e
   enxergar melhor a referência (20% a 100%; volte a 100% para o normal).
8. Desenhe: **tudo o que está na referência atrai o osnap** — as pontas, os meios e as faces das paredes,
   a escada, a viga, o pilar, a laje, a cobertura, a trama e o desenho 2D (linha, polilinha, retângulo,
   círculo, elipse, arco, bloco). Os elementos novos caem exatamente sobre os da referência.
9. **⇄ Trocar referência e ativo** — vai para o pavimento da referência, e o de agora passa a ser a
   referência (para conferir de um lado e do outro).

O controle fica **só no botão Rastreamento do rodapé** (a janela Pavimentos não tem mais o botão Referência).

Detalhes:
- A referência **só aparece**: não se seleciona nem se edita. Para mexer nela, vá ao pavimento dela.
- Vale **só na planta, na tela**: não vai para a prancha, o PDF, o SVG nem o DXF.
- Enquanto o rastreamento está ligado, ele toma o lugar do *pavimento de baixo em cinza*.
- A escolha (ligado, pavimento, cor e intensidades) fica guardada no computador.
- Para desligar: desmarque **Mostrar a referência** (o botão **Rastreamento** da barra de baixo fica aceso
  enquanto está ligado).


### Folhas de trabalho (o croqui como referência)

![O Rastreamento e Referência: a Fundação aparece em laranja por baixo da planta do térreo. A folha de trabalho aparece do mesmo jeito.](manual/folha-referencia.jpg?v=d160edc3)

A **folha de trabalho** é uma tela de desenho **independente**, como a do Archicad: não é um pavimento nem uma
vista do modelo. Nela entra o **croqui** — a planta em DWG/DXF do levantamento, a imagem escaneada, o desenho
2D — e ela pode aparecer **por baixo da planta**, como referência para desenhar por cima.

1. No Navegador (Mapa de Projeto), clique no **＋** ao lado de **Folhas de trabalho** (ou no botão **＋ Folha de
   trabalho** embaixo). A folha abre (a aba dela tem o nome em itálico). Troque o **nome** no
   painel (por exemplo *REF PLANTA DWG*).
2. **Inserir DXF / DWG…** põe o desenho do AutoCAD/ZWCAD na folha (linhas, textos, hachuras, blocos). **Inserir imagem…** usa a ferramenta Imagem. Também vale desenhar,
   cotar e escrever nela.
3. **Mostrar como Rastreamento e Referência**: volta para a planta, com o desenho da folha **por baixo**, na
   cor da referência (laranja). As pontas e as linhas do croqui **atraem o osnap** — desenhe as paredes por
   cima.
4. Trocou o desenho da folha? A referência troca junto. Para desligar: botão **Rastreamento** na barra de
   baixo (a janela também escolhe outra folha ou um pavimento como referência, a cor e a intensidade).

> [!NOTA]
> A folha de trabalho fica em mm do mundo, como a planta: o que se desenha nela casa com o projeto. Ela pode
> ir para a prancha como qualquer vista. **Apagar a folha** (no painel) tira a folha e o que está nela.

### Lajes

**Localização do Plano de Referência (como no Archicad).** O plano que dá a altura da laje: o **Deslocamento**
é medido dele. Na laje simples, **Topo** (o padrão, o de sempre) ou **Base**; na composta com núcleo (as camadas
de concreto ou de alvenaria entre os acabamentos), também **Topo do Núcleo** e **Base do Núcleo**.

1. Selecione a laje e abra as **Definições** (ou use a Infobox): **Localização do Plano de Referência**.
2. Escolha o plano. Como no Archicad, o deslocamento fica e **a laje se reposiciona**: com a Base, a base da laje
   passa a ficar no deslocamento (o forro na Base fica com a base no teto). O campo passa a se chamar
   **Deslocamento do plano de referência**, e o painel mostra a cota do topo e a do plano.
3. Na **vista 3D**, a laje selecionada mostra o plano de referência como uma **linha azul grossa**, na forma do
   topo dela.
4. Para as lajes novas, a ferramenta **Laje** tem o campo **Plano de Referência**.

**Junta entre elementos no mesmo plano (como no Archicad).** Nas elevações e no 3D, a linha entre dois
elementos cujas faces ficam no **mesmo plano** some: a parede que sobe até o topo da laje, a borda da laje e a
platibanda em cima, todas faceadas por fora, formam uma face só (desde 30/11/2026 também quando as faces se
sobrepõem, como a laje encostada na parede). A quina de verdade e a borda que não tem nada do outro lado continuam.

**A borda (a face da espessura), como nas "Definições de bordas" do Archicad.** Cada lado da laje tem o
acabamento da sua face lateral:

- **Automático** (o padrão): onde a laje apoia na parede externa, no 3D ela fica **recuada para dentro
  da parede** (até o eixo), como na obra — a fachada passa lisa por fora, sem a faixa nem as linhas da
  espessura. Onde a laje avança além da parede (varanda, beiral de laje), a borda aparece com a pintura
  das paredes.
- **Lado a lado, pelo painel:** selecione a laje; em **Bordas**, cada lado aparece com o rumo e o
  comprimento (*Lado 1 — sul, 815 cm*) e a sua lista de acabamento. O lado que você está escolhendo fica
  **destacado em laranja** na planta.
- **Pela planta:** selecione a laje e clique no **quadradinho azul** do meio do lado (não na bolinha
  vazada um pouco para fora — essa liga e desliga a aresta viva). Na paletinha que aparece, o último
  botão é o do **acabamento**. Na janela, escolha o acabamento da lista (ou *Concreto
  aparente*) e **Aplicar a**: *Aresta clicada* ou *Todas as arestas da laje*. OK.
- **Todas de uma vez:** no painel da laje, **Acabamento de todas as bordas**.
- Escolhendo um acabamento para um lado (inclusive *Concreto aparente*), aquela borda **aparece** no 3D,
  com ele.

A borda aparece na vista 3D (e no Renderizar com IA). Cada aresta pode ter um acabamento diferente.

1. Vá para o pavimento da laje (lista do topo) e aperte **J** (ou o botão **Laje**, em Construção).
2. No painel da direita, escolha a **espessura**, a **posição** e a **trama no corte**:
   - **Piso** — o topo da laje fica na cota do piso do pavimento (a laje de piso);
   - **Forro (teto)** — o topo fica no teto do pavimento (a laje de cobertura, embaixo do telhado);
   - **Trama da laje no corte** — o preenchimento que a laje cortada mostra nos cortes (concreto armado,
     por exemplo), com cor, fundo, escala e ângulo, igual à trama das paredes.
3. Clique os cantos da laje. Os cantos das paredes atraem o cursor. Para fechar, clique no **primeiro
   canto**, ou use o **botão direito**, **Enter** ou a tecla **C**. **Esc** apaga o último canto.

**Digitando as medidas, como na parede:** com o primeiro canto já clicado, **mova o mouse na direção do
lado** e **digite a medida** — a caixa abre sozinha, **Enter** põe o canto exatamente àquela distância.
**Tab** troca para o campo do ângulo, e `400<30` também funciona. É assim que se desenha uma laje de
varanda de 3,00 × 2,50 sem ter parede nenhuma para se apoiar.

**O último lado fecha alinhado:** os cantos que você já clicou passam a **projetar alinhamento** (as
guias tracejadas da tecla **G**). Chegando perto da vertical ou da horizontal do primeiro canto, o
cursor gruda nela e a linha tracejada aparece — então o contorno fecha certo, sem sobra nem falta. Vale
também na **Zona por polígono**, no **perímetro do telhado** e na **Trama ponto a ponto**.

Além disso, sempre que o ponto em curso ficar **alinhado com um canto já clicado**, uma **tracejada
azul sai daquele canto até o ponto**, com uma bolinha na origem — é a confirmação de que o contorno vai
fechar no lugar certo. Ela aparece **mesmo quando a medida do lado foi digitada**, que é justamente
quando o cursor não está em cima do alinhamento.

**Laje por retângulo, com as medidas X e Y:** no painel da ferramenta, **Como desenhar: Retângulo — dois
cantos ou X e Y**.
1. Clique o **primeiro canto** (os cantos e as faces das paredes atraem o cursor).
2. Clique o **canto oposto** — ou **comece a digitar** a medida: abre a caixa com **X** e **Y**; **Tab** passa de
   uma para a outra, **Enter** confirma. O lado para onde a laje cresce vem do mouse (mova-o para o lado certo
   antes de digitar).
3. A laje nasce com a espessura, a posição e a trama do painel.

Para voltar a desenhar pelos cantos, **Como desenhar: Polígono — clique os cantos**.

**Atalhos para não contornar na mão:**

- **Barra de espaço** (a varinha do Archicad): leve o cursor para **dentro** de um cômodo fechado por
  paredes — ou de um retângulo, círculo, elipse ou polilinha fechada — e aperte **espaço**. A laje sai
  pronta com aquele contorno. É o jeito rápido de fazer as lajes de piso do térreo, cômodo a cômodo.
- **Laje no ambiente clicado** (no painel): arma o próximo clique. Clique dentro do ambiente e a laje
  nasce ali — o mesmo que a barra de espaço, para quem prefere o mouse.

A barra de espaço só vira varinha nas ferramentas **Zona**, **Laje** e **Telhado**, e apenas antes do
primeiro canto. Depois que você começou a contornar — e em qualquer outra ferramenta — ela continua
sendo o **arrastar da tela**. Um contorno com furos entra só pelo lado de fora: a laje não fica vazada.

Depois, selecione a laje (clique dentro dela) para mudar espessura, posição, **trama no corte** e um
**deslocamento** do topo (para rebaixar a laje de um banheiro, por exemplo, digite −5). Os cantos e o meio de cada lado têm
grips. Na planta, a laje de piso aparece com tracejado curto e a de forro com tracejado longo.

**Arestas vivas (a borda aparente do piso):** a laje de um terraço, de uma varanda ou de uma área de
serviço tem lados que **aparecem de verdade** no desenho — a borda do piso, onde ele termina — e lados
que ficam escondidos atrás da parede. Com a laje selecionada, aparece uma **bolinha logo ao lado do
meio de cada lado**, um pouco para fora da laje:

- **clique na bolinha** e aquele lado passa a ser **vivo**: sai em **linha cheia**, um pouco mais
  grossa, como no desenho de arquitetura; clique de novo e ele volta ao tracejado;
- a bolinha fica **azul cheia** nos lados vivos e **branca** nos tracejados;
- ela fica **fora** do lado de propósito: no **meio** do lado mora o **grip que estica aquele lado** (o
  quadradinho azul). Antes as duas coisas ficavam no mesmo ponto e a bolinha roubava o clique;
- no painel da laje, os botões **Todas vivas** e **Todas tracejadas** resolvem a laje inteira de uma vez.

O que é vivo sai cheio também no corte da prancha, no PDF e no SVG. E o contorno da laje — vivo ou
tracejado — é usado pela **Zona** e pela **Trama** para fechar um ambiente que não tem parede de todos
os lados.

**Trama da superfície (na planta)**: com a laje selecionada, **Mostrar a trama da superfície** desenha o
piso visto de cima dentro dela — a paginação da cerâmica, a grama do jardim —, na planta e na prancha, por
baixo das paredes (como a "superfície de cobertura" do Archicad). Escolha o padrão no editor ou em **Copiar
a trama de** um acabamento da biblioteca (Cerâmica 30 x 30, Porcelanato 60 x 60, Grama, Terra...). A
**escala** no **modelo** dá o tamanho da peça (3 = 30 cm).

**Furos na laje** (shaft, escada, vazio de pé-direito duplo) — como o *Subtrair do polígono* do Archicad:
1. Desenhe o contorno do furo com as ferramentas 2D: **círculo**, **retângulo**, **elipse** ou
   **polilinha fechada**.
2. Selecione a laje e escolha **furar**: pelo botão **Furar com um contorno 2D…** do painel, ou clicando
   num **grip** da laje (um canto ou o meio de um lado) — a **paletinha** abre com o botão do furo.
3. Leve o cursor para **dentro** do contorno e **clique** (ou aperte **Espaço**).

O furo sai no formato do desenho. **Furo de dentro × recorte da borda**: o contorno que fica **inteiro
dentro** da laje é um furo — na planta ele ganha o **X fino** de "vazio". O que **passa da borda** (ou
encosta nela) não é furo: é um **recorte** — a borda da laje passa a contornar o rasgo, **sem X**, e o
pedaço do desenho que fica fora da laje aparece só tracejado fino, com a laje selecionada (como no
Archicad). No 3D e no corte a laje sai recortada, sem nenhuma parede de furo fora dela. O furo
aparece na planta (o contorno com um X fino), no corte, na fachada e no 3D, e **desconta** da área e do
volume da laje no quantitativo. O desenho 2D pode ser apagado: o furo fica. **Tirar o último** desfaz; a
**varinha** (a barra de espaço na ferramenta Laje) já traz os contornos de dentro do ambiente como furos.
Mover, copiar, girar e espelhar a laje levam os furos junto. No 3D, no corte e na fachada a laje furada sai
com as faces **lisas**: só as arestas da borda e dos furos, sem emendas nem pontinhos, por mais furos e
recortes que ela tenha.

**Os compostos nos quantitativos: camada por camada** (26/11/2026) — a parede, a laje e a cobertura feitas com um **composto** (janela
**Compostos**) entram nos quantitativos pelas camadas, e não pela espessura inteira:
- Cada camada tem um **papel**, tirado do nome e da trama: **Concreto**, **Alvenaria** (tijolo, bloco), **Argamassa** (reboco, emboço,
  chapisco, contrapiso, regularização), **Acabamento** (piso, cerâmica, gesso) ou **Outro** (madeiramento, telha, montante).
- **Laje composta:** o concreto é só a camada de concreto (na "Laje 12", 8 cm: 1,00 × 1,00 × 0,08 = 0,080 m³, e não 0,120); a argamassa
  de cima é a **regularização** (o Contrapiso de 2 cm), a de baixo é o **reboco**, o acabamento de cima é o revestimento. No chão (térreo),
  as camadas de baixo não contam.
- **Parede composta:** a **alvenaria** é só o miolo (o tijolo de 9 cm da "Alvenaria 15"), já sem vãos, estrutura e vergas; a argamassa de
  cada lado é o **reboco** daquela face (a área da face × a espessura); a camada de concreto vai para **Paredes de concreto**.
- **Parede simples** (sem composto): a alvenaria é a espessura inteira e o **reboco é de 2 cm** em cada face.
- **Cobertura composta:** cada camada pela **área inclinada** × a espessura.
- Em **Quantitativos…**: a tabela **Camadas dos compostos** (cada camada com a área e o volume) e, na **Chapisco e reboco**, a coluna
  **Reboco (m³)**. O reboco do teto está na tabela das lajes.

**A laje nos quantitativos: o Sistema** (25/11/2026) — passo a passo:
1. Selecione a laje e abra **Definições…**. A **Posição** diz se ela é **Piso** ou **Forro (teto)**.
2. **Sistema**: **Maciça de concreto** ou **Pré-moldada (vigotas)**. Na pré-moldada, escolha o **Tipo** (H8, H12, H16, H20 ou H25) e o
   **Enchimento** (Cerâmica/lajota ou EPS/isopor); a espessura da laje passa a ser a altura do enchimento mais a capa (H12 no piso: 16 cm).
3. A laje de **Piso no térreo** (no chão) é o **contrapiso**: o Sistema mostra **Contrapiso de concreto** e a pré-moldada fica desligada (não se usa no chão).
4. Em **Quantitativos…**, a tabela **Lajes**, laje por laje:
   - **Piso no chão:** o concreto do contrapiso (na espessura), a **regularização de 2 cm** e a **área a revestir** (com o revestimento da laje); nada por baixo.
   - **Piso acima do térreo:** o concreto (maciça, na espessura) ou a **capa de 4 cm** (pré-moldada), a regularização de 2 cm e a área a
     revestir por cima; o **reboco de 2 cm** e a **pintura** por baixo.
   - **Forro:** o concreto (maciça) ou a **capa de 5 cm** (pré-moldada); o reboco de 2 cm e a pintura por baixo.
   - A tabela **Lajes pré-moldadas** soma a área por tipo e enchimento (como se compra), e a do **Concreto** separa Lajes, Capa das
     lajes pré-moldadas e Contrapisos.
   - Areia, pedra e cimento: quando os traços forem definidos.

**Recuo da borda (o reboco)** — passo a passo, para a laje que apoia nas paredes:
1. Desenhe o perímetro da laje pelas **faces de fora** das paredes (o osnap pega as quinas).
2. Selecione a laje e, no painel, clique **Recuar 2 cm (reboco)** — ou digite outro valor em **Recuo da
   borda** (1,5 a 3 cm é o reboco; 0 tira o recuo).
3. A laje passa a ficar esse tanto **para dentro em todos os lados**, "no osso" da estrutura: na **fachada**
   e no **3D** a borda dela some atrás da face da parede, e no **corte** aparece a faixa de parede do reboco
   ao lado da laje. Na **planta** a laje também aparece recuada (e a área do painel já sai com o recuo); o
   perímetro desenhado, onde ficam os grips, aparece fino e tracejado com a laje selecionada.

Mesmo sem recuo, a **junta faceada** não risca mais o desenho: a aresta que cai **dentro** de outra face do
mesmo plano (a laje no plano da face da parede) não aparece na fachada nem no 3D, e no corte a face da parede
que sobe por trás não atravessa mais a laje cortada.

### Pilares e vigas (a estrutura)

São os elementos de **concreto**: tecla **⇧I** (ou o botão **Pilar**) e **⇧V** (ou **Viga**), no grupo
Construção. Os dois nascem na layer **Estrutura** e têm **prioridade sobre a alvenaria** — a parede
desconta o volume deles no corte, na fachada e nos quantitativos.

**O pilar**

1. No painel da direita, escolha a **seção**: *retangular ou quadrada* (largura × profundidade, com
   ângulo próprio) ou **circular** (diâmetro).
2. Em **Preso ao cursor**, clique num dos **nove pontos do quadradinho** — é o mesmo desenho do
   Archicad: a borda é a seção do pilar e os pontos são o eixo, os quatro cantos e o meio dos quatro
   lados (na seção circular, o centro e os quatro quadrantes). O ponto escolhido fica azul e o nome
   dele aparece ao lado.
   - **Afastamento em X** e **Afastamento em Y** (01/12/2026): o cursor fica afastado do ponto, **para fora** do
     pilar. Ex.: o canto inferior esquerdo com **1,5** e **1,5 cm** — clique no canto da parede acabada (com o
     reboco) e o pilar entra no tijolo, com o reboco já descontado. No canto valem os dois; no meio de uma face,
     só o daquela face; no eixo, nenhum. Negativo: para dentro. É só da inserção (o pilar colocado não o guarda).
3. Clique onde ele vai. As **quinas e as faces das paredes atraem o cursor** — é assim que se encaixa
   o pilar no cantinho da parede — e a prévia mostra a seção já no lugar em que ela vai cair.

**Até onde o pilar vai:** ele nasce no **piso** do pavimento e sobe até o **teto**. No painel há dois
ajustes independentes:

- **Subir o topo** — leva o topo além do teto (para ele entrar no pavimento seguinte);
- **Subir ou baixar a base** — desce a base (bloco de fundação, baldrame) ou levanta ela.

Quem preferir dar a medida direto troca o **Topo** para *Não ligado (altura própria)* e digita a altura.

**O Topo ligado ao piso** (02/12/2026, como o da parede e o do Archicad): **Original + 1** é o teto do pavimento do pilar (o de sempre);
**Original + 2**, **+ 3**... levam o pilar até o teto do pavimento de cima, atravessando os pisos (o pilar de dois pavimentos, a caixa d'água).
Ao lado de cada opção aparece o nome do pavimento. O **Subir o topo** continua valendo a partir dele (negativo para parar no fundo da viga).
O pilar que sobe aparece **cortado na planta dos pavimentos de cima** que ele atravessa; para editá-lo, selecione-o no pavimento dele. O 3D, o
corte, a fachada, o IFC e os quantitativos (concreto e armadura) usam a altura inteira. Logo abaixo do Topo, o **Piso de Origem** (veja nas
Paredes) diz de que pavimento o pilar é, e trocado o leva para outro.

**A viga**

1. No painel, a **seção** (largura × altura) e onde ela se prende: **teto do pavimento** (o normal — a
   viga pendura da laje) ou **piso do pavimento** (baldrame). **Subir ou descer** move ela.
2. Em **Preso ao cursor**, o mesmo quadradinho de nove pontos — aqui ele é a **seção da viga**:
   - na **horizontal**, a linha que você desenha é a **face esquerda**, o **eixo** ou a **face
     direita** (esquerda e direita no sentido em que você desenha);
   - na **vertical**, a cota de referência encosta no **topo** da viga (o normal, ela pendura), no
     **meio** dela, ou na **base** (a viga senta em cima, como uma viga de piso).
   - **Afastamento em X** e **Afastamento em Y** (01/12/2026; em Z não há: para isso, o **Subir ou descer**):
     o **X** afasta as **pontas** da viga dos pontos clicados, para dentro (1,5 cm = o reboco das paredes nas
     pontas); o **Y** afasta a linha desenhada da **face** escolhida, para fora da viga (com o eixo na grade, ele
     não vale). Negativo: o contrário. Na viga selecionada, nas Definições, mudar o afastamento mantém a linha
     desenhada e move o corpo.
3. Clique as **duas pontas**. As quinas e as faces das paredes atraem o cursor, e a prévia mostra a
   largura e a medida.

**Esticar a viga:** selecione ela e puxe um dos **grips das pontas**. Eles ficam no canto por onde a
viga foi inserida — se você a desenhou pela face, o grip está na face. Puxando, a viga fica mais longa
ou mais curta, e a face de referência continua no lugar.

**Em planta, a viga não estraga o desenho da parede.** No painel, o campo **Em planta**:

| Opção | Como ela aparece |
|---|---|
| **arestas tracejadas** (padrão) | as duas arestas em linha tracejada e **sem preenchimento** — a viga está acima do plano de corte, e a trama da parede embaixo continua legível |
| **arestas contínuas** | linha cheia, para a **viga aparente**, fora da parede |
| **não aparece na planta** | para a viga embutida, quando você não quer nenhum risco em cima da alvenaria |

Isso vale **só na planta**: no **corte** e na **fachada** a viga é desenhada como qualquer elemento
**seccionado**, com a trama dela (concreto armado por padrão).

**Estrutura embutida não risca o desenho.** Quando o pilar ou a viga está **inteiro dentro da parede**,
ele não desenha aresta nenhuma nas vistas — antes escapavam alguns riscos da peça que estava na parede
do fundo, por serem superfícies coladas uma na outra. Onde o corte atravessa a peça, ela continua
aparecendo cortada, com a trama dela; e um pilar **maior que a parede** continua mostrando o contorno,
porque ali ele realmente aparece.

**Selecionar o que está dentro da parede:** pare o mouse em cima e aperte **Tab** — o destaque passa
pelo pilar, pela viga e pela parede, um por vez, e o clique pega o que estiver destacado. É o mesmo
Tab da laje e da cobertura.

**Copiar para outro pavimento:** selecione os pilares e as vigas e use *levar* ou *copiar para outro
pavimento*, no painel do selecionado — a peça copiada nasce no piso do pavimento de destino.

**A layer Estrutura desligada:** os pilares e as vigas **somem do desenho**, mas continuam
**descontando o volume** da parede, da laje e da cobertura que atravessam. Esconder a layer é uma
decisão de desenho, não de obra: o concreto não vira alvenaria.

**Volume:** o painel de cada peça mostra a seção, as cotas de base e topo, a altura (ou o comprimento)
e o **volume em m³** — é o que vai alimentar o quantitativo de concreto.

### Armadura e vigas baldrame

O pilar, a viga e a viga baldrame guardam a armadura deles para os **quantitativos e o orçamento**. Ela **não aparece no desenho**.

**A armadura de um pilar ou de uma viga:**
1. Selecione o pilar ou a viga e clique em **Definições…**. Para as peças que você ainda vai desenhar, use o painel da ferramenta Pilar ou Viga.
2. Abra a seção **Armadura (para os quantitativos)**.
3. Preencha:
   - **Barras longitudinais:** a quantidade e a **Bitola (CA-50)**: 8,0 mm (5/16"), 10,0 mm (3/8") ou 12,5 mm (1/2").
   - **Cobrimento.**
   - **Estribo (CA-60):** 5,0 mm (3/16") ou 6,3 mm (1/4"), e o **Espaçamento dos estribos**.
   - **Gancho do estribo, em cada ponta.** O padrão é 5 cm, o mínimo da NBR 6118. Com 0, o estribo é só o retângulo.
   - **Acréscimo em cada barra:** a emenda ou a ancoragem, se quiser contar.
4. Embaixo, o resumo da peça: o comprimento das longitudinais e quantas barras de 12 m, o tamanho de **um estribo**, quantos estribos e quantas barras de 12 m, e o peso do aço.

**As contas:**
- **Estribo** = perímetro da seção − 8 × cobrimento + os 2 ganchos. Num pilar de 20 × 30 com 3 cm de cobrimento: 100 − 24 = 76 cm, mais 10 cm de ganchos = 86 cm. No pilar redondo, π × (D − 2 × cobrimento) + ganchos.
- **Quantidade de estribos** = o vão ÷ o espaçamento, arredondado para cima, + 1. No pilar, o vão é a altura dele; na viga, o comprimento menos o cobrimento das duas pontas.
- **Longitudinais** = a quantidade × (a altura do pilar, ou o comprimento da viga menos o cobrimento das pontas, + o acréscimo).
- **Barras de 12 m** = o comprimento total ÷ 12 m, arredondado para cima.
- **Peso** = o comprimento × a massa nominal da NBR 7480: 5,0 mm: 0,154 kg/m; 6,3 mm: 0,245; 8,0 mm: 0,395; 10,0 mm: 0,617; 12,5 mm: 0,963.

**Vigas baldrame:**
- O documento novo já nasce com o pavimento **Fundação**, de −0,30 m até o Térreo. Mude a altura dele em **Pavimentos** se precisar.
- As vigas baldrame são as vigas desse pavimento, com o topo na **base da parede** que está em cima delas (com a Base 0, no piso do Térreo).

1. **Modelagem ▸ Vigas Baldrame…**
2. Digite a **Seção** (largura e altura) e a **Armadura**.
3. Escolha **onde**: **Sob todas as paredes do pavimento** (o Térreo) ou **Sob as paredes selecionadas**.
4. Clique em **Criar sob as paredes**. Cada parede recebe uma viga pelo eixo dela; a parede curva vira trechos retos. Pedir de novo não duplica as vigas.

**O canto:** quando duas vigas terminam no mesmo ponto sem estar em linha (o canto em L), cada uma se estica meia largura da outra, e a quina fica cheia. Isso vale também para a viga desenhada com a ferramenta **Viga**. As vigas baldrame que já existiam ganham o canto ao **Criar sob as paredes** de novo. No T, a viga que chega já fica dentro da outra. No concreto, o pedaço em que duas vigas se encontram conta **uma vez só**. Na planta, o contorno sai sem o risco de uma viga por dentro da outra.
5. Ou clique em **Desenhar uma a uma**: o programa vai para o pavimento Fundação com a ferramenta **Viga**, que ali já usa a seção e a armadura da baldrame. Clique as duas pontas de cada viga.

No projeto que ainda não tem a Fundação, ela é criada 0,30 m abaixo do pavimento mais baixo, e os outros pavimentos não se mexem.

**A viga baldrame acompanha a parede:** cada viga criada sob uma parede fica ligada a ela. Mude a **Base** da parede (nas Definições ou na Infobox, por exemplo −30 cm) e a viga desce junto, com o topo sempre na base da parede, no 3D, nos cortes, nas fachadas e nos quantitativos. A viga desenhada uma a uma sobre o eixo de uma parede também se liga sozinha, e as vigas baldrame dos projetos de antes passam a acompanhar a parede ao abrir o arquivo. O topo da viga ligada fica **sempre** na base da parede: nas **Definições** da viga, o **Subir ou descer** aparece travado (para mudar a altura, mude a Base da parede). **Acompanhar a base da parede** mostra a ligação; só desmarcando a viga fica solta, na altura que você digitar.

### Perfis complexos e sancas

![O Gestor de Perfil: a lista dos perfis, a prévia e onde cada um se usa.](manual/gestor-de-perfil.jpg?v=88bfdb00)

**Perfil complexo** (como o do Archicad: Opções ▸ Perfis Complexos): a seção desenhada (uma ou mais tramas), usada na **parede**, na **viga**,
no **pilar** e na **sanca**. O projeto novo traz alguns prontos (sancas, tabica, moldura de forro, pilar em L e em T, viga T, mureta com chapim).

**Criar ou editar um perfil:**
1. **Opções ▸ Perfis Complexos ▸ Gestor de Perfil…** À esquerda, a lista: **Novo**, **Duplicar**, **Capturar** e **Apagar**. No meio, a
   **prévia** do perfil escolhido (a **cruz vermelha é a origem**: na parede, o eixo na base; na viga, o eixo na cota de referência; no pilar,
   o centro; na sanca, o canto da parede com o forro). À direita, o **Nome** e **Usar com** (Paredes, Vigas, Pilares, Sancas e molduras do
   forro). A janela se **estica pelo canto de baixo à direita** (a prévia cresce junto); o botão **⛶ Enquadrar**, no canto de cima ao lado do ✕ (ou o duplo clique na barra), faz ela ocupar a tela, e de novo volta ao tamanho de antes. Na prévia, a **roda do mouse** aproxima e afasta em volta do cursor, o **arrasto** move a vista, e os botões **−**, **+** e **Ajustar** (o perfil inteiro) ficam ao lado do Editar…. **OK** grava; **Cancelar** desiste.
2. **Editar…** (ou o duplo clique no nome ou na prévia). No editor, o **osnap pega a origem** (a cruz vermelha), como as pontas do desenho abre o perfil no **Editor de Perfil**, na **tela do desenho** (a aba *Perfil: nome*),
   como o Archicad: uma tela de desenho 2D de verdade, do tamanho da janela, com o zoom, o osnap, o Ortogonal, as medidas digitadas e **todas
   as ferramentas 2D**: Linha, Polilinha, Retângulo, Círculo, Elipse, Arco, Cota, Texto, e **Mover, Copiar, Rotacionar, Espelhar, Fillet,
   Trim, Extend, Dividir, Offset, Stretch**. As de modelagem (Parede, Laje...) não valem ali (o aviso diz).
3. **Só as TRAMAS entram no perfil** (como no Archicad): desenhe a seção com as linhas e, com a ferramenta **Trama**, **clique dentro** de cada
   área fechada (ou desenhe o contorno ponto a ponto). Uma trama dentro de outra vira **furo** (o tubo, a moldura vazada, o **pilar oco**: o perfil circular com o círculo de dentro, aplicado ao pilar, sai vazado na planta, no 3D, no corte e no concreto). As linhas, as cotas e
   os textos ficam como **apoio** do desenho e são guardados com o perfil.
4. **Selecione uma trama** para escolher a **Trama** e a **Cor** (nos cortes e na planta) e, em *No perfil*, o **Material (nome)** e o
   **Material no 3D**.
5. **Salvar Perfil** (no painel da direita) passa as tramas ao perfil, e as paredes, vigas, pilares e sancas que o usam recebem a forma nova.
   **Fechar o editor** volta à planta (sem salvar, o desenho fica no editor e o aviso lembra). **Gestor de Perfil…** volta à lista.

**Um desenho da planta como perfil:** desenhe a seção na planta (linhas, polilinhas, retângulos, círculos ou tramas), selecione e escolha
**Opções ▸ Perfis Complexos ▸ Capturar Perfil da Seleção** (ou **Capturar** no Gestor): as áreas que o desenho fecha viram as tramas de um
perfil novo, *Personalizado*, que abre no Editor de Perfil com o desenho junto (a origem no canto de baixo à esquerda: leve o desenho até a
cruz com o **Mover**). Com uma parede, uma viga ou um pilar selecionado, a seção dele. Também vale copiar na planta (**Ctrl+C**) e colar no
editor (**Ctrl+V**).

**Usar o perfil:** selecione o elemento, abra **Definições…** e escolha: na **parede**, o **Perfil complexo** (a altura e a espessura saem do
perfil; as portas e janelas recortam o perfil; os cantos em meia-esquadria); na **viga**, a **Seção** (Retangular ou um perfil); no **pilar**,
a **Seção** (Retangular, Circular ou um perfil). Aparece no **3D**, no **corte**, na **fachada** e nos **quantitativos** (o concreto pela área da
seção). Na planta, a parede com perfil aparece com a largura total do perfil.

**Sanca e moldura do forro** (o Archicad faz com a viga de perfil complexo; aqui o comando a põe sozinha):
1. **Modelagem ▸ Sanca e moldura do forro**. No painel: o **Perfil** (os que têm Usar com Sancas), **Desenhar**: **Pelo ambiente** ou **Livre**,
   e **Subir ou descer do forro**.
2. **Pelo ambiente:** leve o cursor para dentro do ambiente (o contorno aparece tracejado) e clique: a sanca corre por todo o perímetro, na
   face de dentro das paredes. **Livre:** clique nos cantos; clique no primeiro canto para fechar, ou **Enter** para terminar aberta.
3. A altura: o **forro** é o fundo da laje que cobre o ambiente (sem laje, o teto do pavimento), mais o Subir ou descer.
4. Cada trecho é uma viga com o perfil: mude o perfil, a altura e o material nas **Definições** dela; os cantos saem em meia-esquadria. Nos
   **quantitativos**, em metros, por perfil (*Sancas e molduras do forro*); não entram no concreto.

### Brises e painéis

O ripado de madeira, o brise de alumínio e o painel de ripas metálicas, como a Parede Cortina do Archicad faz com as lâminas; aqui é um
elemento só, posto pela linha. Passo a passo:
1. **Modelagem ▸ Brises e painéis**. No painel da ferramenta, o **Modelo** (Ripado vertical de madeira 5 × 2,5 cm, Ripado vertical largo,
   Brise vertical de alumínio a 45°, Aletas verticais, Brise horizontal de alumínio, Brise horizontal de madeira, Painel de ripas metálicas
   pretas) ou **Personalizado**.
2. **Lâminas**: **Em pé (vertical)** ou **Deitadas (horizontal)**. A **Seção da lâmina**: **Retangular** (a **Largura** e a **Espessura**) ou
   um **perfil complexo** do projeto (Opções ▸ Perfis Complexos: um T, um tubo, uma aleta curva); com o perfil, as medidas vêm dele.
3. O **Espaçamento, eixo a eixo**, o **Ângulo da lâmina** (0° = a face no plano do painel; 90° = as aletas de frente), a **Altura** (das lâminas
   em pé, ou do painel deitado), a **Base acima do piso**, o **Material (3D)** e a **Cor na planta e no corte**.
4. Clique o **começo** e o **fim** da linha do painel: as lâminas ficam centradas nela; a primeira e a última nas pontas, e o espaçamento se
   ajusta para caber. A prévia mostra as lâminas antes do segundo clique. O **Ortogonal**, o **Polar** (0°, 15°, 30°, 45°... como na parede), as
   **linhas-guia** e o osnap valem do primeiro clique; digite um número para o **comprimento** exato (Enter).
5. Selecionado, os **pontos quentes** são os da polilinha: o das pontas e dos cantos **anda** (estica ou encurta); o do **meio de cada trecho** abre a
   paletinha: **mover o trecho**, **ponto novo** (o brise vira uma polilinha, em L ou em V) ou **curvar** (o trecho em arco). As lâminas seguem o
   caminho: em pé, uma a uma, giradas pela curva; deitadas, as réguas correm pelo caminho, com as emendas em meia-esquadria.
- Selecionado, o painel mostra nas **Definições** o editor do brise (o Modelo, as medidas, o espaçamento, o comprimento); mudar refaz as
  lâminas. Os pontos quentes, o **Mover**, o **Rotacionar** e o **Ctrl+Z** são os de sempre.
- Aparece na **planta**, no **3D**, no **corte** e na **fachada**. Nos **quantitativos**, sai da estrutura e entra em **Esquadrias**, em metros de
  lâmina: *Brises e painéis: Ripado vertical de madeira (lâmina de 5,0 × 2,5 cm)*.

### Janela de Canto

Como a ferramenta Janela de Canto do Archicad: a mesma janela nas duas paredes de um canto, sem a parede no canto. Passo a passo:
1. **Modelagem ▸ Janela de Canto**. No painel, a **Janela** (as janelas da lista), a **Largura em cada parede**, a **Altura** e o **Peitoril**.
2. Clique numa parede reta, **perto do canto**: o programa acha o canto mais perto e põe a janela nas duas paredes, cada uma chegando à ponta.
   A prévia mostra os dois vãos.
3. O canto fica aberto no **3D**, no **corte** e na **planta**; na planta, o desenho das duas se encontra na meia-esquadria.
- Uma Janela de Canto por canto, só no canto de **duas** paredes retas (não em linha, não curvas, sem perfil complexo).
- Cada uma estica sozinha pelo ponto quente da ponta de fora. Levada para longe do canto, vira uma janela comum (o par volta a ser de
  canto se ela voltar à ponta).
- A **Largura** digitada (na Infobox ou nas Definições) cresce sempre para o lado da parede: a ponta do canto fica no canto, seja qual for o
  sentido em que a parede foi desenhada.

**Vigas de respaldo** (a viga no topo das paredes, feita sozinha; o Archicad não tem o comando):
1. Abra o pavimento das paredes (por exemplo o **0. Pav. Térreo**) e escolha **Modelagem ▸ Vigas de Respaldo…**
2. A **Seção**: de fábrica, a **largura é a espessura da parede menos o reboco dos dois lados** (1,5 cm de cada lado: a parede de
   15 cm leva a viga de 12 cm; a de 20 cm, a de 17 cm; a composta pela soma das camadas) e a **altura é 30 cm**. Desmarque a caixa
   para digitar uma largura só. O que você digita fica para a próxima vez.
3. Escolha **onde**: **No topo de todas as paredes do pavimento** (o aberto) ou **No topo das paredes selecionadas**.
4. Clique em **Criar sobre as paredes**: cada parede recebe uma viga pelo eixo, com o **topo no topo da parede**, de cima para baixo
   (a de altura fixa, no topo dela). Os cantos ficam cheios; pedir de novo não duplica; **Ctrl+Z** tira.
5. As vigas são iguais às da ferramenta **Viga** (as mesmas Definições: armadura, trama, planta, âncora): mude a seção, a altura e o
   resto nas **Definições** de cada uma. Ou clique em **Desenhar uma a uma**: a ferramenta **Viga** já com esta seção.

**As planilhas** (**Documentação ▸ Quantitativos…**, também no CSV, no XLSX e na prancha):
- **Vigas baldrame — concreto e armadura**, **Pilares — concreto e armadura** e **Vigas — concreto e armadura**. Uma linha por peça (VB1, P1, V1…, ou o nome dela) com: o pavimento, a seção, a altura ou o comprimento, o concreto, as longitudinais (quantidade, bitola, o comprimento de cada uma e o total, as barras de 12 m), os estribos (bitola, espaçamento, um estribo, a quantidade, o total, as barras de 12 m) e o aço em kg. Há uma linha de total.
- **Aço — resumo por bitola**: o que comprar, por aço (CA-50 e CA-60) e bitola. Tem o comprimento, as barras de 12 m (pelo total, aproveitando as sobras de uma peça na outra), a massa por metro e o peso.
- Na tabela **Concreto**, as vigas baldrame ficam numa linha própria.
- As planilhas não somam perdas: acrescente a margem do orçamento.

### Blocos, brocas e a verga de cada esquadria

![A planta da fundação: os blocos, as brocas, os pilares e as vigas baldrame, com a grelha.](manual/planta-fundacao.jpg?v=ed74c961)

Os blocos e as brocas nascem na layer **Fundação** (os pilares e as vigas continuam na Estrutura). O projeto de antes ganha essa layer ao
abrir, e os blocos e brocas que estavam na Estrutura vão para ela, visíveis ou ocultos como estavam em cada combinação.

**Bloco sobre estacas:**
1. **Modelagem ▸ Bloco sobre Estacas.**
2. Leve o cursor até um pilar. Ele acende, com o bloco que vai entrar. Na Fundação, os pilares do pavimento de cima aparecem tracejados.
3. Clique. O bloco entra pelo eixo do pilar, no pavimento **Fundação**. O topo fica no topo do baldrame, que é a base do pilar.

**Cotar a planta de fundação:** com a ferramenta **Cota**, no pavimento Fundação, o cursor atrai o **eixo** de cada estaca e de cada broca, o centro do bloco, os cantos e o meio dos lados dele.

**Broca:** **Modelagem ▸ Broca** e o clique no pilar. A broca entra no eixo dele com o topo na **base da viga baldrame** que passa sobre o pilar (desde 09/12/2026: a baldrame é concretada sobre as brocas); sem baldrame ali, na base do pilar. Cada pilar recebe uma fundação só.

**A prévia do bloco de divisa** (desde 09/12/2026): com o Lote desenhado e o **Bloco de divisa** em *Automática (pelo lote)*, o bloco que aparece na ponta do cursor já é o que vai entrar, para dentro do lote.

**Os pilares na planta da Fundação** (desde 09/12/2026): o pilar do Térreo com a **Base** abaixo do piso (−30 cm, tocando o topo da viga baldrame) aparece cortado na planta da Fundação, como o pilar que sobe aparece na planta de cima. Só é desenhado ali: para mudá-lo, vá ao Térreo.

**As medidas** (selecione e clique em **Definições…**):
- **Bloco:**
  - o número de estacas (1 a 4), a altura, a largura e o comprimento;
  - a distância entre estacas (eixo a eixo; o padrão é 3 diâmetros) e a da estaca à face do bloco (padrão 15 cm);
  - **Girar o bloco 90°**.
  - Com 2 estacas, elas ficam na direção do lado maior do pilar. Com 3, o bloco é o triângulo de cantos cortados.
- **Bloco de divisa:** quando o pilar está na divisa do terreno, o bloco não pode ficar centrado. Escolha o lado: a face do bloco encosta na face do pilar, e as estacas ficam para dentro. O pilar fica fora do centro das estacas, e por isso o bloco de divisa precisa de uma **viga alavanca** (de equilíbrio) até o bloco de um pilar interno. Desenhe-a com a ferramenta **Viga** na Fundação.
- **Estacas e broca:** diâmetro e profundidade.
- **O topo:** **Subir ou descer o topo** muda a cota do bloco ou da broca. O baldrame, o pilar e a Fundação também se mudam nos campos de cada um.
- **Armadura das estacas:** o comprimento da armadura (pode ser menor que a estaca), as barras longitudinais e a bitola, e os estribos com bitola e espaçamento. É a mesma conta do pilar redondo.
- A armadura do **bloco** não entra nos quantitativos, porque precisa do cálculo estrutural. O concreto do bloco entra.

**O Lote, o limite do terreno (desde 20/11/2026):** é por ele que o programa sabe onde está a divisa e põe o bloco de divisa sozinho.

1. **Modelagem ▸ Lote (Limite do Terreno)** (ou o botão **Lote** na caixa de ferramentas, no grupo Documentação).
2. No painel, **Como desenhar**: **Perímetro** (clique os cantos do terreno; clique de novo no primeiro canto, ou Enter, para fechar) ou
   **Retângulo** (clique dois cantos opostos, ou o primeiro canto e digite a frente e o fundo, com Tab entre os campos).
3. O lote fica **tracejado em laranja só na tela**: não sai na prancha, no PDF, no SVG, no DXF nem na imagem da planta humanizada. Ele vale em
   todos os pavimentos; um lote novo troca o anterior.
   **O osnap pega o lote:** os cantos, o meio de cada lado e qualquer ponto da borda atraem (a parede e o muro nascem na divisa).
4. Com o lote selecionado, o painel mostra a **área** e o **perímetro** e o tipo de cada lado: **Frente (rua)**, **Divisa lateral** ou
   **Divisa de fundo** (o lado mais baixo da planta nasce como a frente). Os cantos se movem pelos **pontos quentes**; Delete apaga.
5. A área vai para o campo **Área do Terreno** das Informações do Projeto (se ele estiver vazio ou tiver sido escrito pelo lote; o valor que
   você digitou lá fica).
6. **O bloco de divisa sozinho:** com o lote desenhado, o **Bloco sobre Estacas** que, centrado no pilar, passaria da linha do lote entra
   como **bloco de divisa** do lado da divisa (o aviso diz). No campo **Bloco de divisa** das Definições do bloco, **Automática (pelo
   lote)** é o padrão; escolher um lado (ou "Não") é a sua escolha, e o programa não mexe mais nela.
   **No canto do lote** o bloco passa das duas linhas: ele encosta nas duas divisas (a divisa de canto: à direita e acima, à esquerda e
   abaixo...), com 1, 2 ou 4 estacas. O de **3 estacas** gira sozinho para a face reta do triângulo encostar na divisa; no canto ele não
   cabe com o pilar dentro (o triângulo não tem canto em esquadro), e o aviso pede 1, 2 ou 4 estacas.
7. **Modelagem ▸ Rever as Divisas dos Blocos** refaz a divisa dos blocos automáticos (os de antes do lote também) e avisa quantos
   elementos (pilares, blocos, paredes) passam da linha do lote.
8. **Modelagem ▸ Converter Polilinha em Lote:** o levantamento do topógrafo em DWG/DXF: selecione a polilinha fechada (ou o retângulo) do
   terreno e ela vira o lote.

A viga alavanca automática e os recuos e índices (taxa de ocupação, aproveitamento) ainda não são feitos pelo lote.

**Verga e contraverga** (Definições da esquadria, seção **Verga/Contraverga**):
1. Marque **Verga** e **Contraverga** (só nas janelas), ou desmarque a que não vai existir.
2. **Tipo:**
   - **Concreto armado.**
   - **Junta armada (tijolinho pó de mico):** no lugar da peça de concreto, uma barra só na parede inteira, na altura da verga e na da contraverga. Escolha a bitola da barra; ela entra no aço. A barra **não passa** pelos vãos que ela cruzaria (a porta que atravessa a linha da contraverga) nem por dentro de uma **verga de concreto** na mesma altura: com a junta na janela e a verga de concreto ligada na porta ao lado, o trecho da verga da porta sai da barra, no 3D, no painel e nos quantitativos.
3. **Até:**
   - **Transpasse de cada lado.** O padrão é 30 cm; digite outro, se quiser.
   - **Até o pilar mais próximo, naquela parede.** O campo do transpasse fica apagado: a peça vai até o pilar. Se de um lado ainda não houver pilar, esse lado fica com o transpasse e o resumo diz isso. Quando o pilar entrar, a verga vai até ele sozinha.
   - **O vão vizinho:** a peça nunca atravessa outra esquadria da mesma parede que esteja na altura dela. Com a porta ao lado da janela, de topos iguais, a verga passa por cima da porta e vai até o pilar; a contraverga da janela, que está na altura da porta, para na beira dela. Vale também para o transpasse.
   - **A verga vizinha:** duas vergas da mesma parede, na mesma altura, nunca ocupam o mesmo trecho. Entram primeiro as que vão até o pilar, depois as mais compridas. Se a janela vai de pilar a pilar por cima da porta e do vão, a verga deles fica **coberta** (o resumo da porta diz isso) e não conta de novo no concreto nem no aço. Duas janelas próximas, no transpasse, se encontram: o lado encurtado aparece como "verga vizinha".
4. **Largura:**
   - Vazia, ela é automática: indo até o pilar com armadura convencional, é a face do pilar virada para a verga (a menor dos dois lados); senão, a espessura da parede.
   - Digitada, vale o número.
   - Nunca passa da espessura da parede.
5. **Alturas** da verga e da contraverga: 10 cm, o padrão do projeto.
- Os campos sempre mostram o valor que vale: o digitado ou o padrão (o transpasse e as alturas do projeto, a largura automática). Apague o campo para voltar ao padrão.
6. **Armadura:**
   - **Convencional:** barras e estribos, como a viga.
   - **Treliça:** escolha o modelo; entra só o comprimento.
7. Embaixo, o resumo: o comprimento, até onde vai de cada lado, a seção e o concreto.

**Ver as vergas no 3D:** elas são modeladas sozinhas, dentro da parede, com a mesma conta das planilhas.
1. Abra o **3D**.
2. Clique em **Layers** e marque **Arame** na layer das paredes. Feche.
3. As paredes ficam só com as arestas, e aparecem dentro delas, em concreto, a verga e a contraverga de cada esquadria; a junta armada aparece como a barra de aço, partida onde cruza um vão.
4. Mexeu na esquadria, no pilar ou na parede (andar, alargar, trocar o transpasse por "até o pilar", desligar a contraverga), o 3D se refaz com as vergas no lugar novo.
- Com a parede maciça elas ficam escondidas e nem entram no 3D: o programa não fica mais pesado.
- Clicar numa verga seleciona a esquadria dela, para abrir as Definições.
- As vergas seguem a layer da estrutura (a dos pilares): com ela oculta, somem; com ela em Arame, ficam só com as arestas.
- No corte e na elevação, nada muda.

**Selecionar e editar no 3D:** o clique no **bloco**, nas **estacas** ou na **broca** seleciona a fundação (e o pavimento passa a ser a Fundação). Depois, **Definições…** para as medidas e o **Mover** do 3D, como no pilar.

**As planilhas:**
- **Blocos e brocas — concreto e armadura das estacas:** peça por peça, com o concreto do bloco e das estacas e a armadura delas.
- **Vergas e contravergas — concreto e armadura:** peça por peça, com o lado que vai até o pilar.
- **Treliças das vergas e contravergas:** por modelo, com o comprimento e as barras de 12 m.
- **Junta armada:** a barra por parede e por linha.
- Tudo isso entra também no **resumo do aço** e na tabela **Concreto**. Quando o baldrame passa por cima do bloco, o pedaço comum conta uma vez só.

### Escadas

![Escada e rampa em U na planta, com os guarda-corpos.](manual/escadas-planta.jpg?v=d080da5b)

A ferramenta **Escada** (tecla **U**, na Construção) faz a escada **reta**, **em L** ou **em U**, já
calculada pela **fórmula de Blondel** (63 cm ≤ 2e + p ≤ 64 cm, com e = espelho e p = piso). Você não
digita número de degraus: o programa mede o **desnível entre os pavimentos** e divide em espelhos iguais
de no máximo 18 cm; o piso sai da fórmula. **Se a altura do pavimento mudar, a escada se refaz sozinha**
— mais ou menos degraus, o espelho e o piso novos, o lance mais comprido ou mais curto.

Exemplo: pé-direito de 2,80 m → **16 espelhos de 17,5 cm** e **piso de 28,5 cm** (2 × 17,5 + 28,5 = 63,5 cm ✓).

**Passo a passo — uma escada em L que sobe para o pavimento de cima:**
1. Fique no pavimento de onde a escada **sai** (o térreo, por exemplo).
2. Clique em **Escada** (ou aperte **U**). O painel da direita mostra as opções e o **cálculo**.
3. Em **Forma**, escolha **Em L**. Em **Sentido**, **Sobe** (para o pavimento de cima) ou **Desce** (para o
   de baixo — só aparece quando existe um pavimento abaixo).
4. Em **Volta**, diga para que lado ela vira (**à esquerda** ou **à direita**) e, em **Degraus no
   patamar**, **1** (patamar plano) ou **2** (o patamar repartido na diagonal, em leque).
5. Confira a **Largura** (1,20 m de início) e o quadro do cálculo: desnível, espelhos, piso, 2e + p e
   se está dentro de Blondel. O que sair da norma aparece **em vermelho**.
6. Na planta, clique o **meio do primeiro degrau** e depois clique para onde o **primeiro lance** vai: o
   **ortogonal**, o **polar** e o **osnap** valem a partir do primeiro clique (com o ortogonal ligado, a
   escada sai exatamente na horizontal ou na vertical). Para um **ângulo exato**, depois do primeiro
   clique **digite o ângulo** em graus e **Enter** (0 = para a direita, 90 = para cima, 180 = para a
   esquerda, 270 = para baixo). Pronto: a escada nasce inteira, com o patamar e o segundo lance.
   Depois, o campo **Rumo do 1º lance (°)**, no painel da escada selecionada, gira a escada para o ângulo
   digitado.

**As opções (no painel da ferramenta e no da escada selecionada):**

| Opção | O que faz |
|---|---|
| **Forma** | Reta, Em L, Em U, Três lances ou Helicoidal. |
| **Sentido** | Sobe para o pavimento de cima ou desce para o de baixo. |
| **Volta** (L e U) | O lado para onde ela vira. |
| **Degraus no patamar** | L: 1 (plano) ou 2 (leque na diagonal). U: 1, 2 ou 3 (leque a partir do meio do patamar). |
| **Pisos no 1º lance** (L e U) | Vazio = a metade; digite para pôr mais degraus num lance que no outro. |
| **Vão entre os lances** (U) | O espaço entre os dois lances (10 cm de início). |
| **Largura** | A largura da escada. |
| **Espelho máximo** | 18 cm de início: o programa usa o menor número de espelhos que fica abaixo disso. |
| **Piso** | Vazio = pela fórmula de Blondel; digitado, ele é **conferido** (aviso fora de 28 a 32 cm ou fora de Blondel). |
| **Estrutura** | **Monolítica** (laje inclinada por baixo), **Cascata** (plissada: a chapa dobrada — o espelho fica por baixo da chapa do piso; no alto, a laje), **Flutuante** (só os pisos, em balanço) ou **Com viga central** (espinha de peixe). Cada uma com a sua espessura (e a viga com largura e altura). |
| **Materiais** | O acabamento do **piso** (pisada) e do **espelho**, da biblioteca do projeto (granito, madeira...). Vão para o 3D e para o quantitativo. |
| **Numerar os degraus** | Liga e desliga os números (1 no primeiro degrau de baixo). |
| **Linha de piso** | A linha no eixo da escada, com o **círculo** onde se começa a andar e a **seta** onde se chega, e a letra **S** (sobe) ou **D** (desce). |
| **Mostrar nos pavimentos** | Só no atual, no atual e no de cima, no atual e no de baixo, ou em todos. De início, no atual e no pavimento aonde ela chega. |

**Osnap e linhas-guia:** os cantos, o meio e a aresta de cada degrau, do patamar e do leque atraem o cursor
(também a escada de outro pavimento que aparece na planta) — para desenhar, cotar e pôr a linha-guia em cima
da escada.

**Na planta:** no pavimento de onde ela **sobe**, os degraus abaixo do **plano de corte** (1,50 m) saem
cheios e os de cima **tracejados**, com a **linha de quebra** — e a linha de piso com **S**. No pavimento
de onde ela **desce** (o de cima, para a escada que sobe), ela aparece inteira, vista de cima, com **D**.

**Os grips do lance** — com a escada selecionada, cada lance tem um grip no **início**, no **meio** e no
**fim** (o início do 1º lance é a origem). O início e o fim são as pontas do lance: elas ficam paradas quando
você mexe no meio.

**Patamares — no meio do lance e empurrados pelos grips** (como no Archicad):

- **Patamar no meio de um lance** (reta, L ou U): selecione a escada e, no painel, em **Patamares**, clique
  **Patamar no meio do lance 1** (ou 2). O patamar entra no meio do lance, com a largura da escada de
  comprimento, e **conta como um degrau**: a escada de 15 degraus fica 7 + patamar + 7 (a numeração pula o
  patamar). **Tirar o patamar do lance** desfaz.
- **Empurrar** — os grips das pontas e dos patamares abrem a **paletinha** com dois modos:
  - **Esticar** (a pisada estica ou encurta): o número de degraus de cada trecho fica; a pisada de um lado
    encurta e a do outro estica (o painel avisa se sair de Blondel).
  - **Redistribuir** (a pisada fica a de Blondel): os degraus **passam de um trecho para o outro**, de uma
    pisada em uma; o total fica o mesmo e a numeração se refaz sozinha.

**Passo a passo — subir o patamar do meio da escada reta:** selecione a escada → pegue o grip do **patamar**
→ na paletinha, **Redistribuir** → leve para cima duas pisadas e clique: o trecho de baixo fica com 9 e o de
cima com 5 (era 7 e 7), a pisada continua 28,5 cm e a chegada não sai do lugar. Com **Esticar**, os dois
trechos ficam com 7 e as pisadas de baixo esticam e as de cima encurtam.

**As bordas, o comprimento, o desvio e a curva do patamar do meio** (na reta, na L e na U):
- O patamar do meio tem um grip em **cada borda** (a de baixo e a de cima). Puxar uma borda para fora
  **cresce** o patamar (para dentro, encolhe): em **Esticar**, as pisadas daquele lado encurtam (ou esticam);
  em **Redistribuir**, a pisada fica a de Blondel e os degraus daquele lado passam para o outro.
- O **comprimento do patamar** (1,20 m de padrão — a largura da escada) também se digita no painel, em
  *Comprimento do patamar do lance N*.
- No grip do **centro** do patamar, a paletinha tem também **Desvio** (a escada dobra no patamar, que vira a
  peça do canto) e **Curva** (o lance todo curva, com o patamar dentro) — o começo e a chegada ficam parados.

**Patamar no início e no fim** (reta, L e U): no painel, em *Patamares*, marque **Patamar no início** (o
primeiro degrau vira um patamar — o "primeiro degrau grande") e/ou **Patamar no fim** (o último degrau vira o
patamar de chegada). Cada um ocupa o lugar de um degrau (o total continua o mesmo) e tem o comprimento dele
(1,20 m de padrão) no campo logo abaixo. Vale junto com o patamar do meio e o da volta.

**O círculo e a seta da linha de piso:** em *Desenho na planta*, **Círculo** (o diâmetro do círculo onde a
escada começa) e **Seta** (o comprimento da seta onde ela chega), em **mm no papel** — 2,4 e 3 de padrão; saem
do mesmo tamanho impresso em qualquer escala.

**Na escada em L e em U** (com o patamar da volta plano):

| Grip | Esticar | Redistribuir |
|---|---|---|
| **1** — o começo | o começo anda e as pisadas do 1º lance esticam ou encurtam | o 1º lance perde (ou ganha) degraus e o 2º ganha (ou perde); o patamar fica |
| **2** — a entrada do patamar (fim do 1º lance) | puxado para trás: o patamar cresce e as pisadas do 1º lance encurtam | o patamar cresce e os degraus passam do 1º para o 2º lance |
| **3** — a saída do patamar (começo do 2º lance) | puxado para a frente: o patamar cresce e as pisadas do 2º lance encurtam | o patamar cresce e os degraus passam do 2º para o 1º lance |
| **4** — a chegada | o 2º lance estica ou encurta | o 2º lance ganha (ou perde) degraus e o 1º perde (ou ganha); o patamar fica |

Na **U**, o patamar cresce só do lado puxado. **Patamar da volta no tamanho padrão**, no painel, volta ao
quadrado; **Ctrl+Z** desfaz cada empurrão. Na origem e no começo do 2º lance a paletinha também tem
**mover** (leva a escada inteira).

**Curvar um lance** — passo a passo:
1. Selecione a escada (clique num degrau).
2. Pegue o grip do **meio do lance** e, na **paletinha**, escolha **Curvar** (o botão da direita).
3. Leve o cursor para o lado e clique: o lance vira o **arco que passa pelas duas pontas** e pelo ponto —
   o início e o fim **ficam parados**, os degraus do lance se espalham pelo arco (viram trapézios) e o resto
   da escada não sai do lugar.

**Desvio no lance** (o botão do meio da paletinha, como na parede e na linha): pegue o grip do meio, escolha
**Desvio** e clique: a linha de piso passa a ir do início até o **ponto de desvio** e dele até o fim, em dois
trechos retos — o lance "empurrado" para um lado, com as pontas paradas.

**Mover por qualquer grip:** com a escada selecionada, **todo grip** dela (o começo, o meio e o fim de cada
lance, o patamar e as bordas dele — na reta, na L e na U) tem **Mover** na paletinha (o primeiro botão): a
escada inteira anda, sem mudar de forma. Nas **bordas do patamar do meio** a paletinha tem também **Curvar** (o
lance curva com o patamar dentro), e na **chegada da escada reta com patamar**, **Redistribuir** (os degraus
passam do trecho de baixo para o de cima e o patamar fica no lugar — igual ao grip do começo).

**Esticar um lance:** puxe o grip do **fim** no rumo do lance (ou para trás): o lance fica mais comprido ou
mais curto, e o patamar e o 2º lance acompanham.

Como no Archicad, cada degrau fica no **esquadro da linha de piso** onde cai (na curva, radial — inclusive o primeiro e o último); no **desvio**, os degraus de cada trecho ficam no esquadro dele e só os da **dobra** viram peças de canto, em leque a partir do canto de dentro. Vale para as quatro estruturas.

**Monolítica com patamar:** a laje inclinada do lance encontra o patamar por baixo numa **cunha** de concreto
— a laje não se descola do patamar quando o espelho é mais alto que a espessura do patamar. Na escada
**curva** (e na L e na U curvas) o fundo da laje é uma superfície contínua (helicoidal), sem frestas entre os
degraus, e a cunha também liga o lance ao patamar.

**Numeração:** o patamar (do início, do meio, da volta ou do fim) também leva o número da pisada que ele ocupa.

**Editar um degrau** (a forma livre, como no Archicad) — passo a passo:
1. Selecione a escada e, no painel, em **Editar um degrau**, escolha o número do degrau (o **patamar**
   também está na lista, pelo número dele).
2. O degrau fica laranja e **só os grips dele** aparecem (os da escada somem enquanto você edita).
3. O grip de um **canto** leva só aquele canto; arraste e clique onde ele vai ficar (o osnap ajuda a
   encostar na borda da laje ou na parede).
4. O grip do **meio de um lado** leva o **lado inteiro**, paralelo a ele mesmo (os dois cantos juntos) —
   puxar o lado de cima aumenta só a pisada daquele degrau. Na **paletinha** desse grip, **canto novo**
   põe um canto ali (para um recorte ou um chanfro).
5. A forma fica guardada pelas **duas bordas** do degrau (a de baixo e a de cima): se a escada mudar (mover,
   girar, curvar, esticar), o degrau editado **vai junto** — na curva ele deforma com a escada e continua
   colado no degrau de baixo e no de cima (o patamar também). **Degraus na forma normal** desfaz tudo; escolha **— nenhum —**
   para sair da edição.

**As regras na Monolítica e na Cascata (plissada):** o degrau não pode invadir o vizinho.
- Num degrau **do meio** (e no patamar), as bordas que encostam no degrau de baixo e no de cima **não andam**:
  elas não têm o grip do meio, e os cantos delas só **escorregam ao longo da borda, para fora** da largura da
  escada. Os lados (esquerdo e direito) só vão **para fora**.
- No **primeiro** degrau, a borda da frente é livre: os cantos e o meio dela vão para fora e para trás (também
  na diagonal); a borda que encosta no 2 segue a regra acima.
- No **último** degrau, o fundo é livre: os cantos e o meio dele vão para fora e para a frente (também na
  diagonal); a borda que encosta no penúltimo segue a regra acima.
- Nada entra para dentro do degrau: puxado para dentro, o canto para na borda.

Na **Flutuante (balanço)** e na **Com viga central (espinha de peixe)** a edição é livre. As regras valem também
na escada curva, na L e na U (o patamar da volta inclusive).

Na **monolítica**, a parte do degrau editado que fica na largura da escada continua um degrau cheio, ligado à
laje do lance; o que passa da largura (as **abas**) sai como uma placa com a pisada e a espessura da laje.

**A chegada da escada curva** (a laje paralela à parede): com o lance curvado, o último degrau chega torto
em relação à borda da laje. No painel, em **Editar um degrau**:
- **Chegada no esquadro** — o último degrau vai até a borda da laje e o canto que não chegava fica em
  **ângulo reto** (a situação 1);
- **Chegada chanfrada** — o último degrau vai até a borda da laje com o lado em **diagonal** (a situação 2).

O canto que passava da borda é cortado nela. A borda da laje é a reta pela chegada, no esquadro do lance.

**Guarda-corpo e corrimão** — um elemento próprio, preso a um **lado** da escada (esquerdo ou direito de
quem **sobe**). Ele acompanha a escada: curvou, desviou, esticou, pôs patamar — o guarda-corpo se refaz;
voltou a reta, ele volta reto. Seis modelos: **Guarda-corpo (balaústres)**, **Com corrimão duplo (NBR 9050)**
(corrimãos a 70 e 92 cm), **Guarda-corpo clássico**, **De vidro (sacada)**, **De vidro com poste** e **De vidro com corrimão**.

Passo a passo — pôr o guarda-corpo:
1. **Na escada nova:** no painel da ferramenta Escada, em **Guarda-corpo / corrimão**, escolha o **Lado**
   (esquerdo, direito ou os dois) e o **Modelo** — toda escada desenhada já sai com ele.
2. **Na escada pronta:** selecione a escada, escolha o **Modelo** e clique **Lado esquerdo**, **Lado direito**
   ou **Os dois lados**. Clicar de novo num lado que já tem guarda-corpo só troca o modelo.

Passo a passo — editar o guarda-corpo:
1. Clique na **linha do guarda-corpo** na planta (as duas linhas finas junto à borda da escada; com o **Tab**
   alterna entre ele e a escada) — ou clique nele **na vista 3D**: o painel é o mesmo, e o **Del** também apaga.
2. No painel: **Modelo**, **Lado**, **Altura** (do bocel do degrau; 1,10 m de padrão), **Recuo da borda**
   (5 cm) e, nos de balaústre, o **Espaçamento dos balaústres** (11 cm).
3. **Postes do guarda-corpo** (nos modelos com poste): o **Vão máximo entre os postes** e o **Pé dos postes**.
   Os postes ficam sempre no **meio da pisada** (nunca na quina do degrau) e nos cantos da volta, com o pé
   **no piso** debaixo deles. O ajuste do pé desce (negativo, embutido no degrau) ou sobe só o pé — o topo
   continua no corrimão. No **corrimão duplo (NBR 9050)**, o **Prolongamento do corrimão nas pontas** (30 cm).

No patamar o corrimão não dá degrau: ele chega no patamar e sobe numa rampa até o lance seguinte. O vidro
do **vidro com poste** e do **vidro com corrimão** desce em degraus até as pisadas (não fica flutuando).
4. **Del** tira só o guarda-corpo; apagar a escada tira os guarda-corpos dela. Copiar a escada copia os
   guarda-corpos; espelhar troca o lado (ele fica do mesmo lado no desenho). No 3D o vidro sai transparente
   e o metal em ferro; no corte e na fachada ele aparece com a escada. Fica na layer **Escadas**.

No lance curvo, com desvio ou esticado, os degraus dividem a **linha de piso** em partes iguais; se o piso
ali sair de 28–32 cm ou de Blondel, o painel avisa em vermelho (*Lance 1: piso de ... na linha de piso*).
Para **desfazer**: no painel da escada, **Lance 1 reto de novo** (tira a curva ou o desvio) e **Lance 1 no
comprimento de Blondel** (tira o esticado) — ou **Ctrl+Z**.

**No resto do programa:** a escada entra no **corte** (com a trama de concreto), na **fachada**, no **3D**
(com o material do piso e do espelho), na **prancha**, no **PDF** e no **DXF**, e no **quantitativo** (a
tabela **Escadas**: espelhos, espelho, piso, 2e + p, área de pisos e de espelhos, concreto). Ela fica na
layer **Escadas**, e Mover, Copiar, Rotacionar, Espelhar, Stretch, Del, Ctrl+A e Levar/Copiar para outro
pavimento valem para ela.

### Rampas

A ferramenta **Rampa** (tecla **⇧U**, em **Construção**) faz a rampa de um pavimento ao outro com tudo o que a
escada tem: forma **reta, em L ou em U**, lances que **curvam** e **desviam** pelos grips, **patamares** (no
meio, no início, no fim e na volta), o **guarda-corpo** e o mesmo desenho na planta, no corte e no 3D. O
comprimento sai do **desnível** entre os pavimentos e da **inclinação** (NBR 9050: no máximo **8,33 %**);
mudou a altura do pavimento, a rampa se refaz.

1. Escolha **Rampa** (⇧U). No painel: forma, sentido (sobe/desce), largura (NBR 9050: no mínimo 1,20 m),
   **Inclinação (%)**, a estrutura (**Laje inclinada** ou **Maciça**, cheia até o piso), o material do piso e o
   **guarda-corpo** — de padrão, o **corrimão duplo** dos dois lados (a NBR pede corrimão a 70 e a 92 cm nos
   dois lados da rampa); escolha *sem guarda-corpo* se não quiser.
2. Escolha o **Modo**:
   - **Até um pavimento** (pela inclinação — NBR 9050): em *Até o pavimento*, o de cima (o padrão) ou outro
     mais acima (ou abaixo, na que desce); o comprimento sai do desnível e da **Inclinação (%)**.
   - **Livre**: a rampa tem o **Comprimento da rampa** (em planta, só a parte inclinada) e o **Desnível** que
     você quiser (vazio = até o pavimento vizinho) — a inclinação sai deles. Fora dos 8,33 % a rampa sai do mesmo
     jeito; o painel só avisa. Na rampa reta, o **segundo clique** já dá o comprimento.
3. Clique o **meio do começo da rampa** e depois o **rumo** (ou digite o ângulo) — na livre reta, o **fim**.
4. O **guarda-corpo** acompanha a rampa sozinho: mudou o comprimento, a inclinação, o modo, o pavimento de
   chegada, curvou, desviou ou pôs patamar — ele se refaz.
5. Selecionada, o painel mostra o desnível, a inclinação de verdade, o comprimento em planta e **avisa a NBR
   9050**: inclinação acima de 8,33 %, largura abaixo de 1,20 m e o **patamar** que falta (com 8,33 %, um a cada
   0,80 m de desnível; com até 6,25 %, a cada 1,00 m; com até 5 %, a cada 1,50 m). Use **Patamar no meio do
   lance**, ou a forma em L ou em U, para resolver.
6. Os grips são os da escada: o do meio do lance **curva** ou **desvia** (a paletinha), o do fim **estica**
   (a inclinação muda: o painel avisa se passar de 8,33 %), os do patamar empurram o patamar.
7. **No 3D, no corte e na fachada** a rampa sai **lisa** (também curva ou com desvio): só as quinas — a borda, os lados, o começo e o fim —, sem as linhas dos pedaços nem dos triângulos da curva.
   **Na planta:** o contorno da rampa (sem as divisões), a linha com a **seta** e o **S/D**, e a
   **inclinação** (i = 8,33 %) ao lado; acima do plano de corte, tracejada, como a escada.
8. **No quantitativo:** a tabela **Rampas** (forma, estrutura, inclinação, comprimento, largura, piso e
   concreto), separada da tabela das escadas.

### Guarda-corpo livre e as espessuras

![No 3D: a rampa com corrimão duplo, a escada com guarda-corpo clássico e de vidro, e o guarda-corpo livre na borda da laje.](manual/escadas-3d.jpg?v=bc3699d3)

**O guarda-corpo LIVRE** — fora da escada: na sacada, na borda de um mezanino, num caminho qualquer. Ferramenta
**Guarda-corpo** (tecla **⇧H**, em **Construção**):
1. No painel: o **modelo**, a **altura** e a **elevação** (o pé acima do piso).
2. **Desenhar:** clique os pontos do caminho; **Enter** termina; clicar no **primeiro ponto** fecha; **Esc**
   volta um ponto.
3. **No contorno da laje:** em *Como*, escolha *No contorno da laje* e clique na laje — o guarda-corpo vai no
   contorno dela, na altura do **topo** da laje, recuado da borda (*Recuo da borda da laje*). Os lados
   **encostados em parede** ficam de fora (a sacada: só os lados livres); desmarque *Pular os lados encostados
   em parede* para o contorno inteiro. Com a laje selecionada, o botão **Guarda-corpo no contorno** faz o mesmo.
4. **Curvar e desviar:** selecionado, os grips são os da polilinha — o do **vértice** anda; o do **meio de um
   lado** abre a paletinha: **mover** o lado, criar um **vértice** (um ponto de desvio de direção) ou
   **curvar** (o arco passa pelo ponto). Mover, Copiar, Rotacionar e Espelhar valem para ele.
5. Nos cantos, as barras se encontram em **meia-esquadria**; num caminho fechado não há pontas.
6. **Deslocamento do eixo:** no painel da ferramenta (antes de desenhar) ou no do guarda-corpo selecionado,
   digite a distância e escolha **Para a esquerda** ou **direita** (de quem desenha, andando do primeiro ponto
   para o último). O guarda-corpo inteiro sai **paralelo** aos pontos clicados, afastado deles — os cliques
   ficam na borda da laje e o guarda-corpo, por exemplo, 5 cm para dentro. No contorno da laje, o mesmo campo
   é o recuo da borda (esquerda = para dentro da laje).

**O deslocamento no guarda-corpo da escada e da rampa:** selecione o guarda-corpo; além do **Recuo da
borda**, o **Deslocamento do eixo** empurra o guarda-corpo todo para a **esquerda** ou a **direita** de quem
sobe — e ele continua acompanhando a escada ou a rampa quando ela muda.

**As pontas limpas** (todo guarda-corpo, da escada, da rampa ou livre): o corrimão, as travessas, as barras
e o vidro param na face do **primeiro e do último poste** — nada sobra para fora. Os **balaústres** ficam só
entre os postes, repartidos por igual em cada vão. O **corrimão duplo** prolonga 30 cm nas pontas (NBR 9050) e
termina com a **volta**: os dois corrimãos unidos na ponta, sem ponta solta.

**As espessuras das peças:** selecione o guarda-corpo; em **Espessuras das peças**, só as do modelo dele —
**poste** (seção), **corrimão** (largura e altura), **travessa de baixo**, **balaústre**, **barras
intermediárias** e **corrimão de mão** do duplo, **vidro**, **perfil da base** do de vidro. **Espessuras padrão
do modelo** volta ao padrão.

### Telhados: em que piso ele fica (como no Archicad)

O telhado fica **no piso em que você o desenha**, e a cota dele é o **Apoio** (o afastamento do piso; no Archicad, *Afastamento do Eixo*), que aparece na Infobox e nas Definições, junto com a **Cota do apoio**. Se o piso for redefinido em Pavimentos, o telhado vai junto. Os nomes dos pisos são livres: **"Cobertura" não precisa ser um piso específico**, e você pode ter quantos telhados quiser, cada um no seu piso.

**Passo a passo: pavimento superior parcial, com dois telhados**
1. Em **Modelagem ▸ Pavimentos…**, deixe Térreo, 1º Pavimento e Cobertura (renomeie a Planta Cobertura e crie um piso a mais).
2. Desenhe as paredes do Térreo e, no 1º Pavimento, só a parte que existe em cima.
3. Vá para o **1º Pavimento**, ative o **Telhado** (K) e desenhe a cobertura do térreo. Ele nasce a 0 do piso, na cota de 3,15 m, e não corta as paredes do 1º Pavimento.
4. Vá para a **Cobertura** e desenhe o telhado do 1º Pavimento: ele nasce na cota de 6,30 m.
5. Para subir um oitão, use **Cortar Elementos pela Cobertura** (abaixo).

**Onde o telhado novo nasce:** no piso em que é desenhado (Apoio 0). Só no **primeiro** e no **último** piso, se já têm paredes, ele começa no topo delas, porque no primeiro não há nada embaixo para cobrir e no último ainda não há o piso de cima. Para mudar, digite o **Apoio** ou a **Cota do apoio**. Telhado com Apoio acima de 0 continua fazendo as paredes do piso dele subirem sozinhas, como antes.

#### Cortar Elementos pela Cobertura (a parede vai até o telhado)

As paredes vão até o telhado só quando você pede. A parede sobe, se o telhado está acima, ou é cortada, se está abaixo. Ela continua ligada: mudou a inclinação, a parede acompanha.

1. Selecione as paredes (**Shift** para mais de uma), mesmo que o telhado esteja em outro piso.
2. **Modelagem ▸ Conectar ▸ Cortar Elementos pela Cobertura…** (ou o botão **Cortar pela Cobertura…** nas Definições da parede).
3. Na janela, os telhados que ficam sobre as paredes já vêm marcados. Confira e clique em **Cortar**.
4. Para desfazer: selecione a parede e use **Modelagem ▸ Conectar ▸ Remover Corte pela Cobertura**. Ela volta à altura dela, e nenhum telhado a corta.

A parede que passa do telhado sobe só no trecho coberto. No canto com uma parede mais alta (a platibanda, por exemplo), a mais alta termina
reta acima do telhado, sem a meia-esquadria à mostra (ver *Canto de paredes com alturas diferentes*). Na platibanda, a parede debaixo do lado marcado sobe sozinha, mesmo com o telhado no piso de cima. **Diferença do Archicad:** lá se clica no telhado com o cursor; aqui é uma lista, porque a planta não mostra o telhado de outro piso. Por enquanto o comando vale para paredes, não para pilares e vigas.

### Telhados

> O antigo **telhado automático de 4 águas** (uma caixa no painel Projeto) **não existe mais**. Quem faz
> telhado é a ferramenta abaixo. Projeto antigo salvo com ele ligado continua abrindo igual.

O telhado é desenhado **no pavimento em que ele se apoia** — normalmente o último pavimento com paredes:
ele encosta no topo delas. **Só as paredes desse mesmo pavimento sobem em oitão** até o telhado; as dos
pavimentos de baixo continuam parando no teto delas, embaixo da laje. Se você desenhar o telhado num
pavimento de cobertura vazio, criado acima, nenhuma parede sobe sozinha: use **Cortar Elementos pela Cobertura** (acima).

**Passo a passo** — uma casa em L com duas águas:

1. Aperte **K** (ou o botão **Telhado**). No painel, escolha a **telha** (a inclinação usual dela já vem
   preenchida), confira a inclinação e a espessura, e escolha a **trama do telhado no corte**.
2. **Contorne o perímetro** onde o telhado vai ficar: clique os cantos pela face de fora das paredes (os
   cantos atraem o cursor) e feche clicando no primeiro canto — ou use **Perímetro = contorno das
   paredes**, no painel, que faz isso sozinho.
3. **Clique nos lados que vão ter beiral.** Cada lado marcado ganha uma seta verde apontando para fora;
   clicar de novo desmarca. Termine com o **botão direito** (ou Enter).
4. Digite o **beiral** (por exemplo 60) e **Enter**.
5. Digite quantas **águas** — **1**, **2** ou **4** — e **Enter**.
6. Em **2 águas**, mova o mouse: **acima ou abaixo** do centro do telhado, ele cai para **frente e fundo**
   (cumeeira deitada); **dos lados**, cai para as **laterais** (cumeeira em pé). A prévia aparece em
   laranja. **Clique** para confirmar. Em **1 água**, o mouse indica o lado **mais baixo**. Em 4 águas
   não há o que escolher.

O telhado aparece na planta com as linhas das águas (beiral, cumeeira, espigões e rincões) e uma **seta de
caimento com a inclinação** em cada água. Um aviso mostra a **cota da cumeeira** e a **área de telhado**.
**Esc** volta uma etapa em qualquer momento.

**Ajustando depois** — clique dentro do telhado para selecionar. No painel:

- **Telha** e **Inclinação (%)**: trocar a telha põe a inclinação usual dela. Abaixo da inclinação
  mínima de referência o painel avisa (confira sempre a indicada pelo fabricante).
- **Águas**: 1, 2 ou 4. **Caimento** (2 águas) ou **Lado mais baixo** (1 água).
- **Forma**:
  - **Cumeeira única** — planos inteiros com uma cumeeira só atravessando o telhado, mesmo em planta
    em L (os beirais de alas mais estreitas ficam mais altos);
  - **Cada lado é água ou oitão** — o telhado acompanha a planta: cada ala tem suas águas, com
    espigões nos cantos de fora e **rincões** nos cantos de dentro, todos os beirais na mesma altura
    (como o telhado por perímetro do Revit). É o que o 4 águas usa.
- **Águas e oitões** (botão): clique nos lados que são **oitão** (empena, não caem) — os outros viram
  águas — e aplique com o botão direito. Assim se faz, por exemplo, um telhado de duas águas que
  acompanha uma planta em L, ou um de três águas.
- **Lados com beiral** (botão): marque de novo os lados com beiral e aplique com o botão direito. A marca fica guardada mesmo
  com o beiral em 0.
- **Beiral nos lados marcados**: a medida vai **só para os lados marcados**; os outros ficam sem beiral. Passo a passo: selecione
  o telhado ▸ **Lados com beiral** ▸ clique nos lados ▸ botão direito ▸ digite o beiral (na Infobox ou nas Definições) ▸ Enter.
  Sem nenhum lado marcado, a medida vai para todos os lados.
- **A água corre**:
  - **Para fora — cumeeira no meio** (o normal): a água desce para as bordas.
  - **Para dentro — calha no meio (borboleta)**: as águas se invertem e descem para o meio, onde fica
    uma calha central. As bordas junto às paredes ficam altas.
- **Apoio**: do piso do pavimento até a **face de baixo do telhado na parte mais baixa**. Na água para
  fora, é a altura junto à parede. Na borboleta, é a altura na calha do meio.
- **Platibanda**: quanto as paredes em platibanda passam **acima da cumeeira** (a parte mais alta do
  telhado). Com 0, elas terminam na altura da cumeeira.
- **Ângulo de Aresta** (como no Archicad, nas Definições da Cobertura): como a ponta da água é cortada.
  - **Vertical (a prumo)**, o padrão: a borda é um corte vertical.
  - **Perpendicular (em esquadro com a água)**: a borda fica a 90° da água. No beiral, a face de baixo recua; na borda
    alta, avança. Vale no corte, na elevação, no 3D, no IFC e nos quantitativos.
  - Passo a passo: selecione o telhado ▸ **Definições** ▸ **Ângulo de Aresta** ▸ escolha ▸ OK.
  - Na **platibanda** o telhado encosta na parede e fica sempre a prumo; no **oitão** as duas formas são iguais. A água com
    furo (claraboia) fica a prumo. O ângulo personalizado e o ângulo por borda do Archicad ainda não existem.
- **No corte**, as camadas da estrutura (telha, ripas e caibros) seguem a inclinação da água em todo o comprimento, também onde a
  laje ou a linha de um piso passa por ela (11/11: antes a telha saía deitada nesses pontos).
- Informações: **cota da cumeeira**, área em planta e **área inclinada** (a de telhas).

#### Beiral ou platibanda, lado a lado (como o "arrematar ao telhado" do Archicad)

Com **um** telhado selecionado, o painel lista os lados dele: número, para onde o lado olha (norte,
sul, leste ou oeste), comprimento e se é oitão. Cada lado tem duas opções:

- **Beiral**: o telhado passa por cima da parede, e a parede é **arrematada** por baixo dele (no lado de
  oitão, sobe inclinada até a água). O campo ao lado é a **medida do beiral** deste lado. Com **0**, o
  telhado para rente à face de fora da parede, sem beiral.
- **Platibanda**: a parede desse lado **sobe** até a altura da platibanda. O telhado para na **face de
  dentro** dela, sem beiral, com uma calha encostada na parede quando a água desce para ali.

Ao clicar num lado da lista, ele fica **em laranja** na planta. Os botões **Todos com beiral** e **Todos
em platibanda** trocam todos os lados de uma vez.

Os lados podem ser misturados. Um exemplo: platibanda na frente e nos fundos e beiral nas laterais.
Nesse caso, as paredes das laterais (os oitões) sobem até o telhado, inclusive no pedaço que fica dentro
da espessura da platibanda.

**Paredes de dentro**: aparece quando há algum lado em platibanda.
- **Ficam na altura delas** (o padrão): o telhado passa por cima das paredes internas.
- **Sobem até o telhado**: as paredes internas são arrematadas pela face de baixo do telhado.

Sem platibanda, as paredes de dentro que ficam inteiras debaixo do telhado sempre sobem até ele.

**Calhas**: esta opção vem ligada. A calha é uma chapa em U com a **largura** e a **altura** escolhidas
(padrão 25 × 15 cm) e fica logo abaixo da borda baixa do telhado:
- **junto às platibandas**, nos lados onde a água chega;
- **no meio**, no telhado borboleta;
- **na ponta da água sem beiral** (beiral 0, sem platibanda), como no telhado de duas águas para fora com as duas pontas sem beiral
  (uma calha em cada ponta). A calha fica **dentro do limite do telhado**, encostada nele (não por cima da parede de fora), e a
  telha recua para entrar nela, como na platibanda: não é preciso empurrar a borda do telhado para dentro.

**Recuo da telha na calha** (nas Definições do telhado, junto da largura e da altura da calha): a distância do limite do telhado
(a face de fora da calha) até a ponta da telha. O padrão é a largura menos os 5 cm que a telha entra na calha: 20 cm na calha de
25. Fica entre 2 cm e a largura da calha. A calha pedida num lado **com** beiral (Com calha) continua pendurada na ponta do beiral.
A **área do telhado** (em planta e a inclinada, a das telhas, nos quantitativos) já sai **sem a faixa que a calha ocupa**: o telhado
de 4,30 × 10,90 m com a calha nas duas pontas e o recuo de 20 cm dá (4,30 − 0,40) × 10,90 = 42,51 m² em planta. Os **furos** que
atravessam o telhado (claraboia, chaminé) também saem da área: o furo de 1 × 1 m tira 1,00 m², o que fica nas duas águas conta uma
vez só, e o que passa da borda tira só a parte de dentro. O **nicho** (o rebaixo que não atravessa) não tira nada: a telha continua.

Nos lados com beiral não há calha, porque a água cai livre. O painel mostra quantas calhas há e o
comprimento total.

A **ponta do telhado entra 5 cm na calha**, passando por cima da aba de dentro, tanto na água para fora
quanto na borboleta. Aumentando a largura da calha, o telhado encurta junto e continua entrando só 5 cm.
A aba fica logo abaixo da face de baixo do telhado, sem encostar. Os trechos de calha na mesma linha
viram uma calha só.

**Trama da calha no corte**: fica logo abaixo da trama do telhado, no painel. A calha tem a trama dela
(padrão: cinza de chapa), separada da do telhado, para as duas se distinguirem no corte. As calhas aparecem no corte, na fachada e no 3D (em chapa metálica), e na planta
com um tracejado curto.

**Receita — 2 águas sem beiral, escondido atrás da platibanda** (o caso comum na prefeitura):
1. Desenhe o telhado pelo **contorno das paredes** (a face de fora).
2. Escolha **2 águas**, **Todos em platibanda**, **A água corre: para fora**.
3. **Apoio** = altura da parede no ponto em que o telhado encosta, por exemplo 0,70 m.
4. **Platibanda** = quanto a parede passa da cumeeira, por exemplo 1,00 m.

**Onde entra calha, lado a lado.** Na lista dos lados, cada lado tem também a escolha da calha:
- **Calha: automática** (o padrão): a calha entra em **todo lado em platibanda para onde a água escorre**,
  inclusive nas paredes dos **recortes** de um telhado em L, U, T ou Z, onde a borda do telhado fica em
  outra altura. Cada calha fica na altura da borda dela. O lado em que a água **sobe** (o lado alto de uma
  água) fica sem calha, porque ali a água corre para longe da parede e o arremate é um rufo;
- **Com calha**: põe a calha mesmo assim. No lado alto, ela vai junto à parede, por baixo do telhado. No
  **beiral**, fica **pendurada na ponta**: a aba de dentro 5 cm por baixo do telhado e o resto para fora;
- **Sem calha**: tira a calha daquele lado.

A calha só entra nos lados **em nível**, perpendiculares ao caimento; nos lados inclinados (os oitões) a
escolha não tem efeito.

**A seta e o texto da inclinação.** **Texto do caimento (mm)** é a altura do texto em mm impressos (o
padrão é 2). A seta acompanha: é medida de papel, como os textos, e sai do mesmo tamanho na prancha em
qualquer escala. Com o telhado selecionado, cada água tem um **grip** na seta:
1. clique no grip;
2. clique no lugar novo, dentro da mesma água.

Solta fora da água, a seta não sai do lugar e o programa avisa. **Setas no meio** devolve todas ao
automático, no meio de cada água. Mover, girar e espelhar o telhado levam as setas junto.

**Furo na cobertura** (claraboia, chaminé — ou o recorte da borda): igual ao da laje — o contorno 2D, o botão **Furar com um
contorno 2D…** no painel do telhado (ou o da paletinha do grip) e o clique dentro dele. As águas perdem o
pedaço e a área do telhado desconta.

**Receita — borboleta**: igual à anterior, mas com **A água corre: para dentro**. O **Apoio** passa a
ser a altura da calha central.
- **Trama no corte**: o preenchimento do telhado cortado nos cortes. Quando a trama do telhado, a da laje
  e a das paredes são diferentes, o corte mostra a linha entre elas; iguais, elas se fundem.

Os **cantos** e o **meio de cada lado** do perímetro têm grips. Mover, copiar, rotacionar e espelhar
funcionam como em qualquer objeto. Nos **cortes e fachadas** o telhado aparece com as paredes subindo em
**oitão** até ele, ou em **platibanda** acima dele, conforme o lado.

**Planta baixa ou cobertura?** Ao lado das abas da planta há um seletor:

- **Vista automática** (o normal) — no pavimento que tem telhado, a planta é vista **de cima**, como a
  planta de cobertura: o telhado sai com linha cheia e as **paredes que estão debaixo dele saem
  tracejadas**, sem trama e sem os símbolos de porta e janela. Nos pavimentos sem telhado, planta baixa.
- **Planta baixa** — o corte horizontal passa abaixo do telhado: as paredes saem cheias, com trama, e o
  **telhado sai tracejado**, porque está acima do corte. Use para trabalhar nas paredes daquele pavimento.
- **Cobertura** — força a vista de cima em qualquer pavimento.

A laje de forro fica debaixo do telhado, e o clique dentro da casa pega o telhado: para selecionar a
laje, pare o mouse ali e use o **Tab**.

## Desenho 2D e anotação

Linhas e figuras, cotas, tramas, textos, rótulos e as zonas com o quadro de áreas e a legenda de acabamentos.

### Desenho 2D

Segure **Shift** e aperte a inicial da figura — ⇧L linha, ⇧P polilinha, ⇧R retângulo, ⇧C círculo,
⇧E elipse, ⇧A arco, ⇧B bloco — ou use os botões do grupo **Desenho 2D**, à esquerda.

| Ferramenta | Como se desenha |
|---|---|
| **Linha** | dois cliques; ela continua **encadeando** a partir da última ponta até você apertar **Enter** |
| **Polilinha** | um clique por vértice; **Enter** ou duplo clique encerra, e clicar de volta no **primeiro ponto** fecha o contorno |
| **Retângulo** | dois cantos opostos — ou **digite X e Y** (Tab troca de campo); sai como polilinha fechada de 4 pontos, igual ao AutoCAD |
| **Círculo** | centro e depois o raio — que pode ser **digitado** |
| **Elipse** | centro, a ponta de um eixo (que também dá a inclinação) e a largura do outro |
| **Arco** | início, fim e um ponto **por onde o arco passa** |

**Fechar o contorno com a tecla C** (o *Close* do AutoCAD): desenhando com **Linha** encadeada ou com
**Polilinha**, aperte **C** e o programa liga o último ponto ao primeiro e encerra o comando — sem
precisar mirar no ponto de partida. A mesma tecla fecha o contorno da **Laje**, da **Zona** desenhada e
da **Trama** ponto a ponto. Com menos de três pontos não há o que fechar, e o programa avisa.

**Cor da linha**: no painel da ferramenta há o campo **Cor**, que vale para os próximos desenhos (fica
guardado no navegador; o botão **Cor do tema** volta ao normal). Para mudar o que já está desenhado, selecione e
use o campo **Cor** do painel de propriedades. Sem cor escolhida, o desenho sai na cor da **layer**,
como sempre — e é assim que ele continua saindo na prancha e no PDF.

Tudo que já existia vale aqui: **osnap**, **ortogonal**, **polar**, **linhas guia** e **comprimento
digitado**. Os objetos também entram no osnap — as pontas e os vértices como *endpoint*, o meio de
cada trecho como *midpoint*, e o centro de círculo, elipse e arco pelo novo **Centro**.

**Nas paredes, o osnap do desenho 2D pega a FACE**, não o eixo: os cantinhos do desenho — quina, encontro
em T, batente de porta e janela — como *endpoint*, o **meio de cada trecho desenhado da face** como
*midpoint*, e a face inteira como *nearest* e *perpendicular*. É o mesmo comportamento da Laje, do Telhado
e da Zona desenhada. Quem continua trabalhando pelo **eixo** é a ferramenta **Parede** (as paredes se
encontram pelo eixo) e a **Cota**, que prende a medida ao meio do eixo da parede.

O **Tipo de Linha** (contínua, tracejada, traço e ponto, símbolo: ver *Tipos de Linha*) é escolhido no painel da direita antes de desenhar, e pode
ser trocado depois no painel de propriedades. Selecionado, cada objeto mostra seus **grips**: os
vértices na linha e na polilinha; centro e raio no círculo; centro e os dois semi-eixos na elipse;
as duas pontas e a barriga no arco — puxando a barriga o arco se refaz pelos três pontos. Na linha, no
retângulo e na polilinha há também um grip **no meio de cada lado**: ele leva o lado inteiro (os dois
vértices dele). Na linha, isso move a linha toda; no **retângulo**, o lado anda só para fora ou para
dentro, e o retângulo continua retângulo.

Estes objetos são **anotação da planta**: não viram volume e não aparecem nos cortes nem nas
fachadas. Servem para o que a parede não resolve — mobiliário, projeções, limite do terreno,
detalhes.

### Cotas

**Uma ferramenta só**: botão **Cota** ou tecla `D`. Ela descobre pelo clique o que você quer, e a
**direção sai da parede** — horizontal, vertical ou inclinada — sem escolher nada:

| Você clica | Sai |
|---|---|
| no **corpo de uma parede**, e depois onde fica a linha | a **parede inteira**: a espessura das paredes que chegam nas pontas, as divisórias que encostam nela e os **batentes de cada porta e janela**. Ex.: `0,15 · 2,93 · 0,90 · 1,60 · 1,50 · 2,55 · 0,15`. Só de parar o mouse sobre a parede, a prévia já mostra a cota |
| em **pontos**, um depois do outro — quantos quiser —, depois o **botão direito** (ou Enter), e então onde fica a linha | a cadeia entre os pontos, **reta**, como no Archicad: cantos, pontas, batentes ou qualquer lugar; podem estar dos dois lados da espessura, em alturas diferentes, e são todos projetados na direção da parede. Serve para cotar só um trecho (a parede e o vão) ou vários elementos numa linha só (a parede e o muro que continua). Com um ponto só, o botão direito cancela |
| numa **linha livre** (dois cliques fora das paredes) que atravessa paredes | a espessura de cada parede atravessada e cada vão livre |

**A cota vertical lê sempre de baixo para cima** (09/12/2026), com o texto do mesmo lado da linha, como na planta: também a feita de cima para baixo e a quase vertical (os pontos clicados até 2° fora de prumo, como no corte com a face da laje e a do piso desencontradas). Antes, essa saía com o texto de cabeça para baixo e do outro lado da linha.

A cota da parede é **refeita sozinha**: porta ou janela nova, esquadria movida, divisória nova ou
apagada — a cota muda junto. Quando os cantos clicados pertencem a mais de uma parede (os dois lados
de uma quina, por exemplo), vale a direção em que o mouse fica **ao lado** dos pontos.

**Acrescentar ou tirar um ponto da cota** (desde 10/12/2026, como no Archicad): selecione a cota e, com o **Ctrl** apertado, clique **num ponto** (o canto de uma parede, a ponta, o batente): ele entra na cadeia e o trecho vira dois (a cota intermediária). **Ctrl + clique na linha de chamada** de um ponto da cota tira esse ponto (os dois trechos viram um). A linha de cota fica onde estava. Vale para a cota horizontal, a vertical e a inclinada, na planta e nos cortes e fachadas. A cota precisa de dois pontos no mínimo. No Mac, Cmd + clique.

**Esc** volta um passo (desfaz o último clique).

**A cota fica presa às paredes.** Com a ferramenta de cota, os **cantos visíveis** — quinas, encontros
em T, **batentes de porta e janela** — atraem como *endpoint*, e as faces como *nearest* e
*perpendicular*. O canto clicado fica **amarrado** ao que o forma: estique, mova ou gire a parede, ou
mova a porta, e a cota acompanha sozinha.

Se a parede a que a cota está presa for **apagada**, a cota **não some**: fica congelada no último
valor e aparece em **vermelho**, e o painel avisa que ela está **órfã**. Desfazer a exclusão devolve
a ligação.

**Estilos de cota** — como no AutoCAD e no Archicad. O **estilo** guarda o tamanho do texto, o
tamanho do tique e se a cota tem **linhas de chamada** e **linha de cota**. Mudou o estilo, **mudam
todas as cotas que o usam**, de uma vez (Ctrl+Z desfaz). Vêm dois prontos, os dois modos do PROMPT:
**Padrão** (com as linhas) e **Só o texto** (o número, sem linha nenhuma, no lugar onde a linha
estaria).

- **Antes de cotar**: com a ferramenta Cota ativa, o painel da direita mostra o estilo das cotas
  novas — escolha, edite, ou crie um com **Novo estilo**.
- **Depois**: selecione a cota; o painel mostra o estilo dela. Trocar no menu passa só essa cota para
  outro estilo; editar os campos muda o estilo (e todas as cotas dele); **Novo estilo** copia o atual e
  passa a cota para o novo, que você edita sem mexer nas outras; **Apagar estilo** leva as cotas dele
  para o primeiro estilo da lista.

O estilo guarda também a **Cor das linhas** (linha de cota, linhas de chamada e tiques) e a **Cor do
texto**, em dois campos separados: dá para deixar a chamada cinza-clara e o número preto, ou marcar em vermelho as
cotas de uma revisão. Os dois campos ficam logo abaixo do tamanho do texto, valem para todas as cotas do
estilo, e o botão **Voltar à cor do tema** desfaz a escolha.

Texto e tique são em **mm impressos** — não mudam com a unidade cm/m do topo, de 0,5 a 20 mm, com
vírgula (`2,5`). Arquivo feito antes dos estilos abre igual: cada tamanho diferente vira um estilo.

**O texto segue o padrão brasileiro**: metro com duas casas e vírgula (`3,85`), acima da linha. As
medidas de papel viram medidas do desenho pela **escala da planta** (na barra de baixo, 1:50 de início)
— por isso o texto cresce e diminui com o zoom, como no Archicad, e some quando fica pequeno demais
para ler. Quando o texto não cabe ao lado do vizinho, ele troca de fileira (abaixo da linha, depois
acima de novo) em vez de encavalar.

**Cotas alinhadas**: ao posicionar a linha, se ela passar perto da linha de **outra cota paralela**, ela
gruda no alinhamento da outra, e a faixa avisa "alinhada com a outra cota". Assim, cotas feitas em
partes saem na mesma linha. O grip da linha faz o mesmo: para alinhar duas cotas já prontas, arraste a
linha de uma para perto da outra.

**Editar**: selecione a cota clicando na linha ou no texto. O painel mostra os valores, o total
(soma dos valores **já arredondados**, que é o que o analista confere), o **afastamento da linha**
digitável e o estilo. Os grips: o do **meio da linha** afasta ou aproxima a linha de cota; na cota por
cantos, o de **cada ponto medido** prende a cota em outro canto.

**Mover, copiar, rotacionar e espelhar** valem para a cota. Selecionada junto com as paredes, ela
continua presa (na cópia, presa às paredes copiadas). Movida **sozinha**, ela se solta e mede o
lugar novo — como a cota associativa do AutoCAD.

### Cota de raio e de diâmetro

![A cota de raio na parede curva: do centro até o arco, com a seta no arco e o texto do raio.](manual/cota-raio.jpg?v=a9b5df89)

Para a parede curva, o círculo e o arco: **R 2,50** (do centro até o arco) ou **Ø 5,00** (de lado a lado),
com a seta no arco.

1. Tecla [[D]] (Cota). No painel, em **Tipo de cota**, escolha **Raio (R)** ou **Diâmetro (Ø)**.
2. Clique na **parede curva** — no **eixo** ou numa das **faces** (o raio sai da linha clicada) —, num
   **círculo** ou num **arco** do desenho 2D.
3. Clique onde ficam a **linha** e o **texto**: a linha gira em volta do centro e vai até o mouse.

A cota é **associativa**: mudou a curva da parede ou o raio do círculo, o valor muda. O grip dela gira a linha.
Apagou a parede, a cota fica com o último valor (em vermelho, como a cota órfã). Volte o **Tipo de cota** para
**Linear** para cotar paredes e pontos de novo.

### Trama (hachura)

Tecla **H** ou botão **Trama**. No painel, o campo **Contorno** escolhe como a região é definida:

| Contorno | Como se usa |
|---|---|
| **automático** (padrão) | Clique **dentro** de um retângulo, polilinha fechada, círculo, elipse, de um **ambiente fechado por paredes** (um cômodo) — ou de **qualquer região fechada pelo desenho**, mesmo feita de linhas soltas e do contorno da laje: passando o mouse, a região já aparece preenchida |
| **desenhar ponto a ponto** | Clique os cantos do contorno, com **osnap**; **Enter**, **botão direito** ou um clique de volta no primeiro ponto fecha e preenche |
| **por retângulo** | Dois cliques, nos cantos opostos |

O que estiver **inteiro dentro** da região — um círculo dentro do retângulo, um pilar no meio da sala,
os assentos dentro do contorno de um sofá — fica de fora, como **ilha**, nos três modos.

**Não precisa ser um objeto fechado.** Quatro **linhas soltas** desenhadas com o comando Linha, uma
parede de um lado e uma linha do outro, o **contorno da laje** fechando a área de serviço aberta — o
programa monta a região a partir de **todos os traços do desenho** (paredes, linhas, polilinhas,
retângulos, círculos, elipses, arcos, os desenhos de dentro dos blocos e o contorno das lajes), corta
nos cruzamentos e pega a menor volta fechada em torno do clique. Se nada fechar de verdade, ele
**avisa** em vez de inventar um contorno torto. Os contornos fechados que caírem dentro viram ilhas.

No modo **ponto a ponto** o **osnap funciona normalmente**: os cantos, os meios e as faces das paredes
atraem o cursor, e a tecla **C** fecha o contorno. É o caminho para o que **nenhum contorno sozinho
fecha**: a faixa entre o contorno de um móvel e as peças de dentro dele, um pedaço de um cômodo, uma
área irregular no terreno. No modo **automático** o clique continua livre, sem osnap — ali o que importa
é dentro de qual região você clicou.

No cômodo, a trama vai até a face interna das paredes e fecha na linha da parede nos vãos de porta. Ela
**acompanha as paredes**: mova uma parede do cômodo e a trama se refaz; se o cômodo deixar de ser
fechado, a trama fica onde estava, órfã.

**Padrões**: Sólido, Linhas a 45°, Linhas cruzadas, Tijolo, Concreto, Concreto armado, Terra, Grama e
Areia. A **Grama** (13/11/2026) é a do Archicad: tufos de três folhas saindo do mesmo ponto, em fiadas desencontradas; a
**escala** muda o tamanho dos tufos e a distância entre eles. Para cada trama: **cor** (os quadradinhos são atalhos; o campo abre qualquer cor), **fundo** (ou
sem fundo, transparente), **escala**, **ângulo** e **tamanho**:

- **no papel** — o desenho impresso é igual em qualquer escala: a linha a 45° fica a 1,8 mm da
  vizinha na planta a 1:100 e no corte a 1:25. É o normal para hachura de representação;
- **no modelo** — tamanho real: numa escala menor a trama fica mais densa. Serve para o que tem medida
  de verdade, como uma paginação de piso.

Escolha tudo **antes**, no painel da ferramenta Trama, ou **depois**: selecione a trama clicando dentro
dela e mude no painel. O painel mostra também a **área** (a região menos as ilhas, em m²).

**A trama fica presa ao contorno**: puxe um vértice do retângulo ou mude o raio do círculo, e ela
acompanha. Se o contorno for apagado ou aberto, a trama fica onde estava e o painel avisa que ela está
**órfã**. Mover, copiar e rotacionar funcionam como nas cotas: junto com o contorno, continua presa (a
cópia, presa à cópia); **sozinha**, se solta. Ao girar, o padrão gira junto.

**Trama desenhada (ponto a ponto ou por retângulo)**:
- O **osnap** pega os cantos, os meios e as bordas das **lajes** e das **coberturas** (e das outras tramas
  desenhadas): a trama nasce exatamente na borda da laje.
- **Por retângulo com medidas**: clique o primeiro canto e **digite** — abre a caixa **X** e **Y** (Tab
  passa de uma para a outra). O lado para onde o retângulo cresce vem do mouse. Vale também para a zona
  por retângulo.
- Selecionada, a trama desenhada tem **grips** nos cantos e no meio de cada lado (puxe para mudar o
  contorno; a paletinha do grip do meio insere vértice ou curva a aresta) e as **bolinhas** ao lado do meio
  de cada lado: clique para a aresta ficar **viva** (a borda desenhada em linha cheia, na cor da trama).
- **Copiar a trama de**: no painel da trama, escolha um acabamento da biblioteca (Cerâmica 30 x 30,
  Porcelanato, Grama...) e a trama copia o padrão, a cor e o tamanho da peça dele.

### Tipos de Linha

Como no Archicad, a linha tem um **Tipo de Linha**: contínua, tracejada (2:1, 3:1, 5:2, pontilhada, de eixo, HIDDEN...) ou
**símbolo** (Círculos, Quadrados, X, Seta, Zigzag, Ondulada, Isolamento Térmico, Terra, Godo e outros). Vale para a linha,
a polilinha, o retângulo, o círculo, a elipse e o arco, e sai igual na tela, na prancha, no PDF, no SVG e no DXF.

**Escolher o tipo:**
1. Selecione o desenho (ou pegue a ferramenta, para os próximos).
2. Na Infobox (ou no painel da direita), clique no botão **Tipo de Linha**: ele mostra o nome e a amostra.
3. Abre a lista com as amostras. Digite em **Procurar Linhas** para filtrar (ex.: *zig*) e clique no tipo.

**Criar e editar tipos:** **Opções ▸ Atributos do Elemento ▸ Linhas…** (ou o botão **Linhas…** no pé da lista).
1. À esquerda, a lista com a amostra, o **Nome** e o **Tipo** (Sólido, Tracejado, Símbolo). Clique no título da coluna
   para ordenar; **Procurar Linhas** filtra.
2. Clique num tipo: à direita, **Editar Tipo Selecionado**. A Linha Contínua não é editável.
3. **Tracejada:** a **bandeira preta** marca o fim do traço e a **branca**, o fim do intervalo. Arraste as bandeiras na
   horizontal ou digite **Traço** e **Interv.**. **◀ ▶** passam de um traço para outro; **+ Traço** acrescenta mais um
   traço e intervalo (o traço e ponto tem dois), **− Traço** tira.
4. **Símbolo:** a bandeira preta é o fim do desenho (o **Traço**) e a branca, o espaço até o próximo (**Interv.**).
   Para desenhar o seu símbolo:
   - desenhe a estampa na planta com linhas, polilinhas, arcos e círculos, selecione e aperte **Ctrl+C**;
   - em **Linhas…**, clique em **Novo…**, escolha **Símbolo**, dê o nome e **OK**;
   - clique em **Colar no Padrão**. A caixa do desenho fica centrada na linha e começa no 0; o Traço passa a ser a
     largura dela. (Sem nada copiado, vale o que estiver selecionado.)
   - **Copiar do Padrão** faz o contrário: leva o símbolo para colar (**Ctrl+V**) na planta, mexer e colar de volta.
5. **Redimensionar à planta (Tamanho Modelo)**: os valores são medidas do modelo, na unidade do projeto, e o desenho
   cresce e diminui com a escala. **Escala independente (Tamanho Papel)**: os valores são mm de papel, e o desenho sai
   do mesmo tamanho em qualquer escala. Trocar de um para o outro converte os valores pela escala da planta, sem mudar o
   que se vê.
6. **Novo…** (Tracejada ou Símbolo), **Duplicar**, **Renomear** (ou escreva no campo **Nome**) e **Apagar**. O desenho com
   uma linha apagada passa a sair contínuo.
7. **OK** grava os tipos **no projeto** (o arquivo levado a outro computador desenha igual); **Cancelar** desfaz tudo o
   que mudou na janela. **Ctrl+Z** desfaz o OK.

Diferenças do Archicad: a lista não tem pastas, e o tipo de linha vale só para o desenho 2D (as paredes, as cotas e o
resto continuam com o traço deles). Os tracejados de antes (*Tracejada* e *Traço e Ponto*, em Tamanho Modelo) continuam
na lista com o mesmo desenho. Os nomes de fábrica são os da Ajuda do Archicad; os desenhos são do ARKITETUS.

### Tramas vetoriais: criar e editar (Opções ▸ Atributos do Elemento ▸ Tramas…)

Como no Archicad (*Editar Trama Vetorial* e *Trama do Símbolo*), a trama vetorial é uma **unidade** com linhas dentro, que se
repete em linhas e colunas. As de fábrica (Linhas a 45°, Tijolo, Concreto, Grama...) podem ser mudadas no projeto, e você pode
criar as suas. Elas entram na lista de padrões de toda trama (paredes, lajes, compostos, tramas 2D, zonas) e saem iguais na tela,
na prancha, no PDF, no SVG e no DXF (o HATCH do AutoCAD).

**Criar uma trama:**
1. **Opções ▸ Atributos do Elemento ▸ Tramas…**.
2. Clique em **Novo…**, escreva o nome e **OK**. A trama nova nasce com uma linha na unidade de 3 × 3 mm.
3. Em **Editar o Padrão (a unidade)**, desenhe: **clique e clique** na grade para cada traço (dois cliques no mesmo ponto fazem
   um ponto). As pontas vão sempre à grade. As linhas cinzas em volta são as unidades vizinhas: mostram se o desenho emenda.
4. Clique num traço para escolhê-lo (fica vermelho): arraste os quadradinhos das pontas para mudar, ou **Apagar traço** (ou a
   tecla **Delete**). **Limpar** tira todos. **Esc** desiste do traço que está sendo desenhado.
5. **Grade**: de 2 × 2 a 24 × 24 divisões da unidade.
6. **Tamanho da Unidade Padrão**: **Largura** e **Altura** em mm de papel (o desenho acompanha). **Rotação**: gira o padrão.
7. A **Pré-visualização** mostra a trama repetida; **Mostrar Unidade Padrão** realça uma unidade; **−** e **+** afastam e aproximam.
8. **OK** grava no projeto; **Cancelar** desfaz tudo o que mudou na janela; **Ctrl+Z** desfaz o OK.

**Desenhar a trama na planta (Colar no Padrão):**
1. Desenhe o motivo na planta com linhas, polilinhas, arcos e círculos. Para marcar o tamanho da unidade, desenhe um
   **retângulo em volta de tudo** (ele não vira linha da trama).
2. Selecione tudo e aperte **Ctrl+C**.
3. Em **Tramas…**, escolha a trama (ou **Novo…**) e clique em **Colar no Padrão**. As medidas passam ao papel pela escala da
   planta, e as pontas vão à grade de 24 divisões.
4. **Copiar do Padrão** faz o contrário: leva a unidade (com o retângulo) para colar (**Ctrl+V**) na planta, mexer e colar de volta.

**Mudar uma trama de fábrica:** escolha-a na lista e edite como acima. **Repor de Fábrica** volta o desenho e o nome originais.
**Duplicar** faz uma cópia para editar; **Renomear** (ou o campo **Nome**) troca o nome; **Apagar** só vale para as do projeto
e para as do .pat: os elementos com a trama apagada passam às **Linhas a 45°**.

Diferenças do Archicad: as tramas sólidas não se editam; as do .pat (famílias de retas do AutoCAD) só se renomeiam ou se apagam;
o motivo colado é convertido em linhas (o arco e o círculo viram trechos retos na grade), para a trama sair igual no HATCH do DXF;
não há as categorias Desenho, Corte e Em Vista (toda trama aparece em todas as listas).

### Ordem de Visualização (o que fica na frente)

Como no Archicad (**Edição ▸ Ordem de Visualização**), os elementos que se sobrepõem são desenhados numa ordem: por padrão,
as anotações (textos e cotas) na frente, depois as linhas 2D, os objetos da biblioteca, as estruturas (paredes, lajes, pilares),
as tramas e as zonas, e as imagens atrás. São 14 **níveis**: o 1 fica na frente de todos e o 14 atrás de todos; cada tipo nasce no
nível dele (anotação 5, linhas 6, objetos 7, estruturas 8, tramas e zonas 9, imagens 10). No mesmo nível, o tipo decide; no mesmo
tipo, a ordem em que foram desenhados.

1. Selecione os elementos (linhas, polilinhas, círculos, arcos, retângulos, objetos, tramas, zonas, imagens, cotas, textos).
2. **Edição ▸ Ordem de Visualização** e escolha:
   - **Passar para a Frente**: por cima de todos os outros (um nível acima do mais da frente);
   - **Passar um para a Frente**: um nível para a frente;
   - **Passar um para Trás**: um nível para trás;
   - **Passar para Trás**: atrás de todos os outros;
   - **Ordem por Padrão**: volta ao nível do tipo.
3. **Ctrl+Z** desfaz.

Vale na planta, nas vistas (a documentação dos cortes e das fachadas), nas folhas de trabalho e na prancha, e sai igual no PDF, no
SVG e no DXF. Exemplo: uma trama de piso que deve ficar por cima de uma linha de eixo, ou uma imagem que deve passar por cima de
uma trama.

Diferença do Archicad: só os elementos 2D mudam de nível. As paredes, as lajes, os pilares, as vigas e os telhados ficam juntos no
nível 8 (assim as junções continuam limpas); para pôr algo atrás deles, mande o algo para trás (o nível 9 ou mais). Na prancha, as
vistas (os desenhos) ficam sempre no fundo; na vista de corte ou de fachada, o desenho gerado fica no fundo.

### Hachuras do AutoCAD (.pat)

Os padrões de hachura do AutoCAD (o arquivo **.pat** — o *acadiso.pat* que vem com ele, ou o de um fabricante de
revestimento) entram no ARKITETUS como **padrões de trama**.

**Passo a passo:**
1. **Opções ▸ Hachuras do AutoCAD (.pat)…** abre a janela.
2. Clique em **⇲ Importar .pat…** e escolha o arquivo. A lista ao lado diz a **unidade**: deixe em **automática** (o
   arquivo em polegadas, como o *acad.pat*, é reconhecido e passa para mm) ou escolha **mm** ou **polegadas**.
3. Cada padrão aparece na janela com a **amostra**. A partir daí, ele está na lista de **Padrão** de toda trama —
   parede, laje, telhado, composto, trama 2D — com **(.pat)** no nome (ex.: *ANSI31 (.pat)*). A escala e o ângulo
   da trama valem como nos outros padrões.
4. **✕** ao lado de um padrão tira ele do projeto; **⇱ Exportar .pat** grava os padrões do projeto num arquivo .pat.

Os padrões ficam **guardados no projeto**: o arquivo aberto em outro computador desenha igual, na tela, no PDF e no
DXF. Importar de novo um padrão com o mesmo nome troca o antigo. **Ctrl+Z** desfaz a importação.

### Trama das paredes — na planta e no corte

Cada parede tem a sua trama, com os mesmos padrões e cores. **É a mesma trama na planta e no corte**:
mudou numa parede, o corte que a atravessa já sai com a trama nova. Selecione a parede e mude em
**Trama — planta e corte**, no painel; para as **paredes novas**, a trama é escolhida no painel da
ferramenta Parede. Sem escolha, a parede é cinza sólido, como sempre foi. Trocando de Sólido para um
padrão de linhas, as linhas passam a preto (o cinza-claro sumiria no papel branco).

### Marcador da cota: tique, bolinha ou seta

Como no Archicad (o *Marcador* da cota), a ponta da linha de cota, em cada ponto medido, pode ser:
**Tique (traço a 45°)** (o de sempre), **Bolinha cheia**, **Bolinha vazada**, **Seta cheia** ou **Seta aberta**.

1. Selecione uma cota e abra as **Definições** (o botão na Infobox).
2. No estilo da cota, escolha o **Marcador**.
3. Ajuste o tamanho no campo ao lado (**Tique**, **Bolinha** ou **Seta**, em mm impressos): o tique e a seta pelo
   comprimento, a bolinha pelo diâmetro. Ao trocar o marcador, o tamanho de fábrica de cada um vem junto (1,2 mm na
   bolinha, 2,5 mm na seta), e você muda como quiser.
4. Como todo o estilo, vale para todas as cotas que o usam. Na seta, cada trecho da cadeia tem as setas dele (no ponto do
   meio, duas). Sai igual na tela, na prancha, no PDF, no SVG e no DXF.

### Fonte dos textos (e as fontes do computador)

Os textos do desenho podem usar qualquer fonte instalada no computador, e cada sistema usa as dele: no Windows, as do
Windows; no Mac, as do Mac; no Linux, as do Linux. O primeiro clique num campo **Fonte** já traz a lista das fontes
instaladas (no Edge, no Chrome e no programa instalado; o navegador pede a permissão uma vez); no navegador que não dá a lista
(Firefox, Safari), aparecem as fontes comuns do sistema, e qualquer outra instalada se digita pelo nome.

- **A fonte do projeto:** **Opções ▸ Fonte dos textos…**. Digite o nome da fonte ou escolha na lista; o botão **⌕** traz as
  **fontes instaladas neste computador** (no Edge, no Chrome e no programa instalado; o navegador pede a permissão uma vez).
  A amostra mostra a letra. **OK** aplica em todos os textos do desenho: os textos, as cotas, os selos das zonas e das
  esquadrias, os rótulos, os títulos e o selo da prancha. Vazio: a fonte do programa (a de sempre).
- **A fonte de um elemento:** nas Definições do **texto**, da **zona** (o selo), do **rótulo** e do **estilo de cota**, o
  campo **Fonte** (com o mesmo ⌕). Vazio: a do projeto.
- **Ctrl+Z** desfaz.

Onde sai: na tela, na prancha, na impressão e no SVG, a fonte escolhida; no **DXF/DWG**, o estilo de texto com o arquivo da
fonte (por exemplo *times.ttf*), que o AutoCAD e o ZWCAD acham no Windows; no **PDF**, que usa as fontes padrão do PDF (sem
embutir a fonte), a família mais parecida: **Helvetica** para as sem serifa, **Times** para as com serifa e **Courier** para as
de largura fixa. O projeto aberto num computador sem a fonte mostra a parecida dele.

### Textos

1. Tecla **Shift+T** (ou botão **Texto**, em Documentação).
2. No painel da direita, escolha a **altura** (em mm impressos — 2,5 é o normal; títulos 5) e o
   **alinhamento**: à esquerda, centro, à direita ou **justificado** (os quatro botões do Archicad).
3. Clique no desenho onde o texto começa. Abre uma caixa: digite.
   - **Enter** confirma.
   - **Shift+Enter** muda de linha (texto de várias linhas).
   - **Esc** desiste.
4. O comando continua ativo: clique em outro lugar para o próximo texto.

**Editar:** sem comando ativo, dê **duplo clique** no texto — a caixa abre com o texto dentro. Ou
selecione com um clique e mude no painel da direita: o texto, a **altura**, o **ângulo** (em graus; 90
deixa o texto em pé) e o alinhamento. Apagar todo o conteúdo na caixa apaga o texto.

**Texto de várias linhas alinhado:** à esquerda, todas as linhas começam no mesmo ponto; à direita, todas
terminam no mesmo ponto — medido com a letra de verdade, na tela, na prancha, no PDF e no SVG (o texto importado
de outro programa também).

**Bloco de texto fixo ou flexível** (como no Archicad), para um parágrafo comprido dentro de um quadro:
1. Selecione o texto e, no painel, digite a **Largura do bloco (mm)** (em mm impressos, como a altura). Ex.: 180.
2. O texto vira um **bloco fixo**: a linha que passa da largura **quebra sozinha na palavra**. Vazio, o bloco é
   **flexível**: só as quebras que você digitou (Shift+Enter).
3. Em **Alinhamento**, escolha **justificado**: cada linha se estica até a borda do bloco, menos a última do
   parágrafo — o texto fica um retângulo, como no carimbo da prefeitura. Sem a largura do bloco, as linhas se
   esticam até a mais comprida.
4. No DXF, o justificado sai à esquerda (com as mesmas linhas).

**Mover:** puxe o grip azul (o ponto onde o texto começa), ou use Mover, Copiar, Rotacionar e Espelhar
como em qualquer objeto. **Girar um grupo de textos** (também na prancha): cada texto gira junto com o grupo,
para o mesmo lado, em volta do ponto que você escolheu; na prancha, o ângulo digitado é o da tela
(positivo = anti-horário), como na planta. A altura é de papel: na planta a 1:50 ou a 1:100, o texto sai impresso do
mesmo tamanho. Os textos ficam na layer **Textos** e no pavimento em que foram escritos.

### Cota de nível (como no Archicad)

A ferramenta **Nível** (tecla **⇧Q**, na **Documentação**) põe a **cota de nível**: a altura de um elemento
medida desde o **0 do térreo** (±0,00, +3,15, -0,45...). Ela é **calculada a cada desenho**: se a laje, a parede
ou a cobertura mudar, ou se a altura de um pavimento mudar, a cota muda sozinha.

**Na planta** — o marcador redondo (a bolinha com dois quartos cheios e a cruz) com a cota ao lado:
1. Escolha **Nível** (⇧Q) e, no painel, a **Altura do texto** e o **Diâmetro do marcador** (mm no papel).
2. Clique **na laje**, **na parede** ou **na cobertura**: a cota é a do **topo** dele (na cobertura, o topo
   da água naquele ponto). Clicando **fora** deles, vale o **piso do pavimento**. Exemplos: na laje do térreo,
   **±0,00**; na planta de cobertura, na laje que está a 3,15 m, **+3,15** — automaticamente.
3. Selecione a cota para mudar a altura do texto e o diâmetro; o painel mostra a que ela está presa (topo da
   laje, da parede, da cobertura ou o piso do pavimento).
   Na **malha**, a cota é a da **superfície naquele ponto** (numa rampa, muda conforme o lugar); a laje e a cobertura em cima dela
   ganham o clique.
4. O **grip** leva a cota para outro lugar — e ela passa a ser a do elemento que estiver lá. Na paletinha do
   grip, **Mover** (com o **Ctrl**, copiar). **Del** apaga.

As cotas de nível ficam na layer **Cota Nível**: desligue-a para tirar todas de uma vez. Um projeto de antes ganha essa layer ao abrir, e as
cotas de nível dele (das plantas, dos cortes e das fachadas) que estavam na layer das cotas passam para ela.

**No corte e na fachada** — o triângulo com a cota em cima:
1. Abra o corte (ou a fachada) e escolha **Nível** (⇧Q); no painel, a **Altura do texto** e o **Tamanho do
   triângulo** (mm no papel).
2. Clique **na laje**, **na cobertura** ou **na parede** cortada: o triângulo vai para o **topo** dele e fica
   **preso**: se o elemento subir ou descer (ou a altura do pavimento mudar), o triângulo **sobe e desce junto**.
   Na **malha**, o triângulo vai para o **topo dela** naquela vertical da vista.
   Perto de uma **linha de nível** do pavimento, ele fica preso ao piso daquele pavimento. No **vazio**, vale a
   altura do ponto clicado.
3. Ela vai para a **prancha**, o **PDF** e o **SVG** junto com o corte.

### Rótulo e ID do elemento (como no Archicad)

**O ID do elemento** é o nome que um elemento leva na documentação: *Parede Tijolo 15cm*, *Telha
Fibrocimento i=10%*, *Caixa d'Água 500 litros*, *Revest. Cerâmica*. Selecione o elemento e digite no
campo **ID do elemento**, logo abaixo da Layer, no painel da direita. Vale para **parede, porta, janela,
laje, cobertura, pilar, viga, trama e desenho 2D / bloco** — com vários selecionados, o ID vai para
todos. O do **acabamento** (a cerâmica, a textura) fica na janela **Acabamentos…**, no campo *ID do
elemento*.

**O Rótulo** (⇧N, em *Documentação*) mostra esse ID com uma seta:

1. **⇧N** (ou o botão *Rótulo*). Passando o mouse, o elemento que vai ser rotulado fica **destacado em
   laranja**.
2. **Clique no elemento** — a ponta da seta nasce ali.
3. **Clique onde fica o texto** — é o *joelho*: dele sai um trecho horizontal (o ombro) e o texto vem
   depois, para o lado em que você clicou.

**O rótulo acompanha o ID:** ele não guarda o texto, guarda *quem* ele aponta. Mudou o ID no painel do
elemento (ou no painel do próprio rótulo), mudam todos os rótulos dele. Elemento **sem ID** mostra uma
descrição: *Parede 15 cm*, *Laje 10 cm*, *Pilar 30x30*, *Telha Fibrocimento i=10%*, a família da
janela, o nome do bloco ou do acabamento.

**No corte e na fachada** o Rótulo funciona do mesmo jeito, e pega também o que só existe no desenho
gerado: a parede cortada, a laje, a cobertura, a porta e a janela, o pilar, a viga — e a **faixa do
acabamento** (clique no azulejo do banheiro e o rótulo mostra *Revest. Cerâmica*). O rótulo do corte fica
na documentação daquele corte e vai para a prancha junto com ele.

**A calha e o rufo** (08/12/2026): no corte e na fachada, o Rótulo clicado na **calha** mostra o nome dela, e não o da telha; clicado
no **rufo** (a chapa do topo da parede com *Rufo no topo*), mostra o nome do rufo, e não o da parede. Na planta, o Rótulo clicado na
calha do telhado também. O nome vem das Definições: **Nome da calha** (no telhado, junto da largura da calha) e **Nome do rufo** (na
parede, logo abaixo de *Rufo no topo*), para quem usa calhas e rufos de materiais diferentes. Em branco, *Calha Metálica* e *Rufo
Metálico Galvanizado*. O mesmo nome sai nos **quantitativos** (*Calhas: Calha Metálica*; *Rufo no topo de muro e platibanda: Rufo
Metálico Galvanizado (chapa…)*), uma linha por nome.

**O texto em várias linhas** (09/12/2026, como no Archicad):

1. Com a Seta, dê **duplo clique no texto do rótulo**: a caixa de texto abre ali, com o texto dele.
2. **Shift + Enter** quebra a linha onde está o cursor; **Enter** grava; **Esc** desiste.
3. Ou, com o rótulo selecionado, escreva no campo **Texto do rótulo** do painel (Shift + Enter quebra a linha).

Só quebrando as linhas do texto automático, o rótulo **continua acompanhando o ID** (mudou o ID, muda o rótulo, com as quebras nas mesmas palavras). Escrevendo outro texto, ele fica com o seu texto. Apague tudo para voltar ao automático. Ctrl+Z volta.

**O estilo** (Info Box da ferramenta, para os próximos; painel do rótulo selecionado, para ele):
**altura do texto** e **tamanho da seta** em mm de papel (saem do mesmo tamanho em qualquer escala),
**cor do texto**, **cor da linha e da seta**, e a ponta: **seta cheia, seta aberta, ponto, tique ou sem
seta**. O padrão é texto preto com linha e seta vermelhas, como no seu Archicad.

**Editar depois:** clique no texto (ou na linha) do rótulo para selecionar. No painel: **Aponta para**
lista tudo o que está na ponta da seta (no corte, o acabamento e a parede debaixo dele) — troque ali se o
clique pegou o vizinho; **ID do elemento** muda o ID do elemento apontado. Os **grips** movem a ponta da
seta e o joelho; **Mover, Copiar, Rotacionar, Espelhar** e **Stretch** levam o rótulo junto; **Del** apaga.
Apagando o **elemento**, os rótulos dele saem junto (o Ctrl+Z traz os dois). O rótulo nasce na layer
**Textos**.

### Zonas (ambientes)

A zona dá **nome e área** a cada cômodo, como no Archicad.

1. Tecla **Z** (ou botão **Zona**).
2. Clique **dentro de um cômodo** fechado por paredes — ou **dentro de um retângulo, círculo, elipse ou
   polilinha fechada** do desenho 2D, ou ainda de uma região que **as linhas do desenho e o contorno da
   laje** fechem (veja *Ambiente aberto*, abaixo). A zona aparece pintada, com um **carimbo** no meio: o nome
   genérico ("Ambiente 1") e a área em m². A **barra de espaço** faz o mesmo no ponto do cursor.
3. Clique dentro dos outros cômodos, um por um. O mesmo contorno não recebe duas zonas.
4. Para dar o nome: aperte **Esc**, clique no carimbo (ou em qualquer lugar dentro do cômodo) e digite
   em **Nome do cômodo**, no painel da direita — "Sala", "Dormitório 1", "WC".

**Área permeável, jardim, projeção — zona sem paredes:** desenhe o contorno com **Retângulo**, **Círculo**,
**Elipse** ou **Polilinha fechada** (em Desenho 2D) e aplique a zona dentro dele. É assim que se monta a
área permeável exigida pela prefeitura: o contorno fica no desenho e a zona dá o nome e o m², que entram
no quadro de áreas. A zona fica **presa àquele contorno** — estique ou mova o retângulo e a área se
refaz sozinha.

**Ambiente aberto de um lado — a área de serviço, o terraço, a varanda:** um cômodo que só tem parede
em dois ou três lados não é um contorno fechado, e antes a zona saía torta. Agora o programa fecha o
que falta com **qualquer traço que esteja ali**: as **linhas, polilinhas e retângulos** do desenho 2D —
inclusive quatro linhas soltas feitas com o comando **Linha** — e o **contorno da laje** do piso. Basta
o clique cair dentro de uma região que feche de verdade. Se nada fechar, o programa **avisa** em vez de
criar uma zona cortada na diagonal: desenhe uma linha no lado aberto (ou faça a laje) e clique de novo.

**A laje manda, quando ela é a menor.** Entre o cômodo das paredes, um contorno 2D e o que as linhas e
as lajes fecham, o programa fica sempre com a **menor** área em volta do clique. É o que faz a **laje
de uma varanda** desenhada no meio do terreno virar a zona dela: clique dentro da laje e a zona nasce
com a área da laje, não com a do terreno inteiro. Nos cômodos normais as três detecções dão o mesmo
resultado, então nada muda no que você já desenhou.

**Tamanho e cor do texto:** com a zona selecionada, o painel tem **Altura do texto (mm)** e **Cor do
texto**. A altura é medida **no papel**, como a cota: 3 mm é o padrão, e a linha da área sai um pouco
menor que a do nome (ou a altura que você escolher, abaixo). Numa planta cheia, 2 mm deixa o carimbo caber na circulação; numa prancha de
implantação, 5 mm faz o nome do ambiente ser lido de longe. Para as **próximas** zonas, os mesmos
campos estão no painel da ferramenta Zona.

**O nome em mais de uma linha** (como o carimbo da zona do Archicad):

1. Selecione a zona (clique no carimbo) e abra **Definições…**.
2. Em **Nome do cômodo**, aperte **Enter** onde a linha deve quebrar: "Área" ↵ "de Serviço". O carimbo
   continua centrado no mesmo ponto.
3. Ou escolha **Quebrar o nome: Automática (pela largura do ambiente)**: o nome que passa da largura do
   cômodo quebra sozinho nas palavras (uma palavra nunca se parte). As zonas novas já nascem assim; as
   de antes ficam como estavam até você escolher. Com o carimbo levado para fora do cômodo, não quebra.
4. Na **Infobox**, o campo do nome é largo e a quebra aparece como **↵**; para pôr uma quebra digitando
   ali, use **Shift+Enter** (o Enter sozinho confirma).

No quadro de áreas, nos quantitativos, no nome dos cortes e no IFC o nome sai numa linha só.

**A altura da área e mostrar a área:** nas Definições da zona, **Altura do nome (mm)** e **Altura da área
(mm)** são separadas; com a da área vazia, ela sai 5/6 da do nome, como sempre. **Mostrar a área**
desmarcado tira a área do carimbo (o nome fica no centro); a área continua no quadro de áreas e nos
quantitativos.

**A área acompanha as paredes:** mova, estique ou apague uma parede e a área se refaz. Se o cômodo deixar
de ser fechado, ou se o contorno 2D for apagado, a zona fica **órfã** — o carimbo fica vermelho e o painel
avisa — e mantém a última área.
A área é a **área útil**: medida pela face de dentro das paredes, descontando pilares e paredes soltas
no meio; nas portas, a zona fecha na linha da parede.

**Ambiente integrado — separar a cozinha da sala:** quando um cômodo só tem uma zona mas a prefeitura
exige as áreas separadas, use os outros dois modos do painel da ferramenta, em **Como marcar a zona**:

- **Retângulo — dois cantos**: clique um canto e o oposto;
- **Polígono — clique os cantos**: clique os cantos e feche no primeiro, com o **botão direito** ou
  **Enter**; **Esc** apaga o último.

Nesses dois modos o **osnap funciona normalmente** — os cantos, os meios e as faces das paredes atraem o
cursor, como na Laje —, então a divisa entre a sala e a cozinha encosta exata na face da parede. No modo
**Automática** o clique continua livre, sem osnap: ali o que importa é dentro de qual ambiente você clicou,
e grudar numa parede faria a zona escapar do cômodo.

Desenhando **dentro** de um ambiente, a zona sai **exatamente como você desenhou** — inclusive numa
área aberta, sem paredes de todos os lados. Pode desenhar passando por cima das paredes: aí sim a zona
é **aparada pelo ambiente em volta**. E é isso que
mantém a promessa de sempre — **mova a parede e a área se refaz**, porque o polígono é recortado de novo
pelas paredes a cada desenho. Os cantos da zona desenhada têm **grips**, para ajustar a divisão depois.
Num cômodo em L, a zona vale na perna onde ela foi desenhada.

**Carimbo:** puxe o grip azul para tirá-lo do meio (numa sala com mobiliário, por exemplo); o botão
*Carimbo de volta ao centro* devolve. **Ângulo do carimbo:** no painel da zona — resolve a circulação
estreita, em que o nome e a área não cabem na horizontal; digite 90 e o carimbo acompanha o corredor.
**Cor:** no painel da zona, ou para as próximas no painel da ferramenta.

**Quadro de áreas:** com a ferramenta Zona ativa, o painel da direita mostra todas as zonas, **por
pavimento**, com o subtotal de cada pavimento e o **total do projeto**.

As zonas ficam na layer **Zonas** — esconda a layer para ver a planta sem as cores e os carimbos.

### Legenda de acabamentos da zona

![A legenda de acabamentos no carimbo da zona e no painel: ○ piso, △ parede, □ forro, ⬡ rodapé, ◇ soleira.](manual/legenda-acabamentos.jpg?v=b7b430a7)

Como no Archicad: cada ambiente diz o que tem no **piso**, na **parede**, no **forro**, no **rodapé** e na
**soleira** — no carimbo da zona, abaixo da área, cada um é um **símbolo com o código** do acabamento dentro:

| Símbolo | Onde |
|---|---|
| ○ círculo | piso |
| △ triângulo | parede |
| □ quadrado | forro |
| ⬡ hexágono | rodapé |
| ◇ losango | soleira |

1. Crie os acabamentos na biblioteca (painel **Projeto → Acabamentos…**). O **código** que vai no símbolo é o
   **ID do elemento** do acabamento (por exemplo *P-01*); sem ele, é o **número** do acabamento na biblioteca
   (1, 2, 3…).
2. Selecione a zona (clique no carimbo ou dentro do cômodo). No painel, em **Legenda de acabamentos**, escolha
   o acabamento de cada lugar (*— nenhum —* tira).
3. A marca **na legenda** de cada linha liga ou desliga o símbolo no carimbo — desligado, ele sai da planta
   mas continua nas tabelas.
4. **Tamanho dos símbolos (mm):** medido no papel, como a altura do texto.
5. Várias zonas selecionadas: o que você escolher vale para todas (o que estiver diferente entre elas aparece
   como *(vários)* e não muda).

**As tabelas:** em **Quantitativos…** aparecem duas tabelas novas (também no CSV e na prancha):

- **Acabamentos dos ambientes** — cada zona com a área, o perímetro e o código de cada lugar;
- **Legenda de acabamentos** — o que é cada código e **quanto** dele vai na obra: piso e forro em m² (a área
  da zona), parede em m² (o perímetro vezes o pé-direito, sem os vãos das portas e janelas), rodapé em m (o
  perímetro sem as portas) e soleira em unidades (uma por porta do contorno; a porta entre dois cômodos
  conta uma vez só), com os ambientes onde ele está.

## Cortes, fachadas e 3D

As vistas geradas do modelo: documentar o corte e a fachada e navegar no 3D.

### Cortes

![O corte gerado do modelo — mudou a planta, o corte se refaz sozinho.](manual/corte.jpg?v=e9181844)

![O corte transversal, com o telhado, as calhas e os nomes dos ambientes.](manual/corte-transversal.jpg?v=db126b66)

Depois dos dois cliques da linha, o corte pergunta para onde olha:

- linha **horizontal**: **↑** para cima ou **↓** para baixo
- linha **vertical**: **←** esquerda ou **→** direita
- ou **clique** do lado desejado

As setas da marca na planta mostram a direção escolhida, e o corte gerado mostra o que
se vê naquele sentido. Para mudar depois, selecione a linha do corte: o painel tem os
dois botões de direção e a profundidade de visão. A linha selecionada tem **grips**: nas
duas **pontas**, para esticar ou encurtar a linha na direção dela, e no **meio**, para
mover a linha inteira. Linha com menos de 50 cm é recusada.

**Puxar a cabeça do corte não mexe na documentação.** A medida ao longo do corte sai de um **ponto fixo**
(onde a linha começou quando o corte nasceu), e não da ponta da linha. Por isso, ao esticar ou encurtar a
linha pelos grips, o desenho do corte e tudo o que foi documentado nele (cotas, textos, tramas, desenho 2D,
rótulos) ficam onde estão — só aparece ou some o que entra ou sai da linha. *Corte antigo que já ficou com a
documentação deslocada:* volte a cabeça para onde ela estava quando a documentação foi feita e, no painel do
corte, clique em **Alinhar pela cabeça atual**.

**O corte é do tamanho da linha.** Só entra no desenho o que está **entre as duas pontas** da
linha e, para trás dela, até a **profundidade de visão**. Um muro que passa ao lado da ponta, sem
cruzar a linha, não aparece. Para incluir algo, estique a linha pelo grip da ponta até passar
por ele; para ver mais longe atrás do corte, aumente a profundidade no painel.

**Alinhar a cabeça de um corte com a de outro** (01/12/2026): selecione o corte, clique no ponto quente da ponta
(a cabeça, onde fica o marcador) e leve o mouse perto da vertical (ou da horizontal) da cabeça do outro corte: a
**guia de alinhamento** aparece tracejada e o ponto gruda nela; clique. As pontas dos outros cortes e das elevações
também atraem no osnap. Isso só vale mexendo num corte ou numa elevação (o ponto quente deles, ou as ferramentas Corte e
Elevação): nos outros comandos, as linhas de corte, que atravessam o projeto, não atrapalham o desenho.

**O marcador do corte (como nas Definições do Corte do Archicad)**: selecione a linha de corte e escolha
no painel, em **Marcador**:
- **Símbolo**: *Seta simples* (o de antes), *Círculo com a letra e triângulo* (o do Archicad: o triângulo
  cheio aponta para onde o corte olha) ou *Triângulo cheio com a letra*.
- **Cabeça**: nas duas pontas ou no meio.
- **Tamanho do sinal (mm)**: medido no papel, sai igual em qualquer escala.
- **Linha**: contínua ou **segmentada** (só um trecho em cada ponta, com o comprimento em mm).

O que se escolhe vira o padrão dos próximos cortes.

**O nome dos ambientes no corte**: toda **zona** que a linha de corte atravessa mostra o **nome** dela no
meio do trecho cortado, com a base do texto **encostada no piso** do pavimento, em negrito, com a altura e
a **cor do texto** da zona. No painel da vista do corte, **Mostrar o nome dos ambientes cortados** liga e
desliga, só naquele corte.

**Zona que não é ambiente — a Área Permeável:** ela é zona (para o quadro de áreas), mas o nome dela **não
aparece nos cortes**. Cada zona tem, no painel dela, **Mostrar o nome nos cortes**: desligue nas que não são
ambiente (jardim, projeção, calçada). A zona chamada **Área Permeável** já vem desligada; ligue se quiser.
**O nome nunca some** (desde 09/12/2026): quando o trecho cortado é mais estreito que o texto (a 1:100 o texto dobra de tamanho no
modelo), o nome **quebra nas palavras** (*Área de / Serviço*) e, se a palavra maior ainda não cabe, **diminui até 60%**. As linhas
sobem a partir do piso. Antes, o nome que não cabia não era escrito (o Dormitório 2 e a Área de Serviço do Corte E-E).

**Furo na parede pelo corte ou pela fachada**:
1. Abra o corte (ou a fachada) em que a parede aparece **de frente**.
2. Desenhe o furo com as ferramentas 2D: **círculo**, **retângulo**, **elipse** ou **polilinha fechada**.
3. Clique na parede (ela fica selecionada) e, no painel, **Furar com um desenho 2D desta vista…**
4. Clique **dentro** do desenho (ou aperte **Espaço**). O furo atravessa a espessura toda da parede, com o
   formato do desenho — aparece no corte, nas fachadas, no 3D e desconta da alvenaria no quantitativo.

O desenho 2D pode ser apagado depois: o furo fica. **Tirar o último furo** (no painel da parede) desfaz.

- **Vale também na parede curva**: o furo atravessa a curva **na direção em que você olhava** na vista
  (como uma broca empurrada de frente). Mover, girar ou espelhar a parede leva o furo junto.
- As faces da parede furada saem **lisas**, na fachada, no corte e no 3D: sem os riscos de cima a baixo
  que apareciam nas pontas do círculo, e sem o "pente" de linhas dentro do furo redondo.

### Elevações (fachadas), como no Archicad

A **Elevação** é um ponto de vista com **linha** e **marcador** na planta, como o corte. O projeto já vem com **quatro**:
**Fachada sul, norte, leste e oeste**, com o marcador em volta do prédio. Elas se **selecionam, editam e apagam** como
qualquer elemento, e você cria quantas quiser. Enquanto ninguém mexe numa das quatro, a linha dela acompanha o prédio
sozinha e a vista mostra o prédio inteiro, visto de fora.

**Passo a passo — criar uma elevação:**
1. **Ponto de Vista ▸ Elevação** (tecla [[⇧F]]). Nas definições da ferramenta, escolha o **Limite horizontal** (Infinito
   ou Limitado).
2. Clique as **duas pontas** da linha, na planta.
3. Aparece o **cursor Olho**: clique do **lado** para onde a elevação olha (ou use as setas). No limite **Limitado**, esse
   clique também marca a **linha limite**.
4. A elevação entra em **Elevações**, no Navegador. **Duplo clique** no nome, ou no marcador na planta, abre a vista.

**Os pontos quentes** — clique na elevação (no marcador ou na linha): aparecem os pontos azuis. Clique num ponto e depois
no destino:
- as **pontas da linha** alongam a linha, na direção dela;
- o **meio da linha** move a linha;
- o ponto **de trás do símbolo** move o **marcador com o texto**. Ele fica onde você puser, mesmo que a linha mude
  depois;
- o ponto **do texto** move **só o texto**; o símbolo fica no lugar;
- no limite Limitado, o ponto da **linha limite** muda até onde a elevação enxerga.

**As definições** (**⚙ Definições…** ou a barra de cima):
- **ID de Referência** e **Nome**: o número no marcador e o nome no Navegador e no título da vista (no Navegador, **F2**
  também renomeia);
- **Mostrar nos pavimentos**: em todos, ou num só;
- **Olhando para**: troca o lado;
- **Limite Horizontal**: **Infinito** mostra tudo o que está atrás da linha, desde que não fique escondido; **Limitado**
  mostra só o que está entre a linha e a linha limite (a **Profundidade**);
- **Marcador**: o texto de cima, o tamanho em mm de papel, **Imprimir o marcador nas pranchas**, e os botões que voltam o
  marcador à linha e o texto ao símbolo.

**Como a vista é recortada:** ela vai só até as **pontas da linha**. Se faltar parte do prédio, alongue a linha. Se a
linha atravessar o prédio, ele aparece **cortado**, como num corte.

**Apagar:** selecione e aperte **Del** (ou **Del** no nome, no Navegador). **Ctrl+Z** volta. A linha e a região são só de
tela: não saem na prancha. O marcador sai se **Imprimir o marcador nas pranchas** estiver ligado: nas elevações novas ele
vem ligado; nas quatro de fábrica, desligado, para as pranchas que você já tem não mudarem. O marcador, a linha e a região
seguem a layer dos cortes.

### Documentar o corte e a fachada

![A fachada: as esquadrias, os níveis e o desenho 2D que você acrescentar.](manual/fachada.jpg?v=de760275)

A aba de um **corte** ou de uma **fachada** abre a vista **no mesmo canvas da planta** — não é mais um
desenho travado. O desenho gerado do modelo (paredes cortadas com trama, o que se vê, as marcas de nível)
é o **fundo**: ele se refaz sozinho quando você muda a planta. Por cima dele você documenta, e o que
desenha fica guardado **naquela vista**.

**O que vale aqui:** **Cota**, **Texto**, **Trama** e o **Desenho 2D** (linha, polilinha, retângulo,
círculo, elipse, arco), com **osnap** nas pontas, meios e linhas do desenho gerado, **linhas-guia**,
**zoom e pan**, **grips**, **Mover/Copiar/Rotacionar/Espelhar**, **Del** e **Ctrl+Z**. Escolher uma
ferramenta de projeto (Parede, Esquadria, Laje…) volta para a planta, porque é lá que o modelo se
desenha.

**A cota que acompanha o projeto:** ao cotar, o cursor gruda nas **alturas do modelo** — piso e teto de
cada pavimento, **peitoril** e **verga** de cada esquadria, base e topo de parede, laje e cumeeira (a
marca do osnap é um traço com cruz). A cota presa a essas alturas **se refaz com o projeto**: mudou o
pé-direito de 2,80 para 3,00 na planta, a cota do corte passa a medir 3,00 sozinha. **O mesmo vale para
as esquadrias**: a cota presa ao peitoril ou à verga de uma janela acompanha **aquela** janela — mude a
altura, o peitoril ou a largura dela na planta, ou troque o tipo, e a cota do corte já sai com o valor
novo, sem precisar cotar de novo. Duas janelas iguais em paredes diferentes não se confundem: vale a que
está **embaixo do ponto que você clicou** no corte. Um ponto clicado livremente fica onde foi posto.

**Onde isso aparece:** na tela, no **viewport da prancha** (junto com as marcas de nível) e no **PDF** —
é o mesmo desenho.

**A escala** da vista é a **escala dos cortes** do projeto (no seletor **Escala** da barra de baixo, com o corte aberto): ela
define o tamanho dos textos, das cotas e das tramas no papel, e as penas afinam sozinhas de 1:25 a 1:200.

Cada corte e cada fachada guarda a sua documentação; ela é salva com o projeto e não se mistura com a
planta.

### Linhas de nível no corte e na fachada

Cada pavimento pode marcar o seu nível no corte e na fachada, como no Archicad: um **traço fino
tracejado** atravessando o desenho e, à direita, a **cota** (`±0,00`, `+2,80`, `-0,15`) com o
**nome do pavimento** embaixo.

Para ligar ou desligar: abra **Pavimentos**, no topo, e use a coluna **Corte** — um tique por
pavimento, igual às Definições de Pisos do Archicad. Desmarcado, aquele nível some dos cortes e das
fachadas; o desenho não muda em nada além disso.

O nome que aparece é o da coluna **Nome** da mesma janela, em maiúsculas — renomeie ali (por
exemplo "PLANTA BAIXA", "COBERTURA") e o corte acompanha.

**O desvio do nome** (08/12/2026, como o cotovelo do Revit e o escalonamento da cabeça da Grelha): quando dois pavimentos ficam
muito perto (a Fundação a 30 cm do Térreo), os nomes saem um em cima do outro. Para afastar:

**Puxar os nomes para o lado** (desde 10/12/2026): o mesmo ponto quente, arrastado para a **direita** ou para a esquerda, leva os nomes de **todos** os níveis daquela vista juntos (alinhados), e a linha tracejada vai até eles; arrastado para cima ou para baixo, continua sendo o desvio daquele nome. Ctrl+Z volta. **Toda linha de nível ligada aparece**, também acima ou abaixo do desenho (antes, sem a Grelha, o nível acima do telhado ficava de fora).

1. Abra o corte ou a fachada, com a **Seta**.
2. Leve o mouse para perto da linha de nível: aparece o **ponto quente** azul na ponta dela, do lado do nome.
3. **Arraste** o ponto para cima ou para baixo (ou clique nele, leve o mouse e clique de novo). O nome vai junto, e a linha faz o
   desvio: um trecho inclinado a 45° e o reto até o nome. **Esc** desiste.
4. Para desfazer, traga o ponto de volta para perto da linha (o desvio some) ou use o **Ctrl+Z**.

O desvio é de cada corte e de cada fachada (o mesmo pavimento pode ficar no lugar em outra vista) e sai igual na prancha, no PDF, no
SVG e no DXF.

### Selecionar no corte e na fachada

No corte e na fachada, o desenho gerado **também se clica**. Aperte **Esc** e clique numa parede
seccionada, numa laje, numa cobertura, num pilar, numa viga ou numa **porta ou janela**: ela fica
**azul** e o painel da direita abre as propriedades dela, as mesmas da planta.

- **É o mesmo elemento da planta**, não uma cópia: mudar a espessura da parede, a largura, a altura ou
  o peitoril da janela ali muda no projeto inteiro, num só passo do **Ctrl+Z**.
- **Tab** passa para o que está **atrás** — a ordem é do mais perto do observador para o mais longe, e
  o que foi cortado vem primeiro.
- Dá para selecionar até o que é de **outro pavimento** e aparece naquele corte (o programa avisa de
  qual pavimento é) e editar dali, sem trocar de pavimento.
- **Del** apaga o elemento **do projeto** — ele é do pavimento, não do desenho da vista. O programa
  avisa, e o Ctrl+Z devolve.
- Layer desligada ou travada não é selecionável, como na planta.
- O que ainda **não** se faz na vista: **mover** e puxar **grips**. Isso continua sendo trabalho de
  planta.

### Detalhes (a região ampliada, que acompanha o projeto)

![A aba do detalhe D-01 em 1:20: o fundo é o desenho do projeto dentro da região (tracejada), e o painel com a escala e a origem.](manual/detalhe.jpg?v=eafb64b6)

O **detalhe** é um pedaço de uma **planta**, **corte** ou **fachada** ampliado numa escala própria (1:10, 1:5...)
para cotar e documentar — como a ferramenta Detalhe do Archicad.

1. Na planta, no corte ou na fachada, tecla [[⇧W]] (botão **Detalhe**, em Documentação). No painel, o **nome**
   (*D-01*, *D-02*... sai sozinho) e a **escala**.
2. Clique os **dois cantos** da região e depois onde fica o **marcador** (o círculo com o nome, ligado à região).
3. O detalhe ganha uma **aba** própria (com ◎). Abra pela aba — ou com **duplo clique** no marcador.
4. Na aba, o fundo é o desenho do projeto dentro da região, na escala do detalhe. **Cote, escreva, ponha tramas
   e desenho 2D** por cima: é a documentação do detalhe, na escala dele (a barra de baixo mostra *Escala do
   detalhe*).
5. Para a prancha: no **Mapa de vistas**, o detalhe aparece como qualquer vista.

> [!IMPORTANTE]
> O detalhe **se atualiza sozinho**: o fundo é o desenho do modelo, ao vivo. Mudou a parede, a laje, a
> esquadria dentro da região — o detalhe mostra o novo, na tela, na prancha e no PDF.

No painel do detalhe: **Ir para a origem**, **Enquadrar**, o **título** e a **escala**. Da planta entram só os elementos de construção (paredes,
esquadrias, lajes, escadas...); as cotas e os textos da planta ficam de fora — a documentação do detalhe é feita
nele.

**O marcador na origem — mudar a região, mover o círculo, apagar:**

1. Na planta, no corte ou na fachada de origem, com **nenhum comando** ([[Esc]]), clique na **borda** da região ou no **círculo** do detalhe. Ele fica azul, com os **grips**.
2. Puxe o grip de um **canto** ou do **meio de um lado**: a região cresce ou encolhe (o lado oposto fica) e o fundo do detalhe muda junto.
3. Puxe o grip do **círculo**: o marcador vai para outro lugar (a linha até a região se refaz). Na paletinha do grip, **Mover o elemento inteiro** leva a região e o círculo juntos.
4. No painel, **Círculo (raio)** e **Texto** diminuem ou aumentam o marcador (em mm do papel: 3 a 10 mm o círculo, 1,8 a 5 mm o texto). O próximo detalhe nasce do mesmo tamanho.
5. [[Delete]] apaga o detalhe: o marcador, a aba, a documentação dele e a vista dele nas pranchas. [[Ctrl+Z]] desfaz.

O duplo clique no círculo (ou **Abrir o detalhe** no painel) abre a aba dele.

**Cotar e rotular dentro do detalhe:** o **osnap** pega as pontas, os meios e as linhas do desenho de fundo (o corte, a fachada ou a planta de origem), e a cota pode se prender às **alturas do modelo** (piso, teto, peitoril, verga...), como no corte. O **Rótulo** ([[⇧N]]) clica no elemento do fundo — a parede, a laje, a esquadria — e mostra o **ID do elemento** dele.

> [!DICA]
> A cota presa a uma altura **acompanha o projeto**: mude a altura da parede, da platibanda, da laje ou do pé-direito e a cota do detalhe (e do corte) vai junto. A parede sob um lado em **platibanda** sobe até ela — a cota no topo dessa parede segue o maior dos dois. Clique **no elemento cortado** (o osnap na ponta dele): em alturas iguais, a cota se prende à parede cortada ali, não à do fundo. As cotas **antigas** (de antes de 30/10) que ficaram soltas no topo de uma parede sob platibanda se prendem a ela sozinhas ao abrir o projeto.

**Na prancha**, a escala de cada vista vai de **1:1 a 1:500** (o detalhe em 1:5 ou 1:10, a implantação em 1:500). Escolhendo um detalhe no **Mapa de vistas**, a escala dele já vem marcada.

### Retângulo de Seleção e F5: só uma área em 3D (como no Archicad)

1. Clique em **Ret. Seleção** (<kbd>⇧X</kbd>), no alto da caixa de ferramentas.
2. Em **Pisos**, escolha **Todos os Pisos** (o contorno **grosso**, a seleção "dupla": pega a área em todos os pavimentos) ou **Piso Único** (o contorno fino: só o pavimento ativo).
3. Em **Geometria**, escolha **Retângulo** (dois cliques) ou **Retângulo rodado** (três cliques: a base inclinada e a largura).
4. Clique os cantos na planta.
5. Aperte <kbd>F5</kbd>: o 3D abre mostrando **só a área**, recortada no contorno. A aba passa a dizer *3D / Retângulo de Selec., Todos os Pisos*.
6. Para voltar: **Mostrar Tudo em 3D**, no aviso sobre o 3D, ou em **Visualização ▸ Elementos Vista 3D**.

Com o Retângulo colocado, <kbd>Ctrl</kbd>+<kbd>A</kbd> seleciona tudo o que tem alguma parte dentro dele. <kbd>Esc</kbd> tira a seleção e, depois, o Retângulo; desenhar outro substitui o anterior; trocar de ferramenta não o tira.

Com **elementos selecionados**, o <kbd>F5</kbd> mostra **só eles**, mesmo com o Retângulo na tela: a seleção manda, como no Archicad.

> [!NOTA]
> No navegador, o <kbd>F5</kbd> recarregava a página. No ARKITETUS ele é este comando; para recarregar, use <kbd>Ctrl</kbd>+<kbd>R</kbd>.

### Seleção Rápida (como no Archicad)

Desligada, só o clique no **contorno** seleciona: o meio da parede, do pilar e da viga não pega nada. Ajuda quando há um elemento sobre o outro.

Decide se o clique da ferramenta **Seta** pega o elemento em qualquer parte ou só pelo contorno. Vem **ligada**.

**Ligar e desligar:** com a **Seta** ativa (<kbd>Esc</kbd>), clique no botão do **ímã** na Infobox, logo depois do nome da ferramenta. Aceso é ligado. O mesmo comando está em **Edição ▸ Seleção Rápida**. O programa guarda a sua escolha.

- **Ligada:** clique em qualquer parte do elemento: no meio da laje, da zona, da trama, do pilar ou do texto. Com o mouse parado, o cursor mostra um **ímã**.
- **Desligada:** clique no **contorno** ou na linha de referência (o cursor mostra uma **marca verde**). No texto, clique num **canto**. Clicar na superfície não seleciona: começa a janela de seleção. É o jeito de pegar uma parede que está sobre uma laje ou uma zona sem pegar a laje ou a zona. No duplo clique, o texto só abre para editar pelo canto.

O clique logo ao lado da borda, a poucos pixels, também pega o elemento, nos dois estados: não precisa acertar a linha nem clicar dentro dele.

**Inverter só por um clique:**

1. Com a Seta ativa, segure a <kbd>Espaço</kbd>. O botão do ímã mostra o estado invertido, e a barra de cima confirma.
2. Clique no elemento (<kbd>Shift</kbd> soma à seleção).
3. Solte a <kbd>Espaço</kbd>. Volta o estado de antes.

Com outra ferramenta, <kbd>Shift</kbd> + <kbd>Espaço</kbd> + clique volta para a Seta e seleciona.

Vale na planta, no corte, na elevação, na prancha e no 3D, onde o contorno é a **aresta** do elemento. Na prancha, a vista inserida se pega em qualquer parte da moldura; a regra vale para o que está desenhado na folha. O <kbd>Tab</kbd>, sobre vários elementos, percorre só os que o clique pegaria.

> [!NOTA]
> Como no ARKITETUS **Espaço + arrastar** move a vista, ele continua movendo: só o clique parado inverte a Seleção Rápida. A Espaço na Zona, na Laje e no Telhado segue sendo a varinha mágica.

### Cortes 3D (como no Archicad)

**Superfície cortada:** onde o Plano de Corte passa, a superfície sai **preta**. Na vista 3D, em **Visualização da Superfície em Corte**: **Pessoal** usa a cor que você escolher; **Usar Atributos do Elemento** pinta cada elemento na cor do material dele.

Os **Planos de Corte** recortam o modelo na vista 3D, para ver o interior. Guardam-se no projeto e nas vistas salvas; não mudam o modelo nem os cortes da documentação. Valem até **9 planos** ao mesmo tempo.

**Criar:**

1. Ligue **Cortes 3D** na barra de cima (ou em **Visualização ▸ Elementos Vista 3D**). Aparecem as **abas** laranja nos 4 lados da janela, no 3D e na planta.
2. **Arraste uma aba para dentro**: o plano entra pelo lado da aba e o modelo se recorta ao vivo, com a superfície cortada tampada. O plano para antes de esconder o modelo inteiro.
3. Clique **Finalizar** (ou **Cancelar**, ou <kbd>Esc</kbd>). Durante o arrasto as abas viram **lixeiras**: soltar nelas desiste.

**Mover (afastar) um plano já criado.** O botão **Cortes 3D** precisa estar ligado.

1. No **3D**, passe o mouse na **borda** do plano: ela fica **azul**, o cursor muda e a barra de cima confirma. Na **planta**, sem nenhum comando ativo (<kbd>Esc</kbd>), passe na **linha** tracejada do plano.
2. **Arraste** até o lugar. Também vale como no Archicad: **clique** na borda, mova o mouse e **clique** de novo.
3. No 3D, clique **Finalizar**. Na planta, o plano fica onde você o colocou.

**Apagar um plano.** Escolha um destes caminhos:

- Pegue o plano pela borda: as abas viram **latas de lixo** vermelhas. Leve até uma delas e solte.
- **Botão direito** na borda (ou na linha) ▸ **Apagar Plano de Corte**.
- Para tirar todos: **Visualização ▸ Elementos Vista 3D ▸ Apagar Todos os Planos de Corte**, ou botão direito numa aba.

**Rotacionar e reverter:** **botão direito** na borda abre também **Rotacionar Plano de Corte**, **Reverter a Direção do Plano de Corte**, **Mostrar Planos de Corte** e **Criar Plano de Corte Personalizado**.

> [!NOTA]
> Os planos das abas de cima e de baixo são horizontais e não têm linha na planta: edite-os no 3D. Desligar o botão **Cortes 3D** mostra o modelo inteiro sem apagar os planos.

**Plano Personalizado:** três pontos sobre o modelo, no 3D; na planta, dois pontos da linha e um terceiro para o lado que fica visível.

**A partir de um corte:** no painel do corte selecionado, **Criar um Plano de Corte Aqui** põe um plano na mesma linha. Os dois ficam independentes.


**O plano finalizado é transparente** (desde 19/11/2026): depois de **Finalizar**, o plano não tem mais o pano, só a borda laranja, para
não esconder o que fica embaixo do corte. Para afastar, mover ou levar à lata de lixo, passe o mouse na **borda**: ela acende em azul.
Enquanto o plano está em edição (antes de Finalizar), o pano continua, para se ver onde ele corta.

### Vista 3D (orbitar, perspectivas e a imagem para o fotorrealismo)

![A vista 3D realista, com o céu e as texturas dos acabamentos.](manual/vista-3d.jpg?v=afdc7827)

![A perspectiva salva da sala e da cozinha, com o mobiliário.](manual/3d-sala.jpg?v=333db821)

![O pátio, com as esquadrias e a grama.](manual/3d-patio.jpg?v=50ba746f)

![A garagem, com a porta camarão de vidro aberta para a sala.](manual/3d-garagem.jpg?v=dcd97960)

![A combinação de layers ESTRUTURA: as paredes em Arame, os pilares, as vigas e as lajes à mostra.](manual/3d-estrutura.jpg?v=239d4c09)

A aba **3D**, logo depois da *Planta baixa*, mostra o projeto inteiro em três dimensões — as mesmas
paredes, lajes, coberturas, pilares, vigas, portas e janelas do corte, com os **acabamentos** nas faces
(a cerâmica até 1,50 m, a pintura acima, a textura de fora), a **telha** da cobertura, o **vidro**
transparente e a **sombra do sol**. Mudou algo na planta, o 3D já vem certo.

**Elementos furados e com esquadria**: a parede com furo (redondo, retangular, cortando a borda; **reta ou curva**), a parede com
porta ou janela, a laje e a cobertura furadas saem com a **face lisa** de qualquer ângulo — de frente ou bem
de lado, selecionadas (o azul) ou não. Por dentro, o programa monta o elemento em pedaços em volta do furo,
mas tira da malha as faces que ficam escondidas entre um pedaço e outro e "costura" a face da frente (sem
frestas); só aparecem as faces de verdade: a frente, o fundo e o contorno do furo.

**Medir no 3D**: no painel, **Medir distância** e dois **cliques** no modelo — a régua laranja aparece
por cima do 3D e o painel mostra a distância, o ΔX, o ΔY e o ΔZ. Com **Atrair para os cantos (osnap)**, o
ponto vai para o canto mais perto da face clicada; desligado, fica onde você clicou. Arrastar continua
orbitando. **Esc** (ou o botão de novo) termina.

**Com o mouse:**

| Gesto | Faz |
|---|---|
| arrastar | **orbita** em volta do centro |
| botão direito, botão do meio ou **Shift**+arrastar | **move** a vista (pan) |
| roda | **aproxima** do ponto que está sob o cursor |
| duplo clique numa parede, no telhado... | põe o **centro da órbita** ali |
| **F** | enquadra o projeto inteiro |
| **clique** (sem arrastar) num elemento | **seleciona**: ele fica em azul e o painel mostra as propriedades dele |
| **Shift**+clique | soma o elemento à seleção (ou tira) |
| clique no céu ou **Esc** | limpa a seleção e o painel volta às opções da vista |

**Editar pelo 3D.** Clique numa parede, porta, janela, laje, telhado, pilar ou viga. O painel da direita
passa a ser o do elemento, o mesmo da planta: a altura da parede, a largura e o peitoril da janela, a
inclinação e os lados do telhado, os acabamentos, a layer, o ID... O 3D se refaz na hora. Vale também para
os elementos de **outro pavimento** (o telhado do pavimento de cima, por exemplo), sem trocar de pavimento.
**Del** apaga o selecionado e **Ctrl+Z** desfaz, como na planta. O azul da seleção não sai na imagem salva
nem no Renderizar com IA. Ao entrar na aba 3D com algo selecionado na planta, o painel continua o da vista:
ele só troca quando você clica num elemento no 3D.

**O painel da direita:**

- **Estilo** — *Realista* (texturas e sombra), *Cores* (liso) ou *Maquete branca* (tudo branco, com as
  arestas, como uma maquete de papel).
- **Sombras do sol**, **Linhas das arestas**, **Terreno** (a grama) e **Mostrar até** um pavimento (os de
  cima somem — dá para ver o térreo por dentro). As **arestas** saem pretas e firmes, como no Archicad (desde 17/11/2026).
- **Nível do terreno (m)** — a altura da grama em relação ao piso do térreo (0,00). **Vazio = automático**:
  logo abaixo do piso e da laje de piso mais baixa do térreo — a calçada rebaixada aparece. Digite um valor
  (−0,30 desce a grama; +0,20 sobe, como um aterro) ou use **▼ 10 cm** / **▲ 10 cm**. Apagando o campo,
  volta ao automático.
- **Sol** — a **direção** (norte, nordeste, leste...) e a **altura** sobre o horizonte, arrastando.
- **Câmera** — a **lente** (24 mm é a grande-angular de arquitetura; 35 a 50 mm, a vista natural), a
  **altura do olho** e **Verticais retas**: a perspectiva de 2 pontos da fotografia de arquitetura, com
  as arestas das paredes em pé. **Olhar do pedestre** põe o olho a 1,60 m do piso, olhando na horizontal.

**Exportar o modelo 3D:** em **Arquivo ▸ Exportar ▸ O modelo 3D em OBJ / STL / GLB**: **OBJ** (com o MTL das cores, num .zip; em
metros, Y para cima — Blender, SketchUp, renderizadores), **STL** (binário, em milímetros — impressão 3D) e **GLB**
(glTF, em metros, com as cores e as texturas — Sketchfab, visualizadores na web). Vai a casa com o mobiliário, como
está na vista (o *Mostrar até* vale; o terreno não vai). (Os botões que ficavam no painel do 3D saíram em 11/11: o menu faz o mesmo.)

**O Esc no 3D** tira a seleção e termina o que estiver em curso (medir, mover, pintar, a Mão), mas **não volta para a planta**:
para isso, a aba **Planta baixa**.

**Caminhar — entrar na casa para pôr as câmeras:**

1. No painel do 3D, clique **Caminhar (entrar na casa)**.
2. Dê **duplo clique no piso** do ambiente (ou no tampo de um móvel): o observador vai até ali, a **1,60 m**
   do piso daquele pavimento, olhando na mesma direção. Se o telhado tapar, escolha o pavimento em **Mostrar até**.
3. **Arraste** para **olhar em volta** (o olho fica parado). A **roda** e **W/S** (ou ↑/↓) andam; **A/D** vão
   de lado; **← →** giram; **PageUp/PageDown** sobem e descem. Com **Shift**, passos maiores.
4. Achou o ângulo: **Salvar esta perspectiva**. **Esc** (ou o botão de novo) sai do Caminhar.

**Perspectivas.** **Salvar esta perspectiva** guarda a câmera de agora no projeto, com nome. Na lista:
**Ir** volta a ela, **Gravar** troca pela câmera de agora, **✕** apaga; o nome se digita ali. Também dá
para posicionar a câmera **na planta**, como no Archicad: ferramenta **Perspectiva** (⇧K, em
*Documentação*), um clique onde está o observador e outro para onde ele olha — a câmera nasce a 1,60 m
do piso, com as verticais retas, e a vista 3D abre nela. As câmeras aparecem na planta em roxo (só na
tela, não saem na prancha).

**A perspectiva no Mapa de Vistas** (como as plantas e os cortes, com as Definições de Vista):
1. Na lista das perspectivas, clique no **olho azul** da linha dela. (Para as novas: marque **também no
   Mapa de Vistas** embaixo do **＋ Salvar esta perspectiva**; a caixa fica lembrada neste computador. No
   Navegador, o botão direito na perspectiva ▸ **Salvar Vista Atual…** faz o mesmo.)
2. Abre a janela **Salvar Vista**: o **Nome** vem Por Mapa de Projeto (o da perspectiva), a **Combinação de
   Layers**, a **Sobreposição Gráfica** e, em **Apenas 3D**, o **Estilo 3D** (Realista, Padrão, Maquete branca,
   Arame; como no Archicad, o estilo é salvo com a vista).
3. **Criar**: a vista entra no **Mapa de Vistas**, com o ícone azul da câmera. O **duplo clique** nela abre o
   3D com a câmera, as layers, a sobreposição, os Cortes 3D e o estilo dela.

A vista fica **ligada** à perspectiva: renomeada a perspectiva, o nome da vista acompanha; o **Gravar** da
perspectiva leva a câmera nova também à vista. Apagada a perspectiva, a vista continua, com a câmera e o
último nome.

**A vista 3D na prancha** (a vista salva no Mapa de Vistas):
1. Abra a prancha (Livro de Leiautes) e, no **Mapa de Vistas**, **arraste** a vista 3D para a folha — ou selecione-a
   e clique em **Pôr na prancha**, ou escolha *Vista 3D — nome* no seletor **Vista** do painel e **Inserir na folha**.
2. Ela entra com **180 × 101,3 mm** (16:9), com a imagem da câmera dela, nas **layers**, nos **Cortes 3D** e no
   **Estilo 3D** dela, e o título com o nome (sem escala: a perspectiva não tem escala).
3. Selecionada, os **quadradinhos azuis** da moldura mudam o tamanho (a imagem é refeita na proporção nova); ou
   digite a **Largura** e a **Altura da moldura** no painel. A combinação de layers se troca na lista da folha.
4. Mudou o projeto, a câmera (o **Gravar** da perspectiva) ou o estilo: a imagem se refaz sozinha, **em segundo plano**
   (a prancha abre na hora com a imagem de antes; na 1ª vez, com *Calculando…*, e a nova entra sozinha). Na tela ela sai a
   150 dpi; no **PDF** e no **SVG** (como imagem), a 300 dpi; no **DXF/DWG** sai só a moldura.

**A imagem.** Escolha a **resolução** (Full HD, 2K, 4K, A4 a 300 dpi, ou o tamanho da tela) e **Salvar
imagem (PNG)**: sai o enquadramento da tela, em alta resolução, pronto para levar a uma ferramenta de
renderização fotorrealista.

### Render com IA: a sua conta no fal.ai

O **Renderizar com IA** e a **Planta humanizada com IA** usam o **fal.ai**, um serviço **pago, de outra empresa**. Cada usuário tem a
**própria** conta, a própria chave e os próprios créditos. Vale igual no programa instalado (Windows, Mac e Linux) e no navegador.

> **De quem é a responsabilidade:** a conta, a chave, os créditos e os gastos no fal.ai são **seus**. O ARKITETUS não vende, não cobra, não
> administra e não devolve créditos; dúvidas de cobrança se resolvem com o fal.ai. Todo o resto do ARKITETUS funciona sem essa conta.

**1. Criar a conta**

1. Abra https://fal.ai/login. O site é em inglês; o navegador pode traduzir a página.
2. Entre com a sua conta do **Google** ou do **GitHub**. Quem não tem GitHub usa o Google.
3. Use sempre a mesma forma de entrar. Pronto: abre o painel (**Dashboard**).

**2. Comprar créditos**

1. Abra https://fal.ai/dashboard/billing.
2. Adicione créditos (**Add credits** ou **Top up**). O pagamento é em **dólar**: a página mostra os valores e as formas de pagamento aceitas.
3. Comece com pouco. Com US$ 10 saem cerca de 66 imagens em 2K. Os créditos comprados **valem 365 dias**.
4. Se a página oferecer recarga automática, deixe-a **desligada**: assim você nunca gasta mais do que comprou.

**3. Criar a chave**

1. Abra https://fal.ai/dashboard/keys e clique em **Create Key** (ou **Add key**).
2. Dê um nome, por exemplo **ARKITETUS**, e escolha a permissão **API** (é a que basta).
3. **Copie a chave na hora**: ela aparece **uma vez só**. Se perder, crie outra e apague a antiga.

**4. Pôr a chave no ARKITETUS**

1. No 3D, clique em **Renderizar com IA…** (ou **Visualização ▸ Planta humanizada com IA…**).
2. Clique na engrenagem, **Configurar serviço…**.
3. Cole em **Sua chave do serviço** e clique em **Guardar**. Aparece **fal.ai** com o ponto verde.
4. No navegador, deixe marcado **Lembrar a chave neste navegador** só no seu computador. Desmarcado, ela some ao fechar a aba.

**5. Gerar e acompanhar os gastos**

1. Antes de gerar, a janela mostra o custo previsto, embaixo do botão **Gerar**.
2. O gasto real e o saldo ficam no painel do fal.ai (**Usage & Billing**).

| O que | Preço aproximado no fal.ai (dezembro de 2026) |
|---|---|
| 1 imagem em 1K ou 2K (Nano Banana Pro) | US$ 0,15 |
| 1 imagem em 4K (Nano Banana Pro) | US$ 0,30 |
| 1 vídeo de 5 segundos (Kling) | US$ 0,56 |

Os preços são do fal.ai e podem mudar: confira no site deles.

**Cuide da chave:** quem tem a sua chave gasta os seus créditos. Não a mande por e-mail ou mensagem, nem a deixe num computador que não é seu.
Se desconfiar, apague-a em https://fal.ai/dashboard/keys e crie outra. Para tirá-la do programa: **Configurar serviço… ▸
Apagar a chave**.

**Se aparecer um erro:**

| Mensagem | O que fazer |
|---|---|
| **O fal.ai recusou a chave** | a chave foi copiada pela metade, apagada ou venceu: cole de novo ou crie outra |
| **Sem crédito na sua conta do fal.ai** | compre créditos em fal.ai/dashboard/billing |
| **O fal.ai não deixou esta chave usar o modelo** | crie uma chave com a permissão **API**, sem limitar os modelos |
| **Sem conexão com o fal.ai** | confira a internet e se a rede da empresa não bloqueia o fal.ai |

### Renderizar com IA

Uma imagem realista da vista 3D, feita por IA, presa à geometria do projeto: a câmera e tudo o que está modelado ficam como estão; a IA
muda só os materiais, a luz e o entorno vazio. (O antigo botão Salvar pacote para IA saiu em 11/11: o Renderizar com IA faz o caminho inteiro.)

1. No **3D**, ajuste a câmera: a imagem sai desse enquadramento. Ela sai numa das proporções da IA (16:9, 3:2, 4:3, 5:4, 1:1, 21:9 e as
   de pé), a mais perto da janela do 3D, e a vista vai para a IA já nessa proporção: com outra, a IA mudava o enquadramento para caber. Se a
   janela do 3D for mais larga que a proporção, a lente abre um pouco, e tudo o que a tela mostra de um lado ao outro continua na imagem
   (sobra um pouco de céu e de chão, que a IA completa).
2. Clique em **Renderizar com IA…** (no painel da vista 3D ou em **Visualização ▸ Renderizar com IA…**).
3. Escolha o **Estilo** (a hora do dia): Dia ensolarado, Fim de tarde, **Entardecer** (a "hora azul", logo depois do pôr do sol: o das fotos
   de arquitetura com as luzes acesas), Noite, Nublado ou Interior.
   - **Luzes acesas**: clique nos lugares que devem ter luz: **Garagem**, **Lajes e beirais**, **Entrada** (porta e portão de pedestre),
     **Arandelas na fachada**, **Jardim** e **Interior aceso** (as janelas). A IA põe a luminária em cada lugar escolhido. Com o Dia
     ensolarado as luminárias quase não aparecem (o aviso diz isso): para vê-las, use Fim de tarde, Entardecer ou Noite.
4. Confira a **Descrição do projeto** (o programa escreve sozinho: pavimentos, cobertura, materiais da fachada, portão, janelas,
   gramado). Pode editar; **Voltar à descrição automática** desfaz.
5. Em **O que mais você quer na imagem**, escreva o que quiser, em português mesmo (ex.: ipê amarelo à esquerda, carro na garagem). O
   programa monta sozinho o pedido em inglês para a IA (a arquitetura como projetada, os materiais como os de verdade, a hora do dia, as
   luzes, a fotografia) e manda o seu texto junto, entre aspas.
6. **Acrescentar o entorno**: vegetação, céu, calçada e rua.
7. Não há mais Fidelidade (saiu em 12/11): a **câmera**, o enquadramento e **tudo o que está modelado** (paredes, muros, lajes, coberturas,
   pilares, vigas, portões, portas, janelas e vãos, degraus, calçada, guia, rua e gramado) ficam sempre como estão. A IA muda só os
   **materiais** (como os de verdade, nas mesmas cores e desenhos: a pedra vira pedra, o vidro reflete), a **luz** da hora escolhida e o
   **entorno vazio** (o céu e o chão além do que foi modelado viram a vizinhança: casas, muros, árvores e jardins, nunca na frente da obra).
   A qualidade de foto é a mesma em todos os estilos.
8. **Modelo**: **Nano Banana Pro** (o recomendado, o padrão) ou **Nano Banana 2.1** (mais novo e mais barato). No teste real de 13/11, com
   as mesmas fachadas, o 2.1 mudou a câmera (deixou a foto mais de frente) em 3 de 5 imagens; o Pro manteve. A nota embaixo dos botões diz
   isso; use o 2.1 para rascunhos e confira no **Comparar**. A escolha vale também para o **Retocar** e fica guardada no navegador.
9. **Variações**: 1 a 4 imagens de uma vez (cada uma é cobrada; a janela começa com 1). **Qualidade**: **1K** (rascunho), **2K** (o padrão)
   ou **4K**. Embaixo do **Gerar** aparece o custo do modelo escolhido: no Pro, cerca de US$ 0,15 por imagem em 1K e 2K, e US$ 0,30 em 4K;
   no 2.1, cerca de US$ 0,05, 0,07 e 0,14.
10. Na primeira vez, marque o **aviso de privacidade**: a imagem da vista sai do computador e vai para o serviço de IA.
11. **Gerar**. As imagens entram na **galeria**, agrupadas pela perspectiva salva de onde a câmera estava (ou "Vista livre"). Clique numa
    miniatura para vê-la grande; **Comparar** mostra a vista do 3D e a imagem lado a lado, com uma divisa que se arrasta (clique ou arraste
    no palco); **Baixar (PNG)** ou **Apagar**. A galeria fica guardada neste navegador, por projeto.
12. **O aviso de enquadramento.** Cada imagem nova é conferida contra a vista: o programa compara as arestas das duas (o material pode mudar;
    a linha da parede, da laje e do vão, não). Se elas não batem, aparece no alto do palco: **Esta imagem pode ter mudado a câmera ou a
    volumetria do projeto**. Confira no **Comparar** e, se mudou, clique em **Gerar** de novo: a IA nem sempre obedece, e cada tentativa é
    cobrada.

**Referência de qualidade** (para toda imagem sair com a qualidade da foto de que você mais gostou):
1. Na galeria, clique na imagem de que você mais gostou (a vegetação, o asfalto, a calçada, as casas vizinhas e o céu como numa foto de
   verdade) e, no alto do palco, clique em **Usar como referência**. Ou, no cartão **Referência de qualidade**, clique em **Escolher uma
   imagem do computador…** e escolha a foto.
2. A foto aparece no cartão. A partir daí, **toda imagem nova** (qualquer estilo, qualquer projeto) vai para a IA junto com ela, como
   modelo da **qualidade de foto**: a IA copia o realismo da vegetação, da rua, da calçada, da vizinhança e do céu, mas **não** a obra, o
   enquadramento nem a hora dela (a obra e a câmera vêm do seu projeto; a hora, do Estilo escolhido). Não muda o preço.
3. Ela fica guardada neste navegador, para todos os projetos. **Tirar a referência** (no cartão) ou clicar de novo em **Usar como
   referência** desliga.

**Se aparecer um erro:** **O ARKITETUS parou de responder ao Render** quer dizer que o programa travou: feche e abra o ARKITETUS de novo
(o projeto e a galeria continuam guardados). **A ligação caiu no meio do pedido**: tente de novo. O programa
anota cada erro, com a hora, no arquivo `servidor.log` da pasta `.arkitetus` do seu usuário (no Windows, `C:\Users\<você>\.arkitetus`).

**Vídeo** (um vídeo curto, de 5 a 15 segundos, a partir de uma imagem da galeria):
1. Com a imagem no palco, clique em **Vídeo**. Abre o painel embaixo da barra.
2. **Modelo**: **Kling O3 Pro** (o recomendado: o mais fiel ao projeto, em 1080p, com o movimento suave) ou **Seedance 2.0**
   (cinematográfico, com o movimento amplo, em 720p ou 1080p; no teste de 13/11 ele inventou uma passagem na lateral da garagem e mudou uma
   janela: confira antes de mostrar).
3. **Duração**: 5, 8, 10 ou 15 segundos.
4. **Movimento da câmera**: Órbita para a direita ou para a esquerda, Aproximar, Afastar, Subir (grua), Passeio lateral ou Câmera parada (só
   a luz e as folhas se mexem).
5. **Imagem final (opcional)**: outra imagem da galeria. A câmera vai da imagem do palco até ela, e a IA tem pouco espaço para inventar:
   é o jeito mais fiel de fazer a câmera andar. Gere antes a imagem da outra posição, com o mesmo estilo e a mesma referência de qualidade.
   Com a Imagem final, o Movimento fica desligado.
6. Em **O que mais você quer no vídeo**, escreva o que quiser (ex.: as luzes acendendo).
7. Ao lado de **Gerar o vídeo** aparece o **custo previsto**: o preço por segundo × a duração. Kling O3 Pro: US$ 0,112 por segundo
   (5 s, cerca de US$ 0,56). Seedance 2.0: US$ 0,30 por segundo em 720p e US$ 0,68 em 1080p (5 s em 720p, cerca de US$ 1,52).
8. **Gerar o vídeo**: leva de 1 a 5 minutos. O vídeo entra na galeria (a miniatura com o ▶), no grupo da imagem, e toca no palco.
   **Baixar (MP4)** grava o arquivo; **Apagar** tira da galeria.

**Ampliar (UpScale)** (só aumentar o tamanho da imagem, sem mudar nada nela):
1. Com a imagem no palco, clique em **Ampliar (UpScale)**.
2. Escolha **Ampliar 2×** (o dobro da largura e da altura) ou **Ampliar para 4K** (2160 px no lado menor). Cada botão mostra o tamanho
   novo em pixels e o custo (menos de 2 centavos de dólar).
3. A imagem ampliada entra na galeria como **versão nova** ("Ampliada 2×" no título), e a de antes continua lá; o **Comparar** mostra as
   duas. **Baixar (JPG)** grava a ampliada (em JPG, porque em PNG ela passaria de 20 MB). A imagem que já tem 4K não amplia para 4K.

**Retocar** (corrigir partes da imagem gerada, do 3D ou do computador): você risca cada elemento com uma cor e diz o que fazer com ele; a IA
acha o elemento inteiro sob o risco e muda só ele.
1. Com a imagem no palco, clique em **Retocar**.
2. Escolha uma **cor** na barra (verde, azul, vermelho, amarelo, laranja, roxo) e faça um **risco com o Pincel** em cima do elemento: não
   precisa contornar, basta passar por cima do portão, da janela, da laje.
3. No campo da cor (ele aparece com o nome dela), escreva o que fazer: "pinte o portão de preto".
4. Para outro elemento, escolha **outra cor**, risque e escreva ("feche a abertura com parede"). Cada cor é um elemento e um pedido.
   - **Borracha** apaga o risco (de qualquer cor); **Tamanho** muda a espessura; **Limpar a marca** apaga todas as cores.
   - **Polígono** (clique nos cantos e feche no primeiro ponto ou com dois cliques; **Backspace** tira o último ponto, **Esc** desiste) e
     **Retângulo** marcam a **área exata**: a IA não procura o elemento, usa a área como está.
5. (Opcional) **Ver o que a IA entendeu**: a IA (SAM 2) mostra, em cor mais clara, o elemento que reconheceu em cada risco. Se pegou demais
   ou de menos, risque de novo (ou use o Polígono).
6. (Opcional) O campo de baixo vale **para a imagem toda** ("dia nublado"). **Sem marca nenhuma**, só ele vale, para a imagem inteira.
7. **Aplicar o retoque**. O programa manda a imagem com as áreas coloridas e uma linha por cor numa chamada só ao modelo de edição
   (Nano Banana Pro, em 2K) e aproveita o resultado **só dentro de cada elemento**: o resto da imagem fica igual. Se uma cor não mudou, o FLUX Fill
   refaz exatamente aquela área.
8. O resultado entra na galeria como uma **versão nova**, no mesmo grupo, e o **Comparar** abre com o antes e o depois. Dá para retocar de
   novo a versão nova, quantas vezes quiser. Cada passo é cobrado no fal.ai: o reconhecimento de cada cor custa pouco; a edição, como uma imagem.

**Trocar o acabamento por um material de referência** (desde 04/12/2026: pôr o tijolo da foto no lugar do jardim vertical, a pedra no muro, a
madeira no portão):
1. Com a imagem no palco, clique em **Retocar**, escolha uma **cor** e marque a superfície (o risco com o Pincel, ou a área exata com o
   **Polígono**: numa parede em perspectiva, quatro cliques nos cantos).
2. Na linha da cor, clique em **Material…** e escolha a **foto do material** (PNG, JPG ou WEBP: a foto de uma parede de tijolo, de uma pedra, de
   um deck). Ou arraste a imagem para a linha. A miniatura e o nome aparecem na linha; o **✕** tira o material.
3. O texto da cor fica **opcional**: escreva só um detalhe, se quiser ("assentado na horizontal", "juntas finas").
4. **Aplicar o retoque**. A foto do material vai junto com a imagem marcada ao modelo de edição (Nano Banana Pro), que aplica **só o material**
   (as peças, a cor, a textura e as juntas) na superfície marcada, seguindo a perspectiva e a luz da cena; os objetos da foto do material
   (móveis, a TV, as luminárias) não vêm junto. Fora da área marcada, nada muda.
   - Dá para usar um material diferente em cada cor (até seis), e misturar com as cores que só têm texto, no mesmo retoque.
   - Na galeria, a versão nova diz o material usado ("Verde: material tijolo").
   - A foto do material é reduzida a 1024 px antes de sair do computador; ela não fica guardada na galeria nem no projeto.

**Uma imagem do computador** (o print de outro programa, uma foto da maquete): em **Origem**, escolha **Imagem do computador**, clique na
área tracejada e escolha a imagem (PNG, JPG ou WEBP), ou arraste o arquivo para ela ou para o palco. Em **O que é a imagem**, descreva
(opcional: sobrado moderno, portão de garagem...). O resto é igual: estilo, entorno, variações e **Gerar**. Na galeria, ela
fica no grupo **Imagem: nome do arquivo**, e o **Comparar** mostra a imagem original como o antes. A imagem é **aparada no miolo** para a
proporção da IA mais perto (a de 1555 × 825 vira 1467 × 825, em 16:9), e o cartão avisa: com outra proporção, a IA mudava o enquadramento.

**Planta humanizada** (a planta baixa vira a planta de apresentação colorida, vista de cima: pisos de verdade, mobiliário com textura,
jardim, piscina e a sombra das paredes):
1. Abra **Visualização ▸ Planta humanizada com IA…** (ou, na janela do Render, em **O que gerar**, clique em **Planta humanizada**). A
   janela abre sem sair da planta.
2. Em **Origem**, escolha:
   - **Planta do projeto**: a planta do pavimento que está na tela, com o mobiliário, as zonas, os textos e as cotas. Para outro pavimento,
     troque o pavimento na barra de cima. Os nomes das zonas aparecem em **Ambientes** e vão para a IA, para ela escolher o piso de cada
     um (madeira no quarto, porcelanato na sala, cerâmica no banheiro).
   - **Imagem do computador**: clique na área tracejada e escolha a imagem da planta (PNG, JPG ou WEBP), ou arraste o arquivo para ela ou
     para o palco. Se a imagem for pequena (menos de 1.400 px), o cartão avisa: a IA não lê bem os textos e as cotas; use a planta
     exportada em alta resolução.
3. Escolha o **Estilo**: **Realista** (texturas de verdade e sombras suaves, como num folheto de imobiliária), **Aquarela** (pintado à mão,
   como um croqui de apresentação) ou **Cores suaves** (cores claras e lisas, sombra quase nenhuma).
4. Em **O que mais você quer na planta**, escreva o que quiser, em português (ex.: pessoas na sala, carro branco na garagem).
5. **Pintar o jardim, a piscina e a calçada**: as áreas abertas do lote ganham grama, plantas e árvores vistas de cima, água na piscina e
   piso na calçada.
6. **Manter o traço exato** (ligado): as linhas da planta original (paredes, portas com o arco, janelas, textos e cotas) vão **por cima** da
   pintura da IA. Assim a IA não consegue mudar uma parede, um texto ou uma cota. Da planta do projeto, o traço vai sem o mobiliário, sem
   as cores das zonas e sem as tramas (isso a IA pinta); da imagem do computador, vai só o que é quase preto (a trama clara e as cores da
   imagem não sujam a pintura). Desligado, fica só a imagem da IA.
7. **Modelo**, **Variações** e **Qualidade** como na foto (Nano Banana Pro, cerca de US$ 0,15 por imagem em 2K e US$ 0,30 em 4K).
8. **Gerar**. A planta vai **inteira**: em vez de aparar as bordas, o programa aumenta a folha em branco até a proporção da IA mais perto
   (a planta de 509 × 878 vai numa folha 9:16). A imagem entra na galeria no grupo **Planta humanizada: nome do pavimento** (ou do
   arquivo), e o **Comparar** mostra a planta original como o antes. **Retocar**, **Ampliar** e **Baixar** funcionam como na foto.

**Tela cheia (desde 20/11/2026):** o botão **⛶** na barra da janela (ou o duplo clique na barra) faz a janela do Render ocupar o navegador
inteiro; de novo, ela volta. Fora da tela cheia, o **canto de baixo à direita** redimensiona a janela, e a imagem acompanha.

**Configurar serviço…** guarda a **sua chave** do fal.ai (o passo a passo está em *Render com IA: a sua conta no fal.ai*). No programa instalado, ela
fica só no computador; no navegador, só naquele navegador. Não vai para o projeto, e **nunca deve ser colada em conversas ou e-mails**.

**Fornecedores:** **De teste** (só no programa instalado) não usa a internet nem gasta crédito (devolve a própria imagem da vista), para conhecer a janela; **fal.ai**
gera de verdade e cobra na sua conta do fal.ai; confira o gasto em fal.ai ▸ Usage. O render usa o **Nano Banana Pro** (o modelo de imagem
do Google, Gemini 3 Pro Image): transforma a vista do 3D em foto mantendo a arquitetura, e foi o que saiu melhor no teste com um projeto
real (11/11/2026), comparado com o FLUX Kontext Pro (o de antes), o FLUX.2 Pro e o Seedream 4.5. Ele põe nas imagens uma marca d'água
invisível (SynthID), que não aparece na imagem. O **Ampliar** usa o **SeedVR2**, que só aumenta a imagem. A vista vai para a IA sem as
linhas pretas das arestas (a IA copiava o risco como se fosse parte da obra).

**A conta, os créditos e a chave:** veja *Render com IA: a sua conta no fal.ai*. São de responsabilidade de cada usuário.

**A borda da laje no 3D.** A face da espessura da laje segue, sozinha, o acabamento da parede externa logo
abaixo — a pintura ou a textura da fachada continua nela, sem aquela faixa de concreto em volta da casa.
Para outra coisa numa aresta, veja *A borda (a face da espessura)*, em **Lajes**.

**A cor dos acabamentos no 3D.** Na janela **Acabamentos…**, o campo **Cor na vista 3D** dá a cor da tinta,
da cerâmica ou da pedra; a textura vem do **tipo** do acabamento (pintura, textura, revestimento, piso,
pedra) e o tamanho da peça, da escala da trama (3 = 30 cm).

> A vista 3D usa **WebGL2**, que o Chrome, o Edge, o Firefox e o Safari atuais têm. Num navegador sem
> ele, o programa avisa e o resto continua funcionando.

### Escada: Tipo de Giro e helicoidal

**Degraus no patamar (Tipo de Giro).** Na escada em L ou em U, o patamar da volta pode ser plano ou repartido em degraus.

1. Selecione a escada (clique nela com a Seta).
2. Clique de novo, agora **no patamar**. Abre a paletinha **Tipo de Giro**, com os desenhos:
   - em L: **Patamar plano** ou **2 degraus: na diagonal** (do canto de dentro ao canto de fora);
   - em U: **Patamar plano**, **2 degraus: no meio**, **3 degraus: o meio e o canto do 1º lance**, **3 degraus: os dois cantos**, **3 degraus: o meio e o canto do 2º lance**, **4 degraus: os dois cantos e o meio** ou **3 degraus: em esquadro**.
3. Clique no desenho que quer. A escada muda na hora, e a paletinha fica aberta para comparar.
4. Em **Os degraus a mais saem**, escolha **do 1º lance**, **do 2º lance** ou **dos dois lances**. O total de espelhos não muda: os degraus que o patamar ganha saem do lance escolhido.
5. **Esc** fecha a paletinha.

O mesmo está nas Definições da escada: **Tipo de Giro** e **Degraus a mais saem**.

**Escada de três lances.** Três lances e duas voltas: a escada que dá a volta no poço, a em Z, a em ziguezague ou a que volta e ainda vira de lado.

1. Escolha a ferramenta **Escada** (tecla **U**) e abra as **Definições…**.
2. Em **Forma**, escolha **Três lances**.
3. Em **1ª volta** e **2ª volta**, escolha o ângulo de cada uma: **90° (em L)**, em que o lance seguinte sai para o lado, ou **180° (em U)**, em que ele volta ao lado do anterior. Na de 180°, aparece o **Vão** entre os lances.
4. Em **Lado da 1ª volta** e **Lado da 2ª volta**, escolha **à esquerda** ou **à direita** (de quem anda).
5. Em **Tipo de Giro** de cada volta, deixe o patamar plano ou reparta em degraus. Uma volta pode ser plana e a outra não.
6. Em **Pisos no 1º lance** e **Pisos no 2º lance**, digite quantos degraus vão em cada um; o que sobra fica no 3º. Vazios, os lances ficam iguais. O total de espelhos sai do desnível, como nas outras.
7. **OK**, clique no meio do primeiro degrau e depois no rumo do primeiro lance.
8. Para mudar o giro de um patamar depois: selecione a escada e clique **naquele patamar**; a paletinha abre com os desenhos dele.

Tudo o que vale na escada em L e em U vale nela: as quatro estruturas, os guarda-corpos dos dois lados, os lances que curvam e desviam, o patamar no meio do lance e os pontos quentes. Puxando a entrada ou a saída de um patamar com **redistribuir**, os degraus passam só entre os dois lances vizinhos dele. Se um lance passar por cima do outro com menos de 2,10 m livres, as Definições avisam. A **Rampa** também tem a forma Três lances.

**3 degraus: em esquadro** (volta de 180°): um degrau quadrado em cada canto e, no meio, um da largura do **Vão**, com os cortes retos em vez do leque. Com o vão menor que 25 cm, ele passa para a largura do piso.

**Escada helicoidal.** Em **Forma**, escolha **Helicoidal**. Os degraus giram em volta de um centro, todos iguais, com o piso de Blondel medido na linha de piso (no meio da largura).

1. Com a ferramenta **Escada**, escolha **Helicoidal** e clique na origem e na direção do primeiro degrau, como nas outras.
2. Nas Definições, escolha a **Volta** (à esquerda, anti-horário; à direita, horário) e o **Raio interno**, o vazio do meio.
3. A dica mostra quantos graus a escada dá em volta do centro e o diâmetro externo.

O guarda-corpo, o corte, o 3D, a planta e o quantitativo acompanham o giro. Na helicoidal só há o grip da origem: curvar, desviar e esticar o lance não se aplicam.

> [!NOTA]
> Diferenças do Archicad: o Tipo de Giro tem os desenhos dos degraus no patamar, e não o "Ingrauxido" com cálculo próprio; a helicoidal não tem o poste central (o raio interno fica vazio).

**A estrutura com degraus no patamar e na helicoidal.** Na **Monolítica (laje inclinada)**, a laje passa por baixo dos degraus do patamar como passa pelos do lance: sem fresta entre um degrau e outro, e o fundo é uma superfície lisa, sombreada sem as arestas de cada degrau. Na **Com viga central (espinha de peixe)**, a viga é **uma peça só**, contínua e lisa: corre pela linha de piso, sob o meio dos degraus, pelos lances, pela volta do patamar (plano ou com degraus) e pela curva da helicoidal, encostando no fundo de cada pisada.

### Nicho: o furo com profundidade

O furo da parede, da laje e da cobertura pode atravessar (**Vazado**) ou ter uma profundidade (**Nicho**).

1. Escolha o elemento como para furar: a laje ou a cobertura, na planta; a parede, num corte ou numa elevação em que ela aparece de frente. A parede **cortada** pela linha do corte, ou vista **de perfil**, não oferece o furo nem o nicho; a laje e a cobertura também não, no corte e na elevação (elas se furam pela planta).
2. No painel, em **Furos**, marque **Nicho** e digite a **Profundidade**.
3. Na laje e na cobertura, escolha **A partir de**: **cima** (um rebaixo) ou **baixo** (uma sanca). Na parede, o nicho fica na face que a vista mostra.
4. Clique em **Furar…** e depois dentro do contorno 2D, como no furo de sempre.

Numa parede de 30 cm, o nicho de 25 cm deixa 5 cm atrás. Se a profundidade passar da espessura, o furo sai vazado, e o aviso diz isso. O nicho aparece no 3D, no corte e no acabamento da face; a face de trás continua inteira.

**Editar depois de feito.** Selecione a parede, a laje ou a cobertura: em **Furos**, a lista mostra cada furo numa linha, na ordem em que foi feito, com o número e a medida.

1. Passe o mouse sobre a linha: o furo acende em laranja no desenho (na planta, para a laje e a cobertura; na vista aberta, para a parede).
2. Em cada linha, troque **Vazado** ou **Nicho**, digite a **Profundidade** e escolha **de cima** ou **de baixo** (laje e cobertura) ou a **face esquerda** ou **direita** (parede, de quem anda do início para o fim dela).
3. O **✕** da linha tira só aquele furo. Cada furo muda sozinho; os outros continuam como estavam.

A profundidade fica entre zero e a espessura do elemento; para atravessar, use **Vazado**.

### Navegar no 3D (como no SketchUp e no IngeTrazo)

A vista 3D gira em volta do **ponto que está sob o cursor**, e esse ponto fica parado na tela. Uma bolinha marca o pivô enquanto você gira.

| Gesto | O que faz |
|---|---|
| **Botão do meio** (ou esquerdo) e arrastar | Orbita em volta do ponto sob o cursor |
| **Shift** + arrastar, ou **botão direito** | Desloca: o ponto agarrado acompanha o cursor |
| **Roda** | Aproxima ou afasta do ponto sob o cursor; chega a 3 cm da peça sem atravessar |
| **Duplo clique** | Põe o centro da órbita no ponto clicado |
| **H** / **O** | Mão: o botão esquerdo passa a deslocar; **O** volta a orbitar |
| **F** | Enquadra o modelo inteiro, com transição suave |

**Barra sobre a vista:** Iso, Topo, Frente, Direita, Fundo e Esquerda levam à vista padrão, com transição. **Perspectiva / Paralela** alterna a projeção; na paralela, a peça tem o mesmo tamanho perto ou longe. O mesmo está em **Visualização ▸ Vistas Padrão**, **Projeção Paralela** e **Estilos da Vista 3D**. No modelo, os eixos são vermelho (x), verde (y) e azul (z), fortes no lado positivo; desligue em **Eixos**, no painel. **As opções da vista vão no projeto:** o estilo (Realista, Padrão, Maquete, Arame), as sombras, as arestas, os eixos, o Terreno, o sol, o "até o pavimento", a resolução da imagem e, na planta, a escolha **Vista automática / Planta baixa / Cobertura** são gravados no arquivo ao salvar. Aberto em outro computador, o projeto aparece igual. Mudar uma delas deixa o projeto com mudança a salvar (o • no nome). Arquivo antigo, sem elas, abre com as últimas escolhas feitas neste computador.

**Estilos:** **Realista** (texturas e sombra), **Padrão** (cores e arestas), **Maquete** branca e **Arame** (no branco, com a porta e a janela como na prancha; o que está longe fica mais fraco).

**A imagem:** como no SketchUp, a face mantém a cor do material e só muda de tom conforme a direção; o fundo é claro, e o chão não aparece, a não ser o gramado, se ligar **Terreno**. A sombra cai num chão invisível.

**Cubo de vistas:** no canto, gira com a câmera. Clique numa face para ir à vista dela; arraste nele para orbitar.

#### Editar direto no 3D

Clique num elemento: aparecem os pontos quentes dele. **O quadrado azul** estica ou leva (como na planta), no alto da peça. **O triângulo laranja** sobe e desce a altura da parede e do pilar. **M** (ou o botão **Mover** da barra) liga o Mover: arraste para levar o selecionado. **Shift** trava no eixo, o arrasto anda de 1 em 1 cm, um contorno azul mostra onde a peça vai ficar, e **Esc** cancela. Ctrl+Z desfaz.

#### Atração e distância digitada, no 3D

Durante a edição no 3D o cursor é atraído pelos **pontos finais** e pelos **meios** das arestas (bolinha verde e azul-clara). Assim, a ponta da parede cai exata no canto de outra peça.

1. Selecione o elemento no 3D, com um clique.
2. Arraste um ponto quente até perto do canto de destino. Quando a bolinha aparecer, solte. Com **Ctrl** apertado, a atração não atua.
3. Para digitar a distância: **clique e solte** no ponto quente, ou aperte **M** e clique no elemento. A peça fica presa no mouse.
4. Mova o mouse para a direção certa, **digite a distância** e aperte **Enter**. **Esc** cancela.

#### Qualidade em movimento

O programa mede o tempo do quadro enquanto a câmera anda. Em placa de vídeo fraca, a imagem sai menor e sem suavização durante o movimento, para continuar fluida. Quando a câmera para, a imagem volta à qualidade máxima. Não há nada para configurar.

#### O traço do 3D

As arestas têm 1 pixel, suavizado. O que está dentro de outro sólido (o pilar dentro da parede, a laje entrando na parede) não aparece, de perto ou de longe. De longe, as linhas miúdas do caixilho somem aos poucos, para a janela não virar uma mancha preta.

No estilo **Arame**, o traço que se vê de frente sai escuro, e o que está atrás de alguma peça sai bem claro: dá para ler a forma e continuar vendo através.

O elemento de uma **layer em Arame** se pega pela **aresta**, como no Archicad. Longe das arestas, o clique atravessa e pega o que está atrás. A **porta**, a **janela** e o **portão** da parede em Arame se pegam pelo traço deles e, com a **Seleção Rápida** ligada, também pelo miolo (o vidro, a folha): clique dentro da esquadria e ela fica selecionada, com as Definições e os pontos quentes dela. A parede continua se pegando pelas arestas dela.

### Captar e Aplicar Parâmetros (o conta-gotas e a seringa)

Como no Archicad, pegue todas as propriedades de um elemento do projeto e use no próximo que for desenhar, ou passe para outro já desenhado. Vale para parede, laje, telhado, pilar, viga, escada, guarda-corpo, esquadria, trama, texto, zona, cota de nível, rótulo e grelha. A posição e o nome do elemento nunca passam.

**Para desenhar igual a um elemento existente:**

1. Aperte **Alt** e clique no elemento que serve de modelo, com ou sem comando ativo. O cursor vira um conta-gotas.
2. O programa reconhece o que ele é, parede, laje, cobertura, pilar, viga, linha, texto ou qualquer outro, e **já aciona o comando dele**.
3. Desenhe: o novo nasce com a espessura, a altura, o composto, as superfícies e a layer do captado.

Depois de captar, você ainda pode mudar qualquer valor na Infobox. No 3D, o programa volta para a planta, onde o elemento é desenhado.

**Porta, janela e portão:** captar uma esquadria escolhe o tipo dela na ferramenta Esquadria, e as próximas desse tipo saem com as medidas e os ajustes da captada. Se depois você escolher **outro tipo** na lista da ferramenta, a nova sai do tipo escolhido, com as medidas dele (desde 02/12/2026; antes, a esquadria captada era inserida no lugar de qualquer tipo escolhido).

**Para aplicar em elementos já desenhados:**

1. Capte o modelo com **Alt** + clique.
2. Aperte **Ctrl + Alt** e clique em cada elemento que vai receber, quantos quiser. O cursor vira uma seringa.

Entre elementos do mesmo tipo, passa tudo; linha, polilinha, círculo, elipse e arco contam como o mesmo tipo. Entre tipos diferentes, passam só a layer e a trama. As propriedades de uma porta passam só para outra porta, e as de uma janela, para outra janela. Cada aplicação é um passo do Ctrl+Z.

Também há os dois botões no começo da **Infobox**, e **Edição ▸ Captar Parâmetros** e **Aplicar Parâmetros**. O conta-gotas vale para o próximo clique. A seringa continua valendo até o **Esc**, ou até você clicar no botão de novo. Funciona na planta, no 3D, nas pranchas e nas vistas.

### A Ferramenta Grelha (como no Archicad)

A Grelha é a linha de eixo com um marcador, a "bola", em cada ponta. Ela serve para numerar os eixos das paredes e dos pilares.

**Criar:**

1. **Documentação ▸ Grelha** (tecla [[⇧E]]).
2. Em **Designação automática**, o de fábrica é **Pela direção**: as linhas **horizontais** recebem **números** (1, 2, 3...) e as
   **verticais**, **letras** (a primeira vertical é a **A**, depois B, C, D...), cada sequência por conta própria. A inclinada vai pela
   direção que mais pesa. Também dá para escolher uma sequência só para todas: 1, 2, 3 ou A, B, C (ou a, b, c; ou I, II, III). Se quiser,
   ponha **Prefixo** e **Sufixo**, ou digite um **Nome personalizado** só para a próxima.
3. Clique as **duas pontas** da linha. O nome sai na sequência (a prévia já mostra o nome pela direção do mouse).

A grelha nova nasce sempre na layer **Grelha** (Layers ▸ *Layer dos elementos novos*). O projeto de antes ganha essa layer ao abrir, e as
grelhas que tinham ficado na layer Geral vão para ela uma vez; as que estavam numa layer escolhida continuam onde estão.

**Editar pelos pontos quentes** (selecione a grelha com um clique):

- **Na borda do marcador**: alonga ou encurta a linha, sem sair da direção dela. **As cabeças se alinham**, como nas linhas de corte: levando
  a ponta para perto da altura (ou do prumo) da cabeça de outra grelha, aparece a linha-guia e o ponto gruda nela. Vale também ao desenhar
  a grelha nova, e mesmo antes de haver paredes no projeto.
- **No joelho**, o quadrado na linha, perto do marcador: **escalona**. O marcador sai para o lado junto com um trecho da linha, e um trecho inclinado liga os dois. É o que acomoda as bolas quando duas ficam muito perto. De volta para perto da linha, o escalonamento some.
- **No meio**: leva a linha inteira.

**Definir** (Infobox ou **Definições…**, com a grelha selecionada):

- **Nome**: o que vai escrito dentro da bola, qualquer texto.
- **Tamanho da bola** e **Tamanho do texto**, em mm de papel.
- **Marcador** em cada ponta: ligue ou desligue.
- **Linha de Grelha**: **Segmentada** (o traço de eixo), **Completa** ou **Escondida** (só os trechos junto das bolas).
- **Cor**, **Layer** e **Mostrar no piso** (todos, ou só um).
- **Visualizar em Vista 3D**: a grelha aparece no 3D, só como linha.

Nos **cortes** e nas **elevações**, a grelha aparece sozinha: a linha vertical, com a bola em cima, onde ela cruza o corte. Na elevação, as que correm na direção do olhar. Ela sai igual na tela, na prancha, no PDF, no DXF e no SVG.

### Operações de Elementos Sólidos (como no Archicad)

Um elemento (o **Alvo**) muda de forma por causa de outro (o **Operador**). Por exemplo, a parede é cortada pela escada. A ligação continua valendo: se o Operador mudar, o Alvo acompanha. O Operador não muda, e pode até ficar numa layer desligada, que continua cortando.

**Passo a passo:**

1. **Modelagem ▸ Conectar ▸ Operações de Elementos Sólidos…** A paleta fica aberta enquanto você trabalha.
2. Selecione o Alvo, a parede, e clique em **Obter Elementos do Alvo**.
3. Selecione o Operador, a escada, e clique em **Obter Elementos do Operador**.
4. Escolha a operação e clique em **Executar**.

**As operações:**

- **Subtração**: tira do Alvo o que o Operador ocupa.
- **Subtração com Extrusão para Cima**: tira também tudo o que está acima do Operador, até o topo do Alvo. É a que corta a parede por baixo da escada.
- **Subtração com Extrusão para Baixo**: tira também tudo o que está abaixo do Operador, até a base do Alvo.
- **Interseção**: fica só a parte comum.
- **Adição**: a forma do Operador passa a fazer parte do Alvo.

A forma nova aparece no 3D, nos cortes, nas elevações, no IFC e nos quantitativos. A **planta não muda**, como no Archicad.

Em **Manter Operações**, na mesma paleta, selecione um elemento para ver as ligações dele. O **✕** apaga a ligação.

Valem como Alvo e como Operador: parede, laje, telhado, pilar, viga, escada e guarda-corpo. **Cortar Elementos pela Cobertura** agora também aceita pilar e viga.

### A Ferramenta Malha (como no Archicad)

A Malha é uma superfície definida pelas **cotas dos seus pontos**, interpolada entre eles: o terreno, o gramado, a calçada, a rua, a rampa. O material de cima, o dos lados e o de baixo são escolhidos à parte.

**Criar:**

1. **Modelagem ▸ Malha** (tecla [[⇧Y]]).
2. Em **Método de geometria**, escolha:
   - **Poligonal**: clique os cantos e clique no primeiro para fechar.
   - **Retangular**: dois cantos opostos.
   - **Retangular Rotacionada**: dois cliques no primeiro lado e o terceiro dá a largura.
   - **Malha Regular Inclinada**: dois cantos opostos e, na janela, as **Divisões** e a **Elevação** de três cantos. O quarto sai do plano deles.
3. Dentro de um ambiente fechado, também vale a **barra de espaço**: a malha sai no contorno dele.

**Definir** (Infobox, painel ou **Definições…**):

- **Altura**: o quanto ela desce abaixo do Plano de Referência. Se um ponto ficar abaixo disso, a base desce junto, para o sólido nunca virar do avesso.
- **Afastamento**: a altura do Plano de Referência, medida do piso.
- **Método de construção**: **Apenas Superfície**, **Superfície com Limite** (topo e lados) ou **Borda Sólida** (fechada).
- **Aparência 3D**: **Todas as Arestas Acentuadas** (as dobras à vista), **Acentuação Definida pelo Usuário** (suave, com vinco só nos cumes que você desenhou) ou **Todas as Arestas Suaves**.
- **Superfície de cima, dos lados e de baixo**: grama, terra, asfalto, calçada, guia, rampa, os acabamentos do projeto, as texturas ou uma cor. Com a malha selecionada, é o botão **Superfície ▾** da Infobox.
- **Favoritos**: Grama - Terreno, Grama - Área Permeável, Grama - Canteiro Calçada, Calçada - Passeio Público, Calçada - Rampa Guia, Guia - Meio Fio, Rampa - Veículos e Rua - Asfalto. Um clique aplica os materiais e a altura.
- **Trama da superfície (na planta)**: marque **Mostrar a trama da superfície** nas Definições e escolha o desenho, como na laje: a grama, a calçada, o asfalto. Sai na planta, na prancha, no PDF, no DXF e no SVG, por baixo das paredes.
- **Curvas** (na planta e no 3D): **Mostrar Todas as Cumeeiras** (as linhas que unem pontos de cotas diferentes), **Mostrar Cumeeiras Definidas pelo Usuário** (só as que você desenhou; é o padrão) ou **Esconder as Cumeeiras** (só o contorno: a face fica lisa, na planta e no 3D).
- **Trama no corte**.

**Curvar um lado:**

1. Selecione a malha.
2. Clique no ponto quente do **meio do lado**.
3. Na paletinha, clique em **Curvar a aresta**, o último botão.
4. Clique por onde o arco passa.

A cota corre ao longo do arco, de um canto até o outro. Para voltar a reta, curve de novo com o ponto em cima da linha reta.
- Nas Definições, a tabela **Pontos da malha** traz a cota de cada ponto, para digitar direto. Ali também aparecem a área e o volume.

**Elevar um ponto, na planta:**

1. Selecione a malha com um clique: cada ponto mostra a cota.
2. Clique no ponto quente do canto ou do ponto. Na paletinha, clique em **Elevar**.
3. Na janela **Altura do Ponto da Malha**, digite a cota e dê **OK**. A cota pode ser medida do **Plano de Referência** ou do **Zero do Projeto**.

A cota de um ponto não muda a dos vizinhos. **Aplicar a Todos** põe todos os pontos na mesma cota, e **Apagar o ponto** tira o ponto da malha.

**Elevar um ponto, no 3D:**

1. Clique na malha para selecionar.
2. Clique no ponto quente, que fica na altura dele. Na paleta, clique em **Elevar Z**.
3. Mova o mouse para cima ou para baixo: aparecem a linha amarela, os elásticos até os vizinhos e a etiqueta **Elevação**. Clique para confirmar, ou **digite a cota** e aperte **Enter**. **Esc** cancela.

Na mesma paleta, **Mover** leva o ponto pela planta e **Cota…** abre a janela. Arrastar o ponto quente também move: o ponto é atraído pelos cantos.

**Adicionar pontos:**

- **Um ponto:** selecione a malha e clique em **Adicionar ponto**, no painel da direita. Depois clique na malha, na planta ou no 3D. O ponto nasce em cima da superfície.
- **Uma linha ou um polígono:** com a malha selecionada, ative a ferramenta **Malha** e desenhe dentro dela. Termine a linha com o botão direito ou a tecla **C**, ou feche o polígono no primeiro ponto. Na janela **Novos Pontos da Malha**, escolha:
  - **Sem Sup. de Adaptação**: os pontos ficam na cota que você digitar.
  - **Adaptar às Arestas do Usuário**: os pontos ficam em cima da superfície atual.
  - **Adaptar a todas as Arestas**: também em cima da superfície, e ela não muda nada.

Os pontos entram como um **cume**, uma linha que sempre aparece. Pontos fora do contorno não entram.

**Criar um buraco:** com a malha selecionada e a ferramenta Malha, desenhe um polígono fechado, inteiro dentro dela. Na janela, marque **Criar Buraco**.

**Furar com um contorno 2D** (desde 04/12/2026, como na laje e na cobertura): desenhe o furo com as ferramentas 2D (círculo, retângulo, elipse ou polilinha fechada), inteiro dentro da malha; selecione a malha e, no painel da direita, clique em **Furar com um contorno 2D…**; leve o cursor para dentro do desenho e clique (ou aperte Espaço). A borda do furo fica na superfície. A lista dos furos aparece no mesmo painel: o **✕** tira um furo (**Tirar o último** tira o último). O desenho 2D pode ser apagado depois: o furo fica.

Mover, Copiar, Rotacionar, Espelhar, Stretch, Layers, o conta-gotas e as Operações de Elementos Sólidos valem para a malha. Ela aparece no 3D, nos cortes, nas elevações, na prancha, no PDF, no DXF e no SVG. Na planta, sai o contorno e as curvas.

### Sobreposição de Superfícies (como no Archicad)

Dá um material a cada face do elemento, sem mudar o elemento: parede (as duas faces e as extremidades), laje e telhado (topo, base e bordas), pilar e viga (lados, topo e base). Vale para o 3D.

**Pela Infobox:** selecione o elemento e clique em **Superfície ▾**. Em cada linha, escolha um **Acabamento**, uma **Trama de imagem** ou uma cor (o quadradinho ao lado). As listas trazem os da janela **Opções ▸ Acabamentos e Tramas de imagem…** (lá se criam, mudam e apagam); os materiais prontos (grama, asfalto, concreto…) são os acabamentos **do programa**, no fim do grupo. **Como o elemento** tira a sobreposição. **Ligadas** faz todas as faces usarem o mesmo material. O mesmo está na janela **Definições**.

**Pintor de Superfície (o balde):** na vista 3D, sem nada selecionado, escolha o **Material** no painel (ou **Cor escolhida** e a cor ao lado) e clique em **Pintar uma face**. O próximo clique no 3D pinta só aquela face e sai, como no Archicad. **Esc** cancela. Vale para paredes, lajes, coberturas, pilares, vigas e também para os **Objetos** (o modelo importado e o mobiliário): no objeto, o clique pinta a face e **Shift + clique** pinta todas as faces daquele material; só aquele objeto colocado muda. **Como o elemento** tira a pintura.

**Substituir a extremidade usando as paredes adjacentes** (só na parede): a face do topo da parede ganha o material da face da vizinha que está no mesmo plano.

**A extremidade sozinha** (desde 02/12/2026, como o "Substituir usando Paredes Adjacentes" do Archicad): com a Extremidade em **Como o elemento**, a ponta da parede que encosta no plano da face de outra parede ganha o material daquela face (a Sobreposição dela ou os acabamentos, nas mesmas alturas): no canto de duas paredes de tijolo, o tijolo contorna o canto, sem a faixa cinza. Com um material próprio na Extremidade, vale o dele, a menos que **Substituir a extremidade usando as paredes adjacentes** esteja marcado.

**Nas fachadas e nos cortes** (desde 02/12/2026): as faces da parede com Sobreposição de Superfícies aparecem nas vistas com o material escolhido (a trama de imagem, a cor), por cima dos acabamentos daquela face. Como aparecem (com as imagens, só a cor ou nada) é escolhido em cada corte e elevação: veja **Elementos não Cortados**, abaixo. Na laje, no pilar, na viga e no telhado a sobreposição ainda vale só no 3D.

**Todas as listas de acabamento trazem as tramas de imagem** (desde 02/12/2026): a borda da laje, as faixas de acabamento da face, a escada, a rampa, a zona e a legenda listam os **Acabamentos**, os acabamentos **do programa** e as **Tramas de imagem** (as suas, como "Madeira - ANISIO", e as do programa). Escolher uma trama de imagem cria (ou reaproveita) o acabamento "Textura – nome" com ela, que aparece no 3D e nas vistas.

### Elementos não Cortados: vista técnica ou de apresentação (como no Archicad)

No corte e na elevação, as faces vistas (as que a linha não corta) com acabamento ou Sobreposição de Superfícies podem aparecer de três jeitos, como em **Definições de Corte ▸ Aparência do Modelo** do Archicad:

1. Selecione a linha do corte ou o marcador da elevação na planta (ou clique na aba da vista) e abra as **Definições** (Ctrl+T).
2. Na seção **Aparência do Modelo**, escolha **Elementos não Cortados**:
   - **Superfície – Trama da Textura** (o padrão): as tramas de imagem (tijolo, madeira) e as cores. É a vista de **apresentação**.
   - **Superfície – Cor**: cada acabamento na cor dele (a média da imagem), sem as imagens.
   - **Nada**: o desenho **técnico**, só as linhas.
3. **Superfície – Primeiro Plano da Trama em Vista** (marcada): os traços das tramas vetoriais (cerâmica, porcelanato) por cima, em qualquer dos três. Desmarque para tirá-los.
4. **OK**. A vista, a prancha, o PDF e o SVG mudam juntos; cada corte e cada elevação guarda a sua (um corte técnico e uma fachada de apresentação no mesmo projeto).

**Diferença do Archicad:** os modos com sombreado e a Caneta Uniforme ainda não existem.

### SKETCH — modelagem livre do mobiliário

**Em que pavimento:** com mais de um pavimento no projeto, ao clicar em **SKETCH** o programa pergunta qual é a referência. A janela lista os pavimentos, com as paredes e as peças de mobiliário de cada um. A planta desse pavimento fica no chão, e o que você desenhar fica guardado nele: aparece na planta dele, no 3D, nos cortes e na prancha. Só o mobiliário desse pavimento aparece e pode ser editado no SKETCH; para trocar, use **Pavimento de referência** no painel, sem sair. Se a cota de um pavimento mudar, o mobiliário dele vai junto.

**O SKETCH é só para modelar** (desde 18/11/2026): o modelo de um arquivo (.skp, OBJ, STL, GLB) não entra mais nele; ele vira um
**Objeto** (veja **Trazer um modelo 3D**, abaixo). O que já estava no SKETCH dos projetos antigos continua lá.

**Pegar o mobiliário fora do SKETCH** (desde 18/11/2026): cada grupo ou componente do SKETCH também se seleciona no **3D**, no **corte**
e na **fachada**: clique nele (fica azul). No painel ficam **Editar no SKETCH** (abre a aba SKETCH com ele selecionado, para mover,
girar, copiar ou trocar o material) e **Apagar** (ou a tecla **Delete**).

![A aba SKETCH: a casa translúcida como referência e a barra das ferramentas para modelar dentro dela.](manual/sketch.jpg?v=4ff86b02)

A aba **SKETCH** (ao lado da **3D**) é a prancheta da **modelagem livre**, no jeito do SketchUp: para a
bancada da pia, o armário, a ilha da cozinha. Você desenha linhas no espaço; o **laço fechado vira face**; o
**Push/Pull** puxa a face e dá o volume. O **projeto aparece como referência** — as paredes da cozinha estão
ali, e os cantos delas atraem o cursor.

**Navegar:**

| Gesto | O que faz |
|---|---|
| botão do **meio** arrastando | orbita (gira em volta) |
| **Shift** + botão do meio, ou o botão **direito** | move a vista |
| **roda** | aproxima do ponto sob o cursor |
| **F** | enquadra o sketch e o projeto |
| **Órbita** (O) e **Mão** (H) | o mesmo pelo botão esquerdo (para o trackpad) |

**Os eixos** saem do 0,0 do projeto só para os lados **positivos**: o **vermelho** (x) para o leste da planta, o
**verde** (y) para o norte e o **azul** (z) para cima.

**A inferência** — o cursor gruda e diz onde está:

| Marcador | Quer dizer |
|---|---|
| bolinha **verde** — *Ponta* | a ponta de uma aresta (do sketch ou do projeto) |
| bolinha **ciano** — *Meio* | o meio de uma aresta |
| quadrado **vermelho** — *Na aresta* | sobre uma aresta |
| losango **azul** — *Na face* / *No projeto* | sobre uma face do sketch, ou sobre a parede, a laje do projeto |
| linha **vermelha**, **verde** ou **azul** — *No eixo* | desenhando, alinhado com o eixo x, y ou z a partir do último ponto |

Para **travar o eixo**: **→** (vermelho), **←** (verde), **↑** (azul) — de novo, ou **↓**, destrava. Ou
segure **Shift** quando a linha estiver no eixo.

**Desenhar uma bancada (o passo a passo):**

1. Abra a aba **SKETCH**. Se o projeto já tem paredes, elas aparecem translúcidas.
2. **R** (Retângulo): clique um canto no chão — de preferência a **ponta** da parede (verde) — e o canto
   oposto. Ou, depois do primeiro clique, **digite** `0,60;2,40` (na unidade do projeto) e **Enter**.
3. **P** (Push/Pull): clique no retângulo, levante o mouse e clique — ou **digite** `0,90` e **Enter**. A
   caixa de 0,90 m está pronta.
4. Para o **tampo** com 2 cm de beiral: **R** de novo sobre a face de cima da caixa e **P** para cima.
5. Puxe o **topo** de uma caixa e ela **estica** (fica mais alta). Com **Ctrl** no primeiro clique do
   Push/Pull, ele cria um volume **novo** em cima e mantém a face de divisa.
6. **Até outra face, com precisão:** depois do clique na face, leve o mouse até uma face **paralela** (o tampo
   de outra peça): a medida encaixa no plano dela e aparece **Até a face**. Clique e a face para ali.
7. A face que **não pode passar** de um ponto (o fundo da caixa; o fundo de um rebaixo que está em parte num
   degrau) **para no limite** e aparece **No limite**. No limite exato, o que ficou com altura zero **se fecha**:
   o rebaixo some e a face se junta à vizinha.
8. **Duplo clique** numa face com o Push/Pull: ela anda a **mesma distância** da última vez.

> [!DICA]
> Um retângulo desenhado **sobre** uma face e puxado **para fora** vira um **ressalto**; empurrado **para
> dentro**, um **rebaixo** (o nicho, o puxador cavado). Encostado na borda, a lateral dele continua a da caixa
> e, empurrado para dentro, **entalha** a face do lado (sem deixar uma face colada nela).

**As ferramentas** ficam na barra da esquerda, com a tecla de cada uma ao lado do nome. A **setinha ‹** no alto
da barra **recolhe** ela para a esquerda: ficam só os **ícones** (passe o mouse para ver o nome e a tecla); a
**›** abre de novo, com os nomes. O programa lembra a escolha. O cabeçalho de cima mostra só o passo da
ferramenta da vez e as teclas que não estão na barra (Shift, Ctrl, Delete, G, as setas e a navegação).


| Ferramenta | Tecla | Como usa |
|---|---|---|
| **Selecionar** | Espaço | clique na face ou na aresta; **Shift** soma; **duplo clique** pega o **objeto inteiro** (tudo o que está ligado à face ou à aresta); **Delete** apaga |
| **Linha** | L | clique ponto a ponto (ou digite o comprimento e Enter); termina quando fecha uma face, ou no **Esc** |
| **Retângulo** | R | dois cantos; no chão, ou **sobre a face** em que o primeiro clique caiu (inclusive em pé) |
| **Círculo** | C | o centro e o raio (ou digite o raio) |
| **Push/Pull** | P | clique na face e na distância (ou digite); o mouse numa face paralela leva **até a face**; para no limite (o fundo); o **duplo clique** repete a última distância |
| **Borracha** | E | clique nas arestas: elas saem com as faces delas (o círculo sai inteiro); a linha entre duas faces do mesmo plano, ao sair, junta as duas; **arrastando**, as arestas por onde o mouse passa ficam vermelhas e saem juntas ao soltar |
| **Mover** | M | o ponto base e o destino; um toque no **Ctrl** copia (o **+** no cursor) — também antes do ponto base |
| **Rotacionar** | Q | o centro, a partida e a chegada (ou os graus) |
| **Balde** | B | clique na face ou no grupo, com a cor do painel; no que está **selecionado**, pinta a seleção inteira de uma vez |
| **Componente** / **Grupo** | G / Ctrl+G | o selecionado vira componente / grupo; **duplo clique** abre, **Esc** fecha |
| **Fita métrica** | T | clique numa aresta e afaste: nasce a **linha-guia** tracejada paralela a ela (ou digite a distância); de um ponto, mede e deixa um ponto-guia |
| **Chanfro** | J | clique na aresta da quina e digite a medida: a quina sai cortada a 45° |
| **Filete** | K | clique na aresta e digite o raio: a quina sai arredondada (lisa) — também a borda inteira do furo ou do cilindro, e a ponta onde duas linhas se encontram |
| **Siga-me** (sweep) | S | com o caminho (as linhas) selecionado, clique na face do perfil: ele corre ao longo do caminho |

**Ctrl+Z** e **Ctrl+Y** desfazem e refazem como no resto do programa. O sketch é gravado no projeto (no
mesmo arquivo).

**A referência do projeto** (no painel): **Planta** — o contorno das paredes do pavimento, no chão (o
padrão: dá para entrar no ambiente e desenhar; os cantos atraem o cursor) —, **3D** (o projeto translúcido) ou
**Nenhuma**.

**O círculo** é uma **curva só**: um clique da **borracha** apaga ele inteiro, e a seleção pega ele inteiro.
Puxado pelo Push/Pull, a lateral sai **lisa** (sem as linhas de pé). Os **lados** do círculo (24 a 96; 48 de
saída) ficam no painel. Digitando a distância do Push/Pull, o sinal manda: `-0,30` empurra para dentro.

**Grupos e componentes** — o armário inteiro, separado da bancada:

1. Selecione as faces e arestas (com **Ctrl+A**, tudo; ou o duplo clique numa face, que pega a face com as
   arestas, e **Shift** para somar).
2. **G** cria um **componente**; **Ctrl+G**, um **grupo**. Os dois guardam a geometria junta, e o que se
   desenha fora não gruda neles.
3. **Duplo clique** no grupo **abre** para editar (o resto fica apagado); **Esc**, ou um clique fora, fecha.
4. No **componente**, as cópias dividem a mesma definição: abrir uma e mudar muda **todas** (as portas iguais
   de um armário). **Tornar único** (no painel) separa uma cópia das outras.
5. No painel do selecionado: o **nome**, a **layer** (a layer desligada esconde ele), **Abrir para editar** e
   **Explodir** (a geometria volta a ser solta, no lugar). Em **Componentes do modelo**, **Inserir** põe mais
   uma cópia onde você clicar.

**Mover, copiar e girar:**

1. **M** (Mover): clique o ponto base e o destino — com a inferência e os eixos, ou **digite a distância** e
   Enter. **Um toque no Ctrl** liga a **cópia** (de novo, volta a mover). Sem nada selecionado, o primeiro
   clique escolhe o que está embaixo.
2. **Q** (Rotacionar): clique o centro (sobre uma face, o eixo é a normal dela; senão, o vertical), a direção
   de partida e a de chegada — o giro gruda de 15 em 15°; ou **digite os graus** e Enter (já logo depois do
   centro). O **eixo do giro** aparece no transferidor, na cor dele, e no cabeçalho; **→ ← ↑** trocam para o
   vermelho, o verde ou o azul a qualquer momento — o círculo deitado no chão, girado em volta do azul, não muda:
   para ficar de pé, use **→** ou **←**. No fim, o aviso diz em volta de qual eixo girou.

**O Balde** (B): escolha a cor no painel (ou **Outra cor**) e clique na face — ou no grupo fechado, que fica
inteiro daquela cor.

- **Pintar o objeto inteiro de uma vez:** selecione antes (o **duplo clique** pega o objeto inteiro), aperte
  **B** e clique em qualquer face **selecionada** — todas as selecionadas saem pintadas num clique só (faces e
  grupos juntos).
- **Sem seleção**, o clique numa **superfície lisa** (a lateral do cilindro, o filete) pinta a superfície
  inteira, não uma faixa.

**Arrastar para mover ou copiar** (como o Mover pelo grip da planta):

1. Com **Selecionar**, escolha o que vai (o duplo clique pega o objeto inteiro; vale grupo, componente, face e aresta).
2. **Aperte sobre o selecionado e arraste**: ele vai junto, com a inferência e os eixos. Solte no destino.
3. **Um toque no Ctrl** — antes de arrastar ou no meio do arrasto — liga a **cópia**: aparece o **+** junto do
   cursor e, ao soltar, o original fica e a cópia nasce no destino (e fica selecionada). Outro toque volta a mover.
4. No **Mover** (M) é igual: o toque no Ctrl pode vir antes do ponto base.

**O objeto inteiro com um duplo clique:** com **Selecionar**, o **duplo clique** numa face ou numa aresta pega
tudo o que está ligado a ela — a tábua inteira, sem a caixa do lado. Daí: **G** vira componente, **M** move,
**Delete** apaga. (No grupo fechado, o duplo clique continua **abrindo** o grupo.)

**A Fita métrica e as linhas-guia** (T) — para desenhar a uma distância certa de uma aresta:

1. Aperte **T** e clique sobre a **aresta** de referência (a borda do tampo, por exemplo).
2. Afaste o cursor para o lado em que a guia vai nascer e **digite a distância** (por exemplo **0,05**) e
   Enter — ou clique onde quiser. Nasce a **linha-guia**: tracejada, paralela à aresta, de ponta a ponta da tela.
3. Com **Linha**, **Retângulo** ou **Círculo**, o cursor **gruda na guia** (*Na guia*) e onde ela cruza uma
   aresta ou outra guia (*Interseção*, a bolinha verde). Duas guias cruzadas dão o centro exato do círculo.
4. Clicando num **ponto** (uma ponta) em vez da aresta, a fita só **mede** e deixa um **ponto-guia** (uma cruzinha).
5. A guia apaga com a **borracha** (um clique nela), com **Selecionar** + **Delete**, ou todas de uma vez no
   painel: **Apagar as guias**.

**Chanfro (J) e filete (K)** — a quina do tampo cortada ou arredondada:

1. Aperte **J** (chanfro) ou **K** (filete) e clique na **aresta da quina** (entre duas faces).
2. Afaste o cursor para ver a prévia, ou **digite a medida** (o recuo do chanfro, o raio do filete — por
   exemplo **0,02**) e Enter.
3. Com várias arestas **selecionadas** antes (Shift), o clique numa delas faz todas.
4. O filete sai **liso** (as linhas de dentro não aparecem); o número de faces dele segue os **lados do
   círculo** do painel (48 lados → 12 faces no quarto de volta).

**Na borda do furo** — redondo ou **retangular** — **ou do cilindro**: selecione a borda (Shift+clique nas arestas) ou
só clique numa aresta dela; os cantos do furo retangular saem em **meia-esquadria**. Na curva inteira: clique na borda e digite a medida — a volta toda sai
chanfrada (ou arredondada) num clique. **Na ponta de duas linhas** (o canto onde elas se encontram, ou o canto de
uma face plana): clique bem na ponta e digite a medida — as duas linhas recuam e nasce a reta (ou o arco).

Na quina reta, vale para a quina entre **duas faces** com **três arestas em cada ponta** (a quina da caixa). Duas quinas que
se encontram num canto: faça uma de cada vez — a segunda já parte da primeira.

**Trazer um modelo 3D (.skp, .obj, .stl, .glb, .gltf)** (desde 18/11/2026, como no Archicad: o modelo vira um **Objeto da Biblioteca
Interna**; o SKETCH fica só com o que se modela nele):

1. **Arquivo ▸ Importar…** e escolha o arquivo (do 3D Warehouse, do Sketchfab, de um fabricante, o seu): mobiliário,
   vegetação, árvores, carros, para compor a cena. O destino é **Objeto da biblioteca**. No **OBJ** e no **STL**, que não
   dizem a unidade, a janela tem **Unidade do arquivo** (o padrão é **metro** no OBJ e **mm** no STL) e **Para cima**
   (**Y** no OBJ, **Z** no STL). O **GLB/glTF** é sempre metro.
2. O modelo entra na **Biblioteca Interna** e a ferramenta **Objeto** já fica com ele: clique na planta para colocar
   (quantas vezes quiser). Ele se move, gira, espelha, tem a **Elevação da base**, aparece no 3D, nos cortes, nas
   fachadas e na prancha, e se seleciona em todos eles.
3. As **cores e as texturas** vêm junto: as texturas viram **tramas de imagem** do projeto, no tamanho do ladrilho do
   SketchUp. Para mudar, use o **balde** no 3D (o **Pintor de Superfície**, abaixo).
4. **Arquivo ▸ Abrir** um .skp que não é do ARKITETUS abre um **projeto novo** com o modelo inteiro como um Objeto, no
   lugar em que ele estava no arquivo, e a vista **3D** aberta: pronto para o **Renderizar com IA**.

O modelo é **uma peça só** (não se edita por dentro: para isso, o SketchUp). Lê arquivos do SketchUp 2013 até os atuais;
o escondido (layer desligada, peça oculta) não vem. A leitura é do **OpenSKP** (código aberto, MIT; feito por engenharia
reversa, sem a Trimble) e só é carregada na hora de importar.

**Modelos do 3D Warehouse sem pesar o projeto** (desde 18/11/2026):

- **No arquivo, compacto:** o modelo vai em pontos inteiros, sem repetição, e a direção das faces é refeita ao abrir. O sofá
  de 8.303 triângulos foi de 1,3 MB para uns 150 KB; o arquivo inteiro dele, de 5,3 MB para 185 KB. O aviso do Importar diz quanto
  o modelo vai ocupar no projeto. Dez cópias do mesmo modelo pesam como uma (as cópias só apontam para ele).
- **A planta limpa, pela vista de cima:** o modelo é "fotografado" de cima e o símbolo de planta é só a divisa: o contorno, a divisa
  entre as peças (as almofadas, o braço, o assento) e as dobras que se veem de cima (a costura entre as almofadas). As linhas de
  dentro de cada peça, o capitonê e o que fica embaixo não aparecem. Vale para qualquer modelo importado (o sofá de 3.568 linhas ficou
  com 95).
- **Só as arestas de verdade:** a borda e a quina viva (mais de 30° entre as faces). A emenda entre os triângulos de uma superfície
  curva não vira linha no 3D nem na planta.
- **Arestas no 3D, por objeto:** selecione o objeto, abra as **Definições** e desmarque **Arestas no 3D**: só ele fica sem as
  linhas no 3D (no corte e na fachada o contorno continua).
- **O modelo importado antes destas mudanças:** no **Gestor da Biblioteca**, escolha o item e clique **Refazer a planta e as
  arestas**.
- **A biblioteca deste computador:** no Importar, **Guardar também na biblioteca deste computador** vem marcado: o modelo fica no
  computador (no armazenamento grande do navegador) e aparece em todos os projetos, em **Gestor da Biblioteca ▸ Neste Computador**.
- **Prefira modelos leves** ("low poly"): para o **Renderizar com IA** eles rendem igual, porque a IA dá o acabamento.

**Modelo pesado:** o programa continua ágil com dezenas de milhares de faces — a geometria de cada peça é calculada
uma vez, o desfazer não copia o modelo e o cursor ignora as peças longe dele —, mas para o mobiliário prefira modelos
leves: o arquivo do projeto fica menor. Acima de 30 mil faces o aviso lembra disso.

**O furo que vaza:** desenhe o círculo no tampo e, com o **Push/Pull**, empurre-o a **espessura toda** (digite
**-0,1** numa tábua de 10 cm, ou leve o cursor até a aresta de baixo): o fundo some e a face de baixo fica furada —
o furo de verdade, que se vê dos dois lados.

**O Siga-me (sweep)** — o tubo, o corrimão, a moldura:

1. Desenhe o **caminho** com a **Linha** (pode ter curvas: as linhas ligadas uma na outra).
2. Desenhe o **perfil** (o círculo) no chão, selecione-o (duplo clique) e deixe-o **de pé**: **Q** (Rotacionar),
   uma **seta** escolhe o eixo do giro (**→** vermelho, **←** verde, **↑** azul), clique o centro, a partida e digite **90**.
3. Leve o perfil até a **ponta do caminho**: **M** (Mover), clique no **Centro** do círculo (ele atrai o cursor) e
   na ponta da linha.
4. Selecione o **caminho** (clique na primeira linha, **Shift**+clique nas outras), aperte **S** e clique no
   **perfil**: ele corre ao longo do caminho. Nas curvas sai a **meia-esquadria**; a lateral do círculo sai lisa —
   e, no caminho com **arco** (o canto arredondado com o Filete), a peça sai **lisa também na curva**, sem as
   argolas de cada trecho; só a quina de verdade (o L sem arco) fica marcada.
   Caminho fechado (a volta do tampo): o perfil dá a volta inteira.

**Texturas (as tramas de imagem):** no painel, em **Textura**, escolha uma das **tramas de imagem** do projeto
(madeira, mármore, porcelanato... e as suas, de *Opções ▸ Acabamentos e Tramas de imagem…*) — o balde fica com ela; clique
na face (ou no grupo). A textura sai no **tamanho real** da trama e **acompanha a aresta mais comprida** da
face; anda e gira junto com o grupo.

**Alinhar a textura (como o UV):** selecione a face pintada — o painel mostra **Textura da face**:

- **Girar 90°** (a tábua de pé vira deitada) ou o **Ângulo** digitado;
- **Escala (%)** — 200 deixa a peça com o dobro do tamanho;
- **Deslocar na largura / na altura** — para acertar a junta na borda;
- **Alinhar à aresta** — volta ao padrão.

Com várias faces selecionadas, o ajuste vale para todas.

**O mobiliário no projeto (fase 4):** o que se modela no SKETCH aparece sozinho:

- na **planta** do pavimento em que a peça está: as linhas vistas de cima (o tampo, o contorno do armário) — da peça
  **curva** (o tubo, o cilindro), só o **contorno**, sem as linhas das facetas; a
  peça que começa acima de **1,50 m** do piso (o armário aéreo) sai **tracejada**. Vai junto para a prancha, o
  PDF e o DXF (a layer *mobiliario*);
- no **3D**, com as cores e as texturas;
- nos **cortes** e nas **fachadas**: as arestas vistas (da peça curva, a silhueta), tapando o que está atrás; no corte, só o que está
  além do plano de corte.

A layer desligada do grupo esconde a peça em todos eles. O mobiliário **não entra nos quantitativos**.

**Mostrar ou esconder o mobiliário:** no painel **Projeto** (na planta, com nada selecionado) — ou no painel do
SKETCH, em *Mostrar o que foi modelado aqui* —, três caixas: **na planta**, **nos cortes e vistas** e **no 3D**.
Desligada, o mobiliário some dali (também da prancha, do PDF e do DXF); fica gravado no projeto, e o **Ctrl+Z** volta.

> [!NOTA]
> **Próximas etapas da fase 5:** as hachuras .pat; os quantitativos em XLSX e CSV; e o IFC. (Abrir e salvar em .skp: veja *Abrir e salvar em .skp*.)

## Materiais e quantitativos

Acabamentos, imagens e texturas — e as tabelas de quantidades tiradas do próprio desenho.

### Acabamentos (pintura, textura, cerâmica, pedra)

O acabamento não é do elemento inteiro: é **de cada face dele** — e na parede, de uma **faixa de altura**
da face. É assim que se diz "cerâmica até 1,50 m e pintura acima, por dentro; textura por fora".

**A biblioteca** fica no painel da direita, em **Projeto → Acabamentos…**. Ela já vem com seis: pintura
interna, pintura externa, textura externa, **cerâmica 30 x 30**, porcelanato 60 x 60 e forro de gesso.
A janela tem a **biblioteca em lista** à esquerda (a cor de cada um, o nome e, no número azul, em quantas faces
ele está aplicado — o clique abre) e, à direita, o acabamento escolhido em três partes: **O acabamento** (nome,
tipo, ID, espessura), **Na vista 3D** (a cor e a textura de imagem) e **Nas vistas e nos cortes** (a trama). A
explicação de como aplicar fica em **Como aplicar**, no pé da janela. De cada um você muda:

- o **nome** e o **tipo** (pintura, textura, revestimento cerâmico, pedra, forro, piso, esquadria);
- a **espessura** da camada (é ela que aparece desenhada no corte);
- **Mostrar a trama dele nas vistas e nos cortes** — a cerâmica vem ligada, a pintura vem desligada
  (pintura não muda o desenho, só o quantitativo);
- a **trama**: o mesmo editor de sempre — padrão, **cor das linhas**, fundo, escala, ângulo e *no papel*
  ou *no modelo*. Na cerâmica, o tamanho é **no modelo** e a **escala dá o módulo**: 3 = peça de 30 cm,
  6 = peça de 60 cm. Quer a junta a meio (assentamento em fiada)? Troque o padrão para **Junta a meio**.

**Novo** cria um acabamento a partir do que está escolhido — é como se faz a "Cerâmica 20 x 20 do
banheiro de serviço". **Apagar** tira ele da biblioteca e **das faces onde estava**, em todos os
pavimentos.

**Aplicar numa parede:** aperte **Esc**, clique na parede e vá até *Acabamentos*, no painel. Aparecem as
duas faces — **Face externa (norte)** e **Face interna (sul)**, por exemplo: o **rumo** entre parênteses
é para você conferir na tela qual é qual, sem dúvida. O programa sabe qual face dá para fora de duas
maneiras: pelo **contorno da casa**, quando a parede faz parte dele, e pela **linha de referência com
que você a desenhou** — traçou pela *face externa*? aquela linha é a de fora, mesmo numa parede solta
que não fecha contorno nenhum. Quando não há como saber (uma divisória interna desenhada pelo eixo), o
painel chama as faces de **Face 1** e **Face 2**, com o rumo do mesmo jeito. Escolha o acabamento em
*Aplicar* e clique em **Aplicar nesta face**. A faixa entra na lista com dois números:
**de** e **até**, em cm, medidos **do piso**. Deixe o *até* vazio para ir **até a laje**. O ✕ tira a
faixa. Aplicando uma faixa por cima de outra, a nova vence onde as duas se cruzam.

**Revestir um banheiro inteiro de uma vez:** crie a **zona** do cômodo (tecla **Z**, clique dentro),
aperte **Esc**, clique no carimbo dela e use *Acabamento do ambiente*: escolha a cerâmica, digite
**150** em *Até a altura* e clique em **Aplicar nas paredes do ambiente**. Todas as faces que dão para
dentro daquele cômodo — e só elas — ficam revestidas. O botão **Tirar** desfaz.

**A cor dos traços, a escala e o mostrar** ficam logo abaixo de *Aplicar*, no mesmo painel: são do
**acabamento escolhido** e valem em todas as faces do projeto que o usam (é um estilo, como o da cota).
O botão **Acabamentos…** abre a biblioteca para o resto — padrão da trama, fundo, ângulo, espessura.
Cuidado para não confundir com **TRAMA — PLANTA E CORTE**, que é a trama da *alvenaria* daquela parede.

**Laje e cobertura** têm *Piso (face de cima)* e *Forro (face de baixo)*. **Pilar e viga** têm uma
aplicação só, da peça inteira. A **esquadria** não tem acabamento: o material do batente e do caixilho se
escolhe no **Editor de Porta/Janela** (página Batente e Caixilho) e entra na tabela de esquadrias.

**Onde o acabamento aparece:**

- **No corte**, a faixa sai desenhada junto à face, com a espessura dela e a trama dela — e a
  **alvenaria recua**, como no Archicad. O topo do azulejo vira uma linha. O revestimento **para na
  porta e na janela** sozinho, e o pedaço acima da verga sai separado.
- **Na fachada e na parte vista do corte**, a face revestida sai hachurada — é aí que a cerâmica 30 x 30
  aparece como uma grade de 30 cm, e a textura externa como o granulado dela. O que está na frente
  esconde o que está atrás.
- **Na planta**, não: a 1:50 a camada de 1 cm viraria só ruído.

**Três maneiras de esconder as hachuras** — do mais fino para o mais grosso:

1. **Só nesta vista:** abra o corte ou a fachada, e no painel da direita (sem nada selecionado) desligue
   **Mostrar as tramas de acabamento**, em *Acabamentos nesta vista*. É o caso comum: o corte em que a
   hachura do azulejo atrapalha mais do que informa. O revestimento **continua aplicado** nas faces e
   **continua contando no quantitativo** — só não é desenhado ali. Vale também no viewport da prancha e
   no PDF.
2. **Só este acabamento, no projeto todo:** desligue *Mostrar a trama* dele — no painel da parede ou na
   janela Acabamentos.
3. **Todas de uma vez:** desligue **Mostrar as tramas de acabamento** no fim da janela Acabamentos.

**Os acabamentos da biblioteca** (30/09): além da pintura, da textura, da Cerâmica 30 x 30, do Porcelanato
60 x 60 e do forro, vêm a **Cerâmica 60 x 60**, o **Azulejo 30 x 30**, a **Grama** e a **Terra** (os tipos
*Grama* e *Terra / solo*, com a trama e a textura 3D de grama e de terra — para o jardim, o talude, a
calçada verde). Os projetos antigos os ganham ao abrir.

**Duplicar e mudar o tamanho da peça**: na janela Acabamentos, **Duplicar** faz uma cópia do acabamento
escolhido (*… (cópia)*). Mude o **Nome** (por exemplo *Porcelanato 45 x 45*) e, nas tramas de peças
(ladrilho, junta), o **Tamanho da peça (cm)**: 45 = 45 x 45 cm no modelo.

### Imagens, tramas de imagem e texturas 3D (como no Archicad)

**A IMAGEM no desenho** (a "Figura" do Archicad) — uma foto, uma planta escaneada, um logotipo, um croqui:
1. Escolha **Imagem** (tecla **⇧G**, na **Documentação**). A janela de arquivos do Windows abre: escolha a
   imagem em **qualquer pasta** do computador — **JPG, JPEG, PNG, WEBP, GIF, BMP ou SVG**.
2. Clique o **primeiro canto** e depois a **largura**: a altura vem na **proporção** da imagem.
3. Ela vale na **planta**, no **corte**, na **fachada** e na **prancha** (cada uma guarda as suas). Na prancha ela
   entra de cabeça para cima, como na planta.
4. Com ela **selecionada**:
   - os grips dos **cantos** mudam o **tamanho** (na proporção; o canto oposto fica parado);
   - os grips do **meio dos lados** fazem o **recorte** (o "clip"): puxe para dentro e só aquela parte aparece;
     puxe para fora e ela volta;
   - o grip do **centro** move;
   - **Mover**, **Copiar**, **Rotacionar** e **Espelhar** valem para ela como para qualquer elemento.
5. No painel (na Infobox e em **⚙ Definições…**, também com a imagem selecionada na **prancha**): **Largura** e
   **Altura** (com *Manter a proporção*), **Ângulo**, **Opacidade** (%), o **Recorte** em % de cada lado,
   **Espelhada**, **Sem recorte** e **Trocar a imagem…**.
6. **Ctrl+C** e **Ctrl+V**: selecione a imagem onde ela estiver (planta, corte, fachada ou prancha), **Ctrl+C**,
   abra a outra vista ou prancha e **Ctrl+V**: a cópia entra selecionada, pronta para o **Mover**.
7. A imagem fica **guardada dentro do projeto**: o arquivo abre em outro computador sem a pasta original.
   As muito grandes são reduzidas (lado maior 2400 px) para o arquivo não inchar.
8. Ela sai na **prancha**, no **PDF** e no **SVG**. Dica: o osnap pega os **cantos** da imagem — bom para
   alinhar uma planta escaneada com o desenho.

**OK e Cancelar** (30/11/2026): embaixo da janela. **OK** guarda o que foi feito nela (acabamentos e tramas novos, mudados ou
apagados) e fecha; **Cancelar** fecha sem guardar nada do que foi feito desde que ela abriu. O ✕ do título fecha guardando.

**Onde os acabamentos e as tramas aparecem:** nas **Definições** de parede, laje e cobertura, as listas da **Sobreposição de
Superfícies** e da seção **Acabamentos** têm só dois grupos, com os nomes desta janela: **Acabamentos** e **Tramas de imagem**. O que
você cria aqui aparece lá. Os materiais prontos de antes (grama, asfalto, concreto, telha…) estão no fim do grupo Acabamentos, como
acabamentos **do programa**: ao escolher um deles, ele entra na biblioteca do projeto e passa a ser editável aqui (o nome, a cor no 3D,
a textura de imagem), ou apagado. O que já estava com um material antigo continua igual.

**Uma janela só: Acabamentos e tramas de imagem** (26/11/2026) — a janela de **Acabamentos** tem duas abas, **Acabamentos** e
**Tramas de imagem**. No menu **Opções** é uma entrada só, **Acabamentos e Tramas de imagem…** (entre Sobreposição Gráfica… e Compostos…); o botão **Tramas de imagem…** da aba Acabamentos (e o do painel Projeto) abre direto a segunda aba. A aba
das tramas tem o mesmo desenho: a **Biblioteca** à esquerda (as **Do projeto** e as **Do programa**, cada uma com a amostra), e à direita
**A trama**, **Tamanho e rotação** e a **Pasta de texturas**.

**Renomear qualquer trama de imagem:** clique nela na lista, clique **Renomear** (ou direto no campo **Nome**), digite e **Enter**. As
do projeto trocam o nome; as do programa guardam o nome novo no projeto (o nome vazio volta o de fábrica), e a imagem, o tamanho e a
rotação delas continuam os de fábrica: para mudar isso, **Nova** faz uma cópia sua. O nome novo aparece em todas as escolhas (Textura de
imagem do acabamento, painéis das paredes, lajes e coberturas).

**As TRAMAS DE IMAGEM** — a imagem que se **repete** no preenchimento (madeira, tijolo, pedra, porcelanato...):
1. **Opções ▸ Acabamentos e Tramas de imagem…** abre a biblioteca. Já vêm 11 do programa (Madeira ripada, Tábua corrida,
   Deck, Tijolo aparente, Pedra, Seixo, Mármore, Concreto aparente, Porcelanato 60 × 60, Cerâmica 30 × 30, Grama).
2. Cada trama tem a **imagem**, o **tamanho de uma repetição** (largura e altura, como os *2,000 × 5,316 m*
   das Superfícies do Archicad) e a **rotação**. A amostra mostra como fica.
3. As do programa não mudam. Para ter a sua:
   - **Nova a partir desta** — uma cópia, para mudar o nome, o tamanho, a rotação ou a imagem;
   - **Nova com imagem do computador…** — escolha qualquer imagem de qualquer pasta (por exemplo, uma
     textura baixada da internet).
4. **Aplicar em parede, laje e cobertura (na planta e no corte):** selecione o elemento; no painel, em
   **Trama**, escolha o padrão **Imagem (trama de imagem)** e, abaixo, qual trama. Vale também para a
   ferramenta **Trama** (H).

**A IMAGEM NA FACE — o caminho mais curto** (fachada, corte e 3D de uma vez):
1. Selecione a parede (ou a laje, ou a cobertura). No painel, desça até **Acabamentos**.
2. Em **Aplicar**, a lista tem dois grupos: os **Acabamentos** (pintura, cerâmica...) e, embaixo, as
   **Texturas de imagem**. Escolha a textura.
3. Clique **Aplicar nesta face** na face que quiser (externa, interna; piso ou forro). Na primeira vez, o programa
   cria sozinho o acabamento **Textura – nome** (com a imagem no 3D e a trama na fachada e no corte); nas próximas,
   usa o mesmo.
4. Na **fachada** e no **corte**, a textura respeita os **furos** da parede — **reta ou curva** — e o que está na
   frente; na parede curva e na parede com janela ela sai inteira, sem emendas entre os trechos.

> **Trama — planta e corte** × **Acabamentos**: a primeira pinta o elemento **cortado** (o miolo da parede na
> planta e no corte); os acabamentos pintam a **face** (fachada, corte visto e 3D). Escolhendo **Imagem** na trama
> do corte, o botão **Usar esta imagem nas faces ↓** já deixa a mesma textura escolhida em Acabamentos → Aplicar.

**A TEXTURA 3D** (as "Superfícies" do Archicad) — o caminho completo, pela biblioteca de acabamentos:
1. **Projeto → Acabamentos…**: escolha (ou crie) o acabamento e, em **Textura 3D (imagem)**, a trama de imagem.
   O tamanho e a rotação são os dela.
2. Aplique o acabamento na **face da parede**, no topo ou na base da **laje** e da **cobertura** (pelo painel
   de cada uma, como os outros acabamentos).
3. Abra o **3D**: a imagem aparece nas faces, no tamanho certo.
4. **Usar também como trama em vista** põe a mesma imagem como trama do acabamento na planta e no corte.

**A PASTA DE TEXTURAS — trazer texturas da internet:**
1. Baixe a textura (JPG, PNG...) de um site de texturas e **salve na pasta `Documentos\ARKITETUS\TEXTURAS`** (o programa
   instalado cria a pasta sozinho).
2. Em **Opções ▸ Acabamentos e Tramas de imagem…**, aba **Tramas de imagem**, a seção **Pasta de texturas** mostra a galeria com tudo o que está lá.
   **Abrir a pasta** abre no Explorador do Windows; **Atualizar** relê depois de salvar mais.
3. Clique numa textura: numa trama sua, troca a imagem; numa do programa, cria uma trama nova com ela.
4. A pasta de texturas é do **programa instalado**. No navegador, **Do computador…** abre qualquer pasta do mesmo jeito.

### Quantitativos (alvenaria, reboco, acabamentos, concreto, esquadrias, áreas)

![O painel dos quantitativos: os números grandes, as barras e os itens por etapa de obra.](manual/quantitativos.jpg?v=f4a41a9b)

No painel **Projeto**, **Quantitativos…** abre a janela com as tabelas medidas do próprio desenho —
só geometria (m, m², m³), sem preço nem consumo de material:

| Tabela | O que mede |
|---|---|
| **Alvenaria** | por espessura: comprimento de eixo, área e volume — sem os vãos e sem o pilar, a viga e a laje que ocupam a parede |
| **Chapisco e reboco** | as **faces externas** e as **internas** separadas (área bruta, vãos e a **área a revestir**); os **requadros** dos vãos, os **pilares aparentes** e os **tetos** sob laje |
| **Acabamentos** | cada acabamento somado: nas paredes externas, nas internas, nas lajes, na cobertura e em pilares, vigas e esquadrias; e o que ficou **sem acabamento** |
| **Concreto** | pilares, vigas, lajes, **vergas e contravergas**: quantidade e m³ |
| **Esquadrias** | portas e janelas agrupadas por família, medida e material: quantidade e área |
| **Áreas** | cada zona (área útil), a soma das zonas, as lajes de piso e de forro, e a cobertura em planta e **inclinada** |
| **Acabamentos dos ambientes** | (com a legenda de acabamentos das zonas) cada zona: área, perímetro e o código do piso, parede, forro, rodapé e soleira |
| **Legenda de acabamentos** | cada código: o acabamento e a quantidade — piso e forro (m²), parede sem os vãos (m²), rodapé sem as portas (m), soleiras (un) |
| **Pisos, tetos e rodapés dos ambientes** | cada zona, mesmo sem acabamento aplicado: o **contrapiso** (m²), o **teto** sob laje (m²), o **rodapé** sem as portas (m) e o perímetro |
| **Peças lineares** | em metros: **vergas**, **contravergas**, **peitoris**, **soleiras** e **requadros** (por espessura de parede); da cobertura, **cumeeiras**, **espigões e rincões**, **calhas**, **rufos**, **topo da platibanda** e **beirais**; e os **guarda-corpos** (por altura) |
| **Escadas** e **Rampas** | a forma, os espelhos ou a inclinação, os pisos (m²) e o concreto (m³) |

**Como ele mede** (para você conferir):

- **O que é externo e o que é interno.** A face que dá para fora do contorno das paredes é externa; a de
  dentro, interna. Parede no meio da casa: as duas internas. Muro solto: as duas externas.
- **A face interna para no fundo da laje** — é o pé-direito. A externa vai até o topo (a borda da laje
  também se reboca). O oitão sobe inclinado até a água do telhado, como no corte.
- **Parede em T:** a face termina onde encosta na outra parede, e o pedaço comum conta uma vez só.
- **Pilar, viga e laje** saem da alvenaria (a prioridade de material), e onde os três se cruzam — no
  canto, no topo — o pedaço conta **uma vez**. A viga não conta o trecho dentro do pilar; a laje não conta
  o pilar nem a viga.
- **Acabamentos por faixa:** a cerâmica até 1,50 m conta só até 1,50 m, recortada pela janela que passa
  por ela.
- **Requadro:** as duas laterais e o topo de cada vão (a porta e a janela), na espessura da parede — em
  metros nas peças lineares e em m² no reboco. Embaixo da janela fica o **peitoril**, peça à parte.
- **Verga e contraverga:** a largura do vão mais **30 cm de cada lado**. A verga só onde o vão não chega
  ao topo da parede; a contraverga só nas janelas (com peitoril). O transpasse fica gravado no projeto
  (`quantitativos.transpasse`, em mm); o campo para mudá-lo na janela vem com a próxima rodada da interface.
  O **concreto** delas: o comprimento × a espessura da parede × **10 cm** de altura (a altura fica no
  projeto: `quantitativos.alturaVerga` e `alturaContraverga`, em mm) — na tabela de concreto e numa coluna
  das peças lineares.
- **Pilar aparente:** só as faces do pilar que ficam **fora** da parede (o pilar embutido, rente à face, já
  está na face da parede).
- **Teto:** a área da zona quando há **laje por cima** — a de forro do pavimento ou a de piso do de cima.
  Sem laje (forro sob o telhado), o teto fica por conta do acabamento de forro.
- **Cobertura:** a **cumeeira** é a aresta horizontal entre duas águas; **espigão e rincão**, as
  inclinadas, na medida real; o **rufo** corre onde a telha encosta na platibanda sem calha; o **topo da
  platibanda** e o **beiral** pelos lados do contorno.
- **Guarda-corpo:** o comprimento do caminho — na escada, o inclinado.

**A regra dos vãos** (a caixa na janela): ligada, vão de **até 2 m² não se desconta** da área a revestir;
acima disso, desconta-se só o que passa de 2 m² (o critério usual das tabelas de composição: o requadro
compensa o vão pequeno). Desligada, todo vão sai inteiro. A escolha fica gravada no projeto e vale para a
janela, para o CSV e para a tabela na prancha.

**Somar:** o projeto inteiro ou um pavimento só.

**CSV** baixa a planilha simples: abre direto no **Excel** em português (colunas por ponto e vírgula,
decimal com vírgula, acentos certos).

#### O painel dos quantitativos

**Documentação ▸ Quantitativos…** abre no **Painel**, que se refaz sozinho a cada mudança do projeto:

1. No alto, **Somar**: o projeto inteiro ou um pavimento.
2. Os **números grandes**: área dos ambientes, concreto, aço, alvenaria, reboco das paredes, telhado e esquadrias; com os preços dados,
   na frente, o **Custo dos insumos** (ver *Insumos e preços: o custo da obra*).
3. As **barras**: o concreto e o aço por elemento, o aço por bitola e o concreto por pavimento. Com o mouse em cima, o valor e a porcentagem.
4. **Itens por etapa de obra**: escolha a etapa (Fundação, Estrutura, Alvenaria, Cobertura, Esquadrias, Revestimentos, Pisos,
   Complementos) e veja os serviços, com o código, a quantidade e a unidade.
5. **Clique numa linha**: os elementos dela ficam **selecionados na planta**, enquadrados, e a janela se recolhe à barra do título.
   **Mostrar o painel** a traz de volta. Os de outro pavimento e os de layer oculta ou bloqueada são só contados no aviso.
6. A aba **Tabelas** tem as tabelas de sempre, também separadas por etapa.
7. O **—** recolhe a janela; o **⛶** (ou dois cliques na barra do título) a abre na tela inteira.

#### A planilha do Excel, a planilha orçamentária e o relatório em PDF

1. (Opcional) **Logotipo…** escolhe a imagem da sua empresa, que sai na capa da planilha e do relatório. Ela fica guardada neste
   navegador; o **✕** ao lado a tira.
2. **Planilha Excel** baixa a planilha formatada: a **Capa** (o projeto, os campos preenchidos das *Informações do Projeto*, o resumo
   geral e os links das abas), o **Resumo** por etapa, os **Gráficos** e **uma aba por tabela**, numerada pela etapa (1.1 Vigas baldrame,
   2.3 Pilares...), com o cabeçalho fixo, o filtro e o total em fórmula, que acompanha o filtro. Já sai pronta para imprimir em A4.
3. **Planilha orçamentária** baixa **outra** planilha, com as colunas das que usam o **SINAPI**: Item, Código, Banco, Descrição,
   Unidade, Quantidade, Valor unitário, Valor unitário com BDI, Total e Peso. As quantidades vêm do desenho. Preencha as
   **células amarelas** (o **BDI** em cima, o **código**, o **banco** e o **valor unitário** de cada item): o total de cada etapa, o total geral
   e o peso se calculam sozinhos. Com os preços dados em **Insumos e Preços…**, o valor unitário dos itens já vem do custo dos insumos
   (ver *Insumos e preços: o custo da obra*). O programa não traz códigos nem preços do SINAPI: eles mudam todo mês e por estado. O
   tijolo não aparece nela porque já faz parte da composição da alvenaria.
4. **Relatório PDF** baixa o mesmo painel em folhas A4: a capa com os números e as barras, o resumo por etapa e as tabelas.
5. **CSV** continua como antes.

Os três valem para o que está em **Somar**. Os totais do Excel somam as linhas já arredondadas: podem diferir da janela em uma unidade na
última casa.

#### Insumos e preços: o custo da obra

O programa calcula **quanto de cimento, cal, areia e brita** cada serviço gasta, pelos **traços**, e o **custo dos insumos** (só o
material, com as perdas; sem a mão de obra e sem o BDI) pelos preços que você dá. Os preços ficam **no projeto**.

**Os preços dos materiais:**

1. Abra **Opções ▸ Insumos e Preços…** (ou o botão **Insumos e Preços…** no alto do painel dos Quantitativos).
2. Na aba **Materiais**, digite o preço de compra de cada um, na unidade em que se compra: o **saco** de cimento e de cal, o **m³** de
   areia fina, média e grossa e de brita, a **barra de 12 m** de cada bitola de aço, o **milheiro** de cada tijolo ou bloco usado nas
   paredes e o **m³** do concreto usinado. Ao lado aparecem a quantidade do projeto (já com a perda) e o total.
3. Na aba **Itens por unidade**, o que se compra pronto: a **telha por m²** de telhado, a **calha** e o **rufo por metro** (o mercado
   cobra por metro, pelo corte da chapa: cada largura de rufo é uma linha), a cumeeira, a laje pré-moldada por m², os acabamentos
   por m², o rodapé e o revestimento de piso.
4. **OK** grava no projeto. **Cancelar** desiste. **Usar como padrão neste computador** guarda os preços e os traços no navegador:
   os projetos que ainda não têm os seus passam a usá-los.

**Os traços** (aba **Traços**): em volume de material seco, como na obra. De fábrica:

| Serviço | Traço | Por saco de cimento |
|---|---|---|
| Chapisco (5 mm) | 1 : 3 (cimento : areia grossa) | 6 latas de areia grossa |
| Argamassa de assentamento | 1 : 2 : 8 (cimento : cal : areia média) | 4 latas de cal, 16 de areia média |
| Reboco (massa única) | 1 : 2 : 8 (cimento : cal : areia fina) | 4 latas de cal, 16 de areia fina |
| Contrapiso sobre o solo | 1 : 4,5 : 4 (cimento : areia grossa : brita) | 9 latas de areia grossa, 8 de brita |
| Regularização do piso | 1 : 3,5 (cimento : areia grossa) | 7 latas de areia grossa |

O **fator** (1,25 nas argamassas, 1,30 nos concretos) é o volume de material seco que dá 1 m³ pronto. Mude qualquer número: a coluna
**Por saco de cimento** (as latas de 18 L) e o **cimento por m³** se refazem. **Traços de fábrica** volta a estes (os preços ficam).

**O concreto por fck** (aba **Concreto (fck)**): de 15 a 40 MPa. De fábrica, o de 20 MPa é 1 saco : 4 latas de areia grossa : 5 latas
de brita. De 30 MPa para cima vem marcado **Usinado** (comprado pronto, pelo preço do m³); desmarque para fazer na obra pelo traço.
A NBR 6118 aceita 20 MPa no concreto armado só em ambiente rural ou seco; na cidade, pede 25 MPa.

**O fck de cada peça:** nas **Definições** da viga, do pilar, da viga baldrame, do bloco, da broca, da laje e da verga da esquadria,
**Resistência do concreto (fck)**. De fábrica, **20 MPa**. A peça de outro fck sai com o traço dele.

**As perdas** (aba **Perdas e sacos**): cimento e cal 10%, areias 15%, brita 10%, aço 10%, tijolos 5%, usinado 5%; e o peso do saco
de cimento (50 kg) e de cal (20 kg).

**A esquadria:** nas **Definições** da porta, janela ou portão, **Valor unitário (R$)**: o preço de uma unidade, já com tudo o que ela
leva para montar (vidro, ferragens, batente). **Todas deste tipo** põe o mesmo valor nas outras do mesmo tipo e medida.
Logo abaixo, **Peitoril** (na janela) e **Soleira** (na porta e no portão), marcados de fábrica: desmarcado, a peça sai dos
quantitativos, do orçamento e da legenda de acabamentos do ambiente (a janela que já leva o peitoril pronto, a porta sem soleira).
Com várias selecionadas, vale para todas.

**O acabamento:** na janela **Acabamentos e Tramas de imagem**, **Preço por m² (R$)** (o mesmo da aba Itens por unidade).

**O que aparece:**

- **No painel**: o cartão **Custo dos insumos**, as barras do custo por etapa, o preço unitário e o total de cada item, e o aviso
  **Faltam preços**, com o botão **Informar os preços…**. O item sem algum preço fica com **—** (ou com * se só parte dele tem preço).
- **Nas Tabelas**, a etapa **09 Insumos e custos**: os **materiais da obra** (a quantidade, a perda, a quantidade com perda, as latas,
  o preço e o total), o **consumo por serviço** (o volume de cada traço e o cimento, a cal, as areias e a brita dele) e o **custo por item**.
- **Na Planilha Excel**: a aba **Insumos**, logo depois do Resumo, com a perda e o preço de cada material nas **células amarelas**; o
  Resumo ganha o preço unitário e o total, **por fórmula**: mude um preço no Excel e o Resumo e o total se refazem.
- **Na Planilha orçamentária**: a mesma aba **Insumos**, e o **valor unitário** de cada item já vem dela (só o material). Digite por cima
  o valor da composição inteira (com a mão de obra) se quiser.
- **No Relatório PDF**: o cartão do custo e o resumo com o preço unitário e o total. Sem nenhum preço dado, o relatório sai só com as
  quantidades, e o aviso diz isso.

A parede sem o **tijolo ou bloco** escolhido (Definições da parede) não tem como contar os tijolos nem a argamassa de assentamento: a
janela avisa.

**Onde falta preço, em amarelo:**

- Na janela **Insumos e Preços…**, cada aba mostra quantos preços faltam (o número laranja ao lado do nome) e as linhas que têm
  quantidade no projeto e ainda não têm preço ficam em amarelo. Digitado o preço, a linha sai do amarelo e o número cai. A esquadria sem
  valor aparece em amarelo na aba Itens por unidade, com o lembrete de que o valor fica nas Definições dela.
- Nas **Definições** de cada elemento (parede, porta, janela, laje, cobertura, pilar, viga, viga baldrame, bloco, broca, escada), a seção
  **Orçamento** lista os preços que entram no custo dele: o cimento, a cal, as areias e a brita dos traços, o aço das bitolas, o tijolo,
  a telha, a calha, o rufo, o rodapé, a soleira, o peitoril, a laje pré-moldada, os acabamentos. Faltando algum, o título da seção fica em
  amarelo com o selo **falta preço** e a seção já abre aberta. Os preços digitados ali valem para o projeto inteiro (são os mesmos da janela
  Insumos e Preços); o botão **Insumos e Preços…** abre a janela.
- No **painel**, o cartão do custo diz quantos preços faltam e as células dos itens sem preço ficam em amarelo; **Informar os preços…**
  abre a janela direto na aba onde está o primeiro que falta.

**Na prancha:** abra a prancha e, no **Mapa de vistas**, escolha **Quantitativo — Acabamentos** (ou outra)
e **Inserir na folha**. A tabela entra como uma vista: arraste para posicionar, **Del** tira. No painel,
escolha o **pavimento** que ela soma e a **altura do texto**; ela cresce junto. Ela **se refaz sozinha**
quando o projeto muda (e quando você desfaz), e sai no PDF. Todas as tabelas entram — também as peças
lineares, os pisos e tetos, os acabamentos dos ambientes, a legenda, as escadas e as rampas.

## Organizar o desenho

Layers, sobreposição gráfica e a espessura das linhas por escala.

### Layers

**Arame (como no Archicad):** marque **Arame** na layer: no 3D, o que está nela sai só com as arestas, e a porta e a janela vão com a parede. Serve, por exemplo, para ver pilares, vigas e lajes por dentro das paredes: ponha as paredes numa layer, marque Arame e clique em **Salvar como nova** para guardar como uma combinação (ex.: *03 - ESTRUTURA*). A combinação guarda o Arame; a planta, os cortes e as fachadas não mudam. No 3D, o clique atravessa o que está em arame.

Clique em **Layers**, no topo, ao lado da unidade. Abre uma janela flutuante — arraste pela barra do
título para tirá-la da frente do desenho, e feche no **✕**.

**Cada elemento está numa layer.** Os novos já nascem na layer do seu tipo, como no Archicad:

| Elemento | Layer padrão |
|---|---|
| Paredes | Parede |
| Cotas | Cotas |
| Textos | Textos |
| Tramas | Tramas |
| Linhas, polilinhas, retângulos, círculos, elipses, arcos | Documentação (Desenho 2D) |
| Linhas de corte | Cortes |
| Zonas | Zonas |
| Lajes | Lajes |
| Telhados | Telhados |
| Blocos sobre estacas e brocas | Fundação |

**Portas e janelas ficam na layer da parede** onde estão. Para trocar a layer de um elemento que já existe,
selecione-o e mude o campo **Layer** no alto do painel da direita (vale para todos os selecionados).
Para mudar onde os **próximos** elementos nascem, use *Layer dos elementos novos*, no fim da janela.

Na lista de layers:

- **Visível** desmarcado — a layer **some** da planta, dos cortes, das fachadas e do **3D** (também da referência do SKETCH), como no
  Archicad, não é selecionada e não atrai o osnap. O elemento que corta outro numa Operação de Elementos Sólidos continua cortando,
  mesmo com a layer dele oculta. O botão do topo fica **Layers •** para lembrar que há algo oculto. Se você desenhar algo
  que nasce numa layer oculta, um aviso explica por que ele não apareceu.
- **Bloq.** marcado — a layer **aparece** e atrai o osnap, mas os elementos dela **não podem ser
  selecionados** (bom para não mexer sem querer).
- O nome pode ser editado ali mesmo. **Nova layer** cria outra.
- **✕** apaga a layer: os elementos dela **não são apagados**, passam para a layer **Geral** (que não se
  apaga).

**Combinações de layers** guardam, com um nome, quais layers estão visíveis e bloqueadas. Já vêm
**Completa** (tudo visível) e **Só construção** (paredes e cortes). Escolha a combinação na lista do
topo ou na janela e as layers mudam de uma vez, na planta, nos cortes, nas fachadas e no 3D. Mexeu numa layer depois disso, a combinação vira
**Personalizada**; então:

- **Atualizar** grava o estado de agora na última combinação escolhida;
- **Salvar como nova** cria uma combinação com o nome que você digitar;
- **Apagar** remove a combinação escolhida (as layers não mudam).

Mostrar, esconder, bloquear e trocar combinação entram no **Ctrl+Z**, e tudo é salvo junto com o projeto.

### Zoom: ver o desenho inteiro ou só um pedaço

Os controles de zoom ficam na **barra de baixo** e em **Visualização ▸ Zoom**, como no Archicad. Valem na planta, no corte, na fachada e na prancha. No 3D e no SKETCH fica só o **Ajustar**.

| Botão | Comando | O que faz |
|---|---|---|
| **−** e **+** | Reduzir e Ampliar (teclas **−** e **+**) | afasta e aproxima. A tecla age em volta do cursor; o botão, em volta do meio da tela |
| **Janela** | Zoom por Janela | você arrasta um retângulo em volta do que quer ver |
| **Ajustar** | Ajustar na Janela | põe o desenho inteiro na tela, sem o que ficou perdido longe. **Dois cliques no botão do meio do mouse** fazem o mesmo |
| **‹** e **›** | Zoom Anterior e Zoom Seguinte | voltam e avançam entre os últimos 20 zooms da vista aberta |

**Para ver um desenho grande inteiro:**
1. Clique em **Ajustar**, na barra de baixo.
2. Se algo perdido longe não aparecer, continue afastando com a roda do mouse. Ela afasta até 1 pixel para cada 10 km.

**Para ampliar uma parte do desenho:**
1. Clique em **Janela**. O botão acende e o cursor muda.
2. Arraste um retângulo em volta do que quer ver e solte. **Esc** desiste.
3. Para voltar, clique em **‹** (Zoom Anterior).

**Desenho grande.** Longe demais para ler, o texto não é desenhado, e um bloco menor que um pixel vira um ponto. Isso vale só na tela: a prancha, o PDF, o DXF, o DWG e o SVG saem com tudo.

### Sobreposição Gráfica (o desenho com outras cores, tramas ou sem alguns elementos)

Como a *Sobreposição Gráfica* do Archicad. Ela muda **só o desenho** — o projeto não muda: a parede continua
com a trama dela, o desenho 2D continua lá; a sobreposição só decide **como eles saem** na tela e na prancha.

**Onde está:** na **barra de baixo**, logo depois da posição do cursor — o botão **Sobreposição** (abre a janela) e a lista com a
combinação que a tela está usando (**Sem sobreposição**, de início).

**As peças:**
- uma **regra** diz *quem* (o critério) e *o que muda* (o efeito);
- uma **combinação** é uma lista de regras com nome ("Projeto Legal", "Estrutura em destaque") — é ela que se
  escolhe na tela e em cada vista da prancha.

Todo projeto já vem com quatro combinações prontas:

| Combinação | O que faz |
|---|---|
| **Projeto Legal** | as paredes cortadas em preto sólido, na planta e no corte |
| **Estrutura em destaque** | pilares e vigas em vermelho (trama e linhas) |
| **Fundação (pilares, baldrames, blocos e brocas)** | para a planta da Fundação: os pilares cortados com a trama de linhas a 45° em vermelho, as vigas baldrame em preto, os blocos e as brocas em cinza (desde 09/12/2026; os critérios Pilares, Vigas e Blocos e brocas também servem nas suas regras) |
| **Planta de forro** | o mobiliário escondido, as sancas e molduras do forro em linha cheia azul, as vigas em linha cheia e as paredes cortadas em cinza escuro (desde 12/12/2026; os critérios novos *Sancas e molduras do forro* e *Mobiliário* e o efeito *Linha da viga na planta* também servem nas suas regras) |
| **Apresentação (sem cotas e sem 2D)** | esconde as cotas e o desenho 2D |
| **Apresentação colorida** | o **estilo Apresentação**: o piso de cada zona, a sombra das paredes e o mobiliário colorido, com as paredes em preto e sem cotas (veja abaixo) |

**Estilo Apresentação (sem IA, desde 19/11/2026):** a planta de apresentação colorida feita pelo próprio ARKITETUS, gratuita e
vetorial: sai nítida em qualquer escala e vai direto para a prancha, o PDF e o SVG. Ele já conhece cada zona e cada móvel:
- **o piso de cada zona** pelo nome dela: madeira em tábuas no quarto, na suíte, no escritório e no closet; porcelanato 60 × 60 na sala,
  no hall e na circulação; cerâmica 30 × 30 no banheiro, no lavabo e na área de serviço; cerâmica 45 × 45 na cozinha; deck na varanda e
  no espaço gourmet; concreto na garagem; pedra na calçada e no quintal; grama no jardim e na área permeável; água na piscina. A peça e a
  tábua têm o tamanho de verdade (a tábua, 12 cm). Para escolher outro piso numa zona: selecione a zona e, no painel dela, mude **Piso
  na Apresentação** (o padrão é **Automático (pelo nome)**). Desde 09/12/2026 a lista tem também **todos os acabamentos** (os do projeto e
  os do programa, que entram na biblioteca do projeto ao escolher) e **todas as tramas de imagem** (as do projeto, como as que você criou
  em *Acabamentos e Tramas de imagem*, e as do programa): o piso sai com a trama ou a imagem deles, no tamanho deles;
- **os ambientes integrados** (desde 19/11/2026): zonas que se encostam sem parede entre elas (a sala e a cozinha abertas, a circulação)
  são um ambiente só e recebem o **mesmo piso**, o da zona maior (ou o escolhido em **Piso na Apresentação** numa delas). A paginação
  segue de uma zona para a outra, sem degrau na divisa;
- **a sombra das paredes** no piso, para baixo e para a direita (a luz de cima e da esquerda), e a sombra de cada móvel;
- **o mobiliário colorido**, visto de cima: cada móvel com a cor dos materiais dele (a madeira, o tecido, a louça, o inox), com a luz pela
  inclinação de cada face, e o traço de sempre por cima. Vale para o mobiliário da biblioteca e para o objeto importado (o sofá do 3D
  Warehouse).

**Passo a passo — a planta de apresentação:**
1. Desenhe as **zonas** (ferramenta **Zona**) com os nomes dos ambientes, e ponha o mobiliário.
2. Na **barra de baixo**, na lista da Sobreposição Gráfica, escolha **Apresentação colorida**. A planta se redesenha na hora.
3. Na prancha: em *Vistas nesta folha*, escolha **Sobreposição: Apresentação colorida** na vista da planta. Assim a mesma planta sai
   colorida numa folha e em preto e branco na outra. O PDF sai igual, vetorial.
4. Para usar o estilo numa combinação sua: na janela **Sobreposição**, escolha a combinação e marque **Estilo Apresentação (piso por
   zona, sombras e mobiliário colorido)**. As regras dela continuam valendo (por exemplo, esconder as cotas).

No **DXF** vão os pisos (como HATCH, com o padrão); a sombra e as cores dos móveis ficam só na tela, na prancha, no PDF e no SVG (o CAD
continua com o símbolo de sempre). Diferença do Archicad: lá o mesmo efeito se monta com as regras de Sobreposição Gráfica por zona e as
superfícies; aqui é uma caixa só, e o piso sai do nome da zona.

**Passo a passo — usar uma combinação na tela:** na barra de baixo, escolha na lista (por exemplo
**Projeto Legal**). A planta, os cortes e as fachadas se redesenham na hora. **Sem sobreposição** volta ao
normal. **Ctrl+Z** desfaz a troca.

**Passo a passo — criar uma combinação sua** (por exemplo, "Muros em cinza"):
1. Clique em **Sobreposição** (barra de baixo): abre a janela, em **três passos numerados** — **1 Combinações**
   (a lista, à esquerda), **2 Regras da combinação** (na ordem, cada uma com a amostra da cor e da trama; o clique
   no nome abre a regra) e, embaixo, **3 Regra**: o que ela **pega** (tipo, layer, pavimento, ID) e o que ela **faz**
   (esconder, a cor das linhas, as tramas). Em cima, a faixa azul diz o que está **na tela agora**, com **Usar na
   tela** e **Tela sem sobreposição**; a explicação toda fica em **Como funciona**, no pé da janela.
2. **Nova** (à esquerda) cria a combinação; digite o **Nome** dela.
3. **Nova regra** (embaixo) cria uma regra e já a põe na combinação. No editor:
   - **Nome da regra**;
   - **Critério** — a regra pega o elemento que tem **tudo** o que estiver preenchido: **Tipo** (paredes, lajes,
     coberturas, pilares e vigas, portas e janelas, zonas, tramas, desenho 2D, textos, cotas — ou qualquer
     elemento), **Layer**, **ID do elemento contém** (o ID do painel do elemento; "Muro" pega "Muro de divisa")
     e **Pavimento**;
   - **Efeito** — cada linha tem o quadradinho que liga, a escolha do padrão no meio e a **cor** sempre na
     coluna da direita: **Esconder**; **Cor das linhas**; **Trama de corte** (padrão, cor e, embaixo, o
     **Fundo**); **Trama de superfície** (um **padrão** com cor — por exemplo *Linhas a 45°* em vermelho — ou a
     trama de um **acabamento** da biblioteca, como *Cerâmica 30 x 30* ou *Porcelanato 60 x 60*, que já vem com
     o tamanho da peça e a cor dele; a cor ao lado troca só a cor).
4. Para pôr uma regra que já existe na combinação: escolha na lista abaixo das regras e **Adicionar**.
5. A **ordem** importa: **a regra de cima manda** — se duas regras pegam o mesmo elemento e dizem coisas
   diferentes, vale a de cima. Use **↑** e **↓**. O quadradinho de cada regra **liga e desliga** a regra só nesta
   combinação; o **✕** tira a regra da combinação (ela continua existindo).
6. **Usar na tela** liga a combinação na tela; **Tela sem sobreposição** desliga.

**Na prancha, cada vista com a sua:** em *Vistas nesta folha*, cada vista tem a lista **Sobreposição: como na
tela / nenhuma / (uma combinação)**. Assim a mesma planta pode sair em duas vistas — uma colorida, outra com as
paredes em preto para a prefeitura. Vale também no PDF, no SVG e no DXF da prancha.

**O que cada efeito alcança:**

| Efeito | Onde aparece |
|---|---|
| Esconder | o elemento some da planta, do corte e da fachada (a parede escondida leva as portas e janelas dela). As cotas presas a ela continuam medindo certo |
| Trama de corte | paredes, lajes, coberturas, pilares e vigas — na planta e no corte; e as tramas 2D |
| Trama de superfície | a face **vista**: a da **laje** e a da **cobertura** na planta; a da **parede** nas fachadas e na parte vista do corte (as duas faces, por cima dos acabamentos); e as tramas 2D |

**Exemplo — um piso diferente em cada laje:** dê às lajes um **ID do elemento** ("Piso sala", "Piso quarto").
Crie duas regras de **Tipo: Lajes** — uma com *ID do elemento contém: sala* e **Trama de superfície:
Cerâmica 30 x 30**, outra com *quarto* e **Porcelanato 60 x 60** —, ponha as duas numa combinação e use na
tela (ou numa vista da prancha).
| Cor das linhas | o contorno de paredes, lajes, pilares e vigas na planta; no corte, o contorno do que foi cortado; o desenho 2D, os textos e o nome das zonas |

Detalhes:
- As combinações e regras ficam **no projeto** (salvas com ele). Apagar uma combinação não apaga as regras;
  **Apagar** no editor tira a regra de todas as combinações.
- A sobreposição não muda o **3D** nem os **quantitativos**.
- Diferente das **Layers**: a layer esconde por grupo e vale também para selecionar; a sobreposição muda a
  **aparência** pelo tipo, pela layer, pelo ID e pelo pavimento, sem mexer no que se seleciona.

### Opções de Visualização do Modelo (como no Archicad)

As **Opções de Visualização do Modelo** dizem **como alguns elementos aparecem na planta**, sem mudar o modelo: a porta e a janela **inteiras** (com ou sem o **marcador**, o selo), **só o vão** ou **escondidas**, e o **selo da zona** (o nome e a área). Ficam em **combinações** com nome, e cada **vista salva** pode ter a sua: o selo das esquadrias aparece na vista do *02 Projeto Legal* e não na do *01 Estudo Preliminar*, cada uma na sua escala.

Combinações de fábrica: **ARKITETUS Padrão** (tudo, como sempre), **01 Estudo Preliminar** (sem os selos das esquadrias), **02 Projeto Legal** (com os selos) e **03 Implantação** (só os vãos, sem o selo da zona).

**Trocar a da janela:**
- na **barra de baixo**, entre a *Sobreposição* e o *Rastreamento*: a lista ao lado do botão **Visualização**; ou
- **Documentação ▸ Visualização do Modelo ▸** o nome da combinação (a de agora tem o ✓).

**Criar ou mudar uma combinação:**
1. **Documentação ▸ Visualização do Modelo ▸ Opções de Visualização do Modelo…** (ou o botão **Visualização** da barra de baixo).
2. À esquerda, clique na combinação. **Nova** faz uma cópia dela (dê o **Nome**); **Apagar** tira a escolhida; **Exportar…** grava um `.xml` e **Importar…** traz o `.xml` para outro projeto.
3. À direita, para a **Porta** e para a **Janela**: **Mostrar a Porta/Janela inteira** (com **com Marcador** marcado, o selo aparece onde ele estiver ligado na esquadria), **Mostrar Apenas o Vão** (a abertura na parede, sem o símbolo e sem o selo) ou **Esconder nas Plantas** (a parede passa inteira; a esquadria não se pega na planta). Na **Zona**: **Mostrar Selo da Zona**. No **Detalhe**: **Mostrar o Marcador do Detalhe** (a região e o círculo com o nome; vale também nos cortes e fachadas: desmarcado numa combinação, a vista de 1:100 que a usa sai sem o marcador).
4. **OK**: a combinação escolhida passa a valer na janela. **Cancelar** desiste. Ctrl+Z volta.

**Numa vista salva:** Navegador ▸ Mapa de Vistas, a vista ▸ **Definições…** ▸ **Opções Visualiz. Modelo:** escolha a combinação. Abrir a vista aplica a dela na janela; na **prancha**, a vista posta a partir dela usa sempre a dela (a da janela pode ser outra). Na prancha, a lista **Visualização** de cada vista (no painel da folha) troca só ali.

Vale na tela, na prancha, no PDF, no SVG e no DXF da planta (o marcador do Detalhe também no corte e na fachada; na prancha, a lista **Visualização** aparece também na vista do corte e da fachada). O 3D e os quantitativos não mudam. As opções do Archicad para pilar, viga, laje, escada, guarda-corpo e o nível de detalhe das bibliotecas ainda não estão aqui.

### Espessura das linhas por escala

O desenho gerado usa **pena de prancha**: linha grossa no que foi cortado, fina no que é visto,
mais fina ainda na trama. A espessura acompanha a escala escolhida em **Projeto ▸ Cortes e
fachadas** — em 1:100 tudo afina, para o desenho não fechar:

| Escala | Corte | Visto | Trama |
| --- | --- | --- | --- |
| até 1:25 | 0,70 mm | 0,30 mm | 0,15 mm |
| 1:50 | 0,60 mm | 0,25 mm | 0,13 mm |
| 1:75 | 0,40 mm | 0,18 mm | 0,10 mm |
| 1:100 | 0,30 mm | 0,14 mm | 0,08 mm |
| 1:200 ou menor | 0,20 mm | 0,10 mm | 0,06 mm |

Basta trocar a escala: o corte é redesenhado com a pena certa, e o SVG e o PDF saem iguais.

**Na prancha, cada vista usa a pena da escala DELA**: a planta em 1:50 sai com 0,60 mm de corte e a que
está em 1:100 ao lado sai com 0,30 mm, na mesma folha. Na tela a linha tem sempre a mesma espessura (para
o desenho ficar legível em qualquer zoom); quem converte isso em pena de prancha é a folha, o SVG e o PDF.

## Pranchas e entrega

A prancha da prefeitura, o PDF, as informações do projeto e o intercâmbio com o AutoCAD.

### Pranchas (a entrega)

![A prancha A2 da prefeitura: a planta, os cortes, o quadro de áreas, a legenda e o selo, pronta para o PDF.](manual/prancha.jpg?v=c0e29e4f)

![A prancha A3 só com a planta, no mestre em Retrato.](manual/prancha-a3.jpg?v=73bb020f)

![A prancha A3 com os cortes A e C.](manual/prancha-cortes.jpg?v=946ff93d)

![A prancha A3 com os cortes B, D e E e a fachada frontal.](manual/prancha-cortes-fachada.jpg?v=8c4996e9)

![A prancha A1 do executivo: a fundação, a planta e o detalhe, cada um na escala dele.](manual/prancha-executivo.jpg?v=fc203ea1)

![A prancha das perspectivas: as vistas 3D salvas, na folha.](manual/prancha-perspectivas.jpg?v=497dde6d)

A prancha é a folha que vai para a prefeitura. Ela **aponta** para as vistas do projeto — não guarda
cópia de desenho nenhum. Mexeu na planta, a prancha já vem certa: nada de exportar e remontar.

**Montar a primeira folha**

1. No Navegador, na aba **Livro de Leiautes**, clique em **＋ Prancha**. Nasce a *Prancha 1*, em A2 paisagem, **em branco** — sem
   moldura e sem carimbo, para você montar a folha do seu jeito (o selo você desenha, importa em DXF/DWG
   ou pega de uma prancha mestre) —, e o painel da direita passa a ser o da
   prancha.
2. O tamanho vem do **Leiaute Mestre**. Sem mestre, escolha em **Definições…**, no Navegador (veja *Livro de Leiautes*, abaixo).
3. Em **Inserir vista**, escolha no **mapa de vistas** — "Planta — Térreo", "Corte A-A", "Fachada sul",
   uma linha para cada pavimento, cada corte e cada fachada — e a **escala**. Clique em
   **Inserir na folha**. A vista entra desenhada, no tamanho que terá impressa.
4. **Arraste a vista** na folha para posicionar. A escala de cada uma se muda na tabela *Vistas nesta
   folha*; o **✕** tira da folha.
5. Clique **Informações do Projeto…** e preencha os campos — proprietário, rua, lote, quadra, áreas,
   projetista… (veja *Informações do Projeto* logo abaixo). Eles são do **projeto**, não da folha:
   digite uma vez e todas as pranchas passam a mostrá-los.
6. Em **Definições…**, dê o **nome** e a **ID** desta folha. No selo, os textos com campos automáticos se preenchem
   sozinhos: `{prancha}/{totalPranchas}` vira "02/05", `{escalas}` as escalas usadas nela, `{conteudo}` o
   nome da folha e `{data}` a data de hoje (veja *Informações do Projeto*).
7. Para gerar o arquivo, abra o **Conjunto Publicador**, no Navegador: **＋ Conjunto**, o formato **PDF (um arquivo)** e **Publicar**. O PDF é **vetorial**, no
   tamanho e na **orientação** da folha (A2 deitada sai deitada), com o texto de verdade dentro: dá
   para selecionar, buscar e ampliar sem borrar. As pranchas saem na ordem do Livro de Leiautes; os mestres não entram sozinhos.

**DXF e DWG da prancha:** saem pelo **Conjunto Publicador** (a aba da impressora, no Navegador): clique em **＋ Conjunto**, escolha o formato **DXF** ou **DWG** e clique em **Publicar**.
- **DXF** — a folha pronta para o AutoCAD, com o mesmo desenho do PDF, em **milímetros de papel
  (1:1)** e no formato do **AutoCAD 2004** (o AutoCAD, o ZWCAD e o BricsCAD abrem). No CAD, cada coisa
  **continua sendo o que era**:
  - a **trama** é uma **hachura** (HATCH) com o padrão do programa dentro do arquivo — clica-se nela e
    seleciona a hachura inteira, não centenas de linhas;
  - a **cota** é uma **cota** (DIMENSION): o AutoCAD mede sozinho, em metros (o estilo *ARK_COTA_50* já
    vem com o fator da escala da vista), e esticar a cota no CAD muda o número;
  - o **parágrafo** é **um MTEXT**, na ordem certa e alinhado (o CAD alinha as linhas com a letra de verdade);
  - o **bloco** inserido é **bloco** (BLOCK + INSERT), com o nome que tinha;
  - cada coisa vai na **layer do projeto** (*Parede*, *Cotas*, *Textos*, *Tramas*, *Desenho 2D*…; no corte,
    *Vista - seccionado*, *Vista - linhas vistas*, *Níveis*; na folha, *Prancha - moldura*, *Prancha -
    títulos* e *Selo*), com a **espessura da pena** em cada linha (ligue *Mostrar espessura*, o LWT, para
    ver) e a cor;
  - o tracejado é um **tipo de linha** (a linha continua uma só);
  - círculo e arco saem **CIRCLE** e **ARC**.
  Antes (até 06/10) o DXF era o R12 antigo: a trama e a cota saíam explodidas em linhas soltas e o
  parágrafo do selo saía linha por linha, desalinhado e de trás para a frente.
- **DWG** — o mesmo desenho, em **DWG do AutoCAD 2018**, gerado pelo próprio programa. Não há nada para instalar.
- **Abrir DWG**: no **Abrir** (o desenho vira projeto) e em **Arquivo ▸ Importar…** (o selo da prancha,
  a biblioteca de blocos), um arquivo **.dwg** também é aceito. Veja *DWG: abrir e gerar, sem instalar nada*.

### Por que não usar "Imprimir" para fazer o PDF

O comando **Arquivo ▸ Imprimir a prancha aberta** manda a folha para a impressão do navegador, e serve para imprimir de verdade. Se
você escolher ali a impressora **Microsoft Print to PDF**, o Windows **rasteriza** a prancha (vira uma
imagem: borra ao ampliar, o texto deixa de ser texto) e usa o **papel da impressora** — foi por isso que
a A2 deitada saía em pé. Para PDF use sempre o **Conjunto Publicador**.

**A espessura das linhas (pena) segue a escala de cada vista**, como numa prancha de verdade: a parede
seccionada sai com 0,60 mm em 1:50 e 0,30 mm em 1:100; o que se vê e a trama afinam junto. Duas vistas na
mesma folha em escalas diferentes saem cada uma com a pena dela.

**Zoom:** a **roda do mouse** dá zoom na folha, centrado no mouse. Ele vai da folha inteira até o
detalhe de uma letra — o bastante para ler as cotas e os nomes dos ambientes de uma planta em 1:100 tão
de perto quanto na planta do projeto. **Visualização ▸ Enquadrar** (ou *Enquadrar a folha*, no painel) volta a folha
inteira para a janela.

**Mover, Copiar, Rotacionar e Espelhar na folha** funcionam ao vivo, como na planta: depois do ponto
base, o texto ou o desenho 2D **acompanha o mouse** — no Copiar o original fica e a cópia anda junto; no
Rotacionar ele gira enquanto você move — e só fica de verdade no clique final (**Esc** desiste). Imprimir
ou exportar no meio do comando sai com o desenho como ele está, sem a prévia.

**As vistas têm fundo transparente**, como no Archicad: pode encostar uma na outra que a de cima não
tapa a de baixo.

**A folha é a mesma tela de desenho do projeto.** Abrir uma prancha não abre um visualizador: abre a
folha no canvas, com tudo o que você já usa na planta:

- **Zoom e pan**: roda do mouse, **espaço** ou botão do meio para arrastar, e *Enquadrar a folha* no painel;
- as ferramentas de **Desenho 2D** (Linha, Polilinha, Retângulo, Círculo, Elipse, Arco) e **Texto**
  desenham em **milímetros de papel**;
- **osnap** (pontas, meios, centro, perpendicular, nearest), **ortogonal**, **polar**, **linhas guia** e
  **medida digitada** — desenhar o quadro do selo com 180 × 44 mm é digitar 180 e 44;
- **seleção** por clique, Shift e janela; **grips** para esticar; **Mover, Copiar, Rotacionar, Espelhar**,
  **Trim**, **Extend**, **Fillet**; **Del** apaga; **Ctrl+Z** desfaz;
- clicar num desenho mostra as **propriedades** dele no painel da direita, como na planta.

O que você desenha na folha fica **na folha** (não vai para o projeto), e o que está no projeto aparece
nas vistas. Trocar de aba guarda tudo sozinho.

Detalhes da folha que valem saber:

- o **cursor** é a mesma cruz da planta, e o rodapé mostra a posição **em milímetros de papel**;
- ao abrir a folha, a ferramenta volta para **Selecionar** — parede, esquadria, laje e telhado são do
  projeto: escolher uma delas leva você de volta à planta;
- **Cota** e **Trama** também funcionam na folha (a trama dentro de um retângulo desenhado, por exemplo);
- selecionou uma linha, texto ou cota da folha, o painel da direita mostra **as propriedades dela**;
  com nada selecionado (Esc), volta o painel da prancha;
- **Visualização ▸ Enquadrar** enquadra a folha inteira; para levar a folha para fora, o **Conjunto Publicador** (PDF, DXF, DWG ou SVG);
- trocar de pavimento, **Abrir** ou **Novo** fecham a folha e voltam à planta — sem misturar nada.

**Inserir vistas sem empilhar:** cada vista nova vai para o **primeiro lugar livre** da folha — de cima
para baixo, da esquerda para a direita, sem encostar nas outras vistas (com o título delas) nem no selo
importado. Se não couber sem ficar por cima de outra, ela entra no canto e o programa **avisa**: arraste,
diminua a escala ou escolha uma folha maior.

**As vistas na folha** são desenhadas do modelo a cada abertura, com fundo transparente — uma não tapa a
outra. **Clique numa vista** (numa área sem desenho 2D por cima) para selecioná-la e **arraste** para
posicionar; com ela selecionada, o painel mostra **X e Y** para digitar a posição exata. A escala se muda
na tabela *Vistas nesta folha*; **Del** (ou o ✕) tira a vista da folha e **Ctrl+Z** traz de volta.

**Mover várias vistas de uma vez, com a distância exata (e encostar um ponto delas na linha-guia):**
1. Selecione as vistas: clique numa e **Shift**+clique nas outras, ou passe a **janela de seleção** em volta
   delas (a janela pega as vistas pela moldura).
2. Aperte **M** (Mover). Clique o **ponto base** — o osnap pega **qualquer ponto do desenho da vista**: o canto
   de uma parede cortada, a linha do piso, uma linha da fachada, um canto da planta. Na planta, **tudo o que ela
   desenha** atrai: pilares, vigas baldrame, blocos e estacas, a grelha (as linhas e o centro das bolas), cotas,
   esquadrias, linhas 2D — por isso a planta da **Fundação** (sem paredes) também se pega pelo canto de um pilar.
   A própria vista selecionada atrai no ponto base; depois dele, ela anda com o cursor e não atrai mais.
   As **linhas-guia** da folha também se alinham em qualquer linha reta do desenho das vistas.
3. Clique o destino — perto de uma **linha-guia** ele gruda nela — ou **digite a distância**: na folha ela é
   em **mm de papel** (`25` Enter = 25 mm na direção do mouse; com o **ortogonal** ligado, só em x ou só em y;
   **Tab** passa para o ângulo).
4. As vistas andam juntas, com tudo o que foi documentado nelas. **Ctrl+Z** desfaz.

Arrastar com o mouse também leva **todas** as vistas selecionadas. Na folha, tudo o que se digita é em **mm de
papel** (o cursor, no rodapé, também mostra mm).

**Duas plantas do mesmo pavimento, cada uma com as suas layers** (por exemplo, uma completa e outra sem
cotas), como os mapas de vista do Archicad:

1. Na janela **Layers**, esconda a layer *Cotas* e grave uma **combinação** nova, por exemplo "Sem cotas".
   Volte a combinação *Completa* na tela se quiser.
2. Na prancha, insira a **Planta — Térreo** duas vezes (ou selecione a vista e clique **Duplicar a vista**).
3. Em *Vistas nesta folha*, cada vista tem duas linhas:
   - o **nome** dela na folha — digite, por exemplo, "Planta Térreo Completa" numa e "Planta Sem Cotas"
     na outra (apagando o nome, volta o do mapa de vistas);
   - a **escala** e a **combinação de layers** com que ela é desenhada: escolha *Layers: Sem cotas* na
     segunda. *Layers: como na tela* segue o que a tela mostra no momento.

A combinação vale **só para aquela vista**: a tela e as outras vistas não mudam. A vista nova já nasce com
a combinação que estiver ativa na tela — esconder uma layer depois, trabalhando na planta, não mexe nela.
Vale também para cortes e fachadas.

**Moldura (o tracejado da vista):** com a vista selecionada aparecem **quadradinhos azuis** nos cantos e no
meio dos lados. **Arraste um quadradinho para recortar** a vista — para mostrar só parte da planta ou tirar
as marcas de corte que alargam a moldura. A **escala não muda** e o desenho **fica no lugar**: só a janela
por onde ele aparece cresce ou encolhe. O recorte fica preso ao desenho, então continua mostrando o mesmo
pedaço quando o projeto muda. No painel da vista selecionada:

- **Largura** e **Altura da moldura** (mm de papel) para digitar;
- **Moldura no desenho inteiro** desfaz o recorte;
- **Imprimir a moldura** põe uma linha fina em volta da vista (sem ela, o tracejado só aparece na tela).

O recorte vale também no **PDF**.

**Título da vista (nome e escala):**

- **arraste o título** com o mouse para onde quiser — só ele se move, a vista fica;
- no painel: **Altura do nome** e **Altura da escala** (mm impressos), **X** e **Y** do título a partir do
  canto de baixo da moldura, **Mostrar o título**, **Mostrar a escala embaixo** e **Nome em maiúsculas**;
- **Fonte do nome** e **Fonte da escala**: cada uma com a sua fonte (o primeiro clique no campo traz as fontes do seu sistema; o **⌕** lê de novo); vazio, vale a fonte do projeto (*Opções ▸ Fonte dos textos…*). O nome e a escala ficam sempre alinhados pela esquerda;
- **Título no lugar padrão** traz o título de volta para baixo da moldura, mantendo os tamanhos.

**Desenhar na borda da folha:** as **bordas do papel** (e a moldura padrão, quando ligada)
atraem o osnap como qualquer aresta — canto, meio do lado e qualquer ponto da linha. Com isso, uma linha
desenhada junto da borda sai **exatamente** sobre ela. Para ter a borda marcada na tela, ponha uma
**linha-guia** nela (veja *Linhas-guia*).

**Moldura padrão:** a folha nova vem em branco. Se quiser a moldura simples, marque **Mostrar a moldura nas
margens** em **Definições…**. Ela segue as margens do mestre; sem margem, fica a 10 mm da borda.

**Sem carimbo padrão (03/10):** o programa não desenha mais um carimbo próprio, nem tem a opção *Mostrar o
carimbo padrão* ou os campos *Conteúdo da folha* e *Data desta folha*. O selo da prefeitura é **seu**:
desenhe na folha, **importe o DXF/DWG** ou faça um **Leiaute Mestre** e use-o em todas as folhas. Os
textos do selo com `#Proprietário 1`, `{prancha}`, `{escalas}`, `{conteudo}` (o nome da folha) e `{data}`
(a data de hoje) continuam se preenchendo sozinhos.

### Informações do Projeto (os campos que os textos mostram)

Como as *Informações do Projeto* do Archicad: uma lista de campos que vale para o **projeto inteiro**, e
um texto que mostra o valor do campo em qualquer prancha.

**Abrir:** o botão **Informações do Projeto…** no painel da prancha (ou em **Projeto**, no fim do painel
da direita) abre a **janela flutuante** — ela se arrasta pela barra do título. Cada linha tem o **nome
do campo** e, na frente, o **valor**. Os campos que o projeto novo já traz (desde 30/11/2026, a lista do arquivo `INFORMAÇÕES_DO_PROJETO.xml` do usuário): Proprietário 1, CPF 1, Proprietário 2, CPF 2, Rua, Lote, Quadra, Bairro, Inscrição Cadastral, Zona, Área do Terreno, Área Fechada, Área Aberta, TXT Área Aberta, Área Total, Área Permeável, Taxa Permeável, Taxa de Ocupação, Alvará Numero, Endereço Numero, Projetista, Esquina, SEI Numero, Alvará Ano, % Livre Terreno, Área Impermeável e Área Livre Terreno. Os projetos de antes continuam com a lista deles.

**Usar num texto (o exemplo do Área do Terreno):**

1. Na prancha, com a ferramenta **Texto**, escreva `Área do Terreno:` — é o rótulo, fica como está.
2. Na frente dele, outro texto: `#Área do Terreno` — o **#** e o nome do campo.
3. Abra **Informações do Projeto…**, digite o valor na frente de *Área do Terreno* (por exemplo
   `50,00 m²`) e clique **OK**.
4. O texto `#Área do Terreno` passa a mostrar **50,00 m²** — na tela, no PDF e em todas as pranchas que
   tiverem esse texto. Mudou o valor na janela, mudam todos.

Detalhes: maiúsculas e minúsculas não importam (`#área do terreno` também vale); o texto pode ter mais
coisas em volta (`Área: #Área do Terreno m²`); enquanto o campo está **vazio**, o texto continua mostrando
`#Área do Terreno`, para você ver o que falta preencher. Vale também para textos da **planta**. Na folha,
além dos campos, valem **{prancha}**, **{totalPranchas}**, **{conteudo}** (o nome da folha), **{escalas}** e
**{data}** (a data de hoje), que saem da própria folha — e os textos antigos com `{rua}`, `{obra}`… continuam funcionando.

**O Texto Automático da folha** (como o do Archicad): no texto da prancha ou do Leiaute Mestre, `#Escala` mostra as escalas dos
desenhos da folha (`1:75, 1:100`, sem repetir, da menor para a maior; a tabela e a vista 3D não entram), `#Número de Leiaute` a posição
da folha no Livro de Leiautes e `#Número de Leiautes` quantas há, `#ID de Leiaute` a ID dela, `#Nome do Leiaute`, `#Data (Curta)`
(11/12/2026), `#Data (Longa)` (11 de dezembro de 2026), `#Ano (longo)`, `#Mês (nome)`, `#Nome do arquivo`. No texto do **mestre**, cada
leiaute mostra o valor dele (no selo: `ESCALA #Escala`, `FOLHA #ID de Leiaute`, `DATA #Data (Curta)`). Sem valor (a folha sem desenhos),
o campo some. **Para inserir sem digitar:** selecione o texto e, nas Definições dele, escolha o campo em **Inserir Texto Automático**: ele
vai para o fim do texto (a lista traz também os campos das Informações do Projeto).

**Na janela:**

- **Adicionar** cria um campo novo ("Novo campo"): troque o nome e digite o valor. O nome de qualquer
  campo pode ser corrigido ali mesmo.
- **Remover** apaga o campo da linha escolhida (clique na linha antes).
- **Exportar .xml** grava os campos num arquivo `.xml` **no formato do Archicad**; **Importar .xml** carrega
  um `.xml` exportado daqui ou das *Informações do Projeto* do Archicad e, **como no Archicad, a lista passa a
  ser a do arquivo**: os mesmos campos, com os nomes, a ordem e os valores de lá (o campo apagado não volta, o
  renomeado vem com o nome novo, o vazio também vem). Do `.xml` do próprio Archicad, os campos padrão vazios
  ficam de fora (ele exporta dezenas), e grafias como "n. pav." e "Caixa dgaua" caem nos campos do projeto.
  Exemplo: num documento, apague e renomeie campos, **Exportar .xml**; abra outro documento, **Importar .xml**
  e **OK**: a lista fica igual à exportada.
- **OK** aplica tudo de uma vez (um **Ctrl+Z** desfaz); **Cancelar**, o **✕** ou **Esc** fecham sem mudar
  nada. **Enter** passa para o valor da linha de baixo.

Projeto de antes, com o quadro *Dados da obra* preenchido, abre com os valores já passados para os campos
novos (o que não tem campo correspondente, como Obra ou CREA/CAU, vira um campo com o mesmo nome).

**Importar o selo do AutoCAD (.DXF):** com a prancha aberta, **Arquivo ▸ Importar…** ▸ **Na prancha aberta (o selo)** traz uma prancha pronta para dentro
da folha. No AutoCAD, salve como **DXF ASCII** (não o binário, e não o .dwg — formato fechado que nenhum
programa sem licença lê).

Abre uma **janela** com o que veio no arquivo (tamanho, peças, layers) e quatro escolhas:

| | |
|---|---|
| **Tamanho** | **1:1 — o tamanho do arquivo** (o padrão: um selo de A2 entra medindo a A2 inteira), *Ajustar à folha*, metade ou dobro |
| **Onde** | **Nas coordenadas do arquivo** (o padrão quando ele cabe: o selo cai casado com as bordas, como estava no AutoCAD), no canto de baixo à direita, ou no centro |
| **Explodir** | ligado por padrão: cada linha, arco, texto e trama vira um **desenho da folha**, que se seleciona, move, edita e apaga um por um. Desligado, entra como **um grupo** (com escala, pena e posição no painel) |
| **Layers** | **todas** as layers do arquivo viram layers do projeto, com a cor e o estado (desligada vem oculta); a layer 0 ganha o nome do arquivo |

O que o leitor entende: **linha, polilinha (com trecho curvo), polilinha antiga, círculo, arco, elipse,
spline, hachura (com o padrão do arquivo), texto (do tamanho do CAD), MTEXT, cota, chamada, sólido
(preenchido) e blocos (INSERT)**, com giro, escala, espelho e repetição, e a cor de cada objeto. O **círculo entra como círculo** e o arco como arco (não como uma poligonal). O texto do MTEXT
vem **limpo** e **quebrado na largura certa**, com o acento no lugar (os arquivos do AutoCAD vêm em
windows-1252, não em UTF-8). O que ele não souber ler é contado no aviso ("não entendi 2 MESH"), sem
quebrar a importação.

Combine com as **Informações do Projeto**: escreva um texto por cima do selo importado com `#Proprietário 1`,
`#Rua/Av`, `{prancha}` e o preenchimento continua sendo automático.

**Livro de Leiautes: pranchas, mestres e pastas** (como no Archicad)

Abra o Navegador na aba **Livro de Leiautes**. Na árvore ficam as pastas, as pranchas (cada uma com a ID na frente e as vistas dentro) e a pasta **Mestres**. Embaixo ficam os botões e o painel **Propriedades**.

O documento novo já traz seis mestres em branco: A4, A3 e A2 (NBR), em Retrato e Paisagem. O **A2 (NBR) Paisagem** é o padrão. Para pôr o seu selo, dê um duplo clique no mestre e desenhe nele. Projeto já salvo e template continuam com os mestres que têm.

| Botão | O que faz |
|---|---|
| **＋ Prancha** | cria um leiaute, com o mestre padrão |
| **＋ Mestre** | cria um Leiaute Mestre e abre as definições dele |
| **＋ Pasta** | cria uma pasta para organizar as pranchas |
| **⚙** ou **Definições…** | abre as definições do item selecionado |
| **✕** | apaga o item selecionado; sem seleção, a prancha aberta |

**Criar um mestre com o selo:**

1. Clique em **＋ Mestre**. Abre a janela **Definições de Leiaute Mestre**.
2. Em **Nome e Tamanho**, digite o nome (*A2 PREFEITURA*), escolha o **Tamanho** e a orientação (**Na vertical** ou **Na horizontal**). Digitando uma medida, o tamanho passa para **Pessoal**.
3. Digite as **Margens**. A **Área de impressão** mostra o que sobra. Na tela, a margem fica cinza e a área de impressão, com uma linha azul; a margem não corta o que for publicado.
4. Escolha o **Ponto de Inserção**: se o tamanho mudar depois, o selo fica no mesmo lugar em relação a esse ponto. Para um selo no canto de baixo à direita, escolha esse canto.
5. Em **Visualizar Leiaute Mestre**, escolha **Abaixo do Leiaute** (o normal) ou **Acima do Leiaute**.
6. Em **Colocação de Desenhos**, escolha **Ordenar automaticamente novos Desenhos** ou **Alinhar e atribuir Desenhos a uma Grelha**. **Disposição Configuração…** mostra a direção e as distâncias, ou as colunas e as linhas da grelha.
7. Marque **Definir padrão para Novos Leiautes** para as pranchas novas já nascerem com ele. O mestre padrão fica sublinhado na árvore.
8. Clique em **OK** e desenhe o selo na folha: linhas, textos e imagens, ou **Arquivo ▸ Importar…** ▸ **Na prancha aberta (o selo)**.

Para os textos do selo mostrarem os dados de cada folha, use `#ID do Leiaute`, `#Nome do Leiaute`, `#Leiaute Mestre`, `#Estado`, `#Código de Estado`, `#Comentário`, `#Modificado por`, `#Verificado por`, `#Aprovado por`, `#Revisão`, `#Descrição da Revisão` e `#Data da Revisão`, além dos campos das **Informações do Projeto**. Campo de folha em branco não imprime nada.

**Usar o mestre numa prancha.** Escolha um destes caminhos:

- selecione a prancha e escolha o mestre na lista do painel **Propriedades**;
- arraste a prancha para cima do mestre, ou o mestre para cima da prancha;
- abra **Definições…** e escolha em **Leiaute Mestre**.

Tudo o que está desenhado no mestre aparece nas pranchas dele: linhas, textos, blocos, **imagens** (o logotipo), tramas e cotas. O tamanho da folha vem do mestre. Mudou o tamanho no mestre, mudam as pranchas dele. Para mexer no selo, abra o mestre: duplo clique na árvore, **Abrir o Leiaute Mestre** no painel da folha, ou **Documentação ▸ Livro de Leiautes ▸ Abrir o Leiaute Mestre atribuído**.

**Definições de Leiaute** (selecione a prancha e clique em **Definições…**):

- **Identificação e Formato:** a ID automática segue a ordem do livro; **Personalizar ID** deixa digitar; **Não incluir este Leiaute na Sequência do ID** tira a folha da contagem. Aqui ficam também o **Nome do Leiaute** e o **Leiaute Mestre**. Sem mestre, a própria folha escolhe o tamanho.
- **IDs de Desenhos neste Leiaute:** prefixo, estilo (1, 01, 001, A, a) e **Iniciar a**, ou **Continuar sequência** da folha anterior. A ID aparece na árvore. Para vê-la no título da vista, selecione a vista e marque **Mostrar a ID do desenho**.
- **Histórico de Revisão:** **Nova Alteração** acrescenta uma linha com a ID e a data de hoje; **Adicionar Alteração** traz uma que já existe em outra folha.
- **Leiaute Info:** Estado, Código de Estado, Comentário, Modificado por, Verificado por e Aprovado por.

**Organizar:** arraste a prancha para cima de uma pasta para pôr nela, para a metade de cima ou de baixo de outra prancha para mudar a ordem, e para o nome do projeto para tirar da pasta. A numeração automática acompanha. Apagar a pasta não apaga as pranchas. O duplo clique abre.

> [!NOTA]
> Diferenças do Archicad: a prancha pode ficar sem mestre (os projetos antigos continuam assim); o Histórico de Revisão é uma lista simples em cada folha, sem as Emissões; a pasta não muda a numeração (no Archicad, o Subconjunto pode entrar na ID); a Grelha só coloca os desenhos, não dá a ID pela célula; e não há Arrastar Desenho entre leiautes pela árvore.

**O que se atualiza sozinho:** tudo. A vista é recalculada do modelo toda vez que a prancha é aberta,
então mover uma parede, mudar uma esquadria, renomear uma zona ou trocar a inclinação do telhado já
aparece na folha — inclusive nos cortes e fachadas, que também são gerados do modelo. O que a prancha
guarda de cada vista é só **qual vista, onde na folha e em que escala**.

As pranchas ficam dentro do arquivo do projeto (`.ark`): abrir o arquivo amanhã traz as folhas
montadas, redesenhadas do modelo como ele estiver. **Ctrl+Z** desfaz o que se faz na prancha, como em
todo o resto.

### Exportar o modelo em IFC (BIM): os tradutores, para o Archicad e o Revit

**Arquivo ▸ IFC (BIM) ▸ Salvar como IFC…** (ou **Arquivo ▸ Exportar ▸ O modelo em IFC (IFC4 / IFC2x3)…**) grava o projeto inteiro
no **IFC**, o formato aberto do BIM. Como no Archicad, a janela pede o **Tradutor**:

| Tradutor | Para quê |
|---|---|
| **IFC4 — Archicad e Revit (elementos editáveis)** (o padrão) | paredes, lajes, pilares e vigas saem como **extrusões**: o Archicad e o Revit os transformam em **Parede, Laje, Pilar e Viga** de verdade (seleciona por categoria, edita). A parede leva o **eixo**, as **camadas** e o material; a porta e a janela entram numa **abertura** (IfcOpeningElement) que fura a parede, com a **geometria de verdade** (marco, folhas, vidro) |
| **IFC2x3 — Coordination View 2.0** | o mesmo, no IFC2x3, para programas e prefeituras que ainda não leem o IFC4 |
| **IFC4 — Reference View (só visualização)** | tudo em malha, a parede já furada: para conferir (BIMcollab, Solibri) |

**Mapeamento de Tipo**: **Por Classificação** (o tipo de IFC sai da classificação de cada elemento; veja *Classificação dos
elementos*) ou **Por Tipo de Elemento** (a parede é IfcWall, a laje IfcSlab...). **Elementos**: todos, ou só os das layers ligadas.

Vão também: os **pavimentos** na cota deles, as **layers** (o Archicad as cria ao abrir), os conjuntos de **propriedades**
(Pset_WallCommon, LoadBearing do pilar e da viga...), os **materiais**, a **classificação** (o Archicad a mostra no Gestor de
Classificação), os **blocos** e as **brocas** (IfcFooting e IfcPile), os **objetos** com volume (móveis, louças) e os **ambientes**
(as zonas, IfcSpace, que viram Zonas no Archicad). Exportar de novo o mesmo projeto mantém os identificadores dos elementos.

**Passo a passo (abrir no Archicad):** Arquivo ▸ IFC (BIM) ▸ Salvar como IFC… → Tradutor **IFC4 — Archicad e Revit** → Salvar. No
Archicad: Arquivo ▸ Abrir (ou Arquivo ▸ Interoperabilidade ▸ IFC ▸ Agrupar) → escolha o .ifc. Paredes, lajes, pilares, vigas,
portas e janelas chegam como elementos nativos, nas layers do ARKITETUS.

### Importar modelos IFC de fora (estrutura, hidráulica, elétrica) e ver dentro do projeto

**Arquivo ▸ IFC (BIM) ▸ Importar Modelo IFC…** (ou **Arquivo ▸ Importar…** com um .ifc) traz o modelo de outro programa (Revit,
Archicad, Eberick, TQS, AltoQi...) como **modelo de referência**: aparece no 3D e na planta, com as cores das disciplinas, e não se
mistura com os seus elementos (como a Associação IFC do Archicad). O arquivo é lido em segundo plano: o grande não trava a tela.

1. Escolha o arquivo. A janela **Importar Modelo IFC** mostra o programa de origem, o esquema, a unidade e o número de elementos.
2. **Disciplinas**: Arquitetura, Estrutura, Hidráulica e sanitária, Elétrica e dados, Climatização, Incêndio (PPCI), Outros, cada
   uma com a conta. **Desmarque o que não quer** (ex.: só a estrutura). A disciplina sai da classe IFC (IfcBeam é Estrutura;
   IfcPipeSegment, Hidráulica...), do sistema (o tubo do sistema de sprinkler é Incêndio), do tipo e do **LoadBearing** (a laje que
   carrega é Estrutura).
3. **Filtro de Modelo**: uma linha por classe e disciplina (ex.: *Tubo IfcPipeSegment — Hidráulica*), para tirar uma classe só ou
   **trocar a disciplina** dela.
4. **Pavimentos do arquivo**: só os que interessam.
5. **Posição**: pelas coordenadas do arquivo, ou o terreno (IfcSite) na origem. O modelo muito longe da origem (as coordenadas do
   levantamento) vem para perto sozinho.
6. **Deixar o projeto transparente no 3D**: para ver o modelo por dentro do seu (marcado quando o arquivo não é de arquitetura).
7. **Importar**. A vista 3D abre com o modelo, e a janela **Modelos IFC no Projeto**.

**Arquivo ▸ Abrir** com um .ifc: um projeto novo, com os **pavimentos do arquivo** e o modelo como referência.

**No 3D**, clique num elemento do modelo de fora: o **cartão** mostra a classe, o nome, o tipo, a disciplina, o pavimento, o
sistema, o material, a layer, a classificação, o GlobalId e as propriedades (Psets). Nele: **Ocultar este elemento**, **Ocultar a
classe**, **Só esta disciplina** e **Modelos IFC…**. **Na planta**, o modelo aparece visto de cima (preenchimento leve e contorno),
só na tela: do piso até o plano de corte (1,20 m), ou do piso ao teto.

**Arquivo ▸ IFC (BIM) ▸ Modelos IFC no Projeto…** gerencia cada modelo: **Mostrar**, **Opacidade**, **Cores** (pela disciplina, as
do arquivo, uma cor só), **Arestas no 3D**, **Na planta**, a **Posição** (X, Y, Z e rotação, para alinhar), as **Disciplinas** (ligar,
desligar e a cor de cada uma), as **Classes** (ligar, desligar e trocar a disciplina), os **Pavimentos** e as **Layers** do arquivo,
**Recarregar…** (a versão nova do arquivo, com as mesmas definições) e **Apagar**. Embaixo da lista: **Projeto transparente no 3D**.

**Na Sobreposição Gráfica**, a combinação de fábrica **Disciplinas do IFC (cores)** pinta cada disciplina (a estrutura em vermelho,
a hidráulica em azul, a elétrica em amarelo...), no 3D e na planta, e manda antes das cores do modelo. Nas regras, o Tipo **Elementos
IFC (modelos de fora)** e o critério **Disciplina (modelos IFC)**; a regra **Pilares e vigas** também pega a estrutura do IFC.

O modelo vai **dentro do arquivo do projeto**, comprimido (abre em outro computador). Por enquanto ele não aparece nos cortes,
nas fachadas e na prancha.

### Classificação dos elementos (Gestor de Classificação)

Como no Archicad, cada elemento tem uma **Classificação**, de um **Sistema de Classificação** do projeto. O de fábrica é a
**Classificação ARKITETUS** (Elementos estruturais ▸ Pilar, Viga, Laje, Fundação ▸ Bloco sobre estacas, Viga baldrame, Estaca,
Broca; Vedações ▸ Parede, Parede divisória, Platibanda; Aberturas ▸ Porta, Portão, Janela, Claraboia; Cobertura; Circulação;
Espaços; Acabamentos; Mobiliário e equipamentos; Terreno e paisagismo). A classificação diz o **Tipo de IFC** do elemento na
exportação (Mapeamento de Tipo Por Classificação).

**Atribuir:** selecione o elemento → Definições → **Classificação e Propriedades** → escolha na lista. **Automática** é a da
ferramenta (a parede é Parede; a viga na Fundação, Viga baldrame). Embaixo aparece o Tipo de IFC que vale.

**Opções ▸ Gestor de Classificação…**: a árvore com **Procurar**; **Novo…** (Nova Classificação, Nova Classificação na Ramificação,
Novo Sistema de Classificação), **Duplicar**, **Apagar**; à direita, o **Sistema**, a **ID**, o **Nome**, a **Descrição** e o
**Mapeamento para o IFC**: o **Tipo de IFC** (IfcWall, IfcSlab, IfcColumn, IfcCovering, IfcFurniture...), **Por Pai** (o mesmo da
classificação de cima: a Broca pega o IfcPile da Estaca) ou nenhum; o **Tipo Predefinido** (STANDARD, PARAPET, PILE_CAP...) e, com
USERDEFINED, o **Tipo Definido pelo Usuário**. **OK** grava no projeto (Cancelar desfaz). A regra da **Sobreposição Gráfica** pode
pegar uma classificação (critério **Classificação**: vale a dela e as de baixo na árvore).

### Exportar o desenho (SVG)

Os botões de SVG saíram (do topo em 01/10; do painel dos cortes e fachadas em 03/10): a entrega é a
**prancha**, em **PDF**, **DXF** ou **DWG**.

O arquivo é **vetorial e em milímetros de papel**: abrindo no navegador, no Inkscape, no Illustrator ou
importando no AutoCAD, o desenho já vem no tamanho impresso certo. É o SVG que vai virar prancha e PDF
no próximo passo.

O que é marca de trabalho **não vai para o papel**: seleção azul, grips, pavimento de baixo em cinza,
cotas provisórias e a cruz do cursor. A marca de corte, que na tela é vermelha, sai na tinta do desenho.

### SKETCH: janela de seleção

Com o **Selecionar**, arraste no SKETCH, como na planta:

- **para a direita** (borda azul contínua): pega o que fica **inteiro dentro**;
- **para a esquerda** (borda verde tracejada): pega o que a janela **tocar**, inclusive a face em que ela cai dentro.

Na malha de fora, o grupo e o componente entram inteiros. Com um grupo aberto (duplo clique), entram as faces e as arestas dele. **Shift** soma; numa peça já selecionada, tira. Começando o arrasto em cima do que já está selecionado, o arrasto continua sendo o Mover.

### Abrir e salvar em .skp (SketchUp)

**Salvar como .skp:** em **Salvar como**, escolha o tipo **SketchUp** (ou dê o nome terminando em `.skp`). Sai um
arquivo que o **SketchUp abre normalmente** — a casa como geometria, separada em **tags** (Paredes, Lajes, Cobertura,
Esquadrias, Estrutura...), com os triângulos do mesmo plano juntados em faces limpas; o **mobiliário** do SKETCH com os
componentes, os grupos, as cores e as texturas — e, guardado dentro dele, o **projeto ARKITETUS inteiro** (numa imagem
de 1 pixel, material de uma face escondida na tag *ARKITETUS (dados)*; não a apague no SketchUp).

**Abrir um .skp** (no **Abrir**):
- o que o **ARKITETUS gravou** e ninguém mexeu: volta **exatamente** o projeto — paredes editáveis, cotas, pranchas,
  tudo. O **Salvar** seguinte grava de volta no mesmo .skp;
- o que foi **mexido no SketchUp** depois: o programa pergunta — **OK** abre o projeto como estava no ARKITETUS (as
  mudanças do SketchUp ficam de fora; o Salvar pergunta onde gravar, para não apagar a versão do SketchUp); **Cancelar**
  traz a versão do SketchUp como modelo 3D no SKETCH, num projeto novo;
- um .skp **qualquer** (do 3D Warehouse, de um colega): um projeto novo com o modelo no SKETCH. O arquivo dele nunca é
  sobrescrito — o Salvar pergunta onde gravar.

O que se muda no SketchUp não volta como parede: o ARKITETUS não transforma geometria em paredes e lajes. Use o .skp
para **trocar** com quem usa SketchUp; o formato de trabalho continua sendo o `.ark`. O arquivo sai no formato do
SketchUp 2013–2020, que as versões atuais abrem (e convertem ao salvar). Um "Limpar não usados" no SketchUp pode levar
os dados do projeto embora: aí o .skp volta a abrir como modelo 3D.

### Abrir um desenho do AutoCAD ou do ZWCAD (DXF e DWG)

O **Abrir** abre também o arquivo do AutoCAD, do ZWCAD ou do BricsCAD — um projeto antigo, um levantamento,
uma planta de outro escritório. Ele vira um **projeto novo** do ARKITETUS, com o desenho no Térreo.

**Passo a passo:**
1. Clique em **Abrir** (no topo). Na janela de arquivos, escolha o **.dxf** ou o **.dwg** (a lista mostra
   *Projeto ARKITETUS ou desenho do AutoCAD*).
2. O desenho abre na tela, enquadrado. O aviso embaixo diz o que entrou: quantos desenhos, blocos, textos,
   hachuras, cotas e layers — e a unidade, se o arquivo estava em metros ou centímetros (o programa
   converte para milímetros sozinho).
3. Confira as **Layers** (no topo): estão todas lá, com os nomes do arquivo.
4. **Salvar como** grava o projeto do ARKITETUS (`.ark`). O arquivo do AutoCAD não é tocado.

**O que vem do arquivo, e como fica:**

| No AutoCAD | No ARKITETUS |
|---|---|
| **Layers** | **todas** viram layers do projeto, com o **nome** e a **cor**; a desligada ou congelada vem **oculta**, a travada vem **bloqueada**; o tipo de linha dela vale para os desenhos da layer |
| Linha, polilinha (com trecho curvo), círculo, arco, elipse, spline | **desenho 2D**, com a **cor** própria (ou a da layer, o *ByLayer*) e o **traço** (contínuo, tracejado, traço-ponto) |
| **Blocos** (mesa, sofá, louça…) | o bloco vai para a **biblioteca** do projeto (e do computador) e cada inserção fica **bloco inserido**, com giro, escala e espelho — **não é explodido**. Use *Explodir* no painel quando quiser as peças soltas |
| **Cota** linear (horizontal, vertical, alinhada) | **cota do programa**: mede sozinha, edita, estica. As outras (angular, de raio) entram desenhadas |
| **Hachura** | **trama** com o **padrão exato do arquivo** (ANSI31, AR-CONC, tijolo…: as linhas do padrão vêm dentro do DXF) e a cor dela. Trocar o padrão, a escala ou o ângulo no painel passa para os padrões do programa |
| Sólido (SOLID) | área **preenchida** |
| Texto e MTEXT | **texto**, do **tamanho que era no AutoCAD** (lá a altura é a da letra maiúscula), com o parágrafo quebrado e espaçado como no CAD |
| Espaço do papel (layout) | fica de fora: abre o **espaço do modelo**. (Arquivo que só tem o layout, como um selo, abre o layout) |

**A unidade do desenho (metros, centímetros ou milímetros) é reconhecida sozinha.** Muito arquivo do
AutoCAD é desenhado em **metros** (1 unidade = 1 m) e diz "milímetros" (ou nada) na configuração — aberto ao
pé da letra, uma casa de 12 m virava 12 mm, um pontinho na tela. O programa confere o que o desenho **mede**:
- a **altura dos textos**: num desenho de arquitetura a letra tem de 4 a 150 cm no modelo — em metros ela
  vale cerca de 0,2; em centímetros, 20; em milímetros, 200;
- o **tamanho do desenho**: de 1 m a 3 km;
e usa a unidade que deixa as duas medidas certas. O aviso diz qual foi e por quê, por exemplo *desenho em
metros (reconhecido pela altura dos textos — o arquivo dizia milímetros), convertido para milímetros*.
- Uma **folha** desenhada em milímetros de papel (uma prancha, um selo: letra de 1,2 a 15 mm numa folha de
  até A0) abre na **escala 1:1** — o texto e a cota do programa ficam do tamanho do papel. A cota da folha
  que mede com fator de escala (a da prancha a 1:100) entra **desenhada**, com o número dela.
- O **objeto perdido longe** (a linha esquecida a quilômetros, comum em arquivo antigo) não estraga mais o
  enquadramento: a tela mostra o desenho principal, e o **Enquadrar** também. O objeto continua no projeto.

**Blocos dinâmicos do AutoCAD (estados de visibilidade).** O bloco dinâmico guarda **todos** os seus
estados — o carro de várias cores, a mesa de 4, 6 e 8 lugares, a porta aberta e fechada — e mostra só o
escolhido. O ARKITETUS faz o mesmo: o que o AutoCAD deixa escondido não aparece, e o bloco dinâmico entra
como **bloco**, com o nome de origem ("PORTAS_GERAL (1)", "MESAS QUADRADAS E RETANGULARES (1)" — o número
separa os estados diferentes que o desenho usa).

**Trocar o estado de visibilidade (como a setinha do bloco no AutoCAD):**
1. Clique no bloco (com **Esc** antes, se houver um comando em curso).
2. No painel da direita, abra a lista **Estado de visibilidade**.
3. Escolha o estado — a lista traz **todos os estados do bloco, com os nomes do AutoCAD** (na porta: *PORTA DE
   70*, *80*, *90*, *100*, *PORTA PNE*, *PORTA PIVOTANTE*; na cama: *CAMA SOLTEIRO OPÇÃO 01*… *CAMA KING SIZE*),
   na ordem do AutoCAD. O desenho troca no mesmo lugar, com o mesmo giro e escala. **Ctrl+Z** desfaz.
Com vários blocos da mesma família selecionados, todos trocam juntos.

> O bloco que no desenho foi também esticado ou espelhado pelos outros parâmetros do bloco dinâmico aparece
> ainda como *"PORTA DE 70 (como no desenho)"* — é a cópia exata daquele bloco. Os outros parâmetros
> (esticar, girar, espelhar pela setinha) o programa não refaz: troque o estado e use a Escala, o Ângulo e o
> Espelhado do painel.

**Desenho pesado, tela leve.** Ao passar o mouse, o programa redesenha só o cursor, o osnap e a prévia — o
resto da tela fica guardado como imagem, como o ZWCAD faz —, e os movimentos do mouse são juntados em um
por quadro de tela. Com o desenho de um projeto do AutoCAD aberto, o mouse corre a 60 quadros por segundo,
também arrastando a tela, dando zoom e desenhando.

O **DWG** abre do mesmo jeito, sem instalar nada: veja *DWG: abrir e gerar, sem instalar nada*, abaixo.

**Dicas:**
- O texto do programa é **do papel** (como o texto anotativo do AutoCAD): a altura dele é calculada pela
  escala da planta do projeto (*Pavimentos*). Na prancha, na escala da planta, ele sai do tamanho do CAD.
- Para trazer **só os blocos** para a biblioteca, sem abrir projeto, use **Arquivo ▸ Importar…** e escolha
  **Blocos na biblioteca** (veja *Importar*, abaixo).
- Para pôr um **selo** pronto numa folha, abra a prancha e use **Arquivo ▸ Importar…** ▸ **Na prancha aberta (o selo)** (veja *Prancha*).

### Arrastar um DWG para dentro

Arraste um arquivo **.dwg** ou **.dxf** da pasta do computador para a tela do programa:

- **na planta, numa folha de trabalho, num detalhe, num corte ou numa elevação**: o desenho entra com o meio dele no ponto em que foi solto, e já fica selecionado (**M** move);
- **na prancha**: abre a janela do selo, a mesma de **Arquivo ▸ Importar… ▸ Na prancha aberta (o selo)**;
- **no 3D e no SKETCH**: o aviso diz onde soltar.

**A unidade é conferida antes de entrar**, como no Abrir: o programa lê a unidade do arquivo, confere pelo tamanho do desenho e das letras, e converte para milímetros. Uma casa de 10 × 8 m desenhada em metros, em centímetros ou em milímetros entra sempre com 10 × 8 m. O aviso diz a unidade encontrada.

### DWG: abrir e gerar, sem instalar nada

O **DWG** é o formato do AutoCAD. O ARKITETUS abre e gera DWG sozinho, com um conversor que já vem dentro do programa e funciona sem internet.

**Para gerar um DWG:**
1. Abra a prancha.
2. No Navegador, abra o **Conjunto Publicador**, crie um conjunto e escolha o formato **DWG (um por prancha)**.
3. Clique em **Publicar**. Os arquivos vão para a pasta de downloads, com as mesmas hachuras, cotas, textos, blocos e layers do DXF.

O arquivo sai na versão do **AutoCAD 2018**, que o AutoCAD 2018 ou mais novo abre direto.

**Para abrir um DWG:**
1. Use **Arquivo ▸ Abrir** para o desenho virar projeto, ou **Arquivo ▸ Importar…** para escolher o destino (blocos na biblioteca, folha de trabalho ou projeto novo).
2. Escolha o arquivo **.dwg**. Valem as versões do AutoCAD R12, R14, 2000, 2004, 2007, 2010, 2013 e 2018 em diante.

**Arquivo danificado:**
- Se nada pode ser lido, o programa mostra o erro e o projeto aberto continua como estava.
- Se só uma parte não pode ser lida, ele diz quantos objetos se perderam e pergunta se abre o resto. Clique em **Cancelar** para não abrir.

**O ODA File Converter não é mais necessário.** Se ele estiver instalado no computador, o programa só o chama quando o próprio conversor não consegue com um arquivo.

O conversor é feito com o **acadrust** (código aberto, licença MPL-2.0). As licenças estão em `app/vendor/LICENCAS.txt`.

**A verificação do arquivo.** Todo DWG ou DXF, de qualquer programa, é conferido ao abrir, ao importar e ao arrastar, parecido com o AUDIT do
AutoCAD. O programa acerta sozinho:

1. **Hachuras deformadas:** o contorno com arcos que se fechava pelo lado errado e virava um círculo gigante por cima do desenho.
2. **Objetos sem desenho:** linhas sem comprimento, círculos sem raio e hachuras sem área saem.
3. **Coordenadas inválidas:** o objeto perdido que esticava o desenho inteiro sai.

Se algo foi corrigido, o aviso ao abrir diz quanto, por exemplo *arquivo verificado: 138 hachura(s) corrigida(s)*. O arquivo original no seu
computador não muda.

**A barra de carregamento.** Ao abrir, importar ou arrastar um DWG, um DXF ou um PDF, aparece no canto de baixo à esquerda uma barra com a porcentagem e o nome do arquivo, como no ZWCAD. O arquivo é lido em segundo plano, então a tela continua respondendo enquanto ele carrega. No fim, a barra some sozinha. Os arquivos grandes (até centenas de MB, inclusive sem PURGE) também abrem; quanto maior o arquivo, mais tempo a barra fica na tela.

### Importar um PDF como desenho 2D (como o PDFIMPORT)

Um PDF de desenho (uma prancha plotada pelo AutoCAD, pelo ZWCAD, pelo Archicad, pelo Revit) entra no ARKITETUS como **desenho 2D editável**: linhas, polilinhas, arcos, círculos, hachuras sólidas e textos de verdade, cada um na layer em que estava no programa de origem. É o **PDFIMPORT** do AutoCAD e do ZWCAD; no Archicad, é o **Explodir** de um Desenho cuja fonte é um PDF.

1. **Arquivo ▸ Importar…** e escolha o arquivo **.pdf**.
2. Na janela **Importar**, escolha o destino:
   - **No desenho aberto (no meio da tela, selecionado)**: o desenho entra na planta (ou na vista) que está aberta, já selecionado, para você mover com **M**;
   - **Na prancha aberta (o selo)**, se uma prancha estiver aberta;
   - **Numa folha de trabalho nova**, **Como um projeto novo** ou **Blocos na biblioteca**, como no DWG.
3. Em **Desenho do PDF**:
   - **Página**: no PDF com várias páginas, escolha qual entra (o tamanho de cada uma aparece na lista);
   - **Escala do desenho 1:**: o PDF é papel. Na **1:50**, 1 mm da folha vira 50 mm no desenho, e as medidas da planta ficam de verdade. Ela já vem com a escala da planta; na prancha, vem **1:1** (mm de papel);
   - **Layers**: **Usar as layers do PDF** (o AutoCAD guarda as layers do desenho dentro do PDF: elas viram layers do projeto, com as desligadas ocultas), **Criar layers por tipo de objeto** (PDF_Geometria, PDF_Tramas e PDF_Textos) ou **Tudo numa layer só (PDF)**;
   - **Textos (como texto editável)** e **Preenchimentos (como hachura sólida)**: desmarque para trazer só a geometria.
4. Clique em **Importar**. A barra de carregamento mostra o andamento.

**O que muda em relação ao PDF:**
- Os arcos e os círculos voltam a ser **arco** e **círculo** (no PDF eles ficam como curvas), e as linhas encadeadas voltam a ser **polilinhas**.
- Os textos são de verdade, com os acentos, mesmo nas fontes que o AutoCAD embute sem a tabela de letras (o programa lê a tabela da própria fonte).
- As **imagens** de dentro do PDF (logotipos em foto, fundos rasterizados) **não entram**: o aviso no fim diz quantas ficaram de fora. O traço e o preenchimento branco do papel também ficam de fora.
- O texto desenhado em linhas no PDF (as fontes SHX do AutoCAD plotadas como traços) entra como linhas, não como texto.

Também dá para **arrastar** o PDF para a tela (entra na escala da planta, na página 1) ou usar **Arquivo ▸ Abrir** (o PDF vira um projeto novo).

### Tipos de portas, janelas e portões

Os tipos seguem os **Tipos de Abertura** da Ajuda do Archicad. Cada um tem a planta, a elevação, o corte, o 3D e os quantitativos.

**Portas:** pivotante, camarão (sanfonada) de 4 folhas, vai e vem, com bandeira e luz lateral, e de correr embutida na parede.

**Portões** (lista própria): basculante em 2,50, 3,00 e 5,00 m, basculante com porta de passagem, seccional, de enrolar, de correr por fora da parede, de abrir com 2 folhas e pivotante. Todos abrem nas **Definições** com a aba **Editor de Porta/Janela**, como as portas e janelas (o portão entra no Editor com o material dele, ferro).

**Janelas:** guilhotina, de abrir com 1 e 2 folhas, de correr com 3 folhas, veneziana de correr com vidro, oscilobatente e projetante.

1. Escolha a ferramenta **Esquadria** (**E**). Na lista **Tipo**, os portões ficam no grupo **Portões**.
2. Clique na parede para pousar a esquadria.
3. No pivotante, vai e vem, camarão, embutida, portão de correr, basculante, seccional e oscilobatente, mova o mouse e clique de novo. O lado da parede diz para onde abre (o basculante e o seccional sobem para esse lado), e a metade do vão diz de que lado fica a dobradiça ou o pivô. Na embutida, essa metade escolhe o lado da parede em que a folha some.
4. Para ver aberta no 3D, selecione, clique em **Definições…** e, na aba **Editor de Porta/Janela**, digite a **Abertura no 3D**. Os tipos que giram abrem em graus (o basculante e o seccional, até 90°). Os que correm, sobem ou dobram abrem em % (de correr, guilhotina, embutida, portão de correr, de enrolar, camarão). Mudar um tipo de fábrica cria um tipo do projeto, como na esquadria de sempre.

**Como cada um aparece na planta** (cortada a 1,20 m do piso):
- **Pivotante:** a folha aberta a 90° atravessa o eixo da parede. A parte comprida vai para o lado escolhido e a curta para o outro, cada uma com o seu arco.
- **Vai e vem:** a folha e os arcos para os dois lados.
- **Camarão:** as folhas em zigue-zague.
- **Embutida:** a folha fechada e, tracejada, dentro da parede.
- **Portão de correr:** a folha por fora da parede, fechada e, tracejada, aberta.
- **Basculante:** a projeção tracejada da metade que fica para dentro, com o X.
- **Seccional:** as seções deitadas sob o teto, por dentro.
- **Guilhotina:** as duas folhas, cada uma no seu trilho.

**Na elevação:** o V de abrir, o de tombar na oscilobatente, o da maxim-ar na projetante e no basculante, o X na pivotante, um V em cada folha do camarão e as lâminas do portão de enrolar (uma a cada 10 cm). No Editor, o preenchimento **Lâminas** também serve para qualquer parte, e entra nos quantitativos (Partes das esquadrias).

> [!NOTA]
> Diferenças do Archicad: os tipos são do ARKITETUS, calculados pelas medidas, e não as peças da biblioteca do Archicad. A projetante abre como a maxim-ar (presa em cima). No 3D, o basculante gira no meio e sobe; o seccional deita inteiro, sem dobrar seção por seção; o de enrolar não tem a caixa do rolo.

### Editor de Portas e Janelas (como as Definições Personalizadas do Archicad)

O Editor cria um **tipo** de porta ou janela calculado pelas medidas: o marco e o caixilho **não deformam** em nenhum vão, e só as partes crescem ou encolhem. Ao salvar, todas as esquadrias daquele tipo acompanham. A medida que você mudou numa esquadria colocada continua sendo a dela.

**Passo a passo**
1. **Para criar uma nova:** **Modelagem ▸ Editor de Portas e Janelas…** (ou **Nova Porta ou Janela…** no Gestor da Biblioteca). **Para editar uma que já está no projeto:** veja logo abaixo.
2. Na página **Porta/Janela e Abertura**: nome, categoria, tipo de abertura (de abrir, de correr, fixa, maxim-ar), largura, altura, peitoril e número de folhas.
3. Na página **Batente e Caixilho**: largura e profundidade do batente, largura do caixilho e do montante.
4. **No desenho, clique numa folha.** Ela fica marcada e aparece a paletinha: **dividir na vertical**, **dividir na horizontal** ou **juntar**. Só aquela parte muda. Clique numa das novas partes para dividir de novo.
5. **Arraste um montante** para mudar a proporção, ou digite a **Largura da parte** e a **Altura da parte** na página **Tipo de Caixilho**. Nessa página também estão **Dividir em** (quantas partes), a **Grelha** (colunas e linhas de uma vez) e **Caixilhos Uniformes** (todas as folhas iguais).
6. **Salvar tipo** grava na Biblioteca Interna. **Salvar e colocar** já abre a ferramenta Esquadria: clique na parede. **Cancelar** descarta o que foi feito.

O tipo aparece na lista **Esquadria** com "(tipo)" no nome. A planta usa o símbolo do tipo de abertura, com o arco na porta de abrir; o corte, a fachada, o 3D, a prancha, o PDF, o DXF e o SVG mostram as divisões.

**Cada parte tem o seu preenchimento, material e modo de abrir.** Clique na parte e, na página **Tipo de Caixilho**:
- **Preenchimento:** Folha cheia, Vidro, Veneziana ou Vazio. Ao dividir, as novas partes começam iguais à que foi dividida.
- **Material:** Madeira, Alumínio, Ferro, PVC ou **Vidro** (a folha de vidro). O caixilho da folha acompanha o material dela. Os acabamentos do projeto (cerâmica, pintura) não entram na folha. O material do batente está na página **Batente e Caixilho**.
- **Modo de abrir:** Como a esquadria, Fixa, De abrir (dobradiça à esquerda ou à direita), Maxim-ar, Tombar ou Pivotante. A fachada e o corte mostram o V tracejado de cada parte.

Exemplo, a porta com bandeira e luz lateral: crie uma porta **Fixa**, divida na vertical e deixe uma parte de vidro. Na outra, divida na horizontal, deixe a de cima de vidro (a bandeira) e a de baixo em **Folha cheia**, **De abrir**.

**Na planta**, a esquadria é cortada a 1,20 m do piso: a parte de abrir nessa altura ganha o arco na largura dela, e a bandeira não aparece. A parte **Vazia** deixa ver o que está atrás, na fachada, no corte e no 3D. **Inverter dobradiça** espelha a esquadria inteira: as partes trocam de lado. **Inverter lado** muda para que lado ela abre. Os **Quantitativos** têm a tabela **Partes das esquadrias**, com a área por preenchimento e material. **Por enquanto** o tipo não entra no IFC.

**Abrir no 3D:** na página **Porta/Janela e Abertura**, o **Ângulo da Abertura no 3D** abre a folha inteira (na de correr, é a **Abertura no 3D**, em %). Na parte com modo de abrir próprio, use o **Ângulo no 3D** dela. A planta, a fachada e o corte continuam com o símbolo de sempre.

**Editar uma esquadria que já está no projeto**
1. Selecione a porta ou a janela e abra as **Definições** (botão na Infobox, ou **Editar no Editor…** no painel).
2. Clique na aba **Editor de Porta/Janela**: é o mesmo Editor, com as medidas desta esquadria.
3. Faça as mudanças e clique em **OK**. **Cancelar** descarta tudo.

Como no Archicad, a mudança vale para a esquadria selecionada. Se outras usam o mesmo tipo, aparece **Aplicar a:** **Só esta esquadria** (ela ganha um tipo só dela) ou **Todas as N deste tipo**. Uma esquadria de fábrica vira um tipo novo. Todas as portas, janelas e portões de fábrica abrem no Editor (a **Porta de correr, 1 folha**, desde 19/11/2026, como **De correr por fora**, com 1 folha); só o vão livre e o modelo salvo por **Salvar Seleção como** não abrem. **Diferença do Archicad:** lá as portas e janelas são objetos GDL, com muito mais páginas; aqui ficam as páginas que importam para o que o programa desenha, e a divisão se faz clicando na folha (ideia do programa Lapin, licença MIT, código escrito aqui). O **Salvar Seleção como ▸ Porta** continua igual, para formas livres, e estica o modelo no vão.

### Bibliotecas e Objetos: salvar o que você desenhou (como no Archicad)

Tudo o que você guarda fica num lugar só: a **Biblioteca**, em **Arquivo ▸ Bibliotecas e Objetos**. Os objetos 3D, os blocos 2D e as portas e janelas personalizadas moram juntos; cada um pode ficar numa pasta.

**Salvar um Objeto (2D ou 3D):**

1. Selecione os elementos: paredes, lajes, pilares, vigas, telhados, escadas, ou desenhos 2D, textos e tramas. Pode misturar.
2. **Arquivo ▸ Bibliotecas e Objetos ▸ Salvar Seleção como ▸ Objeto…**
3. Digite o **Nome**. Em **Pasta**, fica na *Biblioteca Interna* (vai junto no arquivo do projeto) ou escreva uma **Nova Pasta**. Marque **Também guardar neste computador** para ele aparecer nos próximos projetos.
4. **Salvar**. A seleção fica onde estava, como no Archicad: o original não vira outra coisa.

A vista de cima dos elementos 3D vira o símbolo da planta. Se você selecionou também desenhos 2D, são eles o símbolo: desenhe o símbolo que quiser e salve junto com o volume.

**Colocar:** ferramenta **Objeto** (<kbd>⇧B</kbd>, no grupo *Modelagem*), escolha o item na lista, ajuste **Escala**, **Ângulo** e **Espelhar**, e clique na planta. Selecionado, ele move, copia, gira e espelha como qualquer desenho, e aparece no **3D, nos cortes, nas elevações e na prancha**. Em **Definições**, a **Elevação da base em relação ao piso** sobe o objeto (um armário alto, uma luminária). Alongar pela escala distorce o modelo, como no Archicad.

**Salvar uma Porta ou uma Janela personalizada:**

1. Modele a esquadria com os elementos normais. A Ajuda do Archicad recomenda desenhar **deitado no plano XY**, com a largura em X e a altura em Y.
2. Selecione as peças e use **Arquivo ▸ Bibliotecas e Objetos ▸ Salvar Seleção como ▸ Porta…** (ou **Janela…**).
3. Em **Plano da parede hospedeira**, escolha **Horizontal** (desenhada deitada) ou **Vertical** (desenhada de pé).
4. **Salvar**. Ela entra na lista **Esquadria a inserir** da ferramenta **Esquadria**, com "(biblioteca)" no nome. Coloque como qualquer esquadria: o programa abre o vão e **estica o modelo na largura e na altura do vão**.

Apagar da biblioteca uma porta ou janela já colocada não deixa furo perdido: o vão continua, com uma esquadria de fábrica.

**Gestor da Biblioteca** (**Arquivo ▸ Bibliotecas e Objetos ▸ Gestor da Biblioteca…**, ou o botão no painel da ferramenta Objeto). Como no Archicad, tem duas abas:

- **Bibliotecas no Projeto:** a **Biblioteca Interna** (fica no arquivo do projeto e vai junto para qualquer computador) e **Neste Computador** (fica neste navegador e aparece em todos os projetos), com a localização, a quantidade de itens e o tamanho. Duplo clique abre o conteúdo.
- **O conteúdo da biblioteca:** à esquerda, a **busca** e a **árvore de pastas**, com **+ Nova Pasta**. No meio, os itens em **Ícones** ou em **Lista**, com os filtros **Todos, Objetos, Blocos 2D, Portas, Janelas**. À direita, as informações do item.

**Para usar um item:**

1. Clique nele. À direita aparece a **pré-visualização**, em **3D** ou **Planta**, com o tamanho e as **instâncias colocadas** no projeto.
2. Clique em **Colocar no projeto** (ou dê duplo clique no item). A ferramenta certa abre: **Objeto**, ou **Esquadria** para porta e janela.
3. Clique na planta (ou na parede, no caso da esquadria).

**Para organizar:** troque o **Nome** e a **Pasta** à direita (mudar a pasta **move** o item). Na **barra de ferramentas**, à direita, ficam **Duplicar**, **Exportar** (só este item) e **Apagar**, para o item escolhido. **Guardar também neste computador** leva o item para os próximos projetos; **Trazer para o projeto** faz o caminho contrário.

Na **barra de ferramentas**, à esquerda, ficam **Importar arquivo…**, **Blocos de DXF/DWG…**, **Salvar Seleção como Objeto…** e
**Nova Porta ou Janela…**. No **rodapé**, junto do **Fechar**, ficam **Exportar biblioteca…**, **Importar biblioteca…** e **Limpar biblioteca…**. Com um objeto colocado selecionado, **Arquivo ▸ Bibliotecas e Objetos ▸ Mostrar no Gestor da Biblioteca** abre direto nele.

### Mobiliário paramétrico: camas, sofás, cadeiras, mesas, banheiro e cozinha

Desde 17/11/2026, o Gestor da Biblioteca tem uma terceira biblioteca, **Mobiliário**, que vem com o programa. Os móveis são calculados
pelas medidas, como os objetos da biblioteca do Archicad: mudar a largura **refaz** o móvel (a perna continua com a mesma grossura),
em vez de esticar o desenho. Cada um tem o **símbolo de planta** (para a prancha, o PDF e o DXF) e o **modelo 3D**, com a madeira e o
tecido escolhidos.

Os itens prontos, em pastas: **Quarto** (Cama de solteiro 0,88 × 1,88, de casal 1,38 × 1,88, queen 1,58 × 1,98 e king 1,93 × 2,03),
**Sala** (Sofá de 2 e de 3 lugares, Poltrona), **Jantar** (Cadeira, Mesa, Mesa de jantar com 4, 6 ou 8 cadeiras, Mesa redonda com 4
cadeiras), **Banheiro** (Bacia sanitária com caixa acoplada, com válvula de descarga, suspensa e acessível com barras da NBR 9050, Lavatório com
gabinete, Box com chuveiro, Banheira) e **Cozinha** (Pia de
cozinha com gabinete, Pia com cuba dupla, Fogão de 4 e de 5 bocas, Geladeira duplex). A frente de cada peça fica embaixo na planta; a
parede (a caixa da bacia, a torneira, o chuveiro), em cima.

**Para colocar um móvel:**

1. Abra o **Gestor da Biblioteca** (**Arquivo ▸ Bibliotecas e Objetos ▸ Gestor da Biblioteca…**, ou o botão no painel da ferramenta
   Objeto). Na aba **Bibliotecas no Projeto**, dê **duplo clique** em **Mobiliário**.
2. Clique no móvel e em **Colocar no projeto**. Abre a ferramenta **Objeto** com ele. (Outro caminho: na ferramenta **Objeto**, escolha
   o móvel no grupo **Mobiliário** da lista **Objeto**.)
3. No painel, em **Definições Personalizadas**, ajuste as medidas e os materiais. Elas valem para os próximos que você colocar.
4. Clique na planta: o ponto clicado é o **canto de baixo** do móvel (com a mesa, o canto de baixo do conjunto com as cadeiras). O
   **Ângulo** e **Espelhar** ficam no mesmo painel.

**Girar antes de colocar (desde 20/11/2026):** com a ferramenta Objeto, o móvel aparece na ponta do cursor; aperte **Tab** para girá-lo de
90° em 90° (**Shift+Tab** volta) e clique onde quiser. O **Ângulo** do painel mostra o giro.

**Esticar pela planta (desde 20/11/2026):** selecione o móvel; no meio de cada lado aparece um **ponto quente**. Clique nele, leve o mouse e
clique de novo (ou digite a distância): a medida daquele lado muda e o lado de lá fica parado. O móvel é **refeito pelas medidas**
(nunca esticado), dentro da faixa de cada campo. Vale para: **Banheiro** (box com chuveiro, banheira e lavatório com gabinete; a bacia
sanitária não), **Cozinha** (todos), **Jantar** (só a mesa; a redonda, pelo diâmetro), **Quarto** (todos: a cama pelo comprimento) e
**Sala** (todos; no sofá em L, a frente estica o comprimento do L). O paisagismo continua pelas Definições.

**Para mudar um móvel que já está na planta:**

1. Selecione o móvel e abra as **Definições** (Ctrl+T, ou o botão da Infobox).
2. Em **Definições Personalizadas**, mude o que quiser e clique em **OK**. O móvel é refeito no lugar. Com vários móveis do mesmo tipo
   selecionados, o campo mudado vale para todos, e cada um guarda os outros valores dele.

O que se muda em cada um:

| Móvel | Definições Personalizadas |
|---|---|
| **Cama** | largura e comprimento do colchão, altura do colchão, cabeceira (sim ou não) e a altura dela, travesseiros (1 a 3), madeira, cor da colcha |
| **Guarda-roupa** | **Forma**: **Reto**, **Em L (de canto)** ou **Em U (closet)**; no L e no U, o **Comprimento das laterais** (e, no L, o **Lado do L**: à direita ou à esquerda), com o módulo de canto fechado e as portas viradas para dentro do quarto; largura, altura, profundidade, **Portas** de abrir ou de correr, **Número de portas** (de abrir, 1 a 8, em pares com a dobradiça do lado de fora; de correr, 2 a 4 folhas em dois trilhos), **Gavetas** embaixo e **Maleiro** em cima (na de abrir), **Abertura das portas na planta** (a folha a 90° e o arco), madeira, **Puxador** (cromado, preto ou sem: a cava) |
| **Sofá** | **Forma** (reto, com chaise ou de canto, em L), lugares (2 a 5), largura, profundidade, **Comprimento do L** e **Lado do L** (à direita ou à esquerda), altura, altura do assento, braços, cor do tecido, madeira dos pés |
| **Poltrona** | largura, profundidade, altura, altura do assento, braços, cor do tecido, madeira dos pés |
| **Cadeira** | largura, profundidade, altura, altura do assento, assento estofado, madeira, cor do estofado |
| **Bacia sanitária** | modelo (com caixa acoplada, com válvula de descarga ou suspensa, com a caixa embutida na parede), largura, profundidade, altura do assento, altura da caixa, barras de apoio (a lateral e a do fundo, de 0,80 m, a 0,75 m do piso; confira a posição na NBR 9050 do seu caso) e o lado da barra lateral |
| **Lavatório** | largura, profundidade, altura, gabinete (sim ou não), tampo (granito preto, mármore branco, inox, laca branca), madeira do gabinete. A cuba de embutir é de verdade (desde 04/12/2026): o tampo furado, a borda de louça e a bacia descendo 15 cm, com a válvula no fundo |
| **Box com chuveiro** | largura, profundidade, altura do vidro; **Vidro**: na frente, na frente e no lado esquerdo, ou na frente e no lado direito (de quem olha o box de frente); **Chuveiro na parede**: do fundo (de frente para o vidro), da esquerda ou da direita, com o braço e a ducha na planta; **Altura do chuveiro** |
| **Banheira** | largura, profundidade, altura |
| **Pia de cozinha** | **Modelo**: encostada na parede ou **Ilha**; largura, profundidade (até 1,40 m), altura, **Balcão para banquetas** (na ilha: o tampo avança atrás do gabinete), cubas (0, 1 ou 2; com 0, só a bancada), **Cooktop** (sem, 4 ou 5 bocas, no tampo), **Posição do cooktop** (na ponta direita, na ponta esquerda ou no meio; as cubas vão para o maior trecho livre), **Frontão** (sem, no fundo, no fundo e numa lateral ou nas duas, na pedra do tampo, só na encostada na parede) e a **Altura do frontão**, gabinete, **Frente** e **Fundo do gabinete** (portas, painel liso ou aberto, com a prateleira: a ilha com portas dos dois lados), **Puxador** (sem, cava, cromado, preto, perfil de alumínio), **Tampo descendo nas laterais** (do lado esquerdo, do direito ou dos dois, até o piso, na espessura do tampo), tampo, madeira do gabinete |
| **Armário aéreo** | largura, altura, profundidade, **Altura do fundo do armário** (do piso), **Portas** de abrir, basculantes (abrem para cima), de correr ou sem portas (nicho), **Número de portas**, **Portas de** madeira, vidro com moldura ou laca branca, **Puxador** (sem, cava, cromado, preto, perfil de alumínio; embaixo da porta), prateleiras, madeira. Na planta, tracejado (acima do plano de corte) |
| **Fogão** | 4, 5 ou 6 bocas, largura, profundidade, altura, acabamento (inox, branco, preto) |
| **Geladeira** | largura, profundidade, altura, duplex (congelador em cima), acabamento |
| **Churrasqueira** (pasta **Área gourmet**, desde 04/12/2026) | **Modelo**: **de alvenaria** (a base até o piso, com o nicho da lenha) ou **suspensa** (presa na parede, sem a base); **Abertura lateral (chaminé em balanço)**: a boca abre também no lado esquerdo, no direito ou **dos dois lados**, sem o pilar do canto, e o corpo de cima fica em balanço sobre ela (é a churrasqueira **flutuante**); **Forro do braseiro** (tijolo refratário, granito preto, ou granito com o fundo refratário: com granito, a moldura de granito embaixo da testeira); largura, profundidade, **Altura do braseiro** (do piso), **Altura da boca**, **Coifa** (em tronco de pirâmide ou reta) e a altura dela, **Parte de cima** (com chaminé, ou **fechada reta até o topo**, sem chaminé: o corpo inteiro sobe), **Parte de baixo** (aberta: o nicho, ou livre na suspensa; **fechada até o piso**, ou fechada **com a portinhola** da lenha), **Topo da chaminé ou do fechamento** (do piso: leve até o forro ou acima do telhado), **Revestimento** (tijolo aparente, reboco pintado, pedra, concreto aparente, porcelanato amadeirado, porcelanato branco tipo mármore, granito preto), **Grelha**, **Bancada ao lado** (sem, à esquerda, à direita ou dos dois lados) com a largura de cada uma e o tampo. O braseiro vem forrado de tijolo refratário. Na planta: o contorno, o braseiro, a grelha, e a coifa e a chaminé tracejadas (acima do corte) |
| **Mesa** | retangular ou redonda, largura (o diâmetro na redonda), profundidade, altura, cadeiras (0 a 10, em volta e viradas para a mesa), tampo de madeira, vidro ou laca branca, madeira, cor do estofado das cadeiras |

As madeiras são as mesmas das portas e janelas, cada uma com o seu veio (veja **Madeiras** no Editor de Portas e Janelas). No arquivo
do projeto vão **só as medidas**: o desenho é refeito ao abrir, e o arquivo continua leve. **Pegar o móvel** (desde 18/11/2026): ele se seleciona na planta, no corte, na fachada e no 3D, e o osnap
pega os cantos, os meios das arestas, o centro dos círculos e as arestas de cada peça do desenho dele. Diferença do Archicad: os móveis são
desenhos do ARKITETUS (nenhum modelo de fora) e não têm pontos quentes para esticar; as medidas se digitam.


**Novos em 30/11/2026:** na pasta **Quarto**, o **Guarda-roupa de canto (em L)** e o **Guarda-roupa em U (closet)**. Passo a passo: no Gestor da
Biblioteca, pasta **Quarto**, escolha um deles e **Colocar no projeto**; nas **Definições Personalizadas**, a **Forma** (Reto, Em L, Em U), o
**Comprimento das laterais** e o **Lado do L**; clique na planta no canto de baixo à esquerda do conjunto (o **Tab** gira 90° antes do clique). O
ponto quente da frente estica as laterais. No **U** (desde 04/12/2026), cada ponta tem o seu ponto quente: puxe a da esquerda ou a da direita, e a outra fica (nas Definições, **Comprimento da lateral esquerda (U)**; vazio = a mesma da direita). Qualquer guarda-roupa vira L ou U pela Forma, e volta. No canto, o módulo fica fechado (o X na
planta), e a folha encostada nele tem a dobradiça do lado de fora, para as portas das duas paredes não baterem.

**Novos em 19/11/2026:** na pasta **Quarto**, quatro **guarda-roupas** (de 2 e de 4 portas de abrir, este com gavetas, e de 2 e de 3
portas de correr), todos configuráveis; na pasta **Cozinha**, a **Ilha de cozinha com cuba e cooktop** (é a Pia de cozinha com o Modelo
**Ilha**: qualquer pia vira ilha, e a ilha vira pia, nas Definições Personalizadas, como os objetos paramétricos do Archicad). No **Box com
chuveiro**, o vidro e a parede do chuveiro se escolhem: com o vidro virado para o banheiro, o chuveiro pode ficar na parede do lado, e
não mais na parede da janela.

**Para pôr uma ilha em frente à pia:**
1. No Gestor da Biblioteca, em **Mobiliário ▸ Cozinha**, clique em **Ilha de cozinha com cuba e cooktop** e em **Colocar no projeto**.
2. Em **Definições Personalizadas**, ajuste a largura, a profundidade, o **Balcão para banquetas** (0 tira o balcão), as **Cubas** (0
   deixa só a bancada) e o **Cooktop**.
3. Clique na planta. A frente da ilha (as portas do gabinete) fica embaixo na planta; o balcão, em cima. Gire com o **Ângulo** ou
   **Rotacionar** (R).

**Para trocar o lado do chuveiro no box:** selecione o box, abra as **Definições** e, em **Definições Personalizadas**, escolha o
**Vidro** (na frente; na frente e no lado esquerdo; na frente e no lado direito) e o **Chuveiro na parede** (do fundo, da esquerda ou
da direita). O lado é o de quem olha o box de frente, pelo vidro.

**Espelhar um móvel** (corrigido em 19/11/2026): o móvel espelhado cai no reflexo exato do original pelo eixo, com a caixa da bacia, a
torneira e o chuveiro do lado certo, na planta, no 3D, no corte e no DXF. Valia o mesmo erro para todo objeto da biblioteca (e para o
pilar girado e o bloco de 3 estacas): todos ficaram certos.


**Novos em 19/11/2026 (2ª lista):** na pasta **Cozinha**, quatro **armários aéreos** (de 2 portas de abrir, basculante, com portas de vidro
e de portas de correr); na **Pia de cozinha** (e na ilha), a **Frente** e o **Fundo do gabinete** (portas, painel liso ou aberto), o
**Puxador** e o **Tampo descendo nas laterais**. **Todo móvel nasce na layer Mobiliário** (o paramétrico e o objeto com modelo 3D; o
bloco 2D do AutoCAD continua no Desenho 2D); no projeto de antes, a layer é criada ao abrir e os móveis que estavam no Desenho 2D vão
para ela. Em **Layers**, na lista de onde cada tipo nasce, a linha **Mobiliário** muda isso.

**Para pôr um armário na parede:**
1. No Gestor da Biblioteca, em **Mobiliário ▸ Cozinha**, clique no armário aéreo e em **Colocar no projeto**.
2. Em **Definições Personalizadas**, ajuste as medidas, a **Altura do fundo do armário** (1,50 m é o padrão; o basculante, 1,80 m), as
   **Portas**, o **Puxador** e o acabamento das portas.
3. Clique na planta com a frente do armário virada para o ambiente (o fundo, em cima na planta, encosta na parede). Na planta ele sai
   tracejado, com as diagonais; no 3D, no corte e na fachada, na altura certa.

### Paisagismo: árvores, palmeiras, arbustos e cerca viva (só 2D)

Desde 19/11/2026, o Gestor da Biblioteca tem a biblioteca **Paisagismo**, que vem com o programa, ao lado do Mobiliário. São peças
desenhadas aqui, paramétricas como os móveis, **só em 2D**: aparecem na **planta**, na **fachada** e no **corte**, e saem iguais na
prancha, no PDF e no SVG (vetoriais, nítidas em qualquer escala). **No 3D não aparecem**, e no arquivo do projeto vão só os valores de
cada peça (poucos bytes; o desenho é refeito ao abrir).

Os itens prontos, em pastas:
- **Árvores**: de copa arredondada, com os galhos à mostra, de copa em tufos, a pequena ornamental e o **cipreste**;
- **Palmeiras**: a palmeira, a pequena (tipo areca), o **coqueiro** (o estipe curvo, as palmas caídas) e a **bananeira** (as folhas largas);
- **Arbustos e forrações**: o arbusto, o florido, a forração, a grama ornamental e a **cerca viva** (no comprimento que quiser).

As pessoas e os carros saíram da biblioteca em 30/11/2026 (pedido do usuário); os que já estavam num projeto continuam desenhados.

**Duas escolhas em cada peça** (nas Definições Personalizadas):
- **Desenho**: **À mão** (a copa em nuvem, o traço solto, como o croqui de um paisagista) ou **Geométrico** (círculos e retas limpos, de
  traço uniforme);
- **Cor**: **Colorido** (as cores, a luz e a sombra no chão) ou **Preto e branco** (só o traço, para o projeto legal).

**Para colocar uma peça:**
1. Abra o **Gestor da Biblioteca** e, em **Bibliotecas no Projeto**, dê **duplo clique** em **Paisagismo** (ou, na ferramenta **Objeto**,
   escolha a peça no grupo **Paisagismo** da lista).
2. Clique na peça e em **Colocar no projeto**.
3. Em **Definições Personalizadas**, escolha o **Modelo**, o **Desenho**, a **Cor**, as medidas, a cor da copa (da roupa, do carro) e a
   **Variação** (cada número muda o sorteio do desenho: duas peças iguais não saem idênticas).
4. Clique na planta: o ponto clicado é o **centro** (o tronco, a pessoa, o meio do carro). Gire com o **Ângulo** ou **Rotacionar** (R): o
   carro e a cerca viva correm ao longo do ângulo.

**Para mudar o estilo de muitas de uma vez:** selecione as peças (ou todas, com a Seleção Rápida), abra as **Definições**, troque o
**Desenho** ou a **Cor** e clique em **OK**: cada peça guarda o tamanho e a variação dela.

**Na fachada e no corte** sai a **silhueta** de frente, de pé no lugar da peça e na altura dela, com o mesmo desenho e a mesma cor. Ela
tapa o que está atrás (a árvore na frente da casa esconde as linhas da parede) e é tapada pelo que está na frente (a árvore atrás do
muro mostra só a copa por cima dele). O **carro** e a **cerca viva** aparecem **de lado** quando correm ao longo da vista e **de frente**
quando apontam para quem olha. No corte, só aparece a peça que está dentro da profundidade do corte.

As peças nascem na layer **Paisagismo**. Diferença do Archicad: lá a vegetação e as pessoas são objetos GDL com o símbolo 2D e o modelo
3D; aqui elas são só desenho (pedido do usuário: o 3D fica limpo e o arquivo leve), e a fachada é desenhada pelo programa, não a projeção
de um modelo.

### O croqui do AutoCAD vira a planta

Desenhe o croqui no AutoCAD (ou no ZWCAD) com as layers abaixo, salve em DWG ou DXF, e o ARKITETUS desenha a planta sozinho no pavimento
aberto. O desenho pode estar em metros, centímetros ou milímetros: a unidade sai da distância entre as faces das paredes.

| Layer | O que desenhar | O que vira |
|---|---|---|
| **PAREDE15**, **PAREDE20** | as **duas faces** de cada parede (linhas ou polilinhas paralelas), a 15 ou 20 cm uma da outra | paredes **Básicas** (uma trama) de 15 e 20 cm. A parede desenhada com outra espessura entra com a medida do desenho, e o aviso diz qual |
| **PORTA** | depois de abrir o vão com o **TRIM** nas duas faces, uma linha no vão, com a **largura da porta** | 80 e 90 cm: a porta de madeira; 100 cm: a de correr de 1 folha com 1,00 m; maior: a de correr de vidro de 2 folhas. A porta abre para o ambiente com menos portas (o quarto, o banho), com a dobradiça do lado do canto |
| **JANELA** | as **duas linhas que atravessam a parede** (as pontas da janela) e **uma linha no eixo** ligando as duas; as faces da parede continuam inteiras | a janela de correr (de 4 folhas a partir de 2,00 m) com 1,20 × peitoril de 1,10; no banheiro, a maxim-ar (0,60 de altura, peitoril 1,50) |
| **TXT_AMBIENTE** | o **nome** de cada ambiente, dentro dele | uma **Zona** com o nome e um **piso** (laje) por ambiente. Dois nomes no mesmo ambiente (a sala com a cozinha) dividem a zona; o piso fica um só |
| **LINHA_PISO** | as **linhas que fecham o lado aberto** de um ambiente sem parede (a garagem, a varanda, a área de serviço) | o lado que falta do contorno; a linha não fica no desenho |
| **PISO** (ou LINHA_PISO) | uma **polilinha fechada** contornando o piso inteiro do ambiente aberto | o **contorno exato** do piso e da zona (ganha das paredes) |
| **TERRENO** | o contorno do terreno (polilinha fechada ou linhas que fecham) | o **Lote (Limite do Terreno)** |

Passo a passo:
1. Abra o pavimento em que a planta vai entrar (por exemplo o **0. Pav. Térreo**).
2. **Arquivo ▸ Importar…**, escolha o arquivo e marque **Croqui → planta**. Clique em **Importar**.
3. A planta aparece enquadrada na tela; o aviso conta as paredes, as portas, as janelas, as zonas, os pisos e o lote, e diz o que não
   entendeu (uma linha de porta fora de uma parede, um nome fora de um ambiente fechado).
4. Tudo entra como **um passo só**: o **Ctrl+Z** desfaz a importação inteira. Depois, cada elemento se edita como qualquer outro (o tipo de
   porta ou janela, as alturas, o nome da zona).

### Importar: um só lugar para todos os arquivos

**Arquivo ▸ Importar…** aceita **DXF, DWG, OBJ, STL, GLB, glTF e SKP**. Escolha o arquivo e o programa pergunta o destino, conforme o tipo:

| Arquivo | Destinos |
|---|---|
| **DXF, DWG** | **Blocos na biblioteca**, **Numa folha de trabalho nova** (de referência) ou **Como um projeto novo** |
| **OBJ, STL, GLB, glTF** | **Objeto da biblioteca** (o símbolo da planta sai da vista de cima) ou **No SKETCH** (para modelar em cima) |
| **SKP** | **No SKETCH** |

Depois de importar para a biblioteca, a ferramenta Objeto já fica pronta: é só clicar na planta. O **Abrir** continua abrindo projetos e desenhos do AutoCAD como sempre.

**O projeto sempre o menor possível** (17/12/2026, como o PURGE do AutoCAD, sozinho): o DWG traz as definições de todos os blocos dele, mesmo
os que o desenho não usa. Ao **Salvar**, o arquivo `.ark` leva só os blocos que ainda estão no desenho (os apagados e os que nunca foram
usados ficam de fora; os da biblioteca, as portas e janelas e o mobiliário ficam sempre). Um projeto antigo diminui ao abrir e salvar de novo.

### Bloco: a sua biblioteca do AutoCAD dentro do projeto

A ferramenta **Objeto** (<kbd>⇧B</kbd>, no grupo *Modelagem*) insere na planta os blocos de mobiliário que
você tem no AutoCAD — sem perder a biblioteca de anos.

1. **Arquivo ▸ Importar…** (destino *Blocos na biblioteca*), ou **Importar Blocos a partir de DXF/DWG…** no Gestor da Biblioteca, lê o arquivo e guarda o desenho na biblioteca:
   - o arquivo que **define blocos** (o normal numa biblioteca de mobiliário) traz cada bloco com o nome dele;
   - o arquivo em que o móvel foi **desenhado solto** (sem virar bloco no CAD) entra inteiro, com o nome do
     arquivo. É o caso mais comum de quem desenha o móvel e salva em DXF;
   - os **blocos internos do CAD** — `_DotSmall`, `_Oblique`, `*Model_Space` e parentes, que todo arquivo
     traz para pontas de cota e estilos de ponto — ficam de fora.
   - os **blocos dinâmicos** entram com **todos os estados de visibilidade**, com os nomes do AutoCAD — no
     painel do bloco inserido, a lista **Estado de visibilidade** troca o estado (veja *Abrir um desenho do
     AutoCAD*).
   O aviso diz o **tamanho** de cada bloco que entrou. O arquivo feito em **metros** e marcado como milímetro
   é reconhecido pela altura dos textos e entra em tamanho real; se o arquivo não tiver texto e o bloco vier
   em 1 × 1 mm, ponha **1000** em *Escala* ao inserir, ou salve o DXF em mm. O DWG também entra.
2. Escolha o bloco na lista, ajuste **Escala**, **Ângulo** e **Espelhar**, e **clique na planta**: ele
   acompanha o mouse em azul e fica no clique.
3. O bloco inserido é **um objeto só**: seleciona com um clique, **move, copia, rotaciona e espelha** como
   qualquer desenho 2D, e é apagado com **Del**. Para mexer nas linhas dele, selecione e clique em
   **Explodir** — aí ele vira linhas, arcos, tramas e textos soltos.

**Onde o bloco fica guardado (as duas prateleiras):**

- **Neste computador** — todo bloco importado fica no navegador e aparece na lista de **todos os próximos
  projetos**, na parte *Guardados no computador*. É a sua biblioteca.
- **No projeto** — quando você insere o bloco, o desenho dele entra também no arquivo do projeto. Assim a
  prancha nunca depende da biblioteca da máquina: o arquivo aberto em outro computador desenha igual.

**Exportar biblioteca…** grava tudo num arquivo `.json` e **Importar biblioteca…** traz de volta — é como
levar a biblioteca para outro computador ou guardar uma cópia de segurança. Os estados dos blocos dinâmicos
vão junto.

**Na prancha:** a ferramenta Objeto funciona igual. O bloco da
biblioteca é desenhado em milímetros de verdade — um sofá tem 3.000 mm —, e na folha a medida é de papel:
com a *Escala* em 1, o bloco **maior que metade da folha** entra na **escala da planta** do projeto (1:50 =
0,02), e o pequeno (um símbolo, uma peça do selo) entra em 1:1. Para outra escala, mude a *Escala* antes de
clicar, ou no painel do bloco inserido. **Apagar** tira também as inserções da folha.

### Criar um bloco do que você desenhou

Desenhou um móvel na planta (ou trouxe um DXF e explodiu para ajustar)? Selecione as peças — desenhos 2D,
textos e tramas — e use **Arquivo ▸ Bibliotecas e Objetos ▸ Salvar Seleção como ▸ Objeto…**. O desenho entra na biblioteca e
o original fica como está, como no Archicad. O ponto de inserção é o canto de baixo à esquerda do que foi
selecionado. Dando o nome de um item que já existe, ele é **redefinido**. **Ctrl+Z** desfaz.

### Limpar a biblioteca (o "purge")

**Abrir um DWG ou DXF não enche mais a biblioteca deste computador** (desde 17/11/2026): os blocos do arquivo ficam só no projeto.
No **Arquivo ▸ Importar**, a caixa **Guardar também na biblioteca de blocos** vem desmarcada. Os blocos 2D que os arquivos abertos
antes tinham deixado na biblioteca deste computador saíram sozinhos, uma vez, ao abrir o programa (as portas, janelas e objetos salvos
ficaram).

**Limpar biblioteca…**, no Gestor da Biblioteca, abre a janela com **todos** os blocos: o nome, **onde ele está** (só neste projeto, só no
computador, ou nos dois), o tamanho, quantas peças tem e **quantas inserções** existem no projeto. Marque os que
não quer mais (ou clique em **Marcar todos**) e clique em **Apagar os marcados**; **Marcar os não usados** faz a marcação sozinho, para limpar
de uma vez o que sobrou de importações antigas (é assim que se tira o `_DotSmall` e companhia que os arquivos
de CAD antigos deixaram na lista).

Apagar tira o bloco **dos dois lugares** — do projeto e deste computador. Se ele estiver inserido, o programa
avisa quantas inserções vão junto. O **Ctrl+Z** devolve o que saiu do projeto (a biblioteca do computador não
volta pelo desfazer).

**Onde ficam guardados:** no armazenamento do próprio navegador (a chave `arkitetus:blocos`), por computador e
por navegador — é por isso que um bloco importado em outro projeto continua aparecendo num projeto novo, e por
isso ele não vai junto quando você leva o arquivo do projeto para outra máquina (para isso use
**Exportar biblioteca…**).

**Apagar** (no Gestor) tira só o bloco escolhido na lista, também dos dois lugares.

## Preparar o projeto para o cálculo estrutural

O projeto vai ao cálculo estrutural (o VigaWeb Pro, ou outro programa pelo IFC) com o que **sustenta** e com o que **só pesa**. Aqui está como dizer isso a cada elemento, conferir pela cor e exportar.

### O que é a Função Estrutural

Todo pilar, viga, laje, fundação, escada e parede tem a **Função Estrutural**, como no Archicad:

- **Elemento Estrutural**: sustenta e vai ao cálculo como estrutura. Exemplos: o pilar, a viga, a viga baldrame, o bloco, a broca, a laje de piso dos pavimentos de cima e a laje de forro.
- **Elemento Não-Estrutural**: não sustenta. Exemplos: a parede de vedação, a sanca de gesso, o brise e o contrapiso (a laje de piso no chão).

O que não sustenta pode **pesar**: a parede de vedação e o telhado não são estrutura, mas o peso deles vai às vigas e às lajes. Já o contrapiso e a sanca ficam fora do cálculo.

**Para mudar:**

1. Selecione o elemento (ou vários).
2. Abra as **Definições** e a seção **Classificação e Propriedades**.
3. Em **Função Estrutural**, escolha **Automática**, **Elemento Estrutural** ou **Elemento Não-Estrutural**.
4. Na parede e no telhado, a caixa **Contar o peso no cálculo estrutural** diz se o peso deles vai ao cálculo.
5. **OK**. O **Ctrl+Z** volta.

> [!IMPORTANTE]
> Elemento marcado errado leva carga errada ao cálculo, tanto no IFC quanto no arquivo do VigaWeb Pro. Confira pela cor antes de exportar.

### O que a Automática decide sozinha

Com **Automática** (o padrão), o programa decide pelo tipo do elemento. Ao lado, ele mostra o resultado, por exemplo *Automática: Elemento Não-Estrutural (contrapiso)*.

| Elemento | A Automática |
|---|---|
| Pilar, viga, viga baldrame, bloco, broca, escada | Elemento Estrutural |
| Viga ou pilar com perfil de sanca, moldura ou brise | Elemento Não-Estrutural (fora do cálculo) |
| Laje de piso no pavimento térreo (o mais baixo, sem contar a Fundação) | Elemento Não-Estrutural: contrapiso (fora do cálculo) |
| Laje de piso dos outros pavimentos e laje de forro | Elemento Estrutural |
| Parede | Não-Estrutural, mas o peso conta; classificada como *EST.PAR Parede estrutural*, Elemento Estrutural |
| Telhado | Não é estrutura, mas o peso conta |
| Pilar, viga ou laje classificados fora dos *Elementos estruturais* | Elemento Não-Estrutural |

**Quando mudar à mão:** a viga só decorativa (Não-Estrutural), o pilar só de enfeite (Não-Estrutural) e, no terreno em desnível, a laje de um pavimento de cima que também está apoiada no chão (Não-Estrutural: é contrapiso). A escolha feita à mão sempre vence a Automática.

### Conferir pela cor

1. Na barra de baixo, em **Sobreposição**, escolha **Função Estrutural (conferir pela cor)**.
2. Na planta, o que sustenta fica **vermelho**, o que só pesa fica **azul** e o que fica fora do cálculo fica **cinza**.
3. Abra o **3D**: ele sai pintado nas mesmas cores, e dá para ver de uma vez o pilar, a viga ou a laje marcados errado.
4. Para voltar ao desenho de sempre, escolha **Sem sobreposição**.

> [!DICA]
> O critério **Função Estrutural** também está no editor de regras da Sobreposição Gráfica (*Opções ▸ Sobreposição Gráfica…*), para criar as suas próprias cores.

### O tijolo, o reboco e o peso da cobertura

O peso de cada parede depende do **bloco** e do **reboco** (NBR 6120). Nas **Definições** da parede, escolha o **Tijolo** (o tipo, em pé ou deitado). O que sobra da espessura da parede é o reboco, metade de cada lado. Na parede composta, o bloco é a camada de alvenaria. Sem tijolo escolhido, o peso vai em branco, para ser informado no VigaWeb Pro, e o programa não chuta um valor.

O peso do telhado fica nas **Definições** dele, em **Peso da cobertura (kN/m²)**, por metro quadrado em planta e com a estrutura do telhado. Vazio, vale o da telha pela NBR 6120 (Tabela 6):

| Telha | Peso (kN/m²) |
|---|---|
| Cerâmica | 0,85 (a germânica e a colonial; as demais, 0,70) |
| Fibrocimento | 0,40 |
| Metálica | 0,30 |
| Concreto, shingle, vidro | a norma não traz: informe o peso |

A carga variável do telhado (0,25 a 0,50 kN/m²) não entra aqui: o VigaWeb Pro a soma.

### Exportar para o VigaWeb Pro

1. **Arquivo ▸ Exportar ▸ Para VigaWeb Pro…**
2. A janela mostra **o que vai**, com as quantidades: pilares, vigas baldrame, vigas, lajes, paredes e coberturas (o peso), fundações e escadas.
3. Mostra também **o que fica de fora** e por quê. Por exemplo: "11 × Laje: contrapiso".
4. Em **Para conferir** estão os problemas encontrados, cada um com o botão **Selecionar**, que mostra o elemento na planta. Os problemas são:
   - viga ou parede com menos de 10 cm (um resto de desenho: fica de fora);
   - ponta de viga que não chega a um pilar nem a outra viga;
   - parede sem viga embaixo;
   - laje com menos de dois lados sobre viga;
   - pilar sem fundação nem outro pilar embaixo;
   - fundação sem pilar;
   - parede com espessura que não combina com o bloco;
   - telhado sem o peso da telha;
   - dois elementos iguais no mesmo lugar.
5. As caixas **Levar as fundações**, **Levar o peso das paredes** e **Levar o peso da cobertura** já vêm marcadas. Com as fundações, o VigaWeb Pro pode conferir se o bloco e as estacas desenhados aguentam a carga, ou dimensionar tudo de novo.
6. **Salvar .vigaweb**. Os avisos não impedem a exportação.

> [!NOTA]
> O que não está no desenho se lança no VigaWeb Pro: a carga do **reservatório**, as cargas de uso, o vento e as demais cargas.

Os nomes das peças são os mesmos dos quantitativos (P1, V1, VB1, L1, B1, BR1), para achar a mesma viga nos dois programas.

### Exportar em IFC para o cálculo

Para outro programa de cálculo, use o IFC:

1. **Arquivo ▸ Exportar ▸ O modelo em IFC (IFC4 / IFC2x3)…**
2. Em **Elementos**, escolha **Só a estrutura e as cargas (para o cálculo)**. Vai o mesmo que o Para VigaWeb Pro leva; as portas e as janelas ficam só como o vão na parede.
3. **Salvar**.

Em qualquer das opções, cada elemento sai com o **LoadBearing** pela Função Estrutural. O contrapiso sai como laje de base (*BASESLAB*) e a sanca como revestimento (*IfcCovering*). O nome da peça é o mesmo dos quantitativos, e o sistema da laje fica no tipo dela (por exemplo, "Treliçada H12 (EPS)"). Tudo isso vai num conjunto de propriedades próprio, o **ARKITETUS_Calculo** (a função, o peso, o bloco e o reboco, o sistema da laje).

**Qual usar:** o **Para VigaWeb Pro** para o VigaWeb Pro; o **IFC** para qualquer outro programa.

## Sobre o programa

Quem faz o ARKITETUS, a versão e o contato.

### Sobre o ARKITETUS

Projeto arquitetônico: planta, cortes, elevações, 3D, quantitativos e as pranchas para a prefeitura.

| Informação | ARKITETUS |
|---|---|
| **Versão** | 1.3 |
| **Criado em** | 11 de setembro de 2026 |
| **Criador** | Anisio Goulart, Engenheiro Civil |
| **E-mail** | contato@arkitetus.com.br |
| **Site** | https://www.arkitetus.com.br |

**♥ Apoiar o ARKITETUS:** o ARKITETUS é gratuito. Se ele ajuda no seu trabalho, uma doação mantém o desenvolvimento: https://www.arkitetus.com.br/doar

As mesmas informações estão no programa, em **Ajuda ▸ Sobre o ARKITETUS**.
