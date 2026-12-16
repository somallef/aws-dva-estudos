# RDS + Aurora + ElastiCache

Resumo dos tópicos estudados para o exame AWS Developer Associate (DVA-C02), adicionado conforme cada conceito é revisado.

## RDS — Overview

O **Amazon RDS (Relational Database Service)** é o serviço de **banco relacional gerenciado** da AWS. Você escolhe a engine e o tamanho da instância; a AWS cuida de provisionamento, patching do SO e da engine, backups, alta disponibilidade e monitoramento.

**Engines suportadas:** PostgreSQL, MySQL, MariaDB, Oracle, Microsoft SQL Server, IBM Db2 e **Aurora** (engine própria da AWS, vista separadamente).

**Sem acesso SSH à instância** — exceto no *RDS Custom* (Oracle e SQL Server). No exame: se a questão pedir acesso ao SO subjacente, a resposta é RDS Custom ou EC2.

### Read Replicas vs Multi-AZ

Os dois recursos criam cópias do banco, mas resolvem problemas diferentes: **Read Replicas escalam leitura**; **Multi-AZ garante alta disponibilidade**.

#### Read Replicas — escalabilidade de leitura

- Até **15 réplicas** por banco, na mesma AZ, em outra AZ ou em **outra região**.
- Replicação **assíncrona**: a réplica pode ficar alguns instantes atrás do primary → leitura **eventualmente consistente**.
- Cada réplica tem **seu próprio endpoint**: a aplicação precisa ser configurada para enviar as leituras (SELECT) para ele.
- Uma réplica pode ser **promovida** a banco independente — ação **manual**, que gera um **novo endpoint** e encerra a replicação com o primary.
- **Custo de rede:** replicação entre AZs na mesma região é gratuita; entre regiões é cobrada.

**Caso de uso — relatórios sem impactar o checkout:** um e-commerce usa um RDS PostgreSQL para pedidos. Todo fim de dia o time financeiro roda relatórios pesados de faturamento, e o checkout ficava lento nesse horário. A solução é criar uma Read Replica e apontar a ferramenta de BI para o endpoint dela: as gravações continuam no primary sem disputar recursos. Um atraso de alguns segundos nos dados do relatório é aceitável — por isso a replicação assíncrona não é problema aqui.

**Caso de uso — usuários em outra região:** uma plataforma com banco em `us-east-1` passa a atender clientes no Brasil, e as consultas de catálogo ficam lentas pela distância. Uma Read Replica em `sa-east-1` atende as leituras localmente, com o custo do tráfego de replicação entre regiões.

#### Multi-AZ — alta disponibilidade e disaster recovery

- O RDS mantém uma instância **standby** em outra AZ, com replicação **síncrona**: cada gravação só é confirmada depois de estar nas duas instâncias → sem perda de dados.
- **Um único endpoint DNS** para o banco.
- O standby **não aceita leitura nem escrita**: existe apenas para assumir em caso de falha.
- Converter Single-AZ → Multi-AZ **não gera downtime** (por baixo: snapshot → restore na outra AZ → sincronização).

**Failover automático e transparente:**

- **Automático:** o RDS detecta a falha e promove o standby a primary, sem intervenção humana.
- **Transparente:** o RDS atualiza o registro DNS do endpoint para apontar para a nova primary. A aplicação **não muda nenhuma configuração** — só reconecta no mesmo endereço.
- **Não é zero interrupção:** o failover leva \~**60 a 120 segundos** e as conexões abertas caem; a aplicação precisa de **retry/reconexão** e não deve cachear o DNS por muito tempo.
- **Gatilhos:** queda de AZ, falha da instância ou do storage da primary, mudança de tipo de instância, manutenção/patching e *Reboot with failover* (para testar o DR manualmente).

**Caso de uso — sistema de pagamentos:** uma fintech processa pagamentos 24x7 num RDS MySQL. Uma pane de hardware derruba a primary na AZ-a. O RDS promove o standby da AZ-b e atualiza o DNS; em \~1 minuto a API volta a processar, usando o mesmo endpoint e sem nenhum deploy. Nenhuma transação confirmada se perde, porque a replicação era síncrona.

**Caso de uso — upgrade de instância com mínimo downtime:** o banco precisa subir de `db.r6g.large` para `db.r6g.xlarge`. O RDS modifica primeiro o standby, faz o failover para ele e depois atualiza a antiga primary. A interrupção fica limitada ao tempo do failover.

#### Comparação

|  | Read Replica | Multi-AZ |
| --- | --- | --- |
| Objetivo | Escalar leitura | Alta disponibilidade / DR |
| Replicação | Assíncrona | Síncrona |
| Endpoint | Um por réplica | Um só (DNS atualizado no failover) |
| Aceita leitura | Sim | Não (standby passivo) |
| Outra região | Sim | Não (mesma região, outra AZ) |
| Troca para a cópia | Promoção manual, novo endpoint | Failover automático, mesmo endpoint |
| Perda de dados na troca | Possível | Nenhuma |

**Combinação cobrada no exame:** uma Read Replica também pode ser configurada como Multi-AZ, ficando ao mesmo tempo fonte de leitura e altamente disponível.

**Caso de uso — consulta de extrato que não pode parar:** um banco digital grava as transações no primary (Multi-AZ) e direciona todas as consultas de extrato do app para uma Read Replica, para não sobrecarregar as gravações. Com o tempo, a consulta de extrato vira funcionalidade crítica: se a réplica cair, os clientes ficam sem ver o saldo, mesmo com o primary funcionando. A solução é configurar a **própria Read Replica como Multi-AZ**: ela ganha um standby síncrono em outra AZ. Se a AZ da réplica falhar, o RDS faz o failover para esse standby e o **endpoint da réplica continua o mesmo** — as consultas voltam sozinhas, sem mudar a configuração do app.

**Pegadinhas:**

- "Escalar leitura" → Read Replica.
- "Alta disponibilidade sem mudar a aplicação" → Multi-AZ.
- "Read Replica como DR" exige promoção manual e novo endpoint — não é transparente.

## Aurora — Overview

O **Amazon Aurora** é a **engine de banco relacional própria da AWS**, criada para a nuvem e oferecida dentro do RDS — herda as características de serviço gerenciado (patching, backups, monitoramento, sem SSH).

