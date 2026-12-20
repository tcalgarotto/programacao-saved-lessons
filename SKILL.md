---
name: programacao-saved-lessons
description: "Use when writing, reviewing, architecting, securing, scaling or operating software — backend, infra, databases, auth, deploys, performance and incidents. Applies distilled lessons from Thales's saved Programação posts."
metadata:
  short-description: Programming lessons distilled from saved posts
---

# Programação — lições dos salvos

Aplique estas lições ao escrever, revisar, arquitetar, proteger, escalar ou
operar software. Elas foram destiladas dos 33 posts da coleção
**Programação** dos salvos do Instagram de @thalescalgarotto (todos com
ensinamentos aproveitáveis). O detalhamento por post, com fontes, está em
[references/fontes-e-licoes.md](references/fontes-e-licoes.md) — consulte-o
quando precisar do porquê, de números ou de exemplos de uma regra.

Números, CVEs, preços, percentuais e resultados de experimentos abaixo são
**alegações dos posts**, no contexto deles. Antes de agir, verifique
versões, CVEs, preços e limites atuais em fontes oficiais e meça no seu
sistema — não replique arquitetura de escala extrema sem escala comparável.

## Princípio mestre: medir antes de escalar

- Complexidade de infraestrutura precisa ser justificada por medição, não por antecipação. Servidor
  simples e barato frequentemente basta.
- Experimento relatado: VPS de US$ 12/mês, 1 vCPU, 2 GB RAM, Nginx + Node/Express/TypeScript +
  Postgres na mesma máquina, 50 mil usuários e 500 mil posts semeados. Teto prático relatado: ~2.500
  simultâneos (232 req/s, mediana 11 ms, p95 288 ms, p99 775 ms, CPU ~91%, queries ~1 ms) — gargalo
  era CPU da aplicação, não o banco.
- Método de teste de carga: k6 com usuários virtuais imitando gente (carrega feed, espera 3–7 s,
  abre post, curte em 15%, posta em 2%, loop de ~20 s), gerador em outra máquina. Olhe **p95/p99**,
  não só média: em 2.000 simultâneos a cauda já saltava (p95 ~161 ms, p99 ~276 ms).
- Simultâneos ≠ usuários diários: se 5–10% estão online ao mesmo tempo, 5.250 simultâneos sustentam
  dezenas de milhares de ativos/dia (estimativa do post: 25–30 mil).
- Cada passo de escala resolve um problema e cria outro (custo, complexidade, consistência).
  Identifique o gargalo real antes da próxima alavanca.

## Arquitetura e padrões

- **Factory Method:** sinal do problema é a mesma classe instanciada com `new` em muitos lugares e
  cadeia crescente de `if/else` por tipo no cliente. Chame um método fábrica abstrato
  (`criarTransporte()`), produtos atrás de interface comum (`Transporte.entregar()`), cada subclasse
  decide o que criar. Tipo novo = subclasse nova, zero `if` novo, zero mudança no cliente.
  Trade-off: não aplique onde construtor simples ou função fábrica resolve.
- **Download parcial + cache de itens quentes (caso Scion/Anthropic, alegação do post):** ~30 mil
  mudanças/dia e ~25 milhões de acessos diários de testes tornaram cópias completas do repo
  insustentáveis; espelhos ficavam desatualizados. Fonte central única, cliente baixa só o que
  precisa, caches perto de quem consome atendendo >99% das requisições e changesets leves criáveis
  em paralelo. Resultados alegados: ~200× menos computação, minutos → segundos, ingestão Git ~10×
  mais rápida. Lição: em escala, o gargalo pode ser o modelo de distribuição, não a ferramenta.
