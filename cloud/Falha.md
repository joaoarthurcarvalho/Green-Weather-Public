# Relatório de implantação na Azure — Green Weather

## Objetivo

Este relatório registra o processo de implantação do projeto Green Weather na plataforma Microsoft Azure, utilizando o serviço Azure App Service. O objetivo era disponibilizar o sistema web por meio de um endereço público, executando o back-end desenvolvido em Node.js.

## Configuração da aplicação

- **Serviço utilizado:** Azure App Service.
- **Nome da aplicação:** Green-Weather.
- **Sistema operacional:** Windows.
- **Tecnologia do back-end:** Node.js.
- **Repositório:** GitHub — Green-Weather-Public.
- **Endereço previsto:** `https://green-weather.azurewebsites.net`.

O projeto possui uma estrutura com as pastas `public`, `src`, `data` e `tests`, além do arquivo `package.json` na raiz. O servidor é iniciado pelo comando `node src/server.js`.

## Processo de implantação

Inicialmente, foi realizada uma tentativa de publicação utilizando uma configuração que enviava apenas a pasta `public`, disponibilizando os arquivos do front-end, mas sem incluir toda a estrutura necessária para executar o servidor.

Posteriormente, foi criado um fluxo de implantação com GitHub Actions, por meio do arquivo `.github/workflows/azure-deploy.yml`.

O fluxo foi configurado para:
- Acessar o repositório GitHub.
- Configurar o ambiente Node.js.
- Executar a instalação de dependências.
- Enviar o projeto completo para o Azure App Service.

A execução do GitHub Actions foi concluída com sucesso, indicando que o processo de envio dos arquivos para a Azure foi realizado.

## Problemas encontrados

### 1. Erro HTTP 403

Após a implantação, o endereço principal da aplicação apresentou o erro HTTP 403, impedindo o acesso normal ao sistema.

Foi identificada a necessidade de configurar o arquivo `web.config`, utilizado pelo IIS no ambiente Windows do App Service para direcionar as requisições ao servidor Node.js.

### 2. Erro HTTP 500

Após adicionar o `web.config` na raiz do projeto e realizar uma nova implantação, o erro 403 foi substituído pelo erro HTTP 500.

Isso indicou que o acesso chegou a uma etapa diferente do processamento, mas a aplicação ainda não estava funcionando corretamente.

### 3. Investigação dos registros

Foram realizadas tentativas de identificar a causa do erro por meio das ferramentas de diagnóstico da Azure:

- Ativação dos registros de aplicação.
- Acesso ao Log Stream.
- Consulta aos arquivos disponíveis no Kudu, ambiente de diagnóstico do App Service.
- Verificação da presença dos arquivos `package.json`, `web.config` e `src/server.js`.

Também foi encontrado um registro relacionado ao `AzureBlobTraceListener`, informando que uma URL SAS de armazenamento não estava configurada. Entretanto, não foi possível comprovar que essa mensagem estivesse relacionada à falha de inicialização do Green Weather.

### 4. Verificação das variáveis de ambiente

Foi consultada a seção de variáveis de ambiente do App Service.

A configuração apresentada mostrava apenas a variável `WEBSITE_NODE_DEFAULT_VERSION`, sem as variáveis de configuração do superadministrador:

- `SUPERADMIN_NAME`
- `SUPERADMIN_EMAIL`
- `SUPERADMIN_PASSWORD`

Portanto, não foi identificada uma configuração parcial dessas três variáveis que explicasse a interrupção da inicialização.

## Resultado obtido

<badge color="warning">Implantação não concluída</badge>

O envio dos arquivos pelo GitHub Actions foi concluído com sucesso, e a estrutura do projeto foi disponibilizada no Azure App Service.

Entretanto, a aplicação continuou apresentando erro HTTP 500, impedindo o funcionamento normal do sistema no endereço público.

A causa definitiva da falha não foi identificada durante as tentativas de diagnóstico.

## Conclusão

A implantação permitiu configurar a integração entre GitHub e Azure App Service, além de realizar o envio automatizado do projeto por meio do GitHub Actions.

Apesar disso, não foi possível concluir a execução da aplicação no ambiente Windows da Azure. As tentativas de configuração do IIS por meio do `web.config` e de investigação dos registros não foram suficientes para identificar e corrigir o erro HTTP 500.

Assim, a publicação foi parcialmente realizada, mas o funcionamento do sistema na nuvem permaneceu pendente de investigação.
