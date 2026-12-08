# Mapeamento Completo — Documentação da Plataforma do WhatsApp Business (Meta)

- **Fonte oficial:** [Meta for Developers — Plataforma do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview)
- **Arquivo nativo para XMind:** `whatsapp-business-platform-meta.xmind` (contém 3 abas, 21 imagens embutidas, links clicáveis e notas explicativas).
- **Como usar no XMind:** Abra `whatsapp-business-platform-meta.xmind` diretamente no XMind Desktop ou XMind Web (ou importe este arquivo `.md` via `Arquivo > Importar > Markdown`).

---

<!-- ABA: 1. Guias da Plataforma -->
# [Plataforma do WhatsApp Business (Meta)](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview)

> Portal central da Plataforma do WhatsApp Business (Meta for Developers).
>
> Reúne APIs de nível empresarial para mensagens, ligações VoIP, catálogos, pagamentos, WhatsApp Flows, cadastro incorporado (Embedded Signup) e gerenciamento de contas em escala.
>
> • Principais APIs: API de Nuvem (Cloud API), API de Mensagens de Marketing (MM API), API de Gerenciamento de Negócios e API de Ligações.
> • Demonstração interativa oficial: Jasper's Market.

![Plataforma do WhatsApp Business (Meta)](assets/diagram_platform_architecture.png)

## Visão geral

> Fundamentos essenciais da plataforma antes de iniciar o desenvolvimento: arquitetura das APIs, geração e tipos de tokens de acesso (usuário do sistema, app e temporário), permissões OAuth (whatsapp_business_messaging, whatsapp_business_management) e o modelo de preços atualizado (out/2026).

### [Sobre a plataforma](https://developers.facebook.com/documentation/business-messaging/whatsapp/about-the-platform)

> Apresenta os componentes centrais da Plataforma do WhatsApp Business:
> • Cloud API: envio/recebimento de mensagens, mídia, interativos e ligações.
> • Business Management API: gestão de contas, números, modelos e cobrança.
> • Marketing Messages API: otimização de entrega para campanhas de marketing.
> • Autenticação e Autorização via Meta App e Tokens de Usuário do Sistema.


### [Tokens de acesso](https://developers.facebook.com/documentation/business-messaging/whatsapp/access-tokens)

> Explica como gerar, gerenciar e proteger Tokens de Acesso (temporários para testes no Painel do App e permanentes via Usuários do Sistema no Meta Business Manager) necessários no cabeçalho Authorization: Bearer <TOKEN>.


### [Permissões](https://developers.facebook.com/documentation/business-messaging/whatsapp/permissions)

> Detalha as permissões necessárias na Graph API e na Análise do App:
> • whatsapp_business_messaging (enviar/receber mensagens e mídia)
> • whatsapp_business_management (gerenciar contas, modelos, webhooks e números)
> • business_management (integração de portfólios empresariais).


### [Preços](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) 

> Modelo de cobrança atualizado (em vigor em out/2026): cobrança por mensagem entregue conforme país de destino e categoria.
>
> • Marketing: pago por mensagem entregue (suporte a Preço Máximo na API de MM).
> • Utilidade: GRATUITO dentro da janela de atendimento de 24h; pago fora da janela.
> • Autenticação: pago por mensagem (tarifas locais e internacionais).
> • Serviço (mensagens livres em resposta ao cliente na janela de 24h): GRATUITO e ilimitado.
> • Meta Business Agent / Provedores de IA: regras dedicadas.
> • Ponto de Entrada Gratuito (CTWA / Página FB): janela de isenção de 72h.

![Preços](assets/diagram_pricing_windows.png)

