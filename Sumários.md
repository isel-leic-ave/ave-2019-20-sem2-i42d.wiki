Semana 1 - Aula 1 e 2 - 28/Fev/2020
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

