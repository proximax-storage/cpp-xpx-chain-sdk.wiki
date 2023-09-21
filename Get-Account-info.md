### Get Account info for a given Account ID
* Following parameters required:
  * **Address** - public address to get info from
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

### Get an array of Account info of multiple accounts **_NOT WORKING_**
* Following parameters required:
  * **vector\<string\>Addresses** - public addresses to get info from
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
  std::string accountAddress2 = "0455F5326D5C380115E4BAE4B6EB2CEF4F83C3E5C4517494BFE11F5554135CF7";

  auto client = xpx_chain_sdk::getClient(config);
  std::vector<std::string> accountAddresses{accountAddress1, accountAddress2};
  auto accountsInfo = client->account()->getAccountsInfo(accountAddresses).accountInfos;

  for (auto& accountInfo : accountsInfo) {
    std::cout << accountInfo.address << std::endl;
  }
  return 0;
}
```

### Get Account properties for a given Account ID **_NOT WORKING_**
* Following parameters required:
  * **Address** - public address to get info from
* Return - property class
  * Address
  * Array of properties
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
  auto accountProperties = client->account()->getAccountProperties(accountAddress);
  std::cout << accountProperties.address << std::endl;
  
  auto properties = accountProperties.properties;
  for (auto& property : properties) {
    std::cout << property.propertyType << std::endl;
  }
  return 0;
}
```

### Get an array of Account properties of multiple accounts **_NOT WORKING_**
* Following parameters required:
  * **vector\<string\>Addresses** - public addresses to get info from
* Return - array of account properties class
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
  std::string accountAddress2 = "0455F5326D5C380115E4BAE4B6EB2CEF4F83C3E5C4517494BFE11F5554135CF7";

  auto client = xpx_chain_sdk::getClient(config);
  std::vector<std::string> accountAddresses{accountAddress1, accountAddress2};
  auto accountsProperties = client->account()->getAccountsProperties(accountAddresses).accountProperties;

  for (auto& accountProperty: accountsProperties) {
    auto properties = accountProperty.properties;
  }

  for (auto& property : properties) {
    std::cout << property.propertyType << std::endl;
  }
  return 0;
}
```

### Get multi-signatures account info for a given Account ID **_NOT WORKING_**
* Following parameters required:
  * **Address** - public address to get info from
* Return - multi-signatures info class
  * Account
  * Address of the account
  * Minimum approval
  * Minimum removal
  * Array of cosignatories
  * Array of multi-signatures accounts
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
  auto multisigInfo = client->account()->getMultisigInfo(accountAddress);
  std::cout << multisigInfo.account << std::endl;
  std::cout << multisigInfo.accountAddress << std::endl;
  std::cout << multisigInfo.minApproval << std::endl;
  std::cout << multisigInfo.minRemoval << std::endl;

  auto cosignatories = multisigInfo.cosignatories;
  auto multisigAccounts = multisigInfo.multisigAccounts;

  for (auto& cosignatory : cosignatories) {
    std::cout << cosignatory << std::endl;
  }

  for (auto& multisigAccount : multisigAccounts) {
    std::cout << multisigAccount << std::endl;
  }
  return 0;
}
```

### Get multi-signatures account graph info for a given Account ID **_NOT WORKING_**
* Following parameters required:
  * **Address** - public address to get info from
* Return - multi-signatures graph class
  * Array of multi-signatures level class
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
  auto multisigGraph = client->account()->getMultisigAccountGraphInfo(accountAddress);
  auto multisigLevels = multisigGraph.multisigLevels;
  
  for (auto& multisigLevel : multisigLevels) {
    std::cout << multisigLevel.level << std::endl;
  }
  return 0;
}
```

### Get an array of Account names of multiple accounts **_NOT WORKING_**
* Following parameters required:
  * **vector\<string\>Addresses** - public addresses to get info from
* Return - array of account names class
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
  std::string accountAddress2 = "0455F5326D5C380115E4BAE4B6EB2CEF4F83C3E5C4517494BFE11F5554135CF7";

  auto client = xpx_chain_sdk::getClient(config);
  std::vector<std::string> accountAddresses{accountAddress1, accountAddress2};
  auto accountNames = client->account()->getAccountNames(accountAddresses).names;

  for (auto& accountName : accountNames) {
    std::cout << accountName.address << std::endl;
  }
  return 0;
}
```