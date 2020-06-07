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
- **T.P.C.** - Resolver exercícios 1 a 4 no Wiki **Exercícios**

Leitura:

Essential .NET: Cap. 4 (metadata), sec. 4.1 Programming with Type
CLR via C#: Caps. 1 e 2


Semana 4 - 16/Mar/2020
====================================
_Não houve aula (suspensão de aulas devido ao surto de COVID-19)_

Semana 4 - 17/Mar/2020
====================================
_Não houve aula (suspensão de aulas devido ao surto de COVID-19)_

Semana 5 - Aula 7 e 8 - 23/Mar/2020
====================================

- Propriedades _parameter less_, automáticas (C# 3.0) e _indexers_ (_parameter full_); análise do CIL gerado
- Introdução ao estudo do _Common Type System_ (CTS) e Reflexão
  - _Layout_ de um objecto, detalhe do cabeçalho e estrutura com informação do tipo (RTTI - _Runtime Type Information_) - ver slides 10 e 11 de `sessao_-_CTS1.pdf`
  - O tipo `System.Type`
  - método `Object::GetType` e operador `typeof`
  - Classe `Activator`
  - Métodos `IsSubclassOf` e `IsAssignableFrom`
- _Reflection Object Model_
  - `Type::GetMembers`, `MemberInfo` e `BindingFlags`
  - `PropertyInfo`, `FieldInfo`, `MethodInfo` e `ConstructorInfo`
  - _Custom Attributes_; 
    - Papel dos _custom attributes_ como forma de expressão de intenções
    - Definição de novos atributos:
      - Parâmetros de atributos
      - Persistência dos _custom attributes_ na metadata
  - Comparação entre _custom attibutes_ e anotações Java
  - Inspeção de _custom attributes_ em tempo de execução
    - `GetCustomAttribute()` e `GetCustomAttributes()`

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type, 4.2 Programming Metadata, 4.3 Special Methods, 4.4 Metadata Extensibility


**Link para Aula gravada na Zoom cloud (Disponível por 30 dias apenas):**

[https://videoconf-colibri.zoom.us/rec/share/7MEvFo7r7D9JcKPLzmXHXfIxD727eaa8hiQbr_texU1X1BjCxKZ6Vwbmxh1X3zej](https://videoconf-colibri.zoom.us/rec/share/7MEvFo7r7D9JcKPLzmXHXfIxD727eaa8hiQbr_texU1X1BjCxKZ6Vwbmxh1X3zej)

Semana 5 - Aula 9 - 24/Mar/2020
====================================

- Exemplo de utilização de _Custom Attributes_
- Aula Prática para apoio ao 1.º Trabalho

**A aula (acidentalmente) não foi gravada.**

Semana 5 - Aula 10 - 26/Mar/2020 - 17:00-18:30
====================================

- Aula Prática (de compensação) para apoio ao 1.º Trabalho


Semana 6 - Aula 11 e 12 - 30/Mar/2020
====================================
- Conclusão do estudo de _custom attributes_
  - Definição de atributos; construtores e _named parameters_ (pares chave-valor)
  - Persistência dos _custom attributes_ na metadata
  - Inspeção de _custom attributes_ em tempo de execução
    - `IsDefined()` versus `GetCustomAttribute()` e `GetCustomAttributes()`
  - Atributo `AttributeUsageAttribute`; restrição sobre o `target` e `AllowMultiple`; definição de parâmetros (diapositivos 16-22 de Reflexao.pdf aula anterior)
- Estudo do _Common Type System_ (CTS)
  - Distinção entre tipos valor vs, tipos referência e valor vs. instância
  - manipulação de tipos referência e tipos valor
- Geração de código intermédio (em tempo de execução ou não); motivação; Modelo de objectos de `System.Reflection.Emit`: `AssemblyBuilder`, `ModuleBuilder`, `TypeBuilder`, `MethodBuidler` e `ILGenerator`
  - Exercício: Gerar em IL uma classe contendo o método `Main` que imprime `"Hello World!"`
- **T.P.C.** - Resolver exercício 5, 6 e 7 no Wiki **Exercícios**

**Link para Aula gravada na Zoom cloud (Disponível por 30 dias apenas):**

[https://videoconf-colibri.zoom.us/rec/share/wuVQAYD02ltIUI2W-nHdAu0tGpvAeaa80SUdrvcOnkyhW_BZV4eM54vr83KBvfQe?startTime=1585557330000](https://videoconf-colibri.zoom.us/rec/share/wuVQAYD02ltIUI2W-nHdAu0tGpvAeaa80SUdrvcOnkyhW_BZV4eM54vr83KBvfQe?startTime=1585557330000)

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type, 4.2 Programming Metadata, 4.3 Special Methods, 4.4 Metadata Extensibility
- MSDN (`System.Reflection.Emit`)

Semana 6 - Aula 13 - 31/Mar/2020
====================================

- Aula Prática para apoio ao 1.º Trabalho


Semana 6 - Aula 14 - 2/Abr/2020 - 17:00-18:30
====================================

- Aula Prática (de compensação) para apoio ao 1.º Trabalho


Semana 7 - Aula 15 - 14/Abr/2020
====================================

- Conclusão da aula anterior
  - Modelo de objectos de `System.Reflection.Emit`: `AssemblyBuilder`, `ModuleBuilder`, `TypeBuilder`, `MethodBuidler` e `ILGenerator`
- Exemplos de emissão de método `Main`; 
- _box_ e _unbox_ (introdução); emissão da instrução `box System.Int32`
- Implementação de um _logger_ usando emissão de código IL
- **T.P.C.**: Implementar classes C# _hard-coded_ `LoggerForInfo` e `LoggerForUser` que fazem _logging_ direto (sem usar reflexão) e admitindo que os atributos dos tipos `Info` e `User` se mantêm constantes.

Leitura:

- MSDN (`System.Reflection.Emit`)

**Link para Aula gravada na Zoom cloud (Disponível por 20 dias apenas):**

[https://videoconf-colibri.zoom.us/rec/share/_M15C7rJyTxOWo3nuHzccYArPr_BT6a81SEZq6YLmUvsMYGQ81SFDjRl1NIJgYSI](https://videoconf-colibri.zoom.us/rec/share/_M15C7rJyTxOWo3nuHzccYArPr_BT6a81SEZq6YLmUvsMYGQ81SFDjRl1NIJgYSI)

Semana 7 - Aula 16 - 16/Abr/2020 - 17:00-18:30
====================================

- Aula Prática (de compensação) para apoio ao 2.º Trabalho


Semana 8 - Aula 17 e 18 - 20/Abr/2020
====================================

- Conclusão da aula anterior
  - Implementação de um _logger_ usando emissão de código IL
- Realização de testes de desempenho: classe `NBench`
  - Considerações a ter nos testes de desempenho
- Reflexão, Informação de tipo e Carregamento de _assemblies_ 
  - Tipo `RuntimeTypeHandle`
  - Métodos `Assembly::LoadFrom`, `Assembly::Load` e `GetTypes`; _probing_; _Global Assembly Cache_

Leitura:

- MSDN (`System.Reflection.Emit`)
- CLR Via C#, Ch. 23 - _Assembly Loading_
- [Best Practices for Assembly Loading](https://docs.microsoft.com/en-us/dotnet/framework/deployment/best-practices-for-assembly-loading) 


Semana 8 - Aula 19 - 21/Abr/2020
====================================

- Aula Prática para apoio ao 2.º Trabalho


Semana 8 - 23/Abr/2020 - 17:00-18:30
====================================

- Aula de dúvidas para apoio ao 2.º Trabalho


Semana 9 - Aula 20 e 21 - 27/Abr/2020
====================================

- Conclusão da aula anterior.
- Coerção de tipos dinâmica, _down-casting_ e _side-casting_
- Operadores `isinst` e `castclass`
- `initobj` e `newobj`
- _box_ e _unbox_
  - Exemplo com tipo valor implementando métodos de instância
  - Inexistência de compatibilidade binária entre dois tipos valor definidos pelo utilizador (`struct`)
  - Detalhe das operações `box` e `unbox.any`
- **T.P.C.** - Resolver exercícios 8 e 10 no Wiki **Exercícios**

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type
- Essential .NET: Secs. 3.1 Type Fundamentals, 5.1 Objects and Values, 5.2 Vars, Args and Fields, 5.4 Boxing
- [https://stackoverflow.com/questions/39914845/why-does-unbox-any-not-provide-a-helpful-exception-text-the-way-castclass-do](https://stackoverflow.com/questions/39914845/why-does-unbox-any-not-provide-a-helpful-exception-text-the-way-castclass-do)
- [https://stackoverflow.com/questions/1583050/performance-surprise-with-as-and-nullable-types](https://stackoverflow.com/questions/1583050/performance-surprise-with-as-and-nullable-types)
- [https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.unbox_any?redirectedfrom=MSDN&view=netcore-3.1](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.unbox_any?redirectedfrom=MSDN&view=netcore-3.1)


Semana 9 - Aula 22 - 28/Abr/2020
====================================

- Aula Prática para apoio ao 2.º Trabalho


Semana 9 - 30/Abr/2020 - 17:00-18:30
====================================

- Aula de dúvidas para apoio ao 2.º Trabalho


Semana 10 - Aula 23 e 24 - 4/Mai/2020
====================================

- Continuação da última aula;
- _box_ e _unbox_
  - Exemplo com tipo valor implementando métodos de instância
  - Inexistência de compatibilidade binária entre dois tipos valor definidos pelo utilizador (`struct`)
  - Detalhe das operações `box` e `unbox.any`
  - Exemplo de como afetar versão _boxed_ localizada no _heap_ usando método de interface
- `Equals` vs `ReferenceEquals`
  Análise de diferentes formas de implementar o método `Equals` e seus problemas na presença de classes derivadas.
- Implementação de igualdade em objetos e valores
  - Método `Equals` em `System.ValueType`
  - Cuidados a ter na redefinição do método `Equals`
- **T.P.C.** - Resolver exercício 9 no Wiki **Exercícios**

Leitura:

- Essential .NET: Secs. 3.1 Type Fundamentals, 5.1 Objects and Values, 5.2 Vars, Args and Fields, 5.3 Equivalence vs Identity, 5.4 Boxing


Semana 10 - Aula 25 - 5/Mai/2020
====================================

- Cuidados a ter na redefinição do método `GetHashCode`
- Redefinição (_override_) de métodos de `System.Object` em tipos valor e cuidados a ter para eliminar operações de _boxing_ 

- **T.P.C.** - Resolver exercício 11 no Wiki **Exercícios**

Leitura:

- Essential .NET: Secs. 3.1 Type Fundamentals, 5.1 Objects and Values, 5.2 Vars, Args and Fields, 5.4 Boxing
Leitura:
- Ligações sobre os métodos `Equals` e `GetHashCode`:
  - [https://stackoverflow.com/questions/5443136/are-two-java-objects-with-same-hashcodes-not-necessarily-equal](https://stackoverflow.com/questions/5443136/are-two-java-objects-with-same-hashcodes-not-necessarily-equal)
  - [https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html](https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html)
  - [https://stackoverflow.com/questions/7425142/what-is-hashcode-used-for-is-it-unique](https://stackoverflow.com/questions/7425142/what-is-hashcode-used-for-is-it-unique)
  - [https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-an-overridden-system-object-gethashcode](https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-an-overridden-system-object-gethashcode)
  - [https://stackoverflow.com/questions/9009760/implementing-gethashcode-correctly](https://stackoverflow.com/questions/9009760/implementing-gethashcode-correctly)
  - [https://stackoverflow.com/questions/720177/default-implementation-for-object-gethashcode](https://stackoverflow.com/questions/720177/default-implementation-for-object-gethashcode)
  - [https://stackoverflow.com/questions/2975612/what-happens-when-hash-collision-happens-in-dictionary-key](https://stackoverflow.com/questions/2975612/what-happens-when-hash-collision-happens-in-dictionary-key)


Semana 11 - Aula 26 e 27 - 11/Mai/2020
====================================

- Compilação JIT, tabela de métodos e _stubs_
  - Tabela de métodos e `CORINFO_CLASS_STRUCT`
  - Tipo `System.Object` - métodos de instância virtuais (`ToString`, `Equals`, `GetHashCode` e `Finalize`) e não virtuais (`GetType`)
  - Evidenciar o `this` como o 1.º argumento passado a um método de instância
  - Instruções `call` (despacho estático) e `callvirt` (despacho dinâmico);  
  - Demonstração da chamada a um método da base virtual com a instrução `callvirt`, resultando num ciclo infinito
  - Demonstração da verificação feita por `callvirt`
  - Detalhe do código _assembly_ gerado para despacho estático (endereço do método) e despacho dinâmico (baseado em _offset_ do método)
  - Atributos de métodos: `virtual`, `abstract` e `override`
- **T.P.C.** - Resolver exercício 12 no Wiki **Exercícios** 


Leitura:

- Compilação JIT, tabela de métodos e _stubs_ - D. Box Sec. 6.1 JIT Compilatio
- Despacho estático vs Dinâmico (`call` e `callvirt` (validação do _target_)) - D. Box Sec. 6.2 Method Invocationn

Semana 11 - Aula 28 - 12/Mai/2020
====================================

- Conclusão da análise do exemplo da aula anterior
- Introdução ao _delegates_
  - _Delegates_ em C#
- Associação de métodos a _delegates_
  - Métodos estáticos e de instância
- _lambda functions_
  - exemplo

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates

Semana 12 - Aula 29 e 30 - 18/Mai/2020
====================================
- Continuação do estudo dos _delegates_
  - _Delegates_ anónimos e _lambda functions_
  - _Delegates_ genéricos: `Action`, `Func`, `Predicate` e `Converter`; exemplos.
- Análise do código gerado quando se cria e invoca um _delegate_; método `Invoke` e _opcode_ `ldftn`
- Análise do código gerado quando se usa um _delegate_ anónimo dentro dum método estático; captura de contexto


Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics

Ligações:
- _Delegate_ [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=netframework-4.8)
- _Delegate_ [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-1?view=netframework-4.8)
- _Delegate_ [Predicate](https://docs.microsoft.com/en-us/dotnet/api/system.predicate-1?view=netframework-4.8)
- _Delegate_ [Converter](https://docs.microsoft.com/en-us/dotnet/api/system.converter-2?view=netframework-4.8)


Semana 12 - Aula 31 - 19/Mai/2020
====================================

- Aula Prática para apoio ao 3.º Trabalho


Semana 12 - 21/Mai/2020 - 17:00-18:30
====================================

- Aula de dúvidas para apoio ao 3.º Trabalho


Semana 13 - Aula 32 e 33 - 25/Mai/2020
====================================
- Continuação do estudo dos _delegates_
- Classes `Delegate` e `MulticastDelegate`; método `object DynamicInvoke(params object[] args)`
- _Delegates_ anónimos e _lambda functions_
    - análise do código gerado quando se usa um _delegate_ anónimo dentro dum método estático
    - análise do código gerado quando se usa um _delegate_ anónimo dentro de métodos estáticos e de instância; captura de contexto
- Interfaces `IEnumerable<T>` e `IEnumerator<T>`; Tradução para IL do código `foreach` sobre um enumerável
- Interface `IDisposable`; 
- Primitiva `using`; código IL gerado quando se usa esta primitiva
- Iteradores _eager_ e _lazy_; keyword `yield`; corrotinas
- **T.P.C.** - Resolver exercícios 13 e 14 no Wiki **Exercícios** 

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics
- [The reason why IEnumerator extends IDisposable](https://blogs.msdn.microsoft.com/kcwalina/2005/01/07/the-reason-why-ienumerator-extens-idisposable/)

Semana 13 - Aula 34 - 26/Mai/2020
====================================

- Aula Prática para apoio ao 3.º Trabalho


Semana 13 - 28/Mai/2020 - 17:00-18:30
====================================

- Aula de dúvidas para apoio ao 3.º Trabalho

Semana 14 - Aula 35 e 36 - 1/Jun/2020
====================================

- Iteradores _eager_ e _lazy_; keyword `yield`; corrotinas; aspetos de implementação de iteradores que usam construção `yield`
- Exemplos usando iteradores
- Métodos de extensão. Tipos anónimos. Tipificação implícita de variáveis locais (_keyword_ `var`)
  - Exercícios: Métodos de extensão `Append`, `Select` e `SelectMany` de `IEnumerable<T>`
captura de contexto
- Co-variância e contra-variância de _delegates_

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 10 Properties
- MSDN
- [Select example](https://docs.microsoft.com/en-us/dotnet/api/system.linq.enumerable.select?view=netcore-3.1)
- [SelectMany example](https://msdn.microsoft.com/en-us/library/bb534336(v=vs.110).aspx)



Semana 14 - Aula 37 - 2/Jun/2020
====================================

- Aula Prática para apoio ao 3.º Trabalho

Semana 14 - 4/Mai/2020 - 17:00-18:30
====================================

- Aula de dúvidas para apoio ao 3.º Trabalho


Semana 15 - Aula 38 e 39 - 8/Jun/2020
====================================

- Co-variância e contra-variância de _delegates_ (conclusão)
- Exercício usando métodos de extensão: 
  - métodos `Where` e `First` de `IEnumerable<T>`
  - Análise da interação de chamadas `MoveNext` de iteradores `yield` encadeados
- Expressões de interrogação usando LINQ (_Language Integrated Query_) e sua representação usando métodos de extensão
- Introdução ao estudo dos Genéricos
  - tipos e métodos genéricos
  - constrangimentos usando cláusula `where`
  - _Open_ e _closed types_
  - _Arrays_ genéricos
  - Tipos e métodos genéricos
  - _Delegates_ genéricos
- Exercícios: `PrintValuesUnder10`, `PrintValuesUnderLimit`; exercícios usando _delegates_ genéricos `(TOut Converter<TIn, TOut>(TIn i, TOut, o)`, `void Predicate<T>(T t)`)
- Implementação de genéricos na CIL
- Tipos anuláveis (_nullable value types_); exemplos
- Comparação de implementação de genéricos C# vs. Genéricos Java vs. _templates_ C++
  
Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics
- [http://mattwarren.org/2017/05/08/Arrays-and-the-CLR-a-Very-Special-Relationship/](http://mattwarren.org/2017/05/08/Arrays-and-the-CLR-a-Very-Special-Relationship/) 
- [https://stackoverflow.com/questions/5968708/why-array-implements-ilist#](https://stackoverflow.com/questions/5968708/why-array-implements-ilist#) 
- [https://stackoverflow.com/questions/4482557/what-interfaces-do-all-arrays-implement-in-c](https://stackoverflow.com/questions/4482557/what-interfaces-do-all-arrays-implement-in-c) 


Semana 15 - Aula 40 - 9/Jun/2020
====================================
- Introdução ao estudo do _Garbage Collector_; o _Heap_; organização em gerações; _root references_; 
Finalização de objetos; Finalização implícita (método `Finalize`)
  - Aspetos de desempenho de `Finalize`; Finalização explícita (método `Dispose`); Padrão _disposable_; método `GC.SuppressFinalize`
  - Interface `IDisposable`; libertação de recursos nativos (_unmanaged_), como _file handles_ e _BD handles_ usando `IDisposable.Dispose()`, e libertação de recursos _managed_, como memória dos objetos pelo _Garbage Collector_

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Secções 21.1 e 2 Managed Heap; Secção 21.3 Special Cleanup


