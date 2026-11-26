# Defense in Depth II: Proxy, Reverse Proxy e Segurança em Camadas

**Desafio**

Na Task anterior, construímos nosso primeiro perímetro de segurança:

**Internet → Firewall → DMZ / LAN**

O Firewall passou a controlar **quem pode se comunicar com quem**, utilizando informações de diferentes camadas da pilha.

Mas será que devemos depender somente dele?

Nesta Task, vamos evoluir nosso pequeno **Cyber Range**, adicionando duas novas barreiras:

- **Squid Proxy/Cache**, controlando a navegação dos usuários da LAN para a Internet;
- **NGINX Reverse Proxy**, protegendo e intermediando o acesso da Internet aos serviços Web da DMZ.

A arquitetura passará a implementar diferentes controles independentes — um passo importante em direção ao princípio de **Defense in Depth (DiD).**

## 1. Evolua a topologia

Parta do laboratório desenvolvido na Task anterior e adicione dois novos nós:

- `proxy` — servidor **Squid**, localizado na LAN;
- `reverse proxy` — **NGINX Reverse Proxy**, localizado na DMZ.

Atualize a **figura da topologia anterior**, acrescentando esses dois elementos.

O fluxo conceitual deverá ser:

**Saída da organização:**

`PCs → Squid → Firewall → Internet`

**Entrada para os serviços Web:**

`Internet → Firewall → NGINX → Web`

O servidor web continua na DMZ, porém **não deverá mais ser diretamente exposto à Internet.**

> Antes de implementar, atualize (se necessário) o plano de endereçamento e identifique claramente as zonas de segurança e os novos fluxos permitidos.

## 2. Squid — controlando a saída

Instale e configure o Squid no nó `proxy`.

Configure `pc1` e `pc2` para utilizar o Squid como proxy HTTP/HTTPS e valide inicialmente o acesso à Web.

O `proxy.startup` instala o Squid e o deixa ouvindo em `10.0.1.20:3128`. A ACL inicial permite somente clientes da LAN `10.0.1.0/24`, HTTP na porta 80 e túneis HTTPS (CONNECT) na porta 443. O cache em disco fica limitado a 100 MB; os acessos são registrados em `/var/log/squid/access.log`. Os scripts `pc1.startup` e `pc2.startup` definem `http_proxy` e `https_proxy` para esse endereço, mantendo destinos locais fora do proxy com `no_proxy`.

Para validar a partir de um shell de login do cliente, confira as variáveis com `env | grep -i proxy` e acesse um destino HTTP com `curl http://example.com` (ou HTTPS com `curl https://example.com`). Consulte o log com `tail -f /var/log/squid/access.log`; o resultado da requisição indica se houve `HIT` (cache) ou `MISS` (busca no destino). Configure o proxy HTTP e HTTPS do navegador/cliente para `10.0.1.20`, porta `3128`.

Explore progressivamente pelo menos:

- funcionamento do **Forward Proxy**;
- controle de acesso por cliente;
- ACLs;
- bloqueio de domínios;
- logs de acesso;
- funcionamento do **cache**.

Realize experimentos nos quais determinados destinos sejam permitidos e outros bloqueados.

Depois, acesse repetidamente algum recurso e investigue:

> Como podemos determinar se determinado conteúdo foi realmente servido pelo cache?

Utilize os logs e outras evidências fornecidas pelo Squid.

**Compare com a Task anterior**

Anteriormente bloqueamos um destino utilizando seu **endereço IP no Firewall.**

Agora tente realizar uma política baseada no **domínio** utilizando o Squid.

Compare as duas soluções.

> Por que o Squid consegue tomar decisões que seriam difíceis para um firewall trabalhando apenas em L3/L4?

## 3. NGINX — protegendo a entrada

Agora concentre-se no tráfego que percorre o caminho contrário.

Na Task anterior:

`Internet → Firewall → Web`

Agora teremos:

`Internet → Firewall → NGINX → Web`

O `reverse_proxy.startup` instala o **NGINX** no nó `reverse_proxy` (`10.0.2.20`) e o configura como reverse proxy para `web` (`10.0.2.10:80`). O firewall permite HTTP da WAN e da LAN somente para `10.0.2.20`; as regras de acesso direto ao Web foram removidas. O próprio `web.startup` restringe conexões TCP/80 à origem `10.0.2.20`. Para permitir a instalação/atualização do NGINX, o firewall libera saída da DMZ desse nó para DNS em `8.8.8.8` e HTTP/HTTPS.