**Compatibilidade:** compatível com **MySQL** e **PostgreSQL** — mesmos drivers e ferramentas, sem mudar a aplicação.

**O que o caracteriza:**

- **Performance:** a AWS divulga até \~**5x o MySQL** e \~**3x o PostgreSQL** padrão.
- **Storage compartilhado e distribuído:** os dados ficam em um volume de cluster que **cresce automaticamente** e mantém **6 cópias em 3 AZs**.
- **Arquitetura em cluster:** uma instância de escrita (*writer*) e até **15 réplicas de leitura**, todas lendo do mesmo storage.
- **Custo:** \~**20% mais caro** que o RDS tradicional, compensado pela eficiência e disponibilidade.

**No exame:** banco relacional compatível com MySQL/PostgreSQL com **mais performance e disponibilidade** que o RDS tradicional → Aurora.

### Aurora vs RDS tradicional

|  | RDS tradicional | Aurora |
| --- | --- | --- |
| Engines | PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2 | Compatível só com MySQL e PostgreSQL |
| Performance | A da engine padrão | Até \~5x o MySQL e \~3x o PostgreSQL |
| Storage | EBS por instância; você define o tamanho (auto scaling opcional até um limite máximo) | Volume de cluster lógico único, compartilhado por todas as instâncias, distribuído fisicamente em 6 cópias em 3 AZs, que cresce automaticamente |
| Cópias dos dados | 1 (Single-AZ) ou 2 (Multi-AZ, com standby) | 6 cópias em 3 AZs, sempre |
| Read Replicas | Até 15 (MySQL, MariaDB, PostgreSQL); até 5 (Oracle, SQL Server) — cada uma com seu próprio storage | Até 15, todas lendo o mesmo storage |
| Replicação para réplicas | Assíncrona, via engine (lag de segundos) | No nível do storage (lag tipicamente < 100 ms) |
| Endpoints | Um por instância/réplica; a aplicação distribui a leitura | Writer Endpoint + Reader Endpoint (balanceia conexões) |
| Alta disponibilidade | Multi-AZ: standby passivo, sem leitura | Qualquer réplica pode ser promovida a writer |
| Tempo de failover | \~60 a 120 segundos | Tipicamente < 30 segundos |
| Custo | Menor | \~20% mais caro |

### Arquitetura em cluster e endpoints

No Aurora, **todo banco é um cluster**: um volume de storage compartilhado + pelo menos uma instância (o *writer*), com ou sem réplicas. A aplicação não conecta diretamente nas instâncias: usa dois endpoints DNS gerenciados pelo Aurora.

**Writer Endpoint** (ou *Cluster Endpoint*)

- Aponta sempre para a **instância writer atual** — a única que aceita escrita.
- Recebe todas as **gravações** e as leituras que precisam do dado mais recente.
- Se o writer falhar, o Aurora promove uma réplica a writer e o **Writer Endpoint passa a apontar para ela automaticamente** — a aplicação só reconecta, sem mudar configuração (mesmo conceito de failover transparente do RDS Multi-AZ).

**Reader Endpoint**

- **Um único endpoint de leitura** para todas as réplicas do cluster.
- Faz **balanceamento de carga das conexões** entre as réplicas.
- A aplicação não precisa conhecer cada réplica: réplicas que entram ou saem passam a ser atendidas (ou deixam de ser) pelo mesmo endereço.
- Sem réplicas no cluster, o Reader Endpoint aponta para o writer.

**Pegadinha do exame:** o balanceamento é **por conexão, não por query** — uma conexão aberta fica presa à mesma réplica até ser fechada.

**Diferença para o RDS tradicional:** no RDS cada Read Replica tem seu próprio endpoint e a aplicação gerencia a distribuição; no Aurora, o Reader Endpoint faz isso.

### Alta disponibilidade

A alta disponibilidade do Aurora acontece em **duas camadas separadas**: a dos **dados** (storage) e a das **instâncias** (compute). As instâncias não guardam os dados — só processam as queries. Os dados ficam no volume de cluster, sempre replicado em 3 AZs, independente de quantas instâncias existam.

```
                    APLICAÇÃO
                 /             \
     Writer Endpoint        Reader Endpoint
            |                /           \
   +-----------------+  +-----------+  +-----------+
   |  WRITER (AZ-a)  |  | RÉPLICA 1 |  | RÉPLICA 2 |     CAMADA DE
   |  lê e escreve   |  |  (AZ-b)   |  |  (AZ-c)   |     INSTÂNCIAS
   +-----------------+  +-----------+  +-----------+
            \                 |              /
             \                |             /
  ================================================================
  |           VOLUME DE CLUSTER (lógico único)                   |
  |                                                              |   CAMADA DE
  |     AZ-a              AZ-b              AZ-c                 |   STORAGE
  |   [cópia 1]         [cópia 3]         [cópia 5]              |
  |   [cópia 2]         [cópia 4]         [cópia 6]              |
  ================================================================
```

#### Camada 1 — storage (os dados)

O volume é **um único lugar do ponto de vista lógico** (todas as instâncias usam o mesmo volume), mas **distribuído fisicamente**: dividido em segmentos de 10 GB, cada um replicado **6 vezes em 3 AZs** (2 cópias por AZ). As 6 cópias guardam os mesmos dados; num dado instante até 2 delas podem estar ligeiramente atrás, e se atualizam automaticamente.

Cada gravação vai para as 6 cópias, mas o Aurora trabalha com **quórum**:

- **Escrita:** confirmada quando **4 de 6** cópias gravaram.
- **Leitura:** precisa de **3 de 6** cópias disponíveis.

```
  Uma AZ inteira cai (AZ-a):

     AZ-a              AZ-b              AZ-c
   [cópia 1] X       [cópia 3] OK      [cópia 5] OK
   [cópia 2] X       [cópia 4] OK      [cópia 6] OK

   Restam 4 de 6 cópias  ->  escrita OK (4/6)  e  leitura OK (3/6)
```

- **Uma AZ inteira cai** (2 cópias perdidas) → o banco **continua lendo e escrevendo** normalmente.
- O storage é **autorreparável** (*self-healing*): cópias perdidas ou corrompidas são refeitas a partir das outras.

