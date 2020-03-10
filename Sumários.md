Semana 2 - Aula 1 e 2 - 2/Mar/2020
====================================
- Apresentação da disciplina
- Regras de Avaliação
- Bibliografia recomendada
- Página do Moodle

- Evolução histórica da plataforma .Net e comparação com a plataforma Java

Comandos básicos da ferramenta de controlo de versões git:

> git init  
> git remote add origin https://github.com/isel-leic-ave/ave-2018-19-sem2-i41n.git  
> git pull origin master # copiar remote para local  
> git add . --all  
> git commit -m "Aula 01"  
> git push -u origin master # copiar local para remote  


- Arquitetura da Common Language Infrastructure (CLI)
  - Código _managed_ vs. código _unmanaged_
  - Metadata
  - Ambiente virtual de execução
  - Representação intermédia
  - Sistema de tipos comum
- Requisitos das plataformas de desenvolvimento e execução modernas
  - Portabilidade
  - Interoperabilidade entre linguagens
  - Serviços (_Garbage collection_, Serialização, segurança)
  - Funcionalidade (bibliotecas)
- _Assembly_ como unidade de distribuição; constituição dum _assembly_ e seu processamento 
- Metadata; namespace `System.Reflection`
- Exemplo: classes `Point` e `TestPoint`; ferramentas de compilação; visualização da metadata usando a ferramenta `ildasm`
- Análise do CIL presente em assemblies e módulos usando a ferramenta ILDASM (exemplo: `Point.dll` e `TestPoint.dll`)

**Exercícios**
- Instalar Visual Studio/Rider/MonoDevelop - Exercício 1 (ver Wiki)

Leitura:

- [Ecma-335 - Ecma International](https://www.ecma-international.org/publications/files/ECMA-ST/ECMA-335.pdf)
- Essential .NET: Cap. 4 (metadata)
- CLR via C#: Caps. 1 e 2

Semana 2 - Aula 3 - 3/Mar/2020
====================================

- Exemplo: classes `Point` e `TestPoint`; ferramentas de compilação; visualização da metadata usando a ferramenta `ildasm`
- Constituição das tabelas de metadata; três tipos de tabelas: _definition_, _reference_, e _manifest tables_
- Assemblies, manifestos e Módulos
- Processamento de CIL (_Common Intermediate Language_)
  - Arquitetura (concetual) baseada em stack
  - Estado de execução
    - argumentos (tabela Args) e variáveis locais (tabela Locs)
    - stack de avaliação

Leitura:

- Essential .NET: Cap. 4 (metadata)
- CLR via C#: Caps. 1 e 2

Semana 3 - Aula 4 e 5 - 9/Mar/2020
====================================

- Análise do CIL presente em assemblies e módulos usando a ferramenta ILDASM
- Processamento de CIL (Common Intermediate Language)
  - Ex: efetuar as operações 10+20-5 em CIL
- Diretiva IL `.maxstack`
  - URL: [why-is-the-maxstack-directive-optional-in-msil-code](https://stackoverflow.com/questions/9846022/why-is-the-maxstack-directive-optional-in-msil-code)
- Estudo de construções básicas da linguagem IL (programas `Branches.il`, `Loops.il`, `Methods.il`)
- Interoperabilidade entre linguagens; exemplo envolvendo as linguagens C++/CLI, C# e VB.Net
  - importância da representação intermédia, metadata, CTS (Common Type System) e dos compiladores .Net
- _Safe code_, _Verifier_ e ferramenta `PEVerify.exe`
  - Alteração de código CIL de assembly adicionando um inteiro ao stack de modo a que o stack fique inválido; assemblagem de ficheiros CIL usando `ilasm`

Leitura:
    
Essential .NET: Cap. 4 (metadata)
CLR via C#: Caps. 1 e 2

**Exercícios**
- Resolver Exercício 2 (ver Wiki)

Semana 3 - Aula 6 - 10/Mar/2020
====================================

- Loader (slide 37 de `ave-01-CLI.pdf`)
- Compilação _Just-In-Time_ (slide 32 de `ave-01-CLI.pdf`)
- Modelos _unmanaged_ vs._managed_
  - Cenário 1: usando bibliotecas de ligação estáticas (lib) em C++
  - Cenário 2: usando bibliotecas de ligação dinâmica (dll) em C++
  - Cenário 3: modelo _managed_ em C#
  - Discussão dos problemas de compatibilidade binária existente nos Cenários 1 e 2
- Introdução ao estudo do _Common Type System_ (CTS)
  - Distinção entre tipos valor vs, tipos referência e valor vs. instância
- **T.P.C.** - Resolver exercícios 1 a 4 no Wiki **Exercícios**

Leitura:

Essential .NET: Cap. 4 (metadata), sec. 4.1 Programming with Type
CLR via C#: Caps. 1 e 2


Semana 4 - Aula 7 e 8 - 16/Mar/2020
====================================


- 2ª Parte da aula é Prática