- [Preços](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- [Mensagens que não são de modelo](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages)
- [Tarifas de autenticação internacionais](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/authentication-international-rates)
- [Provedores de IA](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/ai-providers) `IA`
- [Alterar a moeda de cobrança via API](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/change-billing-currency)
- [Cobrança pré-paga](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/prepaid-billing)
- [Preços (obsoleto)](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/deprecated) `Obsoleto`
- [Preços baseados em conversa (obsoleto)](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/conversation-based-pricing) `Obsoleto`


## [Começar](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started)

> Guia prático (Quickstart) para enviar a primeira mensagem em minutos:
> 1. Criar conta de desenvolvedor e Meta App (caso de uso WhatsApp).
> 2. Usar número de teste gratuito + token temporário.
> 3. Fazer POST /{phone-number-id}/messages.
> 4. Configurar Webhook e baixar apps de exemplo (Jasper's Market).


## [Enviar mensagens diretas](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send) `Direct Send`

> Recurso Direct Send (Envio Direto): simplifica o envio de mensagens iniciadas pela empresa nas categorias de Utilidade e Autenticação sem exigir criação e gestão manual prévia de modelos.
>
> A Meta gera automaticamente os modelos correspondentes em segundo plano, suporta configuração de TTL (tempo de vida), cabeçalhos de mídia, modelos nomeados pela empresa e consulta de insights/modelos gerados.

![Enviar mensagens diretas](assets/diagram_direct_send.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send) `Direct Send`

> Visão geral do Envio Direto (Direct Send): elegibilidade, como a Meta gera modelos automaticamente para Utilidade e Autenticação e benefícios de redução de atrito operacional.


### [Recursos compatíveis e limites](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/supported-features-and-limits) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/supported-features-and-limits


### [Enviar mensagens de utilidade e autenticação](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/send-utility-and-authentication-messages) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/send-utility-and-authentication-messages


### [Modelos nomeados pela empresa](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/business-named-templates) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/business-named-templates


### [Configurar o TTL de mensagens](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/configure-message-ttl) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/configure-message-ttl


### [Tipos de mensagens compatíveis](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/supported-message-types) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/supported-message-types


### [Cabeçalhos de mensagens de mídia](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/media-headers) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/media-headers


### [Ver modelos gerados](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/view-generated-templates) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/view-generated-templates


### [Ver insights e análises](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/view-insights-and-analytics) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/view-insights-and-analytics


### [Integridade e diretrizes de conteúdo](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/integrity-and-content-guidelines) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/integrity-and-content-guidelines


### [Referência da API](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/api-reference) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/api-reference


### [Perguntas frequentes](https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/faq) `Direct Send`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/faq



## [Mensagens de marketing](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/overview) 

> API de Mensagens de Marketing para o WhatsApp (MM API / MM Lite): otimiza automaticamente a entrega para alcançar pessoas com maior propensão de engajamento.
>
> Inclui modelos ricos (cupom, oferta por tempo limitado, carrossel de mídia, localização), rastreamento de cliques/conversões, controle de Preço Máximo, criação de públicos, produtos dinâmicos e o cronograma oficial de transição das mensagens de marketing da Cloud API para a MM API (2025–2027).

![Mensagens de marketing](assets/meta_marketing_roadmap.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/overview)

> Apresenta a API de Mensagens de Marketing para o WhatsApp, seus ganhos de desempenho/entrega e o cronograma oficial de suporte (nov/2025 a out/2027).


### [Começar](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/get-started)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/get-started


### [Recursos](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/features)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/features


### [Modelos de marketing](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates)
- [Modelos de marketing personalizados](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/custom-marketing-templates)
- [Modelo de mensagem de pedido de permissão para ligação](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/call-permission-request-message-template)
- [Modelos de código de cupom](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/coupon-templates)
- [Modelos de oferta por tempo limitado](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/limited-time-offer-templates)
- [Modelos de localização](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/location-templates)
- [Modelos de carrossel de cartão de mídia](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/media-card-carousel-templates)

### Guias

- [Integração](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/onboarding)
- [Mensurar conversões](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/measure-conversion)
- [Rastrear eventos de clique](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/track-click-events)
- [Rastreie as visualizações da página de destino.](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/track-landing-page-views)
- [Ver métricas](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/view-metrics)
- [Deep links](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/deep-links)
- [Direcionar mensagens de modelo por categoria](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/route-template-messages)

### [Enviar mensagens de marketing](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/send-marketing-messages)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/send-marketing-messages


### [Fazer a integração de clientes empresarias](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/onboard-business-customers)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/onboard-business-customers


### Preços

- [Definir um preço máximo](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/pricing)
- [Inscrever no preço máximo](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/pricing/enroll-max-price)
- [Duplicar um modelo](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/pricing/duplicate-templates)
- [Controlar a visibilidade do Gerenciador do WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/pricing/whatsapp-manager-visibility)
- [experiência do Gerenciador do WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/pricing/whatsapp-manager-experience)
- [SKU de cobrança de preço máximo: atualizações da API de Faturamento e Análises](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/pricing/max-price-billing-sku)

### [Novos recursos de otimização na API de MM](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/overview)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/overview

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/overview)
- [Crie um público](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/build-audience)
- [Gerenciar um público](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/manage-audience)
- [Criar modelos otimizados](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/create-optimized-templates)
- [Gerenciar webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/handle-webhooks)
- [Ver análises](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/view-analytics)
- [Enviar mensagens de produto dinâmico](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/optimization-features/send-dynamic-product-messages)

### [Registro de alterações](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/changelog)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/changelog



## [Cadastro no app](https://developers.facebook.com/documentation/business-messaging/whatsapp/in-app-signup)

> Fluxo de Cadastro no App (In-App Signup) para habilitar empresas diretamente a partir de experiências integradas.


## [Mensagens de utilidade](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/utility-templates/utility-templates) 

> Modelos transacionais acionados por ações ou solicitações específicas do usuário (confirmação de pedido, atualizações de entrega, lembretes de agendamento, faturas, localização e solicitação de permissão de ligação).
>
> • Gratuitas quando enviadas dentro de uma janela de atendimento de 24h ativa.

![Mensagens de utilidade](assets/meta_utility_template.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/utility-templates/utility-templates)

> Guia completo de modelos de utilidade: estrutura de cabeçalho (texto/mídia), corpo com variáveis, rodapé e botões (URL, telefone e resposta rápida).


### Modelos de utilidade

- [Modelos de solicitação de permissão de ligação](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/utility-templates/utility-call-permission-request-templates)
- [Modelos de agendamento de horário](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/utility-templates/booking-appointment-templates)
- [Modelos de localização](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/utility-templates/location-templates)


## [Mensagens de autenticação](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/authentication-templates)

> Modelos dedicados para verificação de identidade e códigos OTP (senhas de uso único), com alta entregabilidade e UX otimizada:
> • Zero-Tap (sem toque): preenchimento invisível no Android.
> • Preenchimento automático com um toque (Autofill).
> • Botão Copiar Código + sugestões de teclado.
> • Inclui boas práticas, sinais de erro, gestão em massa e prévias.

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/authentication-templates)

> Fundamentos essenciais da plataforma antes de iniciar o desenvolvimento: arquitetura das APIs, geração e tipos de tokens de acesso (usuário do sistema, app e temporário), permissões OAuth (whatsapp_business_messaging, whatsapp_business_management) e o modelo de preços atualizado (out/2026).


### [Autenticar usuários](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/authentication-best-practices)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/authentication-best-practices


### [Sinais de erro](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/error-signals)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/error-signals


### Modelos de autenticação

- [Preenchimento automático com um toque](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/autofill-button-authentication-templates) 
  - ![Preenchimento automático com um toque](assets/meta_auth_autofill.png)
- [Sem toque](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/zero-tap-authentication-templates)
- [Copiar código](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/copy-code-button-authentication-templates) 
  - ![Copiar código](assets/meta_auth_copycode.png)
- [Sugestões de teclado](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/keyboard-suggestions)
- [Gerenciamento em massa](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/bulk-management)
- [Prévias](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/template-preview)


## [Mensagens de serviço](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages)

> Mensagens livres (sem necessidade de modelo pré-aprovado) enviadas pela empresa em resposta ao usuário dentro da janela de atendimento de 24 horas.
>
> • Gratuitas e ilimitadas na janela de 24h.
> • Suportam texto, imagem, vídeo, áudio, documento, figurinha, contato, localização, solicitação de localização, endereço, reação e mensagens interativas (listas, botões de resposta, botão CTA URL e carrossel de mídia).

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages)

> Referência prática para enviar mensagens via POST /{phone-number-id}/messages na Cloud API, cobrindo todos os tipos de mídia e interações nativas.


### Tipos de mensagens

- [Endereço](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/address-messages)
- [Áudio](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/audio-messages)
- [Contatos](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/contacts-messages)
- [Documento](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/document-messages)
- [Imagem](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/image-messages) 
  - ![Imagem](assets/meta_service_media.png)
- Interativo 
  - ![Interativo](assets/meta_interactive_list.png)
  - [botão URL](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-cta-url-messages)
  - [Botões de lista](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-list-messages)
  - [Carrossel de mídia](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-media-carousel-messages)
  - [Botões de resposta](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-reply-buttons-messages)
- [Localização](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/location-messages) 
  - ![Localização](assets/meta_service_location.png)
- [Solicitação de localização](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/location-request-messages)
- [Reação](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/reaction-messages)
- [Figurinha](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/sticker-messages)
- [Texto](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/text-messages)
- [Vídeo](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/video-messages)


## [Ligações](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling) 

> API de Ligações Comerciais do WhatsApp (Calling API): chamadas de voz e vídeo VoIP usando o mesmo número comercial do WhatsApp.
>
> • Ligações iniciadas pelo usuário e iniciadas pela empresa (com permissão).
> • Suporte a WebRTC e SIP (Protocolo de Iniciação de Sessão).
> • Gravação e transcrição de chamadas, botões de ligação, deep links, conta sandbox para testes, padrões de integração e preços.

