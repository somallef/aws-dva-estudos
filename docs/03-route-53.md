# Route 53

## Route 53 — Overview

O Route 53 é o serviço de **DNS gerenciado** da AWS. Ele é um **servidor DNS autoritativo**: a fonte oficial das respostas sobre os domínios hospedados nele. Na prática, isso significa que **você tem controle total dos registros** do seu domínio (criar, alterar, remover) pela console, CLI ou API.

Além disso, o Route 53 também faz **registro de domínios**. É um serviço **global**, não regional, e o único da AWS com **SLA de 100% de disponibilidade**. O nome vem da porta 53, a porta padrão do DNS.

### O que o caracteriza

- **Hosted zones:** guardam os registros DNS de um domínio. São **públicas** (respondem na internet) ou **privadas** (respondem só dentro de VPCs).
- **Records:** cada registro tem tipo (A, AAAA, CNAME, NS…), valor e TTL. A AWS acrescenta o **Alias**, um registro próprio que aponta direto para recursos da AWS.
- **Health checks:** verificam se um endpoint está saudável e permitem que o DNS pare de entregar quem estiver fora do ar.
- **Routing policies:** definem como o Route 53 escolhe a resposta quando há mais de um destino possível.

### Problemas que ele resolve

| Problema | Como o Route 53 resolve |
| --- | --- |
| Manter servidores DNS próprios, com disponibilidade e escala | DNS totalmente gerenciado, global, com SLA de 100% |
| Apontar um domínio para recursos AWS cujo IP muda (ELB, CloudFront, S3 website) | **Alias records**, que acompanham o recurso automaticamente |
| Apontar o domínio raiz (`exemplo.com`), onde CNAME não é permitido | Alias também funciona no **zone apex** |
| Tirar do ar, sem intervenção manual, um destino que caiu | **Health checks** com **failover** para um destino secundário |
| Mandar o usuário para o destino mais adequado | Routing policies por **latência**, **geolocalização** ou **proximidade** |
| Dividir tráfego em proporções (canary, blue/green) | Routing policy **weighted** |
| Resolver nomes internos dentro da VPC, sem expô-los na internet | **Private hosted zones** |
| Comprar e gerenciar domínios | **Registrador de domínios** integrado |

## TLD (Top-Level Domain)

O **TLD** (domínio de topo) é a **última parte do nome**, logo depois do último ponto:

- `exemplo.com` → TLD `.com`
- `gov.br` → TLD `.br`
- `exemplo.com.br` → TLD `.br`. O `.com` aqui é um nível abaixo, dentro do `.br`.

Um nome de domínio se lê **da direita para a esquerda**, do mais genérico ao mais específico:

```
www  .  exemplo  .  com  .  (root)
 │        │         │        └─ raiz, normalmente omitida
 │        │         └─ TLD
 │        └─ domínio (o que você registra)
 └─ subdomínio
```

### Tipos

| Tipo | Exemplos | Observação |
| --- | --- | --- |
| **gTLD** (genérico) | `.com`, `.org`, `.net`, `.dev`, `.app` | Não ligados a um país |
| **ccTLD** (código de país) | `.br`, `.pt`, `.uk`, `.jp` | Um por país, com duas letras |

### Registry

Cada TLD tem um **registry**, a organização responsável por ele. Ela mantém os servidores que respondem "quem cuida de `exemplo.com`?". O `.com` é da **Verisign**, e o `.br` é do **NIC.br**. Por isso o TLD é a camada entre o root e o servidor autoritativo do domínio.

## Tipos de registro: A, AAAA, CNAME e NS

Cada registro liga um **nome** a um **valor**. A diferença entre os tipos está no tipo de valor:

| Tipo | Aponta o nome para | Exemplo | Uso típico |
| --- | --- | --- | --- |
| **A** | Um endereço **IPv4** | `api.exemplo.com → 203.0.113.10` | Ligar o nome ao IP de um servidor (uma EC2 com Elastic IP, por exemplo) |
| **AAAA** | Um endereço **IPv6** | `api.exemplo.com → 2001:db8::10` | O mesmo que o A, para clientes que usam IPv6 |
| **CNAME** | **Outro nome** | `www.exemplo.com → exemplo.com` | Criar um apelido para um nome que já existe |
| **NS** | Os **name servers** que respondem pela zona | `exemplo.com → ns-123.awsdns-45.com` | Dizer quais servidores são autoritativos para o domínio (delegação) |

Resumo:

- O nome deve ir para um IP → **A** (IPv4) ou **AAAA** (IPv6).
- O nome deve virar outro nome → **CNAME**, fora do domínio raiz.
- É preciso informar quem responde pela zona → **NS**.

### A e AAAA (dual-stack)

Um mesmo nome pode ter **dois registros ao mesmo tempo**: um A com o IPv4 e um AAAA com o IPv6. Os dois levam ao mesmo servidor, cada um por uma versão do protocolo IP. Esse arranjo se chama **dual-stack**.

| Nome | Tipo | Valor |
| --- | --- | --- |
| `api.exemplo.com` | A | `203.0.113.10` |
| `api.exemplo.com` | AAAA | `2001:db8::10` |

O que acontece em cada cliente:

- **Notebook numa rede só com IPv4:** pergunta pelo registro A, recebe `203.0.113.10` e conecta por IPv4.
- **Celular num 4G/5G com IPv6:** pergunta pelos dois registros e recebe os dois endereços. Dá preferência ao IPv6 e conecta em `2001:db8::10`. Se o IPv6 falhar, tenta o IPv4.
- **Nome só com o registro A:** o celular pede o AAAA e não recebe nada. Usa o registro A e conecta por IPv4, desde que a rede dele também tenha IPv4.

