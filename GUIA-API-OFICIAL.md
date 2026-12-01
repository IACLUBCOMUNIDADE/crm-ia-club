# WhatsApp pela API oficial da Meta

> **Para a pessoa técnica. Ainda não foi testado com uma conta real da Meta.** Use primeiro um número de teste, e não o principal da empresa. Os nomes dos menus podem mudar. Não compartilhe senhas, tokens ou chaves com a IA, em grupos ou em prints.

## Antes de instalar
- Servidor Linux com Docker, 4 GB de RAM (recomendação do projeto) e um domínio com HTTPS.
- Projeto no Supabase com backup adequado. O plano gratuito serve para testes, não para dados reais.
- Conta empresarial, aplicativo, conta do WhatsApp Business (WABA) e número de teste na Meta.
- Confirmação da [coexistência](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users), se o mesmo número também for usado no celular. Colar um token manualmente **não** ativa a coexistência.
- [Preços](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) conferidos e forma de pagamento definida.

## Cada empresa usa as próprias contas
| Item | De quem é |
|---|---|
| Conta empresarial, aplicativo, WABA, número e forma de pagamento na Meta | Da empresa que vai usar o CRM |
| Domínio, servidor, banco e backup | Da empresa, com uma pessoa técnica responsável |
| Senhas, tokens e chaves | Da empresa, em um gerenciador de senhas |
| Orientação e material da aula | IA Club |

**Não use o aplicativo, o número ou o token de outra pessoa, nem os do IA Club.** Para conectar números de clientes pelo cadastro incorporado da Meta, é preciso ser um parceiro habilitado.

## 1. Instalação: ainda não liberada
O instalador novo será publicado **depois dos testes com uma conta real da Meta e em um servidor**. **Não use os arquivos de instalação deste repositório, que são de julho, nem peça a uma IA para instalar esta cópia.**

Enquanto isso, prepare as contas da seção 2. As seções 3 a 5 mostram como serão a conexão e os testes.

**Sobre a WAHA:** o instalador oficial da versão testada inclui essa ferramenta de QR code. **Não conecte números a ela.**

## 2. Preparar a Meta
1. No painel para desenvolvedores, abra o aplicativo com o produto **WhatsApp**.
2. Guarde em um gerenciador de senhas:
   - **chave secreta do aplicativo:** Configurações do app → Básico;
   - **ID do número de telefone** e **ID da conta do WhatsApp Business:** WhatsApp → Configuração da API;
   - **token de acesso** de um usuário do sistema, com acesso ao aplicativo e à WABA e as permissões `whatsapp_business_messaging` e `whatsapp_business_management`.
3. Confirme na Meta se o aplicativo, o número e as permissões já podem ser usados fora do modo de teste.

## 3. Conectar ao CRM
1. Entre com a conta de dono da instalação e abra **Admin → API Oficial (Meta)**.
2. Cole a **chave secreta do aplicativo** e salve. O CRM gera o **token de verificação** e o mostra só uma vez. Guarde esse código.
3. No onboarding, escolha **“Tenho conta oficial na Meta”**. **Não escolha “Uso o WhatsApp no celular”, que leva ao QR code**, mesmo que a tela sugira essa opção.
   Se já concluiu o onboarding, abra **Conexões → API Oficial (Meta)**.
4. Preencha os dois IDs e o token de acesso. Clique em **Validar e conectar**.
5. O CRM tenta registrar o webhook do número. Se aparecer **Webhook pendente**, siga a tela: em **WhatsApp → Configuração → Webhook**, use o endereço e o token de verificação mostrados e assine os campos indicados.
6. O canal começa **em modo de teste**. Em **Conexões**, autorize só os números de teste. **Não libere para o público.**

## 4. Testar com a Meta de verdade
- [ ] O CRM mostra a etiqueta **API oficial** e o webhook está ativo
- [ ] Uma mensagem enviada por um celular autorizado aparece uma única vez no CRM
- [ ] A resposta chega ao celular e o status de entrega é atualizado
- [ ] Depois de 24 horas, a resposta comum é bloqueada na tela
- [ ] Um modelo aprovado pode ser enviado e a cobrança foi conferida
- [ ] **PARAR** bloqueia novas mensagens, e os pedidos feitos com outras palavras têm um processo
- [ ] Há uma forma clara de falar com uma pessoa, e o agente de IA foi testado
- [ ] Sem forma de pagamento, a equipe sabe o que acontece depois da franquia

**Integrações próprias também precisam respeitar as 24 horas.** A tela e as integrações com token têm bloqueio. No teste, uma chamada interna feita com a sessão de uma pessoa foi aceita depois desse prazo. Não crie automações por esse caminho.

## 5. Antes de usar dados reais
- [ ] Acessos e permissões testados com contas diferentes
- [ ] Backup completo do banco e dos arquivos, restaurado em outro ambiente
- [ ] Chaves de criptografia guardadas com segurança e separadas do backup
- [ ] Atualização testada em outro ambiente, com plano para voltar à versão anterior
- [ ] [Alertas de segurança](https://github.com/melgarafael/DeskcommCRM/security/advisories) revisados antes do uso e de cada atualização
- [ ] Revisão técnica e de privacidade concluída

A API oficial evita o risco de usar uma conexão não oficial. **Ela não garante que a conta nunca será limitada ou bloqueada.** Siga a [política do WhatsApp](https://whatsappbusiness.com/policy/). Não use este CRM para dados clínicos.
