![Arquitetura AWS](arquitetura.png)

# Otimização de Custos de Armazenamento e Tráfego de Dados na AWS Cloud

**Cliente:** Distribuidora Farmacêutica (atacado/distribuição para farmácias)
**Objetivo:** Reduzir custos com armazenamento e transferência (tráfego) de dados utilizando serviços gerenciados da AWS.
**Autor:** Luca

---

## Contexto do Negócio

Uma distribuidora farmacêutica que abastece outras farmácias gera e movimenta um volume alto e contínuo de dados:

- Catálogos de produtos, lotes e validades (rastreabilidade exigida pela ANVISA / SNGPC).
- Pedidos, notas fiscais eletrônicas e registros de transações com centenas de farmácias clientes.
- Dados históricos de estoque e vendas (necessários por anos para auditoria e compliance, mas raramente acessados).
- Tráfego de dados entre os sistemas internos, as farmácias clientes e eventuais integrações (APIs, portais de pedido).

O desafio típico é que **dados antigos e pouco acessados acabam armazenados na mesma camada cara que os dados quentes**, e que **o tráfego de saída (egress) não é otimizado**, gerando faturas elevadas. As três ferramentas abaixo atacam exatamente esses dois pontos.

---

## 1. Amazon S3 + S3 Intelligent-Tiering

### O que é
O **Amazon S3** é o serviço de armazenamento de objetos da AWS. O **Intelligent-Tiering** é uma classe de armazenamento que move os arquivos automaticamente entre camadas de acesso (frequente, infrequente e arquivamento) conforme o padrão de uso real de cada objeto.

### Por que reduz custo
No cenário da distribuidora, a maior parte dos dados (notas fiscais antigas, históricos de lote, relatórios fechados) deixa de ser acessada poucos dias após a criação, mas precisa ser retida por anos. O Intelligent-Tiering identifica esses objetos "frios" e os move automaticamente para camadas mais baratas:

- Dados acessados com frequência ficam na camada padrão.
- Dados sem acesso por 30 dias migram para a camada de acesso infrequente (custo de armazenamento bem menor).
- Dados sem acesso por 90+ dias podem ir para camadas de arquivamento, com economia ainda maior.

A migração é automática e **não há custo de recuperação na camada infrequente**, então não se paga a mais quando um dado antigo precisa ser consultado em uma auditoria.

### Vantagens
- **Sem gestão manual de ciclo de vida:** não é preciso adivinhar quais dados esfriaram; o serviço monitora e decide.
- **Durabilidade de 99,999999999% (11 noves):** crítico para dados regulatórios que não podem ser perdidos.
- **Pagamento por uso:** sem investimento inicial em hardware ou servidores de arquivo.
- **Compliance facilitado:** versionamento, criptografia em repouso e políticas de retenção atendem requisitos de rastreabilidade farmacêutica.

---

## 2. Amazon CloudFront (CDN)

### O que é
O **Amazon CloudFront** é a rede de distribuição de conteúdo (CDN) da AWS. Ele guarda cópias dos dados em servidores de borda (edge locations) distribuídos geograficamente, entregando o conteúdo a partir do ponto mais próximo do solicitante.

### Por que reduz custo
A distribuidora entrega muito conteúdo repetido às farmácias clientes: catálogos de produtos, imagens, tabelas de preço, documentos e respostas de API que mudam pouco. Sem CDN, cada acesso busca o dado diretamente no S3 ou nos servidores de origem, o que gera **tráfego de saída repetido e mais caro**.

Com o CloudFront:

- O conteúdo é **cacheado na borda**, então acessos repetidos não voltam à origem, reduzindo o tráfego de saída do S3/EC2.
- A **transferência de dados do S3 para o CloudFront é gratuita**, e a saída pelo CloudFront tende a ter custo por GB menor que a saída direta de outros serviços.
- Menos requisições à origem significa também **menor carga de processamento** nos servidores internos.

### Vantagens
- **Menor latência:** farmácias clientes recebem catálogos e respostas mais rápido, melhorando a experiência de pedido.
- **Redução de tráfego na origem:** o S3 e os servidores de aplicação respondem a menos requisições.
- **Segurança integrada:** suporte a HTTPS, AWS WAF e proteção contra DDoS (AWS Shield).
- **Escalabilidade automática:** absorve picos de pedido (ex.: início de mês) sem sobrecarregar a infraestrutura.

---

## 3. Amazon S3 Lifecycle Policies + S3 Glacier (arquivamento)

### O que é
As **S3 Lifecycle Policies** são regras que definem o que acontece com os objetos ao longo do tempo. O **S3 Glacier / Glacier Deep Archive** são as classes de armazenamento de menor custo da AWS, voltadas a dados que precisam ser retidos por longos períodos, mas quase nunca são acessados.

### Por que reduz custo
A legislação farmacêutica obriga a guardar registros por vários anos. Esses dados de longo prazo (notas fiscais de 3+ anos, históricos de lote já vencido, logs de auditoria) **não precisam estar em armazenamento de acesso imediato**. Com regras de ciclo de vida, é possível:

- Mover automaticamente objetos para o Glacier após X dias.
- Enviar dados de retenção legal de longuíssimo prazo para o **Glacier Deep Archive**, a classe mais barata da AWS (frações de centavo por GB/mês).
- **Expirar e excluir** dados que ultrapassaram o prazo legal de retenção, evitando pagar para guardar lixo.

O Glacier Deep Archive pode custar **mais de 95% menos** que o armazenamento padrão do S3, o que tem impacto direto na fatura para volumes históricos grandes.

### Vantagens
- **Custo de arquivamento mínimo:** ideal para o grande volume de dados regulatórios "guardados por obrigação".
- **Automação total:** uma vez configurada a política, a transição e a expiração acontecem sem intervenção.
- **Conformidade com retenção legal:** com S3 Object Lock é possível travar dados em modo WORM (gravado uma vez, somente leitura) para auditorias.
- **Recuperação sob demanda:** quando uma auditoria exige um dado arquivado, ele pode ser restaurado (com tempo de recuperação configurável conforme a urgência e o custo).

---

## Resumo Comparativo

| Ferramenta | Problema que resolve | Principal ganho |
|---|---|---|
| **S3 Intelligent-Tiering** | Dados que esfriam mas continuam armazenados na camada cara | Economia automática sem gestão manual |
| **CloudFront (CDN)** | Tráfego de saída repetido para as farmácias clientes | Redução de egress + menor latência |
| **S3 Lifecycle + Glacier** | Dados regulatórios de longo prazo ocupando armazenamento caro | Arquivamento de altíssima economia |

---

## Conclusão

Combinando as três ferramentas, a distribuidora ataca os dois grandes vetores de custo de dados:

1. **Armazenamento** — o Intelligent-Tiering otimiza os dados ativos e o conjunto Lifecycle + Glacier cuida do histórico de longo prazo, garantindo que cada dado esteja sempre na camada de menor custo compatível com seu uso.
2. **Tráfego** — o CloudFront reduz o egress ao servir conteúdo repetido a partir do cache de borda, diminuindo tanto o custo por GB quanto a carga sobre a origem.

O resultado é uma infraestrutura **mais barata, mais rápida e em conformidade** com as exigências regulatórias do setor farmacêutico, sem necessidade de investimento inicial em hardware.
