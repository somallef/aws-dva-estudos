# Elastic Load Balancing — Resumo de Estudos (AWS DVA)

Nov 6, 2026 · @Allef

## Tipos de Elastic Load Balancer

A AWS tem quatro tipos de load balancer, e a escolha depende da camada em que o tráfego precisa ser tratado.

| Tipo | Camada OSI | Quando usar |
| --- | --- | --- |
| **Application Load Balancer (ALB)** | 7 (HTTP/HTTPS) | Aplicações web. Roteia por caminho (`/api`, `/imagens`), host, headers etc. |
| **Network Load Balancer (NLB)** | 4 (TCP/UDP) | Altíssima performance, baixa latência, milhões de requisições por segundo, IP estático |
| **Gateway Load Balancer (GWLB)** | 3 (IP) | Distribuir tráfego para appliances de terceiros (firewalls, inspeção de pacotes) |
| **Classic Load Balancer (CLB)** | 4 e 7 | Legado, não recomendado para projetos novos |

Associações rápidas: roteamento por URL ou caminho → **ALB**; performance extrema, TCP ou IP fixo → **NLB**; firewall de terceiros → **GWLB**.

## Roteamento e recursos gerais

O load balancer escolhe o alvo por um algoritmo e oferece recursos que valem para quase todos os tipos.

**Algoritmos de roteamento**

- **Round Robin:** distribui as requisições em sequência entre os alvos. É o padrão do ALB.
- **Least Outstanding Requests:** envia para o alvo com menos requisições pendentes (opção no ALB).
- **Flow Hash:** usado pelo NLB. Uma mesma conexão TCP/UDP sempre vai para o mesmo alvo.

**Recursos**

- **Health checks:** o load balancer verifica periodicamente os alvos e só manda tráfego para os saudáveis.
- **SSL/TLS termination:** o load balancer cuida do HTTPS e alivia as instâncias. Integra com o **AWS Certificate Manager (ACM)**.
- **Integração com Auto Scaling:** instâncias novas são registradas automaticamente no target group.
- **Alta disponibilidade:** o load balancer tem um nó em cada AZ e distribui o tráfego entre múltiplas AZs.

## ALB: headers X-Forwarded

O ALB é um proxy de camada 7: termina a conexão do cliente e abre outra até a instância. Por isso a aplicação vê a requisição vindo do **IP privado do ALB**, e o ALB adiciona três headers para preservar os dados do cliente.

| Header | O que carrega | Exemplo | Para que serve |
| --- | --- | --- | --- |
| `X-Forwarded-For` | IP do cliente original | `203.0.113.7` | Logs, auditoria, rate limiting, antifraude, geolocalização |
| `X-Forwarded-Proto` | Protocolo do cliente até o ALB | `https` | Saber que a requisição veio em HTTPS quando o SSL termina no ALB; evita loop de redirect e links com `http://` |
| `X-Forwarded-Port` | Porta do cliente até o ALB | `443` | Montar URLs corretas e saber se o cliente usou 80 ou 443 |

Se a requisição passou por outros proxies, o `X-Forwarded-For` vira uma lista (`cliente, proxy1, proxy2`). O ALB acrescenta no fim o IP de quem conectou nele; o começo da lista pode ser forjado pelo cliente.

O **NLB não adiciona esses headers**, porque é camada 4. Nele, o IP do cliente chega por **client IP preservation** ou **Proxy Protocol v2**.

## NLB: IP estático e Elastic IPs

O NLB tem **um IP estático por AZ**. Mais precisamente, é um IP por subnet habilitada, e só dá para habilitar uma subnet por AZ. Os IPs não mudam durante a vida do NLB, ao contrário do ALB.

- **Internet-facing:** um IP público por AZ (mais um IP privado na subnet).
- **Internal:** um IP privado por AZ, que você pode escolher.
- **Dualstack:** também um IPv6 por AZ.

O DNS do NLB devolve os IPs de todas as AZs.

### O que é um Elastic IP