Na AWS, uma EC2 com um IPv4 público e um IPv6 atribuído pode ter os dois registros com o mesmo nome. Um ALB configurado como **dualstack** também recebe tráfego pelos dois protocolos.

### CNAME

O CNAME diz que um nome é um **apelido de outro nome**. Ele não devolve um IP: o resolver recebe o outro nome e continua a resolução até chegar a um A ou AAAA.

**Exemplo 1: `www` como apelido do domínio**

| Nome | Tipo | Valor |
| --- | --- | --- |
| `exemplo.com` | A | `203.0.113.10` |
| `www.exemplo.com` | CNAME | `exemplo.com` |

1. O DNS responde: "`www.exemplo.com` é um apelido de `exemplo.com`".
2. O resolver consulta `exemplo.com` e recebe `203.0.113.10`.
3. O navegador conecta em `203.0.113.10`.

A vantagem é que, se o IP mudar, você altera **só o registro A**, e o `www` acompanha a mudança.

**Exemplo 2: apontar para um serviço de terceiros**

| Nome | Tipo | Valor |
| --- | --- | --- |
| `blog.exemplo.com` | CNAME | `meublog.plataforma.com` |

Você não sabe e não controla o IP da plataforma. Ela pode trocar de IP quando quiser, e o seu `blog.exemplo.com` continua funcionando, porque aponta para o **nome** dela.

**Exemplo 3: apontar para um load balancer da AWS**

| Nome | Tipo | Valor |
| --- | --- | --- |
| `app.exemplo.com` | CNAME | `meu-alb-123456.us-east-1.elb.amazonaws.com` |

Um ALB não tem IP fixo, só um nome DNS. A AWS troca os IPs do ALB conforme ele escala, e o CNAME segue o nome do ALB.

**Onde o CNAME não pode ser usado**

No domínio raiz (**zone apex**):

| Nome | Tipo | Valor | |
| --- | --- | --- | --- |
| `exemplo.com` | CNAME | `meu-alb-123456.us-east-1.elb.amazonaws.com` | Não permitido |

O domínio raiz sempre tem os registros NS e SOA da zona, e o CNAME não pode coexistir com outros registros do mesmo nome.

Junto com outro registro do mesmo nome:

| Nome | Tipo | Valor | |
| --- | --- | --- | --- |
| `www.exemplo.com` | CNAME | `exemplo.com` | |
| `www.exemplo.com` | A | `203.0.113.20` | Conflito, não permitido |

Se `www` é um apelido, ele não pode ter registros próprios. O DNS não teria como decidir qual resposta vale.

### NS

O NS não aponta para onde está a aplicação. Ele indica **quem responde pelo domínio**. O Route 53 cria esse registro automaticamente na hosted zone com os 4 name servers da AWS, e o TLD guarda o mesmo registro para fazer a delegação.

## Hosted zones

A **hosted zone** reúne **todos os registros DNS de um domínio e dos seus subdomínios** dentro do Route 53. É nela que o Route 53 procura a resposta quando chega uma consulta sobre esse domínio.

Uma analogia: o domínio é o endereço de um prédio, e a hosted zone é o painel da portaria, que lista cada nome e para onde ele leva.

### Exemplo

Hosted zone `exemplo.com`:

| Nome | Tipo | Valor | Quem criou |
| --- | --- | --- | --- |
| `exemplo.com` | NS | `ns-123.awsdns-45.com` (+3) | Route 53, automático |
| `exemplo.com` | SOA | `ns-123.awsdns-45.com ...` | Route 53, automático |
| `exemplo.com` | A | `203.0.113.10` | Você |
| `www.exemplo.com` | CNAME | `exemplo.com` | Você |
| `api.exemplo.com` | A | `203.0.113.20` | Você |

Quando alguém consulta `api.exemplo.com`, o Route 53 procura na hosted zone `exemplo.com` e responde `203.0.113.20`.

Os registros automáticos:

- **NS:** os 4 name servers da AWS que respondem por essa zona. Você copia esses 4 nomes no registrador para fazer a delegação.
- **SOA:** metadados da zona, como o servidor principal e os tempos de cache. Na prática você raramente mexe nele.

### Pública e privada

**Hosted zone pública:** responde para qualquer um na internet.

- Exemplo: a zona `exemplo.com` com `www.exemplo.com → 203.0.113.10`.
- Qualquer navegador no mundo resolve `www.exemplo.com`.
- Para funcionar, os NS da zona precisam estar configurados no registrador do domínio.

**Hosted zone privada:** responde **só para recursos dentro das VPCs associadas** a ela.

- Exemplo: a zona `interno.local`, associada à VPC de produção:

  | Nome | Tipo | Valor |
  | --- | --- | --- |
  | `db.interno.local` | CNAME | endpoint do RDS |
  | `cache.interno.local` | CNAME | endpoint do ElastiCache |

- Uma EC2 dentro dessa VPC resolve `db.interno.local` normalmente.
- O seu notebook, fora da VPC, não consegue resolver esse nome.
- Ela não precisa de registrador nem de delegação, porque o nome nunca sai da VPC.
- Na VPC, as opções `enableDnsSupport` e `enableDnsHostnames` precisam estar ligadas.

| | Pública | Privada |
| --- | --- | --- |
| Quem resolve | Qualquer um na internet | Só recursos nas VPCs associadas |
| Delegação no registrador | Sim | Não |
| Uso típico | Site, API pública | Banco, cache, serviços internos |

### NS e SOA na zona privada

A zona privada também recebe os registros **NS e SOA** automaticamente. Mas o NS **existe sem ser usado para delegação**: ninguém na internet consulta esses servidores, e você não os informa a nenhum registrador.

