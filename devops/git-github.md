# Git & GitHub — Cheatsheet

Comandos do dia a dia, incluindo a CLI oficial do GitHub (`gh`).

## Básico

```bash
git status
git add <arquivo>            # ou git add -A
git commit -m "mensagem"
git push
git pull --rebase
git log --oneline --graph --all -20
git diff                     # não staged
git diff --staged            # staged
```

## Branches

```bash
git switch -c feature/nova-coisa
git switch main
git branch -a
git merge feature/nova-coisa
git rebase main              # reaplica commits sobre a main
git branch -d feature/nova-coisa
```

## Desfazer sem pânico

```bash
git restore <arquivo>                # descarta mudança local
git restore --staged <arquivo>       # tira do stage
git commit --amend                   # corrige último commit (não publicado)
git reset --soft HEAD~1              # desfaz commit, mantém mudanças staged
git revert <commit>                  # desfaz com novo commit (seguro p/ publicado)
git stash && git stash pop           # guarda e recupera trabalho em andamento
git reflog                           # histórico de HEAD: salva quase tudo
```

## Remotos e sincronização

```bash
git remote -v
git fetch origin
git pull --rebase origin main
git push -u origin feature/nova-coisa
git push --force-with-lease          # force seguro após rebase
```

## GitHub CLI (`gh`)

```bash
gh auth login
gh repo clone <owner>/<repo>
gh repo view --web

gh pr create --fill
gh pr list
gh pr view <numero> --web
gh pr checkout <numero>
gh pr merge <numero> --squash --delete-branch

gh issue list
gh issue create --title "..." --body "..."

gh run list
gh run watch
gh release create v1.0.0 --generate-notes
```

## Dicas

- Mensagem de commit no imperativo: `Add Azure cheatsheet`, `Fix login timeout`.
- Nunca `push --force` em branch compartilhada; `--force-with-lease` no máximo.
- `.gitignore` não ignora arquivo já versionado: `git rm --cached <arquivo>`.