```
  Duas AZs caem (AZ-a e AZ-b):

     AZ-a              AZ-b              AZ-c
   [cópia 1] X       [cópia 3] X       [cópia 5] OK
   [cópia 2] X       [cópia 4] X       [cópia 6] OK

   Restam 2 de 6 cópias  ->  escrita FALHA (precisa 4/6)
                             leitura FALHA (precisa 3/6)
```

- **Duas AZs caem** → nenhum quórum é atingido: o banco **para de ler e escrever**, mas **sem perder dados** (as 2 cópias da AZ restante continuam lá). Quando uma AZ volta, o quórum se restabelece, o storage se autorrepara e o banco volta a operar.
- O desenho tolera a perda de **uma AZ inteira + um nó** sem perder dados ("AZ+1"); 2 AZs simultâneas na mesma região vão além do que um único cluster suporta com disponibilidade.

#### Camada 2 — instâncias (quem processa)

Se a **instância writer** cair, os dados estão intactos no volume — o problema é que ninguém aceita escrita. Aí entra o failover:

```
  ANTES                                   DEPOIS
  Writer Endpoint --> WRITER (AZ-a) X     Writer Endpoint --> RÉPLICA 1 (AZ-b)
                                                              (promovida a writer)
  Reader Endpoint --> RÉPLICA 1, 2        Reader Endpoint --> RÉPLICA 2
```

1. O Aurora detecta a falha do writer.
2. **Promove uma réplica** a novo writer. Como ela já lê o mesmo volume, **não há dados para copiar ou sincronizar** — é só uma troca de papel.
3. O **Writer Endpoint passa a apontar** para a nova writer.
4. A aplicação reconecta no mesmo endpoint. Tempo típico: **abaixo de 30 segundos**.

**Sem réplicas no cluster:** o Aurora cria uma **nova instância writer** sobre o mesmo volume. Os dados continuam seguros, mas a recuperação leva **minutos**. Para alta disponibilidade real, a prática recomendada é ter pelo menos uma réplica em outra AZ.

#### Resumo

| Falha | O que protege | Efeito |
| --- | --- | --- |
| Perda de cópias / de uma AZ no storage | Quórum 4/6 + self-healing | Nenhum: o banco segue lendo e escrevendo |
| Perda de duas AZs no storage | Durabilidade das 2 cópias restantes | Banco indisponível até uma AZ voltar, sem perda de dados |
| Queda da instância writer (com réplica) | Promoção da réplica + Writer Endpoint | Reconexão em < 30 s |
| Queda da instância writer (sem réplica) | Nova instância sobre o mesmo volume | Indisponível por alguns minutos, sem perda de dados |

### Casos de uso

**Caso de uso — aplicação MySQL no limite de performance** *(compatibilidade + performance + Writer Endpoint)*: um SaaS de gestão roda em RDS MySQL e, com o crescimento da base de clientes, as queries de escrita começam a degradar mesmo com instâncias maiores. O time migra para **Aurora MySQL**: por ser compatível, a aplicação continua usando o mesmo driver e as mesmas queries. A única mudança de configuração é trocar o endpoint antigo do RDS pelo **Writer Endpoint** do cluster. O ganho de performance vem da engine, sem reescrever código.

**Caso de uso — marketplace com leitura muito maior que escrita** *(cluster com réplicas no storage compartilhado + Reader Endpoint)*: num marketplace, para cada pedido gravado há milhares de buscas no catálogo. A API de pedidos usa o **Writer Endpoint**; o serviço de busca usa o **Reader Endpoint**, que distribui as conexões entre as réplicas. Como todas leem do **mesmo volume de storage**, adicionar uma réplica não exige copiar o banco inteiro — e ela passa a receber conexões pelo mesmo Reader Endpoint, sem mudar a configuração do serviço de busca.

**Caso de uso — sistema crítico com volume de dados imprevisível** *(storage auto-scaling + 6 cópias em 3 AZs + failover via Writer Endpoint)*: uma plataforma de logística registra eventos de rastreio de entregas, com volume que varia muito conforme a temporada. Com Aurora, ninguém precisa dimensionar disco: o volume **cresce sozinho**. Os dados ficam replicados **6 vezes em 3 AZs**, então a perda de uma AZ inteira não compromete os dados. Se o writer estiver na AZ que caiu, o Aurora promove uma réplica e o **Writer Endpoint passa a apontar para ela** — o serviço de rastreio só reconecta e volta a gravar.

## Segurança — RDS e Aurora

As camadas de segurança são **as mesmas nos dois serviços**.

### 1. Criptografia em repouso (at rest)

- Feita com **AWS KMS**, ativada **na criação** do banco/cluster.
- Cobre **storage, backups automáticos, snapshots, réplicas e logs**.
- **Regra das réplicas:** se o primary (ou o cluster) **não** é criptografado, as réplicas **também não podem** ser.
- **Não dá para ativar criptografia num banco existente.** Caminho:

```
banco não criptografado
   -> snapshot
   -> cópia do snapshot COM criptografia (KMS)
   -> restore do snapshot criptografado = novo banco criptografado
   -> aplicação passa a usar o novo endpoint
```

### 2. Criptografia em trânsito (in-flight)

- Conexão aplicação ↔ banco via **TLS/SSL**, com certificados fornecidos pela AWS.
- **Forçar** o uso de TLS muda por engine:
  - **PostgreSQL:** parâmetro `rds.force_ssl = 1` no **Parameter Group**.
  - **MySQL/MariaDB:** por usuário, no próprio banco: `ALTER USER ... REQUIRE SSL`.

### 3. Rede

- O banco roda dentro de uma **VPC**, normalmente em **subnets privadas**.
- Acesso controlado por **Security Groups** — boa prática: liberar a porta do banco **só para o Security Group da aplicação**, não para faixas de IP.
- A opção *Publicly accessible* define se o banco recebe IP público; em produção, desativada.

### 4. Autenticação (quem pode conectar)