| Nome | Tipo | Valor |
| --- | --- | --- |
| `interno.local` | NS | `ns-0.awsdns-00.com.`, `ns-512.awsdns-00.net.`, `ns-1024.awsdns-00.org.`, `ns-1536.awsdns-00.co.uk.` |
| `interno.local` | SOA | `ns-1536.awsdns-00.co.uk. awsdns-hostmaster.amazon.com. ...` |
| `db.interno.local` | CNAME | endpoint do RDS |

Esses name servers são **genéricos**, os mesmos para qualquer zona privada. Na zona pública, eles são exclusivos da zona.

Na zona privada não existe a cadeia root → TLD → NS. Quando uma EC2 dentro da VPC consulta `db.interno.local`:

1. A pergunta vai para o resolver da própria VPC (o Route 53 Resolver).
2. O resolver vê que a VPC está associada à zona privada `interno.local`.
3. Ele responde direto com o registro da zona.

Quem leva a consulta até a zona privada é a **associação com a VPC**, não o registro NS.

| | Zona pública | Zona privada |
| --- | --- | --- |
| Tem NS e SOA | Sim | Sim |
| Name servers | Exclusivos da zona | Genéricos |
| NS usado para delegação | Sim, informado no registrador | Não |
| Como a consulta chega na zona | Root → TLD → NS | Resolver da VPC associada |

### Mesmo nome, público e privado (split-view)

É possível ter uma zona pública e uma privada com o **mesmo nome**:

| Zona | Registro | Valor |
| --- | --- | --- |
| Pública `exemplo.com` | `api.exemplo.com` | `203.0.113.20` (IP público) |
| Privada `exemplo.com` (VPC de produção) | `api.exemplo.com` | `10.0.1.15` (IP privado) |

- Um cliente na internet resolve `api.exemplo.com` → `203.0.113.20`.
- Uma EC2 dentro da VPC resolve o mesmo nome → `10.0.1.15`, e o tráfego fica dentro da rede da AWS.

### Custo

Cada hosted zone tem uma cobrança mensal fixa (cerca de US$ 0,50), mesmo sem tráfego, além do valor por consulta.

## Registrador vs. serviço de DNS

São **duas funções diferentes**, que o Route 53 oferece separadamente:

| Função | O que é | Exemplo |
| --- | --- | --- |
| **Registrador** | Onde você **compra o domínio** e paga a renovação anual | Route 53, GoDaddy, Registro.br |
| **Serviço de DNS** | Onde ficam os **registros** (a hosted zone) que respondem as consultas | Route 53, Cloudflare, o DNS do próprio registrador |

O elo entre os dois são os **registros NS**: no registrador, você informa quais name servers respondem pelo domínio.

### Cenário 1: domínio comprado no Route 53

1. Você registra `exemplo.com` no Route 53.
2. O Route 53 **cria automaticamente** a hosted zone pública `exemplo.com` e já configura os NS dela no registro do domínio.
3. Basta criar os registros (A, CNAME, Alias…).

### Cenário 2: domínio comprado em outro registrador (o mais cobrado na prova)

O domínio `exemplo.com` foi comprado no GoDaddy, e você quer usar o Route 53 como DNS.

1. No Route 53, crie a **hosted zone pública** `exemplo.com`.
2. Copie os **4 name servers** do registro NS da zona (por exemplo, `ns-123.awsdns-45.com`).
3. No **painel do GoDaddy**, troque os name servers do domínio por esses 4.
4. A partir daí, o TLD `.com` passa a delegar `exemplo.com` para o Route 53.

O domínio **continua registrado no GoDaddy**, e a renovação continua sendo paga lá. Só o DNS passou para a AWS. Transferir o registro do domínio para o Route 53 é um processo separado e opcional.

### Cenário 3: o inverso

Também é possível ter o domínio registrado no Route 53 e o DNS em outro provedor. Nesse caso, você troca os NS do domínio no Route 53 pelos do outro provedor.

**Na prova:** "domínio registrado em outro provedor" + "usar o Route 53" → criar uma hosted zone pública e atualizar os NS no registrador de terceiros.

## TTL (Time To Live)

O **TTL** é o tempo, **em segundos**, que um resolver pode **guardar em cache** a resposta de um registro antes de perguntar de novo ao servidor autoritativo. Cada registro da hosted zone tem o seu próprio TTL.

### Exemplo

| Nome | Tipo | Valor | TTL |
| --- | --- | --- | --- |
| `api.exemplo.com` | A | `203.0.113.20` | 300 |

1. **10:00:00**: um cliente consulta `api.exemplo.com`. O resolver não tem nada em cache, então pergunta ao Route 53 e recebe `203.0.113.20`, com TTL de 300 s (5 minutos).
2. **10:02:00**: outro cliente consulta o mesmo nome. O resolver responde do cache, sem perguntar ao Route 53.
3. **10:05:00**: o TTL expira e o resolver descarta a resposta.
4. **10:06:00**: na próxima consulta, o resolver volta a perguntar ao Route 53.

### O problema: mudança de IP

Você troca o IP de `api.exemplo.com` de `203.0.113.20` para `203.0.113.99` às 10:01.

- O resolver guardou o IP antigo às 10:00, com TTL de 300 s.
- **Até as 10:05**, os clientes desse resolver continuam recebendo `203.0.113.20`, o IP antigo.
- Só depois que o cache expira eles passam a receber o IP novo.

Ou seja, **uma alteração no Route 53 não chega a todos na hora**. Ela leva até um TTL para se espalhar.

### TTL alto vs. TTL baixo

