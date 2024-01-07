## Setting up Docker
- https://docs.docker.com/get-docker/

## Run local Docker node

### Run the Hexalem blockchain in a container

```sh
docker run -p 9944:9944 --rm -it substrategaming/hexalem-node --dev --unsafe-rpc-external
```

![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/f6fdf987-dc17-4964-b226-c3ad946148c2)


### Accessing the blockchain with Polkadot.js

- https://polkadot.js.org/apps/?rpc=ws%3A%2F%2F127.0.0.1%3A9944#/explorer

![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/10ace98d-855f-4917-b1e0-b3e298be9b0d)
