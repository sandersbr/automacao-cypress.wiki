
 # Roteiro de estudos Cypress (do zero ao avançado)

## Fundamentos (1–2 dias)
 
```

 • 1. Fundamentos (1–2 dias)

      Antes de entrar no Cypress, garanta o básico:

      • Conceitos de teste:
        • Teste manual vs automatizado
        • Testes E2E vs unitários
      • Noções de:
        • JavaScript básico
        • DOM (HTML + CSS)
        • Como funciona o navegador

      Se já sabe isso, pode avançar.


```

Expandindo o centeúdo acima:


```
Vou te contextualizar de forma direta e prática 👇

🧪 1. Teste manual vs automatizado
👆 Teste manual

É quando uma pessoa testa o sistema na mão, como um usuário faria.

Exemplo:

Você abre um site e:

clica em botões
preenche formulários
verifica se algo quebrou

👉 Tudo isso sem código.

Quando usar:
Explorar funcionalidades novas
Testes rápidos
UX (experiência do usuário)
Limitações:
Demorado
Repetitivo
Fácil de cometer erros humanos
🤖 Teste automatizado

Aqui você escreve código que testa o sistema automaticamente.

Exemplo:

Um script que:

entra no site
faz login
verifica se aparece "Bem-vindo"

Tudo sozinho.

Vantagens:
Rápido
Repetível
Confiável
Ideal para rodar sempre (CI/CD)
Desvantagens:
Precisa de código
Custo inicial maior
🧠 Resumindo:
Manual = humano testando
Automatizado = código testando

👉 O ideal no mundo real: usar os dois juntos

🔍 2. Testes E2E vs Unitários

Isso aqui é sobre o nível do teste.

🧩 Teste unitário (Unit Test)

Testa uma pequena parte do código isolada (uma função, por exemplo).

Exemplo:

Uma função:

function soma(a, b) {
  return a + b;
}

Teste:

soma(2, 3) → deve retornar 5

👉 Aqui você não testa interface, banco, nem API.

Características:
Rápido
Simples
Muito específico
Fácil de manter
🌐 Teste E2E (End-to-End)

Testa o sistema inteiro como um usuário real.

Exemplo:
abrir site
clicar em "login"
digitar usuário e senha
entrar no sistema
ver dashboard

👉 Isso é exatamente o que ferramentas como o Cypress fazem.

Características:
Mais lento
Mais complexo
Testa tudo integrado
Pega erros reais de fluxo
🧠 Comparação rápida
Tipo	O que testa	Velocidade	Complexidade
Unitário	Pequenas partes	⚡ Muito rápido	🟢 Baixa
E2E	Sistema completo	🐢 Mais lento	🔴 Alta
🎯 Como isso se conecta com Cypress?

O Cypress é focado em:
👉 Testes E2E (principalmente)
👉 Simular o comportamento real do usuário

Ou seja:

clicar
navegar
validar interface
🧠 Regra prática de mercado

Um projeto saudável costuma ter:

🧩 Muitos testes unitários
🔗 Alguns testes de integração
🌐 Poucos testes E2E (mas bem estratégicos)

👉 Porque E2E é caro e lento, mas extremamente valioso.
```

## Preparar o ambiente (1 dia)