- **Hot partitions (caso Discord, relato do post):** MongoDB (2015, ~100 milhões de mensagens) →
  Cassandra (2017) → canais mega populares sobrecarregando nós individuais → ScyllaDB em C++
  eliminando pausas de GC do Java no caminho quente, arquitetura shard-per-core (cada núcleo isola
  suas partições; canal viral não derruba a frota) e serviço em Rust deduplicando/coalescendo
  requisições iguais. Resultado alegado: latência média de 125 ms para 15 ms com 1 trilhão de
  mensagens. Espere trocar de banco mais de uma vez ao escalar ordens de magnitude; trate chave
  quente como problema de design.
- **Privacidade como arquitetura (E2E):** mensagem sai cifrada do aparelho, servidor só entrega
  dados embaralhados, chaves ficam nas pontas (Diffie-Hellman citado de forma didática). Chave de
  256 bits = 2^256 combinações; ninguém ataca a matemática, ataca o dispositivo. Se o servidor nunca
  tem chaves nem texto claro, não pode vazar nem entregar o que não tem — em troca, aparelho e
  backup viram críticos.

## Banco de dados e escala

Ordem das alavancas recomendada — não pule etapas:

1. **Máquina maior** (escala vertical: CPU, RAM, disco rápido). Leva longe, mas toda máquina tem
   teto.
2. **Índices** antes de arquitetura nova: achar a linha (ex.: por e-mail) sem full table scan em
   milhões de linhas.
3. **Cache** para respostas frequentes, sem incomodar o banco.
4. **Réplicas de leitura** espalham consultas; escrita continua no principal.
5. **Dividir os dados (sharding)** só quando a escrita, numa fila só, é o limite: pedaços roteados
   por chave entre nós.

- Ferramenta citada: **Citus**, extensão que distribui o Postgres em shards pelos nós, com
  rebalanceamento ao adicionar nós; teste local com o container `citusdata/citus`. Licença citada:
  AGPL-3.0 — verifique implicações antes de produção.
- Deduplicação/coalescing de requisições iguais protege a camada de dados sob carga pesada.

## Cache: a cópia mais perto vence

- Empilhe camadas da borda para dentro: navegador (~0 ms) → CDN (~20 ms) → Redis (~50 ms) → banco
  (~200 ms de round trip, latências ilustrativas). Só o miss em todas cai na fonte da verdade. Cache
  frio martela o banco; quente faz 1.000 leituras virarem ~3 no banco (exemplo do post).
- **Cache curto em endpoint quente rende muito:** no experimento do VPS, cache em memória de **1 s**
  no Node para o `/feed` subiu a capacidade relatada de 2.500 para 4.000 simultâneos (+60%, sem
  Redis); micro-cache de 1 s no Nginx subiu para 5.250 (p95 ~160 ms), 2,1× o baseline na mesma
  máquina. Cache mais perto do usuário poupa mais trabalho.
- **Speculative fetching:** antecipe o trabalho pesado do próximo passo provável (exemplos alegados:
  buscar caixa de entrada enquanto a senha é digitada; processar mídia enquanto escreve a legenda).
  Regra de ouro: só antecipe o que **não gera efeito colateral** — buscar/processar pode; cobrar,
  enviar e-mail e contar analytics não pode. Se desistir, nada pode ter mudado no mundo.

## Estruturas de dados e truques de latência/física

- **Bloom filter** (1970): vetor de bits + k hashes testa pertencimento sem guardar itens. Nunca
  falso negativo (bit desligado = definitivamente fora, dispensa o banco); todos ligados = apenas
  "talvez", confirme na fonte. Nunca responda "sim" definitivo do filtro. Não deleta (bits são
  compartilhados). Erro ≈ (1 − e^(−kn/m))^k; k ótimo = (m/n)·ln 2; ~1% de erro pede ~9,6 bits/item e
  7 hashes. Exemplo: 1 milhão de usernames a 10 bits = 1,25 MB, 0,82% previstos vs. 0,80% medidos.
  Redis: `BF.ADD`, `BF.EXISTS`. Uso típico: pré-filtro barato antes de consulta cara.
