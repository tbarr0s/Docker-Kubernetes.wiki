**Comandos para trabalhar com Imagens Docker**

`docker image ls `
(Lista todas as imagens da sua máquina)

`docker image rm <NOME_IMAGEM> `
(Remove uma Imagem)

`docker image prune `
(Remove imagens não utilizadas)

`docker build -t <NOME_IMAGEM> -f <PATH_DO_ARQUIVO> PATH`
(Baixa a imagem para a máquina local)

`docker tag <NOME_IMAGEM> <NOVO_NOME_IMAGEM>` 
(Altera a tag de uma imagem)

**Docker Registry**

`docker pull <NOME_IMAGEM>`
(Baixa a imagem para a máquina local)

`docker push <NOME_IMAGEM>`
(Envia uma imagem local para o registry)

`docker login`
(Autentica no registry)

`docker logout`
(Sai do registry)
 

**Opções de Uso no Dockerfile**

`FROM` 
(Inicializa o build de uma imagem a partir de uma imagem base)

`RUN` 
(Executa um comando)

`LABEL` 
(Adiciona metadados a imagem)

`CMD` 
(Define o comando e/ou os parâmetros padrão)

`EXPOSE` 
(Define que contêiner precisa expor a porta em questão)

`ENV` 
(Define variáveis de ambiente)

`ADD` 
(Copia arquivos ou diretórios ou arquivos remotos e adiciona ao sistema de arquivos da imagem)

`COPY` 
(Copia arquivos ou diretórios e adiciona ao sistema de arquivos da imagem)

`ENTRYPOINT` 
(Ajuda você a configurar um contêiner que executa como um executável)

`VOLUME` 
(Define volumes que devem ser definidos)

`WORKDIR` 
(Define o seu diretório corrente)