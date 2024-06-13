![Class Diagram](https://github.com/Se77ings/AgendaTelefonica/assets/129302174/01559ae9-0f69-4b52-906a-df3e0bf0807a)

# 1 - Contato
|Campo | ID|
| ------- | ---------- |
| Tipo de Dado| Int (Inteiro)|
| Descrição | Representa um identificador único para cada contato no sistema.|

| Campo | Nome|
| ------| -------|
|Tipo de Dado| String (Cadeia de Caracteres)|
|Descrição | Representa o nome do contato.|

| Campo | NumeroTelefone|
| ------| -------|
|Tipo de Dado| String (Cadeia de Caracteres)|
|Descrição | Armazena o número de telefone do contato.|

| Campo | Grupo|
| ------| -------|
|Tipo de Dado| String (Cadeia de Caracteres)|
|Descrição | Representa o grupo ao qual o contato pertence.|

| Campo | Anotacoes|
| ------| -------|
|Tipo de Dado| String (Cadeia de Caracteres)|
|Descrição | Armazena anotações adicionais sobre o contato.|

| Campo | Endereco|
| ------| -------|
|Tipo de Dado| String (Cadeia de Caracteres)|
|Descrição | Armazena o endereço do contato.|

| Campo | DataNascimento|
| ------| -------|
|Tipo de Dado| String (Cadeia de Caracteres)|
|Descrição | Armazena a data de nascimento do contato.|

| Campo | Email|
| ------| -------|
|Tipo de Dado| String (Cadeia de Caracteres)|
|Descrição | Armazena o email do contato.|

# 2 - AgendaTelefonica
|Campo | contatos|
| ------- | ---------- |
| Tipo de Dado| List<Contato> (Lista de Contato)|
| Descrição | Lista de contatos armazenados na agenda telefônica.|

| Campo | proximoId|
| ------| -------|
|Tipo de Dado| Int (Inteiro)|
|Descrição | Armazena o próximo identificador único para os contatos.|

# 3 - AgendaOculta
|Campo | nomeArquivoOculto|
| ------- | ---------- |
| Tipo de Dado| String (Cadeia de Caracteres)|
| Descrição | Nome do arquivo onde os contatos ocultos são armazenados.|

| Campo | chave|
| ------| -------|
|Tipo de Dado| byte[] (Array de bytes)|
|Descrição | Chave usada para criptografar os contatos.|

| Campo | vetorInicializacao|
| ------| -------|
|Tipo de Dado| byte[] (Array de bytes)|
|Descrição | Vetor de inicialização usado para criptografar os contatos.|