| | TTL alto (ex.: 86400 s = 24 h) | TTL baixo (ex.: 60 s) |
| --- | --- | --- |
| Consultas ao Route 53 | Poucas | Muitas |
| Custo (cobrado por consulta) | Menor | Maior |
| Tempo até uma mudança valer para todos | Até 24 h | Até 1 min |
| Bom para | Registros que quase nunca mudam (MX, NS) | Registros que podem mudar (IPs de servidores, migrações) |

### Exemplo prático: migração de servidor

O registro `api.exemplo.com` tem TTL de 86400 s (24 h) e vai migrar para um servidor novo:

1. **Um dia antes:** baixe o TTL para 60 s. Espere as 24 h do TTL antigo passarem, para que todos os caches já tenham o valor novo de TTL.
2. **No dia da migração:** troque o IP. Em até 1 minuto, todos os clientes recebem o IP novo.
3. **Depois de validar:** suba o TTL de novo, para reduzir consultas e custo.

## Alias vs. CNAME

As duas opções servem para **apontar um nome para outro nome**. A diferença está em **como a resposta chega ao cliente** e **para onde cada uma pode apontar**.

- **CNAME** é um registro padrão do DNS e funciona em qualquer provedor.
- **Alias** é uma **extensão do Route 53**, que só existe nele. É criado como um registro do tipo **A ou AAAA** com a opção "Alias" ligada, apontando para um recurso da AWS.

### Como cada um responde

Objetivo: `app.exemplo.com` deve apontar para o ALB `meu-alb-123456.us-east-1.elb.amazonaws.com`.

**Com CNAME:**

| Nome | Tipo | Valor |
| --- | --- | --- |
| `app.exemplo.com` | CNAME | `meu-alb-123456.us-east-1.elb.amazonaws.com` |

1. O cliente pergunta por `app.exemplo.com`.
2. O Route 53 responde com o **nome** do ALB.
3. O resolver faz **uma segunda consulta**, agora pelo nome do ALB.
4. Recebe o IP do ALB.

**Com Alias:**

| Nome | Tipo | Valor |
| --- | --- | --- |
| `app.exemplo.com` | A (Alias) | ALB `meu-alb-123456...` |

1. O cliente pergunta por `app.exemplo.com`.
2. O Route 53 resolve o ALB **internamente** e responde **direto com o IP**.

Para o cliente, um Alias parece um registro A comum. Ele nem sabe que existe um ALB por trás.

### O caso que só o Alias resolve: o domínio raiz

Objetivo: `exemplo.com`, sem `www`, deve apontar para o ALB.

| Nome | Tipo | Valor | |
| --- | --- | --- | --- |
| `exemplo.com` | CNAME | `meu-alb-123456...` | Não permitido no zone apex |
| `exemplo.com` | A (Alias) | ALB `meu-alb-123456...` | Permitido |

Como o Alias é um registro A, ele pode conviver com o NS e o SOA no domínio raiz.

### Para onde cada um pode apontar

**CNAME:** para **qualquer nome DNS**, da AWS ou não. Exemplos: `meublog.plataforma.com`, `meu-alb-123456.us-east-1.elb.amazonaws.com`.

**Alias:** **só para recursos da AWS** suportados:

- Elastic Load Balancer (ALB, NLB, CLB)
- CloudFront
- API Gateway
- Elastic Beanstalk
- S3 com website estático
- VPC interface endpoint
- Global Accelerator
- Outro registro da **mesma hosted zone**

O Alias **não aponta para o nome DNS de uma EC2** (`ec2-203-0-113-10.compute-1.amazonaws.com`). Para uma EC2, use um registro A com o IP dela.

### Comparação

| | CNAME | Alias |
| --- | --- | --- |
| Padrão do DNS | Sim | Não, exclusivo do Route 53 |
| Destino | Qualquer nome DNS | Só recursos AWS suportados |
| Funciona no domínio raiz | Não | Sim |
| O que o cliente recebe | Outro nome (2ª consulta) | O IP direto |
| Custo das consultas | Cobrado | **Grátis** para recursos AWS |
| TTL | Você define | **Não é configurável** (o Route 53 usa o do recurso) |
| Health check do destino | Não nativo | Opção **Evaluate Target Health** |

### Como escolher

- O destino é um recurso AWS suportado → **Alias** (funciona no raiz, é grátis e acompanha os IPs do recurso).
- O destino é externo à AWS (um SaaS, outro provedor) → **CNAME**, em um subdomínio.
- O destino é um IP fixo → **A** ou **AAAA**, sem Alias.

## Routing policies

A **routing policy** define **como o Route 53 escolhe a resposta** de uma consulta quando um nome tem mais de um destino possível.

Um ponto importante para a prova: o Route 53 **não roteia o tráfego**. Ele só **escolhe qual IP ou nome entregar** na resposta DNS. Depois disso, o cliente conecta direto no destino, e o tráfego não passa pelo Route 53.

### As políticas

| Política | Como escolhe a resposta | Exemplo de uso |
| --- | --- | --- |
| **Simple** | Um registro só. Se tiver vários IPs, devolve todos, e o cliente escolhe um aleatoriamente | `api.exemplo.com → 203.0.113.10`, um servidor único |
| **Weighted** | Por **peso**: cada registro recebe uma proporção do tráfego | 90% para a versão atual e 10% para a nova (canary) |
| **Latency** | Pela região AWS com **menor latência** para o cliente | Usuário no Brasil vai para `sa-east-1`, na Europa para `eu-west-1` |
| **Failover** | **Ativo/passivo**: responde com o primário enquanto ele estiver saudável e, se cair, com o secundário | Site principal em `us-east-1`, página de contingência num S3 |
| **Geolocation** | Pela **localização do usuário** (continente, país ou estado dos EUA) | Usuário da Alemanha vê o site em alemão, por exigência legal ou de idioma |
| **Geoproximity** | Pela **distância** entre o usuário e o recurso, com um **bias** que aumenta ou reduz a área atendida por cada um | Levar mais tráfego para uma região com mais capacidade |
| **IP-based** | Pela **faixa de IP (CIDR)** de quem consulta | Clientes de um provedor específico vão para um endpoint específico |
| **Multivalue answer** | Devolve até **8 registros saudáveis**, escolhidos aleatoriamente | Distribuir clientes entre vários servidores, tirando da resposta os que caírem |

