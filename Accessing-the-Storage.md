A basic example of how to access the storage of a blockchain. Similar to what you would do by using the Polkadot.JS developer UI.

- Accessing the frame `system.account` with a `AccountId32`, to receive the `AccountInfo`

![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/63735a5f-2a06-4d2f-8e58-8d789fdb2bb1)
  
The appropriate access within Unity and the Polkadot SDK for Unity, using the `Substrate.Polkadot.NET.NetApiExt`.
  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/2f0293b1-58dd-49de-9720-8584c644f5c1)

Looks in Unity like this.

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



