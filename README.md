# Matheus Vasconcelos

Estudante de Ciência da Computação na **UFRPE**, bolsista de iniciação científica (BIA/FACEPE) em **percepção robótica colaborativa** e interessado em **cibersegurança**.

- Pesquiso visão computacional para veículos autônomos no simulador CARLA
- Pratico segurança em laboratórios do TryHackMe
- Recife, PE

## Projetos

### [GameVault](https://github.com/Francisco1Luna/gamevault): sistema de locadora e loja de jogos

Projeto em equipe de 5 pessoas, em Java e JavaFX. O sistema gerencia catálogo, clientes, locações, vendas e multas, e importa os dados dos jogos da API pública FreeToGame.

Minhas contribuições:

- **Módulo de relatórios** ([#13](https://github.com/Francisco1Luna/gamevault/pull/13)): jogos mais locados com exportação em CSV, receita mensal (locações e vendas) e conferência do catálogo importado da API. Usei serviços separados atrás de uma fachada (Facade) e o padrão Singleton.
- **Correções nos relatórios** ([#14](https://github.com/Francisco1Luna/gamevault/pull/14)): ranking determinístico, valores em `BigDecimal`, coleções imutáveis e CSV em UTF-8 com proteção contra injeção de fórmulas de planilha.
- **Tela de relatórios** em JavaFX.
- **Multas**: cálculo de multa por atraso antes da devolução, histórico de multas e separação entre multas pendentes e pagas ([#17](https://github.com/Francisco1Luna/gamevault/pull/17)).

### Dataset de risco por oclusão no CARLA *(em breve)*

Projeto da minha iniciação científica. É um cenário repetível no simulador CARLA em que um veículo estacionado esconde um pedestre atravessando a rua, com dois carros coletando dados ao mesmo tempo. O projeto inclui:

- Bounding boxes do pedestre geradas por segmentação semântica, que respeitam a oclusão
- Par estéreo (baseline de 0,5 m) que calcula disparidade e profundidade por quadro
- Captura separada do processamento, para não perder quadros durante a gravação

## Tecnologias

`Python` · `Java` · `JavaFX` · `Linux` · `Git` · `CARLA Simulator` · `visão computacional`

## Contato

- E-mail: matheus22dive@gmail.com
- LinkedIn: [matheus-mendonça](https://www.linkedin.com/in/matheus-mendon%C3%A7a-a65952246)
