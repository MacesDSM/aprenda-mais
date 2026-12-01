# Aprenda Mais

Projeto Integrador do 1° Semestre de Desenvolvimento de Software Multiplataforma - FATEC Itaquera Prof. Miguel Reale

<a href="CONTRIBUTING.md">Como contribuir</a>

## Descrição/Justificativa do Projeto

É perceptível uma deficiência no acesso à informação de cursos e formação profissional, desta forma, foi pensado um projeto que pudesse solucionar o problema. 

O desenvolvimento do sistema de divulgação de cursos permitirá acesso a informação, inclusão social e crescimento profissional.


## Tecnologias Usadas
<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=html,css,js,react,vite,vscode,figma" />
  </a>
</p>

O sistema conta com armazenamento em `localstorage` e uso de seeders para popular o sistema.
## Como rodar o projeto:
[Link do Aprenda Mais](https://aprenda-mais-theta.vercel.app/)

O projeto conta com perssistência de dados local, então para os cursos que estão em seeding serem exibidos, você deve logar como administrador e aprovar os cursos e autores.

<strong>Dados do Admin para teste do sistema:</strong>

|     email     | senha  |
|---------------|--------|
admin@email.com | 123456 |

## Como testar o projeto localmente
### 1. Clonar o Repositório
Abra o terminal (ou Git Bash) na pasta onde deseja salvar o projeto e digite:
```bash
git clone https://github.com/MacesDSM/aprenda-mais.git
```
Como alternativa, você pode baixar o projeto, clicando no botão `Code`, e em Download ZIP. Em seguida descompacte o arquivo.
### 2. Entrar na Pasta do Projeto
```bash
cd aprenda-mais
```

### 3. Instalar as Dependências (npm)
O projeto utiliza o React com bibliotecas auxiliares. Para baixar todas as dependências necessárias automaticamente, execute:
```bash
npm install
```
*Isso criará uma pasta chamada `node_modules`. Nunca apague ou envie essa pasta para o GitHub.*

### 4. Rodar o Projeto Localmente
Como nosso projeto foi estruturado com o **Vite**, o comando para iniciar o servidor de desenvolvimento é:
```bash
npm run dev
```
Após rodar o comando, o terminal exibirá um link local (geralmente `http://localhost:5173/`). Copie e cole no seu navegador para ver o projeto funcionando!

---


## Diagramas

### Classes
<img width="1744" height="1166" alt="AprendaMais-Classes" src="https://github.com/user-attachments/assets/633193a5-3653-42c1-b446-e3e4c0e22239" />

### Caso de uso
<img width="1340" height="1164" alt="AprendaMais-Caso de Uso" src="https://github.com/user-attachments/assets/77b4f20e-62fb-4d44-a871-6f367d162a0e" />