- **Usuário e senha** tradicionais do banco.
- **IAM Database Authentication** (MySQL, MariaDB e PostgreSQL, inclusive no Aurora):
  - A aplicação usa uma **IAM Role** (ex.: role da instância EC2 ou da task ECS) para gerar um **token de autenticação** via SDK/CLI.
  - O token vale **15 minutos** e substitui a senha.
  - Exige conexão com **TLS**.
  - Vantagem: **nenhuma senha no código/configuração**; acesso gerenciado no IAM.
- **AWS Secrets Manager:** guarda as credenciais do banco com **rotação automática**; a aplicação busca a senha em tempo de execução.

### 5. Autorização (o que cada usuário pode fazer)

- Permissões **dentro do banco** (tabelas, schemas) são gerenciadas **no próprio banco**, com `GRANT`/`REVOKE`.
- O IAM controla **quem pode autenticar** (via IAM DB Auth) e **quem pode gerenciar o recurso** pela API da AWS (criar, apagar, modificar instâncias) — **não** permissões em tabelas.

### 6. Auditoria

- Logs do banco (erros, queries lentas, auditoria, conforme a engine) podem ser **enviados ao CloudWatch Logs** para retenção e alarmes.

### Casos de uso

**Caso de uso — conformidade (LGPD/PCI) num banco já em produção:** uma fintech descobre numa auditoria que o RDS PostgreSQL com dados de clientes foi criado **sem criptografia**. Como não dá para ligar a criptografia na instância existente, o time tira um **snapshot**, **copia com criptografia KMS**, **restaura** um novo banco a partir dele e aponta a aplicação para o novo endpoint. Para exigir dados protegidos em trânsito, configura `rds.force_ssl = 1` no Parameter Group — conexões sem TLS passam a ser recusadas.

**Caso de uso — eliminar senha de banco do código:** uma API em EC2 tinha a senha do banco Aurora MySQL num arquivo de configuração. O time ativa o **IAM Database Authentication** e dá à **role da instância EC2** permissão para conectar como um usuário específico do banco. A aplicação passa a gerar um token de 15 minutos a cada nova conexão: não existe mais senha armazenada, e revogar o acesso é só uma alteração de policy no IAM.

**Caso de uso — rotação de credenciais exigida pela segurança:** a política da empresa exige trocar as senhas de banco a cada 30 dias. Em vez de fazer isso manualmente e redeployar as aplicações, as credenciais vão para o **Secrets Manager** com **rotação automática**; as aplicações sempre buscam a senha atual nele.

**Caso de uso — isolar o banco na rede:** um RDS de produção fica em subnets privadas, sem acesso público. O Security Group do banco libera a porta 5432 **apenas para o Security Group das instâncias da aplicação**. Mesmo que alguém descubra o endpoint, não consegue chegar ao banco de fora da VPC.

### Pegadinhas

- "Criptografar banco existente" → snapshot → cópia criptografada → restore.
- "Réplica criptografada de master não criptografado" → não é possível.
- "Forçar SSL no PostgreSQL" → Parameter Group (`rds.force_ssl`); "no MySQL" → `REQUIRE SSL` no usuário.
- "Autenticar sem senha usando IAM Role" → IAM Database Authentication (token de 15 min).
- "Rotação automática de senha do banco" → Secrets Manager.
- "Permissão em tabela" → responsabilidade do banco (`GRANT`), não do IAM.

## RDS Proxy

O **RDS Proxy** é um **proxy de banco de dados totalmente gerenciado** que fica **entre a aplicação e o banco** (RDS ou Aurora): a aplicação conecta no proxy em vez de conectar direto no banco.

**Engines suportadas:** RDS MySQL, MariaDB, PostgreSQL e SQL Server; Aurora MySQL e Aurora PostgreSQL.

```
   SEM PROXY                              COM PROXY

  App App App App App                   App App App App App
   |   |   |   |   |                     |   |   |   |   |
   |   |   |   |   |   500 conexões      +---+---+---+---+
   v   v   v   v   v                             |
  +-----------------+                     +-------------+
  |      BANCO      |  sobrecarregado     |  RDS PROXY  |  pool de conexões
  +-----------------+                     +-------------+
                                                 |  50 conexões reaproveitadas
                                                 v
                                          +-------------+
                                          |    BANCO    |
                                          +-------------+
```

### O que ele resolve

**1. Pool de conexões**

- Abrir conexão com o banco é caro: consome CPU e memória do banco.
- O Proxy mantém um **pool de conexões abertas** com o banco e as **compartilha** entre muitos clientes.
- Resultado: menos conexões no banco, menos consumo de recursos e fim do erro *"too many connections"*.

**2. Failover mais rápido**

- No failover (RDS Multi-AZ ou Aurora), o Proxy **detecta o novo primary sozinho**, sem depender da propagação de DNS.
- As conexões da aplicação com o Proxy **continuam abertas**; só as conexões internas Proxy → banco são refeitas.
- Reduz o tempo de failover em **até 66%**.

**3. Segurança**

- Pode **exigir IAM Authentication** dos clientes que conectam nele.
- As credenciais que o Proxy usa para conectar no banco ficam no **Secrets Manager**.
- **Nunca é público:** só acessível de dentro da **VPC**.

### Características

- **Serverless:** escala a capacidade automaticamente, sem instância para gerenciar.
- **Alta disponibilidade:** roda em múltiplas AZs.
- **Sem mudança de código:** mesmos drivers; só troca o endpoint do banco pelo endpoint do Proxy.

### Como o Proxy reaproveita as conexões (multiplexação)

**Sem proxy, o banco não fecha a conexão ao terminar o processamento** — o problema é o contrário. Cada conexão do cliente é **uma conexão exclusiva no banco**, do início ao fim. Entre um request e outro ela fica **aberta e ociosa**, ocupando memória e um slot no limite de conexões, até o cliente fechar ou dar timeout.

```
 Conexão A (banco): [query]......ociosa......[query]......ociosa......
 Conexão B (banco): ....[query]......ociosa.........[query]...........
 -> 2 conexões presas no banco, trabalhando só uma fração do tempo
```

**Com proxy**, o cliente conecta no **Proxy**. O Proxy **empresta** uma conexão do banco **só durante a transação** (ou a instrução, em autocommit) e **a devolve ao pool** assim que ela termina — outro cliente pode usá-la em seguida.

