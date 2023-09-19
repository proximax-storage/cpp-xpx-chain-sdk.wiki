### Get Account info of an account
* Following parameters required:
  * Address - public address to get info from
* Return - account info class
  * Address
  * Height of address
  * Public Key
  * Height of public key
  * Array of Mosaics
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>
#include <vector>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  std::string accountAddress = "SDHDCKRVH4NXSKIRX3M7PLPMP6F4O3Z3JUWKJHLB";

  auto client = xpx_chain_sdk::getClient(config);
  auto accountInfo = client->account()->getAccountInfo(accountAddress);
  std::cout << accountInfo.address << std::endl;
  std::cout << accountInfo.addressHeight << std::endl;
  std::cout << accountInfo.publicKey << std::endl;
  std::cout << accountInfo.publicKeyHeight << std::endl;
  
  auto mosaics = accountInfo.mosaics;
  for (auto& mosaic : mosaics) {
    std::cout << mosaic.id << std::endl;
  }
  return 0;
}
```

### Get an array of Account info of multiple accounts
* Following parameters required:
  * vector<string>Addresses - public addresses to get info from
* Return - array of account info class
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>
#include <vector>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  std::string accountAddress1 = "SDHDCKRVH4NXSKIRX3M7PLPMP6F4O3Z3JUWKJHLB";
  std::string accountAddress2 = "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA";

  auto client = xpx_chain_sdk::getClient(config);
  std::vector<std::string> accountAddresses{accountAddress1, accountAddress2};
  auto accountsInfo = client->account()->getAccountsInfo(accountAddresses).accountInfos;

  for (auto& accountInfo : accountsInfo) {
    std::cout << accountInfo.address << std::endl;
  }
  return 0;
}
```

### Get Account properties of an account
* Following parameters required:
  * Address - public address to get info from
* Return - property class
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  std::string accountAddress = "SDHDCKRVH4NXSKIRX3M7PLPMP6F4O3Z3JUWKJHLB";

  auto client = xpx_chain_sdk::getClient(config);

  return 0;
}
```