```
	  
	  
	  
 • 2. Preparar o ambiente (1 dia)

      Na sua VM com Windows 10:

      1. Instalar:
	  
          Node.js (LTS)
          npm (já vem junto)
		  
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 1. Baixar o Node.js
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Acesse o site oficial:
		  |    - https://nodejs.org
		  |    Você verá duas opções:
		  |    - LTS (recomendado) → mais estável
		  |    - Current → versão mais recente
		  |    Clique em LTS para baixar.
		  |    exemplo: node-v24.14.1-x64.msi
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 2. Instalar
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    No Windows:
		  |    1. Abra o arquivo .msi baixado
		  |       siga o Wizard/Assistente de Instalação (Noje.js Setup)
		  |    2. Clique em Next várias vezes
		  |    3. Aceite os termos
		  |    4. Deixe as opções padrão marcadas
		  |    5. Clique em Install e depois Finish
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 3. Verificar instalação
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Abra o terminal ou prompt de comando e digite:
		  |     node -v
		  |    Depois:
		  |     npm -v
		  |    Se aparecerem versões, está tudo certo 🎉
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 4. Testar o Node
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Crie um arquivo teste.js com:
		  |     console.log("Node funcionando!");
		  |    Execute:
		  |     node teste.js
		  |    Dica (recomendada)
		  |     Se quiser gerenciar várias versões do Node, use o Node Version Manager (nvm). Isso é muito útil para projetos diferentes.
		  |
		  |    + ---------------------------------
		  |    | passo a passo
		  |    + ---------------------------------
		  |    | 1. Abrir o terminal (Prompt de Comando)
          |    + ---------------------------------
		  |    | No Windows 10:
          |    | Clique no menu iniciar
          |    | Digite cmd
          |    | Abra o Prompt de Comando
		  |    + ---------------------------------
          |    | 2. Criar o arquivo teste.js
		  |    + ---------------------------------
          |    | Você tem duas formas simples:
          |    | 
          |    | Opção A (mais fácil – usando o Bloco de Notas)
          |    | 
          |    | Clique com botão direito na área de trabalho (ou em uma pasta)
          |    | Clique em Novo → Documento de Texto
          |    | Renomeie para: teste.js
          |    | (importante: remover o .txt)
          |    | Abra o arquivo e cole isso:
          |    | console.log("Node funcionando!");
          |    | Salve e feche
          |    | 
          |    | Se aparecer teste.js.txt
          |    | 
          |    | Você precisa ativar a visualização de extensões:
          |    | 
          |    | Abra uma pasta
          |    | Clique em Exibir
          |    | Marque Extensões de nome de arquivo
          |    | Corrija o nome para teste.js
		  |    + ---------------------------------
          |    | 3. Ir até a pasta no terminal
		  |    + ---------------------------------
          |    | 
          |    | No Prompt de Comando, você precisa entrar na pasta onde salvou o arquivo.
          |    | 
          |    | Exemplo (se estiver na Área de Trabalho):
          |    | 
          |    | cd Desktop
          |    | 
          |    | Se estiver em outra pasta, use cd com o caminho correto.
          |    | 
          |    | Dica: você pode digitar cd e arrastar a pasta para dentro do terminal.
          |    | 
		  |    + ---------------------------------
          |    | 4. Executar o arquivo com Node
		  |    + ---------------------------------
          |    | 
          |    | Agora digite:
          |    | 
          |    | node teste.js
		  |    + ---------------------------------
          |    | 5. Resultado esperado
		  |    + ---------------------------------
          |    | 
          |    | Se tudo estiver certo, vai aparecer:
          |    | 
          |    | Node funcionando!
          |    | 		  
		  |    + ---------------------------------
		  |    
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  
      2. Criar projeto:
	  
         mkdir projeto-cypress
         cd projeto-cypress
         npm init -y
		  
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | passo a passo
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 1. Abrir o terminal
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Clique no menu iniciar
		  |    Digite cmd
		  |    Abra o Prompt de Comando
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 0. Navegue até a pasta onde voce armazena seus projetos
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    No terminal, digite:
		  |    cd C:/projetos
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 2. Criar a pasta do projeto
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    No terminal, digite:
		  |    mkdir projeto-cypress
		  |    Isso cria uma pasta chamada projeto-cypress
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 3. Entrar na pasta
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Agora digite:
		  |    cd projeto-cypress
          |    Você entrou dentro da pasta (isso é importante!)
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 4. Criar/Inicializar o projeto Node
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Agora rode:
		  |    npm init -y
		  |    O que esse comando faz?
		  |    O npm init -y:
		  |    Cria um arquivo chamado package.json
		  |    Já preenche tudo automaticamente (por causa do -y)
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 5. Verificar se deu certo
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Digite:
		  |    dir
		  |    Você deve ver algo assim:
		  |    package.json
		  |    
		  |    Pronto!
		  |    
		  |    Seu projeto Node foi criado com sucesso
		  |    
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  
		  * ******************************************************************************************************************************************
		  * Resumo simples
          * ******************************************************************************************************************************************
		  * cd → navega entre pastas
		  * mkdir → cria pasta
		  * Tudo acontece no lugar onde você está no terminal
          * ******************************************************************************************************************************************		  
		 
      3. Instalar Cypress:
	  
         npm install cypress --save-dev
		  
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | passo a passo
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 1. Abrir o terminal
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Clique no menu iniciar
		  |    Digite cmd
		  |    Abra o Prompt de Comando
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 2. Navegue até a pasta do seu projeto (em nosso caso, projeto-cypress)
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Você PRECISA estar dentro da pasta projeto-cypress.
		  |    No terminal, digite: cd C:\teste\projeto-cypressy
		  |    No terminal, digite: dir
		  |    Você deve ver o arquivo: package.json
		  |    Se apareceu, está no lugar certo
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 3. Instalar o Cypress
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Agora rode o comando:
		  |    npm install cypress --save-dev
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 4. Aguarde a Instalação
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Vai demorar um pouco (normal)
		  |    O terminal vai mostrar vários downloads
		  |    Quando terminar, você verá algo como:
		  |    added XXX packages
		  |
		  |    added 175 packages, and audited 176 packages in 2m
		  |    42 packages are looking for funding
		  |      run `npm fund` for details
		  |    
		  |    found 0 vulnerabilities
		  |
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
          | 5. Verificar se deu certo
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    No terminal digite: dir
		  |    Agora você deve ver:
		  |    node_modules
		  |    package.json
		  |    package-lock.json
		  |    
		  |    Isso significa que instalou corretamente
		  |    
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 		  
		  
		  * ******************************************************************************************************************************************
		  * O que aconteceu aqui?
		  * ******************************************************************************************************************************************
		  * O Cypress foi instalado no projeto
		  * Ele foi salvo como dependência de desenvolvimento (--save-dev)
		  * A pasta node_modules guarda tudo que foi instalado
		  * ******************************************************************************************************************************************
		 
	  
      4. Abrir Cypress:
	  
         npx cypress open
      
      Isso já cria a estrutura básica.	  
		  
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | passo a passo - Agora vamos abrir o Cypress dentro do seu projeto Node passo a passo.
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 1. Abrir o terminal
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    No Windows 10:
          |    Clique no menu iniciar
          |    Digite cmd
          |    Abra o Prompt de Comando
		  + ------------------------------------------------------------------------------------------------------------------------------------------
		  | 2. Ir até a pasta do projeto
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Você precisa estar dentro da pasta projeto-cypress (ou onde instalou o Cypress).
		  |    No terminal, digite:
		  |    cd Desktop\projeto-cypress
		  |    | Substitua Desktop se você criou a pasta em outro lugar.
		  |    Para confirmar que está na pasta certa, digite:
          |    dir
          |    Você deve ver algo como:
          |    package.json
          |    node_modules
		  |
          |    Se sim, está tudo certo!
		  |
		  
		  + ------------------------------------------------------------------------------------------------------------------------------------------
		  | 3. Abrir o Cypress
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    No terminal, rode:
		  |    npx cypress open
		  |    
		  |    + ---------------------------------------------------------------------------------------
		  |    | It looks like this is your first time using Cypress: 15.13.0
		  |    | √  Verified Cypress! C:\Users\lab\AppData\Local\Cypress\Cache\15.13.0\Cypress
		  |    | Opening Cypress...
		  |    + ---------------------------------------------------------------------------------------
		  |    
		  + ------------------------------------------------------------------------------------------------------------------------------------------
		  | 4. Aguardar a abertura
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    - Na primeira vez, o Cypress vai criar algumas pastas internas (cypress/ e cypress.config.js) dentro do seu projeto.
		  |    - Ele também vai baixar dependências internas se necessário.
		  |    - Depois disso, abrirá a interface gráfica do Cypress (uma janela parecida com um app) mostrando exemplos de testes.
		  + ------------------------------------------------------------------------------------------------------------------------------------------
		  | 5. O que você verá
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    - Pastas de exemplo (cypress/e2e)
		  |    - Arquivos de configuração (cypress.config.js)
		  |    - Botão para rodar testes de exemplo
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 


```

