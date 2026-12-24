> Traduzido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/models.md`).

<a id="the-transitional-static-build"></a>

# Como rodar modelos pré-treinados (ONNX)

O Telvax executa um modelo exportado para o formato [ONNX](https://onnx.ai) com `std.onnx` e transforma texto nos ids que o modelo lê com `std.tokenize`. Um modelo treinado com PyTorch ou Hugging Face Transformers é exportado uma vez, com o Optimum, e depois não precisa mais de Python: o programa, o modelo e um arquivo de tokenizer são tudo o que é necessário. Tradução (MarianMT) e entidades nomeadas (BERT, DistilBERT) são pacotes escritos em Telvax sobre esses dois módulos.

## O runtime e o recurso nativo

`std.onnx` e `std.tokenize` fazem parte do binário normal do `telvax`: as assinaturas estão sempre lá e o programa é
verificado como de costume. O ONNX Runtime em si não é vinculado ao binário. Na primeira vez que um modelo é usado,
o Telvax carrega a biblioteca compartilhada de `TELVAX_CAP_PATH` (um arquivo ou uma pasta) ou, por padrão, de:

```sh
~/.telvax/caps/<target>/onnx-runtime-<version>/
```

Instale-a com `tvpm`:

```sh
tvpm install onnx-runtime            # o artefato compatível mais recente para este destino
tvpm install onnx-runtime@1.32.0     # uma versão específica
tvpm caps                            # lista os recursos instalados e as suas versões
tvpm remove onnx-runtime
```

Se nenhuma biblioteca estiver instalada, ou a encontrada for incompatível, `std.onnx.load` retorna um erro que diz:

```text
std.onnx: ONNX Runtime is not installed; run `tvpm install onnx-runtime`
```

O erro também lista todos os caminhos procurados e o motivo da última falha. `std.tokenize` não precisa de
biblioteca: tokenizers é puro Rust e fica no núcleo, então funciona no binário normal mesmo antes de instalar
qualquer coisa.

A pasta `<target>` é a triple de destino Rust do seu binário (por exemplo `aarch64-unknown-linux-gnu`), e
`<version>` é a versão minor do ONNX Runtime para a qual `ort` foi compilado (`1.32.0` neste release); uma versão
instalada diferente ainda é tentada, e `ort` confere a versão da própria biblioteca antes de aceitá-la.

### A build estática transitória

> **Obsoleto:** a build separada `telvax-onnx` é um recurso transitório. Permanece por um release e depois será
> removida. Mude para o binário normal mais `tvpm install onnx-runtime`: isso evita a antiga vinculação estática,
> com os seus problemas de compatibilidade de glibc e libstdc++, e baixa o runtime apenas para as plataformas que
> o usam. A imagem `ghcr.io/telvax/telvax:<version>-onnx` permanece durante a transição.

Até `telvax-onnx` ser removido, a feature Cargo `onnx` ainda vincula o ONNX Runtime ao binário em tempo de build.
Compile-a com o recurso dinâmico desligado para que os dois não conflitem:

```sh
cargo build -p telvax_cli --no-default-features --features live,tables,onnx
```

Os artefatos `telvax-onnx-*` do release e a imagem `ghcr.io/telvax/telvax:<version>-onnx` ainda vêm dessa build;
eles estão obsoletos. Programas novos devem usar o binário normal mais `tvpm install onnx-runtime`. Imagens Docker
recebem o recurso por um build arg, e o Colab instala o binário normal e depois executa `tvpm install onnx-runtime`.

No Windows, o arquivo estático contém `telvax.exe` e `tvpm.exe`. As builds x86-64 exigem uma CPU com o conjunto de instruções [x86-64-v3](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels) (Haswell/Excavator ou mais recente): essa é a base dos binários pré-compilados do ONNX Runtime usados por `ort`.

Macs Intel não estão no release: `ort` removeu sua biblioteca pré-compilada `x86_64-apple-darwin` na versão 2.0.0-rc.11 e ainda não tem uma na rc.15. Com o binário normal, forneça a sua própria dylib Intel do ONNX Runtime e aponte `TELVAX_CAP_PATH` para ela; a build estática acima não é mais necessária para isso:

```sh
TELVAX_CAP_PATH=/path/to/libonnxruntime.dylib telvax run app.tvx main
```

## Exportar um modelo

```sh
pip install "optimum[onnxruntime]" transformers sentencepiece torch
optimum-cli export onnx --model Helsinki-NLP/opus-mt-en-es --task text2text-generation-with-past models/en-es
optimum-cli export onnx --model dslim/distilbert-NER --task token-classification models/ner
```

Isso é feito uma vez, em Python, para criar os arquivos; depois disso, nada de Python é executado.

## Paridade do pré-processamento de imagens com Python

Um pipeline de imagens migrado costuma pré-processar com Pillow ou `tf.image` antes de alimentar um modelo ONNX. `std.image`
produz o mesmo tensor que `tf.image.resize` com o seu `antialias=False` padrão, e o seu `normalize` usa a mesma
aritmética. A tabela abaixo é a comparação medida no benchmark de frutas do Kaggle (fontes JPEG/PNG reais de
200x200 e não quadradas redimensionadas para 160x160, média/desvio do ImageNet, `f32` NHWC); as diferenças são as
maiores variações absolutas por pixel observadas em 12 imagens, em níveis de 8 bits salvo indicação.

| Etapa | Telvax | Referência em Python | Diferença medida |
|---|---|---|---|
| decode | `f32` RGB, byte/255 | Pillow `convert("RGB")`, `np.asarray / 255` | exata para PNG; nível do decoder JPEG (alguns /255) |
| `normalize` | `(t - mean) / std` em `f64`, uma conversão para `f32` | o mesmo em `float32` | um ulp de `f32`: 2,4e-7 em unidades normalizadas |
| `resize`, ampliação | bilinear centrado em `f64`, uma conversão | Pillow BILINEAR | no máximo 1/255 (Pillow arredonda a saída para 8 bits) |
| `resize`, redução | bilinear centrado em `f64`, uma conversão | Pillow BILINEAR | até ~80/255 nas imagens de frutas |

A última linha explica a pequena diferença de acurácia entre os dois pipelines de classificação de frutas.
`std.image.resize` corresponde a `tf.image.resize(..., method="bilinear", antialias=False)` com diferença de
0,0025/255 (arredondamento puro de `f32`), enquanto o BILINEAR do Pillow **amplia o filtro pelo fator de redução
ao diminuir**, ou seja, faz antialiasing: a saída do Pillow corresponde a
`tf.image.resize(..., antialias=True)` com diferença de 1/255. Assim, Telvax e a baseline do Pillow usam dois
reamostradores diferentes, porém igualmente válidos, e a diferença na redução propaga pelo backbone congelado e
pelo cabeçalho ajustado até uma pequena diferença de acurácia. A ordem dos canais (RGB, NHWC) e o `normalize`
não são a causa.

Para alinhar os números entre os dois pipelines:

* Para reproduzir o Telvax em Python, redimensione com
  `tf.image.resize(x, (160, 160), method="bilinear", antialias=False)`. Normalize em `float32`; a diferença de
  um ulp em `normalize` é desprezível.
* Para reproduzir uma baseline de Pillow no Telvax, redimensione com Pillow no lado Python antes de exportar as
  imagens e trate os pixels resultantes como o fixture. O kernel `resize` em si é determinístico: um tensor 4x4
  cujos valores achatados por canal são `j/48` redimensionado para 2x2 dá
  `[[0.15625, 0.177083, 0.197917], [0.28125, 0.302083, 0.322917]], [[0.65625, 0.677083, 0.697917], [0.78125,
  0.802083, 0.822917]]`; um teste de regressão em `runtime/tests/image.rs` confere esse tensor, e
  [`docs/guide/images.md`](https://github.com/telvax/telvax/blob/main/docs/guide/images.md) documenta a convenção
  de interpolação.

## `std.onnx` e `std.tokenize`

```telvax
from std.onnx import OnnxModel