```
 Cliente A -> Proxy: [query]..........[query]..........
 Cliente B -> Proxy: ....[query]..........[query]......
 Conexão X (banco):  [A][B]...........[A][B]...........
 -> 1 conexão no banco atendendo os dois clientes
```

O que fica ocioso agora é a conexão cliente → Proxy, que é barata; a conexão com o banco é aproveitada ao máximo.

**As conexões não ficam abertas indefinidamente:**

- **Conexões ociosas dos clientes** são fechadas após um **idle timeout** (padrão 30 minutos).
- **Conexões com o banco** ficam no pool e são reaproveitadas; o Proxy fecha as ociosas que excedem um percentual configurado e abre novas conforme a demanda, respeitando um limite máximo definido como percentual do `max_connections` do banco.

**Ressalva — pinning:** se a sessão guardar estado (ex.: `SET` de variável de sessão, tabela temporária), o Proxy não consegue compartilhar aquela conexão e a "prende" ao cliente até o fim da sessão, reduzindo o ganho da multiplexação.

### RDS Proxy + pool da aplicação (HikariCP / Spring Boot)

O **HikariCP** (pool padrão do Spring Boot) e o RDS Proxy **se complementam** — atuam em pontos diferentes:

```
 Container 1 [Hikari: 10 conexões] --\
 Container 2 [Hikari: 10 conexões] ---+--> RDS PROXY --[ ~20 conexões ]--> BANCO
 ...                                  |
 Container 30 [Hikari: 10 conexões] -/
        300 conexões com o Proxy             poucas conexões reais no banco
```

- **Hikari:** pool **local, por aplicação/container** — evita abrir conexão nova a cada request. Mas cada container mantém suas conexões, e elas se somam (30 × 10 = 300).
- **RDS Proxy:** pool **central, compartilhado por todos os clientes** — recebe as 300 conexões (baratas para ele) e as multiplexa em poucas conexões reais com o banco.

Na prática, **mantém-se o Hikari** e normalmente:

- reduz-se o tamanho do pool de cada aplicação, já que o Proxy absorve a escala;
- configura-se o `maxLifetime` do Hikari **menor** que o idle timeout do Proxy (padrão 30 min), para o Hikari renovar a conexão antes que o Proxy a feche.

### Casos de uso

**Caso de uso — Lambda acessando banco relacional (clássico do exame):** uma API serverless com Lambda consulta um RDS PostgreSQL. Num pico, o Lambda escala para 1.000 execuções simultâneas, cada uma abrindo sua própria conexão: o banco estoura o limite de conexões e passa a recusar requisições. Com o **RDS Proxy**, as 1.000 execuções conectam no Proxy, que reaproveita algumas dezenas de conexões com o banco. O Lambda precisa estar na **mesma VPC** do Proxy.

**Caso de uso — microsserviços com escala horizontal:** uma aplicação Spring Boot roda em dezenas de containers no ECS, cada um com seu pool Hikari. Em dias de promoção, o auto scaling sobe 3x mais containers e o número de conexões no Aurora explode — o banco gasta recursos gerenciando conexões em vez de executar queries. O **RDS Proxy** centraliza o pool: o número de conexões reais no banco fica estável mesmo com mais containers.

**Caso de uso — reduzir o impacto de failover:** um sistema de pagamentos em RDS MySQL Multi-AZ tinha \~2 minutos de erros a cada failover, por causa da queda das conexões e da propagação de DNS. Com o **RDS Proxy** na frente, as conexões da aplicação com o Proxy se mantêm, o Proxy redireciona para o novo primary e a janela de erro cai drasticamente.

**Caso de uso — centralizar autenticação via IAM:** a equipe de segurança quer que nenhuma aplicação tenha senha de banco. O **RDS Proxy** passa a exigir **IAM Authentication** dos clientes e usa credenciais do **Secrets Manager** para falar com o banco; as aplicações só precisam de uma IAM Role com permissão para conectar no Proxy.

### Pegadinhas

- "Lambda com muitas conexões ao RDS/Aurora" → RDS Proxy.
- "Reduzir tempo de failover" / "manter conexões durante failover" → RDS Proxy.
- "Forçar IAM Auth para acessar o banco" → IAM DB Auth direto no banco **ou** RDS Proxy com IAM Auth obrigatória.
- "Acessar o RDS Proxy pela internet" → não é possível (só VPC).
- "Mudar código para usar o Proxy" → não é necessário, só trocar o endpoint.

## ElastiCache — Overview

O **Amazon ElastiCache** é o serviço de **cache em memória gerenciado** da AWS — assim como o RDS gerencia bancos relacionais, o ElastiCache gerencia engines de cache. A AWS cuida de provisionamento, patching, monitoramento e recuperação de falhas.

**Engines suportadas:** **Valkey** (fork open source do Redis), **Redis OSS** e **Memcached**.

**O que o caracteriza:**

- **Dados em memória (RAM):** latência de **sub-milissegundo**, muito mais rápida que ler do disco de um banco.
- **Reduz a carga do banco:** leituras frequentes passam a ser atendidas pelo cache, não pelo RDS/Aurora.
- **Permite aplicações stateless:** o estado do usuário (ex.: sessão) fica no cache, e qualquer instância da aplicação consegue atendê-lo.
- **Exige mudança no código da aplicação:** é a aplicação que decide o que buscar, gravar e invalidar no cache — ao contrário do RDS Proxy, não basta trocar um endpoint.

**No exame:** "reduzir latência de leitura", "aliviar o banco em workloads de muita leitura" ou "guardar sessão de usuário fora da instância" → ElastiCache.

### Casos de uso

**Caso de uso — catálogo de produtos com muita leitura** *(reduz a carga do banco + latência)*: num e-commerce, a página de produto consulta o Aurora a cada acesso, e os mesmos produtos são lidos milhares de vezes por minuto. A aplicação passa a consultar primeiro o **ElastiCache**: se o produto estiver lá, responde em sub-milissegundo; se não, busca no banco e grava no cache. O banco deixa de receber a maior parte das leituras repetidas.

**Caso de uso — sessão de usuário em aplicação com auto scaling** *(aplicação stateless)*: uma aplicação web roda em várias instâncias EC2 atrás de um Load Balancer, e a sessão ficava na memória de cada instância — quando o auto scaling removia uma instância, os usuários dela eram deslogados. Com a sessão no **ElastiCache**, qualquer instância atende qualquer usuário, e escalar ou derrubar instâncias não afeta quem está logado.

