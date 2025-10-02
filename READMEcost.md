markdown# AWS Cost Monitoring Workflow - n8n

Sistema automatizado para monitoramento de custos AWS com alertas via Telegram e armazenamento em PostgreSQL.

---

## 📋 Pré-requisitos

- n8n instalado e rodando (self-hosted ou cloud)
- Conta AWS com permissões de Cost Explorer
- Bot do Telegram configurado
- PostgreSQL acessível
- AWS CLI instalado no container do n8n

---

## 🔧 Instalação do Workflow

### 1. Importar o workflow no n8n

1. Acesse sua instância n8n
2. Vá em **Workflows** → **Add workflow** → **Import from File**
3. Importe o arquivo `Custo AWS.json`

---

## 🔑 Credenciais Necessárias

### AWS Credentials

**Onde obter:**
1. Acesse AWS Console → **IAM** → **Users**
2. Selecione seu usuário (ou crie um novo)
3. Vá em **Security credentials** → **Create access key**
4. Copie a **Access Key ID** e **Secret Access Key**

**Permissões IAM necessárias:**
Anexe esta policy ao usuário IAM:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ce:GetCostAndUsage",
                "ce:GetCostForecast",
                "ce:GetDimensionValues",
                "ce:GetTags"
            ],
            "Resource": "*"
        }
    ]
}
Configuração no Docker:
As credenciais AWS devem estar configuradas como variáveis de ambiente no container do n8n:
bashAWS_ACCESS_KEY_ID=AKIAV5AJXYL...
AWS_SECRET_ACCESS_KEY=T+NUGnd0/JbEC7...
AWS_DEFAULT_REGION=us-east-1

PostgreSQL
Informações necessárias:

Host/IP do servidor PostgreSQL
Porta (padrão: 5432)
Nome do banco de dados
Usuário
Senha

Configurar no n8n:

Vá em Settings → Credentials → Add Credential
Selecione Postgres
Preencha:

Host: Endereço do servidor
Database: Nome do banco
User: Usuário do PostgreSQL
Password: Senha
Port: 5432


Clique em Save


Telegram Bot
Como criar o bot:

Abra o Telegram e fale com @BotFather
Envie /newbot
Escolha um nome e username para o bot
Copie o token fornecido (formato: 1234567890:ABCdefGHIjklMNOpqrsTUVwxyz)

Como obter seu Chat ID:

Fale com @userinfobot no Telegram
O bot retornará seu ID (ex: 123456789)

Configurar no n8n:

Vá em Settings → Credentials → Add Credential
Selecione Telegram
Cole o Access Token do bot
Clique em Save


⚙️ Configuração do Workflow
1. Configurar o nó "Configuration1"
Abra o nó Configuration1 no workflow e configure:
CampoTipoValor SugeridoDescriçãobudget_limit_monthlyNumber1000Orçamento mensal em USDbudget_alert_threshold_warningNumber50% para alerta de avisobudget_alert_threshold_criticalNumber80% para alerta críticotelegram_chat_idString123456789Seu Chat ID do Telegram
Exemplo de configuração:
budget_limit_monthly: 1000
budget_alert_threshold_warning: 50
budget_alert_threshold_critical: 80
telegram_chat_id: 123456789

2. Verificar credenciais nos nós PostgreSQL
Certifique-se de que todos os nós PostgreSQL estão usando a credencial correta:

Save to PostgreSQL1
Calculate Daily Total1
Top 5 Services
Month-to-Date Total
Save Alert History1


3. Configurar credencial do Telegram
No nó Send Telegram:

Selecione a credencial do Telegram que você criou
Certifique-se de que o Chat ID está correto


4. Ajustar o Schedule (opcional)
O workflow está configurado para rodar a cada hora. Para alterar:

Abra o nó Daily Cost Collection - 8AM1
Configure conforme necessário:

Hourly: A cada hora
Daily: Uma vez por dia (recomendado: 8h da manhã)
Weekly: Uma vez por semana
Monthly: Uma vez por mês




🗄️ Estrutura do Banco de Dados
O workflow cria automaticamente estas tabelas:
daily_costs
Armazena custos diários por serviço:

id: Identificador único
date: Data do custo
service_name: Nome do serviço AWS
region: Região AWS
amount: Valor em USD
usage_quantity: Quantidade de uso
unit: Unidade de medida
created_at: Data de criação do registro

budget_alerts
Armazena histórico de alertas:

id: Identificador único
date: Data do alerta
budget_limit: Limite de orçamento
mtd_cost: Custo acumulado no mês
budget_percentage: Percentual usado
alert_level: Nível do alerta (normal/warning/critical)
projected_monthly_cost: Projeção de custo mensal
created_at: Data de criação do registro


📊 Como funciona
Fluxo do Workflow
1. [Trigger Schedule] - Executa automaticamente
   ↓
2. [Configuration] - Carrega configurações
   ↓
3. [Calculate Dates] - Calcula datas (ontem)
   ↓