fn main() -> Result[Text, Text]:
    let model = std.onnx.load("models/classifier.onnx")?
    std.io.println(std.json.stringify(model.inputs()))    # [["input", "float32", [1, 16, 96]]]
    let x = std.onnx.floats(values, [1, 16, 96])
    let out = model.run({"input": x})?
    Ok(f"{out["scores"].floats()}")
```

* `std.onnx.load(path)` dá um modelo; `inputs()` e `outputs()` listam cada nome, tipo de elemento e formato.
* `model.run({name: value})` dá as saídas por nome. Um valor é um `OnnxValue`, um tensor mantido como o ONNX Runtime o mantém, então uma saída pode voltar como entrada (o cache de chave-valor de um decodificador) sem passar por listas do Telvax. `std.onnx.ints` e `std.onnx.floats` criam um a partir de uma lista e um formato; `std.onnx.from_tensor(t)` embute um `Tensor` `f32` sem copiar o seu buffer; `floats()`, `ints()` e `shape()` leem um.
* Para várias imagens, `std.tensor.stack(images)` monta um tensor de lote e `model.run_batch(t, chunk?)` o classifica em chamadas ao ONNX Runtime de `chunk` linhas, devolvendo a primeira saída com uma linha por imagem na ordem da lista. Omitir `chunk` escolhe um a partir do formato do tensor (cerca de 16 MB de entrada por chamada, limitado a 32–128 linhas); `0` significa uma única chamada sobre o lote inteiro. Menos chamadas economizam despacho, mas custam mais para empilhar e dividir, então 32–128 é a faixa inicial para ajustar: na divisão de frutas do Kaggle uma única chamada sobre 5000 imagens foi 2x mais lenta que lotes de 64 (#581). `out.rows(width)` divide o buffer contíguo `f32` em linhas de features nativamente, sem um laço de `floats()` + `slice` no interpretador (#580).
* `top_k` e `take_rows` rodam nativamente sobre um valor: os melhores tokens em um vocabulário de 60.000 a cada passo de uma busca por beam e a reordenação dos beams.
* `std.tokenize.load("tokenizer.json")` lê o arquivo que os modelos do Hugging Face incluem; `std.tokenize.sentencepiece(model, vocab)` lê um modelo SentencePiece, como os MarianMT têm. `encode(text)` dá os `ids()`, `tokens()`, `offsets()` e `words()`, e `decode(ids)` transforma ids em texto.

## Tensores residentes no dispositivo e os kernels próprios do Telvax

`std.onnx` executa um modelo inteiro por um provider (RFC 0038). Para aritmética escrita no próprio Telvax, um tensor
também pode permanecer na GPU de uma operação para a seguinte. Isso exige um build com a feature `gpu`
(`wgpu`: Vulkan no Linux e Windows, Metal no macOS, DirectX onde disponível):

```telvax
fn forward(a: Tensor[f32, 4, 4], b: Tensor[f32, 4, 4]) -> Tensor[f32, 4, 4]:
    let x = std.tensor.to_device(a)          # a única cópia host-para-dispositivo
    let y = std.tensor.to_device(b)
    std.tensor.matmul(std.tensor.scale(std.tensor.add(x, y), 0.5), y)
