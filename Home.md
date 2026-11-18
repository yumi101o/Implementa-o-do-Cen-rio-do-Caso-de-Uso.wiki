# Implementação do Cenário "Assinar Plano de Refeições" (Java)

Esta página mostra como o **Diagrama de Sequência** e o **Diagrama de Classes de Projeto** (página [Home](Home)) foram traduzidos para código Java. Código-fonte: pasta `src/` do repositório; instruções de execução: `README.md`.

## 1. Arquitetura e correspondência com o projeto

| Papel no projeto (UML) | Classe Java | Pacote |
|---|---|---|
| Fronteira `:TelaAssinatura` | `TelaAssinatura` | `fronteira` |
| Controle `:AssinaturaController` | `AssinaturaController` | `controle` |
| Entidades `Assinante, Assinatura, Plano, Pedido, ItemPedido, Pagamento, CartaoDeCredito, Endereco, Prato, PreferenciaAlimentar` | mesmas classes | `entidade` |
| Coleções `:Assinantes, :CatalogoPlanos, :Cardapio` | `Assinantes`, `CatalogoPlanos`, `Cardapio` | `colecao` |
| `:ServicoSMS`, `:ProcessadorPagamento`, `:OperadoraCartaoProxy`, `:GeradorProtocolo` | mesmas classes | `servico` |

Decisões de projeto preservadas na implementação:

- **Controller (GRASP):** a tela só conversa com `AssinaturaController`; nunca altera entidades diretamente.
- **Lei de Demeter:** o Controller só chama `Assinatura`; é a `Assinatura` que aciona `Plano`, `Pedido` e `Pagamento` (`adicionarItensAoPedido`, `obterItensPedido`, `registrarPagamento`, `calcularValorTotal`).
- **Information Expert:** `Plano` informa limite e valor; `Pedido` valida o limite (`adicionarItens(..., limite)`); `Assinatura` calcula o valor total.
- **Creator:** o Controller cria a `Assinatura` (`confirmarPlano`); a `Assinatura` cria o `Pagamento` (`registrarPagamento`).
- **Baixo acoplamento com a operadora:** o Controller só conhece `ProcessadorPagamento`; o contato com a operadora fica no `OperadoraCartaoProxy`.
- Em `registrarPagamento`, a `Assinatura` chama `Assinante.adicionarCartao(cartao)` (associação de domínio), como descrito na Home.

## 2. Mapeamento: mensagens da sequência → métodos Java

