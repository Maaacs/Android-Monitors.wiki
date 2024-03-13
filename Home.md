# Home

Bem-vindo à Wiki do projeto Android Monitor! Aqui, você encontrará todas as informações necessárias para entender, configurar e utilizar o sistema de monitoramento em tempo real para dispositivos Android.

## Sumário

- [Introdução](#Introdução)
- [Configuração do Ambiente](#Configuração-do-Ambiente)
- [Uso](#Uso)
- [Documentação da API](#Documentação-da-API)
- [Contribuições](#Contribuições)
- [Contato](#Contato)

---

## Introdução

O Android Monitor é uma solução para monitorar a temperatura e o clock do processador de dispositivos Android em tempo real, além de coletar logs do sistema para análise.

---

## Configuração do Ambiente

Detalhes sobre como configurar seu ambiente para executar o Android Monitor, incluindo a instalação do Node.js, configuração do ADB, e outras dependências necessárias.

### Pré-requisitos

- [Node.js](https://nodejs.org/en/learn/getting-started/how-to-install-nodejs) (versão recomendada: 14.x ou superior)
- [ADB](https://www.xda-developers.com/install-adb-windows-macos-linux/) instalado e configurado no seu sistema
- Dispositivo Android conectado ao computador onde o servidor será executado

### Instalação

1. Clone o repositório para sua máquina local:

   ```bash
   git clone https://github.com/Maaacs/Android-Monitor
   ```

2. Navegue para a pasta do projeto e instale as dependências:

   ```bash
   cd Android-Monitors
   npm install
   ```

3. Inicie o servidor:

   ```bash
   npm start
   ```

O servidor agora deve estar rodando e acessível em `http://localhost:3000`.

## Uso

Instruções passo a passo sobre como utilizar o Android Monitor, desde a inicialização do servidor backend até a interação com a interface do usuário via navegador web.

- Acesse `http://localhost:3000` através de um navegador web para visualizar a interface do usuário.
- Como o Smartphone ligado e conectado ao computador, acesse o seu terminal e execute ```adb root``` caso a versão do SO instalado não seja de usuário.
- Na página principal, use o botão "Iniciar" para a coleta contínua de dados.
- Clique em "Parar" para baixar o arquivo ZIP contendo os gráficos e logs do dispositivo. Os artefatos vão para `src/outputs`.

---

## Documentação da API

### Base URL

```
http://localhost:3000
```

### Endpoints

---

#### GET /temperatura

Retorna a temperatura atual do dispositivo em graus Celsius.

- **URL:** `/temperatura`
- **Método:** `GET`
- **Parâmetros:** Nenhum
- **Resposta de sucesso:**
  - **Código:** 200 OK
  - **Conteúdo:** `{ "temperatura": 37.5 }`

#### GET /clock

Retorna o clock atual do processador em MHz.

- **URL:** `/clock`
- **Método:** `GET`
- **Parâmetros:** Nenhum
- **Resposta de sucesso:**
  - **Código:** 200 OK
  - **Conteúdo:** `{ "clock": 1450 }`

#### GET /logcat

Inicia ou para a coleta do logcat, dependendo do parâmetro `action` que pode ser `start` ou `stop`.

- **URL:** `/logcat`
- **Método:** `GET`
- **Parâmetros:** 
  - `action` (string) - Ação desejada (`start` ou `stop`)
- **Resposta de sucesso:**
  - **Código:** 200 OK
  - **Conteúdo:** `OK`

#### GET /export-logs

Exporta os gráficos e logs coletados em um arquivo ZIP.

- **URL:** `/export-logs`
- **Método:** `GET`
- **Parâmetros:** Nenhum
- **Resposta de sucesso:**
  - **Código:** 200 OK
  - **Conteúdo:** `Arquivo ZIP {filename} salvo em src/outputs/`

#### GET /nomeDispositivo

Retorna o nome do dispositivo.

- **URL:** `/nomeDispositivo`
- **Método:** `GET`
- **Parâmetros:** Nenhum
- **Resposta de sucesso:**
  - **Código:** 200 OK
  - **Conteúdo:** `{ "nomeDispositivo": "Pixel 4" }`

#### GET /build-version

Retorna a versão da build do sistema.

- **URL:** `/build-version`
- **Método:** `GET`
- **Parâmetros:** Nenhum
- **Resposta de sucesso:**
  - **Código:** 200 OK
  - **Conteúdo:** `{ "buildVersion": "QP1A.190711.020" }`

---

### Exemplos de Requisições

Para facilitar o entendimento, abaixo estão exemplos de como realizar requisições para alguns dos endpoints da API.

#### Solicitar a temperatura atual do dispositivo

```http
GET http://localhost:3000/temperatura
```

#### Iniciar a coleta do logcat

```http
GET http://localhost:3000/logcat?action=start
```

#### Exportar logs e gráficos coletados

```http
GET http://localhost:3000/export-logs
```

---

## Contribuições

Qualquer contribuição que você fizer será **muito apreciada**.

1. Faça um Fork do projeto
2. Crie uma Branch para sua Feature (`git checkout -b feature/AmazingFeature`)
3. Adicione suas mudanças (`git add .`)
4. Faça o Commit de suas mudanças (`git commit -m 'Add some AmazingFeature'`)
5. Faça o Push da Branch (`git push origin feature/AmazingFeature`)
6. Abra um Pull Request


---

## Contato

- [Linkedin](https://www.linkedin.com/in/max-souza-4533b6196/)

- [Github](https://github.com/seu_usuario/projeto-monitoramentohttps://github.com/Maaacs)