O cliente externo deverá acessar o endereço do Reverse Proxy. O NGINX encaminhará as requisições permitidas para o servidor Web.

Depois de validar o funcionamento, altere as regras do Firewall:

> A Internet não deverá mais conseguir estabelecer uma conexão diretamente com `web`.

Somente `rp` deverá poder encaminhar requisições para o servidor Web.

Valide tanto o caminho permitido quanto uma tentativa de acesso direto ao servidor. O NGINX e `web` estão na mesma rede DMZ, então o tráfego entre eles é comutado diretamente e não passa pelo firewall; por isso, a restrição de origem no host `web` complementa o bloqueio de acesso direto no firewall.

Para testar, do nó `roteador_borda` acesse `http://10.0.2.20/` (deve retornar a página do Web via NGINX) e tente `http://10.0.2.10/` diretamente (deve falhar). No `reverse_proxy`, confira `/var/log/nginx/access.log`; no `web`, `iptables -L INPUT -n -v` mostra as conexões HTTP aceitas somente de `10.0.2.20`.


## 4. Explore controles no Reverse Proxy

O NGINX aplica dois controles no `reverse_proxy.startup`: rate limiting por IP do cliente, com taxa média de 5 requisições/s e burst de 10, respondendo `429` quando excedido; e limite de corpo de requisição de 1 MB, respondendo `413` quando ultrapassado.

Para validar, faça várias requisições rápidas ao reverse proxy e observe as respostas `429` e `/var/log/nginx/access.log`. Para testar o tamanho, envie um corpo com mais de 1 MB; o NGINX deve responder `413` sem encaminhar a requisição ao Web.

Agora explore o NGINX como uma nova barreira de segurança.

Escolha e implemente pelo menos dois controles. Exemplos:

- bloquear determinado caminho, como `/admin`;
- permitir `/admin` apenas para determinada rede;
- limitar métodos HTTP;
- adicionar autenticação;
- aplicar **rate limiting**;
- limitar tamanho de requisições;
- adicionar headers de segurança;
- registrar e analisar requisições suspeitas.

A escolha faz parte da atividade: sinta-se livre pra incrementar. 

Não se limite aos exemplos apresentados aqui.

## 5. Defense in Depth — ataque cada barreira mentalmente

Observe como nossa arquitetura evoluiu.

Na primeira versão, tínhamos essencialmente:

**Internet → Firewall → Web**

Agora temos:

**Internet → Firewall → Reverse Proxy → Web**

e, no sentido contrário:

**PC → Forward Proxy → Firewall → Internet**

Cada elemento possui **responsabilidades e informações diferentes para tomar decisões.**

Analise pelo menos dois cenários:

> Se uma regra do Firewall permitir acidentalmente tráfego HTTP externo, o NGINX ainda consegue proteger determinados recursos da aplicação?

> Se `web` for comprometido, quais barreiras dificultam que o atacante alcance a LAN ou outros sistemas?

A ideia central de Defense in Depth começa a ficar mais concreta:

> Não queremos uma barreira perfeita. Queremos múltiplas barreiras complementares, de forma que a falha ou comprometimento de uma delas não signifique automaticamente o comprometimento de toda a infraestrutura.

### Minha análise dos cenários

#### 1. O Firewall libera HTTP externo por engano

O NGINX só consegue aplicar suas regras às requisições que realmente passam por ele. Se uma regra do Firewall também permitir acesso direto ao `web`, o NGINX será contornado nesse caminho e não poderá aplicar limites, autenticação ou bloqueios de URL a essa conexão.

Neste laboratório existe outra barreira: o `web` aceita conexões TCP/80 somente quando a origem é `10.0.2.20`, endereço do `reverse_proxy`. Assim, mesmo simulando uma permissão acidental no Firewall, uma conexão direta originada no `roteador_borda` ainda deve ser descartada pelo firewall local do `web`.

#### 2. O `web` é comprometido

Se o `web` fosse comprometido, o Firewall ainda dificultaria iniciar conexões da DMZ para a LAN: a política `FORWARD DROP` não tem uma permissão para novas conexões DMZ → LAN. A saída da DMZ para a Internet também está permitida somente para o `reverse_proxy` e para destinos/portas específicos; o endereço do `web` não corresponde a essas permissões.

