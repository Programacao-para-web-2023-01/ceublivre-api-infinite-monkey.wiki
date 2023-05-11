### Olá, bem-vindo ao ambiente de configuração

Para começar, vamos checar se você tem os requisitos necessários para prosseguir.

#### Requisitos

- [Docker](https://docs.docker.com/engine/install/)
- [Visual Studio Code](https://code.visualstudio.com/)

### Introdução

Após fazer a instalação de todos os requisitos necessários para desenvolver, abra seu VSCode, procure a aba de extensões ou pressione o atalho **Ctrl + Shift + X**. Instale as seguintes extensões necessárias para iniciar o desenvolvimento do projeto:

- [Dev Container](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

Após feito essas etapas, você pode começar a utilizar o ambiente em container de desenvolvimento.

### Inicializando Desenvolvimento

Agora, você só precisa abrir a caixa de comandos, ou a Command Palette do VSCode, aperte **Ctrl + Shift + P** e digite o seguinte:

![image](https://github.com/Programacao-para-web-2023-01/ceublivre-api-infinite-monkey/assets/16769222/e49ba4f8-5364-4ae2-a8d6-11812ec16426)

Você deve encontrar essa opção, ele automaticamente vai fazer o download das imagens do Docker Hub e inicializar a fabricação do container, isso pode demorar um pouco, aproveite pra pegar um café ☕. 

Após a finalização, seu Workspace será reaberto para o ambiente de desenvolvimento de dentro do container, você verá a seguinte mensagem:

![image](https://github.com/Programacao-para-web-2023-01/ceublivre-api-infinite-monkey/assets/16769222/1bf60665-7292-4cc5-9335-d1d30ee33253)

Você pode checar se o seu ambiente está realmente em um container no canto inferior esquerdo, onde normalmente está escrito **Dev Container: Python 3**

![image](https://github.com/Programacao-para-web-2023-01/ceublivre-api-infinite-monkey/assets/16769222/5ab0820d-b3fa-4abb-abf7-d49f092b99b0)

### Modo Debug

O ambiente já está preparado e configurado para rodar em modo debug com as configurações do FastAPI, para inicializar seu servidor basta ir na aba **Run and Debug** no menu esquerdo ou usar o atalho **Ctrl + Shift + D**, após isso é só pressionar a tecla **F5** ou apertar o botão de Play da página.

![image](https://github.com/Programacao-para-web-2023-01/ceublivre-api-infinite-monkey/assets/16769222/0793bfaa-f3f7-48a8-939a-cc404e499654)

Se chegou até aqui, seu servidor está 100% configurado e em funcionamento, parabéns!!! 🎉🎉

