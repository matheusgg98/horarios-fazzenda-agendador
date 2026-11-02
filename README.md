# Agendador do Horários Fazzenda

Este repositório só agenda os alarmes do app [Controle de Horas](https://app-controle-de-horas.vercel.app). Ele não contém o código do app.

A cada 5 minutos, o GitHub Actions chama `https://app-controle-de-horas.vercel.app/api/cron/reminders` com o segredo `CRON_SECRET`. O app envia as notificações de chegada e saída que estiverem no horário. Sem o segredo, a chamada é recusada.

- **Segredo:** `CRON_SECRET` (Settings → Secrets and variables → Actions) precisa ser igual à variável `CRON_SECRET` do projeto na Vercel. Para trocar, altere nos dois lugares.
- **Rodar agora:** aba Actions → Lembretes → Run workflow.
- **Manutenção:** no dia 1 de cada mês, um commit vazio mantém o repositório ativo, porque o GitHub pausa agendamentos de repositórios públicos sem atividade por 60 dias.
- **Atraso:** o GitHub pode atrasar execuções agendadas em alguns minutos.
