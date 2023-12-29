# Local large language model, setup AI in Nextcloud snap

### 1. Install Local Large language model in Nextcloud snap

In Nextcloud apps install the `Local Large language model` app

### 2. Install machine learning model on host

On **host** install one or all of the following machine learning models;

**gpt4all-falcon**

    sudo nextcloud.occ llm:download-model gpt4all-falcon

**leo hassiani**

    sudo nextcloud.occ llm:download-model leo-hessianai

**llama-2**

    sudo nextcloud.occ llm:download-model llama-2


### 3. Administrative settings

In Nextcloud open Administrative settings and go to section Local Large language model. 

You should see status green.

![grafik](https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/66d8c425-47c6-46a2-bf8f-0fad966bc2c3)

### 4. Artificial intelligence settings

In Nextcloud open Administration settings and go to section Artificial intelligence and select Local Large language model for all available entries.

![grafik](https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/3232c2ab-2fd5-4866-a8c7-a1ec3be70eba)



