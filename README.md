# Agilize LiveChat para Google Tag Manager Web

O arquivo `template.tpl` instala o chat da Agilize em uma página depois que o visitante autoriza o atendimento. Use uma única instalação do widget por página. Antes de ativar a tag, desative qualquer inclusão do mesmo script pelo tema, WordPress, HTML personalizado ou outro contêiner.

## Instalação

1. Na Agilize, acesse [Configuração LiveChat](https://my.agilize.app/messenger/chat/livechat). Escolha o canal do site e copie apenas o valor de `token` no [código de instalação do widget](https://agilize.app/docs/configuracao/canais-whatsapp-integracoes/configuracao-livechat-widget). O token identifica publicamente o canal. Nunca use uma chave de API ou senha na tag.
2. Em um contêiner **Web** do Google Tag Manager, abra **Modelos → Modelos de tag → Novo**. No menu do editor, selecione **Importar** e escolha o arquivo `template.tpl` extraído do ZIP. Execute os testes incluídos na aba **Testes**, confira as permissões e salve o modelo.
3. Crie uma variável da camada de dados para o campo `agilizeChatConsent` e um acionador de evento personalizado chamado `agilize_chat_consent`. Restrinja o acionamento aos sites e páginas do canal.
4. Em **Tags → Nova**, escolha **Agilize LiveChat**. Preencha **Token público do LiveChat** e selecione a variável em **Consentimento para o chat**. Use o acionador criado no passo 3. Deixe a frequência em **uma vez por evento** para permitir um novo disparo após a autorização.
5. Use **Visualizar** em homologação e execute o roteiro abaixo antes de publicar o contêiner.

## Consentimento

Configure a plataforma de consentimento do site para iniciar `functionality_storage` como `denied` antes das demais tags e aplicar a decisão do visitante pelo [modo de consentimento do Google](https://developers.google.com/tag-platform/security/guides/consent). Mantenha desativada qualquer opção de disparo que ignore o consentimento.

Na integração com a plataforma de consentimento, use a função abaixo após atualizar o estado de consentimento e concluir o carregamento da página. Passe o valor booleano da permissão específica de chat ao restaurar uma escolha anterior e a cada mudança da escolha.

```js
function informarConsentimentoDoChat (autorizado) {
  window.dataLayer = window.dataLayer || []
  window.dataLayer.push({
    event: 'agilize_chat_consent',
    agilizeChatConsent: autorizado === true ? 'granted' : 'denied'
  })
}
```

O modelo aceita apenas `'granted'` ou o valor booleano `true` e também verifica `functionality_storage`. Mantenha a variável ligada à decisão real do visitante. O [GTM pode interpretar um estado indefinido como permitido](https://developers.google.com/tag-platform/tag-manager/templates/api#isconsentgranted). A variável adicional bloqueia o carregamento quando ainda não há uma escolha explícita para o chat.

Ao revogar a permissão depois que o script já foi carregado, persista a recusa na plataforma de consentimento e recarregue a página. O modelo controla o carregamento inicial. Ele não encerra uma sessão já aberta.

## Validação em homologação

- **Sem decisão ou com recusa.** Confira na aba de rede do navegador que o LiveChat não foi solicitado. Uma tag concluída com sucesso também pode indicar que o carregamento foi dispensado por falta de autorização.
- **Após autorizar.** Confirme uma solicitação a `https://cdn.agilize.app/module/messenger/js/livechat.js` com o token público. Confira se a conversa de teste chega ao canal correto. O sucesso da tag confirma o carregamento do script, sem garantir a abertura ou o atendimento da conversa.
- **Novo disparo.** Repita o evento e confirme que aparece apenas uma instância do chat. A chave de carregamento do GTM agrupa chamadas simultâneas. A memória temporária do modelo impede reabertura do script e rejeita outro token na mesma página. Para mudar de canal, faça uma navegação completa.
- **Erro de rede.** Bloqueie o arquivo do widget nas ferramentas do navegador de homologação. Confira a falha da tag. Desbloqueie o arquivo e dispare o evento de consentimento novamente. O modelo permite uma nova tentativa sem criar repetições automáticas.

## Permissões e destinos

A tag lê apenas o consentimento funcional do GTM, usa memória temporária do modelo e injeta o script do LiveChat no caminho autorizado da Agilize. Os campos do modelo recebem somente o token público e a decisão sobre o chat.

O script instalado executa no contexto do site. A versão do widget consultada carrega o analisador do navegador em `cdn.jsdelivr.net` e a conversa em um iframe de `my.agilize.app`. O widget pode compartilhar o título e a URL completa da página com o atendimento. Exclua dos acionadores as páginas que contêm credenciais, dados pessoais ou informações sensíveis nesses campos. Revise as políticas de consentimento, conteúdo e privacidade do site, inclusive para essas dependências. Se usar uma política de segurança de conteúdo, valide no navegador os destinos permitidos para scripts e quadros.

## Suporte

Para relatar uma falha, abra uma [issue](https://github.com/agilizeapp/gtm-agilize-livechat/issues). Informe a etapa, o navegador e o resultado esperado. Oculte chaves, tokens e dados de atendimento.

O modelo usa a licença Apache 2.0. O serviço da Agilize e o widget remoto seguem os termos de uso do produto.
