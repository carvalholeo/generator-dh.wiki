Para executar o Express Generator DH como descrito no README.md, você deve ter o seguinte ambiente mínimo:

## Dependências principais

* Node.js Versão 12.x ou maior
* Acesso de administrador (Windows) ou root (Linux)
* Git instalado e configurado

Apesar dos nossos testes no GitHub Action (Ubuntu) e Appveyor (Windows) rodarem versões do Node 10, nós não garantimos o funcionamento. Assim, recomendamos a atualização para a próxima versão LTS do Node.js, [disponível para diversos sistemas operacionais](https://nodejs.org/en/). No momento em que essa documentação foi escrita, a versão mais recente e testada com o aplicativo era a 14.16.1.

## Dependências secundárias
Há algumas opções que podem exigir que seu computador tenha componentes a parte para o correto funcionamento. Abaixo, há uma lista dessas opções e dependências. Caso haja algum erro com elas, você deve procurar suporte com o desenvolvedor e comunidade delas.

### Node Compass (`--css compass`)
Essa opção é dependente do [ambiente de execução da linguagem Ruby](https://www.ruby-lang.org/en/downloads/). Em nossos testes, identificamos que o seguinte ambiente mínimo:

* Ruby, versão 2.6 (testes na arquitetura x64)
* Execução dos seguintes comandos
  * `gem update --system`
  * `gem install compass`

Somente após esses passos, você conseguirá executar passar a opção `--css compass` ao Express Generator DH sem nenhum erro.

### Instalação silenciosa (`--silent`)
Para usar a opção de instalação silenciosa, é fundamental que o Git esteja configurado normalmente, para que este possa dar o primeiro commit.
Se você utiliza a opção de commits assinados, esta será a última etapa antes de a instalação ser concluída.

Tenha em mente, também, que se você utiliza algum Registry interno ao invés do NPM, a opção `--silent` pode não ser o ideal pra você, já que essa configuração deve ser executada antes da instalação dos pacotes.

### ESLint (`--eslint`)
Para exibir os alertas de estilo de código, sua IDE precisa ter a extensão do ESLint instalada, para que essa verificação seja feita em tempo de escrita de código, evitando que você só tenha acesso aos erros por executar o comando `npm run lint`.

Verifique quais são as [integrações disponíveis no site](https://eslint.org/docs/user-guide/integrations) ou a [lista de plugins de configuração aqui no GitHub](https://github.com/dustinspecker/awesome-eslint).