Isso não isola totalmente o `web`. O tráfego entre ele e outros nós da mesma DMZ, como `reverse_proxy` e `dns`, é comutado diretamente e não passa pelo Firewall. Além disso, o firewall local do `web` controla conexões **de entrada**; não é uma barreira de saída independente. Por isso, segmentar a DMZ, limitar os serviços locais e manter o servidor atualizado continuam importantes. O Forward Proxy também não bloqueia automaticamente um servidor comprometido: ele foi configurado para os clientes que o utilizam, e não força todo o tráfego da rede a passar por ele.

### Testes e evidências

Antes dos testes, inicio o laboratório na pasta que contém este `lab.conf` e abro terminais para `roteador_borda`, `reverse_proxy`, `web`, `firewall` e `pc1`:

```bash
kathara lstart
kathara connect roteador_borda
kathara connect reverse_proxy
kathara connect web
kathara connect firewall
kathara connect pc1
```

> **Atenção:** cada `kathara connect` deve ser executado em um terminal próprio. Os passos a seguir são testes controlados no laboratório; as alterações com `iptables` e na configuração em `/etc/nginx` são temporárias e podem ser perdidas ao reiniciar os nós.

#### Teste 1 — regra específica no Reverse Proxy

1. No `web`, crio um recurso de teste que possa ser servido pelo servidor HTTP:

   ```bash
   printf 'Area administrativa de teste\n' > /var/www/html/admin
   ```

2. No `roteador_borda`, testo primeiro o acesso normal ao Reverse Proxy e ao recurso de teste:

   ```bash
   curl -i --max-time 5 http://10.0.2.20/
   curl -i --max-time 5 http://10.0.2.20/admin
   ```

   Antes de adicionar uma regra específica, espero que o NGINX encaminhe `/admin` ao `web`, que responde com o conteúdo criado. Isso demonstra que o NGINX, sozinho, não bloqueia esse recurso na configuração inicial.

3. No `reverse_proxy`, edito `/etc/nginx/sites-available/default` e adiciono, **antes** do bloco `location /`, a regra:

   ```nginx
   location = /admin {
       return 403;
   }
   ```

4. Ainda no `reverse_proxy`, valido a sintaxe e recarrego o NGINX:

   ```bash
   nginx -t && service nginx reload
   ```

5. Repito os dois `curl` do passo 2 no `roteador_borda`. Agora `/` deve continuar sendo encaminhado, enquanto `/admin` deve retornar `403 Forbidden`. Consulto também `/var/log/nginx/access.log` no `reverse_proxy` para correlacionar os pedidos e os códigos HTTP.

6. Para limpar o teste, removo a regra temporária do NGINX, valido e recarrego a configuração; no `web`, removo o arquivo de teste:

   ```bash
   # reverse_proxy: remova do arquivo a location = /admin adicionada no passo 3
   nginx -t && service nginx reload

   # web
   rm /var/www/html/admin
   ```

Depois de configurar a regra, o NGINX protege `/admin` nas requisições que passam por ele. Isso não protege o caminho caso o acesso direto ao `web` seja possível; por isso também testo a regra acidental no Firewall.

**Evidências deste teste — preencher após executar:**

- Saída de `curl` para `/` e `/admin` antes da regra:
  > _Cole aqui a saída ou indique o arquivo/captura._
- Saída de `curl` para `/` e `/admin` depois da regra:
  > _Cole aqui a saída ou indique o arquivo/captura._
- Linhas correspondentes do `/var/log/nginx/access.log`:
  > _Cole aqui as linhas ou indique o arquivo/captura._

#### Teste 2 — simulação de uma permissão HTTP acidental no Firewall

1. No `firewall`, registro os contadores atuais:

   ```bash
   iptables -vnL FORWARD --line-numbers
   ```

2. No mesmo nó, insiro uma permissão temporária para HTTP da WAN diretamente ao `web`, depois da regra de conexões estabelecidas:

   ```bash
   iptables -I FORWARD 2 -i eth0 -o eth2 \
     -d 10.0.2.10 -p tcp --dport 80 -j ACCEPT
   ```

3. No `roteador_borda`, testo primeiro o caminho publicado pelo Reverse Proxy e depois o acesso direto ao servidor:

   ```bash
   curl -i --max-time 5 http://10.0.2.20/
   curl -i --max-time 5 http://10.0.2.10/
   ```

   O acesso ao Reverse Proxy deve funcionar. Mesmo com a permissão temporária no Firewall, o acesso direto ao `web` deve falhar porque a origem não é `10.0.2.20` e a regra local de entrada do `web` descarta essa conexão.

