# Constituição AutoBIM — plugins desktop

Vale para `AutoBIM-GEO_3D`, `AutoBIM-DRE_3D` e `AutoBIM-DRE_CAL`. A IA lê este arquivo antes de commitar.

## Versão

A versão de registro é o atributo `AppVersion` em `deploy/**/PackageContents.xml`.

No mesmo commit que muda essa versão, a IA atualiza o `<Version>` de `deploy/InstaladorGUI/*.csproj` para o mesmo número.

## Instalador (obrigatório no commit de versão)

Um commit que muda `AppVersion` só está completo quando o `.exe` correspondente existe na Release de `AutoBIM-Solutions/autobim-downloads`.

1. Gerar o instalador com `deploy/InstaladorGUI/gerar_instalador.ps1`. Esse script não abre o Civil 3D: ele zipa o bundle já compilado (a pasta `.bundle` com as DLLs) e faz `dotnet build` do projeto WinForms em .NET Framework 4.8. Precisa do .NET SDK e das referências do net48.
2. Criar a release. O git desse repositório não recebe o `.exe`.
3. Atualizar o `README.md` da pasta do produto em `autobim-downloads` com a versão, o que o instalador coloca no Civil 3D e o link da release.

| Produto | O que o .exe instala | Tag | Arquivo |
|---|---|---|---|
| GEO_3D | Geometria rodoviária, Civil 3D 2023–2027 | `GEO_3D-vX.Y.Z` | `AutoBIM-GEO_3D_Instalador_X.Y.Z.exe` |
| DRE_3D | Drenagem 3D (`DrenagemQTD`), Civil 3D 2023–2027 | `DRE_3D-vX.Y.Z` | `AutoBIM-DRE_3D_Instalador_X.Y.Z.exe` |
| DRE_CAL | Pré-dimensionamento de drenagem, Civil 3D 2026 | `DRE_CAL-vX.Y.Z` | `AutoBIM-DRE_CAL_Instalador_X.Y.Z.exe` |

Notas da release, em português: nome do produto, o que copia para o Civil 3D, anos suportados, versão e o commit de origem.

URL para a plataforma (`installer_url`):

`https://github.com/AutoBIM-Solutions/autobim-downloads/releases/download/<tag>/<arquivo>.exe`

## Quando não der para gerar o .exe

O Civil 3D entra na compilação das DLLs do plugin (`instalar_plugin.ps1` / `compilar_bundle.ps1`). Com o bundle já compilado em mãos, a IA gera e publica o `.exe` sem o Civil 3D.

Se o bundle não tiver as DLLs, ou se faltar o .NET SDK / as referências do net48, a IA para e diz que o instalador não foi publicado. Não escreve no commit, no PR ou na resposta que a release existe.

Commits que não mudam `AppVersion` não geram instalador.

## Segurança e ofuscação (padrão da organização desde 30/11/2026)

Todo `.exe` publicado leva as DLLs do plugin ofuscadas. A referência é o DRE_3D 1.20.0
(`deploy/InstaladorGUI/ofuscar.ps1`, chamado por `gerar_instalador.ps1`); os outros plugins copiam o script e trocam só os
nomes das DLLs e das pastas de runtime.

### Como ofuscar

1. Ferramenta: [Obfuscar](https://github.com/obfuscar/obfuscar) (MIT, grátis), como dotnet tool numa pasta fora do repositório:
   `dotnet tool install Obfuscar.GlobalTool --tool-path Documentos\<produto>\ferramentas\obfuscar --add-source https://api.nuget.org/v3/index.json`.
2. A ofuscação roda no `gerar_instalador.ps1`, numa **cópia** temporária do bundle, antes de zipar o payload. O bundle do
   repositório e a instalação de desenvolvimento (`instalar_plugin.ps1`) ficam sem ofuscar. Se o Obfuscar falhar, o
   instalador não é gerado. `-SemOfuscar` existe só para teste local; `.exe` sem ofuscar não é publicado.
3. Para cada runtime (R24 net48, R25 net8, R26 net10), todas as DLLs do plugin entram num projeto só do Obfuscar (as
   referências entre elas são reescritas juntas). Busca de referências: pasta do AutoCAD/Civil 3D do ano, `C3D`, `ACA` e os
   pacotes de referência do .NET daquele runtime.
4. Configuração obrigatória:

   | Variável | Valor | Por quê |
   |---|---|---|
   | `KeepPublicApi` | `false` | nada de fora usa as DLLs; o AutoCAD acha `CommandMethod` e `IExtensionApplication` por atributo |
   | `HidePrivateApi` | `true` | |
   | `RenameProperties` / `RenameEvents` / `RenameFields` | `true` | |
   | `HideStrings` | `true` | endereços da API, mensagens e caminhos somem do binário |
   | `SuppressIldasm` | `true` | |
   | `ReuseNames` | `true` | |
   | `LogFile` | `$(OutPath)\Mapping.txt` | mapa nome original → ofuscado |

   Em cada `<Module>`: `<SkipType name="*" typeinherits="System.Enum" skipFields="true" />`.
5. O `Mapping.txt` de cada runtime é **privado**: vai para `Documentos\<produto>\distribuir\mapas\<versão>\R2x_Mapping.txt`,
   nunca para o git nem para a release. Serve para ler a pilha de erro que um cliente mandar.
6. Antes de publicar, conferir a DLL ofuscada: os comandos continuam registrados, os nomes dos enums continuam, e não aparecem
   em texto claro os endereços do servidor, o nome do arquivo de token nem caminhos da máquina.

### Regras do código para continuar funcionando ofuscado

- Nome que vai gravado (XData, preferências, JSON escrito à mão, PSet) usa valor de **enum** ou string literal, nunca
  `nameof` / `GetType().Name` de um tipo do próprio plugin.
- Reflexão por nome só para APIs da Autodesk e do .NET, nunca para membros do próprio plugin.
- Serializador automático (System.Text.Json, XmlSerializer, DataContract) sobre tipos do plugin exige `[JsonPropertyName]` /
  `[DataMember(Name=...)]` explícito ou `SkipType` daquele tipo.
- Texto que não pode aparecer no binário (URL da API, nome de arquivo de token, chave) é `static readonly`, nunca `const`:
  `const` fica no metadado e o Obfuscar não esconde.

### Build Release sem rastros

`src/Directory.Build.props` em todo plugin:

```xml
<Project>
  <PropertyGroup Condition="'$(Configuration)' == 'Release'">
    <DebugType>none</DebugType>
    <DebugSymbols>false</DebugSymbols>
    <Deterministic>true</Deterministic>
    <PathMap>$(MSBuildThisFileDirectory)=src/</PathMap>
  </PropertyGroup>
</Project>
```

Nada de `.pdb` nem de `.xml` de documentação no bundle publicado (o `gerar_instalador.ps1` apaga, menos o `PackageContents.xml`).

### Licença

- A liberação do plugin depende da resposta do servidor **assinada** (RSA 2048, PKCS#1 v1.5, SHA-256), conferida com a chave
  pública embutida no plugin: produto, MAC da máquina, `nonce` novo a cada consulta e validade curta. Um "200" sem assinatura
  válida não libera depois da transição (`ExigirAssinatura = true`).
- A chave **privada** nunca entra em repositório, release, chat ou e-mail: fica numa pasta local fora do git
  (`Documentos\<produto>\chaves_licenca`) e na variável de ambiente do servidor (`LICENSE_SIGNING_PRIVATE_KEY`).
- Mudança no servidor vai por branch + PR em `AutoBIM-Solutions/api-dynamo-python`; o plugin só passa a exigir a assinatura
  na versão publicada depois do deploy.
