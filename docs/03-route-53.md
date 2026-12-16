# Route 53

## Route 53 — Overview

O Route 53 é o serviço de **DNS gerenciado** da AWS. Ele atua como DNS autoritativo (a fonte oficial das respostas sobre os seus domínios) e também faz **registro de domínios**. É um serviço **global**, não regional, e o único da AWS com **SLA de 100% de disponibilidade**. O nome vem da porta 53, a porta padrão do DNS.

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
