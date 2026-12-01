# Comece aqui: CRM IA Club

> ## ⚠️ Em revisão: não instale esta versão
> **Atualizado em 02/12/2026.** O código desta página é de julho de 2026 e não deve ser usado em novas instalações. Faltam correções de segurança, e o instalador antigo podia combinar um banco de julho com um aplicativo mais novo. Uma versão atualizada do projeto original, com a **API oficial do WhatsApp**, já passou no [teste local](RESULTADO-DO-TESTE.md), feito com dados fictícios e uma Meta simulada. **Ela ainda não foi liberada:** faltam os testes com uma conta real da Meta e em um servidor.
>
> **Tem um prompt ou guia antigo, inclusive da biblioteca do IA Club? Não use.** Os guias que pedem QR code, WAHA ou dados reais estão desatualizados.
>
> Enquanto isso, use este guia para escolher o CRM certo para o seu momento.

## Já instalou?
1. **Não rode o `update.sh` nem baixe novas imagens** desta versão.
2. Peça a uma pessoa técnica para fazer um backup completo e **testar a restauração em outro ambiente**.
3. Se o sistema atende mais de uma empresa, ou se outras pessoas têm acesso, **suspenda o uso com dados reais até a revisão**.
4. Peça para revisar os acessos, trocar os segredos internos e conferir se eles aparecem nos registros do servidor. **Não troque as chaves de criptografia sem um plano**: isso pode deixar dados salvos ilegíveis.
5. Se o WhatsApp foi conectado por QR code não oficial, avalie desconectá-lo. Planeje a mudança antes, para não perder atendimentos.
6. Aguarde as instruções de migração. **Não instale outra versão por cima.**

Não publique senhas, chaves, conversas ou dados de clientes em issues, grupos ou comunidades.

## Qual CRM faz sentido para você?
| | CRM pronto (ex.: HubSpot) | CRM instalável (ex.: DeskcommCRM) | Planilha |
|---|---|---|---|
| **Para quem** | A maioria de quem está começando | Quem tem um processo definido e suporte técnico | Quem ainda está validando a oferta |
| **Para começar** | Criar a conta e configurar | Servidor, domínio, banco de dados e configuração | Abrir e preencher |
| **Quem mantém o sistema** | O fornecedor. Você cuida dos acessos e dos dados | Você ou a pessoa técnica que você contratar | Você |
| **Vantagens** | Começo rápido e menos manutenção | Mais controle e personalização | Simples |
| **Limites** | Recursos e custos dependem do plano | Segurança, backup e atualizações são sua responsabilidade | Mais trabalho manual |
| **Custo** | Plano gratuito com limites e planos pagos | A licença é gratuita. Servidor, banco, IA, mensagens e suporte podem ser pagos | Baixo |
| **WhatsApp** | Depende do plano | Prefira a API oficial. Exige conta na Meta e configuração | Registro manual |

**Escolha a planilha** se você ainda está validando o que vende.
**Escolha um CRM pronto** se quer organizar contatos, propostas e tarefas sem cuidar de um sistema.
**Avalie um CRM instalável** só se responder **sim** a estas cinco perguntas:
1. Uso um processo de vendas definido?
2. Sei o que a ferramenta pronta não resolve?
3. Há uma pessoa técnica responsável por segurança e atualizações?
4. O backup será restaurado em um teste?
5. Consigo exportar meus dados e voltar para outra ferramenta?

