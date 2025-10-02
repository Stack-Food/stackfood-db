# 🍔 StackFood Database

[![Deploy SQL Scripts](https://github.com/Stack-Food/stackfood-db/actions/workflows/deploy.yml/badge.svg)](https://github.com/Stack-Food/stackfood-db/actions/workflows/deploy.yml)

Repositório dedicado ao gerenciamento do banco de dados do sistema StackFood, incluindo scripts SQL, migrações e automação de deploy para Amazon RDS.

## 🎯 Sobre o Projeto

Este repositório contém toda a estrutura de banco de dados do StackFood, incluindo:

- 📊 **Esquema do banco de dados** (tabelas, índices, constraints)
- 🔄 **Migrações do Entity Framework Core**
- 🚀 **Automação de deploy via GitHub Actions**
- 🛡️ **Validações de segurança para scripts SQL**
- 📋 **Documentação de configuração**

## 🏗️ Estrutura do Banco

O banco StackFood utiliza **PostgreSQL** e contém as seguintes entidades principais:

### Tabelas Principais

| Tabela           | Descrição                                                |
| ---------------- | -------------------------------------------------------- |
| `customer`       | Dados dos clientes (nome, email, CPF)                    |
| `products`       | Catálogo de produtos (nome, descrição, preço, categoria) |
| `orders`         | Pedidos dos clientes                                     |
| `payments`       | Informações de pagamentos (integração com gateway)       |
| `product_orders` | Itens dos pedidos (relacionamento N:N)                   |

### Relacionamentos

```
customer (1) ←→ (N) orders
orders (1) ←→ (1) payments
orders (1) ←→ (N) product_orders
products (1) ←→ (N) product_orders
```

## 🚀 Deploy Automático

### Como Funciona

O deploy é realizado automaticamente via **GitHub Actions** quando:

- 📝 **Push** para `main` com mudanças em `sql/`
- 🎯 **Execução manual** via workflow dispatch (botão "Run workflow")

### Fluxo Simples

1. **Validação** → Verifica sintaxe e operações perigosas
2. **Conexão** → Testa conexão com o banco RDS
3. **Backup** → Cria backup automático (se o banco não estiver vazio)
4. **Deploy** → Executa os scripts SQL em ordem alfabética
5. **Verificação** → Confirma que as tabelas foram criadas

### Um Ambiente Único

- 🏗️ **Banco único**: Conecta diretamente no seu RDS provisionado pelo Terraform
- ⚡ **Deploy simples**: Sem complexidade de múltiplos ambientes
- 🔧 **Execução manual**: Sempre disponível via GitHub Actions

## ⚙️ Configuração

### Configurar Secrets

Veja o arquivo [`DEPLOYMENT_SETUP.md`](./DEPLOYMENT_SETUP.md) para configuração completa dos secrets do GitHub.

**Secrets Principais:**

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
DB_HOST
DB_NAME
DB_USER
DB_PASSWORD
# (ver documentação completa)
```

### Estrutura de Arquivos SQL

```
sql/
└── database.sql          # Script principal com todas as tabelas
```

## 🛡️ Segurança

### Validações Automáticas

- ✅ Verificação de sintaxe SQL
- ✅ Detecção de operações perigosas
- ✅ Backup automático antes do deploy
- ✅ Rollback via backups
- ✅ Verificação pós-deploy

### Operações Bloqueadas

- `DROP DATABASE`
- `DROP SCHEMA`
- `TRUNCATE TABLE`
- `DELETE` sem `WHERE`
- `UPDATE` sem `WHERE`

## 📖 Como Usar

### 1. Deploy Automático

```bash
# Fazer mudanças nos scripts SQL
git add sql/
git commit -m "feat: add customer index"
git push origin main
```

### 2. Deploy Manual

```bash
# Via GitHub UI
Actions > Deploy SQL Scripts to RDS > Run workflow
```

### 3. Validação Local

```bash
# Executar validação local
./.github/scripts/validate-sql.sh
```

## 🔄 Monitoramento

### Logs de Deploy

Verifique os logs em:

```
GitHub > Actions > Deploy SQL Scripts to RDS
```

### Verificação Manual

```sql
-- Conectar no banco
psql -h your-rds-endpoint -U deploy_user -d stackfood

-- Verificar tabelas
\dt

-- Histórico de migrações
SELECT * FROM "__EFMigrationsHistory" ORDER BY "MigrationId";
```

## 🆘 Troubleshooting

### Problemas Comuns

| Erro              | Solução                                  |
| ----------------- | ---------------------------------------- |
| Connection failed | Verificar Security Groups e credenciais  |
| Permission denied | Verificar permissões do usuário no banco |
| Script failed     | Verificar sintaxe SQL e logs detalhados  |
| Timeout           | Otimizar scripts ou aumentar timeout     |

### Rollback

```bash
# Via backup automático
aws s3 cp s3://bucket/backup.sql .
psql -h endpoint -U user -d db < backup.sql

# Via git revert
git revert <commit-hash>
git push origin main
```

## ✅ Checklist de Deploy

Antes de fazer o primeiro deploy:

- [ ] ✅ RDS provisionado pelo Terraform
- [ ] 🔐 Secrets configurados no GitHub
- [ ] � Conectividade testada (Security Groups)
- [ ] � Usuário de deploy criado no banco
- [ ] � Script SQL na pasta `sql/`
- [ ] 🧪 Primeira execução manual realizada

## 🤝 Contribuindo

1. **Fork** o repositório
2. **Crie** uma branch para sua feature
3. **Teste** em staging primeiro
4. **Abra** um Pull Request
5. **Aguarde** aprovação para produção

## 📚 Documentação

- 📖 [Configuração de Deploy](./DEPLOYMENT_SETUP.md)
- 🛡️ [Script de Validação](./.github/scripts/validate-sql.sh)
- ⚙️ [GitHub Action](/.github/workflows/deploy.yml)

## 🏷️ Versioning

Este projeto usa versionamento semântico. Para releases:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## 📄 Licença

Este projeto é parte do sistema StackFood - FIAP.

---

**🍔 StackFood Team** - _Transformando pedidos em experiências!_