| Passos | Mensagem no diagrama | Método Java |
|---|---|---|
| 1–2 | `Tela → Ctrl: iniciarAssinatura(celular)` | `AssinaturaController.iniciarAssinatura` |
| 2 | `Ctrl → SMS: enviarCodigo(celular)` | `ServicoSMS.enviarCodigo` |
| 3 | `Ctrl → Tela: solicitarCodigo()` | `TelaAssinatura.solicitarCodigo` |
| 3–4 | `Tela → Ctrl: validarCodigo(codigo)` / `SMS.validar` | `AssinaturaController.validarCodigo` / `ServicoSMS.validar` |
| FA1 | `alt` código inválido → `exibirErro`, reenvio após 3 tentativas | ramo `!valido` em `validarCodigo`; `ServicoSMS.estaBloqueado` |
| 4 | `Ctrl → Assinantes: obterOuCadastrar(celular)` | `Assinantes.obterOuCadastrar` |
| 5 | `Ctrl → Catalogo: listarPlanos()`; `Ctrl → Tela: exibirPlanos` | `CatalogoPlanos.listarPlanos`; `TelaAssinatura.exibirPlanos` |
| 6 | `Tela → Ctrl: confirmarPlano(plano)`; `create(assinante, plano)` | `AssinaturaController.confirmarPlano` → `new Assinatura(...)` |
| 7–9 | `solicitarPreferencias()`, `registrarPreferencias`, `definirPreferencias` | `TelaAssinatura.solicitarPreferencias`; `AssinaturaController.registrarPreferencias`; `Assinatura.definirPreferencias` |
| 10–18 | `loop` por categoria: `buscarPratos`, `exibirPratos`, `adicionarItens`, `adicionarItensAoPedido` | `apresentarCategoria` (loop); `Cardapio.buscarPratos`; `TelaAssinatura.exibirPratos`; `AssinaturaController.adicionarItens`; `Assinatura.adicionarItensAoPedido` |
| 10–18 | `Assinatura → Plano: getQuantidadeRefeicoes()`; `Assinatura → Pedido: adicionarItens(..., limite)` | `Plano.getQuantidadeRefeicoes`; `Pedido.adicionarItens` |
| FA2 | `alt` adicionado = false → `exibirErro` | ramo `!adicionado` em `adicionarItens` (re-exibe a categoria) |
| 19 | `obterItensPedido()` → `obterComposicao()`; `exibirResumoPedido` | `Assinatura.obterItensPedido`; `Pedido.obterComposicao`; `TelaAssinatura.exibirResumoPedido` |
| 20–22 | `registrarEndereco`, `definirEnderecoEntrega` | `AssinaturaController.registrarEndereco`; `Assinatura.definirEnderecoEntrega` |
| 23–24 | `alterarStatus(AGUARDANDO_PAGAMENTO)`, `calcularValorTotal()`, `exibirPagamento` | `Assinatura.alterarStatus`; `Assinatura.calcularValorTotal` (usa `Plano.getValor`); `TelaAssinatura.exibirPagamento` |
| 25–28 | `processarPagamento(cartao)`, `autorizar`, `solicitarAutorizacao`, `registrarPagamento`, `create Pagamento` | `AssinaturaController.processarPagamento`; `ProcessadorPagamento.autorizar`; `OperadoraCartaoProxy.solicitarAutorizacao`; `Assinatura.registrarPagamento` → `new Pagamento(...)` |
| FA3 | `alt` não autorizado → `exibirErro`; status permanece AGUARDANDO_PAGAMENTO | ramo `!resultado.isAutorizado()`; `TelaAssinatura.solicitarOutroCartao` |
| 29–32 | `ativar()`, `Pedido.aprovar()`, `GeradorProtocolo.gerar()`, `definirProtocolo`, `exibirConfirmacao` | `Assinatura.ativar`; `Pedido.aprovar`; `GeradorProtocolo.gerar`; `Assinatura.definirProtocolo`; `TelaAssinatura.exibirConfirmacao` |

Observação: a persistência (`RepositorioAssinaturas.salvar`, `Assinantes.salvar`) é infraestrutura e não aparece no diagrama de sequência para não poluí-lo; é chamada pelo Controller ao entrar em AGUARDANDO_PAGAMENTO, após cada tentativa de pagamento e na ativação.

## 3. Diagrama de classes da implementação

```mermaid
classDiagram
    class TelaAssinatura
    class AssinaturaController
    class ServicoSMS
    class ProcessadorPagamento
    class OperadoraCartaoProxy
    class GeradorProtocolo
    class Assinantes
    class CatalogoPlanos
    class Cardapio
    class RepositorioAssinaturas
    class Assinante
    class Assinatura
    class Plano
    class Pedido
    class ItemPedido
    class Pagamento
    class CartaoDeCredito
    class Prato
    class PreferenciaAlimentar
    class Endereco

    TelaAssinatura --> AssinaturaController
    AssinaturaController --> TelaAssinatura
    AssinaturaController --> ServicoSMS
    AssinaturaController --> Assinantes
    AssinaturaController --> CatalogoPlanos
    AssinaturaController --> Cardapio
    AssinaturaController --> ProcessadorPagamento
    AssinaturaController --> GeradorProtocolo
    AssinaturaController --> RepositorioAssinaturas
    AssinaturaController --> Assinatura
    ProcessadorPagamento --> OperadoraCartaoProxy
    Assinantes o-- Assinante
    CatalogoPlanos o-- Plano
    Cardapio o-- Prato
    Assinatura --> Assinante
    Assinatura --> Plano
    Assinatura *-- Pedido
    Assinatura *-- Pagamento
    Assinatura --> Endereco
    Assinatura --> PreferenciaAlimentar
    Pedido *-- ItemPedido
    ItemPedido --> Prato
    Pagamento --> CartaoDeCredito
```

