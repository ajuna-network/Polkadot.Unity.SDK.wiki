Setting up a call like a transaction is a little bit different as it doesn't return a result immediately, as of the asynchronous nature and the need to have a block taking up the transaction, therefore it returns a subscription, which gives access to the transaction state and the result according to the blockchain.

Similar to what you would do by using the Polkadot.JS developer UI.

- Accessing the pallet `balance.transferKeepAlive` with the destination `MultiAddress`, and a value as `Compact<U128>`


![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/6e762d51-a9bc-40da-b3c5-401eaf12bbdc)
   
The appropriate access within Unity and the Polkadot SDK for Unity, using the `Substrate.Polkadot.NET.NetApiExt`.
   
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/4c833357-ea63-4a1d-9bf3-0c828aed99ea)

Looks in Unity like this.

```csharp
        /// <summary>
        /// Transfer keep alive.
        /// </summary>
        /// <returns></returns>
        public async Task<string> TransferKeepAliveAsync()
        {
            var client = (PolkadotExt.SubstrateClientExt)_client;

            var accountAlice = new AccountId32();
            accountAlice.Create(Utils.GetPublicKeyFrom(Alice.Value));

            var account32 = new AccountId32();
            account32.Create(Utils.GetPublicKeyFrom("5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty"));

            var multiAddress = new EnumMultiAddress();
            multiAddress.Create(MultiAddress.Id, account32);

            var amount = new BaseCom<U128>();
            amount.Create(10000000);

            var transferKeepAlive = BalancesCalls.TransferKeepAlive(multiAddress, amount);

            var subscription = await GenericExtrinsicAsync(client, Alice, transferKeepAlive, CancellationToken.None);

            return subscription;
        }
