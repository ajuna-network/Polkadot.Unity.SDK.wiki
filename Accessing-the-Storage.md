Accessing blockchain storage in Unity with the Polkadot SDK is akin to using the Polkadot.JS developer UI. For instance, to access the `system.account` with an `AccountId32 `and retrieve `AccountInfo`:

![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/63735a5f-2a06-4d2f-8e58-8d789fdb2bb1)
  
This functionality, using `Substrate.Polkadot.NET.NetApiExt`, allows for querying account information directly within Unity, streamlining the process of interacting with blockchain data.

```csharp
        /// <summary>
        /// Get account info.
        /// </summary>
        /// <returns></returns>
        private async Task<AccountInfo> GetAccountInfoAsync()
        {
            var client = (PolkadotExt.SubstrateClientExt)_client;

            var address = "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY";

            AccountId32 accountId32 = new AccountId32();
            accountId32.Create(Utils.GetPublicKeyFrom(address));

            AccountInfo accountInfo = await client.SystemStorage.Account(accountId32, CancellationToken.None);

            return accountInfo;
        }