```

`to_device` dá um tensor cujos elementos vivem em um buffer de dispositivo. O valor nativo registra o seu formato,
o dispositivo que possui o buffer e um endereço de dispositivo (um handle opaco para um buffer alocado pelo Telvax,
ou um ponteiro CUDA/DLPack real para um adotado). Clonar compartilha o buffer. Os kernels abaixo mantêm operandos
e resultados nesse buffer; uma expressão encadeada mantém os seus intermediários lá também:

| Operação | Kernel |
|---|---|
| `std.tensor.add`, `std.tensor.mul` | um `f32` por elemento de saída, elemento a elemento |
| `std.tensor.scale` | cada elemento multiplicado por um escalar |
| `std.tensor.matmul` | `[M, K] x [K, N]` (ou `[K]`) em ordem de linhas, produto `f32` em blocos |
| `std.tensor.sub`, `div`, `relu`, `sigmoid`, `softmax` | também disponíveis em buffers de dispositivo |

O interpretador sobre buffers de host é a referência de correção: para a mesma semente, o resultado no dispositivo
concorda com ele dentro da tolerância de precisão simples (o caminho de CPU acumula em `f64`, os kernels de
dispositivo em `f32`). Execute os testes com `cargo test -p telvax_runtime --features gpu --test device_tensor`.

### Regras de cópia para o dispositivo

* **`to_device` e `to_host` são as únicas transferências.** Um kernel nunca copia um operando ou intermediário
  pelo host. `telvax build --emit device` imprime os kernels e transferências de que um programa precisa, e nomeia
  a chamada de `std.tensor` que tornou uma função não suportada.
* **Nenhuma cópia implícita para outra API.** Um tensor de dispositivo é um objeto nativo, não um `Tensor` de
  host. Passe-o a um modelo, uma tabela ou JSON somente depois de `std.tensor.to_host(t)`, que é a única cópia
  explícita de dispositivo para host. `std.onnx.from_tensor` embute um tensor `f32` de host sem copiar; ele não
  adota um tensor de dispositivo.
* **Ponteiros estrangeiros são transportados, não alterados.** A ponte com Python adota buffers
  `__cuda_array_interface__` e cápsulas CUDA DLPack como tensores nativos de dispositivo: o ponteiro, o ordinal
  do dispositivo e o formato sobrevivem a uma ida e volta por um programa Telvax sem mudança (testes de igualdade
  de ponteiro cobrem cápsulas de host do NumPy, PyTorch e JAX e um tensor CUDA real do PyTorch). O Telvax não
  executa kernels sobre um buffer que não alocou e não o copia silenciosamente para o host: faça o upload
  explicitamente com `telvax.to_device` primeiro. Um buffer wgpu gerenciado pelo Telvax tem um handle opaco, não
  um endereço CUDA, então os seus `__cuda_array_interface__` e `__dlpack__` são recusados, em vez de entregar a
  um framework um ponteiro inutilizável. Executar kernels diretamente sobre um buffer CUDA alocado pelo driver
  exige um launcher CUDA no host, que esta mudança não acrescenta; os kernels wgpu Vulkan/DX12 são o caminho de
  dispositivo no Windows. Esta é a mesma regra de não copiar silenciosamente que as importações DLPack de CPU já
  seguem.
* **Vulkan cobre NVIDIA e AMD.** No Windows e no Linux, o backend Vulkan do wgpu executa os kernels nas GPUs dos
  dois fabricantes. `cuda_array_interface` é só da NVIDIA; a interoperabilidade com AMD passa por DLPack ou
  Vulkan. Não há caminho de kernel ROCm até que uma GPU AMD e uma distribuição suportadas sejam escolhidas (a
  Radeon RX 5600 XT / gfx1010 está fora da lista suportada do MIGraphX). Os providers de modelos da RFC 0038
  permanecem em `std.onnx`: esta seção é sobre os kernels próprios de tensor do Telvax, não sobre inferência de
  modelos.

### Comparação com `std.onnx`

`std.onnx` é um caminho separado: executa um modelo exportado inteiro pelos execution providers do ONNX Runtime
(`cpu`, `cuda`, `tensorrt`, `directml`, `coreml`, RFC 0038), enquanto estes são os kernels próprios de tensor `f32`
do Telvax. Para compará-los sobre os mesmos dados, exporte um modelo pequeno cuja única entrada `x` `[256, 256]`
`f32` produz `MatMul(x, x)`:

```sh
python -c "import onnx; from onnx import helper, TensorProto; x=helper.make_tensor_value_info('x',TensorProto.FLOAT,[256,256]); y=helper.make_tensor_value_info('y',TensorProto.FLOAT,[256,256]); g=helper.make_graph([helper.make_node('MatMul',['x','x'],['y'])],'mm',[x],[y]); m=helper.make_model(g,opset_imports=[helper.make_opsetid('',17)]); onnx.save(m,'mm.onnx')"
tvpm install onnx-runtime
TELVAX_ONNX_MODEL=mm.onnx TELVAX_CAP_PATH=/path/to/libonnxruntime.so.1.32.0 \
  cargo run -p telvax_bench --features gpu --bin device_kernels --release