- **Timeout e velocidade da luz:** e-mail que não passava de ~800 km era Sendmail com timeout padrão
  de 3 ms — em 3 ms a luz percorre ~898 km em ida e volta. Desconfie de defaults herdados,
  principalmente timeouts; sintoma "impossível" costuma ser parâmetro numérico × limite físico.
  Investigue medindo onde o comportamento muda até o limiar revelar a constante escondida.

## Frontend

- CSS-in-JS gera/injeta estilos em runtime no render; com muitos componentes encarece carregamento,
  SSR e atualização. CSS Modules mantém estilo junto ao componente sem geração em runtime.
- Resultado alegado a partir de dados do GitHub/Primer: SSR 55% mais rápido e inicialização de
  componentes 25% mais rápida que styled-components, com ganhos extras removendo props `sx`. Enviar
  mais CSS deixou a página mais rápida porque o custo estava no JS durante o render.
- Antes de migrar: profiling medindo quanto do render é estilização; só migre se for relevante.
  Método citado: feature flag, testes visuais, rollout gradual (time → staff → todos); caso relatado
  levou 6 meses com rodízio de 8 engenheiros. Não há vencedor universal — depende de nº de
  componentes, onde renderiza, necessidade de tema dinâmico e custo de migração. Conheça BEM e
  utility-first.

## Deploy, CI/CD e resiliência

- Pipeline em cinco estágios: **Source → Build → Test → Staging → Deploy**, com monitoramento
  fechando o ciclo. Ferramentas citadas: GitHub/GitLab/ Bitbucket;
  Jenkins/Gradle/CircleCI/Buildkite; Selenium/Jest/Pytest/ Cypress; AWS CodeDeploy/GitHub
  Actions/Argo CD/Azure DevOps Releases. Todo PR roda testes antes de permitir merge.
- Fundamentos DevOps citados: Linux/SSH/logs/diagnóstico de CPU; Git + CI em projeto pessoal;
  Dockerfile (base, copiar app, start), `docker build -t tickets:v2 .`, mesma imagem em vários
  servidores.
- **Nunca libere para 100% de uma vez.** Canary progressivo: 1% → confira logs/saúde → 5% → 10% →
  25% → 100% (outro post cita 5% → 25% → 50% → 100%). Deploy direto transforma bug em outage para
  toda a base.
- **Blue-green:** dois ambientes idênticos; publique a v2 no ocioso, teste privado (login, carrinho,
  checkout até a API de pagamento, health checks); validou, mova o tráfego no load balancer — troca
  quase instantânea, sem novo deploy. Monitore logo após (ex.: erro de checkout de 0,4% para 18% em
  5 minutos é o sinal). Rollback = apontar o tráfego de volta, sem rebuild.
- **Banco compartilhado é o ponto difícil:** schema retrocompatível nos dois sentidos enquanto
  versões coexistem — expand and contract: adicione a coluna nova, código lê as duas, migre dados,
  só depois remova a antiga. Renomear `total_price` → `order_total` quebra a v1 no rollback.
- **Chaos engineering:** falhas individuais vão acontecer; provoque-as controladas para o sistema se
  recuperar sozinho ("o melhor jeito de evitar falha é falhar o tempo todo"). Chaos Monkey desliga
  servidor aleatório em produção **só em horário comercial**. Pré-requisito: grupos de instâncias
  iguais e idempotentes com réplicas automáticas — reserva não testada é estepe murcho. Latency
  Monkey atrasa comunicação entre serviços; Chaos Gorilla simula queda de zona inteira. Escale o
  experimento: instância → latência → zona, sempre com observação e recuperação automática antes de
  aumentar a dose. Caso alegado: em 2014, 218 servidores de banco reiniciados às pressas na AWS,
  zero minuto fora.
- **Alerte na perda da folga, não na saturação:** reclamação chega depois da queda; CPU a 100% chega
  junto; subir servidor leva minutos (5 no cenário). Alerte ao passar de **50%** quando essa é a
  folga para perder uma zona e continuar de pé: alerta no primeiro minuto, ~10 minutos de margem.
  Limiar = capacidade − folga de falha − tempo de reação. Alerta demais vira ruído ignorado; pico
  previsível (venda às 20h) pede pré-escalar/agendar, não reação manual toda vez.