O que muda entre elas:

- **Simple** é a única **sem health check**. Todas as outras podem usar health checks para tirar da resposta os destinos fora do ar.
- **Latency** e **Geolocation** parecem iguais, mas não são. Latency escolhe pelo que é **mais rápido**, e Geolocation escolhe por **onde o usuário está**, mesmo que outra região seja mais rápida.
- **Failover** é a única que trabalha com o par fixo **primário e secundário**.

### Onde a policy é definida: no registro

A routing policy é definida **no registro**, não na hosted zone. A hosted zone é só o lugar que guarda os registros. Cada registro escolhe a própria política.

Hosted zone `exemplo.com`:

| Nome | Tipo | Valor | Routing policy | Record ID | Configuração |
| --- | --- | --- | --- | --- | --- |
| `exemplo.com` | A | `203.0.113.10` | Simple | — | — |
| `api.exemplo.com` | A | ALB v1 | Weighted | `api-v1` | Peso 90 |
| `api.exemplo.com` | A | ALB v2 | Weighted | `api-v2` | Peso 10 |
| `app.exemplo.com` | A | ALB `sa-east-1` | Latency | `app-sp` | Região `sa-east-1` |
| `app.exemplo.com` | A | ALB `eu-west-1` | Latency | `app-ie` | Região `eu-west-1` |

- `exemplo.com` usa Simple, `api` usa Weighted e `app` usa Latency, todos na **mesma hosted zone**.
- Quando um nome tem vários registros (como `api`), cada um recebe um **Record ID** (o "Set identifier") para diferenciá-los.

Registros com **o mesmo nome e o mesmo tipo** precisam usar **a mesma routing policy**:

| Nome | Tipo | Routing policy | |
| --- | --- | --- | --- |
| `api.exemplo.com` | A | Weighted | |
| `api.exemplo.com` | A | Latency | Não permitido |

O Route 53 não teria como decidir se escolhe pelo peso ou pela latência. Por isso, todos os registros A de `api.exemplo.com` precisam ser Weighted, ou todos Latency.

### Simple

Um único registro, que pode ter **vários valores**.

| Nome | Tipo | Valor |
| --- | --- | --- |
| `api.exemplo.com` | A | `203.0.113.10`, `203.0.113.11`, `203.0.113.12` |

- Toda consulta recebe **os 3 IPs**, e o **cliente** escolhe um aleatoriamente.
- Se `203.0.113.11` cair, o Route 53 **continua entregando** esse IP, porque a Simple não tem health check.

**Na prova:** "sem health check" ou "um único recurso" → Simple.

### Weighted

Cada registro tem um **peso**. A fração de respostas que ele recebe é o seu peso dividido pela soma dos pesos.

| Nome | Valor | Peso | Fração das respostas |
| --- | --- | --- | --- |
| `api.exemplo.com` | ALB da versão 1 | 90 | 90 / 100 = 90% |
| `api.exemplo.com` | ALB da versão 2 | 10 | 10 / 100 = 10% |

Cenário de **canary deploy**:

1. Você lança a v2 com peso 10, e cerca de 10% das respostas apontam para ela.
2. Não aparecem erros, então você muda para 50 / 50.
3. Depois, para 0 / 100. Com **peso 0**, a v1 deixa de receber tráfego.

Os pesos não precisam somar 100. Com pesos 1 e 3, a divisão é 25% / 75%. Se **todos** os pesos forem 0, o tráfego é dividido igualmente.

**Na prova:** "porcentagem do tráfego", "testar nova versão", "blue/green" → Weighted.

### Latency

O Route 53 responde com o registro da **região AWS de menor latência** para o usuário.

| Nome | Valor | Região |
| --- | --- | --- |
| `api.exemplo.com` | ALB São Paulo | `sa-east-1` |
| `api.exemplo.com` | ALB Irlanda | `eu-west-1` |
| `api.exemplo.com` | ALB Virgínia | `us-east-1` |

| Usuário em | Recebe |
| --- | --- |
| Recife | ALB São Paulo |
| Lisboa | ALB Irlanda |
| México | ALB Virgínia |

A escolha é por **latência medida**, não por distância no mapa. Se a rede de um usuário do Chile tiver menos latência até `us-east-1` do que até `sa-east-1`, ele recebe o ALB da Virgínia.

**Na prova:** "menor latência", "melhor performance para usuários globais" → Latency.

### Failover

Funciona com um par **ativo/passivo**: um registro **primário** e um **secundário**.

| Nome | Valor | Papel | Health check |
| --- | --- | --- | --- |
| `api.exemplo.com` | ALB `us-east-1` | Primário | **Obrigatório** |
| `api.exemplo.com` | ALB `us-west-2` | Secundário | Opcional |

1. **Normal:** o health check do primário passa, e todos recebem o ALB de `us-east-1`.
2. **10:00:** `us-east-1` cai, e o health check falha.
3. **A partir daí:** o Route 53 passa a responder com o ALB de `us-west-2`.
4. Quando o primário volta, ele assume de novo.

O secundário também pode ser um **site estático no S3** com uma página de contingência ("estamos em manutenção").

**Na prova:** "disaster recovery", "ativo/passivo", "redirecionar se o principal cair" → Failover.

