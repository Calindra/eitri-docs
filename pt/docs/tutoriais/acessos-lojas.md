# Conceder acesso às lojas de apps

Para que a Eitri possa publicar e manter o seu app no **Google Play** e na **App Store**, a sua equipe precisa liberar alguns acessos nas contas de desenvolvedor da sua empresa.

Esta página reúne tudo o que deve ser configurado em cada loja: os acessos para os **builds automatizados**, os acessos para os **usuários da equipe Eitri** e as **necessidades adicionais** de cada plataforma.

=== "Google Play Console"

    ### 1. Builds automatizados

    - Convide a Service Account abaixo no Play Console, com escopo **restrito ao aplicativo**:

        ```
        play-store-publisher-6@eitri-play.iam.gserviceaccount.com
        ```

    !!! tip "Usuário já está em muitos projetos"
        Se o convite falhar informando que este usuário já está em muitos projetos, incremente o número que vem antes do `@` no e-mail (ex.: `play-store-publisher-7@eitri-play.iam.gserviceaccount.com`).

    - Conceda **apenas** as permissões:
        - Ver informações do app e baixar relatórios em massa
        - Lançar em faixas de teste

    ### 2. Usuários da equipe Eitri

    - Convide os usuários com escopo **restrito ao aplicativo**
    - Conceda as permissões:
        - Ver informações do app e baixar relatórios em massa
        - Gerenciar produção
        - Lançar em faixas de teste
        - Gerenciar presença na loja
        - Gerenciar declarações de políticas
        - Responder a avaliações *(opcional)*

    !!! danger "Não conceder"
        Dados financeiros, gerenciar pedidos, gerenciar usuários e Administrador.

    ### 3. Necessidades adicionais

    - Criar o registro inicial do aplicativo

=== "Apple App Store Connect"

    ### 1. Builds automatizados

    - Crie a chave em **Users and Access → Integrations → App Store Connect API → Team Keys**
    - Tipo: **Team Key** (não Individual Key)
    - Access: **Developer**
    - Marque ☑ **Access to Certificates, Identifiers & Profiles**
    - Marque ☑ **Access to Cloud Managed App Distribution Certificate**

    !!! info "Enviar à Eitri — os três itens"
        - Arquivo `.p8` (só pode ser baixado uma vez)
        - Key ID
        - Issuer ID

    ### 2. Usuários da equipe Eitri

    - Convide com o perfil **App Manager**
    - Desmarque **"Access to all apps"** e selecione apenas os aplicativos da Eitri

    ### 3. Necessidades adicionais

    - Aceitar os contratos do Apple Developer Program (feito pelo **Account Holder**)
    - Criar o registro inicial do aplicativo

    !!! info "Enviar à Eitri"
        Team ID da conta de desenvolvedor.