**Caso de uso — resultado de consulta cara** *(reduz a carga do banco)*: um dashboard executa uma query de agregação pesada que leva segundos e cujo resultado muda pouco ao longo do dia. A aplicação guarda o resultado no **ElastiCache** com tempo de expiração, e os acessos seguintes leem do cache em vez de reexecutar a query.

### Alta disponibilidade

A alta disponibilidade no ElastiCache **depende da engine**: **Valkey/Redis** têm replicação e failover automático; **Memcached não tem**.

#### Valkey / Redis — replicação + Multi-AZ

Os nós são organizados em **shards**. Cada shard tem:

- **1 nó primary** — recebe leitura e escrita;
- **até 5 réplicas** — cópias para leitura e failover, que podem ficar em outras AZs.

A replicação primary → réplicas é **assíncrona**.

Com **Multi-AZ com failover automático** habilitado:

1. O primary falha.
2. O ElastiCache **promove uma réplica** a novo primary.
3. O **endpoint do primary passa a apontar para ela** (DNS) — a aplicação só reconecta, sem mudar configuração.

Mesmo conceito de failover transparente do RDS Multi-AZ, com uma diferença: como a replicação é **assíncrona**, as **escritas mais recentes** que ainda não chegaram à réplica **podem se perder** no failover.

**Cluster Mode Disabled — 1 shard só**

```
            Primary Endpoint (escrita)     Reader Endpoint (leitura)
                     |                        /            \
              +-------------+         +-----------+   +-----------+
              |   PRIMARY   |  ---->  | RÉPLICA 1 |   | RÉPLICA 2 |
              |   (AZ-a)    |  async  |  (AZ-b)   |   |  (AZ-c)   |
              +-------------+         +-----------+   +-----------+
              todos os nós têm TODOS os dados
```

- Todos os dados em todos os nós.
- **Leitura** escala com réplicas; **escrita** só escala com nó maior (*scale up*).
- Endpoints: **Primary Endpoint** (escrita) e **Reader Endpoint** (leitura, balanceando entre réplicas).

**Cluster Mode Enabled — vários shards (particionamento)**

```
                       Configuration Endpoint
                 /               |               \
        +--------------+  +--------------+  +--------------+
        |   SHARD 1    |  |   SHARD 2    |  |   SHARD 3    |
        | chaves A–H   |  | chaves I–P   |  | chaves Q–Z   |
        | primary      |  | primary      |  | primary      |
        | + réplicas   |  | + réplicas   |  | + réplicas   |
        +--------------+  +--------------+  +--------------+
        cada shard tem SÓ uma parte dos dados, com failover próprio
```

- Dados **divididos entre shards** — cada shard guarda uma parte das chaves.
- **Escrita e memória escalam horizontalmente** (*scale out*): mais shards = mais capacidade.
- Cada shard tem seu primary e suas réplicas, com **failover independente**.
- A aplicação conecta num **Configuration Endpoint**, que descobre a topologia do cluster.

#### Memcached — sem alta disponibilidade

```
        +---------+     +---------+     +---------+
        | NÓ 1    |     | NÓ 2    |     | NÓ 3    |
        | (AZ-a)  |     | (AZ-b)  |     | (AZ-c)  |
        +---------+     +---------+     +---------+
        dados divididos entre os nós, SEM réplicas
        nó 2 cai  ->  os dados dele são PERDIDOS
```

- **Sem replicação e sem failover.**
- Com vários nós, os dados são **divididos** entre eles; se um nó cai, **a parte dos dados que estava nele se perde** (o cache não para, mas essa fração vira cache miss).
- Espalhar os nós por AZs **reduz o impacto** da queda de uma AZ, mas **não é alta disponibilidade**.

#### Resumo

|  | Valkey/Redis (Cluster Mode Disabled) | Valkey/Redis (Cluster Mode Enabled) | Memcached |
| --- | --- | --- | --- |
| Réplicas | Até 5 | Até 5 por shard | Não tem |
| Failover automático | Sim (Multi-AZ) | Sim, por shard | Não |
| Particionamento | Não (1 shard) | Sim (vários shards) | Sim (entre nós) |
| Escala de escrita | Vertical (*scale up*) | Horizontal (*scale out*) | Horizontal |
| Queda de um nó | Réplica assume | Réplica do shard assume | Dados do nó perdidos |

**Caso de uso — sessão de usuário que não pode sumir** *(Redis com Multi-AZ, Cluster Mode Disabled)*: a sessão dos usuários de um internet banking fica no ElastiCache; se o nó caísse sem réplica, todos seriam deslogados de uma vez. Com primary na AZ-a e réplicas nas AZs b e c, com failover automático, uma falha no primary é coberta pela réplica promovida em segundos — a aplicação reconecta no mesmo Primary Endpoint e os usuários continuam logados (no máximo, sessões das últimas frações de segundo se perdem, pela replicação assíncrona).

**Caso de uso — cache grande demais para um nó** *(Cluster Mode Enabled)*: um marketplace guarda centenas de GB de dados de produtos no cache, com alto volume de escrita — um único primary não comporta nem a memória nem as escritas. Com **Cluster Mode Enabled** e 6 shards (cada um com réplicas), dados e escritas se dividem entre 6 primaries. Se o primary do shard 3 falhar, só aquele shard faz failover; os outros 5 nem percebem.

**Caso de uso — cache simples onde perder dados é aceitável** *(Memcached)*: um site de notícias faz cache de páginas renderizadas, que podem ser recriadas a qualquer momento a partir do banco. A perda de um nó só gera alguns cache misses temporários — pagar por réplicas não compensa, e o Memcached atende bem.

**Pegadinhas:**

- "Cache com alta disponibilidade e failover automático" → Valkey/Redis com Multi-AZ, **nunca Memcached**.
- "Escalar escrita/memória do Redis horizontalmente" → Cluster Mode Enabled (mais shards).
- "Escalar leitura" → adicionar réplicas.
- "Replicação no ElastiCache Redis" → assíncrona; pode perder as escritas mais recentes no failover.