![Ligações](assets/meta_calling_arch.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling)

> Arquitetura oficial VoIP da Calling API: sinalização via Graph API Webhooks (HTTPS) e mídia em tempo real via WebRTC / SIP integrados ao PBX/VoIP da empresa.


### [Definir configurações de ligação](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-settings)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-settings


### [Ligações iniciadas pela empresa](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/business-initiated-calls)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/business-initiated-calls


### [Permissões de ligação do usuário](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/user-call-permissions)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/user-call-permissions


### [Ligações iniciadas pelo usuário](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/user-initiated-calls)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/user-initiated-calls


### [Gravação de ligações](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-recording)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-recording


### [Transcrição de ligações](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-transcription)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-transcription


### [Protocolo de Iniciação de Sessão](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/sip)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/sip


### [Mensagens de botão de ligação e deep links](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-button-messages-deep-links)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/call-button-messages-deep-links


### [Padrões de integração](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/integration-patterns)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/integration-patterns


### [Exemplos de integração](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/integration-examples)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/integration-examples


### [Referência](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/reference)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/reference


### [Solução de problemas](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/troubleshooting)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/troubleshooting


### [Conta de sandbox para chamadas](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/sandbox)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/sandbox


### [Diretrizes de Análise do App](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/app-review-guidelines)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/app-review-guidelines


### [Preços](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/pricing)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/pricing


### [Perguntas frequentes](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/faq)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/faq



## [Grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups) 

> API de Grupos do WhatsApp Business (aberta para Contas Comerciais Oficiais - OBA): criação programática de grupos baseados em convite.
>
> Fluxo: criar grupo via API → receber link de convite por webhook → enviar link aos participantes → enviar e receber mensagens em grupo com eventos dedicados.

![Grupos](assets/meta_groups_flow.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups)

> Visão geral da API de Grupos: elegibilidade (OBA), funcionamento por link de convite, gestão de participantes, webhooks, códigos de erro e preços.


### [Começar](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/get-started)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/get-started


### [Gerenciamento de grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/reference)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/reference


### [Mensagens em grupo](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/groups-messaging)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/groups-messaging


### [Webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/webhooks)

> Notificações HTTP POST em tempo real enviadas pela Meta para o servidor da empresa.
>
> • Verificação inicial via GET (hub.mode, hub.verify_token, hub.challenge).
> • Segurança obrigatória: validação HMAC-SHA256 no cabeçalho X-Hub-Signature-256.
> • Suporte a substituição (override) de URL de retorno por WABA ou número.
> • Mais de 25 campos assináveis: messages (20 subtipos), status, templates, conta, qualidade, segurança, pagamentos, handovers, standby e BSUID.


### [Códigos de erro](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/error-codes)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/error-codes


### [Preços](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/pricing)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/pricing


### [Perguntas frequentes](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/faq)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/faq



## [Catálogos](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/catalogs-overview) 

> Experiência nativa de comércio eletrônico dentro do WhatsApp integrada ao Gerenciador de Comércio da Meta.
>
> • Carregamento de inventário e configurações comerciais (carrinho e catálogo visível).
> • Mensagens de produto único (SPM), multiproduto (MPM), carrossel de produtos, link de catálogo e respectivos modelos.
> • Recebimento de pedidos/carrinhos enviados pelos clientes via Webhook (order).

![Catálogos](assets/meta_catalog_cart.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/catalogs-overview)

> Visão geral do WhatsApp Commerce e Catálogos: da carga do inventário até a exibição de vitrines interativas e recebimento do carrinho de compras.


### Começar

- [Carregar inventário](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/upload-inventory)
- [Definir configurações de comércio](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/set-commerce-settings)
- [Compartilhar produtos](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/share-products)
- [Receber respostas](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/receive-responses)

### Mensagens

- [Mensagens com link do catálogo](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/catalog-link-messages)
- [Mensagens de catálogo](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/catalog-messages)
- [Mensagens de modelo de catálogo](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/catalog-template-messages)
- [Mensagens multiproduto](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/multi-product-messages)
- [Modelos de mensagem multiproduto](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/mpm-template-messages)
- [Mensagens de carrossel de produtos](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/interactive-product-carousel-messages)
- [Mensagens de modelo de carrossel de produtos](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/product-card-carousel-template-messages)
- [Mensagens de produto único](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/single-product-messages)
- [Modelos de mensagem de produto único](https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/spm-template-messages)


## [Parceiros](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/overview)

> Ecossistema para Provedores de Tecnologia (Tech Providers), Parceiros de Soluções (Solution Partners / Revendedores) e Parceiros de Mensuração.
>
> • Cadastro Incorporado (Embedded Signup v4 e v5, fluxo padrão, personalizado e hospedado).
> • Coexistência: conectar usuários do app WhatsApp Business existente à Cloud API sem perder histórico de conversas.
> • Soluções Multiparceiro (MPS), gestão de ativos/linhas de crédito, verificação conduzida pelo parceiro e descontinuação do modelo legado OBO.

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/overview)

> Fundamentos essenciais da plataforma antes de iniciar o desenvolvimento: arquitetura das APIs, geração e tipos de tokens de acesso (usuário do sistema, app e temporário), permissões OAuth (whatsapp_business_messaging, whatsapp_business_management) e o modelo de preços atualizado (out/2026).


### Torne-se um Parceiro

- [Como se tornar um Provedor de Tecnologia](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/get-started-for-tech-providers)
- [Seja um Parceiro de Tecnologia com o complemento de revendedor](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/get-started-for-solution-partners)
- [Tornar-se um parceiro de mensuração](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/measurement-partners)
- [Seja um Parceiro de Tecnologia](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/upgrade-to-tech-partner)

### [Análise do App](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/app-review)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/app-review


### [Cadastro Incorporado](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/overview) 

> Embedded Signup (baseado em Facebook Login for Business + JS SDK): permite integrar clientes empresariais diretamente no portal do parceiro.
>
> • Versão 4 (Phone Number First) e Versão 5.
> • Suporte a dados pré-preenchidos, números pré-verificados, ES hospedado, instalação apenas do app, eventos automáticos e site opcional.

