Welcome to the GREPE wiki!

Olá pessoal!

Estou aprendendo Kotlin e iniciando no uso do Git.
Já desenvolvi aplicações simples em Java através do Netbeans, utilizando MySQL e SQLite, possuindo um conhecimento básico em algoritmos.
Decidi então engajar no desenvolvimento mobile tentando reproduzir um destes app's (Registro de Presença Eletrônica) desktop para me especializar nesta área.

Neste repo, criei um projeto bem inicial para testes, no intuito de manipular textos através de eventos e ir me familiarizando na elaboração de interface mobile.
Comecei pesquisando formas práticas e encontrei algo sobre a vinculação de visualizações através da função BINDING. Ela substitui a função findViewByID e, facilmente, pode interagir com os componentes de forma mais direta.

Para alterar o texto de um componente textView, de forma padrão, achei bem confuso e pouco intuitivo. Assim, decidi experimentar esta opção a qual pode referenciar view's do projeto da seguinte forma:

Inicialmente, devemos ativa-la alterando o build.gradle (módulo: app), adicionando o seguinte trecho, dentro do corpo `android { }`

`buildFeatures { `
`viewBinding = true `
`} `

Logo após, sincronizamos esta modificação para atualizar as funções do projeto. 
Para isto, com o Android Studio, apenas cliquei em qualquer parte do código, no trecho que inseri acima e uma lâmpada apareceu. Ao clicar nela, apareceu a opção "Sync now". Depois de sincronizar, editei a função inicial da MainActivity para ficar desta forma:

`private lateinit var binding: ActivityMainBinding ` `// Referência inicial `

`override fun onCreate(savedInstanceState: Bundle?) { `
`super.onCreate(savedInstanceState) `
`setContentView(R.layout.activity_main) `
`binding = ActivityMainBinding.inflate(layoutInflater) ` `// Aqui está o uso deste recurso `
`val view = binding.root setContentView(view) `
`} `

E aqui um exemplo de uso, após estas declarações iniciais:

`binding.textViewNomeDoServidor.setText("Fulano de tal")`
`binding.editTextMatricula.text.toString()`

Ou seja, através do binding é possível manipular view's de forma prática e com vantagens em relação ao findViewById, conforme tópico disponível no [site oficial Android](https://developer.android.com/topic/libraries/view-binding?hl=pt-br#findviewbyid)