### Estratégias de cache — Lazy Loading

O **Lazy Loading** (também *Cache-Aside* ou *Lazy Population*) é a estratégia em que **o dado só é colocado no cache quando alguém o pede**. O cache começa vazio e vai sendo preenchido conforme as leituras acontecem.

```
                 1. busca no cache
   APLICAÇÃO  ----------------------->  ELASTICACHE
       |      <-----------------------
       |         CACHE HIT: retorna o dado (fim)
       |
       |   CACHE MISS:
       |      2. busca no banco
       +---------------------------->  RDS / AURORA
       |      <----------------------
       |      3. grava o dado no cache
       +---------------------------->  ELASTICACHE
       |
       4. retorna o dado ao cliente
```

- **Cache hit:** o dado está no cache e é devolvido direto — uma ida só.
- **Cache miss:** o dado não está no cache; a aplicação busca no banco, **grava no cache** e devolve. A próxima leitura do mesmo dado já será hit.

Pseudocódigo (o exame costuma mostrar algo assim):

```python
def get_user(user_id):
    record = cache.get(user_id)          # 1. tenta o cache
    if record is None:                   # cache miss
        record = db.query("SELECT * FROM users WHERE id = ?", user_id)  # 2. banco
        cache.set(user_id, record)       # 3. popula o cache
    return record                        # 4. retorna
```

**Prós**

- **Só o que é lido vai para o cache:** não gasta memória com dados que ninguém consulta.
- **Falha do cache não é fatal:** se um nó do ElastiCache cair ou for substituído, a aplicação continua funcionando — só tem mais cache misses até o cache se repreencher.
- **Simples de implementar:** a lógica fica toda no caminho de leitura.

**Contras**

- **Penalidade no cache miss:** um miss custa **3 idas** (cache → banco → gravar no cache) — a primeira leitura de cada dado fica **mais lenta** do que sem cache.
- **Dado desatualizado (stale):** se o dado mudar no banco, o cache **não fica sabendo** e continua devolvendo a versão antiga.
- **Cache frio:** logo após subir um cluster novo ou depois de uma falha, todas as leituras são misses e o banco recebe a carga toda de uma vez.

**Caso de uso — perfil de usuário numa rede social** *(só o que é lido vai para o cache)*: a plataforma tem 50 milhões de usuários cadastrados, mas só uma fração acessa o app num dia. Com Lazy Loading, só os perfis realmente consultados ocupam memória no cache — colocar todos os 50 milhões de antemão seria caro e inútil.

**Caso de uso — catálogo de produtos tolerante a falha do cache** *(falha não é fatal + cache frio)*: num e-commerce, um nó do ElastiCache é substituído durante uma manutenção. As páginas de produto continuam funcionando, porque cada miss busca no Aurora e repreenche o cache. Por alguns minutos a latência sobe e o banco recebe mais carga, até o cache "esquentar" de novo.

**Caso de uso — onde o contra aparece** *(dado stale)*: o preço de um produto é alterado no banco de R$ 100 para R$ 80, mas o cache ainda guarda R$ 100. Até essa entrada sair do cache, os clientes continuam vendo o preço antigo. Para dados que mudam com frequência e precisam estar sempre corretos, Lazy Loading sozinho não basta.

### Estratégias de cache — Write-Through

No **Write-Through**, **toda vez que um dado é gravado ou atualizado no banco, ele também é gravado no cache**. O cache é alimentado pelo **caminho de escrita**, não pelo de leitura.

```
   ESCRITA (ex.: atualizar um produto)

                 1. grava no banco
   APLICAÇÃO  ----------------------->  RDS / AURORA
       |
       |         2. grava no cache
       +---------------------------->  ELASTICACHE


   LEITURA

                 busca no cache
   APLICAÇÃO  ----------------------->  ELASTICACHE
              <-----------------------
                 CACHE HIT: dado sempre atualizado
```

- Na **escrita**, a aplicação grava no banco **e** no cache, em sequência.
- Na **leitura**, o dado já está no cache e **reflete a última escrita**.

Pseudocódigo:

```python
def save_user(user_id, values):
    record = db.query("UPDATE users SET ... WHERE id = ?", user_id, values)  # 1. banco
    cache.set(user_id, record)                                                # 2. cache
    return "ok"
```

**Prós**

- **Cache nunca desatualizado:** cada escrita atualiza o cache — não existe dado stale.
- **Leituras rápidas:** dado que já foi escrito é sempre cache hit.
- **Penalidade vai para a escrita, não para a leitura:** cada escrita custa **2 idas** (banco + cache). Usuários costumam tolerar melhor uma escrita um pouco mais lenta ("salvar perfil") do que uma leitura lenta ("abrir a página").

**Contras**

- **Dado ausente até ser escrito:** um dado que existe no banco mas **nunca foi atualizado** desde que o cache subiu **não está no cache**. Por isso o Write-Through costuma ser **combinado com Lazy Loading**, que cobre esses misses.
- **Cache churn (desperdício de memória):** tudo que é escrito vai para o cache, inclusive dados que **ninguém vai ler**.
- **Escrita mais lenta:** toda escrita ganha a ida extra ao cache.

**Caso de uso — preço e estoque de produtos** *(cache nunca desatualizado)*: no e-commerce do exemplo anterior, o preço muda de R$ 100 para R$ 80. Com Write-Through, a mesma operação que atualiza o Aurora grava o novo preço no ElastiCache — o próximo cliente que abre a página já vê R$ 80. É o problema de dado stale do Lazy Loading resolvido.

**Caso de uso — placar de um jogo online** *(leituras rápidas + penalidade na escrita)*: a pontuação de cada jogador é atualizada a cada partida e lida o tempo todo por milhares de pessoas acompanhando o ranking. Cada fim de partida grava no banco e no cache; todas as leituras do ranking são hits, com o dado atualizado. A ida extra na escrita não é percebida pelo jogador.

**Caso de uso — onde o contra aparece** *(cache churn)*: um sistema de logs de auditoria grava milhões de registros por dia, mas quase nenhum é consultado depois. Usar Write-Through aqui encheria o cache de dados que ninguém lê, desperdiçando memória cara — nesse cenário, não compensa.

### Evictions e TTL