![Cadastro Incorporado](assets/meta_embedded_signup_ui.png)

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/overview)
- [Implementação](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/implementation)
- [Integração para Provedores de Tecnologia](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-customers-as-a-tech-provider)
- [Integração de parceiros de soluções](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-customers-as-a-solution-partner)
- [Flow da API de Nuvem](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/default-flow)
- [Fluxos personalizados](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/custom-flows)
- [Telas de preenchimento automático](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/pre-filled-data)
- [Números de telefone pré-verificados](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/pre-verified-numbers)
- [Tornar o site opcional](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/website-optional)
- [Instalação apenas do app](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/app-only-install)
- [ES hospedado](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/hosted-es)
- [Eventos automáticos](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/automatic-events-api)
- [Versões](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/versions)
- [Prévia pública da versão 5](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/version-5-public-preview)
- [v5](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/version-5)
- [Prévia pública da versão 4](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/version-4-public-preview)
- [v4](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/version-4)
- [Erros](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/errors)

### [Integrar usuários do app WhatsApp Business (Coexistência)](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users) `Coexistência`

> Coexistência (WhatsApp Business App + Cloud API): permite que PMEs conectem um número ativo do app móvel WhatsApp Business diretamente à Cloud API via Embedded Signup, sincronizando histórico (history) e ecos de mensagens (smb_message_echoes) sem interromper o uso no celular.

![Integrar usuários do app WhatsApp Business (Coexistência)](assets/meta_coexistence_setup.png)


### [Login no app WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/whatsapp-business-app-login)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/whatsapp-business-app-login


### [Reconectar clientes removidos](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/reconnect-offboarded-coexistence-clients)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/reconnect-offboarded-coexistence-clients


### [Criação de conta de mensagens iniciada pelo parceiro](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/partner-initiated-waba-creation)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/partner-initiated-waba-creation


### [Soluções multiparceiro](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/multi-partner-solutions)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/multi-partner-solutions

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/multi-partner-solutions)
- [Criação incorporada](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/multi-partner-solution-embedded-creation)
- [Migrar clientes entre soluções via Cadastro incorporado](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/migrating-wabas-among-solutions-via-embedded-signup)
- [Migrar clientes entre soluções via Meta Business Suite](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/migrating-wabas-among-solutions-via-meta-business-suite)
- [Migrar contas de mensagens entre parceiros via Cadastro incorporado](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/migrating-wabas-among-solution-partners-via-embedded-signup)
- [Migrar clientes de soluções via Cadastro incorporado](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/migrating-customers-off-solutions-via-embedded-signup)
- [Migrar clientes de soluções via Meta Business Suite](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/migrating-customers-off-solutions-via-meta-business-suite)
- [Adicionar contas a uma solução multiparceiros](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/adding-waba-to-mps)

### [Verificação da empresa conduzida pelo parceiro](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/partner-led-business-verification)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/partner-led-business-verification


### [Verificação da empresa localizada](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/localized-business-verification)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/localized-business-verification


### [Rastreamento de Pixel](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/pixel-tracking)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/pixel-tracking


### Gerenciar ativos de clientes

- [Contas de mensagens](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/manage-accounts)
- [Números de telefone](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/manage-phone-numbers)
  - [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/manage-phone-numbers)
  - [Registrar números de telefone via API](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/registering-phone-numbers)
- [Usuários do sistema](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/manage-system-users)
- [Linhas de crédito](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/share-and-revoke-credit-lines)
- [Webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/manage-webhooks)

### Suporte para parceiros

- [Suporte](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support)
- [Migrar números entre parceiros via Cadastro Incorporado](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/migrating-phone-numbers-among-solution-partners-via-embedded-signup)
- [Migrar números entre parceiros de forma programática](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/migrating-phone-numbers-among-solution-partners-programmatically)
- [Suporte ao cliente empresarial](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/support/business-customer-support)
- [Descontinuação do modelo OBO](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/obo-model-deprecation) `Obsoleto`


## [Encaminhamento de conversas](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/overview) 

> Conversation Routing: controla qual integração é proprietária de cada conversa quando múltiplos parceiros ou o Meta Business Agent compartilham o mesmo número.
>
> • Pontos de entrada e regras de roteamento.
> • Proprietário ativo (Primary) vs. Parceiros em espera (Standby Partners).
> • Grupos de roteamento alternativo, contexto da conversa e transferência de controle (Thread Control / Handover via webhook messaging_handovers).

![Encaminhamento de conversas](assets/diagram_conversation_routing.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/overview)

> Visão geral do Encaminhamento de Conversas: ciclo de vida da thread, funções de roteamento, preparação para Meta Business Agent e webhooks de ligação.


### [Pontos de entrada e roteamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/entry-points-and-routing)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/entry-points-and-routing


### [Ciclo de vida da conversa](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/thread-lifecycle)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/thread-lifecycle


### [Parceiros de espera](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/standby-partners)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/standby-partners


### [Começar](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/get-started)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/get-started


### [Criar um grupo de roteamento alternativo](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/create-an-alternate-routing-group)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/create-an-alternate-routing-group


### [Preparar antes de atribuir outro parceiro](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/prepare-before-assigning-a-partner)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/prepare-before-assigning-a-partner


### [Preparar antes de habilitar o Meta Business Agent](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/prepare-before-enabling-meta-business-agent) `IA`

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/prepare-before-enabling-meta-business-agent


### [Controle de conversas](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/thread-control)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/thread-control


### [Funções de roteamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/routing-roles)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/routing-roles


### [Contexto de conversa](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/conversation-context)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/conversation-context


### [Webhooks de ligação](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/calling-webhooks)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/calling-webhooks


### [Preparar para o encaminhamento de conversas](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/prepare-for-conversation-routing)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/prepare-for-conversation-routing


### [Solução de problemas](https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/troubleshooting)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/conversation-routing/troubleshooting



## [Webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview) 

> Notificações HTTP POST em tempo real enviadas pela Meta para o servidor da empresa.
>
> • Verificação inicial via GET (hub.mode, hub.verify_token, hub.challenge).
> • Segurança obrigatória: validação HMAC-SHA256 no cabeçalho X-Hub-Signature-256.
> • Suporte a substituição (override) de URL de retorno por WABA ou número.
> • Mais de 25 campos assináveis: messages (20 subtipos), status, templates, conta, qualidade, segurança, pagamentos, handovers, standby e BSUID.

![Webhooks](assets/diagram_webhooks_lifecycle.png)

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview)

> Guia oficial de Webhooks: como configurar, validar assinaturas, testar com echo bot e interpretar payloads de mensagens recebidas e status de entrega.


### [Como criar um ponto de extremidade de webhook](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint


### [Criar um ponto de extremidade de webhook de teste](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/set-up-whatsapp-echo-bot)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/set-up-whatsapp-echo-bot


### [Substituir o URL de retorno de chamada](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/override)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/override


### Referência de webhooks