```

O benchmark imprime o interpretador, o caminho de kernels de dispositivo e `std.onnx` sobre o mesmo lote com
semente fixa, com a maior diferença absoluta contra `std.onnx`. `TELVAX_ONNX_PROVIDER=cuda` exige
`tvpm install onnx-runtime-cuda` e uma GPU NVIDIA; no Windows o provider pode ser `directml`. Um tensor
PyTorch/CUDA pode ser entregue aos kernels de dispositivo sem cópia pelo host por meio de
`telvax.from_dlpack` e de um programa que devolva a sua entrada sem alteração (ida e volta com igualdade de
ponteiro), ou carregado uma vez com `telvax.to_device` para fazer aritmética.

`telvax build --emit ptx` (com LLVM) emite os kernels PTX equivalentes para a API do driver CUDA e informa toda
operação de `std.tensor` para a qual não tem kernel. O backend nativo de CPU não pode possuir um buffer de
dispositivo, então uma função que usa `to_device`/`to_host` relata esse constructo como não suportado e permanece
no caminho do interpretador; veja [`docs/design/open-issues.md`](https://github.com/telvax/telvax/blob/main/docs/design/open-issues.md).

## Os pacotes

| Pacote | O que faz | Verificado contra |
|---|---|---|
| [`marian`](https://github.com/telvax/marian) | `load(dir)` e `translate(translator, text)` para os modelos `opus-mt`, com a busca por beam de `generate` | `transformers`: 50 de 50 frases idênticas, de inglês para espanhol |
| [`ner`](https://github.com/telvax/ner) | `load(dir, rename)` e `entities(recognizer, text)`, a agregação `simple` do pipeline de classificação de tokens | `transformers`: os mesmos trechos, rótulos e pontuações (quatro casas decimais) |

Os dois leem uma pasta escrita por `optimum-cli export onnx`, não baixam nada e são feitos apenas pela biblioteca padrão do Telvax. São os que as portas de `model-multilingual-translator` e `personal-data-pseudonymizer` usam.

## Desempenho

Medido de ponta a ponta em 2 núcleos, mediana de 5 execuções, com o carregamento do modelo incluído, em comparação com o mesmo programa em Python (`transformers` sobre PyTorch, CPU):

| Programa | Python | Telvax |
|---|---|---|
| Traduzir 50 frases, de inglês para espanhol | 29,8 s | 14,1 s |
| Pseudonimizar um texto (um modelo BERT para nomes e lugares) | 5,21 s | 0,68 s |

Os números dependem da máquina e do modelo; os scripts estão em `benchmarks/ports/` do repositório.

## Checkpointing de gradientes (rematerialização de ativações)

`std.autograd.checkpoint(tape, segment)` vincula um segmento de uma etapa de treino a uma fita local temporária:
apenas os tensores que o segmento lê de fora (as suas entradas capturadas) e a closure do segmento ficam
armazenados no grafo externo. Durante `backward`, o segmento é executado de novo em uma fita local nova, os seus
adjuntos são propagados ali, e a fita local é descartada antes de continuar a travessia reversa. Os gradientes são
bit a bit idênticos ao caminho sem checkpoint, porque os mesmos kernels e adjuntos rodam na mesma ordem;
`no_grad` e `freeze` se compõem com isso.

A troca é memória de ativações por tempo de recomputação. Em um fixture de CPU de 4 blocos `[4 -> 4]`
(`autograd::tests::checkpoint_reduces_retained_activations_with_bit_parity`, 2 vCPU aarch64, build debug, melhor
de 3):

| Gravação | Nós do grafo | Bytes de ativação retidos | Forward + backward |
|---|---:|---:|---:|
| simples | 14 | 3688 | 736 us |
| os 4 blocos com checkpoint | 9 | 2408 (-35%) | 1056 us (+43%) |

A economia cresce com o número de blocos com checkpoint e com o tamanho das ativações de cada bloco, porque os
resultados intermediários nunca ficam retidos na fita externa; o custo é uma passada extra de forward sobre cada
segmento com checkpoint durante `backward`. Para um decodificador real com sequências longas, faça checkpoint de
blocos alternados do transformer em vez de todas as camadas lineares, para equilibrar VRAM e tempo de etapa.

A redução de pico de VRAM em um decodificador de GPU e o lowering nativo para MLIR de segmentos com checkpoint
ainda não foram medidos: autograd residente no dispositivo está postergado para RFC 0049 / #622, e o backend
nativo ainda diagnostica chamadas de `std.autograd` / `std.optim` como não suportadas. Veja
[`docs/design/status.md`](https://github.com/telvax/telvax/blob/main/docs/design/status.md).