4. [Fetch AWS Costs] - Busca custos via AWS CLI
   ↓
5. [Parse CLI Output] - Processa JSON da AWS
   ↓
6. [Save to PostgreSQL] - Salva detalhes no banco
   ↓
   ├─→ [Calculate Daily Total] - Total do dia
   ├─→ [Top 5 Services] - Top 5 serviços
   └─→ [Month-to-Date Total] - Total do mês
       ↓
7. [Merge] - Combina resultados
   ↓
8. [Analyze Budget] - Analisa orçamento
   ↓
9. [Should Alert?] - Verifica se deve alertar
   ↓
10. [Format Message] - Formata mensagem
    ↓
    ├─→ [Send Telegram] - Envia alerta
    └─→ [Save Alert History] - Salva histórico
Níveis de Alerta
NívelCondiçãoAçãoNormal< 50% do orçamentoSem alertaWarning≥ 50% do orçamentoEnvia alertaCritical≥ 80% do orçamentoEnvia alerta crítico

🧪 Testando o Workflow
1. Teste manual

Abra o workflow
Clique em Execute Workflow (canto superior direito)
Acompanhe a execução de cada nó
Verifique se recebeu a mensagem no Telegram

2. Verificar banco de dados
Execute estas queries no PostgreSQL:
sql-- Ver custos salvos
SELECT * FROM daily_costs ORDER BY date DESC LIMIT 10;

-- Ver alertas
SELECT * FROM budget_alerts ORDER BY date DESC LIMIT 10;

-- Total por serviço
SELECT service_name, SUM(amount) as total 
FROM daily_costs 
WHERE date >= DATE_TRUNC('month', CURRENT_DATE)
GROUP BY service_name 
ORDER BY total DESC;

🚨 Troubleshooting
"aws: command not found"
Problema: AWS CLI não está instalado no container do n8n.
Solução: Certifique-se de que o AWS CLI está instalado no container. Se estiver usando Docker, adicione ao Dockerfile:
dockerfileFROM n8nio/n8n:latest
USER root
RUN apk add --no-cache python3 py3-pip && \
    pip3 install awscli --break-system-packages
USER node

"Unable to locate credentials"
Problema: Credenciais AWS não estão disponíveis no container.
Solução: Verifique se as variáveis de ambiente estão configuradas:

AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_DEFAULT_REGION


"AccessDeniedException"
Problema: Usuário IAM não tem permissões para Cost Explorer.
Solução: Adicione a policy IAM com permissões ce:GetCostAndUsage (veja seção de credenciais AWS).

Telegram não envia mensagem
Problemas possíveis:

Token do bot incorreto
Chat ID incorreto
Você não iniciou conversa com o bot

Solução:

Verifique o token no BotFather
Confirme seu Chat ID com @userinfobot
Envie /start para o bot no Telegram


PostgreSQL connection failed
Solução:

Verifique se o PostgreSQL está acessível
Teste credenciais manualmente
Verifique firewall/security groups
Confirme que o banco de dados existe


📈 Customizações
Alterar período de análise
No nó Calculate Dates, modifique:
javascript// Para buscar últimos 7 dias:
const startDate = new Date(today);
startDate.setDate(startDate.getDate() - 7);

// Para buscar mês atual:
const startDate = new Date(today.getFullYear(), today.getMonth(), 1);
Adicionar mais métricas
No nó Fetch AWS Costs (CLI), adicione métricas:
bash--metrics UnblendedCost UsageQuantity AmortizedCost NetUnblendedCost
Personalizar mensagem do Telegram
Edite o nó Format Message para customizar o texto enviado.

📝 Variáveis de Ambiente Necessárias
VariávelObrigatóriaDescriçãoExemploAWS_ACCESS_KEY_IDSimAccess Key da AWSAKIAV5AJXYL...AWS_SECRET_ACCESS_KEYSimSecret Key da AWST+NUGnd0/...AWS_DEFAULT_REGIONSimRegião padrãous-east-1ID_FIN_BOTOpcionalChat ID do Telegram123456789

🔐 Segurança

Credenciais armazenadas como variáveis de ambiente
Credenciais do n8n criptografadas
Comunicação com AWS via HTTPS
Token do Telegram protegido
Nunca compartilhe o arquivo JSON com credenciais hardcoded


📚 Recursos

AWS Cost Explorer API
n8n Documentation
Telegram Bot API
PostgreSQL Documentation


Checklist de Instalação

 n8n instalado e acessível
 AWS CLI instalado no container
 Credenciais AWS criadas com permissões corretas
 Bot do Telegram criado
 PostgreSQL configurado e acessível
 Workflow importado no n8n
 Credenciais PostgreSQL configuradas no n8n
 Credenciais Telegram configuradas no n8n
 Nó Configuration1 configurado
 Teste manual executado com sucesso
 Workflow ativado


Versão: 1.0
Última atualização: Outubro 2025
Tentar novamente