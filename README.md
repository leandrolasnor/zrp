### IHEROS BATTLE SIMULATOR
![plot](./print-screen.png)
###### RUNNING THE APPLICATION USING TERMINAL :zap:
```
git clone https://github.com/leandrolasnor/zrp.git && \
make up -C zrp
```
###### TOOLS
`Docker` `Git` `Visual Studio Code`


`Socket.io` `Sneakers` `Redis` `gRPC` `dry-rb`

`Rails Event Store` `Rails MCP Server` `Mantine UI` `Understand Anything`

###### SERVICE WEB INTERFACE
[`React`](http://localhost:5600) [`Rails`](http://localhost:3000/rails/info/routes) [`Swagger`](http://localhost:3000/api_docs) [`Resque`](http://localhost:3000/jobs) [`Doozle`](http://localhost:8888)

[`PostgreSQL`](http://localhost:8080) [`MeiliSearch`](http://localhost:7700) [`Rabbitmq`](http://localhost:15672) [`UA Dashboard`](http://localhost:5173/?token=zrp-understand-dashboard)

##### Dashboard do Understand-Anything

O serviço `ua-dashboard` expõe o grafo de conhecimento do projeto (`.ua/knowledge-graph.json`) na porta padrão do UA, **5173**:

```
http://localhost:5173/?token=zrp-understand-dashboard
```

- Sobe junto com `make up` (também pode ser iniciado isoladamente com `docker compose -f .devcontainer/docker-compose.yaml --project-name zrp_devcontainer up -d ua-dashboard`).
- O token é fixo em desenvolvimento para evitar precisar ler o token aleatório dos logs; para trocá-lo, defina `UNDERSTAND_ACCESS_TOKEN` em `.devcontainer/.env`.
- O viewer é instalado na imagem pelo `Dockerfile` (versão `2.9.8`), então o container não precisa baixar nada em runtime.
- O grafo é gerado/atualizado com o comando `/understand` no OpenCode. Sem `.ua/knowledge-graph.json`, o serviço encerra com uma mensagem explicando isso.
- O serviço usa `network_mode: host` porque o viewer escuta apenas em `127.0.0.1:5173`; por isso a porta já fica disponível no host e não entra em `forwardPorts`.
- O workspace é montado somente leitura; `safe.directory` e `GIT_OPTIONAL_LOCKS=0` são configurados no service para o viewer conseguir comparar o grafo com o HEAD sem escrever no repositório.

##### You are in the year 3150 and are leading the technology division responsible for developing the hero distribution management system to combat threats. The system must monitor threat alerts provided by the UN and allocate heroes to each new threat around the globe, always clearly assigning the hero closest to the location.

##### You must listen to notifications from a broadcast system developed by the UN that reports threats randomly across the globe, and the head of the Hero Operations Department has established the following rules to ensure that threats are properly handled:

##### Each Hero and each Threat has a rank. Heroes must be allocated based on their location (always the closest) and a rank appropriate to the threat level. After a certain amount of time, heroes must be deallocated.

##### The ranks are as follows:
###### Heroes: Classes S, A, B, and C
###### Threats: Levels God, Dragon, Tiger, and Wolf

##### __Class S heroes__ have priority against __God-level threats__
###### A battle with a threat of this level must last at least 5 minutes and at most 10 minutes;

##### __Class A heroes__ have priority against __Dragon-level threats__
###### A battle with a threat of this level must last at least 2 minutes and at most 5 minutes;

##### __Class B heroes__ have priority against __Tiger-level threats__
###### A battle with a threat of this level must last at least 10 seconds and at most 20 seconds;

##### __Class C heroes__ have priority against __Wolf-level threats__
###### A battle with a threat of this level must last at least 1 second and at most 2 seconds;

##### You can allocate twice the number of lower ranked heroes to deal with a higher-ranked threat if they are closer. In other words, double the heroic force is enough to handle a higher level threat.

##### You must consume a socket (built using socket.io) that returns information about detected threats, and each threat has the following format:

```
{
    "location": {
        "lat": 5.836597,
        "lng": 35.236007,
    },
    "dangerLevel": "Dragon",
    "monsterName": "Black Dragon"
}
```
