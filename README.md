# Rota Vital · Atividade individual 1 (Serverless)

Infraestrutura de Software · ADS · CESAR School · 2026.2

Uma função serverless (Python 3.12) que gera a **guia de transporte** de uma requisição de bolsas de sangue do Rota Vital. Ela roda localmente com o AWS SAM CLI, acionada por evento (`sam local invoke`) e por HTTP (`sam local start-api`).

## Caminho escolhido

**Caminho A:** AWS SAM CLI local (Docker + SAM CLI), sem conta em provedor de nuvem e sem cartão.

- Windows 11, Docker Desktop (com WSL2), SAM CLI e Python 3.12.
- Comandos rodados no PowerShell. No PowerShell, `curl` é um alias de `Invoke-WebRequest`, então usei `curl.exe`.

## Estrutura

```
template.yaml          # API POST /guias, Timeout em Globals, 128 MB
hello_world/app.py     # handler (lê o body, devolve a guia)
events/pedido.json     # evento API Gateway usado no sam local invoke
events/body-r002.json  # corpo do curl (Passo 4)
events/body-r003.json  # corpo do curl com "demorar": true (Passo 5)
evidencias/            # prints dos comandos e saídas
```

Observação: o `sam local generate-event` gera o `body` em base64 (`isBase64Encoded: true`), e o `json.loads` do handler não decodifica base64. Por isso, em `events/pedido.json`, troquei o `body` por JSON puro e `isBase64Encoded` por `false`. No `start-api` isso não acontece, porque o SAM envia o corpo como texto.

## Como rodar

Pré-requisitos: Docker Desktop aberto (Engine running), `sam --version` e Python 3.12 no PATH.

```bash
sam build

# Passo 3: invocação com evento (rodar duas vezes)
sam local invoke -e events/pedido.json

# Passo 4: HTTP (terminal 1)
sam local start-api
# terminal 2 (três vezes)
curl.exe -X POST http://127.0.0.1:3000/guias -H "Content-Type: application/json" -d "@events/body-r002.json"
# depois, parar e subir com reaproveitamento:
sam local start-api --warm-containers LAZY

# Passo 5: limite de tempo (Timeout: 3 em template.yaml)
curl.exe -X POST http://127.0.0.1:3000/guias -H "Content-Type: application/json" -d "@events/body-r003.json"
# trocar Timeout para 10, sam build, subir o start-api e repetir
```

## O que observei

| Experimento | Resultado |
|---|---|
| `sam local invoke` (1ª vez) | `Duration: 111.09 ms`, `Init Duration: 0.05 ms`; o comando todo levou ~65 s porque o SAM montou a imagem local do runtime |
| `sam local invoke` (2ª vez) | `Duration: 102.52 ms`, `Init Duration: 0.39 ms`; ~10 s no total (imagem já pronta) |
| `start-api`, 3 chamadas | `invocacaoNesteAmbiente`: 1, 1, 1 |
| `start-api --warm-containers LAZY`, 3 chamadas | `invocacaoNesteAmbiente`: 1, 2, 3 |
| `demorar: true`, `Timeout: 3` | `timed out after 3 seconds`, `Duration: 3000.00 ms`, resposta 502 / `Internal server error` |
| `demorar: true`, `Timeout: 10` | resposta normal (201) com a guia, sem erro |

Evidências em `evidencias/` (prints dos terminais de cada passo).

## Respostas

**1. Por que a primeira invocação demorou mais que a segunda? O que acontece na fase de Init?**

Na minha execução local, os ~65 s da primeira vez foram o SAM baixando/montando a imagem do runtime (`Building image......`); a segunda já encontrou a imagem pronta. O `Duration` do handler foi parecido (111 ms contra 102 ms), e o `Init Duration` do emulador é quase zero, então não dá pra chamar isso de cold start real da AWS. Na nuvem, a diferença vem do **Init**: quando não há ambiente de execução disponível, o Lambda cria um, baixa o código, inicia o runtime e executa o código que está fora do handler (imports, variáveis globais, conexões). Só depois roda o handler. Esse custo aparece como `Init Duration` na primeira chamada. Nas chamadas seguintes, se o ambiente for reaproveitado, o Init não se repete e só o handler roda.