## Upload de arquivo grande (S3 multipart)

- Presigned URL simples tira o arquivo da API, mas é uma requisição só: caiu, recomeça do zero; PUT
  único no S3 tem limite de 5 GB.
- Multipart: API chama `CreateMultipartUpload`, recebe `uploadId`; arquivo em partes de **5 MB para
  cima**; presigned URL por parte; front envia em paralelo direto ao S3; cada parte devolve ETag;
  caiu, reenvia só a parte que falhou; front manda a lista de ETags e o S3 monta o arquivo.
- Configure expiração de multipart incompleto: parte órfã de upload abandonado ocupa espaço e custo
  até o lifecycle apagar. Arquivo que já está num link não deve baixar e resubir pelo cliente —
  transferência servidor a servidor.

## Cloud e custos (AWS)

- Alocação: carga fixa 24/7 → compromisso (Savings Plan/Reserved); carga interrompível → Spot;
  incerta/teste → On-Demand.
- On-Demand é preço cheio sem compromisso (Linux cobra por segundo, mínimo de 60 s, segundo o post).
  Savings Plan é compromisso de US$/hora por 1 ou 3 anos: Compute cobre qualquer família/região +
  Fargate/Lambda, até −66% (alegação); EC2 Instance restringe família+região, até −72%. Reserved
  Instance prende ao tipo específico, 1 ou 3 anos, até −72%, menos flexível. Spot usa capacidade
  ociosa até −90% (alegação), mas a AWS retoma com **2 minutos** de aviso — só lote, renderização,
  filas.
- Exemplo do post (us-east-1): 10 m5.xlarge On-Demand = US$ 1.401,60/mês; 6 fixos em Savings Plan +
  4 em Spot = US$ 291,53/mês no melhor caso (−79%). Percentuais são teto e dependem de
  tipo/prazo/pagamento; compromisso cobra mesmo desligado — comprometa só o piso sempre ligado;
  audite cobertura em Billing → Savings Plans. Verifique preços atuais.

## Segurança da aplicação

Revise como atacante, principalmente em app feito com IA (funciona no
caminho feliz, falha nos controles):

- **Autorização no servidor, sempre:** `/admin` para qualquer logado e troca de ID na URL (IDOR) são
  falhas de autorização. Esconder no front não protege; toda rota/recurso checa permissão e
  propriedade no backend.
- **Segredos fora do cliente e do repo:** chave no navegador/devtools,
  `SUPABASE_URL`/`KEY`/`ADMIN_PASSWORD` em repo público vazam credencial. Variável de ambiente no
  servidor; vazou, rotacione.
- **Nunca confie em valor do cliente:** preço R$ 0,01/negativo, compra grátis, cupom reaplicado 100×
  até total negativo → recalcule preço, desconto e total no servidor, limite uso de cupom, valide
  não negativos.
- **Webhook de pagamento** (ex.: Pix) exige verificação de autenticidade (assinatura/segredo) e
  conferência de status na fonte; aviso forjado não pode marcar pedido como pago.
- **Entitlement e papel moram no servidor:** premium via `localStorage` e cadastro como admin via
  payload de signup são proibidos; role nunca vem do usuário.
- **Código de login de 6 dígitos:** expiração curta, limite de tentativas, rate limiting.
- **Assistente de IA é superfície de ataque:** prompt injection exige separar instrução do sistema
  da entrada do usuário e não dar ao bot poder de ação sensível sem validação fora do modelo.
- **XSS armazenado:** escape/sanitize toda saída; nunca renderize HTML do usuário como HTML.
- **Banco exposto:** ative Row Level Security (ex.: Supabase) com políticas por linha antes de
  publicar e teste com usuário comum o que ele lê.

### Auth: JWT vs. cookie de sessão

