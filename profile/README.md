<div align="center">

<img src="https://avatars.githubusercontent.com/u/237817385?v=4&s=208" alt="Developing Extensions for VS Code" width="104" />

# Developing Extensions for VS Code

**Extensões que colocam IA, dados e ensino dentro do editor.** Analisador de complexidade de algoritmos, assistente com Gemini, suporte a uma linguagem própria, gerenciador de clusters Hadoop e de bancos SQLite, além de extensões de navegador para automatizar tarefas repetitivas.

[![Editor](https://img.shields.io/badge/Editor-VS_Code-007ACC?style=for-the-badge)](#extensões)
[![Navegador](https://img.shields.io/badge/Navegador-Chrome-4285F4?style=for-the-badge)](#extensões)
[![IA](https://img.shields.io/badge/IA-Google_Gemini-8E75B2?style=for-the-badge)](#extensões)
[![Linguagem](https://img.shields.io/badge/Linguagem-PetCareScript-3a6475?style=for-the-badge)](https://github.com/PetCareAi/language-website)

[Extensões](#extensões) · [Em números](#em-números) · [Anatomia de uma extensão](#anatomia-de-uma-extensão) · [Stack](#stack) · [Repositórios](#repositórios) · [Como desenvolver](#como-desenvolver)

</div>

---

### Extensões

| Extensão | O que faz no editor |
|---|---|
| **Algorithm Complexity Analyzer** | analisa a complexidade do código em tempo real, mostra a notação Big O, compara linguagens em gráficos (D3 e Chart.js), tem painel próprio na Activity Bar e sugere otimizações com Gemini |
| **Extension for Devs** | assistente de IA com Gemini 2.0, snippets avançados, temas, pets animados, dashboard e clone rápido de repositórios |
| **PetCareScript** | realce de sintaxe, snippets, autocompletar, diagnóstico, execução de arquivos e temas para a linguagem PetCareScript |
| **Hadoop Data Studio** | interface gráfica para clusters Hadoop: dashboard em tempo real, explorador do HDFS, jobs MapReduce e PySpark, upload e download, modo simulado |
| **SQLite Pro** | abre bancos SQLite, navega tabelas, edita dados e executa SQL; existe como extensão, app desktop e SaaS |
| **LinkedIn Navegador** (Chrome) | busca vagas, compara cada uma com o perfil e automatiza candidaturas Easy Apply com limites, pausas, logs e parada de emergência |

### Extensões publicadas

As 22 extensões abaixo são cópias automáticas dos repositórios em [@estevam5s](https://github.com/estevam5s): cada commit feito lá chega aqui sozinho. Issues e contribuições vão para o original.

| Repositório | O que faz |
|---|---|
| [algorithm-complexity-analyzer-pro](https://github.com/developing-extensions-for-vscode/algorithm-complexity-analyzer-pro) | Extensão do VS Code que analisa a complexidade de algoritmos (Big-O) enquanto você programa, com visualizações interativas, painel lateral, 20 comandos e comparação entre linguagens. |
| [apollo-snippets](https://github.com/developing-extensions-for-vscode/apollo-snippets) | Trechos prontos de Apollo e GraphQL para o VS Code: consultas, mutações e configuração do cliente e do servidor com poucas letras. |
| [barreira-appledouble](https://github.com/developing-extensions-for-vscode/barreira-appledouble) | Impede que os arquivos ._ do macOS (AppleDouble) sujem a pasta do projeto em discos exFAT, FAT32 e de rede. Apaga na hora os que o sistema cria, direto no VS Code. |
| [codecraftcplusplussnippets](https://github.com/developing-extensions-for-vscode/codecraftcplusplussnippets) | Trechos prontos de C e C++ para o VS Code, do básico ao avançado: estruturas, ponteiros, classes, arquivos e algoritmos com poucas letras. |
| [csnippetsforvscode](https://github.com/developing-extensions-for-vscode/csnippetsforvscode) | Trechos prontos de C e C++ para o VS Code: laços, funções, estruturas, ponteiros e entrada e saída, para estudar e programar mais rápido. |
| [dataforge-language](https://github.com/developing-extensions-for-vscode/dataforge-language) | Suporte completo à linguagem DataForge (.df) no VS Code: cores, trechos, erros sublinhados, autocompletar, depurador, testes, complexidade Big-O acima de cada ação, custo de cada import e 63 comandos. |
| [emoji-programming-languages-badges](https://github.com/developing-extensions-for-vscode/emoji-programming-languages-badges) | Selos do shields.io com emoji para linguagens e ferramentas, em forma de trechos do VS Code: digite o atalho no Markdown e o selo aparece pronto no README. |
| [fastify-snippets-for-vscode](https://github.com/developing-extensions-for-vscode/fastify-snippets-for-vscode) | Trechos prontos de Fastify para o VS Code: rotas, plugins, ganchos e esquemas de validação para montar uma API em Node.js com menos digitação. |
| [generate-python-project](https://github.com/developing-extensions-for-vscode/generate-python-project) | Extensão do VS Code que cria a estrutura completa de uma API REST em Flask com um comando, com integração com Docker e suporte a ORM. |
| [js-ultimate-snippets](https://github.com/developing-extensions-for-vscode/js-ultimate-snippets) | Trechos prontos de JavaScript, TypeScript e Node.js para o VS Code: escreva funções, classes, promessas e módulos com poucas letras. |
| [nest-essentials](https://github.com/developing-extensions-for-vscode/nest-essentials) | Pacote de extensões do VS Code para desenvolver com NestJS e Node.js em equipe: instale um item e tenha o ambiente pronto. |
| [nestjs-codes-vscode-theme](https://github.com/developing-extensions-for-vscode/nestjs-codes-vscode-theme) | Tema de cores para o VS Code inspirado no NestJS: claro no contraste, moderno e pensado para ler TypeScript por muitas horas. |
| [nestjs-snippets-for-vscode](https://github.com/developing-extensions-for-vscode/nestjs-snippets-for-vscode) | Trechos prontos de NestJS e Express para o VS Code, em 16 coleções: módulos, controladores, serviços, rotas e o que mais se repete ao montar uma API. |
| [nodejs-full-pack](https://github.com/developing-extensions-for-vscode/nodejs-full-pack) | Pacote de extensões do VS Code para quem desenvolve com Node.js: um item instala o conjunto de ferramentas para JavaScript e TypeScript no servidor. |
| [pack-extension-essentials](https://github.com/developing-extensions-for-vscode/pack-extension-essentials) | Pacote de extensões essenciais do VS Code para desenvolvimento e trabalho em equipe: instale um item e receba o conjunto pronto para usar. |
| [pp-ai-api](https://github.com/developing-extensions-for-vscode/pp-ai-api) | Extensão do VS Code que cria os arquivos básicos de um projeto Python com um comando, para começar uma API sem montar a estrutura à mão. |
| [pytrack-themes](https://github.com/developing-extensions-for-vscode/pytrack-themes) | 5 temas da PyTrack para o VS Code, com realce de sintaxe ajustado para Python: funções, classes, decoradores e textos com cores fáceis de distinguir. Grátis. |
| [slick-icon-theme](https://github.com/developing-extensions-for-vscode/slick-icon-theme) | Slick Icon Theme: tema de ícones para o VS Code, com desenhos para arquivos e pastas que ajudam a achar cada tipo de arquivo no explorador com um olhar. |
| [snippets-js-docstrings](https://github.com/developing-extensions-for-vscode/snippets-js-docstrings) | 43 comandos do VS Code para documentar JavaScript: insira @param, @returns e as demais marcas do JSDoc em funções, classes e módulos sem digitar tudo à mão. |
| [snippets-ts-docstrings](https://github.com/developing-extensions-for-vscode/snippets-ts-docstrings) | 43 comandos do VS Code para documentar TypeScript: insira @param, @returns e as demais marcas do TSDoc e do JSDoc em funções, classes e módulos sem digitar tudo à mão. |
| [the-best-commited-for-vscode](https://github.com/developing-extensions-for-vscode/the-best-commited-for-vscode) | Commits com emoji e Conventional Commits no VS Code: escolha o tipo e monte a mensagem sem sair do painel de controle de versão. Funciona com vários repositórios abertos. |
| [the-best-themes-for-programmers](https://github.com/developing-extensions-for-vscode/the-best-themes-for-programmers) | Coleção com 127 temas de cores para o VS Code, claros e escuros, para achar o contraste certo para cada tela e cada horário. Instale uma vez e troque quando quiser. |

### Em números

| | |
|---|---|
| **8** repositórios | **6** extensões prontas ou em desenvolvimento |
| **1** coleção de modelos para começar uma extensão nova | **1** site de documentação em Vue 3 |

### Anatomia de uma extensão

```mermaid
flowchart LR
  M["package.json<br/>comandos, menus, configurações"] --> A["activate()<br/>registra comandos e provedores"]
  A --> C["Comandos e atalhos"]
  A --> P["Provedores<br/>hover, diagnóstico, completar"]
  A --> W["Webview<br/>painéis em HTML, D3, Chart.js"]
  W <-->|postMessage| A
  A --> X["Serviços externos<br/>Gemini, Hadoop, SQLite"]
```

### Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![VS Code API](https://img.shields.io/badge/VS_Code_API-007ACC?style=flat-square&logo=vscodium&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=flat-square&logo=d3dotjs&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Apache Hadoop](https://img.shields.io/badge/Apache_Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Chrome Extensions](https://img.shields.io/badge/Chrome_Extensions-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

### Repositórios

#### Extensões do VS Code

| Repositório | O que tem | Acesso |
|---|---|---|
| [extension-algoritmos-and-complexidade](https://github.com/developing-extensions-for-vscode/extension-algoritmos-and-complexidade) | Algorithm Complexity Analyzer: extensão do VS Code que analisa a complexidade de algoritmos em tempo real, com notação Big-O, visualizações interativas em D3 e Chart.js, comparação entre linguagens, painel na Activity Bar e sugestões de otimização com Google Gemini. | público |
| [extension-for-devs](https://github.com/developing-extensions-for-vscode/extension-for-devs) | Extensão completa para VS Code com assistente de IA integrado ao Google Gemini 2.0, snippets avançados, temas, pets animados, dashboard interativo, clone rápido de repositórios e ferramentas para o ecossistema PetCareAI. | privado |
| [petcarescript-extension](https://github.com/developing-extensions-for-vscode/petcarescript-extension) | Extensão oficial do VS Code para a linguagem PetCareScript: realce de sintaxe, snippets, autocompletar, diagnóstico, execução de arquivos e temas. Publicada no Visual Studio Marketplace. | privado |
| [hadoop-data-studio](https://github.com/developing-extensions-for-vscode/hadoop-data-studio) | Hadoop Data Studio: extensão do VS Code com interface gráfica para gerenciar clusters Hadoop via Python, com dashboard do cluster em tempo real, explorador do HDFS, execução de jobs MapReduce e PySpark, upload e download de arquivos e modo simulado. | privado |
| [sqlite-pro](https://github.com/developing-extensions-for-vscode/sqlite-pro) | SQLite Pro: gerenciador de bancos SQLite em três versões (extensão do VS Code com webview, app desktop e SaaS em React) para abrir bancos, navegar tabelas, editar dados e executar consultas SQL. | privado |
| [extensions](https://github.com/developing-extensions-for-vscode/extensions) | Coleção de extensões do VS Code em diferentes estágios: modelos para começar, extensões em desenvolvimento e extensões prontas, em JavaScript e TypeScript com a API do VS Code. | privado |

#### Extensões de navegador

| Repositório | O que tem | Acesso |
|---|---|---|
| [extension-linkedin-navegador](https://github.com/developing-extensions-for-vscode/extension-linkedin-navegador) | Extensão de navegador que busca vagas no LinkedIn, compara cada vaga com o perfil do usuário e automatiza candidaturas Easy Apply com limites, pausas, painel de estatísticas, logs e parada de emergência. | privado |

#### Documentação

| Repositório | O que tem | Acesso |
|---|---|---|
| [doc-extension-algoritmos-complexidade](https://github.com/developing-extensions-for-vscode/doc-extension-algoritmos-complexidade) | Site de documentação da extensão Algorithm Complexity Analyzer para VS Code: instalação, guias de uso, exemplos e referência dos recursos, feito em Vue 3 com Vite e Vue Router e publicado na Vercel. | público |

### Como desenvolver

```bash
npm install -g yo generator-code   # gerador oficial de extensões
yo code                            # cria o esqueleto
npm install && npm run compile
# F5 no VS Code abre uma janela "Extension Development Host" com a extensão carregada
npx @vscode/vsce package           # gera o .vsix para instalar ou publicar
```

- Comece pelos modelos da coleção [extensions](https://github.com/developing-extensions-for-vscode/extensions).
- Chaves de API (Gemini e outras) ficam nas configurações do usuário ou no `SecretStorage` do VS Code, nunca no código.
- Webviews com `Content-Security-Policy` restrita e recursos locais via `asWebviewUri`.
- Automação de navegador com limites e pausas: respeite os termos de uso do site automatizado.

### Contato

[estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Developing Extensions for VS Code</sub>