Um IP público comum é emprestado do estoque da AWS: se a instância for parada ou recriada, ela volta com outro IP. O **Elastic IP (EIP)** é um IPv4 público **reservado na sua conta**. Ele é seu até você liberar, e pode ser movido de um recurso para outro.

Analogia: o IP comum é o número de um chip pré-pago descartável; o EIP é a portabilidade do seu número.

### EIPs no NLB

1. Aloque os EIPs na conta, um por AZ que o NLB vai usar.
2. Na criação do NLB, associe um EIP a cada subnet.
3. A escolha acontece só na criação. Para trocar, crie outro NLB.
4. Se o NLB for deletado, os EIPs continuam na conta e podem ser reaproveitados.
5. Todo IPv4 público é cobrado, inclusive EIP alocado e sem uso. O limite padrão é de 5 EIPs por região.

**Exemplo:** um banco parceiro só libera no firewall chamadas para IPs específicos (whitelist). Com ALB não dá, porque os IPs mudam. Com NLB sem EIP, os IPs mudam se o NLB for recriado. Com NLB + 3 EIPs, você passa os 3 IPs ao parceiro e eles sobrevivem a qualquer recriação.

Resumo: o NLB dá IP estático; o EIP dá IP estático que é seu e sobrevive ao recurso. Quando o outro lado aceitar, prefira DNS (Route 53) a depender de IP.

**Alternativas para IP fixo:** NLB na frente de um ALB (IP fixo + roteamento HTTP), ou **AWS Global Accelerator** (2 IPs anycast estáticos globais).

## NLB: tipos de target

O target group do NLB aceita três tipos de alvo, e cada um resolve um problema diferente.

| Tipo | O que você registra | Casos de uso | Detalhe |
| --- | --- | --- | --- |
| `instance` | ID da instância EC2 | Aplicação direto em EC2; Auto Scaling Group | IP do cliente preservado por padrão |
| `ip` | IPs privados (não aceita público) | ECS/Fargate e EKS (modo `awsvpc`); servidores on-premises via VPN ou Direct Connect; outras VPCs (peering, Transit Gateway); vários containers em portas diferentes | Obrigatório no Fargate. Preservação do IP do cliente desligada por padrão em TCP/TLS (ative ou use Proxy Protocol v2) |
| `alb` | Um Application Load Balancer | IP fixo + roteamento HTTP (whitelist de parceiro); expor serviço via **AWS PrivateLink**, que exige NLB | Só um ALB por target group, protocolo TCP, porta igual ao listener do ALB |

Pegadinha da DVA: **Lambda pode ser alvo do ALB, mas não do NLB**.

## GWLB: Gateway Load Balancer

O GWLB distribui tráfego para **appliances de rede** (firewalls, IDS/IPS, inspeção de pacotes), geralmente de terceiros como Palo Alto, Fortinet, Check Point e Cisco. Diferente do ALB e do NLB, ele não é o destino do tráfego: fica **no meio do caminho**, de forma transparente (*bump-in-the-wire*).

Analogia: ALB e NLB são a recepção de um prédio; o GWLB é a barreira da polícia rodoviária no meio da estrada, com várias cabines.

**O tráfego é desviado para inspeção e segue para a aplicação**

```mermaid
flowchart LR
    INT[Internet] --> IGW[Internet Gateway]
    IGW -- route table desvia --> EP[GWLB Endpoint]
    EP -- já inspecionado --> APP[Aplicação]
    EP -- encapsula --> GWLB["Gateway Load Balancer<br/>GENEVE · porta 6081"]
    GWLB -- devolve --> EP
    subgraph FROTA["Appliances de terceiros (Auto Scaling)"]
        FW1[Firewall 1]
        FW2[Firewall 2]
        FW3[Firewall 3]
    end
    GWLB <-- "distribui por fluxo, só para os saudáveis" --> FROTA
```

*fluxo do GWLB · ida e volta pela inspeção*

A route table manda o tráfego para o endpoint; o GWLB entrega a um firewall saudável e o pacote original segue para a aplicação.

**Peças principais**

