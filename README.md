# Guia Rápido: Gerenciamento de Alterações com Git

Este guia prático apresenta os comandos essenciais para iniciar, monitorar e versionar alterações em um projeto de software utilizando o Git.

---

## 1. Ciclo de Vida do Git (Fluxo Básico)

No Git, os arquivos passam por três estados principais antes de serem salvos permanentemente na nuvem:
1. **Working Directory:** Onde você cria e edita seus arquivos localmente.
2. **Staging Area (Index):** A área de preparação onde você seleciona quais alterações farão parte do próximo "print" do código.
3. **Local Repository:** Onde o histórico de alterações é salvo localmente no seu computador.

---

## 2. Comandos Essenciais

### Inicialização e Configuração
*   `git init`: Inicializa um repositório Git local na pasta atual.
*   `git clone <url>`: Clona um repositório remoto já existente para a sua máquina.

### Monitoramento e Preparação
*   `git status`: Exibe o estado atual do repositório (quais arquivos foram modificados, deletados ou que ainda não estão sendo rastreados).
*   `git diff`: Mostra as alterações exatas feitas nas linhas dos arquivos antes de adicioná-los à área de preparação.
*   `git add <nome-do-arquivo>`: Adiciona um arquivo específico à *Staging Area*.
*   `git add .`: Adiciona **todas** as alterações e novos arquivos da pasta atual de uma vez só.

### Versionamento Local
*   `git commit -m "Mensagem descritiva"`: Grava o instantâneo (*snapshot*) das alterações que estavam na *Staging Area* no repositório local. 
    > **Dica:** Use mensagens claras e no imperativo (ex: `feat: adiciona tela de login` ou `docs: cria guia do git`).

### Sincronização Remota
*   `git remote add origin <url>`: Vincula o seu repositório local a um repositório remoto (como o GitHub).
*   `git push -u origin <nome-da-branch>`: Envia os commits locais para o servidor remoto. O parâmetro `-u` define a branch padrão para os próximos envios.
*   `git pull`: Puxa e integra as alterações do repositório remoto para a sua máquina local (essencial para trabalhar em equipe).

---

## 3. Resumo do Fluxo Diário de Trabalho

Para salvar qualquer alteração no seu dia a dia, o fluxo padrão se resume a três passos simples no terminal:

```bash
git add .
git commit -m "Explique brevemente o que foi feito"
git push