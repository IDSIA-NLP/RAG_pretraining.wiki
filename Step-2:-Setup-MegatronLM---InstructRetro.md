
- [Setup MegatronLM InstructRetro](#setup-megatronlm-instructretro)
  - [File transfer and File Structure setup](#file-transfer-and-file-structure-setup)
    - [Preconfigured File Structure](#preconfigured-file-structure)
    - [Download Commands](#download-commands)
  - [Wikidata Download and Extraction](#wikidata-download-and-extraction)
    - [Installation](#installation)
    - [Handling Multiple Output Files](#handling-multiple-output-files)
  - [Prepare your retrieval text corpus](#prepare-your-retrieval-text-corpus)
  - [...](#)

## File transfer and File Structure setup

On TODI, we have a preconfigured and complex file structure. Follow the steps below to set it up correctly.

Use the `srun --environment instruct-retro --pty bash` to do the processing described below.

<div style="border:2px solid red; padding:10px; color:red; border-radius:10px; background-color:lightgray;">
Execute the processing described below within srun:

`srun --environment instruct-retro --pty bash`
</div>

### Preconfigured File Structure

1. **Download the Megatron InstructRetro Repository:**
   - Clone the repository into the `/shared/folder/dir` directory.
     ```sh
     git clone https://github.com/coree/Megatron-LM /shared/folder/dir
     ```

> TODO FOR ME: Change `https://github.com/coree/Megatron-LM` to `https://github.com/IDSIA-NLP/Megatron-LM`

2. **Download Data:**
   - Download the data into the `Megatron-LM/data/dir/` directory.
   - Create a symbolic link called `data` in the Megatron root directory pointing to this data directory.
     ```sh
     ln -s Megatron-LM/data/dir/ /shared/folder/dir/data
     ```

3. **Data Needed for Preprocessing:**
   - Download the necessary Megatron core models for data preprocessing and other tasks.

### Download Commands

- **BERT Uncased:**
  ```sh
  wget --content-disposition https://api.ngc.nvidia.com/v2/models/nvidia/megatron_bert_345m/versions/v0.1_uncased/zip -O megatron_bert_345m_v0.1_uncased.zip
  ```

- **BERT Cased:**
  ```sh
  wget --content-disposition https://api.ngc.nvidia.com/v2/models/nvidia/megatron_bert_345m/versions/v0.1_cased/zip -O megatron_bert_345m_v0.1_cased.zip
  ```
- **GPT:**
  ```sh
  wget --content-disposition https://api.ngc.nvidia.com/v2/models/nvidia/megatron_lm_345m/versions/v0.0/zip -O megatron_lm_345m_v0.0.zip
  ```

- **Vocabulary Files and Merge:**
  - Uncased vocab file:
    ```sh
    wget https://s3.amazonaws.com/models.huggingface.co/bert/bert-large-uncased-vocab.txt
    ```
  - Cased vocab file:
    ```sh
    wget https://s3.amazonaws.com/models.huggingface.co/bert/bert-large-cased-vocab.txt
    ```
  - GPT vocab and merge
    ```sh
    wget https://s3.amazonaws.com/models.huggingface.co/bert/gpt2-vocab.json
    wget https://s3.amazonaws.com/models.huggingface.co/bert/gpt2-merges.txt
    ``` 
Save the unzipped checkpoints in the `Megatron-LM/data/models` directory. Move the vocabulary files to the corresponding model checkpoint folders (e.g., `mv bert-large-cased-vocab.txt Megatron-LM/data/models/megatron_bert_345m_v0.1_cased/`).

> TODO FOR ME: Optionally, you may provide a script to automate the download process for these files.



## Wikidata Download and Extraction

### Installation

1. Download the wikidata into the `data` folder:
   ```sh
   wget https://dumps.wikimedia.org/enwiki/latest/enwiki-latest-pages-articles.xml.bz2
   ```

2. Install the [WikiExtractor](https://github.com/attardi/wikiextractor):
   ```sh
   pip install wikiextractor
   ```

3. Extract the Wiki data:
  Use the script from within the `data` folder.
   ```sh
   python -m wikiextractor.WikiExtractor enwiki-latest-pages-articles.xml.bz2 --json
   ```

### Handling Multiple Output Files

After running the WikiExtractor script, you will end up with multiple files. This issue is discussed in detail [here](https://github.com/NVIDIA/Megatron-LM/issues/117). The script provided in the issue is stored at `Megatron-LM/tools/retro/merge_wiki_data.sh`.

To merge these files, use the provided script:

1. Open the script located at `Megatron-LM/tools/retro/merge_wiki_data.sh`.
2. Set the `WIKI_DIR` and `OUTDIR` variables in the script to your desired directories.
3. Run the script:
   ```sh
   bash merge_wiki_data.sh
   ```

## Prepare your retrieval text corpus 

### Step 1: Prepare your retrieval text corpus
(This step is also described in [build_db.md](https://github.com/coree/Megatron-LM/blob/inst_retro/tools/retro/build_db.md#step-1-prepare-your-retrieval-text-corpus) and in the [data-preprocessing section in the README.md](https://github.com/coree/Megatron-LM/blob/inst_retro/README.md#data-preprocessing), we need to transform the single wiki `.json` dataset into the mmap format.)

1. We have already created a shell script for running the data preprocessing located at `Megatron-LM/run_wiki_preprocess_data_bert.sh`:
    ```sh
    python tools/preprocess_data.py \
           --input data/enwiki-latest-single-file/wiki_all.json \
           --output-prefix data/enwiki-latest-single-file/my-bert \
           --vocab-file data/models/megatron_bert_345m_v0.1_uncased/bert-large-uncased-vocab.txt \
           --tokenizer-type BertWordPieceLowerCase \
           --workers 56 \
           --split-sentences
    ```

2. Ensure that the necessary files (`wiki_all.json` and `bert-large-uncased-vocab.txt`) are in place.

3. Run the preprocessing script:
    ```sh
    bash run_wiki_preprocess_data_bert.sh
    ```

This should create the two files `Megatron-LM/data/enwiki-latest-single-file/my-bert_text_sentence.bin` and `Megatron-LM/data/enwiki-latest-single-file/my-bert_text_sentence.idx` .

### Step 2: Build retrieval chunk database
In the [build_db.md](https://github.com/coree/Megatron-LM/blob/inst_retro/tools/retro/build_db.md#step-1-prepare-your-retrieval-text-corpus) is not mentioned that you need for this step the args.json file and where to find the GPT Tokenizer Model.
 - **args.json** a sample of `args.json` file is mentioned in the [Retro README Step 5](https://github.com/coree/Megatron-LM/tree/inst_retro/tools/retro#step-5-downstream-task-evaluation) and provided [here]. Save it in the `<retro-workdir>` folder.  
- **GPT Tokenizer Model** in this sample `args.json` retro the parameter of the GPT Tokenizer Model has the name of model which can be found in `retro-8b-instruct-4k` described in [Retro README Checkpoints](https://github.com/coree/Megatron-LM/tree/inst_retro/tools/retro#checkpoints) and can be downloaded via NGC. We store the model in the `Megatron-LM/data/models` folder. To download use the following command: 
```sh
wget --content-disposition https://api.ngc.nvidia.com/v2/models/nvidia/retro-8b-instruct-4k/versions/1.0/zip -O retro-8b-instruct-4k_1.0.zip
```
After that follow the original instruction as below and use the partially the sample from this [issue](https://github.com/NVIDIA/Megatron-LM/issues/699) to set up the `tools/retro/examples/preprocess_data.sh` script and include all the values from arguments in the script to args.json file. (The arguments have same name only replace the "-" with "_").

- Orignial instruction:
>This *database* (stored as a 2-D array, NOT a relational database) consists of a list of chunks (traditionally length 64) >extracted from the original GPT token dataset. This is simply a consecutive, non-overlapping chunking of the token dataset. >Chunking only takes place within a document, and therefore the final chunk of each document has length: 1 <= chunk_length <= >max_chunk_length.
>
>We discard chunks that would convert to an empty Bert sequence (rare case, happens ~1/100,000 chunks in our case), since we use >Bert embeddings for building our index. Thus, the total number of chunks in the database will be slightly less than a naive >calculation.
>
>Take the Wikipedia corpus as an example to build the retrieval chunk database:
>
>Prepare the following arguments and update our templates in [tools/retro/examples/preprocess_data.sh](examples/>preprocess_data.sh):
>- `--retro-workdir`: The directory in which the preprocessing pipeline saves its datasets and configuration files. 
>  **This argument should remain consistent for a full pass through the pipeline, and for pretraining.**
>- `--data-path`: text corpus path to build retrieval database. In the case of Wikipedia corpus, it could be
>```bash
>WIK="${DATA_HOME}/Wikipedia_shuf_text_document"
>
>DATA_BLEND=" \
>  1 ${WIK} \
>"
>```
>- `--load`: bert path to load bert embedder
>- `--vocab-file` and `--retro-bert-vocab-file`: bert vocab file
>- `--retro-gpt-tokenizer-model`: gpt tokenizer model file
>
>Then launch the script:
>```bash
>bash tools/retro/examples/preprocess_data.sh db-build
>```
>
>After the `db-build` is finished, the output includes:
>- The launching args will be saved in your `<retro-workdir>/args.json` for the following steps. 
>- The retrieval chunk database will be saved in your `<retro-workdir>/db/` with your dataset information in `<retro-workdir>/db/indexed_dataset_infos.json`.   


Most important parameters to set in the `preprocess_data.sh` file:

``` sh
REPO_DIR="/users/[USERNAME]/workspace/Megatron-LM"
RETRO_WORKDIR="/users/[USERNAME]/workspace/Megatron-LM/data/retro-workdir"

WIK="/users/[USERNAME]/workspace/Megatron-LM/data/enwiki-latest-single-file/bert-uncased/bert-uncased_text_sentence"

BERT_EMB_CKPT="/users/[USERNAME]/workspace/Megatron-LM/data/models/megatron_bert_345m_v0.1_uncased"
BERT_EMB_VOCAB="/users/[USERNAME]/workspace/Megatron-LM/data/models/megatron_bert_345m_v0.1_uncased/bert-large-uncased-vocab.txt"

GPT_VOCAB="/users/[USERNAME]/workspace/Megatron-LM/data/models/megatron_lm_345m_v0.0/gpt2-vocab.json"
GPT_MERGE="/users/[USERNAME]/workspace/Megatron-LM/data/models/megatron_lm_345m_v0.0/gpt2-merges.txt"

GPT_TOKENIZER_MODEL="/users/[USERNAME]/workspace/Megatron-LM/data/models/retro-8b-instruct-4k_1.0/mt_nlg_plus_multilingual_ja_zh_the_stack_frac_015_256k.model"
```