- **Camada 3 (IP):** trata pacotes IP de qualquer protocolo.
- **GENEVE (porta 6081):** o GWLB encapsula o pacote, o appliance inspeciona e devolve, e os IPs de origem e destino são preservados.
- **GWLB Endpoint:** endpoint de VPC (via PrivateLink) na VPC da aplicação. As route tables fazem o desvio.
- **Health checks e Auto Scaling** na frota de appliances.
- **Flow stickiness:** a mesma conexão sempre vai para o mesmo appliance, porque firewalls são *stateful*.

Desenho comum: uma **VPC de segurança centralizada** (às vezes em outra conta), consumida por várias VPCs de aplicação.

**Casos de uso**

1. Firewall na entrada (ingress): tráfego da internet inspecionado antes de chegar à aplicação.
2. Inspeção de saída (egress): controla para onde os servidores internos podem ir.
3. Inspeção leste-oeste: tráfego entre VPCs via Transit Gateway, contra movimentação lateral.
4. IDS/IPS: detecção e bloqueio de ataques conhecidos.
5. Compliance (PCI-DSS, normas do Banco Central): usar o mesmo firewall certificado do datacenter.
6. DLP: impedir vazamento de dados sensíveis, como cartões e CPFs.
7. Monitoramento e análise de rede, forense e auditoria.
8. Segurança como serviço: uma frota central de firewalls para todas as contas da organização.

**Alternativa gerenciada:** o **AWS Network Firewall** é nativo e usa o GWLB por baixo. O GWLB é para quando você traz um firewall de terceiros.

Na DVA o GWLB quase não cai. Basta associar: appliances de terceiros, firewall, GENEVE, camada 3 → GWLB.

## Sticky sessions

A sticky session (session affinity) faz o load balancer mandar o mesmo cliente sempre para a mesma instância. Ela resolve o caso de sessão guardada na memória da instância (ex.: `HttpSession` em Java), que se perde quando o round robin manda o usuário para outra máquina.

**Como funciona:** na primeira resposta o ALB grava um cookie que identifica a instância; nas próximas requisições ele lê o cookie e encaminha para ela. A configuração fica **no target group**.

| Tipo | Quem gera o cookie | Nome do cookie | Duração |
| --- | --- | --- | --- |
| Duration-based | O load balancer | `AWSALB` (ALB) ou `AWSELB` (CLB) | De 1 segundo a 7 dias |
| Application-based | A aplicação (cookie próprio) + o ALB | Seu cookie + `AWSALBAPP` | Controlada pela aplicação |

Os nomes `AWSALB`, `AWSALBAPP` e `AWSALBTG` são reservados. O **NLB** não usa cookie: a afinidade dele é por **IP de origem**.

**Problemas**

- Desbalanceamento: muitos usuários presos numa instância enquanto outras ficam ociosas.
- Perda de sessão se a instância cai ou é removida pelo scale-in.
- Instâncias novas demoram a receber carga.

**Solução recomendada:** aplicação **stateless**, com a sessão num armazenamento externo: **ElastiCache** (Redis/Valkey ou Memcached) ou **DynamoDB** (com TTL para expirar sessões). Em Java/Spring, isso é o Spring Session com Redis: o código continua usando `HttpSession`, mas a sessão vai para o ElastiCache.

## Cross-Zone Load Balancing

O cross-zone define se o nó do load balancer numa AZ pode mandar tráfego para instâncias de outra AZ. O DNS divide os clientes igualmente entre os nós (com 2 AZs, 50% para cada).

**Sem cross-zone, a AZ com menos instâncias fica 4x mais carregada**

```mermaid
flowchart TB
    subgraph SEM["Sem cross-zone — cada nó só envia para a própria AZ"]
        direction TB
        NA1["nó A · 50%"] --> AZA1["AZ A<br/>2 instâncias · 25% cada"]
        NB1["nó B · 50%"] --> AZB1["AZ B<br/>8 instâncias · 6,25% cada"]
    end
    subgraph COM["Com cross-zone — cada nó distribui entre as 10 instâncias"]
        direction TB
        NA2["nó A · 50%"] --> AZA2["AZ A<br/>2 instâncias · 10% cada"]
        NA2 --> AZB2["AZ B<br/>8 instâncias · 10% cada"]
        NB2["nó B · 50%"] --> AZB2
        NB2 --> AZA2
    end
```

