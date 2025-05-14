# Guia de Configuração de Secrets

## Variáveis Necessárias

| Variável | Descrição | Obrigatória | Exemplo |
|----------|-----------|-------------|---------|
| `OPENAI_API_KEY` | Chave para API do OpenAI Whisper | Sim | sk-... |
| `MONGODB_URI` | URL de conexão com MongoDB Atlas | Sim | mongodb+srv://... |
| `REDIS_URL` | URL para conexão Redis | Não | redis://... |
| `NEXTAUTH_SECRET` | Segredo para criptografia JWT | Sim | 32 caracteres aleatórios |
| `NEXTAUTH_URL` | URL base da aplicação | Sim | http://localhost:3000 |

## Como Configurar

1. **Localmente**:
   - Copie `.env.local.example` para `.env.local`
   - Preencha com seus valores reais

2. **No GitHub**:
   - Acesse Settings → Secrets → Actions
   - Adicione cada variável como New Repository Secret

## Boas Práticas

- Nunca comite arquivos `.env` no Git
- Gere `NEXTAUTH_SECRET` com: `openssl rand -base64 32`
- Restrinja permissões das chaves de API
- Atualize os valores ao rotacionar credenciais
