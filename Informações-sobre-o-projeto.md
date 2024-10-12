Aqui está o tutorial completo sobre os comandos básicos do Git em um único bloco Markdown:

```markdown
# Tutorial Básico de Comandos Git

Aprenda os comandos essenciais do Git com exemplos práticos.

## 1. `git init`
Inicializa um novo repositório Git em um diretório.

**Exemplo:**
```bash
git init
```
Isso cria uma pasta `.git` no diretório, transformando-o em um repositório Git.

## 2. `git clone`
Clona um repositório existente para o seu computador.

**Exemplo:**
```bash
git clone https://github.com/usuario/repositorio.git
```
Isso cria uma cópia local do repositório.

## 3. `git status`
Exibe o estado atual do repositório, mostrando arquivos modificados, adicionados ou prontos para commit.

**Exemplo:**
```bash
git status
```
Isso ajuda a ver quais arquivos precisam ser adicionados ou comprometidos.

## 4. `git add`
Adiciona arquivos ao **staging area**, preparando-os para o commit.

**Exemplo (adicionar um arquivo específico):**
```bash
git add arquivo.txt
```
**Exemplo (adicionar todos os arquivos modificados):**
```bash
git add .
```

## 5. `git commit`
Salva as alterações adicionadas no histórico do repositório com uma mensagem descritiva.

**Exemplo:**
```bash
git commit -m "Mensagem descritiva sobre as mudanças feitas"
```

## 6. `git push`
Envia as alterações feitas localmente para o repositório remoto.

**Exemplo:**
```bash
git push origin main
```
Aqui, `origin` é o nome padrão do repositório remoto, e `main` é a branch para onde as alterações serão enviadas.

## 7. `git pull`
Baixa as alterações mais recentes do repositório remoto e atualiza o repositório local.

**Exemplo:**
```bash
git pull origin main
```
Isso sincroniza o repositório local com as últimas alterações.

## 8. `git branch`
Mostra todas as branches do repositório ou cria uma nova branch.

**Exemplo (listar branches):**
```bash
git branch
```
**Exemplo (criar uma nova branch):**
```bash
git branch minha-nova-branch
```

## 9. `git checkout`
Muda para uma branch existente ou cria uma nova e muda para ela.

**Exemplo (mudar para uma branch existente):**
```bash
git checkout minha-nova-branch
```
**Exemplo (criar e mudar para uma nova branch):**
```bash
git checkout -b outra-branch
```

## 10. `git merge`
Mescla (combina) as mudanças de uma branch em outra.

**Exemplo:**
```bash
git merge minha-nova-branch
```
Isso combina as alterações da `minha-nova-branch` na branch atual.

## 11. `git log`
Exibe o histórico de commits no repositório.

**Exemplo:**
```bash
git log
```
Isso mostra uma lista detalhada dos commits feitos no repositório.

## 12. `git reset`
Desfaz mudanças locais ou redefine o estado do repositório.

**Exemplo (remover arquivos do staging):**
```bash
git reset arquivo.txt
```

## 13. `git stash`
Salva temporariamente as mudanças não comprometidas para que você possa trabalhar em outra coisa.

**Exemplo:**
```bash
git stash
```

Para aplicar as mudanças salvas:
```bash
git stash apply
```

## Conclusão
Esses são os comandos básicos para começar a trabalhar com Git. Com eles, você pode controlar suas versões de código de maneira eficiente e colaborativa.
```

Você pode copiar e colar esse texto em um arquivo `README.md` ou em qualquer editor Markdown.