*cross-zone · 2 AZs, 2 e 8 instâncias*

Exemplo clássico: AZ A com 2 instâncias e AZ B com 8. Sem cross-zone, cada instância da AZ A recebe 25% e cada uma da AZ B, 6,25%. Com cross-zone, todas recebem 10%.

| Load Balancer | Padrão | Cobra transferência entre AZs? |
| --- | --- | --- |
| ALB | Habilitado (pode desabilitar no target group) | Não |
| NLB | Desabilitado | Sim, se habilitar |
| GWLB | Desabilitado | Sim, se habilitar |
| CLB | Desabilitado via API/CLI, habilitado via console | Não |

**Por que desabilitar:** custo de tráfego entre AZs (NLB e GWLB), latência extra e isolamento de falhas por AZ. Para compensar, mantenha o mesmo número de instâncias em cada AZ; o Auto Scaling Group já tenta fazer isso.

## SSL/TLS e SNI

No ELB, quem apresenta o certificado TLS ao cliente é o load balancer. A AWS ainda chama TLS de "SSL" como sinônimo.

### SSL termination

O load balancer descriptografa o HTTPS e repassa HTTP para as instâncias dentro da VPC. As instâncias economizam CPU e o certificado fica num lugar só. A instância descobre que o cliente usou HTTPS pelo `X-Forwarded-Proto`.

Quando o compliance exige criptografia também dentro da VPC:

1. **Re-encrypt:** o ALB descriptografa, roteia e criptografa de novo até a instância (target group em HTTPS).
2. **Passthrough no NLB:** listener TCP na 443; o NLB só repassa os bytes e a instância faz o TLS. O load balancer não enxerga o conteúdo.

| Load Balancer | Listener seguro | Observação |
| --- | --- | --- |
| ALB | HTTPS | Sempre termina o TLS (pode re-encriptar) |
| NLB | TLS | Termina o TLS; para passthrough, listener TCP |
| CLB | HTTPS ou SSL | Legado |
| GWLB | Não tem | Não termina TLS, só repassa pacotes |

### Certificados e security policies

- **ACM:** opção recomendada. Certificados públicos gratuitos e renovados automaticamente; também aceita importar certificados de terceiros (renovação por sua conta).
- **IAM:** opção antiga, para regiões sem ACM; não renova sozinho.
- **Certificados do ACM são regionais:** tem que estar na mesma região do load balancer. Para CloudFront, em `us-east-1`.
- **Security policy:** definida no listener, escolhe as versões de TLS e as cifras aceitas (ex.: exigir TLS 1.2+).

### SNI (Server Name Indication)

O TLS acontece antes do HTTP, então o load balancer precisa escolher o certificado antes de ler o header `Host`. Com o SNI, o **cliente informa o hostname no início do handshake** (ClientHello), e o load balancer apresenta o certificado certo.

- **ALB e NLB suportam SNI:** vários certificados no mesmo listener, mais um **certificado padrão** para quando nada bate.
- **CLB não suporta SNI:** um certificado por CLB, então vários domínios exigem vários CLBs (ou um certificado wildcard/SAN).
- Resultado: um único ALB atende vários domínios, cada um com seu certificado, e roteia por host.

### mTLS

O ALB suporta **mutual TLS**: o cliente também apresenta um certificado. É comum em integrações B2B e sistemas financeiros.

## Connection Draining (Deregistration Delay)

O Connection Draining dá um tempo para a instância terminar as requisições em andamento antes de sair do load balancer, em scale-in, deploy ou remoção manual. Sem ele, essas requisições falham.

1. A instância entra no estado **draining**.
2. O load balancer para de mandar requisições novas para ela.
3. As requisições em andamento continuam até terminar.
4. Quando terminam, ou quando o tempo limite acaba, a instância é removida.

Analogia: a loja fecha a porta às 22h, mas deixa quem já está dentro terminar as compras.

