# AutoBIM-DRE_3D

Drenagem 3D (`DrenagemQTD`) para Civil 3D 2023–2027. O instalador copia o bundle `DrenagemQTD` para os plugins do Civil 3D.

| Campo | Valor |
|---|---|
| Repositório | https://github.com/AutoBIM-Solutions/AutoBIM-DRE_3D |
| Versão de registro | 1.27.0 (`PackageContents.xml` AppVersion) |
| Arquivo | `AutoBIM-DRE_3D_Instalador_1.27.0.exe` |
| Tag da release | `DRE_3D-v1.27.0` |
| Release | https://github.com/AutoBIM-Solutions/autobim-downloads/releases/tag/DRE_3D-v1.27.0 |
| Commit de origem | AutoBIM-Solutions/AutoBIM-DRE_3D@052d496 (branch `main`) |

O que o instalador coloca no Civil 3D: `%APPDATA%\Autodesk\ApplicationPlugins\DrenagemQTD.bundle`, com as DLLs para 2023–2024 (R24), 2025–2026 (R25) e 2027 (R26).

1.27.0: botão Memória de cálculo no painel Quantidades: calcula os dispositivos dos layers QTD- e as peças da rede pelos métodos do DreN.A. Núcleo (canais, meio-fio, greide, bueiros, descidas, dissipadores e drenos), com critérios do projeto gravados no desenho, montantes ligados pela geometria, resultado no PropertySet DRE-AutoBIM-MC e planilha MC_(<desenho>).xlsx com as fórmulas vivas. A equação de chuva não vem pronta: é do estudo do projeto.

1.26.0: textos inteiros em qualquer tela, de notebook 1366 × 768 a 4K e com o Windows de 100 % a 200 %: as janelas medem o próprio conteúdo ao abrir e a cada troca de etapa, aba ou opção, e rolam quando a tela é baixa. Drenos modelados com arcos, cerca de 25 vezes mais rápido no teste. Tutorial com imagens novas, passo do Login e licença e Regularizar encaixes na decisão automática. Inclui a 1.25.1, que não teve release própria.

1.25.0: o Regularizar encaixes decide sozinho (quem recebe pelo tipo e pelo sentido da água lido nas cotas, transição ou entrada conforme a queda, nós com 3 ou mais dispositivos pelo encaixe por área) e os botões aproveitam os objetos já selecionados no desenho, cada um no campo do seu tipo. O instalador também tira do catálogo e do banco Main a linha de teste (LOKO) que o instalador da 1.24.1 levou por engano.

1.24.1: transição em loft feature a feature entre seções diferentes ponta a ponta (borda com borda, parede com parede, fundo com fundo), agora o padrão, cortando as pontas quando falta espaço; a entrada fica de reserva.

1.22.1: corrige os bueiros interligados (perfil e peças da cadeia voltam), o botão Criar perfis só libera após as 3 partes, e a grade das vistas segue o tamanho do alinhamento + espaçamento.

1.22.0: perfis dos bueiros podem unir tubos interligados num só alinhamento; rótulos em caixa de frase; janelas escalam melhor em telas de alto DPI.

1.21.0: reforma de interface — modo claro/escuro que acompanha o AutoCAD, tema único, botões com ação destrutiva destacada e aviso na hora em campo inválido.

1.20.1: marca de propriedade embutida nos binários (código proprietário de AutoBIM / Raiffe de Araujo Dias; prova e aviso contra cópia, engenharia reversa e uso em IA).

1.20.0: revisão de segurança — versão à vista na Ajuda e tutorial, DLLs ofuscadas e sem rastros da máquina de origem, licença conferida pela assinatura do servidor.

1.19.0: painel Início com Login e Ajuda menores e o selo verde da licença (Conta ativa / Teste: restam N dias / Adquira agora / Faça login para usar), que abre a página do Drenagem 3D no site.

URL para a plataforma (`installer_url`):

`https://github.com/AutoBIM-Solutions/autobim-downloads/releases/download/DRE_3D-v1.27.0/AutoBIM-DRE_3D_Instalador_1.27.0.exe`

O `.exe` fica na release, não nesta pasta. A constituição do produto obriga a IA a publicar esta release no commit que muda o `AppVersion`.