### Geolocation

O Route 53 responde pela **localização do usuário**: continente, país ou estado dos EUA.

| Nome | Valor | Localização |
| --- | --- | --- |
| `api.exemplo.com` | ALB do Brasil | Brasil |
| `api.exemplo.com` | ALB da Europa | Europa (continente) |
| `api.exemplo.com` | ALB da Alemanha | Alemanha |
| `api.exemplo.com` | ALB global | **Default** |

| Usuário em | Recebe | Por quê |
| --- | --- | --- |
| Brasil | ALB do Brasil | Correspondência com o país |
| Alemanha | ALB da Alemanha | O país é **mais específico** que o continente |
| França | ALB da Europa | Não há registro para a França, então vale o continente |
| Japão | ALB global | Nenhuma correspondência, então vale o **Default** |

Sem o registro **Default**, o usuário do Japão **não recebe resposta**.

**Na prova:** "conteúdo por país", "restringir distribuição por região", "requisito legal ou de idioma" → Geolocation.

### Multivalue answer

O Route 53 devolve **até 8 registros saudáveis** por consulta, cada um com o seu health check.

| Nome | Valor | Health check |
| --- | --- | --- |
| `api.exemplo.com` | `203.0.113.10` | Saudável |
| `api.exemplo.com` | `203.0.113.11` | **Falhando** |
| `api.exemplo.com` | `203.0.113.12` | Saudável |

- A resposta traz `203.0.113.10` e `203.0.113.12`. O IP `.11` **fica de fora** enquanto estiver falhando.
- O cliente escolhe um dos IPs recebidos.

Comparada à **Simple** com vários IPs, a diferença é o health check: a Multivalue **remove os destinos que caíram**. Ainda assim, ela **não substitui um ELB**, porque só distribui respostas DNS e o cliente continua conectando direto no servidor.

**Na prova:** "vários IPs" + "só os saudáveis" → Multivalue.

### Geoproximity

Escolhe pela **distância geográfica** entre o usuário e cada recurso. A diferença para a Geolocation é o **bias**, que **aumenta ou reduz a área** atendida por um recurso:

- **Bias positivo (1 a 99):** o recurso atende uma área maior e recebe mais usuários.
- **Bias negativo (-1 a -99):** o recurso atende uma área menor e recebe menos usuários.

Os recursos podem ser **regiões AWS** ou, fora da AWS, um ponto de **latitude e longitude**.

Exemplo: o app tem recursos em `us-east-1` e `us-west-2`, e `us-east-1` tem o dobro de capacidade.

| Recurso | Bias | Efeito |
| --- | --- | --- |
| `us-east-1` | 0 | Atende os usuários mais próximos dele |
| `us-west-2` | 0 | Atende os usuários mais próximos dele |
| `us-east-1` | **+50** | A fronteira se desloca para o oeste: usuários do centro dos EUA, que iam para `us-west-2`, passam a ir para `us-east-1` |

**Na prova:** "deslocar tráfego de uma região para outra", "bias" → Geoproximity.

### IP-based

Escolhe pela **faixa de IP (CIDR)** de quem faz a consulta. Você cadastra as faixas numa **CIDR collection** e associa cada faixa a um registro.

Exemplo: você sabe que os clientes de um provedor de internet usam a faixa `198.51.100.0/24`, e quer mandá-los para um endpoint otimizado para essa rede.

| Faixa (CIDR) | Recebe |
| --- | --- |
| `198.51.100.0/24` (provedor X) | ALB `sa-east-1` |
| Qualquer outra | ALB `us-east-1` (default) |

**Na prova:** "rotear por faixa de IP do cliente", "provedor de internet conhecido" → IP-based.

### Traffic Flow

O **Traffic Flow** é um **editor visual** para montar regras de roteamento complexas, combinando várias políticas numa árvore. Por exemplo: primeiro geolocation, e dentro de cada país um weighted entre duas versões.

- A configuração vira uma **traffic policy**, que tem **versões**.
- A mesma traffic policy pode ser aplicada a **vários domínios ou hosted zones** (como policy records).

**Na prova:** "editor visual", "combinar várias routing policies", "versionar regras de roteamento" → Traffic Flow.

### Pistas rápidas para a prova

| O enunciado fala em… | Política |
| --- | --- |
| Um recurso, sem health check | Simple |
| Porcentagem, canary, nova versão | Weighted |
| Menor latência, performance global | Latency |
| Ativo/passivo, DR, se o principal cair | Failover |
| País, idioma, restrição legal | Geolocation |
| Vários IPs, só os saudáveis | Multivalue |
| Deslocar tráfego entre regiões com bias | Geoproximity |
| Faixa de IP do cliente | IP-based |
| Editor visual, combinar políticas | Traffic Flow |

## Health checks

Um **health check** é uma verificação periódica que o Route 53 faz para saber se um recurso está **saudável**. Ligado a um registro, ele permite que o Route 53 **pare de entregar na resposta DNS** um destino que caiu. É isso que faz funcionar o Failover, o Multivalue e as outras políticas com health check.

### Os 3 tipos

| Tipo | O que verifica | Exemplo |
| --- | --- | --- |
| **Endpoint** | Um endpoint (IP ou nome) via HTTP, HTTPS ou TCP | `https://api.exemplo.com/health` responde 200? |
| **Calculated** | O resultado de **outros health checks**, combinados | A API está saudável se pelo menos 2 dos 3 servidores estiverem saudáveis |
| **CloudWatch alarm** | O estado de um **alarme do CloudWatch** | O alarme "erros no RDS privado" está em OK? |

### 1. Endpoint

O Route 53 tem **cerca de 15 health checkers** espalhados pelo mundo, que fazem requisições ao seu endpoint.