| Load Balancer | Nome do recurso | Onde configura |
| --- | --- | --- |
| CLB | Connection Draining | No load balancer |
| ALB / NLB | Deregistration Delay | No target group |

**Valores:** padrão de **300 segundos**, faixa de **0 a 3600 segundos**; 0 desabilita.

- **Requisições curtas** (APIs rápidas): valor baixo, por exemplo 10 a 30 segundos, para não atrasar deploys e scale-in.
- **Requisições longas** (uploads, relatórios, WebSockets): valor alto, para não cortar no meio.

**Onde aparece:** scale-in do Auto Scaling, deploys rolling do Elastic Beanstalk e do CodeDeploy, e manutenção manual.

**Slow start (o contrário):** no ALB, uma instância nova recebe carga crescente por 30 a 900 segundos, para aquecer antes do pico. Deregistration delay é a saída suave; slow start, a entrada suave.

## Auto Scaling Groups

O **Auto Scaling Group (ASG)** aumenta e diminui o número de instâncias EC2 conforme a demanda e substitui instâncias com problema. O serviço é gratuito; você paga só pelos recursos criados.

**Capacidade:** mínimo ≤ desejado ≤ máximo. As políticas de scaling mudam o **desejado**; o mínimo garante disponibilidade e o máximo protege o custo.

**Launch Template:** define como criar as instâncias (AMI, tipo, security groups, IAM role, user data) e tem versionamento. A **Launch Configuration** é legada.

### Integração com o ELB

**O ASG cria e remove instâncias; o ALB as encontra pelo target group**

```mermaid
flowchart LR
    CLI[Clientes] --> ALB["ALB<br/>health check tipo ELB:<br/>unhealthy → ASG substitui"]
    CW["CloudWatch + scaling policy<br/>ajusta a capacidade desejada"] --> ASG
    ALB --> TG
    subgraph ASG["Auto Scaling Group (mín 2 · desejado 4 · máx 10)"]
        subgraph TG["Target group: registro e remoção automáticos"]
            subgraph AZA[AZ A]
                A1[EC2]
                A2[EC2]
            end
            subgraph AZB[AZ B]
                B1[EC2]
                B2[EC2]
            end
        end
    end
```

*ASG + ALB · registro, health check e scaling*

O ASG registra cada instância nova no target group e desregistra as removidas, passando pelo deregistration delay.

| Health check do ASG | O que verifica | Padrão? |
| --- | --- | --- |
| EC2 | Se a instância está rodando (status checks) | Sim |
| ELB | Se a instância passa no health check do load balancer | Não, precisa habilitar |

Com o padrão EC2, uma aplicação travada numa instância que está rodando nunca é substituída: o ELB para de mandar tráfego, mas o ASG acha que está tudo bem. Com o tipo **ELB**, o ASG termina a instância unhealthy e cria outra.

- **Health check grace period (padrão de 300 s):** tempo em que o ASG ignora os health checks de uma instância nova. Curto demais causa loop de criar e matar instâncias.
- **Multi-AZ:** o ASG distribui as instâncias igualmente entre as AZs e recria nas AZs restantes se uma cair.

### Políticas de scaling

| Política | Como funciona | Exemplo |
| --- | --- | --- |
| Target Tracking | Mantém uma métrica num valor-alvo (recomendada) | CPU média em 50% |
| Step Scaling | Ações em degraus conforme o alarme do CloudWatch | CPU > 70%: +2; > 90%: +4 |
| Simple Scaling | Um alarme, uma ação, depois cooldown (legado) | CPU > 70%: +1 |
| Scheduled | Por horário conhecido | Sexta 18h: mínimo 10 |
| Predictive | Machine learning sobre o histórico, escala antes do pico | Picos diários recorrentes |

**Métricas comuns:** CPUUtilization, **ALBRequestCountPerTarget** (requisições por instância no ALB, a que liga o scaling ao load balancer), NetworkIn/Out e métricas customizadas (ex.: mensagens SQS por instância).

### Cooldown, warmup e outros recursos

