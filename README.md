# Lista de Revisão - Git e GitHub

Respostas da lista de revisão da disciplina **Gestão e Qualidade de Software**.

## Gabarito comentado

1. **b) Um sistema de controle de versão distribuído.** O Git registra a evolução de arquivos e permite que cada pessoa tenha uma cópia completa do histórico do repositório.
2. **d) Todas as opções anteriores.** O Git pode apoiar o gerenciamento de projetos, rastrear alterações e facilitar o trabalho colaborativo; seu foco direto é o controle de versão.
3. **c) Um local onde o Git armazena e controla as alterações de um projeto.** O repositório contém os arquivos do projeto e o histórico de versões mantido pelo Git.
4. **b) `git init`.** Inicializa um novo repositório Git no diretório atual.
5. **b) Um registro de alterações em um repositório local.** Um commit salva um conjunto identificado de alterações no histórico local.
6. **d) Uma linha de desenvolvimento separada que permite trabalhar em recursos sem afetar o código principal.** Uma branch permite desenvolver mudanças isoladamente até que estejam prontas para integração.
7. **c) `git merge`.** Integra as alterações de uma branch à branch atualmente selecionada.
8. **b) Um servidor de hospedagem para repositórios Git.** GitHub é uma plataforma online para hospedar repositórios Git e oferecer recursos de colaboração.
9. **d) Todas as opções anteriores.** O GitHub facilita encontrar projetos open source, integra-se a automações CI/CD e oferece recursos de colaboração em equipe.
10. **a) Uma solicitação para realizar um merge de uma branch no repositório principal.** Um pull request propõe mudanças para revisão e possível integração em outra branch.

## Comandos básicos

```bash
git init
git status
git add README.md
git commit -m "Adiciona respostas da lista de revisão"
git remote add origin https://github.com/SEU-USUARIO/lista-revisao-git-github.git
git branch -M main
git push -u origin main
```

## Referência

Lista de Revisão fornecida na atividade de Gestão e Qualidade de Software, professor Daniel Henrique Matos de Paiva.