- [account_alerts](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/account_alerts)
- [account_review_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/account_review_update)
- [account_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/account_update)
- [Webhook business_capability_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/business_capability_update)
- [history](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/history)
- [message_template_components_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/message_template_components_update)
- [message_template_quality_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/message_template_quality_update)
- [message_template_status_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/message_template_status_update)
- [mensagens](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages)
  - [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages)
  - [mensagens de áudio](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/audio)
  - [button messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/button)
  - [contacts messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/contacts)
  - [document messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/document)
  - [edit messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/edit)
  - [errors messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/errors)
  - [group messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/group)
  - [image messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/image)
  - [mensagens interativas](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/interactive)
  - [location messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/location)
  - [order messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/order)
  - [reaction messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/reaction)
  - [revoke messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/revoke)
  - [status messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/status)
  - [mensagens com figurinhas](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/sticker)
  - [system messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/system)
  - [SMSs](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/text)
  - [unsupported messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/unsupported)
  - [mensagens de vídeo](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messages/video)
- [messaging_handovers](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/messaging-handovers)
- [partner_solutions](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/partner_solutions)
- [payment_configuration_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/payment_configuration_update)
- [phone_number_name_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/phone_number_name_update)
- [phone_number_quality_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/phone_number_quality_update)
- [security](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/security)
- [smb_app_state_sync](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/smb_app_state_sync)
- [smb_message_echoes](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/smb_message_echoes)
- [standby](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/standby)
- [template_category_update](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/template_category_update)
- [user_preferences](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/reference/user_preferences)


## [Noções básicas sobre modelos](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/overview)

> Guia fundamental sobre Message Templates (obrigatórios para iniciar conversas fora da janela de 24h, exceto Direct Send).
>
> • Componentes (cabeçalho, corpo, rodapé, botões), idiomas suportados, categorização automática e biblioteca de modelos prontos.
> • Gestão: migração, TTL (tempo de validade), arquivamento e substituição de título URL.
> • Qualidade e veiculação: classificação de qualidade, análise, pausa automática, regularidade (pacing), limites de mensagens e limites por usuário.

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/overview)

> Fundamentos essenciais da plataforma antes de iniciar o desenvolvimento: arquitetura das APIs, geração e tipos de tokens de acesso (usuário do sistema, app e temporário), permissões OAuth (whatsapp_business_messaging, whatsapp_business_management) e o modelo de preços atualizado (out/2026).


### [Componentes](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/components)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/components


### [Idiomas](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/supported-languages)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/supported-languages


### [Categorização](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization


### [Comparação](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-comparison)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-comparison


### [Biblioteca](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-library)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-library


### [Arquivamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-archival)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-archival


### [Mídia](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-media)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-media


### [Gerenciamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-management)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-management

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-management)
- [Migração](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-migration)
- [Configurar o tempo de validade](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/time-to-live)
- [Substituição do título do URL de destino do toque](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/tap-target-url-title-override)

### Qualidade e veiculação