## 4. Persistência

Arquivos CSV (separador `;`) na pasta `data/`: `planos.csv` e `pratos.csv` (carga inicial), `assinantes.csv` e `assinaturas.csv` (gerados em execução). Dados sensíveis do cartão (número completo e CVV) não são gravados, apenas titular e 4 últimos dígitos.

Exemplo de `assinaturas.csv` após o fluxo com FA3 seguido de pagamento aprovado:

```
id;celular;plano;status;preferencias;endereco;itens;valorTotal;pagamentos;protocolo
01059bff;11999998888;P1;ATIVA;;Rua das Flores, 123 - Centro - São Paulo - CEP 01001-000;Pratos principais: Frango grelhado com ervas|...;149.90;NEGADO:**** **** **** 0000:149.90|AUTORIZADO:**** **** **** 1111:149.90;MR-20261118-64635
```

## 5. Cenários de teste executados

| # | Cenário | Entrada | Resultado esperado |
|---|---|---|---|
| T1 | Fluxo principal | código correto, Plano Essencial, 2 principais/2 acomp./1 sobremesa, cartão `4111111111111111` 12/2030 | Status **ATIVA**, protocolo `MR-AAAAMMDD-NNNNN`, linha gravada em `assinaturas.csv` |
| T2 | FA1 | 3 códigos errados e depois o correto | "código inválido" ×3, bloqueio, novo SMS, fluxo continua |
| T3 | FA2 | 4 pratos principais no Plano Essencial (limite 3) | "limite de refeições do plano excedido"; categoria reapresentada |
| T4 | FA3 (recuperação) | cartão `...0000`, depois cartão válido | "pagamento não autorizado (Limite insuficiente)"; segunda tentativa aprova; `pagamentos` tem NEGADO e AUTORIZADO |
| T5 | FA3 (abandono) | cartão vencido e resposta `n` | Status permanece **AGUARDANDO_PAGAMENTO** no CSV |
| T6 | Preferências | `VEGETARIANO` | Somente pratos vegetarianos são listados |
| T7 | Cancelamento | digitar `sair` | Encerra sem erro |

## 6. Como executar

Requisitos: JDK 17 ou superior.

```bash
# Linux / macOS
./compilar-e-executar.sh

# Windows
compilar-e-executar.bat
```

Para fixar o código do SMS simulado em demonstrações: `SMS_CODIGO_FIXO=123456 ./compilar-e-executar.sh` (Windows: `set SMS_CODIGO_FIXO=123456`). Cartão válido para teste: `4111111111111111`, validade futura, CVV de 3 dígitos. Cartão terminado em `0000` é recusado (FA3).

## 7. Roteiro do vídeo (5 a 8 min)

1. **(1 min)** Apresentar o caso de uso e o Diagrama de Sequência (Home da Wiki).
2. **(2 min)** Mostrar a estrutura de pacotes e relacionar fronteira → controle → entidades com o diagrama de classes; abrir `AssinaturaController` ao lado do diagrama e mostrar a correspondência mensagem → método (seção 2).
3. **(1 min)** Mostrar a Lei de Demeter na prática: `Assinatura.adicionarItensAoPedido` → `Pedido.adicionarItens` e `Assinatura.registrarPagamento` → `new Pagamento`.
4. **(2 min)** Demonstrar o **fluxo principal** rodando (T1) e abrir `assinaturas.csv`.
5. **(2 min)** Demonstrar **FA1, FA2 e FA3** (T2, T3, T4/T5), apontando o ramo `alt` correspondente no diagrama e no código.
6. Fechar com o README e a pasta `data/`.