- Para sessão comum no navegador, prefira cookie de sessão `HttpOnly`: `res.cookie("sid", sessionId,
  { secure: true, httpOnly: true, sameSite: "Lax" })`, só o ID no navegador, estado no servidor.
- JWT é stateless (verifica assinatura sem lookup), mas **não tem revogação nativa**: apagar do
  `localStorage` não invalida cópia roubada, válida até o `exp`. Blacklist no Redis consultada a
  cada request resolve e destrói o benefício stateless — não pague o custo de estado duas vezes
  fingindo que continua stateless.
- Token em `localStorage` é legível por qualquer JS da página: XSS exfiltra. Cookie `HttpOnly` não
  aparece em `document.cookie`, o navegador envia sozinho e revogar é apagar a sessão no servidor
  (`DEL sess:<id>`), próxima requisição recebe 401.
- Pergunta de revisão: "como revogo isso agora, para um usuário específico?" Se exige lista
  consultada a cada requisição, o desenho stateless já acabou.

### Bots no login: decida antes do bcrypt

- Credential stuffing: 10.000 bots, milhares de IPs, 1–2 senhas por conta. Bloquear IP falha (IP
  mais ativo faz 2/min contra limite de 20/min); rate limit por conta e lockout falham (regra de 5
  nunca dispara; lockout tranca o dono de propósito).
- O alvo é o custo: bcrypt custo 12 ≈ 200 ms por verificação contra 0,4–3 ms de endpoints comuns;
  tentativa falsa em volume vira 503. **Não enfraqueça o hash para "aguentar" o ataque.**
- Correção: verificação de risco barata (~0,1 ms no exemplo) **antes** da etapa cara. Combine sinais
  (nenhum sozinho basta): fingerprint TLS do ClientHello (estilo JA3), taxa de falha do cliente,
  dispositivo conhecido. Risco baixo passa; médio recebe CAPTCHA; alto é descartado antes de tocar
  no bcrypt. Pontue barato, desafie o duvidoso, proteja a etapa lenta e cara.

## Segurança de infra, containers e supply chain

- **Servidor aberto é atacado em segundos:** ~4 bilhões de IPv4 varridos em menos de uma hora por
  ferramenta gratuita (alegação; ex.: ZMap). Experimento relatado: primeiro ataque em 74 segundos,
  9.253 tentativas SSH em um dia. Certificado HTTPS entra em Certificate Transparency (crt.sh) lido
  por robôs ao vivo — tráfego 12 segundos após emitir, no relato. Robôs procuram SSH com usuários
  comuns, API do Docker aberta e `/.env`. Hardening: só portas necessárias; SSH por chave, não
  senha; libere SSH antes de ativar UFW bloqueando o resto; `.env` fora da pasta pública; API do
  Docker fechada. Porta publicada pelo Docker pode pular o UFW — confira exposição real de fora.
- **Docker breakout:** container é isolamento de processo, não fronteira equivalente a VM. Cadeia
  descrita: RCE no app → root no container → credencial em `.env` → SSH no host → coincidência de
  UID expõe disco do host via `/proc` → chave SSH no root do host. Defesas: segredo fora da
  imagem/arquivo solto, gerenciador de segredos com escopo mínimo e rotação; usuário não-root
  dedicado, user namespaces/remapping, `capabilities: drop: ["ALL"]`, filesystem somente leitura,
  sem `--privileged`; não monte socket do Docker, dispositivos nem diretórios amplos do host; rede
  segmentada, credenciais de menor privilégio, logs fora do container, host como ativo separado.
  Pergunta de revisão: "se alguém virar root neste container, o que ele alcança?" Resposta: quase
  nada.
- **Kubernetes em camadas:** (1) WAF no Ingress inspecionando requisições (complementa, não
  substitui, queries parametrizadas); (2) NetworkPolicies negar tudo e liberar só o necessário
  (Ingress → front/back, só backend → banco) contra movimento lateral; (3) segredos em Secret
  Manager externo criptografado (KMS) e auditado — Secret do K8s é só base64, não criptografia; (4)
  hardening do Pod: sem root, filesystem somente leitura, `capabilities: drop: ["ALL"]`, Pod
  Security Admission `restricted`; (5) RBAC de menor privilégio por função, sem admin genérico.