Exemplo: health check em `https://api.exemplo.com/health`

| Configuração | Valor | O que significa |
| --- | --- | --- |
| Protocolo | HTTPS | Também pode ser HTTP ou TCP |
| Intervalo | 30 s | Padrão. Pode ser **10 s** ("fast"), com custo maior |
| Failure threshold | 3 | Precisa de 3 falhas seguidas para marcar como não saudável |
| String matching | `"status":"ok"` | Opcional: procura esse texto nos **primeiros 5.120 bytes** da resposta |

Como o resultado é decidido:

- Uma checagem passa quando o endpoint responde com status **2xx ou 3xx** (e com o texto esperado, se houver string matching).
- O endpoint é considerado **saudável** quando **mais de 18%** dos health checkers o veem como saudável.

Cenário:

1. **10:00:00**: o servidor trava e `/health` passa a dar timeout.
2. **10:00:30, 10:01:00, 10:01:30**: três checagens falham seguidas.
3. **10:01:30**: o health check fica **não saudável**, e o Route 53 deixa de entregar esse destino.

**Pegadinha:** os health checkers vêm da **internet pública**. O security group ou firewall do recurso precisa **liberar as faixas de IP dos health checkers** do Route 53. Sem isso, o health check falha mesmo com o servidor no ar.

### 2. Calculated

Combina vários health checks num só, com uma regra **AND**, **OR** ou **pelo menos N**.

Exemplo: a API roda em 3 servidores, cada um com o seu health check.

| Health check | Estado |
| --- | --- |
| `hc-servidor-1` | Saudável |
| `hc-servidor-2` | **Não saudável** |
| `hc-servidor-3` | Saudável |

| Regra do calculated | Resultado | Por quê |
| --- | --- | --- |
| Pelo menos 2 de 3 | **Saudável** | 2 estão saudáveis |
| AND (todos) | **Não saudável** | O servidor 2 falhou |
| OR (qualquer um) | **Saudável** | Pelo menos 1 está saudável |

Uso típico: fazer manutenção num servidor sem que o health check da aplicação inteira falhe.

A calculated **não faz nenhuma checagem própria**: ela só lê o status dos health checks filhos e aplica a regra. Os filhos podem ser do tipo **endpoint** ou **CloudWatch alarm**, misturados.

#### Caso de uso: saúde da aplicação inteira para um failover entre regiões

Um e-commerce roda o checkout em `us-east-1` (primário) e tem uma cópia em `us-west-2` (secundário). O checkout depende de três partes:

- a **API**, pública, atrás de um ALB;
- o **banco RDS**, privado, dentro da VPC;
- a **fila SQS de pedidos**, que um worker consome.

Se qualquer uma dessas partes falhar, o checkout não funciona. Um health check só na API não basta: ela pode responder 200 com o banco fora do ar.

Os health checks filhos em `us-east-1`:

| Health check | Tipo | O que verifica |
| --- | --- | --- |
| `hc-api` | Endpoint | `https://api.exemplo.com/health` responde 2xx |
| `hc-banco` | CloudWatch alarm | Alarme sobre a métrica de conexões/erros do RDS privado |
| `hc-fila` | CloudWatch alarm | Alarme sobre `ApproximateAgeOfOldestMessage` da fila (pedidos parados há mais de 5 minutos) |

O health check calculado e o registro que o usa:

| Health check | Regra | Filhos |
| --- | --- | --- |
| `hc-checkout-us-east-1` | AND (todos) | `hc-api`, `hc-banco`, `hc-fila` |

| Nome | Valor | Routing policy | Papel | Health check |
| --- | --- | --- | --- | --- |
| `checkout.exemplo.com` | ALB `us-east-1` | Failover | Primário | `hc-checkout-us-east-1` |
| `checkout.exemplo.com` | ALB `us-west-2` | Failover | Secundário | — |

O que acontece:

1. **Normal:** os três filhos estão saudáveis, o calculado está saudável, e os clientes recebem o ALB de `us-east-1`.
2. **14:00:** o worker trava, e os pedidos começam a acumular na fila. A API continua respondendo 200.
3. **14:05:** a mensagem mais antiga passa de 5 minutos, o alarme da fila vai para ALARM e `hc-fila` fica não saudável.
4. Com a regra AND, `hc-checkout-us-east-1` fica **não saudável**.
5. O Route 53 passa a responder `checkout.exemplo.com` com o ALB de `us-west-2`.

Repare que a fila e o banco são monitorados pelo **CloudWatch**, não pelos health checkers do Route 53. A calculated só junta os três resultados numa resposta única: "o checkout desta região está funcionando?".

### 3. CloudWatch alarm

Resolve o caso dos **recursos privados**. Os health checkers estão na internet pública e **não alcançam** recursos dentro de uma VPC privada.

Exemplo: um serviço interno em `10.0.1.15`, sem acesso pela internet.

1. Você cria uma métrica no CloudWatch, como a quantidade de erros ou a resposta de um teste interno.
2. Cria um **alarme** em cima dessa métrica.
3. Cria um health check do tipo **CloudWatch alarm** apontando para esse alarme.
4. Alarme em **OK** → saudável. Alarme em **ALARM** → não saudável.

Quando o alarme tem dados insuficientes (**INSUFFICIENT_DATA**), você escolhe como o health check se comporta: saudável, não saudável ou manter o último estado. Vale configurar isso de propósito, para um alarme sem dados não disparar um failover sem necessidade.

#### O registro aponta para uma coisa, o health check pode olhar outra

Vale separar duas coisas:

