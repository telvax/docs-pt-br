<a id="the-transitional-static-build"></a>

> Traduzido de [telvax/telvax@a8d67dd](https://github.com/telvax/telvax/commit/a8d67ddec0cf22a982a658a00e3e4b5bbb1198b3) (`docs/guide/models.md`).

# Como rodar modelos pré-treinados (ONNX)

O Telvax executa um modelo exportado para o formato [ONNX](https://onnx.ai) com `std.onnx` e transforma texto nos ids que o modelo lê com `std.tokenize`. Um modelo treinado com PyTorch ou Hugging Face Transformers é exportado uma vez, com o Optimum, e depois não precisa mais de Python: o programa, o modelo e um arquivo de tokenizer são tudo o que é necessário. Tradução (MarianMT) e entidades nomeadas (BERT, DistilBERT) são pacotes escritos em Telvax sobre esses dois módulos.

## A build

`std.onnx` e `std.tokenize` vinculam o ONNX Runtime ao binário, então as builds padrão e `lite` deixam esses módulos de fora: nelas, toda função dos dois módulos é um erro que diz isso. Eles estão na build `telvax-onnx`, que roda na CPU. Cada release a traz para Linux (x86_64 e arm64), macOS (Apple silicon) e Windows (x86_64), como `telvax-onnx-<target>.tar.gz` com seu `.sha256`, e como a imagem `ghcr.io/telvax/telvax:<version>-onnx` (ou `latest-onnx`):

```sh
# the release assets: telvax-onnx-x86_64-unknown-linux-gnu, telvax-onnx-aarch64-unknown-linux-gnu,
# telvax-onnx-aarch64-apple-darwin, telvax-onnx-x86_64-pc-windows-msvc
curl -fsSLO https://github.com/telvax/telvax/releases/latest/download/telvax-onnx-x86_64-unknown-linux-gnu.tar.gz
tar -xzf telvax-onnx-x86_64-unknown-linux-gnu.tar.gz        # telvax and tvpm

docker run --rm ghcr.io/telvax/telvax:latest-onnx --version
```

No Windows, o arquivo contém `telvax.exe` e `tvpm.exe`. As builds x86-64 exigem uma CPU com o conjunto de instruções [x86-64-v3](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels) (Haswell/Excavator ou mais recente): essa é a base dos binários pré-compilados do ONNX Runtime usados por `ort`.

Macs Intel não estão no release: `ort` removeu sua biblioteca pré-compilada `x86_64-apple-darwin` na versão 2.0.0-rc.11 e ainda não tem uma na rc.15. Em um Mac Intel, compile a partir do código-fonte com a feature `onnx` (ou forneça sua própria dylib Intel do ONNX Runtime e use o modo `load-dynamic` do ort):

```sh
cargo install telvax_cli --features onnx
```

## Exportar um modelo

```sh
pip install "optimum[onnxruntime]" transformers sentencepiece torch
optimum-cli export onnx --model Helsinki-NLP/opus-mt-en-es --task text2text-generation-with-past models/en-es
optimum-cli export onnx --model dslim/distilbert-NER --task token-classification models/ner
```

Isso é feito uma vez, em Python, para criar os arquivos; depois disso, nada de Python é executado.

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
* `model.run({name: value})` dá as saídas por nome. Um valor é um `OnnxValue`, um tensor mantido como o ONNX Runtime o mantém, então uma saída pode voltar como entrada (o cache de chave-valor de um decodificador) sem passar por listas do Telvax. `std.onnx.ints` e `std.onnx.floats` criam um a partir de uma lista e um formato; `floats()`, `ints()` e `shape()` leem um.
* `top_k` e `take_rows` rodam nativamente sobre um valor: os melhores tokens em um vocabulário de 60.000 a cada passo de uma busca por beam e a reordenação dos beams.
* `std.tokenize.load("tokenizer.json")` lê o arquivo que os modelos do Hugging Face incluem; `std.tokenize.sentencepiece(model, vocab)` lê um modelo SentencePiece, como os MarianMT têm. `encode(text)` dá os `ids()`, `tokens()`, `offsets()` e `words()`, e `decode(ids)` transforma ids em texto.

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