**2. O que o campo `invocacaoNesteAmbiente` mostrou com e sem `--warm-containers`? O que isso diz sobre guardar estado numa variável global?**

Sem `--warm-containers`, deu 1, 1, 1: cada requisição subiu um container novo, e a variável global recomeçou do zero. Com `--warm-containers LAZY`, deu 1, 2, 3: o container ficou vivo e a variável sobreviveu entre as chamadas. Ou seja, a variável global só mantém valor **se o ambiente for reaproveitado**, e isso não é garantido: o Lambda pode criar ambientes novos a qualquer momento, rodar vários ao mesmo tempo (cada um com a sua cópia) ou descartá-los. Por isso não se deve guardar estado importante (um contador, uma sessão, o estoque de bolsas) em variável global. Estado que precisa persistir vai para um serviço externo, como um banco de dados ou um cache. A variável global serve para reaproveitar coisas baratas de recriar, como uma conexão ou um cliente.

**3. O que aconteceu com `demorar = true`? Qual é o tempo máximo de uma execução no Lambda e o que fazer com um trabalho mais longo?**

A função dorme 5 s, mas o template limitava a execução a 3 s. O SAM matou a função aos 3000 ms (`Function 'GuiaFunction' timed out after 3 seconds`), e o servidor local respondeu 502 (`Internal server error` no curl). Ao aumentar o `Timeout` para 10 e rodar `sam build` de novo, a mesma requisição voltou com a guia normalmente. O tempo máximo de uma execução no Lambda é de **15 minutos** (900 s). Para um trabalho mais longo, não dá para só aumentar o timeout: o trabalho precisa ser quebrado em etapas menores (por exemplo, com Step Functions), jogado numa fila (SQS) para um processamento assíncrono, ou rodar em outro serviço sem esse limite, como contêineres (ECS/Fargate) ou AWS Batch.

**4. Custo de um milhão de execuções (128 MB, 100 ms), com os preços da aula em us-east-1.**

- Requisições: 1.000.000 × US$ 0,20 / 1.000.000 = **US$ 0,20**
- Computação: 128 MB = 0,125 GB; 0,125 GB × 0,1 s = 0,0125 GB-s por execução.
  Em 1.000.000 de execuções: 0,0125 × 1.000.000 = 12.500 GB-s.
  12.500 × US$ 0,0000166667 = **US$ 0,2083**
- **Total ≈ US$ 0,20 + US$ 0,21 = US$ 0,41** (sem contar a faixa gratuita).

**5. Em que parte do Rota Vital uma função assim faria sentido, e em qual não faria?**

Faria sentido em tarefas curtas, pontuais e acionadas por evento: gerar a guia de transporte quando uma requisição é criada (como neste exemplo), validar o pedido, enviar uma notificação quando o estoque de uma bolsa cai abaixo de um limite, ou gerar um comprovante. O tráfego é irregular e o custo só existe quando a função roda. Não faria sentido para algo que precisa manter conexão ou estado o tempo todo, como o rastreamento contínuo do veículo em tempo real, ou onde guardar o estado do sistema (o estoque, o banco de dados), nem para processos longos (acima do limite de execução) ou para uma API principal com tráfego alto e constante, onde um serviço sempre ligado tende a ser mais previsível.

## Uso de IA

- **Ferramenta:** Claude (Anthropic).
- **Finalidade:** apoio para montar a estrutura do projeto, resolver problemas de ambiente (WSL, Docker Desktop, PATH do Python/SAM, `curl` no PowerShell), calcular o custo da pergunta 4 e redigir uma primeira versão do README.
- **Como validei:** executei todos os comandos na minha máquina, conferi as saídas (tempos, `invocacaoNesteAmbiente`, erro de timeout) e guardei os prints em `evidencias/`. Revisei as respostas e conferi a conta de custo.
