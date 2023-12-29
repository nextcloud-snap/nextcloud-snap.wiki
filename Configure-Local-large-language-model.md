# Local large language model, setup AI in Nextcloud snap

### 1. In Nextcloud apps install Local Large language model
### 2. On host install one or all of the following machine learning models;

gpt4all-falcon

    sudo nextcloud.occ llm:download-model gpt4all-falcon

leo hassiani

    sudo nextcloud.occ llm:download-model leo-hessianai

llama-2

    sudo nextcloud.occ llm:download-model llama-2


### 3. In Nextcloud open Administrative settings and go to section Local Large language model. You should see status green.

![grafik](https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/38ca49d4-37a9-451c-ac0e-faab01002cd1)

### 4. In Nextcloud open Administration settings and go to section Artificial intelligence and select Local Large language model for all available entries.

![grafik](https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/3232c2ab-2fd5-4866-a8c7-a1ec3be70eba)