## Opção 1: começar com a HubSpot
1. Crie a conta em [hubspot.com/products/crm](https://www.hubspot.com/products/crm). Não confunda o plano gratuito com um teste pago.
2. Ative a verificação em duas etapas. Cada pessoa deve ter o próprio acesso.
3. Defina etapas simples, como: Interesse confirmado → Conversa marcada → Proposta enviada → Em decisão → Ganha ou Perdida. Se a conta não permitir mudar as etapas, use as existentes e anote o significado de cada uma.
4. Crie um contato fictício, um negócio e uma tarefa com data. Teste uma venda ganha e uma perdida.
5. Importe primeiro cinco contatos e confira os campos. Só depois importe o restante.
6. Toda oportunidade aberta precisa de **próximo passo, data e responsável**.

Veja também o [guia da HubSpot](GUIA-HUBSPOT.md), com um teste de uma semana.

**HubSpot e WhatsApp:** a [integração nativa](https://knowledge.hubspot.com/inbox/connect-whatsapp-to-the-conversations-inbox) exige Marketing Hub ou Service Hub, no plano Professional ou Enterprise. No gratuito, continue atendendo pelo WhatsApp Business e registre um resumo e a próxima tarefa na HubSpot.

**HubSpot e IA:** há conectores para [Claude](https://www.hubspot.com/claude/connector) e [ChatGPT](https://www.hubspot.com/chatgpt). Comece só pela leitura, com dados fictícios, e confira os recursos da sua conta. Aprove cada alteração antes que ela seja feita.

## Opção 2: CRM instalável com a API oficial
Veja o [guia da API oficial](GUIA-API-OFICIAL.md) para preparar as contas. **Ainda não instale pelo IA Club.** Quando a nova versão for liberada, você vai precisar de:
- uma pessoa técnica responsável;
- um servidor, um domínio com HTTPS e um banco de dados;
- uma conta empresarial, um aplicativo e um número na plataforma do WhatsApp da Meta;
- uma forma de pagamento para as mensagens cobradas;
- uma chave de IA, só se for usar o agente.

### O que muda com a API oficial
- **Ela evita o risco de conectar um app não oficial, mas não garante que a conta nunca será bloqueada.** A conta ainda pode ser limitada ou bloqueada se descumprir as [regras do WhatsApp](https://whatsappbusiness.com/policy/).
- Fale apenas com quem forneceu o contato e aceitou receber mensagens. Respeite os pedidos para parar.
- A janela de atendimento dura 24 horas a partir da última mensagem do cliente. Fora dela, em geral é preciso usar um modelo aprovado.
- Se usar automação, ofereça um caminho claro para falar com uma pessoa.
- A cobrança é **por mensagem**. Desde 01/10/2026, cada número tem 1.000 mensagens de serviço gratuitas por mês. Depois há cobrança, e os modelos têm outras regras. Sem forma de pagamento, as mensagens de serviço deixam de ser entregues após a franquia. Confira a [página de preços da Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing).
- Para usar o mesmo número no app WhatsApp Business e na API, é preciso ter acesso à [coexistência](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users), feita por um parceiro habilitado. Alguns recursos mudam, e os grupos do app não aparecem na API. **Não conecte seu número principal sem confirmar isso.**
- A [API de grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups) tem requisitos e limites próprios.

### QR code não oficial
**Não recomendamos no número do seu negócio.** O WhatsApp informa que [apps não oficiais violam os Termos](https://faq.whatsapp.com/1217634902127718) e podem causar bloqueio temporário ou definitivo. Outro número protege o principal, mas também pode ser bloqueado. Enviar devagar ou "aquecer" o número não elimina o risco.

Nem todo QR code é não oficial. Pergunte ao fornecedor: **"Vocês usam a WhatsApp Business Platform, da Meta?"** Peça a resposta por escrito.

## Privacidade e dados sensíveis
- Colete só o necessário e defina quem pode acessar, por quanto tempo os dados ficam guardados e como atender pedidos de correção ou exclusão.
- **Um servidor no Brasil não garante que todos os dados fiquem no país.** Banco, IA, mensagens e relatórios de erro podem usar outros fornecedores. Busque orientação jurídica para o seu caso.
- **Não guarde exames, sintomas, prontuários ou outros dados clínicos neste CRM.** Esse uso exige uma solução e uma avaliação especializadas.

## Antes da nova versão ser liberada
- [ ] Aplicativo, serviços e banco na mesma versão publicada, sem usar `latest`
- [x] Aplicativo, worker e banco da versão 1.130.0 testados localmente com dados fictícios e uma Meta simulada
- [ ] Instalação limpa em um servidor
- [ ] API oficial testada com uma conta real da Meta
- [ ] Acessos, pedido para parar, backup e restauração testados
- [ ] Atualização e migração testadas
- [ ] Revisão técnica independente

## Créditos e suporte
Baseado no [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM), criado por Rafael Melga e mantido com a comunidade, sob [licença MIT](LICENSE). Este repositório é uma adaptação do IA Club, e não a versão oficial do projeto.

Alunos podem tirar dúvidas nos canais do IA Club. Para vulnerabilidades do projeto original, use o [relato privado](https://github.com/melgarafael/DeskcommCRM/security/advisories/new). Não abra uma issue pública.

*Não ensino teoria — construo junto com você.*