**Eviction** é a **remoção de um dado do cache**. A memória do cache é limitada e cara, então os dados precisam sair em algum momento. Isso acontece de três formas:

1. **Remoção explícita:** a própria aplicação apaga a chave (ex.: `cache.delete(user_id)` após excluir o usuário no banco).
2. **Memória cheia:** sem espaço, o ElastiCache remove itens para abrir lugar para os novos — primeiro os **menos usados recentemente** (**LRU**, *Least Recently Used*).
3. **Expiração por TTL:** o item é removido automaticamente quando seu tempo de vida acaba.

```
   MEMÓRIA CHEIA -> remove o que foi menos acessado recentemente (LRU)

   [produto A] acessado há 2s     <- fica
   [produto B] acessado há 10s    <- fica
   [produto C] acessado há 3h     <- REMOVIDO para abrir espaço
   [novo item] -----------------> entra
```

**Muitas evictions por memória cheia** indicam cache **pequeno demais** para o volume de dados → **escalar o cluster**: nós maiores (*scale up*) ou mais nós (*scale out*). Cai no exame.

#### TTL (Time To Live)

**TTL** é o **tempo de vida** definido para cada item ao gravá-lo no cache. Quando o tempo acaba, o item **expira** e é removido; a próxima leitura vira cache miss e busca o dado atualizado no banco.

```python
cache.set(product_id, record, ttl=300)   # expira em 300 segundos (5 minutos)
```

O TTL complementa as duas estratégias:

- **Com Lazy Loading:** **limita o tempo de dado stale** — mesmo sem ninguém avisar o cache, o dado antigo sai sozinho depois do TTL.
- **Com Write-Through:** **limpa o cache churn** — dados escritos que ninguém lê expiram e liberam memória.

**Escolher o TTL é um equilíbrio:**

| TTL | Vantagem | Desvantagem |
| --- | --- | --- |
| Curto (segundos/minutos) | Dado mais atualizado | Mais cache misses, mais carga no banco |
| Longo (horas/dias) | Mais cache hits, menos carga no banco | Dado pode ficar desatualizado por mais tempo |

O valor depende do dado: de **segundos** (algo que muda muito, como cotações e estoque) a **horas ou dias** (algo que quase não muda, como descrição de produto ou lista de cidades).

**Caso de uso — cotação de moedas com TTL curto** *(limitar dado stale no Lazy Loading)*: um app de câmbio exibe a cotação do dólar, que muda a todo momento e vem de uma API externa lenta. A cotação é guardada no cache com **TTL de 10 segundos**: os milhares de acessos dentro dessa janela leem do cache, e o dado nunca fica mais de 10 segundos desatualizado.

**Caso de uso — sessão de usuário com TTL de inatividade** *(expiração automática)*: a sessão é guardada no ElastiCache com **TTL de 30 minutos**, renovado a cada request. Se o usuário fica 30 minutos sem interagir, a sessão expira sozinha e ele precisa logar de novo — sem nenhum job de limpeza.

**Caso de uso — evictions alertando cache subdimensionado** *(memória cheia)*: na Black Friday, o e-commerce passa a consultar muito mais produtos diferentes. O cache enche, produtos começam a ser removidos por LRU antes de serem reaproveitados e a taxa de cache hit despenca — o banco volta a receber a carga. O time vê o aumento de evictions no monitoramento e **escala o cluster do ElastiCache** adicionando nós.

## MemoryDB

O **Amazon MemoryDB** (lançado como *MemoryDB for Redis*, hoje compatível com **Valkey** e **Redis OSS**) é um **banco de dados em memória durável**: mesma interface e comandos do Redis, mas feito para ser o **banco principal** da aplicação — não uma camada de cache na frente de outro banco.

**O que o caracteriza:**

- **Durabilidade:** toda escrita é gravada num **log de transações distribuído em múltiplas AZs** antes de ser confirmada — se um nó cair, **nenhum dado confirmado se perde**.
- **Performance de memória:** leituras em **microssegundos**, escritas em **poucos milissegundos** (um pouco mais lentas que no ElastiCache, por causa da gravação no log).
- **Multi-AZ por padrão:** alta disponibilidade com failover automático faz parte do serviço.
- **Compatível com Redis/Valkey:** mesmas estruturas de dados (strings, hashes, listas, sets, sorted sets) e mesmos clientes.

### MemoryDB vs ElastiCache

|  | ElastiCache | MemoryDB |
| --- | --- | --- |
| Papel | **Cache** na frente de um banco | **Banco de dados principal** |
| Durabilidade | Dados podem se perder (o banco de origem é a fonte da verdade) | Durável: log de transações Multi-AZ |
| Escrita | Mais rápida (sub-milissegundo) | Um pouco mais lenta (poucos milissegundos) |
| Arquitetura típica | Aplicação → cache → RDS/Aurora | Aplicação → MemoryDB (sem banco por trás) |

**No exame:** "performance de Redis **com durabilidade**" ou "banco **principal** em memória compatível com Redis" → MemoryDB; "cache para aliviar o banco" → ElastiCache.

### Casos de uso

**Caso de uso — carrinho de compras como banco principal** *(durabilidade + performance)*: um e-commerce usava ElastiCache para os carrinhos e precisava sincronizar tudo com o Aurora para não perder dados — duas fontes de dados e lógica duplicada. Com **MemoryDB**, o carrinho vive só nele: leitura e escrita rápidas, e os itens não se perdem se um nó falhar. O Aurora sai desse fluxo.

**Caso de uso — ranking de jogo online sem banco relacional por trás** *(estruturas do Redis + durabilidade)*: o ranking usa *sorted sets* do Redis, que ordenam jogadores por pontuação automaticamente. Com ElastiCache seria preciso persistir as pontuações em outro banco; com **MemoryDB**, o próprio ranking é durável — se um nó cair, ninguém perde a pontuação.

**Caso de uso — microsserviço que precisa de baixa latência e não pode perder estado** *(substitui cache + banco)*: um serviço antifraude consulta e atualiza o histórico recente de transações de cada cliente em poucos milissegundos, e esse histórico não pode sumir numa falha. Com **MemoryDB**, uma única camada entrega velocidade de memória e durabilidade, sem a complexidade de manter cache e banco sincronizados.