- **O registro DNS sempre aponta para algo em que o cliente se conecta**: um IP ou um nome. Esse algo não precisa ser web. Pode ser um banco, um servidor de e-mail ou um broker de mensagens.
- **O health check pode monitorar outra coisa**, como uma dependência ou uma métrica, e não necessariamente o próprio destino.

#### Caso de uso: o endpoint do banco usado pelas aplicações

Uma empresa tem vários microsserviços que se conectam a um banco Aurora PostgreSQL. Em vez de cada serviço guardar o endpoint do cluster na configuração (`meu-cluster.cluster-abc123.us-east-1.rds.amazonaws.com`), todos usam um nome interno:

```
DB_HOST=db.interno.exemplo.com
```

Esse nome fica numa **hosted zone privada** `interno.exemplo.com`, associada à VPC das aplicações. Nada disso é web: a conexão é TCP na porta 5432.

**Por que usar DNS aqui:** se o banco mudar de endpoint (uma migração, um cluster novo, uma troca de região), você altera **um registro**. Não precisa redeployar dezenas de serviços.

Os registros:

| Nome | Tipo | Valor | Routing policy | Papel | Health check |
| --- | --- | --- | --- | --- | --- |
| `db.interno.exemplo.com` | CNAME | Cluster Aurora `us-east-1` | Failover | Primário | `hc-db-us-east-1` |
| `db.interno.exemplo.com` | CNAME | Cluster Aurora `us-west-2` | Failover | Secundário | — |

O health check: o banco é privado, e os health checkers do Route 53 não o alcançam. Por isso ele é do tipo **CloudWatch alarm**:

| Health check | Tipo | Alarme |
| --- | --- | --- |
| `hc-db-us-east-1` | CloudWatch alarm | O cluster de `us-east-1` sem instância writer disponível, ou sem aceitar conexões, por 3 minutos |

O que acontece numa falha:

1. **Normal:** o alarme está em OK, e os serviços resolvem `db.interno.exemplo.com` para o cluster de `us-east-1`.
2. **03:00:** a região `us-east-1` tem um problema, e o alarme vai para ALARM.
3. O health check fica não saudável, e o Route 53 passa a responder com o cluster de `us-west-2`.
4. Quando o TTL do cache expira (por isso o TTL deve ser baixo, como 60 s), os serviços reabrem as conexões e passam a usar `us-west-2`.

Um ponto de realismo: o cluster de `us-west-2` precisa estar **pronto para receber escrita**. Em geral ele é o secundário de um Aurora Global Database, que precisa ser **promovido** antes. O DNS só redireciona os clientes. Quem torna o banco secundário gravável é o processo de failover do próprio banco.

#### Outros exemplos de registros que não são web

| Nome | Aponta para | Protocolo |
| --- | --- | --- |
| `cache.interno.exemplo.com` | Endpoint do ElastiCache (Redis/Valkey) | TCP 6379 |
| `mqtt.exemplo.com` | NLB na frente de um broker MQTT para dispositivos IoT | TCP 8883 |
| `sftp.exemplo.com` | Servidor SFTP de troca de arquivos com parceiros | TCP 22 |
| `exemplo.com` (MX) | Servidores de e-mail | SMTP 25 |

### Alias com Evaluate Target Health

Quando o registro é um **Alias** apontando para um recurso AWS (como um ELB), existe a opção **Evaluate Target Health**. Com ela ligada, o Route 53 usa a **saúde do próprio recurso** e não precisa de um health check criado por você.

No caso de um ELB, ele é considerado saudável quando tem **targets saudáveis**. Ou seja, o health check do target group do ALB passa a decidir a resposta DNS.

Exemplo: failover entre dois ALBs, sem nenhum health check do Route 53.

| Nome | Tipo | Valor | Routing policy | Papel | Evaluate Target Health |
| --- | --- | --- | --- | --- | --- |
| `app.exemplo.com` | A (Alias) | ALB `us-east-1` | Failover | Primário | **Sim** |
| `app.exemplo.com` | A (Alias) | ALB `us-west-2` | Failover | Secundário | Sim |

1. **Normal:** o ALB de `us-east-1` tem targets saudáveis, e os clientes recebem esse ALB.
2. **Falha:** todas as EC2 do target group de `us-east-1` ficam não saudáveis.
3. O Route 53 considera o Alias primário não saudável e passa a responder com o ALB de `us-west-2`.

| | Health check do Route 53 | Evaluate Target Health |
| --- | --- | --- |
| Funciona com | Qualquer registro | Só registros **Alias** |
| Quem verifica | Os health checkers do Route 53 | O próprio recurso AWS (ex.: health check do target group) |
| Custo | Cobrado por health check | Sem custo adicional |

**Na prova:** "failover entre ELBs sem criar health checks" → Alias com Evaluate Target Health.

### Integração com o CloudWatch

Todo health check gera uma métrica no CloudWatch (`HealthCheckStatus`). Com ela, você cria alarmes e recebe notificações via SNS quando um endpoint cai.

### Resumo para a prova

| O enunciado fala em… | Resposta |
| --- | --- |
| Health check falhando com o servidor no ar | Liberar os IPs dos health checkers no security group |
| Verificar o conteúdo da resposta | String matching (primeiros 5.120 bytes) |
| Combinar vários health checks | Calculated |
| Recurso privado, sem acesso pela internet | CloudWatch alarm |
| Health check para um serviço AWS (SQS, DynamoDB…) | **Não existe.** Os únicos tipos são endpoint, calculated e CloudWatch alarm. Para monitorar o serviço, crie um alarme no CloudWatch sobre uma métrica dele e use um health check do tipo CloudWatch alarm |
| Detectar falha mais rápido | Intervalo de 10 s ou failure threshold menor |
| Failover entre ELBs sem criar health checks | Alias com Evaluate Target Health |
