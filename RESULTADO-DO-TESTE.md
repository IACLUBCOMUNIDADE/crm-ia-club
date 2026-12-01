# Resultado do teste: DeskcommCRM 1.130.0 (02/12/2026)

**Resultado: aprovado para demonstração com dados fictícios. Ainda não aprovado para uso com clientes.** **Esta página fala da versão 1.130.0 do projeto original, e não do código de julho deste repositório.** O teste foi local, com uma **Meta simulada**. A versão 1.131.0, lançada no mesmo dia, não foi testada. Nenhuma conta, mensagem ou número real foi usado.

## Ambiente
- Código da versão `v1.130.0`, commit `f64c4ee`. O aplicativo e o worker testados são da mesma versão. A imagem do agendador foi conferida, mas ele não foi executado.
- Banco Supabase local novo, com 249 tabelas. Todas tinham a proteção por linha (RLS) ativada. **Isso não prova, sozinho, que todas as regras estão corretas.**
- WAHA (QR code) e envio de relatórios de erro desligados.

## O que passou
| Teste | Resultado |
|---|---|
| Entrar e cadastrar o aplicativo da Meta pela tela | Passou |
| Token errado e número de outra conta | Recusados |
| Conectar o número oficial pela tela | Passou. No banco, o token não aparece em texto aberto |
| Registro do webhook (chamada ao simulador) | Passou |
| Verificação do webhook com código certo e errado | Aceita o certo e recusa o errado |
| Mensagem com assinatura falsa ou ausente | Recusada |
| Mensagem com assinatura válida | Entra no CRM e cria o contato |
| Mensagem repetida | Não duplica |
| Resposta e aviso de entrega | Passou no simulador |
| Depois de 24 horas | A tela bloqueia a resposta comum e pede um modelo aprovado |
| Cliente volta a escrever | A janela reabre |
| “PARAR” | Bloqueia o contato e o próximo envio testado |
| Outra empresa | Não leu contatos, conversas, mensagens, canais nem agentes da primeira |
| Base de conhecimento | A função que não conferia a empresa na versão de julho recusou a outra empresa |
| Duas funções do agente e da base de conhecimento | Usuários comuns não têm mais permissão para executá-las |
| Banco restaurado | Contagens iguais nos itens conferidos. Houve um erro em um recurso auxiliar de GraphQL |
| Instalador novo (ainda não publicado) | Exige confirmação, não usa uma pasta existente e recusa um commit diferente. Foi testado só até baixar e conferir o código |

## Pontos de atenção
1. **A tela inicial sugere o QR code a quem tem dúvida.** É preciso escolher “Tenho conta oficial na Meta”.
2. **O sistema exige os campos da WAHA mesmo no canal oficial.** Sem a WAHA, o canal oficial funcionou no teste, mas a verificação geral mostrou erro. O instalador oficial inclui a WAHA. Não conecte números a ela.
3. **Há um relato aberto de falha no QR code com a WAHA dessa versão** ([issue 5524](https://github.com/melgarafael/DeskcommCRM/issues/5524)). Não testamos o QR code.
4. **Nem todos os caminhos bloqueiam a resposta depois de 24 horas.** A tela bloqueou no teste. No código, as integrações com token também são bloqueadas, mas esse caso não foi testado. Uma chamada interna feita com a sessão de uma pessoa foi aceita e chegou ao simulador. Não use esse caminho em automações. Na Meta real, ainda é preciso confirmar o resultado.
5. Só testamos a palavra “PARAR”. Outras formas de pedir para sair precisam de teste e de um processo humano.

## O que ainda falta
- [ ] Testar conexão, entrega, modelos e cobrança com uma conta real da Meta
- [ ] Instalar em um servidor Linux com domínio e HTTPS
- [ ] Executar o agendador e testar o agente de IA e o atendimento humano
- [ ] Testar coexistência, se for usada, além de arquivos, áudio e reconexão
- [ ] Testar o backup oficial, a restauração dos arquivos, a atualização e a volta à versão anterior
- [ ] Testar perfis de acesso e fazer revisão de segurança e de privacidade
- [ ] Planejar e testar a migração da versão de julho

Não executamos todos os testes automáticos do projeto, nem teste de invasão. Veja as [imagens da tela](docs/ia-club/evidencias). A conversa foi preparada para a demonstração depois dos testes.
