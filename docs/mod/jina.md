---
url: /mod/jina.md
---
# x jina

CLI for jina.ai, providing functions to get website content, generate vector data, etc.


::: tip
- Get jina api key: https://jina.ai/embeddings/#apiform
- Interactive env use `x jina init` to initialize configuration. The configure will be saved locally.
- Run command `x jina --cfg apikey=<apikey>` to add access apikey.
:::


## Examples

Retrieve the content of the x-cmd website, returned in Markdown format; this is the short for 'x jina reader https://x-cmd.com'

```sh
x jina https://x-cmd.com
```

Retrieve the content of the x-cmd website, returned in HTML format

```sh
x jina reader --html https://x-cmd.com
```

List all embed model

```sh
x jina embed model ls
```

Generating vector data for the string 'how are you'

```sh
x jina embed generate how are you
```

Generating vector data for the string 'license file'

```sh
x jina embed generate --file ./license
```

Generating vector data for the string "how are you" through streaming

```sh
echo how are you | x jina embed generate -
```

Split the LICENSE file using the '\n' delimiter and find the top three sentences with the highest similarity to the vector representation of 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Find out which file, between file a and file b, has the highest similarity to the content of 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

List all reranker model

```sh
x jina reranker model ls
```
## Introduction

Based on the interface of jina.ai company, the Jina module mainly provides the following functionalities:


- Web Reader
- Text Embedding
- Information rerank



## Key Features

Through the Reader functionality of the Jina module, we empower large AI models with the ability to conveniently and in real-time retrieve website content.

Whether it's local models like llmf and ollama, or cloud-based models like ChatGPT, Kimi, and Gemini, they can all retrieve website content and process it in real-time.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina init](/mod/jina/init.md) | Initialize the configuration using interactive mode |
| [x jina --cfg](/mod/jina/--cfg.md) | Manage config item like apikey, etc |
| [x jina embedding](/mod/jina/embedding.md) | Representing the meaning of text using vectors |
| [x jina reranker](/mod/jina/reranker.md) | Generate reranker data |
| [x jina reader](/mod/jina/reader.md) | Get website data |
| [x jina search](/mod/jina/search.md) | Search the query from the web and return the top five results |