4. No `web`, consulto os contadores da cadeia `INPUT`; no `firewall`, consulto novamente os contadores de `FORWARD`. Assim verifico que a conexão direta atravessou a regra temporária do Firewall, mas foi barrada no próprio servidor:

   ```bash
   # web
   iptables -vnL INPUT --line-numbers

   # firewall
   iptables -vnL FORWARD --line-numbers
   ```

5. Ao terminar, removo a permissão temporária no `firewall`:

   ```bash
   iptables -D FORWARD -i eth0 -o eth2 \
     -d 10.0.2.10 -p tcp --dport 80 -j ACCEPT
   ```

   Confirmo que ela foi removida com `iptables -vnL FORWARD --line-numbers`.

**Evidências deste teste — preencher após executar:**

- Resultado do acesso ao Reverse Proxy:
  > _Cole aqui a saída ou indique o arquivo/captura._
- Resultado do acesso direto ao `web` com a regra temporária:
  > _Cole aqui a saída ou indique o arquivo/captura._
- Contadores do Firewall e do `INPUT` do `web` antes/depois:
  > _Cole aqui as saídas ou indique o arquivo/captura._

#### Teste 3 — limites após a simulação de comprometimento do `web`

Não vou comprometer uma máquina de verdade; vou usar o próprio nó `web` para simular tentativas de comunicação iniciadas por ele.

1. No `firewall`, anoto os contadores de `FORWARD`:

   ```bash
   iptables -vnL FORWARD --line-numbers
   ```

2. No `web`, tento alcançar um host da LAN:

   ```bash
   ping -c 3 10.0.1.10
   ```

   A tentativa deve falhar, pois não há uma regra permitindo novas conexões DMZ → LAN. Consulto novamente os contadores do Firewall para observar o tráfego descartado pela política `FORWARD DROP`.

3. Para verificar o limite da segmentação, ainda no `web`, tento acessar o `reverse_proxy`, que está na mesma DMZ:

   ```bash
   curl -i --max-time 5 http://10.0.2.20/
   ```

   Essa requisição pode funcionar: como os dois nós estão na mesma rede, ela não atravessa o Firewall. Esse resultado mostra que a DMZ não possui isolamento entre seus próprios hosts nesta topologia.

4. No `firewall`, comparo os contadores de `FORWARD` antes e depois. A tentativa para a LAN deve ser descartada ali; a comunicação direta entre hosts da DMZ não deve aparecer como tráfego encaminhado pelo Firewall.

**Evidências deste teste — preencher após executar:**

- Resultado do `ping` do `web` para `pc1`:
  > _Cole aqui a saída ou indique o arquivo/captura._
- Contadores de `FORWARD` antes/depois:
  > _Cole aqui as saídas ou indique o arquivo/captura._
- Resultado do acesso do `web` ao `reverse_proxy`:
  > _Cole aqui a saída ou indique o arquivo/captura._

### SRL — Você é responsável por parte do caminho

Nesta Task, nem todas as configurações necessárias serão fornecidas por mim

Antes e durante a implementação, identifique:

**O que eu já sei? → O que preciso descobrir? → Onde posso encontrar essa informação? → Como posso verificar se a solução encontrada realmente funciona?**

- Utilize diferentes fontes para construir sua solução:
- documentação oficial;
- livros e artigos;
- tutoriais;
- vídeos;
- fóruns e comunidades;
- colegas;
- ferramentas de **IA Generativa**.

GenAI pode ser utilizada para explicar conceitos, sugerir configurações, interpretar erros ou auxiliar no troubleshooting. Entretanto:

> Uma resposta gerada por IA não é uma evidência de que a configuração está correta. Cuidado com o Offload Cognitivo - tenha certeza que vc está internalizando aquilo que está sendo trabalho na disciplina. 

Teste as soluções no laboratório, observe o tráfego, consulte logs e confronte informações importantes com outras fontes.

### Desafio de investigação

Durante a implementação, procure responder:

**Firewall, Forward Proxy e Reverse Proxy fazem a mesma coisa?**

Investigue **onde cada um está posicionado, qual tráfego observa, quais informações consegue utilizar para tomar decisões e o que acontece se ele falhar.**

Ao final, vocês deverão ser capazes de explicar por que estamos mantendo os três componentes em vez de simplesmente substituir o Firewall por um Proxy.