* * *

```


      Próximo passo

		  Depois que abrir, você pode:

		  • Rodar os testes de exemplo clicando neles
		  • Criar seu próprio teste dentro da pasta cypress/e2e

		  Exemplo rápido de teste:

		  1. Crie um arquivo meu-teste.cy.js dentro de cypress/e2e
		  2. Cole:
		     describe('Teste Inicial', () => {
		       it('verifica se o Cypress está funcionando', () => {
		         expect(true).to.equal(true);
		       });
		     });
		  3. Clique no teste dentro da interface do Cypress → ele vai rodar e mostrar sucesso

		  
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | passo a passo
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 1. Abrir a pasta do projeto
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    1. Abra o Prompt de Comando (cmd).
		  |    2. Entre na pasta do projeto (projeto-cypress):
		  |       cd Desktop\projeto-cypress
		  |    
		  |    |Ajuste o caminho se você criou a pasta em outro lugar.
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 2. Abrir a pasta do Cypress
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Por padrão, quando você rodou npx cypress open pela primeira vez, ele criou a pasta:
		  |    
		  |    cypress/
		  |    └─ e2e/
		  |    
		  |    O e2e é onde ficam os testes.
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 3. Criar o arquivo de teste
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Dentro da pasta cypress/e2e:
		  |    
		  |    Clique com o botão direito → Novo → Documento de Texto
		  |    Renomeie para: meu-teste.cy.js
		  |    
		  |    É importante que termine com .js e não .txt.
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 4. Colar o código de teste
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Abra o arquivo e cole:
		  |    
		  |    describe('Teste Inicial', () => {
		  |      it('verifica se o Cypress está funcionando', () => {
		  |        expect(true).to.equal(true);
		  |      });
		  |    });
		  |    
		  |    Salve e feche.
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 5. Abrir o Cypress
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    Se ainda não estiver aberto, no terminal digite:
		  |    
		  |    npx cypress open
		  |    
		  |    A interface gráfica do Cypress vai aparecer.
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 6. Rodar o teste
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    1. Na interface, vá para a aba E2E Testing (ou apenas os testes listados)
		  |    2. Clique em meu-teste.cy.js
		  |    3. O Cypress vai abrir uma janela com o navegador de teste e mostrar os resultados.
		  |       Você deve ver 1 teste passado (verde)
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  | 7. O que o teste faz
		  + ------------------------------------------------------------------------------------------------------------------------------------------ 
		  |    • describe('Teste Inicial', …) → agrupa testes relacionados
		  |    • it('verifica …', …) → define o teste em si
		  |    • expect(true).to.equal(true) → é só uma verificação simples que sempre passa
		  |      (serve só para confirmar que o Cypress está funcionando)
		  + ------------------------------------------------------------------------------------------------------------------------------------------



```