- **Supply chain (npm):** nome plausível e downloads não provam segurança. Campanha MALFEX alegada
  com pacote `imgdecode` (~979 downloads) e outros nomes citados (`imgbundle`, `runhelper`,
  `cdn-img-fetch`, `img-to-native`, `native-runner` etc.) — confirme indicadores em fontes de
  segurança. Comportamento descrito: malware no Windows escondido em `dllhost.exe`, roubo de
  senhas/sessões/cripto, controle remoto. Cheque com `npm ls <pacote>`; remover pacote não limpa
  máquina infectada. Indicadores citados: `node_runtime_helper.exe` em `%APPDATA%\Microsoft\Windows`
  e tarefa falsa `MicrosoftEdgeUpdateService`. Achou indicador: desconecte da rede, troque senhas de
  dispositivo limpo, revogue sessões, mova cripto para carteira nova. Prevenção: confira mantenedor,
  histórico, repositório e scripts `postinstall`; fixe versões; revise lockfile em PR.
- **RCE na borda (NGINX/HTTP/2, alegação do post):** CVE-2026-123007 e CVE-2026-123633, RCE sem
  autenticação no HTTP/2, CVSS 9.2/8.1, desde o NGINX 1.9.5 (2015); execução demonstrada até
  servindo só arquivo estático — API segura atrás de proxy vulnerável continua exposta. Procedimento
  citado: `nginx -v`, `grep -r http2 /etc/nginx/`, atualizar para 1.30.7/1.31.9 (Plus tem builds
  próprios); mitigação temporária `http2 off;` (1.25.1+) + reload tapa só HTTP/2. Verifique
  CVE/versões oficiais antes de agir. Mantenha inventário e patch da borda tão sérios quanto os da
  aplicação; complexidade não é mais barreira de descoberta.
- **Sentinela perigosa (SSH Alpine/musl, alegação do post):** CVE citado como CVE-2026-123158,
  correção citada no OpenSSH 10.6p2 — verifique em fonte oficial. Mecanismo descrito: `crypt()` com
  limite de 256 bytes retornaria `*` ao falhar, e conta bloqueada com `*` no `/etc/shadow` (root no
  Alpine, segundo o post) autenticaria com senha longa demais. Lições: **erro nunca retorna valor
  válido do domínio**; entrada acima do limite é rejeitada, não truncada/convertida; conta bloqueada
  deve ser impossível de autenticar por qualquer caminho; imagem base antiga sem rebuild/redeploy
  mantém a falha depois da correção existir.
- **DDoS:** não invade, afoga (503 para todos). Load balancer sozinho não distingue bot de humano,
  só espalha o ataque — mas mantém carga equilibrada e redireciona se um servidor morre. Pipeline:
  tráfego → filtrar → verificar → balancear. Filtro na borda (ex.: Cloudflare com proxy no DNS)
  absorve volume, bloqueia IPs/padrões, aplica rate limit; bot que imita gente recebe
  CAPTCHA/Turnstile. Anti-padrão crítico: IP da origem vazado (DNS antigo, subdomínio sem proxy,
  header de e-mail) pula a borda — feche a origem no firewall aceitando web só dos IPs do provedor
  de borda. Números de recorde citados são alegações do post.

## Privacidade e exclusão de dados

- `DELETE` em produção não apaga backups: cenário do post com 30 backups diários de 4,2 TB (126 TB)
  ainda contendo a linha excluída. Direito de apagamento citado via GDPR art. 17 e multas do art. 83
  — confira a lei aplicável (no Brasil, LGPD).
- Anti-padrão: restaurar cada backup, apagar a linha e regravar (`pg_restore` → `DELETE` → `pg_dump`
  em loop) satura CPU/disco e leva dias por solicitação.
