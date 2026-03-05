# 🔧 Setup de GitHub Workflows

## ⚠️ Problema

O token GitHub atual não tem permissão para criar/atualizar workflows. É necessário um token com escopo `workflow`.

## ✅ Solução

### Passo 1: Criar Personal Access Token com Escopo Workflow

1. Acesse: https://github.com/settings/tokens/new
2. Preencha os dados:
   - **Token name**: `Sajo2-CI-CD-Token`
   - **Expiration**: 90 days (ou sua preferência)
   - **Scopes**: Marque:
     - ✅ `repo` (acesso completo a repositórios)
     - ✅ `workflow` (gerenciar workflows)
     - ✅ `read:org` (ler dados da organização)

3. Clique em **"Generate token"**
4. **Copie o token** (você não poderá vê-lo novamente!)

### Passo 2: Fazer Push com o Novo Token

```bash
cd /home/ubuntu/fusion-sajo-app

# Fazer push com o novo token
GH_TOKEN="seu_novo_token_aqui" git push https://github.com/joaopedropassos/Sajo2.git main

# Ou configure como variável de ambiente
export GH_TOKEN="seu_novo_token_aqui"
git push https://github.com/joaopedropassos/Sajo2.git main
```

### Passo 3: Verificar Workflows

1. Acesse: https://github.com/joaopedropassos/Sajo2/actions
2. Você deve ver os workflows:
   - ✅ CI/CD Pipeline
   - ✅ Tests
   - ✅ TypeScript Check
   - ✅ Lint & Format
   - ✅ Build

---

## 📋 Workflows Criados

| Workflow | Arquivo | Triggers | Passos |
|----------|---------|----------|--------|
| **CI/CD Pipeline** | `.github/workflows/ci-cd.yml` | push, PR | Validate → Test → Build → Report |
| **Tests** | `.github/workflows/test.yml` | push, PR | Install → Test → Upload Coverage |
| **TypeScript Check** | `.github/workflows/typecheck.yml` | push, PR | Install → Type Check |
| **Lint & Format** | `.github/workflows/lint.yml` | push, PR | Install → Format Check |
| **Build** | `.github/workflows/build.yml` | push, PR | Install → Build → Verify |

---

## 🚀 Próximos Passos

Após fazer o push com sucesso:

1. **Configurar Proteção de Branch**
   - Acesse: Settings → Branches → Branch protection rules
   - Marque: "Require status checks to pass before merging"
   - Selecione todos os workflows

2. **Configurar Codecov** (opcional)
   - Acesse: https://codecov.io
   - Conecte seu repositório GitHub
   - Adicione badge ao README

3. **Monitorar Execuções**
   - Acesse: Actions tab
   - Veja status de cada workflow
   - Analise logs de falhas

---

## 🔐 Segurança

- ✅ Nunca commite tokens em repositórios
- ✅ Use variáveis de ambiente
- ✅ Revogue tokens quando não precisar mais
- ✅ Rotacione tokens regularmente (90 dias)

---

## 📞 Suporte

Se encontrar problemas:

1. Verifique se o token tem escopo `workflow`
2. Verifique se o token não expirou
3. Verifique se você é proprietário do repositório
4. Verifique logs em: https://github.com/joaopedropassos/Sajo2/actions

---

**Criado em:** 05/03/2026  
**Status:** Aguardando setup manual de token  
**Repositório:** joaopedropassos/Sajo2