- **Cooldown (padrão de 300 s):** espera após uma ação de scaling, para não criar instâncias demais antes de as métricas refletirem as novas.
- **Instance warmup:** tempo até a instância nova contar nas métricas (target tracking e step). AMI já pronta sobe mais rápido que instalar tudo no user data.
- **Lifecycle hooks:** pausam a instância ao entrar (`Pending:Wait`) ou sair (`Terminating:Wait`) para rodar ações, como copiar logs antes de terminar.
- **Termination policy padrão:** no scale-in, remove primeiro da AZ com mais instâncias, depois a do launch template mais antigo.
- **Instance Refresh:** substitui as instâncias aos poucos para aplicar um launch template novo.

## Dicas de prova (DVA)

| Se a questão fala em... | A resposta tende a ser... |
| --- | --- |
| Roteamento por path, host ou header HTTP | ALB |
| App atrás do ALB registra o IP do load balancer em vez do IP do cliente | Ler o `X-Forwarded-For` |
| Loop de redirect HTTPS com SSL terminado no ALB | `X-Forwarded-Proto` |
| IP do cliente atrás de um NLB | Client IP preservation ou Proxy Protocol v2 (não `X-Forwarded-For`) |
| IP estático, TCP/UDP, latência ultrabaixa | NLB |
| Parceiro precisa liberar IPs no firewall | NLB com Elastic IPs |
| IP fixo + regras HTTP | NLB na frente de ALB (ou Global Accelerator) |
| Firewall de terceiros, GENEVE, camada 3 | GWLB |
| Containers no Fargate atrás do NLB | Target type `ip` |
| Lambda como alvo | ALB (o NLB não aceita) |
| Expor serviço via PrivateLink | NLB |
| Usuários deslogados aleatoriamente atrás do ALB | Sticky session (rápido) ou sessão no ElastiCache/DynamoDB (melhor) |
| Solução mais escalável para sessões | ElastiCache ou DynamoDB |
| Afinidade controlada pela aplicação | Application-based cookie |
| Instâncias de uma AZ sobrecarregadas e de outra ociosas | Cross-Zone Load Balancing (ou equilibrar instâncias por AZ) |
| Cross-zone habilitado por padrão e sem custo | ALB |
| Impacto de habilitar cross-zone no NLB | Cobrança de transferência entre AZs |
| Tirar o processamento de SSL das instâncias | SSL termination no ALB com certificado do ACM |
| Vários domínios com certificados diferentes num único load balancer | SNI (ALB ou NLB) |
| CLB com vários sites HTTPS | Vários CLBs (CLB não tem SNI) |
| Criptografia até a instância, sem o load balancer descriptografar | NLB com listener TCP (passthrough) |
| Exigir TLS 1.2+ | Security policy do listener |
| Certificado gratuito com renovação automática | ACM (público) |
| Certificado do ACM não aparece para o ALB | Certificado em outra região |
| Usuários recebem erro durante scale-in ou deploy | Habilitar ou aumentar o Connection Draining / Deregistration Delay |
| Deploys lentos esperando instâncias saírem, com requisições curtas | Diminuir o Deregistration Delay |
| Nome do Connection Draining no ALB | Deregistration Delay, no target group |
| Instâncias novas sobrecarregadas logo que entram | Slow start |
| Instância com a aplicação travada não é substituída pelo ASG | Health check do ASG do tipo ELB |
| Instâncias terminadas logo depois de criadas, em loop | Aumentar o health check grace period |
| Escalar por requisições por instância | Target tracking com ALBRequestCountPerTarget |
| Manter CPU média em X% | Target Tracking |
| Pico previsível em data e hora conhecidas | Scheduled scaling |
| Escalar antes do pico com base no histórico | Predictive scaling |
| ASG criando instâncias demais em sequência | Ajustar cooldown / warmup |
| Executar algo antes de a instância ser terminada | Lifecycle hook |
| Qual instância sai primeiro no scale-in | Da AZ com mais instâncias, depois a do launch template mais antigo |

Onde configurar: sticky session e cross-zone do ALB ficam **no target group**. Não confunda os dois: a sticky session prende o cliente a uma instância; o cross-zone define se o tráfego atravessa AZs.