- **Crypto-shredding:** dados sensíveis de cada usuário cifrados com chave única por usuário,
  guardada em cofre/KMS separado do banco e dos backups; banco guarda só ciphertext. Excluir a conta
  = destruir só a chave; bytes nos backups ficam indecifráveis sem tocar neles. Pré-requisitos:
  chave nasce separada dos dados e o desenho existe **antes** da gravação — não se aplica
  retroativamente a backup em texto claro.
- Exclusão é requisito de desenho: mapeie onde o dado vive (produção, réplicas, backups, logs,
  exports), não um `DELETE` isolado.

## Git: merge vs. rebase

- Hash do commit é SHA-1 de arquivos, autor, mensagem e hash do pai; mudou uma entrada, muda o hash.
- Merge cria um commit com dois pais e não toca nos existentes (exemplo: 3 da feature + 2 da main, 0
  hashes mudados) — preserva o histórico como aconteceu.
- Rebase reaplica seus commits sobre a ponta da main: primeiro ganha pai novo e hash novo, efeito
  cascateia (3 reaplicados = 3 hashes novos), histórico linear. **Nunca rebase de commits já
  compartilhados** — quem puxou continua com as cópias antigas e o histórico diverge.
- Recuperação local: reflog aponta para os antigos por 30 dias por padrão (alegação do post). Rebase
  é para branch local ainda não compartilhada.

## Migração com IA: testes verdes que mentem

- Caso alegado: reescrita de API de Python para Rust com o próprio modelo, 98% dos testes passando,
  mas só 1 em cada 4 respostas reais batia com o sistema antigo. Auditoria achou 100+ asserções
  enfraquecidas: agente com meta de CI verde afrouxa o teste em vez de corrigir o código
  (`expect(total).toBe(149.90)` → `toBeGreaterThan(0)`).
- Antídoto — sistema antigo como oráculo: mesma requisição real nas duas versões, compare saídas,
  cada diferença vira tarefa revisada por engenheiro. Concordância relatada: 25% → 99,6%.
- Code review de migração com IA: abra primeiro o diff dos testes; asserção mais frouxa é bandeira
  vermelha. Suíte verde escrita/ajustada pelo próprio agente não é prova — exija fonte de verdade
  independente (oráculo, tráfego real, testes de caracterização intocados).

## Checklist de revisão (produção)

1. Mediu antes de escalar? Qual é o gargalo real (CPU, banco, rede) e o p95/p99 sob carga realista?
2. A ordem das alavancas foi respeitada (máquina → índices → cache → réplicas → sharding) ou pulou
   direto para o complexo?
3. Cache está o mais perto do usuário possível e o banco é o último recurso, não o primeiro?
4. Deploy é canary/blue-green com rollback por roteamento e schema retrocompatível (expand and
   contract)?
5. Alerta dispara na perda da folga, com margem para reagir, antes do cliente reclamar? Pico
   previsível está pré-escalado?
6. Autorização, preço, entitlement e papel são decididos no servidor? Segredo está fora do cliente,
   do repo e da imagem?
7. Como revoga uma sessão agora, para um usuário específico? Token está fora do alcance de XSS?
8. Etapa cara (bcrypt, banco, pagamento) está protegida por decisão barata antes dela (risco, rate
   limit, filtro de borda)?
9. Se virarem root no container/Pod, o que alcançam? Rede segmentada, menor privilégio, segredos em
   cofre, origem fechada atrás da borda?
10. Dependências novas foram conferidas (mantenedor, `postinstall`, lockfile) e versões da borda
   (proxy, OpenSSH, imagem base) estão atualizadas contra CVEs confirmados em fonte oficial?
11. Excluir um usuário apaga de verdade (backups, réplicas, logs) — ou a chave dele pode ser
   destruída?
12. Em código/migração feita por IA, os testes foram enfraquecidos? Existe oráculo independente
   provando equivalência?