- [Classificação de qualidade](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-quality)
- [Análise](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-review)
- [Pausa](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-pausing)
- [Regularidade do portfólio empresarial](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/portfolio-pacing)
- [Regularidade do modelo](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-pacing)
- [Limites de mensagens](https://developers.facebook.com/documentation/business-messaging/whatsapp/messaging-limits)
- [Próximas alterações nos limites de mensagens](https://developers.facebook.com/documentation/business-messaging/whatsapp/upcoming-messaging-limits-changes)
- [Limites de modelo de marketing por usuário](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/per-user-limits)


## Recursos de mensagens

> Recursos transversais que elevam a experiência conversacional e a performance:
> • Upload/download de mídia (Media API).
> • Confirmações de leitura (tique azul) e indicadores de digitação (typing indicators).
> • Respostas contextuais (citar mensagem anterior) e prévias de links.
> • Taxa de transferência (Throughput — até 80 a 1.000+ msgs/seg).

### [Mídia](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/media)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/media


### [Confirmações de leitura](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/mark-message-as-read)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/mark-message-as-read


### [Respostas contextuais](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/contextual-replies)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/contextual-replies


### [Indicadores de digitação](https://developers.facebook.com/documentation/business-messaging/whatsapp/typing-indicators)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/typing-indicators


### [Prévias de link](https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews


### [Taxa de transferência](https://developers.facebook.com/documentation/business-messaging/whatsapp/throughput)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/throughput



## Ativos da conta

> Estrutura e gestão de ativos na Meta:
> • Números de telefone comerciais (registro, PIN de 2 etapas, comandos/ice breakers).
> • BSUID (IDs de usuário no escopo da empresa) para privacidade e identificação.
> • Perfis empresariais, nomes de exibição e Contas Comerciais Oficiais (selo verificado OBA).
> • Evolução do Modelo de Conta: divisão da WABA em Conta do WhatsApp (WAAC) + Conta de Mensagens, permitindo compartilhar 1 número com múltiplos parceiros (1:N).
> • QR Codes, links curtos wa.me e IDs de fuso horário.

### [Números de telefone comerciais](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers)
- [Registrar um telefone](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/registration)
- [Confirmação em duas etapas](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/two-step-verification)
- [Componentes de conversa](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/conversational-components)

### [IDs do usuário no escopo da empresa](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids


### [Perfis empresariais](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-profiles)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/business-profiles


### [Nomes de exibição](https://developers.facebook.com/documentation/business-messaging/whatsapp/display-names)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/display-names


### [Contas comerciais oficiais](https://developers.facebook.com/documentation/business-messaging/whatsapp/official-business-accounts)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/official-business-accounts


### [Contas do WhatsApp e contas de mensagens](https://developers.facebook.com/documentation/business-messaging/whatsapp/whatsapp-business-accounts)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/whatsapp-business-accounts


### [Evolução do modelo de conta](https://developers.facebook.com/documentation/business-messaging/whatsapp/account-model-evolution) `WAAC + Mensagens`

> Mudança arquitetural da Meta (2026): a antiga WABA única passa a ser dividida em:
> 1. Conta do WhatsApp (WAAC): gerencia números de telefone, perfil e nomes de usuário; pode ser compartilhada com múltiplos parceiros simultaneamente (1:N).
> 2. Conta de Mensagens (antigo waba_id): gerencia modelos de mensagem, webhooks e forma de pagamento de forma isolada por parceiro.

![Evolução do modelo de conta](assets/meta_account_model_split.png)

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/account-model-evolution) `WAAC + Mensagens`
- [Integração](https://developers.facebook.com/documentation/business-messaging/whatsapp/account-model-evolution/onboarding) `WAAC + Mensagens`
  - ![Integração](assets/meta_account_model_1toMany.png)
- [Como gerenciar contas de mensagens](https://developers.facebook.com/documentation/business-messaging/whatsapp/account-model-evolution/messaging) `WAAC + Mensagens`

### [QR codes e links de mensagem](https://developers.facebook.com/documentation/business-messaging/whatsapp/qr-codes)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/qr-codes


### [IDs de fuso horário](https://developers.facebook.com/documentation/business-messaging/whatsapp/timezone-ids)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/timezone-ids



## [Análise](https://developers.facebook.com/documentation/business-messaging/whatsapp/analytics)

> API de Análises (Analytics): extração programática de métricas de volume de mensagens enviadas/entregues, custos por categoria/país e desempenho de modelos.


## Anúncios de clique para o WhatsApp

> Integração de Anúncios Click-to-WhatsApp (CTWA) com sequências automatizadas de mensagens de boas-vindas e janela gratuita de 72 horas (Free Entry Point).

### [Sequências de mensagens de boas-vindas](https://developers.facebook.com/documentation/business-messaging/whatsapp/ctwa/welcome-message-sequences)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/ctwa/welcome-message-sequences



## Pagamentos

> API de Pagamentos nativa do WhatsApp Business para concluir compras dentro da própria conversa, com documentação regional dedicada para Brasil e Índia.

### [Pagamentos na Índia](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/overview) `Índia`

> API de Pagamentos — Índia (payments-in): APIs de integração, Intenção UPI (VPA dinâmico, Cashfree, Billdesk, CC Avenue), Links de Pagamento aprimorados, Gateway de Pagamento (PG) e modelos de detalhes/status/checkout.

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/overview) `Índia`
- [APIs de integração](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/onboarding-apis) `Índia`
- Intenção da UPI
  - [VPA dinâmico](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/upi-intent/dynamic-vpa) `Índia`
  - [Cashfree](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/upi-intent/pg-guide-cashfree) `Índia`
  - [Billdesk](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/upi-intent/pg-guide-billdesk) `Índia`
  - [CC Avenue](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/upi-intent/pg-guide-ccavenue) `Índia`
- [Links de pagamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/payment-links) `Índia`
- [Links de pagamento aprimorados](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/enhanced-payment-links) `Índia`
- [Gateway de pagamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/pg) `Índia`
- [Modelos de detalhes do pedido](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/orderdetailstemplate) `Índia`
- [Modelos de status do pedido](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/orderstatustemplate) `Índia`
- [Modelos com botão de finalização da compra](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-in/checkout-button-templates) `Índia`

### [Pagamentos no Brasil](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/overview) `Brasil`

> API de Pagamentos — Brasil (payments-br):
> • Mensagens de pedido (order_details) e atualização de status (order_status).
> • Meios suportados: Pix (offsite / copia e cola), Boleto Bancário, Links de Pagamento e Pagamentos com um clique.
> • Modelos de detalhes do pedido e modelos CTA de solicitação de pagamento.

![Pagamentos no Brasil](assets/diagram_payments_br.png)

- [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/overview) `Brasil`
- [Pedidos](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/orders) `Brasil`
- [Pix](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/offsite-pix) `Brasil`
- [Links de pagamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/payment-links) `Brasil`
- [Boleto](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/boleto) `Brasil`
- [Pagamentos com um clique](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/one-click-payments) `Brasil`
- [Modelos de detalhes do pedido](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/orderdetailstemplate) `Brasil`
- [Modelos de CTA de solicitação de pagamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/payments/payments-br/payment-request-cta) `Brasil`

### Pagamentos – Outros países



## Dados, privacidade e política

> Conformidade, governança e proteção de dados:
> • Aplicação de políticas e resolução de violações.
> • Bloqueio de usuários (Block Users API) e controle de alterações de identidade.
> • Coleta obrigatória de Opt-in (aceitação do usuário).
> • Privacidade e segurança: Armazenamento Local (Local Storage por região) e Sem Armazenamento (No Storage / Zero Retention).

### [Aplicação da política](https://developers.facebook.com/documentation/business-messaging/whatsapp/policy-enforcement)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/policy-enforcement


### [Violações](https://developers.facebook.com/documentation/business-messaging/whatsapp/policy-enforcement-violations)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/policy-enforcement-violations


### [Bloquear usuários](https://developers.facebook.com/documentation/business-messaging/whatsapp/block-users)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/block-users


### [Privacidade e segurança de dados](https://developers.facebook.com/documentation/business-messaging/whatsapp/data-privacy-and-security)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/data-privacy-and-security


### [Armazenamento local](https://developers.facebook.com/documentation/business-messaging/whatsapp/local-storage)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/local-storage


### [Sem armazenamento](https://developers.facebook.com/documentation/business-messaging/whatsapp/no-storage)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/no-storage


### [Obter a aceitação do usuário](https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in


### [Alterações na identidade do usuário](https://developers.facebook.com/documentation/business-messaging/whatsapp/identity-change)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/identity-change



## [Suporte](https://developers.facebook.com/documentation/business-messaging/whatsapp/support)

> Recursos operacionais de confiabilidade, diagnóstico e escala:
> • Página oficial de status da API e API de Status de Integridade (Health Status).
> • Diretrizes de teste de carga (Load Testing) e Experimentos.
> • Migração de um número existente do WhatsApp para uma conta comercial.
> • Acesso rápido ao Changelog oficial e à tabela completa de Códigos de Erro.

### [Suporte](https://developers.facebook.com/documentation/business-messaging/whatsapp/support)

> Recursos operacionais de confiabilidade, diagnóstico e escala:
> • Página oficial de status da API e API de Status de Integridade (Health Status).
> • Diretrizes de teste de carga (Load Testing) e Experimentos.
> • Migração de um número existente do WhatsApp para uma conta comercial.
> • Acesso rápido ao Changelog oficial e à tabela completa de Códigos de Erro.


### [Página de status da API](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/api-status-page)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/support/api-status-page


### [Status de integridade](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/health-status)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/support/health-status


### [Teste de carga](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/load-testing)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/support/load-testing


### [Experimentos](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/experiments)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/support/experiments


### [Usar um número existente do WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/migrate-existing-whatsapp-number-to-a-business-account)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/migrate-existing-whatsapp-number-to-a-business-account



## [Recursos Adicionais & Referências](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes)

> Atalhos diretos para o Registro de Alterações (Changelog), Códigos de Erro, WhatsApp Flows (detalhado na Aba 2) e Referência completa da API (detalhada na Aba 3).

### [WhatsApp Flows (ver Aba 2 completa)](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows) `Aba 2`

> WhatsApp Flows: framework oficial da Meta para criar formulários, cadastros, agendamentos, cotações e jornadas interativas ricas de múltiplas telas diretamente dentro do WhatsApp.
>
> • Telas declarativas em Flow JSON + componentes nativos + upload de mídia.
> • Endpoint dinâmico com criptografia ponta a ponta (RSA + AES).
> • Playground interativo, API de Métricas, monitoramento de integridade, controle de versões e webhooks próprios.


### [Referência Completa da API (ver Aba 3)](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/message-api) `Aba 3` `64 APIs`

> Consulte a Aba 3 deste arquivo XMind para explorar todos os 64 endpoints oficiais agrupados por objeto da Graph API (App, Negócios, Grupos, Mídia, Webhooks, WABA, Telefones, Soluções).


### [Registro de Alterações (Changelog)](https://developers.facebook.com/documentation/business-messaging/whatsapp/changelog/)

> Registro oficial de alterações (Changelog) da Plataforma do WhatsApp Business: novos recursos, versões da Graph API, depreciações e datas de descontinuação.


### [Códigos de Erro (Error Codes)](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes)

> Tabela oficial completa de Códigos de Erro da Cloud API, Business Management API, webhooks e envio de mensagens, com causas prováveis e ações corretivas.




---

<!-- ABA: 2. WhatsApp Flows -->
# [WhatsApp Flows (Documentação Completa)](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows)

> WhatsApp Flows: framework oficial da Meta para criar formulários, cadastros, agendamentos, cotações e jornadas interativas ricas de múltiplas telas diretamente dentro do WhatsApp.
>
> • Telas declarativas em Flow JSON + componentes nativos + upload de mídia.
> • Endpoint dinâmico com criptografia ponta a ponta (RSA + AES).
> • Playground interativo, API de Métricas, monitoramento de integridade, controle de versões e webhooks próprios.

![WhatsApp Flows (Documentação Completa)](assets/meta_flows_screens.png)

## [Começar](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted

### [Começar](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted


### [Linha de crédito/cartão de crédito pré-aprovado](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/pre-approved-loan)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/pre-approved-loan


### [Cotação de seguro](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/health-insurance)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/health-insurance


### [Oferta personalizada](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/personalised-offer)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/personalised-offer


### [Interesse na compra](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/purchase-intent)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted/purchase-intent



## [Guias](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides

### [Visão geral](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides)

> Fundamentos essenciais da plataforma antes de iniciar o desenvolvimento: arquitetura das APIs, geração e tipos de tokens de acesso (usuário do sistema, app e temporário), permissões OAuth (whatsapp_business_messaging, whatsapp_business_management) e o modelo de preços atualizado (out/2026).


### [Como implementar ponto de extremidade para Flows](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/implementingyourflowendpoint)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/implementingyourflowendpoint


### [Modelos do Flows](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/flows-templates)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/flows-templates


### [Como enviar um Flow](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/sendingaflow)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/sendingaflow


### [Integridade e monitoramento do Flow](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/healthmonitoring)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/healthmonitoring


### [Boas práticas](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/bestpractices)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/bestpractices


### [Teste e depuração](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/testingdebugging)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/testingdebugging


### [Exemplos](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/examples)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/examples


### [Componentes](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/components)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/components


### [Flows JSON](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/flowjson)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/flowjson


### [API de Flows](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/flowsapi)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/flowsapi


### [Criptografia do Flows](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/whatsapp-business-encryption)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/whatsapp-business-encryption


### [Ciclo de vida de um flow](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/lifecycle)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/lifecycle


### [Componentes de carregamento de mídia](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/media_upload)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/media_upload


### [API de Métricas](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/metrics_api)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/metrics_api


### [Controle de versões](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/versioning)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/versioning


### [Webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/flowswebhooks)

> Notificações HTTP POST em tempo real enviadas pela Meta para o servidor da empresa.
>
> • Verificação inicial via GET (hub.mode, hub.verify_token, hub.challenge).
> • Segurança obrigatória: validação HMAC-SHA256 no cabeçalho X-Hub-Signature-256.
> • Suporte a substituição (override) de URL de retorno por WABA ou número.
> • Mais de 25 campos assináveis: messages (20 subtipos), status, templates, conta, qualidade, segurança, pagamentos, handovers, standby e BSUID.



## [Playground](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/playground)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/playground


## [Ajuda](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/support)

> Documentação oficial Meta:
> https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/support


## [Códigos de erro do WhatsApp Flows](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/reference/error-codes)

> Referência oficial de códigos de erro específicos do WhatsApp Flows (validação de Flow JSON, criptografia, endpoints e envio).



---

<!-- ABA: 3. Referência da API -->
# [Referência da API — WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/message-api)

> Catálogo completo dos 64 endpoints oficiais da Referência da API da Plataforma do WhatsApp Business, organizados por objeto da Meta Graph API.
>
> Inclui também links diretos para Códigos de Erro e Registro de Alterações.

## App

### [Empresas clientes conectadas ao app](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/application/application-connected-client-businesses)

> Endpoint oficial da Graph API (Meta).


### [API de Soluções do App](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/application/application-solutions-api)

> Endpoint oficial da Graph API (Meta).


### [API de Criação de Soluções](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/application/solution-creation-api)

> Endpoint oficial da Graph API (Meta).



## Negócios

### [API de Adição de Números de Telefone](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/add-phone-numbers-api)

> Endpoint oficial da Graph API (Meta).


### [API de Conta Comercial](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/business-account-api)

> Endpoint oficial da Graph API (Meta).


### [API de Contas do WhatsApp Business de Cliente](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/client-whatsapp-business-accounts-api)

> Endpoint oficial da Graph API (Meta).


### [Contas do WhatsApp Business Próprias](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/owned-whatsapp-business-accounts)

> Endpoint oficial da Graph API (Meta).


### [API de Contas do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/whatsapp-business-accounts-api)

> Endpoint oficial da Graph API (Meta).


### [Integração de parceiros do WhatsApp Business com a API de MM Lite](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/whatsapp-business-partner-onboarding-to-mm-lite-api)

> Endpoint oficial da Graph API (Meta).


### [API de Compartilhamento de Telefones Pré-Verificados do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/whatsapp-business-pre-verified-phone-number-sharing-api)

> Endpoint oficial da Graph API (Meta).


### [API de Números de Telefone Pré-Verificados do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/business/whatsapp-business-pre-verified-phone-numbers-api)

> Endpoint oficial da Graph API (Meta).



## Grupos

### [API de Link de Convite para Grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/groups/groups-invite-link-api)

> Endpoint oficial da Graph API (Meta).


### [API de Pedidos para Participação em Grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/groups/groups-join-requests-api)

> Endpoint oficial da Graph API (Meta).


### [API de Membros do Grupo](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/groups/groups-participants-api)

> Endpoint oficial da Graph API (Meta).


### [API de Consulta de Grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/groups/groups-query-api)

> Endpoint oficial da Graph API (Meta).



## Mídia

### [API de Mídias](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/media/media-api)

> Endpoint oficial da Graph API (Meta).


### [API de Download de Mídias](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/media/media-download-api)

> Endpoint oficial da Graph API (Meta).



## Histórico de mensagens

### [API de Eventos do Histórico de Mensagens do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/message-history/whatsapp-business-message-history-events-api)

> Endpoint oficial da Graph API (Meta).



## Usuário

### [API de Contas do WhatsApp Business Atribuídas](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/user/assigned-whatsapp-business-accounts-api)

> Endpoint oficial da Graph API (Meta).



## Webhooks

### [Carga do webhook de entrada do WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/webhooks/whatsapp-incoming-webhook-payload)

> Endpoint oficial da Graph API (Meta).



## Número da conta do WhatsApp

### [API de Número da Conta do WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-account-number/whatsapp-account-number-api)

> Endpoint oficial da Graph API (Meta).



## Conta do WhatsApp Business

### [API de Gerenciamento de Usuários Atribuídos](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/assigned-users-management-api)

> Endpoint oficial da Graph API (Meta).


### [API de Automação de Conversa](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/conversational-automation-api)

> Endpoint oficial da Graph API (Meta).


### [API de Créditos Estendidos](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/extended-credits-api)

> Endpoint oficial da Graph API (Meta).


### [API de Modelo de Mensagem](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/message-template-api)

> Endpoint oficial da Graph API (Meta).


### [API de Gerenciamento de Números de Telefone](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/phone-number-management-api)

> Endpoint oficial da Graph API (Meta).


### [API de Programações](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/schedules-api)

> Endpoint oficial da Graph API (Meta).


### [API de Apps Assinantes](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/subscribed-apps-api)

> Endpoint oficial da Graph API (Meta).


### [API de Conta do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/whatsapp-business-account-api)

> Endpoint oficial da Graph API (Meta).


### [API de Atividades da Conta do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/whatsapp-business-account-activities-api)

> Endpoint oficial da Graph API (Meta).


### [API da Lista de Soluções da Conta do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/whatsapp-business-account-solutions-list-api)

> Endpoint oficial da Graph API (Meta).



## Intenção de migração da conta do WhatsApp Business

### [API de Detalhes de Intenção de Migração](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account-migration-intent/migration-intent-details-api)

> Endpoint oficial da Graph API (Meta).



## Bot do WhatsApp Business

### [API de Detalhes do Bot](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-bot/bot-details-api)

> Endpoint oficial da Graph API (Meta).



## Número de telefone do WhatsApp Business

### [API de Bloqueio](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/block-api)

> Endpoint oficial da Graph API (Meta).


### [API de Informações de Conformidade da Empresa](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/business-compliance-information-api)

> Endpoint oficial da Graph API (Meta).


### [API de Criptografia para Empresas](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/business-encryption-api)

> Endpoint oficial da Graph API (Meta).


### [API de Ligações](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/calling-api)

> Endpoint oficial da Graph API (Meta).


### [API de Configurações Comerciais](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/commerce-settings-api)

> Endpoint oficial da Graph API (Meta).


### [API de Gerenciamento de Grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/groups-management-api)

> Endpoint oficial da Graph API (Meta).


### [API de Mensagens de Marketing para o WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/marketing-messages-api-for-whatsapp)

> Endpoint oficial da Graph API (Meta).


### [API de Carregamento de Mídias](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/media-upload-api)

> Endpoint oficial da Graph API (Meta).


### [API de Mensagem](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/message-api)

> Endpoint oficial da Graph API (Meta).


### [API de Cancelamento do Registro de Telefone](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/phone-number-deregister-api)

> Endpoint oficial da Graph API (Meta).


### [Registro do número de telefone](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/phone-number-registration)

> Endpoint oficial da Graph API (Meta).


### [API de Código de Solicitação de Verificação de Número de Telefone](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/phone-number-verification-request-code-api)

> Endpoint oficial da Graph API (Meta).


### [API de Configurações](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/settings-api)

> Endpoint oficial da Graph API (Meta).


### [API de Verificação de Código](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/verify-code-api)

> Endpoint oficial da Graph API (Meta).


### [API de Status de Conta Comercial Oficial do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/whatsapp-business-account-official-business-account-status-api)

> Endpoint oficial da Graph API (Meta).


### [API de Telefone da Conta do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/whatsapp-business-account-phone-number-api)

> Endpoint oficial da Graph API (Meta).


### [API de Perfil do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/whatsapp-business-profile-api)

> Endpoint oficial da Graph API (Meta).


### [API de QR Code do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/whatsapp-business-qr-code-api)

> Endpoint oficial da Graph API (Meta).


### [API de Gerenciamento do QR Code do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-phone-number/whatsapp-business-qr-code-management-api)

> Endpoint oficial da Graph API (Meta).



## Telefone pré-verificado do WhatsApp Business

### [API de Solicitação de Código de Verificação](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-pre-verified-phone-number/request-verification-code-api)

> Endpoint oficial da Graph API (Meta).


### [API de Verificação de Código](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-pre-verified-phone-number/verify-code-api)

> Endpoint oficial da Graph API (Meta).


### [API de Telefone Pré-Verificado do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-pre-verified-phone-number/whatsapp-business-pre-verified-phone-number-api)

> Endpoint oficial da Graph API (Meta).


### [API de Parceiros de Telefones Pré-Verificados do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-pre-verified-phone-number/whatsapp-business-pre-verified-phone-number-partners-api)

> Endpoint oficial da Graph API (Meta).



## Perfil do WhatsApp Business

### [API de Nó do Perfil do WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-profile/whatsapp-business-profile-node-api)

> Endpoint oficial da Graph API (Meta).



## Solução do WhatsApp Business

### [API de Aceitação de Solicitação de Desativação](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-solution/accept-deactivation-request-api)

> Endpoint oficial da Graph API (Meta).


### [API de Token de Acesso](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-solution/access-token-api)

> Endpoint oficial da Graph API (Meta).


### [API de Recusa de Solicitação de Desativação](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-solution/reject-deactivation-request-api)

> Endpoint oficial da Graph API (Meta).


### [Send Deactivation Request API](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-solution/send-deactivation-request-api)

> Endpoint oficial da Graph API (Meta).


### [API de Aceitação de Solução](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-solution/solution-accept-api)

> Endpoint oficial da Graph API (Meta).


### [API de Detalhes da Solução](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-solution/solution-details-api)

> Endpoint oficial da Graph API (Meta).


### [API de Rejeição de Solução](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-solution/solution-reject-api)

> Endpoint oficial da Graph API (Meta).



## Diagnóstico & Histórico

### [Códigos de Erro (Error Codes)](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes)

> Tabela oficial completa de Códigos de Erro da Cloud API, Business Management API, webhooks e envio de mensagens, com causas prováveis e ações corretivas.


### [Registro de Alterações (Changelog)](https://developers.facebook.com/documentation/business-messaging/whatsapp/changelog/)

> Registro oficial de alterações (Changelog) da Plataforma do WhatsApp Business: novos recursos, versões da Graph API, depreciações e datas de descontinuação.




---
